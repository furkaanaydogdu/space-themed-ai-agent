# ADR 0007: Entries, cleaning rules, defences, and a configuration file

- Status: Accepted
- Date: 2026-11-24
- Repo: index
- Supersedes: parts of [Index ADR 0005](0005-builder-fetch-rules-and-defences.md) and one point of [Index ADR 0004](0004-archive-source-nasa-science-endpoint.md), listed under "What this replaces"
- Related: [Index ADR 0004](0004-archive-source-nasa-science-endpoint.md), [Index ADR 0005](0005-builder-fetch-rules-and-defences.md), [Index ADR 0006](0006-strict-paging-start-date-and-snapshot-cache.md)

## Context
Step 1.1b turns fetched records into entries. A census of the development snapshot (stored today 2026-11-21, start date 2024-11-19; counts, names, tag names and dates only) found:

- 750 records, each with exactly the same 12 fields. 17 are dated before the start date, 733 are in the window: 679 `image`, 52 `video`, 1 `iframe`, and 1 with a JSON null `media_type` (2024-12-07). No record lacks the key.
- All 8 kept fields are non-empty strings in every image record.
- The "Explanation:" label always sits inside `<strong>` or `<b>`, so it can only be found after tags are removed. 2 in-window images have no label (2026-09-15, 2026-08-04).
- Explanations and credits use 12 tag names: `a`, `strong`, `br`, `b`, `i`, `em`, `p`, `sub`, `sup`, `q`, `hr`, `span`. One explanation holds an HTML comment (2026-04-04). Words run across link edges in 24 places, and adjacent links split one word in the 2026-09-27 explanation and the 2026-10-19 credit. The 2 `sup` pairs in the window are ordinals.
- Entities seen: `amp`, `lt`, `gt`. Literal non-breaking spaces (U+00A0) appear in 30 image explanations and 5 credits.
- 111 in-window images end with the "Tomorrow's picture:" teaser. On cleaned text its length is 25 to 372 characters, median 34.
- `hdurl`: 652 images carry `w`, `h` and `fit`, 27 have no query string, none has a fragment. Extensions: `.jpg` 617, `.png` 44, `.jpeg` 17, `.tif` 1 (2026-01-10).
- The snapshot has no gap days, so a missing-day check can only be tested on invented data.

Two defences in ADR 0005 also no longer fit: the placeholder title came from the legacy endpoint, which is no longer called (ADR 0004), and "near today" had no stated measure.

## Decision

**Records to entries**
- Records dated before the start date are trimmed and counted.
- Only `media_type` equal to `image` becomes an entry. Other values are skipped and counted per value. A null `media_type` is skipped, counted as `(null)`, and its date is listed in the statistics (ADR 0004 names "occasionally none"). A record without the `media_type` key, or with a value that is neither text nor null, fails the build.
- Image records are checked one by one against a strict schema (pydantic, no type coercion). All 8 kept fields (`date`, `title`, `media_type`, `hdurl`, `permalink`, `explanation`, `credit`, `alt`) are required non-empty strings. A failure names the date, every failing field and the problem, never a value. Skipped records are not checked against the schema.
- The other four fields (`copyright`, `basic_html_url`, `post_id`, `url`) are dropped. A field outside the known 12 is tolerated and listed by name in the statistics: a new field does not change the kept data, and listing it makes the change visible.
- Entries are sorted newest first. A repeated entry date fails the build.

**Cleaning (extends ADR 0004)**
- Explanation and credit share one tag allowlist, the 12 names above. Any other tag, markup declaration or processing instruction fails the build, naming the date, the field and the tag. Each tag becomes its own output, with no pairing check:

  | Tags | Output | Why |
  | --- | --- | --- |
  | `a`, `b`, `strong`, `i`, `em`, `sub`, `span` | nothing | Inline tags. A word can run across them (24 link edges, and the adjacent links above), so a space would split words. Link targets are dropped. |
  | `br`, `p`, `hr` | a space | Line and block breaks. Words on either side would otherwise glue together. |
  | `q` | `"` for both the start and the end tag | It is how a browser shows them. |
  | `sup` | `(raised-start)` and `(raised-end)` | Keeps the raised text marked without guessing its meaning (an ordinal, a power or a footnote). The strings never appear in the source. Attributes are ignored. |

- A lone `sup` start or end tag is tolerated on purpose: the source text cannot be changed, so a failure would have to be tolerated on the day it appeared. The agent that reads the text is told what the markers mean (a note for the MCP repo).
- HTML comments are dropped. Named case: the comment in the 2026-04-04 explanation holds nothing a reader of the page sees.
- Entities are decoded only in the text between tags, after the tags are found, so a decoded `&lt;` never becomes a tag. The cleaned text is plain text: it can contain `<` and `>`, and no consumer renders it as HTML.
- Whitespace is collapsed over all Unicode whitespace, which includes the non-breaking space.
- The leading "Explanation:" label is removed after cleaning when present. Removal is optional and counted. Named case: 2 of 679 in-window images in the 2026-11-21 snapshot have none.
- The "Tomorrow's picture:" teaser is kept for now. The evals decide later whether to remove it.
- A cleaned explanation or credit that is empty, or an explanation that is empty after removing the label, fails the build.

**Image address (refines ADR 0004)**
- A `#` anywhere in `hdurl` fails the build. The query string is parsed strictly; a malformed one fails.
- `w` and `h` are both present or both absent. When present, each appears once and is a positive digit string, stored as an integer. Every other parameter is dropped with the query and counted by name.
- The stored address has no `?` and no `#`. The `.tif` image is kept; whether the app can display it is not tested yet.

**Defences (any of these fails the build)**
- Zero image entries in the window.
- A repeated entry date.
- More "published nothing" days than `max_missing_days`. The message lists the dates. Today's "not yet published" day never counts, and a `--quick` run skips the check. This is a source-health check: a source that stops publishing shows up as missing days, because the fetch fills every day in the window up to today (ADR 0006).

**Configuration file**
- Stable builder settings live in `config/builder.toml`, so every change has a git history. It is found from the repository root, so the working directory does not matter. Later steps add their stable settings to this file.
- The first setting is `max_missing_days`, a whole number, zero or more, set to 50. That is well above anything a working source produces: the two-year live run had 0 such days. It should be checked again if the window reaches back to the archive's patchy first weeks.
- The loader is strict and has no defaults in code. A missing file, invalid TOML, a missing key, an unknown key or a wrong type (a boolean counts as wrong) fails with `config failed: <message>` and exit code 2. The file is read at startup, before any request, in every mode.
- Options that change from run to run, or that a workflow supplies, stay on the CLI: `--start-date`, `--cache`, `--quick`. The start date stays there, so ADR 0006's rule that a workflow computes a sliding window and passes the date in is unchanged.
- Request constants (timeouts, retries, pauses, the page-size ladder, the User-Agent) stay in code. They are rules from ADR 0005, not settings.

**Visibility**
- The statistics add: records trimmed, null-type dates, labels removed and absent, explanations and credits with links, cleaned credits containing `@`, `sup` markers, `hdurl` parameters dropped, image file extensions, and fields not expected. Days without a record, by kind, stay in the fetch summary.
- The shape log is one line for the newest record as received, before the fields are dropped. For each field it shows the name, the type and, for text, the length. Only the values of `date` and `media_type` are shown.

## What this replaces in ADR 0005
- "A record titled "NASA Science" (the symptom of a broken or legacy source).": dropped. The legacy endpoint is no longer called.
- "Zero entries, or a date range that does not reach near today.": zero entries still fails. "Near today" is replaced by the missing-day count above.
- "and the number of placeholder titles (must be 0).": dropped from the statistics.
- "Repeats the placeholder check on the output: no entry titled "NASA Science".": the validator's placeholder check is removed in Step 1.4.
- "A record that does not match the expected schema. Records are validated one by one against a schema and the failure names the field.": now applies to image records only. Other records need only a valid `date` and a `media_type` that is text or null.
- "The log keeps the first record of the first page, with long fields cut": replaced by the shape log above, because a cut field still prints archive text.

## What this replaces in ADR 0004
- "remove the trailing "Tomorrow's picture:" teaser": the teaser is kept until the evals decide.

The rest of ADR 0004's cleaning stands, extended by the rules above. Everything else in ADR 0005 stands.

## Alternatives considered
- Keep the placeholder-title check: rejected. It guards against an endpoint the builder no longer calls.
- Measure "near today" as the age of the newest entry: rejected. The fetch already fills every day up to today, so a stalled source shows up as missing days, and those can be listed by date.
- Strip every tag the same way, all with a space or all with nothing: rejected. A space splits words at link edges; nothing glues words at line breaks.
- Strip unknown tags and keep their text: rejected. A new tag can change how the text must be read, so it stops the build until a person decides its output.
- For `sup`: remove it, keep the raw tags, write `^`, or fail on an unpaired tag. Rejected. Removing it loses meaning in a power, raw tags leave HTML in plain text, `^` does not mark where raised text ends, and a failure would have to be tolerated on the day it appeared.
- Fail on an unknown field (`extra="forbid"`): rejected. A harmless new field would stop the build; it is listed instead.
- Keep settings in CLI options or environment variables: rejected. Their changes leave no history in the repo.
- Defaults in code for missing settings: rejected. They would make two sources for one value.

## Consequences
- A new tag, a malformed address or a missing field stops the build with a message naming the date and field. Adding a tag to the allowlist is a code change.
- The agent must be told what `(raised-start)` and `(raised-end)` mean (MCP repo).
- Step 1.4's validator must accept a marker without a pair. Any check there for leftover tags must allow `<` and `>` decoded from entities.
- The teaser is in the embedded text until the evals decide. It may add noise to search.
- Changing `max_missing_days` is a reviewed commit to `config/builder.toml`, not a CLI flag.
- Open items:
  - Remove the teaser or keep it (evals).
  - Display of the `.tif` image (UI step).
  - Whether 50 missing days still fits a window that reaches the archive's first weeks.
