# Requirement Verification Questions - Module 1

## Question 1: Retry behavior on different error types
When Gemini returns an error, should we retry on **all** errors or only on specific ones (like 503 overload or network timeouts)?

**Options:**
A. Retry on all exceptions from the generate_content call  
B. Retry only on specific Gemini API errors (503, rate limits, timeouts)  
C. Retry only on network-level errors (connection failures)  
D. Other (please describe)

**Recommended:** A - Retry on all exceptions from the generate_content call  
**Reason:** The tests use a generic RuntimeError to simulate failures, and in practice we want the desk to be resilient to any temporary Gemini issue.

[Answer]: A. Retry on all exceptions from the generate_content call

---

## Question 2: Token count handling when response has no text
If Gemini returns a response with empty text but valid token counts, what should `call_gemini()` return for the "reply" field?

**Options:**
A. Return an empty string "" as the reply  
B. Return None as the reply  
C. Raise an error because there's no text  
D. Other (please describe)

**Recommended:** A - Return an empty string "" as the reply  
**Reason:** The docstring says `reply: the answer's text ("" if there is none)`, and handler.py can display an empty reply.

[Answer]: A. Return an empty string "" as the reply
---

## Question 3: Duration measurement across retries
Should the `duration` field measure only the final successful call, or the total time including all retry attempts and waits?

**Options:**
A. Total time including all retry attempts and wait periods  
B. Only the time of the final successful call  
C. Sum of all API call durations, excluding wait periods  
D. Other (please describe)

**Recommended:** A - Total time including all retry attempts and wait periods  
**Reason:** The desk needs to know the real time the employee waited for an answer, including any retries.

[Answer]: A. Total time including all retry attempts and wait periods.

---

## Question 4: Error message for GeminiAPIError
When all 3 retry attempts fail, what message should the GeminiAPIError contain?

**Options:**
A. A generic message like "Gemini API call failed after 3 attempts"  
B. Include the last exception's message in the error  
C. Include a list of all error messages from the attempts  
D. Other (please describe)

**Recommended:** A - A generic message like "Gemini API call failed after 3 attempts"  
**Reason:** The rule says "raise GeminiAPIError with a short message", and handler.py shows a friendly error to the user anyway, so we keep it simple.

[Answer]: A. A generic message like "Gemini API call failed after 3 attempts

---

## Question 5: Logging during retries
Should `call_gemini()` log retry attempts (for debugging), or stay silent and let the tracing handle observability?

**Options:**
A. Log each retry attempt with logger.warning or logger.info  
B. Stay silent and rely on LangSmith tracing  
C. Log only the final failure before raising GeminiAPIError  
D. Other (please describe)

**Recommended:** B - Stay silent and rely on LangSmith tracing  
**Reason:** The @traceable decorator already tracks the call, and tenacity can be configured to log if needed. Keeps the code focused.

[Answer]: B - Stay silent and rely on LangSmith tracing   

---

## Assumptions

1. **API key validation:** We assume the GEMINI_API_KEY environment variable is present and valid; `call_gemini()` does not validate it (the API call will fail if it's missing or wrong).

2. **Response structure:** We assume Gemini's response always has a `usage_metadata` attribute with `prompt_token_count`, `candidates_token_count`, and `total_token_count` fields when the call succeeds.

3. **Text extraction:** We assume the response has a `.text` attribute that contains the generated text, which could be empty.

4. **Library behavior:** We assume the installed versions of `google-genai` and `tenacity` work as documented and are compatible with each other.

5. **Thread safety:** We assume `call_gemini()` is called from one conversation thread at a time (no concurrent calls that would interfere with timing).

6. **LangSmith metadata:** We assume the `@traceable` decorator will correctly pick up the `usage_metadata` key from the returned dict and send it to LangSmith.
