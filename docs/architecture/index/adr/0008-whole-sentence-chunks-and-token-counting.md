# ADR 0008: Whole-sentence chunks, token counting with the pinned tokenizer, and chunk statistics

- Status: Accepted
- Date: 2026-12-03
- Repo: index
- Supersedes: the chunk size and overlap rules of [Index ADR 0003](0003-chunk-only-long-entries.md) and one phrase of [Index ADR 0001](0001-private-index-repo-with-manifest-and-release.md), listed under "What this replaces"
- Related: [Index ADR 0002](0002-multi-qa-minilm-embedding-model.md), [Index ADR 0003](0003-chunk-only-long-entries.md), [Index ADR 0006](0006-strict-paging-start-date-and-snapshot-cache.md), [Index ADR 0007](0007-entries-cleaning-defences-and-config-file.md)

## Context
ADR 0003 set chunks of about 200 tokens with 30 to 40 tokens of overlap, from a sample of 30 entries. Step 1.2 measured all 679 image entries of the development snapshot (stored 2026-11-21, start date 2024-11-19) with the model's own tokenizer. Counts below exclude the 2 special tokens unless noted:

- Title: min 2, mean 6.8, max 18 tokens.
- Explanation: min 124, median 192, max 315. Title plus explanation: min 130, median 198, max 320.
- Sentences per entry: 4 to 13. Sentence tokens: min 2, max 79; none over 100.
- Title plus explanation over 250: 38 entries, 44 when the 2 special tokens are added. All of them fit in 2 chunks of at most 200. No entry is over 400, so none comes near the model's 512 limit.
- Splitter shapes: 99 decimals, 5 ellipses, 9 splits suppressed by a lowercase next word, 184 short capitalised words before a full stop and a capital (possible abbreviations), 276 explanations without a final end mark.
- 111 entries end with the "Tomorrow's picture:" teaser (ADR 0007 keeps it).

The shipped tokenizer file switches truncation and padding on at 250, so a count taken with it as shipped would cap every long entry without saying so.

## Decision

**Token counting**
- Every count uses the embedding model's own tokenizer and is in model-input tokens: the text plus the 2 special tokens. Every limit below is in these tokens.
- `tokenizer.json` is downloaded at run time from the model repository of ADR 0002, pinned to commit `b207367332321f8e44f96e224ef15bc607f4dbf0`. The builder checks its sha256 itself and fails on a mismatch. No copy is committed. The file is kept in the library's default cache; once cached, a build makes no network call for it. The first run on a new machine needs the network once.
- Truncation and padding are switched off after loading and checked to be off. The empty text must count exactly 2. A fixed invented sentence from the configuration must give its configured count (22) at every build.
- New dependencies, pinned exactly: `tokenizers` 0.23.3 and `huggingface-hub` 2.5.0.

**Where it runs (changes the step's original plan)**
- A full run and a `--cache` run prepare the tokenizer after the configuration checks and before the first NASA request, then chunk every entry after the entries are built.
- `--quick` only checks that the source works. It stops after the entries and prepares no tokenizer and chunks nothing. The log says so in its last line.

**Embedded text and titles**
- The first (or only) chunk of an entry is the title, a single space, then sentences. Later chunks hold sentences only. Sentences are joined by a single space. The date and `alt` are never embedded.
- A title is never split. A title over `title_max_tokens` (40) fails the build.

**Sentence splitting**
- A character scan of our own, with no regex and no dependency.
- A sentence ends at `.`, `?`, `!` or `…`, optionally followed by closing characters (`"`, `'`, `)`, `]` and the right curly quotes), then a space.
- No split when the next word starts with a lowercase letter. After opening characters (`"`, `'`, `(`, `[` and the left curly quotes), openers and spaces are skipped, and only a capital or a digit starts a sentence: a symbol or a lowercase letter does not. Named case: in the snapshot, bracketed notes after an end mark start lowercase or with a symbol; they stay with the sentence before them, which gives 5248 sentences instead of stage 0's 5278.
- `(raised-start)` and `(raised-end)` (ADR 0007) get no special handling. `(raised-end)` is not a closing character, so an end mark directly before it is not followed by a space and ends nothing. `(raised-start)` after an end mark and a space starts with an opener and then a lowercase letter, so it does not split either.
- A full stop inside a number is not followed by a space, so it never ends a sentence. The text after the last end mark is a sentence.
- Wrong splits, for example after an abbreviation, are accepted: they only move a border.
- The sentences joined by single spaces must equal the explanation exactly, or the build fails.

**Threshold and chunks**
- An entry whose embedded text (title, space, explanation) is at most `entry_threshold_tokens` (250) stays whole as one chunk. A longer entry is chunked, with `chunk_max_tokens` (200) per chunk:
  1. Chunk 1 is the title plus whole sentences from the start, as many as fit.
  2. If the sentences not yet covered do not fit in one chunk, a middle chunk starts at the first uncovered sentence and takes whole sentences forward, as many as fit. Middle chunks overlap nothing.
  3. If they fit, the last chunk takes them and then adds earlier sentences backwards, as many as fit. Only the last chunk overlaps, and only the chunk before it.
- No sentence is ever cut. A sentence that does not fit in a chunk (for chunk 1, together with the title) fails the build. There is no fallback.
- Placing uses each sentence's count, taken once. A chunk's size is 2 plus the raw counts of its parts, because the single space that joins two parts adds no token.
- The loop is bounded at one chunk per sentence. An entry over the threshold must give at least 2 chunks.
- Final checks, each failing the build: every sentence is in at least one chunk; no chunk is empty or over 200, recounted on the exact text that will be embedded; that recount equals the size used for placing.
- Failure messages name the date, numbers and token counts, never text.

**Settings**
- `title_max_tokens = 40`, `entry_threshold_tokens = 250` and `chunk_max_tokens = 200` are in `config/builder.toml` with the model pins (repository, commit, tokenizer sha256, self-check sentence and its count). The strict loader of ADR 0007 reads them. It fails when the title limit is not below the chunk limit, or when the chunk limit is above the threshold.

**Statistics**
Counts, sizes and dates only. Ties go to the earliest date, then the lowest chunk number; an empty group prints "none".
- Whole and chunked entries, the share chunked, entries by number of chunks, and vectors.
- Whole entries: min, median and max size, with dates. Chunks of chunked entries: the same, with date and chunk number.
- The longest title, in raw tokens, with its date.
- Sentence raw tokens over every sentence: min, median and max, with the dates of the smallest and the largest.
- The part shared by the last two chunks: min, median and max in raw tokens; its share of the entry's raw title plus raw explanation; the number of entries with half or more shared; the date of the entry with the most shared.

## What this replaces in ADR 0003
- "Entries that approach or pass the trained range (about 250 tokens) are split into chunks of about 200 tokens with an overlap of 30 to 40 tokens.": the threshold is 250 model-input tokens and a chunk is at most 200. There is no fixed overlap: only the last chunk overlaps the one before it, by as many whole sentences as fit.
- "The splitter respects sentence boundaries.": made exact by the splitting rules above.

The rest of ADR 0003 stands.

## What this replaces in ADR 0001
- "with a small overlap": the overlap of the last two chunks is not small. On the snapshot it is 22 to 122 raw tokens, median 97.

## Reasons
- Few entries are chunked, and all into 2 chunks: 44 of 679 on the snapshot replay, 723 vectors.
- Chunks filled to near 200 come near the size of whole entries (median 198), so every vector represents a similar amount of text. This is reasoning, not a measurement of search quality.
- Overlap costs nothing at output: chunks are merged by entry and the stored full explanation is returned (ADR 0003), so a sentence in two chunks is never shown twice.

## Properties from the measurements
- Sentence counts summed to the explanation count on all 679 entries: the recount check above; a test breaks the assumption with an invented counter.
- Longest sentence 79, none over the limit: the build fails on a sentence too large, tested with invented sentences, including one that fits alone but not with the title.
- Longest title 18: a title over 40 fails, tested at 40 and 41.
- All chunked entries give 2 chunks: the loop handles any number; tests cover 3 and 4 chunks and a last chunk that would have been a tiny tail.
- Decimals, ellipses, suppressed splits, no final end mark, possible abbreviations: one test per shape with invented text. Wrong splits at abbreviations are accepted, because they only move a border.
- The teaser: not treated specially, because ADR 0007 leaves its removal to the evals.
- The model files state 512 while the shipped tokenizer truncates at 250: not checked here; Step 1.3 verifies which limit the embedding step applies.

The snapshot replay printed: 635 whole, 44 chunked, all into 2 chunks, 723 vectors; whole entries 132 to 250 tokens; chunks 149 to 200; shared part 22 to 122 raw tokens, 7.1% to 48.4% of the entry; no entry with half or more shared.

## Alternatives considered
- Fixed chunks of about 200 tokens with 30 to 40 tokens of overlap (ADR 0003): rejected; chunks of a fixed token size cut sentences, and overlap costs nothing at output, so the last chunk takes as much as fits.
- Balanced chunks with no overlap: rejected. On the 38 entries the two halves were 108 to 174 tokens, well under the size of a whole entry.
- Balanced chunks with one whole sentence of overlap: rejected for the same reason; the chunks stay under-filled.
- Fill, with a sentence that does not fit cut and repeated whole in the next chunk: rejected; no sentence is cut.
- Cut to fit within a band around the average plus a buffer: rejected; no sentence is cut.
- A separate title vector with a weight: rejected for the title inside the first chunk.
- The title in every chunk: rejected for the title in the first chunk only.
- No title in the vectors: rejected for the title inside the first chunk.
- Cutting a long sentence at word boundaries instead of failing: rejected; no sentence over the limit was seen, so a failure is the whole policy and no fallback is needed.

## Consequences
- The index holds about 723 vectors for 679 entries on the current window.
- The three limits are chunk parameters: Step 1.3 writes them to the manifest, and changing one needs a new ADR (`AGENTS.md`).
- The validator (Step 1.4) checks chunk sizes against 200.
- A build needs the network once per machine for the tokenizer file.
- Open items, each settled where named:
  - Which sequence limit the embedding step applies, 512 or 250: Step 1.3.
  - Whether this chunking helps retrieval: the evals.
  - Whether the title and the explanation in one text is the best embedded text: the evals.
  - Whether to remove the teaser: the evals (ADR 0007).
