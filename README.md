# Pacing Agent

A [pi](https://github.com/badlogic/pi-mono) extension: LLM-guided timers that give a conversational agent an opportunity to reach out again after a conversation. After each turn, a background model decides when the agent should next check in; when the timer fires, the agent gets a `[Time Passed: ...]` message and a new turn.

> The original [Hermes Agent](https://hermes-agent.nousresearch.com) plugin is archived at commit [`91df099`](https://github.com/Twinkle661/PacingAgent/tree/91df099/hermes-agent) and is no longer maintained.

## How it works

1. After each run settles (`agent_settled`, the final idle point, after retries and queued follow-ups), the extension takes the last few user/assistant text messages from the active branch.
2. A background model returns a timer decision: `start`, `postpone`, `keep` or `cancel`, plus `delay_seconds` and a short `reason`. It answers by calling a `pacing_decision` tool whose parameters are the JSON schema. If a model replies in text instead, the extension parses JSON from that text as a fallback.
3. When the timer fires, the extension sends `[Time Passed: it is HH:MM:SS now.]` as a user message (`pi.sendUserMessage`). That starts a new turn, or is queued as a follow-up if the agent is busy.

Only the latest pending context is kept; a request already in flight is not interrupted.

## Installation

**Manual: clone into the extensions folder (recommended):**

```sh
cd ~/.pi/agent/extensions
git clone https://github.com/Twinkle661/PacingAgent.git pacing-agent
cp pacing-agent/config.example.json pacing-agent/config.json   # then edit
```

pi finds `package.json` in `extensions/pacing-agent/` and loads `index.ts`. Config and log live in `pacing-agent/` and are git-ignored. Update with `git pull`.

**Manual: copy only the extension file:**

```
~/.pi/agent/extensions/pacing-agent/
├── index.ts
├── config.json         # your settings, see config.example.json
└── pacing-agent.log    # created at runtime
```

No build step is needed either way: pi loads TypeScript directly.

**As a pi package:**

```sh
pi install git:github.com/Twinkle661/PacingAgent
```

This clones the repository to `~/.pi/agent/git/github.com/Twinkle661/PacingAgent/` and records it in `~/.pi/agent/settings.json`; `package.json` points pi at `index.ts`. Update with `pi update --extensions`. Do not put `config.json` inside that clone: `pi update` runs `git clean -fdx` and deletes it. Use `~/.pi/agent/pacing-agent.json` instead.

Use one method, not both, or the extension loads twice and sends two notifications. To try it once without installing: `pi -e ./index.ts`.

## Configuration

The first file that exists is used:

1. `$PACING_AGENT_CONFIG`
2. `config.json` next to `index.ts` (manual install)
3. `~/.pi/agent/pacing-agent.json` (package install)

See [`config.example.json`](config.example.json). Every key is optional. The log shows which file was loaded.

| Setting | Default | Purpose |
| --- | --- | --- |
| `model.provider` / `model.id` | session's active model | Background model for timing decisions (any model pi knows, including providers in `models.json`) |
| `timeZone` | system zone | IANA zone for clock times shown to the pacer and in notifications. Set this in Docker, where the system zone is often UTC |
| `pacer.durationMin` | `900` | Minimum delay per decision, in seconds |
| `pacer.durationMax` | `50400` | Maximum delay per decision, in seconds |
| `pacer.recentMessages` | `8` | Recent user/assistant messages reviewed per decision |
| `llmTimeout` | `180` | Background request timeout, in seconds |
| `maxTokens` | `8192` | Output cap for the background request. Thinking output counts toward it, so the default leaves room for reasoning models |
| `restoreOnStartup` | `true` | Restore an active timer from the session file on startup, resume and reload |
| `carryAcrossSessions` | `true` | Hand the timer over to the next session on `/new`, `/resume` and `/fork` (TUI and RPC alike), so it follows the process instead of staying with one session. See [Session scope](#design-notes) |
| `handoffTimeout` | `30` | With `carryAcrossSessions`, seconds a session switch waits for an in-flight decision before handing over the timer as it stands |
| `logFile` | `pacing-agent.log` beside the config file in use (beside `index.ts` if there is none) | Log file; `""` disables logging |
| `logMaxLines` | `1000` | Lines kept in the log; once it grows about 10% past this, the oldest lines are cut. `0` keeps everything |

Restart pi (or `/reload`) after changing the config. Credentials come from pi's normal auth; none go in this file.

Choose a model that calls tools reliably. A lightweight model is a reasonable starting point. Background decisions consume model usage in addition to normal chat replies. Without `model`, every decision runs on the chat model.

The `/pacing` command shows the current timer.

## Design notes

- **Hook:** runs on `agent_settled`.
- **Choosing the moment:** boundaries come first (explicit requests, sleep, do-not-disturb). Within them the prompt weighs three kinds of time in order: the agent's own time (how long the absence would feel to it), time shared with the user (their rhythm and what the user is doing), and event time (meals, waking, bedtime) as a fallback. With little evidence, such as in a new session, it starts from 1-3 hours. Unanswered contact lengthens the interval.
- **Timer reason:** every decision carries a `reason`. On `start` and `postpone` it is stored with the timer (and persisted and handed over with it), and later decisions see it as `existing_timer.reason`, so a `keep` is checked against what the timer was set for rather than a bare deadline. `keep` leaves it as is; `cancel` clears it. `/pacing` shows it too.
- **Structured output:** a tool call with constrained sampling (`strict: "prefer"`). The result is validated and `delay_seconds` is clamped to the configured range.
- **Session scope:** one pi process runs one session at a time, so the timer belongs to that session. It is cleared on `/new`, `/resume`, `/fork`, `/reload` and quit, and a notification is skipped if the session has changed.
  With `carryAcrossSessions: true`, the timer follows the process instead: on `/new`, `/resume` and `/fork` (or the RPC `new_session`, `switch_session` and `fork` commands) it is handed to the next session, keeps its original deadline and is recorded there. The handed-over state wins over anything the resumed session had saved, including "no timer". If a decision is still running, the switch waits for it, up to `handoffTimeout` seconds; on timeout or error the request is dropped and the timer passes over as it stood. Handoff lives in memory: if pi exits after `/new` before the new session has any messages, that session is never written to disk and the timer survives only in the previous session file.
- **Persistence:** each timer change is written to the session as a custom entry (`pacing-agent-timer`, not sent to the LLM). On restart the timer is restored; a timer that ran out while pi was down fires about 5 seconds after startup.
- **Time:** the pacer sees times with a UTC offset, weekday and zone, e.g. `2026-11-21T14:38:05+00:00 (Sat, Europe/London)`, and each recent message carries its own timestamp.
- **Logging:** goes to a file, never stdout, because stdout is the protocol channel in RPC mode. Trimming to `logMaxLines` rewrites the file in place, so `tail -f` keeps working.
- **Modes:** active in TUI, RPC and JSON modes; disabled in print mode (`-p`).

## Notes

- Automated follow-ups trigger further pacing decisions; the prompt tells the pacer to back off when contact goes unanswered.
- A failed notification is logged and not retried.
- Postponements add to the existing deadline, so the total interval can exceed `durationMax`.
