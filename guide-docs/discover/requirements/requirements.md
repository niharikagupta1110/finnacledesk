# Requirements - Module 2: Retrieval-Augmented Generation (RAG)

## Goal

Enable FinnacleDesk to answer Finance questions using the company's handbook instead of Gemini's general knowledge. The desk searches for relevant handbook rules, provides them as context to Gemini, and shows only rules that the search actually found as sources—never made-up rule IDs.

## Functional Requirements

### FR1: Parse handbook into searchable rules
**What:** Split the Finance handbook into 12 individual rule passages, each containing its rule ID, title, text, and full content for embedding.

**How it works:** The function `split_into_rules()` uses the pattern `### **[RULE-ID] Title**` to identify rules. Each rule's text runs from the end of its heading to the start of the next heading (or end of file). The function returns a list of dicts with:
- `rule_id`: e.g., "FIN-001"
- `title`: e.g., "Meals" (with whitespace normalized)
- `text`: the rule's content (everything between this heading and the next)
- `full_content`: formatted as `"{rule_id} {title}\n\n{text}"` (this is what gets embedded)

**Test:** Parse the saved handbook and confirm 12 rules are returned, each with all four fields. Check that FIN-001's text contains "2,500" (the meal limit) but not "FIN-003" (proving the text stops at the next heading).

---

### FR2: Search for relevant rules by meaning
**What:** Given a question, return the 5 most relevant handbook rules using vector similarity (embeddings and cosine distance).

**How it works:** The function `search()` embeds the question using Gemini's embedding model (task type `RETRIEVAL_QUERY`), queries the Chroma collection (cosine similarity), and returns up to TOP_K=5 passages, best match first. Each result includes:
- `rule_id`, `title`, `text`, `source`: from Chroma metadata
- `score`: relevance from 0 to 1, calculated as `1 - distance`, clamped to [0, 1]

**Test:** With a fake embedder pointing to FIN-003, search for "How many days do I have to claim?" and confirm FIN-003 comes first with a score above 0.99. Confirm all scores are between 0 and 1, and results are sorted best-first.

---

### FR3: Show only real rule IDs as sources
**What:** Extract rule IDs that Gemini mentions in its reply, keeping only IDs the search actually found, in the order the reply first mentions them.

**How it works:** The function `found_rule_ids()` uses a regex (`\b[A-Z]+-\d{3}\b`) to find rule IDs in the reply text, filters to keep only IDs present in the search passages, and deduplicates (each ID appears once, at first mention).

**Test:** If the search found FIN-001 and FIN-003, and the reply says "Per FIN-099 and FIN-001, meals are covered (FIN-001)", the function returns `["FIN-001"]` only—FIN-099 (made-up) and the duplicate FIN-001 are excluded. Confirm that `handler.py` shows only FIN-001 as a citation when this happens.

---

## Guardrails

### G1: No secrets in code or logs
**Risk:** API keys could leak into version control or logs.

**Prevention:** 
- Keys stay in `.env` only
- Never print, log, or display key values
- Before commit, run: `git diff --cached --name-only | xargs grep -lsE "AIza[0-9A-Za-z_-]{30}|lsv2_[a-z]{2}_"` (must find nothing)

**Test:** The key check on staged files returns no results.

---

### G2: Made-up rule IDs never shown as sources
**Risk:** Gemini could cite a non-existent rule (e.g., FIN-099), misleading users who trust the sources.

**Prevention:** `found_rule_ids()` filters the reply's IDs against the search's actual passages. Only IDs the search found are returned.

**Test:** Ask "What does rule FIN-099 say?" and confirm FIN-099 does not appear in the citations list, even if Gemini mentions it in the reply text.

---

### G3: Rule text boundaries are correct
**Risk:** If a rule's text includes the next rule's content, users get wrong information for that rule ID.

**Prevention:** `split_into_rules()` stops each rule's text at the next `###` heading (or end of file), using a regex to find heading boundaries.

**Test:** Confirm FIN-001's text contains "2,500" but not "FIN-003", proving the text stops at the next rule.

---

## Testing Strategy

1. **Unit tests (locked):** `tests/test_module2.py` validates all three functions using a saved handbook, fake embedder, and throwaway Chroma collection—no API key needed.

2. **Build test:** `uv run build_index.py` must end with "Rules indexed: 12", confirming the handbook parses correctly and all rules are embedded.

3. **CLI tests:** 
   - `uv run ask.py "What is my meal limit?" --as E012` must cite FIN-001
   - `uv run ask.py "What does rule FIN-099 say?" --as E012` must show no citation for FIN-099

4. **Integration test:** `uv run check.py` validates the entire system including the handbook index.

---

## What This Module Does NOT Do

- **Multi-turn conversation:** History is loaded but not used (Module 3)
- **Confidence tuning:** The 0.7 threshold for "verified" vs "partial" is fixed
- **Index versioning:** No tracking of when the index was last rebuilt
- **Query expansion:** No synonym handling or query rewriting
- **Hybrid search:** No keyword search, only vector similarity

---

## Success Criteria

The module is complete when:

1. ✅ `uv run pytest tests/test_module2.py` passes (live test skipped)
2. ✅ `uv run build_index.py` ends with "Rules indexed: 12"
3. ✅ `uv run ask.py "What is my meal limit?" --as E012` cites FIN-001
4. ✅ `uv run ask.py "What does rule FIN-099 say?" --as E012` shows no citation for FIN-099
5. ✅ `uv run check.py` passes every line
