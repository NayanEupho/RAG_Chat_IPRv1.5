# Future Enhancement: Citation Robustness for Smaller vLLM Models

## Summary

When the main model is served through vLLM/LiteLLM as `qwen2.5-7b`, tagged RAG queries can sometimes return answers without inline chunk citations, or return citations in a format that the chat UI does not convert into clickable source links. This is mainly a model instruction-following issue, exposed by the weaker 7B model, plus a smaller frontend parser robustness issue.

The existing citation pipeline works well when the model emits citations in the expected format:

```text
Document-grounded claim [1].
Document-grounded claim supported by multiple chunks [1] [2].
```

The production goal is to improve citation reliability without adding extra LLM calls, without changing retrieval behavior, without hurting retrieval/answer accuracy, and without materially increasing TTFT.

## Observed Behavior

With stronger models like `qwen3.6:35b-a3b-q8_0`, RAG responses usually follow the citation instruction and include inline citations such as `[1]` or `[1] [2]`.

With `qwen2.5-7b` through vLLM/LiteLLM, especially on tagged document queries, the model may:

- Answer from retrieved chunks but omit citations entirely.
- Use unsupported citation forms such as `[1, 2]`, `[1-3]`, or a separate source list.
- Produce citation numbers that do not correspond cleanly to the returned source array.
- Produce valid-looking citations that remain plain text because the frontend parser does not recognize where Markdown placed them.

The backend still returns the retrieved source chunks in the stream end metadata. The problem is that the generated text itself is not always citation-compliant, and the current UI only hyperlink-converts a narrow citation shape.

## Current Backend Citation Flow

The retrieval node returns formatted source envelopes for the selected chunks. Each retrieved chunk is converted into a text block with metadata such as:

```text
[Source: Qlora_Paper.pdf]
[DocType: general]
[Parser: unknown]
[ChunkKind: section]
[Section: Intro]
[SectionPath: Intro]
[ChunkIndex: 0]

chunk text...
```

The generator then wraps selected retrieved chunks in a numbered context block:

```text
[1] Retrieved chunk 1
<source envelope and chunk text>

[2] Retrieved chunk 2
<source envelope and chunk text>
```

The static generator system prompt instructs the model to cite document-grounded claims:

```text
CITATIONS: When answering from <docs>, add inline numeric citations like [1] or [2] after document-grounded claims. The citation number must refer to the retrieved chunk order shown in <docs>. Do not cite general guidance or inference unless it is explicitly tied to a retrieved chunk.
```

For tagged RAG queries, the prompt also includes targeted-document context, for example:

```text
[IMPORTANT] The user specifically requested info from: Qlora_Paper.pdf.
```

This means tagged and non-tagged RAG use the same core citation mechanism. The tagged path is not missing source numbering at the backend level.

## Current Frontend Citation Parsing

The chat UI renders assistant output through `ReactMarkdown`. For paragraph and list item nodes, it scans plain text children and splits on citation tokens matching:

```regex
\[\d+\]
```

When a match is found, the UI maps the citation number to the source list returned by the backend:

```text
[1] -> sources[0]
[2] -> sources[1]
[3] -> sources[2]
```

If the matching source exists, the UI replaces the text citation with a clickable inline citation button that opens the corresponding retrieved chunk in the source modal.

This works for:

```text
This claim is supported by the document [1].
This claim is supported by multiple chunks [1] [2].
[1] The document states this.
```

The citation does not have to be at the end of a line, and it does not have to appear before the full stop. It only needs to be emitted as a plain text token in the exact `[number]` shape. For multiple citations, spaced tokens are safest:

```text
[1] [2]
```

Adjacent citations without a space are risky:

```text
[1][2]
```

Markdown can interpret `[1][2]` as a reference-style link pattern instead of two separate citation tokens.

## Current Parser Limitations

The current parser is intentionally simple and low overhead, but it is strict. It does not reliably handle:

- Combined citations: `[1, 2]`
- Citation ranges: `[1-3]`
- Adjacent citations: `[1][2]`
- Parentheses-only citations: `(1)`
- Source-list style citations: `Sources: 1, 2`
- Footnote/reference definitions: `[1]: source text`
- Citations nested inside Markdown nodes such as bold text, headings, tables, links, blockquotes, or code
- Out-of-range citations, such as `[7]` when only five source chunks were returned

This means a model can visibly output `[1] [3]`, but if Markdown transforms the surrounding content into a nested React node that the current parser does not scan, the citation can remain plain text.

## Root Cause

There are two root causes:

1. Model compliance weakness with `qwen2.5-7b`.

The backend already supplies numbered chunks and citation instructions. When the model omits citations entirely, this is primarily because the smaller 7B model is less reliable at strict formatting and citation discipline than `qwen3.6:35b-a3b-q8_0`.

2. Frontend parser narrowness.

When citations are present but do not become clickable, the issue is usually the frontend parser. It only handles exact plain-text `[number]` tokens in paragraph/list item text children.

This is not a retrieval issue as long as the backend stream metadata contains the expected `sources` array and the source chunks correspond to the retrieved evidence.

## Production-Safe Fix Options

### Option 1: Strengthen the static system prompt

Add a short, explicit citation format rule to the existing generator system prompt:

```text
CITATION FORMAT RULE: Every factual claim based on retrieved chunks must end with citations. Use only [1] or [1] [2]. Do not use [1,2], [1-2], [1][2], footnotes, source lists, or unnumbered citations.
```

This is the lowest-risk backend change because:

- It does not add another model call.
- It does not change retrieval.
- It does not change source metadata.
- It only adds a small static prompt segment, so TTFT impact should be negligible.
- It preserves prompt/prefix caching better than dynamic citation repair prompts.

This will improve `qwen2.5-7b` behavior but will not make it as reliable as a stronger model.

### Option 2: Improve frontend citation parsing

Keep the current `[1]` and `[1] [2]` behavior, but add support for common safe variants:

```text
[1, 2] -> [1] [2]
[1-3]  -> [1] [2] [3]
[1][2] -> [1] [2]
```

The parser should:

- Validate every citation number against the available `sources` array.
- Ignore out-of-range citation numbers instead of creating broken links.
- Avoid parsing citations inside code blocks.
- Traverse nested Markdown children where safe, so citations inside bold/list/table text can still become clickable.
- Preserve existing visual behavior and source modal behavior.

This change is frontend-only and should not affect backend TTFT, retrieval, ingestion, or model behavior.

### Option 3: Deterministic backend fallback

If a RAG response has non-empty sources but zero inline citations, append a compact fallback line:

```text
Sources: [1] [2]
```

This should be treated as a safety net, not as the primary solution. It ensures the user can open sources, but it does not provide claim-level citation precision. It should only run when:

- final intent is RAG,
- source chunks exist,
- the generated response contains no valid citation tokens.

This is deterministic and low latency, but less semantically precise than model-generated inline citations.

### Option 4: Avoid LLM-based citation repair

Do not add a second LLM call to rewrite or repair citations on the hot path. It would:

- Increase TTFT or total response latency.
- Create another chance for model hallucination.
- Make prompt/prefix caching less stable.
- Add operational complexity for a problem that can mostly be handled by prompt tightening and deterministic parsing.

## Recommended Fix Path

Use a two-step production-safe approach:

1. Tighten the static citation instruction in the generator prompt.

This targets the qwen2.5-7B compliance problem with minimal latency impact.

2. Improve frontend citation parsing.

This makes the UI robust to common citation variants without touching retrieval or generation latency.

Add the deterministic backend fallback only if real production traces still show uncited RAG answers after the first two changes.

## Testing Requirements

Backend tests:

- Verify the generator prompt contains the strict citation format rule.
- Verify RAG prompt shape remains stable when session memory is disabled.
- Verify no retrieval-layer behavior changes.
- Run `ruff check`.

Frontend tests:

- Verify `[1]` becomes a clickable citation.
- Verify `[1] [2]` becomes two clickable citations.
- Verify `[1, 2]` can be normalized if parser support is added.
- Verify `[1-3]` can be expanded if parser support is added.
- Verify out-of-range citations remain safe and do not open invalid sources.
- Verify code blocks are not citation-parsed.

Runtime checks:

- Run TTFT tests before and after prompt/parser changes.
- Confirm no meaningful TTFT regression.
- Run semantic/context tests with `qwen2.5-7b` and `qwen3.6:35b-a3b-q8_0`.
- Manually test tagged RAG queries and non-tagged RAG queries.

## Constraints

Any production implementation must preserve:

- Current retrieval accuracy.
- Current response accuracy.
- Current source metadata format.
- Current chat streaming flow.
- Current prompt/prefix caching behavior as much as possible.
- Current TTFT targets, with no extra LLM call on the hot path.
- Existing ingestion, admin dashboard, SAML, and session persistence behavior.

