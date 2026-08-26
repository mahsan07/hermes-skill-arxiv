# How arXiv Works

Search arXiv papers by keyword, author, category, or ID and return source-linked results.

![Detailed systems blueprint for arXiv](../assets/system-blueprint.png)

## Stages

### 1. Translate topic author or ID into a query

**Primary surface:** `Research question`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 2. Fetch metadata from arXiv

**Primary surface:** `arXiv query syntax`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 3. Normalize titles authors dates and categories

**Primary surface:** `Paper metadata API`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 4. Rank by relevance and recency

**Primary surface:** `Relevance filter`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 5. Retain canonical paper and PDF links

**Primary surface:** `Source-linked results`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 6. Return a cited reading shortlist

**Primary surface:** `Source-linked results`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.

## Failure handling

- **Authorization failure:** do not probe credentials or broaden access; report the missing authority.
- **Target ambiguity:** stop before mutation and request the minimum identifying information.
- **Tool or service failure:** retain error evidence, retry only safe transient failures, and cap retries.
- **Verification failure:** classify the run as incomplete even when the preceding operation returned success.

## Completion evidence

The handoff should contain the original request, inspection state, preview or plan, exact execution result, direct verification, and a final receipt naming limitations and withheld actions.
