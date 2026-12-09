# Execution Plan - Module 1: Gemini API Call

## Overview
Implement the `call_gemini()` function body in `gemini_client.py` to call Google's Gemini API with retry logic and accurate token tracking.

## Files to Change

### 1. `gemini_client.py`
**What changes:** Fill the body of `call_gemini(message_text, system_instruction)`

**Why:** This is the only function that needs implementation; everything else is already working.

**What stays the same:**
- All imports at the top
- The `MODEL_NAME` constant
- The `GeminiAPIError` class definition
- The `@traceable` decorator line above the function
- The function signature and docstring

**What we add:**
- Timing logic to measure total duration from start to finish
- Gemini client creation with API key from environment
- API call with model name, message, and system instruction config
- Token count extraction from response metadata
- Return dict with reply, usage_metadata, and duration
- Retry decorator from tenacity (3 attempts, exponential backoff)

## Tests to Write
No new test files needed. The existing `tests/test_module1.py` has all required tests:
- Fake Gemini client tests (no API key needed)
- Retry behavior tests
- Token count verification tests
- One live test (skipped by default)

## Tests to Run
1. `uv run pytest tests/test_module1.py` - all unit tests (live test skipped)
2. `uv run ask.py "What is FinnacleDesk?" --as E012` - CLI test with real Gemini call
3. `uv run check.py` - all 7 integration checks

## What We Will Not Do
- Not changing `handler.py`, `main.py`, `ask.py`, `check.py`, or `ui/` files
- Not modifying the locked test file `tests/test_module1.py`
- Not adding logging inside `call_gemini()` (relying on LangSmith tracing)
- Not validating the API key (the API call will fail naturally if it's wrong)
- Not handling specific error types differently (retrying all exceptions equally)
- Not creating additional configuration or helper functions (keeping it simple)

## Implementation Order
1. Add timing wrapper to measure total duration
2. Create Gemini client with API key
3. Call generate_content with model, message, and config
4. Extract text and token counts from response
5. Build and return result dict
6. Add tenacity retry decorator with correct parameters
7. Wrap retry logic to catch final failure and raise GeminiAPIError

## Unit of Work
This is one focused unit: implement one function body (~20-30 lines of code).
