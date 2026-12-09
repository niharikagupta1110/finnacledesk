# Code Generation Plan - Module 2

## Step 1: Implement `split_into_rules()` in `build_index.py`
- [x] Use `finditer()` on `RULE_ID_PATTERN` to find all rule headings with their positions
- [x] For each match, extract `rule_id` (group 1) and `title` (group 2)
- [x] Normalize whitespace in title using `' '.join(title.split())`
- [x] Calculate text boundaries: from end of current heading line to start of next heading (or end of file)
- [x] Extract text substring, strip leading/trailing whitespace
- [x] Build `full_content` as `f"{rule_id} {title}\n\n{text}"`
- [x] Return list of dicts with all four fields: `rule_id`, `title`, `text`, `full_content`
- [x] Run `uv run pytest tests/test_module2.py::test_the_handbook_splits_into_its_12_rules` to verify

---

## Step 2: Implement `search()` in `handbook_search.py`
- [x] Call `embed_question(question)` to get the query embedding vector
- [x] Call `open_collection()` to get the Chroma collection
- [x] Call `collection.query(query_embeddings=[embedding], n_results=TOP_K)` to search
- [x] Extract `ids`, `distances`, and `metadatas` from the query result
- [x] For each result index, build a dict with:
  - `rule_id`, `title`, `text`, `source` from `metadatas[0][i]`
  - `score` calculated as `max(0.0, min(1.0, 1.0 - distances[0][i]))`
- [x] Return the list of passage dicts
- [x] Run `uv run pytest tests/test_module2.py::test_the_closest_rule_comes_first` to verify

---

## Step 3: Implement `found_rule_ids()` in `handbook_search.py`
- [x] Use `RULE_ID.findall(reply)` to extract all rule IDs mentioned in the reply
- [x] Build a set of rule IDs from passages: `{p["rule_id"] for p in passages}`
- [x] Filter the found IDs to keep only those in the passages set
- [x] Deduplicate while preserving order using a seen set and list comprehension
- [x] Return the filtered, deduplicated list
- [x] Run `uv run pytest tests/test_module2.py::test_only_rule_ids_the_search_found_are_kept` to verify

---

## Step 4: Build the handbook index
- [x] Run `uv run build_index.py`
- [x] Verify output ends with "Rules indexed: 12"
- [x] Check that `chroma_data/` directory is created

---

## Step 5: Run full test suite
- [x] Run `uv run pytest tests/test_module2.py` (all tests should pass, live test skipped)
- [x] Verify the summary line shows all tests passed

---

## Step 6: Test through CLI with real questions
- [x] Run `uv run ask.py "What is my meal limit?" --as E012`
- [x] Verify the response includes FIN-001 in citations
- [x] Verify citations list only contains rules mentioned in the reply
- [x] Run `uv run ask.py "What does rule FIN-099 say?" --as E012`
- [x] Verify FIN-099 does NOT appear in citations (even if mentioned in reply text)

---

## Step 7: Run system check
- [x] Run `uv run check.py`
- [x] Verify all checks pass

---

## Implementation Notes

**For `split_into_rules()`:**
- The regex `RULE_ID_PATTERN` matches headings like `### **FIN-001 Meals**`
- Use `match.start()` and `match.end()` to find text boundaries
- The last rule's text extends to `len(text)` since there's no next heading

**For `search()`:**
- Chroma's `query()` returns a dict with structure: `{'ids': [[...]], 'distances': [[...]], 'metadatas': [[...]]}`
- The double nesting is because Chroma supports batch queries; we use `[0]` to get the first (only) query's results
- Handle the case where fewer than TOP_K results are returned (just return what we get)

**For `found_rule_ids()`:**
- The regex `RULE_ID` is already defined in `handbook_search.py` as `r"\b[A-Z]+-\d{3}\b"`
- Preserve order by iterating through the found IDs, not the passages
- Deduplication pattern: `seen = set(); [id for id in found_ids if id in passage_ids and not (id in seen or seen.add(id))]`
