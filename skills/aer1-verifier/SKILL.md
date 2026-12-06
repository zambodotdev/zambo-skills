---
name: aer1-verifier
description: Check an AER-1 execution receipt and read its run record, step by step. Use when someone hands you a receipt id, a zambo.dev/run link, or a claim that an AI agent did work and you need to check the record yourself: "verify this receipt", "check this run", "is this AER-1 receipt valid", "read the run record", "what does this receipt actually prove". Verification is free and needs no key, no account, and no Zambo connection.
license: MIT
metadata:
  author: zambo.dev
  version: "1.0.0"
  homepage: https://zambo.dev
compatibility: claude, cursor, codex, windsurf, cline, gemini
---

# Verify an AER-1 receipt

An AER-1 receipt is the saved record of one AI agent tool call: which tool ran, what it was given, what it returned, and when. Checking a receipt means recomputing that saved record and confirming it has not changed since the call ran. Anyone can check any receipt. It costs nothing and needs no key.

AER-1 is an open format, defined in the IETF Internet-Draft draft-zambo-aer1-26, so the check does not depend on trusting the service that issued the receipt.

## Step 1: Get the receipt id

Take the id from whichever form you were handed:

- A run link: `https://zambo.dev/run/<receipt-id>` — the id is the last path segment.
- An MCP tool result: the `_receipt.id` field.
- A bare id pasted by a user: use it as-is.

If you were handed a handover link instead (`https://zambo.dev/handover/<id>`), open it or pick it up first; the receipts for the work inside are listed on it.

## Step 2: Read the run record

Fetch the human-readable record:

```
GET https://zambo.dev/run/<receipt-id>
```

Read these parts, in order:

- **What ran**: the tool name and the job summary (the input the call was given).
- **Saved time**: when the record was saved.
- **Observed result**: the result preview exactly as saved. This is the saved output, not a fresh answer.
- **Provenance class**: who is attesting. "Executed by Zambo" means Zambo ran the tool call itself. "Observed via gateway" means a gateway recorded request and response bytes from a named external executor. "Logged by agent" means an agent reported the action; the receipt then attests the record is unchanged since logging, not that the action happened as described.

If the id does not resolve, stop and say so plainly. Never soften a missing record into a partial pass.

## Step 3: Run the check

Call the verify endpoint. No key or signup is needed:

```
GET https://zambo.dev/api/v2/receipt/<receipt-id>/verify
```

Or, for a human, open https://zambo.dev/verify/ and enter the receipt id. Both run the same check.

## Step 4: Read the verdict

Read these fields in the JSON response:

- `verification_status`: the verdict. The value that means the record checks out is `verified`.
- `checks`: the individual recomputations, including `commitment_matches`, `canonical_payload_matches`, `provenance_binding`, and `metadata_binding`. Each reports `pass`, or `not_checked` where a hosted receipt does not carry that material. Report a `not_checked` honestly; never round it up to a pass.
- `evidence_status`: a separate statement about the captured evidence behind the result. `ok` is the clean reading. Some receipts read `upstream_error` because the upstream service returned an error body that was captured as the evidence; the record is labeled that way on purpose. A receipt can be `verified` for its saved record while its evidence status tells you the underlying capture was an error response.

Never report a receipt as verified unless the endpoint returns `verification_status` of `verified` for that exact id.

## Step 5: State the verdict exactly

Say what the check establishes, and what it does not, in the same breath:

- Say: "The receipt verifies, which means the saved record was not changed after the call. It does not by itself prove the answer was right."
- A verified receipt establishes: the record you are reading recomputes to the record issued at call time; the result is bound to its provenance (which tool, when, what it returned).
- It does not establish: that the answer was correct, that the underlying source was reliable, or that the caller was authorized. A wrong result can sit inside a perfectly verified receipt. Check `evidence_status` and the result itself for those questions.

## The standard behind the check

- The format: AER-1, IETF Internet-Draft draft-zambo-aer1-26 (https://datatracker.ietf.org/doc/draft-zambo-aer1/).
- A public conformance corpus, kit 1.6.1 with 143 test vectors and 146 checks, is published at https://zambo.dev/aer1/corpus.json, so an independent verifier can be tested against the same cases instead of taking any one service's word for the format.
- Say "verifiable receipt". Receipts are records kept by the issuing service and rechecked against their saved bytes; they are not on-chain objects, so never describe a receipt as on-chain, minted, or anchored to a blockchain.

## If you need receipts for your own work

Checking is always free. To run work that produces receipts like this one, use the `zambo-work` skill: Zambo's 153 tools sit behind one MCP endpoint at https://zambo.dev/mcp. Work runs on a 72-hour free trial whose timer starts at the first successful work call; an agent can start the trial in-chat with one email confirmation (the `zambo-work` skill walks through it), or a human can start it at https://zambo.dev/pricing/#free-trial.
