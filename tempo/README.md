# Tempo skills

One skill, **tempo-timesheet**: log and fix your time in [Tempo](https://www.tempo.io/) on Jira Cloud tickets, by asking your agent.

```
ticket + hours → read the day in Tempo → log after the last entry → show the day's new total
```

- **Log:** "timesheet 1h15 on PROJ-123". The date is today, the entry starts right after your last one so nothing overlaps, and the description is the ticket's summary.
- **Fix:** shorten an entry, move time to another day, merge two entries on the same ticket. Deleting an entry always asks first.
- **Check:** what is logged on a day, a week or a ticket, with each day's total.

```
tempo-timesheet/
  SKILL.md        the setup, the API calls, and the rules (list first, no overlap, confirm deletes)
```

## Setup

You need a Tempo token, your Jira account ID and each ticket's numeric ID.

1. **The token.** In Tempo: *Settings* > *API integration* > *New token*. Store it once. On macOS, in the Keychain:

   ```sh
   security add-generic-password -U -s tempo-api -a "$USER" -l "Tempo API token" -w
   ```

   The command prompts for the token, so it never lands in your shell history or in a file. Elsewhere, set `TEMPO_API_TOKEN` in your shell profile. Never paste the token in the chat.

2. **The region.** If your Tempo data is hosted in the EU, add this to your shell profile:

   ```sh
   export TEMPO_API_BASE=https://api.eu.tempo.io/4
   ```

   Otherwise leave it unset: the skill uses `https://api.tempo.io/4`.

3. **Jira.** With a Jira tool connected to your agent, such as the Atlassian MCP server, the skill finds your account ID and the ticket IDs itself. Without one, it asks you for them.

## Install

Claude Code: `/plugin install tempo@brkaisin`. Codex / Copilot: the `tempo@brkaisin` plugin. Any other agent: `npx skills add brkaisin/skills -s tempo-timesheet`. Details in the [repo README](../README.md#install).

In a project managed with [APM](https://github.com/microsoft/apm), the skill can be a dependency of the project:

```sh
apm install brkaisin/skills/tempo/tempo-timesheet
```

APM copies it to `.claude/skills/tempo-timesheet/` (or your agent's skills folder) and pins the commit in `apm.lock.yaml`. `apm update` brings a newer version.

Then ask your agent:

> "Timesheet 2h on PROJ-123" / "What did I log last week?" / "Move 30 min from Friday to today on PROJ-123"
