---
name: resume-after-limit
description: Use when the operator wants the current work to survive the usage limit (se o limite acabar continua depois do reset, agenda pra voltar no reset, don't stop at the 5h limit), or invokes `/resume-after-limit [task]`. Arms a session cron at the next usage reset, the 5-hour or the weekly one, whichever comes first, so a turn the limit cut off resumes by itself right after the reset, and deletes the cron when the work ends first. Includes how to find the next reset time.
---

# resume-after-limit

```
/resume-after-limit [task]
```

No task: the work this conversation is doing. Arm first, then do the work.

## Find the next reset

Claude Code hands the usage windows only to the status line (`rate_limits.five_hour.resets_at` and `rate_limits.seven_day.resets_at`, Unix epoch seconds, refreshed on every assistant message). The operator's status line saves them to `~/.cache/claude-rate-limits.json` (setup below). This prints one line per reset still in the future, the window and the cron expression 2 minutes after it, in local time:

```bash
jq -r --argjson now "$(date +%s)" \
  '(.five_hour.resets_at | select(. != null and . > $now) | "5h \(.)"),
   (.seven_day.resets_at | select(. != null and . > $now) | "weekly \(.)")' \
  ~/.cache/claude-rate-limits.json \
  | while read -r w t; do echo "$w $(date -d "@$((t + 120))" '+%-M %-H %-d %-m *')"; done
```

A window that is missing or already past is skipped. Do not use `cachedUsageUtilization` in `~/.claude.json`: it refreshes only when someone opens `/usage` and is usually days old. Do not read the OAuth token to call the usage API: auto mode denies it.

**Setup, once, by the operator** (the agent never edits settings). Wrap the status line command so it saves the windows and still prints what it printed before:

```sh
i=$(cat); r=$(printf '%s' "$i" | jq -c '.rate_limits // empty'); [ -n "$r" ] && printf '%s' "$r" > ~/.cache/claude-rate-limits.json; printf '%s' "$i" | <the current status line command, or drop this pipe>
```

## Arm

1. Run the block above. For each expression, `CronCreate` with `recurring: false` and the prompt below. One cron per reset, not only the earliest: when the weekly limit is the one that ran out, the 5-hour fire fails inside it and only the weekly cron brings the work back.
2. No `5h` line: the work is running, so a 5-hour window is open and the file is stale (no session with a status line ran since it opened, and a background session may not run one) or missing (no setup, or the account is not Pro/Max). Add one `CronCreate` with `cron: "17 * * * *"`, `recurring: true`. The first fire after any reset resumes, at most about an hour late. File missing: tell the operator the setup is missing.
3. Say when each cron fires, from what `CronCreate` returned.

Prompt for every cron:

```
resume-after-limit wake: <task, one line>. Continue it from where it stopped. Done: delete this skill's crons and stop.
```

Arming is idempotent: `CronList` first and create only the crons that are missing. Arm again on every wake and after every long step, because a reset that fires while the work goes on leaves a new 5-hour window with no cron.

## On a wake

1. Work is done: go to End.
2. Work is still running (a background job or agent not back yet): one line, end the turn.
3. Otherwise Arm again, then continue from where the work stopped, never from the top. If the skill's text is gone (after a compaction), invoke `soffner:resume-after-limit` with the task.

## End

When the work is done, or the operator stops it: `CronList` and `CronDelete` every cron whose prompt starts with `resume-after-limit wake`. Session crons die with the session, so the session has to stay open (a background session, in a mode that does not prompt for permission) for any of this to fire.
