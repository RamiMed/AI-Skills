---
name: incident-response
description: "Guide the response to a production outage or a security incident, and write postmortems, status updates and runbooks. Load this first, before asking questions or running commands, whenever something is down or degraded in production, an alert is firing, an account, server or key may be compromised, suspicious activity is found, or the user needs a timeline, a status page message, a root cause analysis or a postmortem."
license: MIT
---

# Incident response

Mitigate first, explain later. Keep answers short while the incident is running: the user is under pressure. Paths below are relative to this skill's directory.

**If an intrusion, a leaked credential or malware is possible, read `references/security-incident.md` first.** The order is different: restarting or deleting a machine destroys evidence.

## During an outage

1. **Impact**: who is affected, since when, is it getting worse? Propose a severity.
2. **What changed**: deploys, configuration, flags, certificates, quotas, traffic, provider status. List changes of the last hours from Git and CI.
3. **Mitigate** with the quickest reversible action: roll back, turn off the flag, move traffic, add capacity, shed load. A rollback does not need a proven cause.
4. **Diagnose** one hypothesis at a time: state it, run the read-only check that would refute it, record the result.
5. **Confirm** the recovery on user-facing metrics, not only because the error stopped appearing.

Keep a timeline in UTC from the first minute: observation, action, result. Separate facts from hypotheses.

Propose each production action with its effect and how to undo it, and wait for agreement. Change one thing at a time.

Frequent traps: retries that amplify an overload, restarting everything at once with cold caches, adding application replicas when the database connections are exhausted, scaling up a service that is waiting for a dependency.

## Communicate

> **[Investigating | Identified | Monitoring | Resolved]** - HH:MM UTC
> Impact: what users cannot do, and who is affected.
> Current action: one sentence.
> Next update: HH:MM UTC.

No unconfirmed cause, no internal names, no blame, no promised repair time. The user publishes it, not the agent.

## Postmortem

Use `assets/postmortem.md`. Build the timeline from logs, deploys and messages rather than from memory, and leave visible gaps instead of filling them with guesses. Blameless means asking why the action seemed right at the time and why the system allowed it. "Human error" is not a cause, and "be more careful" is not an action. A few owned and dated actions are better than twenty wishes.
