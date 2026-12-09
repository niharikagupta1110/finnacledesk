# Execution Plan - Module 2

## Files to Add or Change

### 1. `build_index.py` - Add `split_into_rules()` implementation
**What changes:** Fill the `split_into_rules()` function (currently raises `NotImplementedError`).

**What it does:** 
- Use `RULE_ID_PATTERN` to find all rule headings in the cleaned handbook text
- Extract rule_id and title from each match
- Extract text from end of one heading to start of the next (or end of file)
- Normalize whitespace in titles
- Return list of dicts with `rule_id`, `title`, `text`, and `full_content`

**Why:** This parses the handbook into 12 searchable passages that get embedded and stored in Chroma.

---

### 2. `handbook_search.py` - Add `search()` implementation
**What changes:** Fill the `search()` function (currently raises `NotImplementedError`).

**What it does:**
- Call `embed_question()` to get the query vector
- Call `open_collection()` to get the Chroma collection
- Query the collection with the vector, requesting TOP_K results
- For each result, calculate score as `max(0.0, min(1.0, 1 - distance))`
- Return list of dicts with `rule_id`, `title`, `text`, `source`, and `score`

**Why:** This finds the 5 most relevant handbook rules for any question using vector similarity.

---

### 3. `handbook_search.py` - Add `found_rule_ids()` implementation
**What changes:** Fill the `found_rule_ids()` function (currently raises `NotImplementedError`).

**What it does:**
- Use regex `RULE_ID` to find all rule IDs mentioned in the reply text
- Filter to keep only IDs that appear in the passages list (check each passage's `rule_id`)
- Deduplicate while preserving order (each ID appears once, at first mention)
- Return the filtered list

**Why:** This prevents made-up rule IDs from appearing as sources in the UI.

---

## Tests to Write

**No new test files needed.** The locked test file `tests/test_module2.py` already validates all three functions with:
- Unit tests using a fake embedder and throwaway Chroma collection (no API key)
- Checks for 12 rules, correct field structure, score calculation, and filtering logic

We'll run the existing tests to verify the implementation.

---

## Tests to Run

After implementing the three functions:

1. **Unit tests:** `uv run pytest tests/test_module2.py` (live test will be skipped)
2. **Build index:** `uv run build_index.py` (should end with "Rules indexed: 12")
3. **CLI - real rule:** `uv run ask.py "What is my meal limit?" --as E012` (should cite FIN-001)
4. **CLI - fake rule:** `uv run ask.py "What does rule FIN-099 say?" --as E012` (no citation for FIN-099)
5. **Full system check:** `uv run check.py` (all PASS)

---

## What We Will NOT Do

- **Do not change:** The download logic, embedding generation, Chroma storage in `build_index.py`
- **Do not change:** `open_collection()` or `embed_question()` in `handbook_search.py`
- **Do not change:** `handler.py`, `main.py`, `ui/` folder, or the locked test file
- **Do not add:** New dependencies (chromadb stays at 1.5.9 as pinned)
- **Do not add:** Extra configuration, caching, or performance optimizations
- **Do not add:** User stories (not required for this module per the prompt)

---

## Order of Work

1. **First:** Implement `split_into_rules()` in `build_index.py`
   - This unblocks building the index
   - Can be tested immediately with the unit test

2. **Second:** Implement `search()` in `handbook_search.py`
   - Requires the index to exist for integration testing
   - Unit test uses fake index, so can test logic first

3. **Third:** Implement `found_rule_ids()` in `handbook_search.py`
   - Pure Python function, no dependencies
   - Can test with mocked data before full integration

4. **Finally:** Build the index and run all integration tests through CLI and check.py

---

## Estimated Scope

**Lines of code:** ~40-50 lines total across the three functions  
**Complexity:** Low - mostly string parsing, list operations, and calling existing helpers  
**Risk areas:** 
- Regex pattern matching for rule boundaries
- Chroma query result format (need to inspect the actual structure)
- Edge cases in score calculation and ID filtering
