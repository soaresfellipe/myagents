# Routines

Both are created paused. Turn on only what you want, and set your own timezone first.

## Issues & PRs Daily Chase

Weekdays, 09:00, in your timezone.

Reviews open issues and pull requests in the configured repositories, dispatches only the pipeline stages you authorized, and reports only what changed or needs your approval. When nothing changed, it says nothing at all.

## CI, Dependencies & Errors Watch

Weekdays, 14:00, in your timezone.

Checks CI failures, dependency update pull requests, and the error tracker you configured, always read-only. It alerts immediately on an outage, exposed user data, or a critical security issue, and runs the incident skill for alerts. Silence otherwise.

## Weekly release digest (optional)

Not created by default. Ask for it and it summarizes merged pull requests, open risks, and what shipped, once a week.

## Rules that apply to all of them

- A routine never merges, deploys, or publishes.
- A routine never opens a branch outside the pipeline.
- A routine with nothing to report stays silent instead of sending a "nothing to report" message.
