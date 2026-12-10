# Upcoming opportunities — proposed scaffold

This is separate from the historical Hackathon Atlas catalog and does not replace it. It is a small, reviewable draft for the Hong Kong / Asia / global opportunity workflow. No historical records, schema, generated index or existing app are changed.

## First principles

- Official organiser pages establish dates, deadlines, eligibility and status. Discovery feeds are leads only.
- One stable ID per event edition; unknown fields remain null. Store date-only deadlines as dates, not invented times; use IANA local timezones.
- Application status and event dates are separate. An old deadline removes a listing from the active application view even when an event has not happened. Unknown application availability is never shown as open.
- Retain closed and completed listings for historical context; never delete the existing research corpus merely because it is old.
- Keep personal applications, identity documents, contact lists and private schedules outside this public repository.
- No automated scraping, third-party code execution, paid services or deployment in this scaffold. Existing DATA_POLICY.md applies. Hack-HQ's MIT code license is not blanket permission to republish upstream listings. Use https://github.com/Hack-HQ/hackhq as a discovery lead after reviewing access and reuse terms.
- The seed is manually verified against linked pages on 2026-12-10; unknowns and conflicting organiser signals remain explicit. Dates may change.

## Next milestone (not implemented)

1. Review this draft and align fields with the existing event/evidence model without changing historical records.
2. Validate IDs, local dates, timezone, source links, and status; write deterministic expiry and deduplication tests. Use a separate public view for upcoming opportunities and a private team application tracker.
3. Generate the opportunity list and optional calendar feed from the reviewed records. Reuse the existing explorer if demand justifies it.
4. Connect verified changes from the radar to reviewable updates. Avoid automatic promotion from discovery to verified.

Acceptance: no duplicates, no unsupported open labels, no invented deadlines, no private data, historical catalog unchanged, tests report actual results. Do not claim these future checks have run.

