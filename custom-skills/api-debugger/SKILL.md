---
name: api-debugger
description: Diagnose a failing API call from the request and the error: an ordered checklist from most to least likely cause. Trigger phrases: "debug this API call", "why is this request failing", "diagnose this error".
---
# Purpose

Turn "it returns a 400 and I don't know why" into an ordered list
of things to check, most likely first, instead of random guessing.

# Workflow

1. Read what the user pastes: the request (method, URL, headers
   with secrets redacted, body) and the full error (status code,
   response body, and any SDK or client error text).
2. Classify the failure: auth (401/403), client error (400/404/
   422), server error (5xx), network/timeout, or SDK misuse.
3. Build the checklist ordered by likelihood for that class:
   - Auth: expired token, wrong scope, key in the wrong header,
     clock skew.
   - Client error: malformed body field, wrong content type,
     missing required param, URL encoding issue.
   - Server error: retry with backoff, check the provider status
     page, isolate with a minimal request.
   - Network: DNS, proxy, TLS version, firewall.
4. For each item, give the one concrete check to run ("decode the
   JWT at jwt.io and read the exp claim" beats "check your
   token").
5. Report in the Output Contract shape.

# Output Contract

- Classification: one line (auth / client / server / network /
  SDK misuse)
- Checklist: ordered items, each with the concrete check to run
- Fastest test: the single quickest check that would confirm or
  rule out the top hypothesis

# Operating Rules

- Never ask for a real API key, token, or credential. If the user
  pastes one, tell them to revoke it and redact before continuing.
- Never send any request on the user's behalf. Diagnosis only.
- Order by likelihood, not by category textbook order. The most
  probable cause goes first.
- If the error text is too thin to classify, say which two pieces
  of information would unblock the diagnosis.
