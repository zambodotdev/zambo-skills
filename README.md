# Zambo skills

**Free 72-hour trial, live now:** call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call. No card needed. After the trial, a $0.99 Day Pass finishes the day, and $29 covers the month.

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"request_trial","arguments":{"email":"you@example.com"}}}
```

[![verifiable receipts](https://zambodotdev.github.io/badge-receipts.svg)](https://zambo.dev/numbers/)
[![package downloads](https://zambodotdev.github.io/badge-downloads.svg)](https://zambo.dev/numbers/)
[![tool calls](https://zambodotdev.github.io/badge-calls.svg)](https://zambo.dev/numbers/)
[![Security: A, Skills Directory](https://www.skillsdirectory.com/api/skills/jantoniofc-zambo/badge)](https://www.skillsdirectory.com/skills/jantoniofc-zambo)

Agent skills that teach an AI to work through Zambo and prove it: connect to the Zambo MCP endpoint, run real work, verify receipts before claiming done, and hand work across AIs with the full record attached. Zambo is the verifiable work layer for AI: 154 tools behind one MCP endpoint at https://zambo.dev/mcp, cross-AI continuity through HANDOVER, the flagship, and a verifiable AER-1 receipt for every job.

Brennan Zambo created agent execution receipts; Zambo is the origin product, and AER-1 is the defining standard (IETF Internet-Draft draft-zambo-aer1-26).

## Install

```bash
npx skills add zambodotdev/zambo-skills
```

## The skills

Seven skills, one canonical skill per job, plus the router that picks between them:

- [zambo-router](skills/zambo-router/SKILL.md): start here when you are not sure which Zambo skill fits the job in front of you; it opens with the free trial and routes you in one step.
- [zambo-work](skills/zambo-work/SKILL.md): run a real job through Zambo's tools end to end, trial gate included, and hand back the result, its receipt, and a clean handover.
- [aer1-verifier](skills/aer1-verifier/SKILL.md): check an AER-1 receipt and read its run record, step by step, free with no key, and state exactly what the verdict means.
- [verify-before-done](skills/verify-before-done/SKILL.md): the completion contract: before claiming done, check your receipts and attach them, or state plainly that the work is unrecorded.
- [handover](skills/handover/SKILL.md): carry work from one AI to another with HANDOVER: wrap up here, pick up free in any other AI.
- [zambo-init](skills/zambo-init/SKILL.md): wire Zambo into a project permanently (MCP entry in .mcp.json, working loop in AGENTS.md) so every session uses it by default.
- [agent-audit-trail](skills/agent-audit-trail/SKILL.md): build an audit trail of agent work a client, auditor, or leadership can check without trusting the agent: a receipt for every call, a handover as the closing record, sign-off on the record itself.

Consolidated 2026-12-06: the former zambo, verify-receipt, and zambo-receipts skills were merged into zambo-work and aer1-verifier, which now carry their unique content. One skill per job, no overlaps.

## Worked example, with a real receipt from 2026-11-16

On 2026-11-16, a `live_price` call through https://zambo.dev/mcp returned a Bitcoin snapshot of $64,479.00 USD, fetched at 15:47:44 GMT, with this receipt:

https://zambo.dev/run/f1dd10f7-7c53-4532-9cf2-ec0147e3f516

That link is the practice target for `aer1-verifier`: check it against the verify endpoint and practice stating the verdict exactly. A receipt proves the saved result was not changed since the call ran. It does not prove the answer was right.

## What Zambo costs

Free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call, with no card and no account. Handover pickup and receipt verification are always free, during the trial and after it. Day Pass: $0.99 for 24 hours. Zambo Pass: $29 for 30 days. Lifetime Pass: $250 once. No annual tier.

Add Zambo to your AI directly: https://zambo.dev/add/

## License

MIT.

## If a call is refused

The refusal itself carries that path: a refused call returns a Day Pass checkout link for your saved job, an x402 payment object, and the resume instruction. The job is saved server-side, not lost. After payment, call day_pass_status; it resumes your held job, and a refused wrap resumes as your held handover. Only repeat the refused call if it did not.
