# Requirements Verification Questions - Module 2

Before writing the requirements, I need your answers to these design questions. Each has options A to D, and a last option "Other (please describe)". I've marked my recommended option and explained why in one sentence.

---

## Question 1: What happens when a rule heading has extra whitespace?

The handbook has headings like `### **FIN-001 Meals**`. If a rule had extra spaces, say `### **FIN-003  Submission deadline**` (two spaces), how should `split_into_rules()` handle it?

**Options:**
- A. Keep the spaces in the title exactly as they appear
- B. Normalize whitespace in the title (replace multiple spaces with one)
- C. Strip leading/trailing spaces but keep internal spaces as-is
- D. Fail with an error

**Recommended:** B - Normalize whitespace in the title  
**Reason:** The title appears in citations and search results, so normalizing it makes the output cleaner and consistent.

[Answer]: B - Normalize whitespace in the title

---

## Question 2: What should `search()` return when the index is empty?

If `open_collection()` returns an empty collection (zero rules indexed), what should `search()` return?

**Options:**
- A. An empty list `[]`
- B. Raise an exception
- C. Return a list with a single dict explaining the index is empty
- D. This situation cannot happen in normal use

**Recommended:** A - An empty list  
**Reason:** The handler already checks if passages exist before showing citations, so an empty list lets the desk fall back to Gemini's memory gracefully.

[Answer]: A - An empty list

---

## Question 3: How should the score be clamped?

Chroma returns a cosine distance. The score is `1 - distance`. If the distance is negative or greater than 1 (which shouldn't happen but could in edge cases), how should the score be clamped?

**Options:**
- A. `max(0.0, min(1.0, score))` - clamp to [0, 1]
- B. Raise an exception if distance is out of range
- C. Leave the score as-is (possibly negative or >1)
- D. Set score to 0.0 if distance is out of range

**Recommended:** A - Clamp to [0, 1]  
**Reason:** This handles any numerical edge cases gracefully and matches the test's expectation that scores are between 0 and 1.

[Answer]: A - Clamp to [0, 1]

---

## Question 4: What if the reply mentions a rule ID multiple times?

If Gemini's reply says "Per FIN-001, meals are covered (FIN-001)", should `found_rule_ids()` include FIN-001 once or twice?

**Options:**
- A. Include it once (deduplicate)
- B. Include it twice (every mention)
- C. Include it once, at the position of its first mention
- D. Include it once, at the position of its last mention

**Recommended:** C - Include it once, at first mention  
**Reason:** The citations list shows each rule once, and the order matters for ranking sources by relevance.

[Answer]:C - Include it once, at first mention

---

## Question 5: What if Chroma's query returns fewer than TOP_K results?

If the index has 12 rules but Chroma's query returns only 8 results (can happen with some configurations), what should `search()` return?

**Options:**
- A. Return all 8 results (fewer than TOP_K is fine)
- B. Pad with empty dicts to reach TOP_K
- C. Raise an exception
- D. Query again with different parameters

**Recommended:** A - Return all results (fewer than TOP_K is fine)  
**Reason:** Chroma controls how many results come back; we take what we get up to TOP_K.

[Answer]: A - Return all results (fewer than TOP_K is fine)  

---

## Question 6: Should `split_into_rules()` validate that exactly 12 rules are found?

The handbook has 12 rules. Should the function check this and raise an error if the count is wrong?

**Options:**
- A. Yes, raise an error if count != 12
- B. No, return whatever rules are found (could be 0 to N)
- C. Log a warning but continue
- D. Only validate in production, not in tests

**Recommended:** B - Return whatever rules are found  
**Reason:** `build_index.py`'s main() already checks and exits if no rules are found, so validation lives there, not in the parsing function.

[Answer]: B - Return whatever rules are found

---

## Assumptions I'm making

Please confirm these are correct:

1. **Rule headings are well-formed:** Every rule heading matches the `RULE_ID_PATTERN` exactly (### **ID Title**), so no special error handling for malformed headings is needed.

2. **Rule text is everything between headings:** A rule's text starts right after its heading line and ends at the next `###` heading (or end of file). It includes blank lines and all Markdown formatting.

3. **The handbook file is UTF-8:** All text operations assume UTF-8 encoding, matching how `build_index.py` saves and loads the file.

4. **Chroma distance metric is cosine:** The collection uses `{"hnsw:space": "cosine"}` as set in `build_index.py`, so the distance value is a cosine distance.

5. **TOP_K is a constant:** The value 5 is used directly from `handbook_search.py`; no need to make it configurable for Module 2.

6. **found_rule_ids() is case-sensitive:** Rule IDs are uppercase (FIN-001), and matching is exact (FIN-001 matches, but fin-001 or Fin-001 do not).

Please review and answer the questions above, and confirm or correct these assumptions.
