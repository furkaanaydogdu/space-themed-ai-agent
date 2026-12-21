# ADR 0006: Strict paging to an explicit start date, and a snapshot cache for development

- Status: Accepted
- Date: 2026-11-19
- Repo: index
- Supersedes: parts of [Index ADR 0005](0005-builder-fetch-rules-and-defences.md), listed under "What this replaces"
- Related: [Index ADR 0001](0001-private-index-repo-with-manifest-and-release.md), [Index ADR 0004](0004-archive-source-nasa-science-endpoint.md), [Index ADR 0005](0005-builder-fetch-rules-and-defences.md)

## Context
A live check of the `apod-basic` endpoint on 2026-11-18 (counts, statuses and field names only) found:

- `per_page` of 100, 50, 26 or 101 returns 200 with 25 records. The server caps the page size at 25 without an error; 20 and 10 are honoured. Paging is contiguous at the served size, so the cap loses nothing.
- A page past the end returns 200 with an empty list, not a 400 or 404.
- A single day with no entry returns 404 with the code `apod_basic_not_found`.
- No rate-limit headers, no 429, responses in 1 to 3.4 s.
- The archive held 11,471 records. The earliest is dated 1995-06-16, and the first weeks are patchy (21 records over 24 days).

Building the fetch layer then showed three weaknesses in ADR 0005:

- **Early stops hide their cause.** An empty page, a past-the-end status or a page with nothing new before the cutoff let paging end quietly. Every day not reached then looked like a gap, and gap filling would fetch hundreds of days one by one, hiding a broken source behind a slow but valid-looking run.
- **A window of N years cannot reach the archive's start.** No value of N lands on 1995-06-16. N = 31 misses mid-1995, and N = 32 runs past the end.
- **A cache of separate requests can mix days.** An interrupted run resumed the next day reads old pages from disk and new pages from the server, which a new entry has shifted by one.

## Decision

**Window**
- The window is set by an explicit start date, inclusive, not by a number of years. It ends at today's UTC date. The manifest records the start date.
- A start date in the future fails the build. A start date before the archive's first entry fails at paging (see below), because the window cannot be filled.
- If a sliding window is wanted, the workflow computes the start date and passes it in. The builder does not.

**Paging**
- The only normal end is a page whose oldest date is at or before the start date. A `--quick` run also ends at its page limit.
- An empty page, or a 400 or 404 on a later page, fails the build: the archive ended before the start date.
- Any repeated date fails the build, whether within one page or across pages. This covers a server that ignores `page`, which returns pages made only of repeats.
- Page size negotiation is unchanged (100, 50, 20, 10; keep the first accepted). The served size is the number of records on page 1, and the page bound is derived from it.
- Page 1 holds no more records than were asked for. Every later page holds exactly the served size, except the page that reaches the start date, which may be shorter (the archive's last page). The archive is paged by post, not by day, so any other length means records were lost or the paging changed, and fails the build.
- A record dated after today fails the build.
- The page bound is exactly `ceil(window days / served size)`, with no margin. With full pages, distinct dates and none after today, a run reaches the start date within that many pages, so the bound is a backstop that a valid run never meets.

**Gap filling**
- Unchanged from ADR 0005: every day in the window without a record is fetched through `/YYMMDD`. A 404 on today's UTC date means "not yet published"; a 404 on an earlier day means "published nothing". Both are reported, not errors.
- A single-day response must be an object for the requested day; anything else fails the build.
- Each gap request follows the same request rules as paging (timeout, bounded retries, pause).
- There is no cap on the number of gap requests. With the paging rules above, gaps are real single holes, and the loop is bounded by the number of days in the window.

**Scheduling**
- New entries appear at about 00:05 US Eastern. One that appears mid-run shifts the list by one, which the repeated-date rule turns into a failure. Scheduled builds run far from that time, for example at 12:00 UTC. GitHub cron runs in UTC, ignores daylight saving and can start late.
- A manual or push-triggered run that meets a new entry fails and is re-run by hand.

**Development cache**
- The cache is a snapshot of one complete, successful, full run. It holds every page and gap response as received (without `basic_html`), plus the run's today and start date. It is written only when a full run succeeds, so an interrupted run leaves nothing behind.
- With the cache on and a snapshot present, a full run is answered entirely from the snapshot using the stored today: no network calls and the same result every time. A `--quick` run never reads or writes the snapshot; it always fetches live, and asking for both fails.
- A snapshot made for a different start date fails the run with a clear message. Fresh data means deleting the cache folder.
- CI never uses the cache. The cache is gitignored and never committed.
- The cache is for developing the builder only. MCP development uses released indexes; how it gets them belongs to the MCP repo.

## What this replaces in ADR 0005
- "The window is today minus N years (N times 365.25 days)": replaced by the start date.
- "Collect records by date, which also removes duplicates": records are still collected by date, but a repeated date now fails the build.
- "Other stop conditions: an empty page, a 400 or 404 on a later page (past the end), or a page with nothing new": these now fail the build.
- "A local raw cache of fetched pages may be used while developing": refined into the snapshot cache above.
- Open item "Confirm the maximum page size": answered, 25 (see Context).

Everything else in ADR 0005 stands.

## Alternatives considered
- Keep a window of N years: rejected. It cannot reach the start of the archive, and it ties the window to the day of the run.
- Allow repeated dates, or allow a counted number of them: rejected in favour of a strict rule, with scheduling to avoid the publishing time.
- Cap the number of gap requests: rejected. It guards against early stops after the fact; failing at the early stop catches the cause.
- Cache each request separately: rejected. A resumed or later run mixes responses from different days.
- Use a released index as the development cache: rejected. A release holds cleaned, chunked text, so the raw fields that cleaning works on are gone.

## Consequences
- A changed or broken source stops the build at the page where it shows, with a message naming that page.
- The build depends on the start date it is given. A sliding window needs the workflow to compute the date.
- A build of the whole archive is about 459 pages, roughly 27 minutes of fetching, and far more text to embed than two years.
- A run that meets a newly published entry fails and must be re-run.
- The validator's expected entry count is based on the start date recorded in the manifest.
- Open item: a 400 or 404 past the end has not been seen; the server returned an empty list. Both fail the build in the same way.
