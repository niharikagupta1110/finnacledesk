# Code Generation Plan - Module 1: Gemini API Call

## File: `gemini_client.py`

### Step 1: Set up timing wrapper
- [x] Record start time using `time.time()` at the beginning of the function
- [x] This captures the total duration including all retries and waits

**Why:** We need to measure how long the employee actually waits for an answer, including any retry delays.

### Step 2: Define the inner function that makes the API call
- [x] Create a nested function (e.g., `_make_call()`) that contains the actual Gemini API logic
- [x] This function will be decorated with tenacity's `@retry` decorator

**Why:** Tenacity's retry decorator needs a function to wrap. We separate the retry logic from the timing logic so duration includes retry waits.

### Step 3: Add tenacity retry decorator to inner function
- [x] Apply `@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=1, max=4))` decorator
- [x] Import already exists at top of file

**Why:** This gives us automatic retry with 3 attempts total and exponential backoff (1s, 2s, 4s max).

### Step 4: Create Gemini client inside inner function
- [x] Use `genai.Client(api_key=os.getenv("GEMINI_API_KEY"))`
- [x] The key comes from environment (loaded by dotenv at module level)

**Why:** Each attempt gets a fresh client. If the API key is missing or wrong, this will fail naturally.

### Step 5: Call Gemini API with correct parameters
- [x] Call `client.models.generate_content()`
- [x] Pass `model=MODEL_NAME`
- [x] Pass `contents=message_text`
- [x] Pass `config=types.GenerateContentConfig(system_instruction=system_instruction)`

**Why:** This matches the exact API signature specified in the rules and expected by the tests.

### Step 6: Extract response text
- [x] Get text from `response.text`
- [x] Handle case where text might be empty by using `getattr(response, "text", "")` or similar

**Why:** Gemini might return a response with no text; we return empty string per FR2.

### Step 7: Extract token counts from response metadata
- [x] Read `response.usage_metadata.prompt_token_count` → `input_tokens`
- [x] Read `response.usage_metadata.candidates_token_count` → `output_tokens`
- [x] Read `response.usage_metadata.total_token_count` → `total_tokens`
- [x] Build dict: `{"input_tokens": ..., "output_tokens": ..., "total_tokens": ...}`

**Why:** These are the real counts that Gemini charges for. LangSmith reads these for cost tracking.

### Step 8: Return response from inner function
- [x] Return dict with `reply` (the text) and `usage_metadata` (the token dict)

**Why:** The inner function returns the successful Gemini response data for the outer function to add timing to.

### Step 9: Call inner function and handle retry exhaustion
- [x] Wrap the inner function call in a try-except block
- [x] Catch `tenacity.RetryError` (raised when all 3 attempts fail)
- [x] Raise `GeminiAPIError("Gemini API call failed after 3 attempts")` with a short message

**Why:** When retries are exhausted, tenacity raises RetryError. We convert it to GeminiAPIError as specified in FR3.

### Step 10: Calculate duration and return final result
- [x] Calculate duration: `time.time() - start_time`
- [x] Add `duration` to the result dict from the inner function
- [x] Return the complete dict with `reply`, `usage_metadata`, and `duration`

**Why:** This gives handler.py all the data it needs: the answer, the tokens, and the timing.

---

## Verification After Implementation
- Run `uv run pytest tests/test_module1.py` to verify all tests pass
- Run `uv run ask.py "What is FinnacleDesk?" --as E012` to test with real Gemini
- Run `uv run check.py` to verify all integration checks pass
