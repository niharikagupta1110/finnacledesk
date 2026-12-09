# Requirements - Module 1: Gemini API Call

## Goal
Implement `call_gemini(message_text, system_instruction)` in `gemini_client.py` to send user questions to Google's Gemini AI model and return the response with accurate token counts and timing. This function must be reliable (retry on failures) and observable (track costs through LangSmith).

## Functional Requirements

### FR1: Call Gemini with correct parameters
The function creates a Gemini client with the API key from the environment (`GEMINI_API_KEY`), then calls `client.models.generate_content()` with:
- `model`: the constant `MODEL_NAME` (gemini-3.5-flash-lite)
- `contents`: the user's message text
- `config`: a `GenerateContentConfig` object with the system instruction

**Test:** `test_it_sends_the_question_and_the_instruction` verifies the model name, message text, and system instruction are passed correctly.

### FR2: Return response with real token counts
The function reads Gemini's response and extracts:
- `reply`: the generated text from `response.text`, or an empty string if there is no text
- `usage_metadata`: a dict with `input_tokens`, `output_tokens`, and `total_tokens`, read from the response's `usage_metadata.prompt_token_count`, `candidates_token_count`, and `total_token_count`
- `duration`: the total seconds the call took (measured from start to finish, including any retries)

**Test:** `test_it_returns_the_answer` checks the reply text. `test_it_returns_the_real_token_counts` verifies the token counts match Gemini's response (12 input, 5 output, 17 total in the fake client). `test_it_reports_how_long_the_call_took` checks that duration is a number >= 0.

### FR3: Retry on failure
If the Gemini call raises any exception, the function retries. It makes at most 3 attempts in total, waiting exponentially between attempts (1 second, then 2 seconds, capped at 4 seconds). After 3 failed attempts, it raises `GeminiAPIError("Gemini API call failed after 3 attempts")`.

**Test:** `test_a_failure_is_retried` checks that one failure is retried and the second attempt succeeds. `test_it_gives_up_after_three_attempts` verifies that exactly 3 attempts are made before raising `GeminiAPIError`.

### FR4: Track calls in LangSmith
The existing `@traceable` decorator above the function sends each call to LangSmith as an LLM step, including the model name, token counts, and calculated cost. The function returns `usage_metadata` in the dict so the decorator can extract the token counts.

**Test:** Integration test with LangSmith (manual verification through LangSmith dashboard). The live test `test_live_gemini_answers` calls the real API and returns real token counts.

## Guardrails

### G1: Never expose the API key
The API key is read from the `.env` file through `os.getenv("GEMINI_API_KEY")`. The function never prints, logs, or writes the key to any file. The key check at Finish stage scans staged files for leaked keys.

**Enforcement:** Code review and automated key check (`git diff --cached --name-only | xargs grep -lsE "AIza[0-9A-Za-z_-]{30}|lsv2_[a-z]{2}_"`).

### G2: Never fabricate token counts
Token counts come directly from `response.usage_metadata`. The function does not estimate, calculate, or invent them. If the response lacks token counts, the function should fail (raising an exception) rather than returning made-up numbers.

**Enforcement:** Test `test_it_returns_the_real_token_counts` asserts the exact counts from the fake response. Code review ensures no hardcoded or calculated token values.

### G3: Preserve existing integrations
The function keeps the `@traceable` line unchanged and does not modify `MODEL_NAME`, `GeminiAPIError`, or any other given code in `gemini_client.py`. It does not change `handler.py`, `main.py`, `ask.py`, `check.py`, or the locked test file.

**Enforcement:** Execution plan limits changes to `gemini_client.py` only. Checklist verifies no given files are modified.

## Testing

- **Unit tests:** All tests in `tests/test_module1.py` pass (the live test is skipped unless `RUN_LIVE=1`)
- **CLI test:** `uv run ask.py "What is FinnacleDesk?" --as E012` prints a JSON response with a reply and usage showing input_tokens, output_tokens, total_tokens > 0
- **Integration test:** `uv run check.py` passes all 7 checks, including the chat endpoint test that calls `handle()` which calls `call_gemini()`
