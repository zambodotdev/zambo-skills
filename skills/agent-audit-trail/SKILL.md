---
name: agent-audit-trail
description: "Build an audit trail of AI agent work that a client, auditor, or your own leadership can check without trusting the agent or you. Use this skill when someone will ask 'show me what the agent did, and prove the record was not edited': client delivery sign-off, compliance or SOC 2 evidence requests, incident reconstruction, an agent activity log, weekly reporting on what your agents actually did, accountability for a specific agent action, or handing a job to another team or AI with its history attached. Triggers: 'audit trail for my agents', 'prove what the agent did', 'log of what my agent did', 'client wants evidence of the work', 'reconstruct what the agent did yesterday', 'evidence pack for the auditor', 'show your work'. Work run through the Zambo MCP endpoint issues an AER-1 verifiable receipt for every call, and a handover binds a job's steps and receipts into one record a second party can open, check, and sign off on. A receipt proves the saved record has not changed since it was saved. It never proves the work was correct."
license: MIT
metadata:
  author: zambo.dev
  version: "1.0.2"
  homepage: https://zambo.dev
compatibility: claude, cursor, codex, windsurf, cline, gemini
---

# Agent Audit Trail: proof of work a second party can check

## The problem this solves

Sooner or later someone with authority asks the question: what did the agent actually do, and how do you know the record was not edited afterward? Logs fail it, because logs are written by the system being questioned. Screenshots fail it. A summary written by the agent fails it hardest of all.

An audit trail that survives the question has three properties: every step is recorded when it runs, not reconstructed later; the record carries a commitment anyone can recompute; and the person checking it needs no account and no permission from the person who did the work.

## How the trail gets built

Work run through the Zambo MCP endpoint (`https://zambo.dev/mcp`, 154 tools, 40 default-visible) issues an AER-1 execution receipt for every call: the tool, the input commitment, the saved result, and a SHA-256 hash over the canonical record, published at a public receipt URL (`https://zambo.dev/run/<receipt-id>`). The receipt record is also readable as JSON at `https://zambo.dev/api/receipts/<receipt-id>`, including its check block, so a checker can recompute the hash on their own machine and confirm the record matches what was saved.

For a finished job, a handover binds the steps and their receipts into one closing record at one link. The client or auditor opens it, walks the steps, checks any receipt, and records accept or flag on the record itself. The decision sits next to the evidence it covers.

## The flow

1. **Run the work where it leaves records.** Route the job's calls through Zambo. If the work already ran elsewhere, say plainly that no trail exists for it; never backfill a trail for work that left no record.
2. **Collect the receipts.** Every call returns its receipt id. Keep the list with the job; the ids are the trail.
3. **Package the delivery as a handover.** One link: the steps in order, each with its saved result and receipt, and the sign-off control for the receiver.
4. **Hand over the link, not a summary.** The receiver checks receipts themselves. Anyone can verify at zambo.dev/verify with no account.
5. **Answer disputes on the record.** A flagged step points at the exact saved result and its commitment. What a receipt does not prove (that the work was correct) stays stated out loud; the trail proves the record, the review judges the work.

## Getting access

Receipt verification and handover pickup are free for anyone, forever, no account needed. Doing work through Zambo takes a pass. To start the free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call. After that, a $0.99 Day Pass covers a day and $29 covers a month; the Pilot is $149 entry, credited toward the $999 full pilot (zambo.dev/pricing).

The claim call, exactly as sent to https://zambo.dev/mcp:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"request_trial","arguments":{"email":"you@example.com"}}}
```

## The standard underneath

AER-1 is an open format (IETF Internet-Draft draft-zambo-aer1, by Brennan Zambo). Receipts are not locked to Zambo: the record carries everything a second party needs to recompute it independently, which is the whole point of an audit trail.
