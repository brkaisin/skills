---
name: tempo-timesheet
description: Log, list, move, merge, change or delete time in Tempo (Jira Cloud) on a Jira ticket. Use when asked to timesheet, log time, book hours, fill in Tempo, fix a timesheet, or to check what has been logged on a day or a ticket.
---

# Tempo timesheet

Log time in Tempo through its REST API, with the person's own Tempo token. Nothing is deleted without the person's yes.

## Setup

The person creates a token in Tempo (*Settings* > *API integration* > *New token*) and stores it once. On macOS, in the Keychain:

```sh
security add-generic-password -U -s tempo-api -a "$USER" -l "Tempo API token" -w
```

The command prompts for the token. Elsewhere, they set `TEMPO_API_TOKEN` in their shell profile. If neither is set, explain this setup. Never ask them to paste the token in the chat.

Tempo data is hosted in one region, and each has its own API host:

| Region | `TEMPO_API_BASE` |
| --- | --- |
| Default | `https://api.tempo.io/4` (used when the variable is not set) |
| EU | `https://api.eu.tempo.io/4` |

If every call fails while the token is right, the person may be on the other region: ask them to set `TEMPO_API_BASE`.

Start every command with these two lines. Never print the token or write it to a file:

```sh
TOKEN=${TEMPO_API_TOKEN:-$(security find-generic-password -s tempo-api -w 2>/dev/null)}
API=${TEMPO_API_BASE:-https://api.tempo.io/4}
```

## What you need

- **The person's Jira account ID.** With a Jira tool connected (such as the Atlassian MCP server), get the current user's account ID (`atlassianUserInfo`), or look it up by email. Without one, ask the person: it is at the end of their Jira profile URL.
- **The ticket's numeric ID.** Tempo takes `issueId`, not the key `PROJ-123`. Read the ticket with a Jira tool (`getJiraIssue` returns it in `id`), or ask for it. Take its summary too: it is the default description.

## Before writing: list the day

```sh
curl -s "$API/worklogs/user/<account id>?from=2026-12-07&to=2026-12-07" -H "Authorization: Bearer $TOKEN"
```

Each result has `tempoWorklogId`, `issue.id`, `timeSpentSeconds`, `startDate`, `startTime` and `description`. Use the list to:

- avoid booking the same ticket twice: if it already has time that day, ask whether to add to it;
- pick the start time: right after the day's last entry, or 09:00 on an empty day, so entries don't overlap.

## Log time

Unless the person says otherwise: the date is today, the start time is as above, and the description is the ticket's summary.

```sh
curl -s -X POST "$API/worklogs" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"issueId": 10042, "timeSpentSeconds": 5400, "startDate": "2026-12-07",
       "startTime": "09:00:00", "authorAccountId": "<account id>",
       "description": "The ticket summary"}'
```

## Change an entry

`PUT $API/worklogs/<tempoWorklogId>` replaces the whole entry: fields left out are lost. So first `GET $API/worklogs/<tempoWorklogId>`, then send back every field with only the change:

- `issueId` (from `issue.id`), `timeSpentSeconds`, `startDate`, `startTime`, `authorAccountId` (from `author.accountId`), `description`;
- `billableSeconds`, if the entry has it: set it to the new `timeSpentSeconds` unless the person says otherwise;
- `attributes`, if `attributes.values` is not empty: send that list as `attributes`.

The common changes, all built from this:

- **Shorten or lengthen** an entry: change `timeSpentSeconds`.
- **Move time to another day:** shorten the entry on the first day, and log the difference on the other. When the person says "take 30 min from Friday", ask or check whether the time should also be logged elsewhere.
- **Merge two entries** on the same ticket and day: lengthen one, delete the other (ask first), then move the later entries of the day by the same amount, so nothing overlaps.

## Delete an entry

`DELETE $API/worklogs/<tempoWorklogId>` returns 204. Confirm with the person first, naming the ticket, the day and the hours.

## Other lists

- A ticket's time: `GET $API/worklogs/issue/<issue id>?from=YYYY-MM-DD&to=YYYY-MM-DD`.
- A week: the user list above with `from` on Monday and `to` on Sunday. Sum `timeSpentSeconds` per `startDate` to show each day's total.

## After every write

List the day again and show the person what is now logged: a table with the start time, the hours and the ticket of each entry, and the day's total. Give the weekday with each date, and check it: a wrong weekday makes people doubt the whole report.

## Notes

- Tempo and Jira hold the same worklogs. An entry made in one shows up in the other within seconds, so deleting it on either side deletes it everywhere.
- Times are in seconds: 1h15 is 4500, 30 min is 1800.
- An error body has an `errors` list: show its messages to the person, they are usually clear (a closed period, a missing permission on the ticket).
