# How arXiv Works

The visuals on this page are static SVGs, so they render directly on GitHub on phones and desktop browsers. Each one is generated from a model specific to this skill.

## System architecture

![Detailed system map for arXiv](../assets/system-map.svg)

### Components

- **1. Research question:** participates in translate topic author or id into a query.
- **2. arXiv query syntax:** participates in fetch metadata from arxiv.
- **3. Paper metadata API:** participates in normalize titles authors dates and categories.
- **4. Relevance filter:** participates in rank by relevance and recency.
- **5. Source-linked results:** participates in retain canonical paper and pdf links.

## Actor and data sequence

![Actor and data sequence for arXiv](../assets/operation-sequence.svg)

### 1. Translate topic author or ID into a query

**Primary surface:** `Research question`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 2. Fetch metadata from arXiv

**Primary surface:** `arXiv query syntax`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 3. Normalize titles authors dates and categories

**Primary surface:** `Paper metadata API`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 4. Rank by relevance and recency

**Primary surface:** `Relevance filter`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 5. Retain canonical paper and PDF links

**Primary surface:** `Source-linked results`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 6. Return a cited reading shortlist

**Primary surface:** `Research question`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.

## Example output shape

![Illustrative output for arXiv](../assets/example-output.svg)

The example is a visual contract: a real run may look different, but it should expose comparable state, provenance, and verification information. It is not presented as evidence of a live external action.

## Decision and stop conditions

![Decision guide for arXiv](../assets/decision-guide.svg)

The workflow stops when the target is ambiguous, the relevant surface is unavailable or unauthorized, or the final artifact cannot be checked. A logged-in session or successful tool call is not by itself proof that the requested outcome is complete.

## Verification checklist

- Confirm every component shown in the system map exists in the target environment.
- Trace the actor sequence using actual tool output or artifact state.
- Compare the result with the example-output information contract.
- Re-read or reopen the final artifact instead of trusting an attempt message.
- Report omitted stages, unsupported capabilities, and remaining human decisions.
