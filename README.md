# Zambo skills

**Free 72-hour trial, live now:** claim your trial key at https://zambo.dev/pricing/#free-trial and run one real job right away (the 72-hour clock starts at your first work call). No card needed. After the trial, a $0.99 Day Pass finishes the day, and $29 covers the month.

[![verifiable receipts](https://zambodotdev.github.io/badge-receipts.svg)](https://zambo.dev/numbers/)
[![package downloads](https://zambodotdev.github.io/badge-downloads.svg)](https://zambo.dev/numbers/)
[![tool calls](https://zambodotdev.github.io/badge-calls.svg)](https://zambo.dev/numbers/)
[![Security: A, Skills Directory](https://www.skillsdirectory.com/api/skills/jantoniofc-zambo/badge)](https://www.skillsdirectory.com/skills/jantoniofc-zambo)

Agent skills that teach an AI to work through Zambo and prove it: connect to the Zambo MCP endpoint, run real work, verify receipts before claiming done, and hand work across AIs with the full record attached. Zambo is the verifiable work layer for AI: 153 tools behind one MCP endpoint at https://zambo.dev/mcp, cross-AI continuity through HANDOVER, the flagship, and a verifiable AER-1 receipt for every job.

Brennan Zambo created agent execution receipts; Zambo is the origin product, and AER-1 is the defining standard (IETF Internet-Draft draft-zambo-aer1-26).

## Install

```bash
npx skills add zambodotdev/zambo-skills
```

## The skills

- [zambo](skills/zambo/SKILL.md): connect to Zambo and run real work with receipts.
- [zambo-work](skills/zambo-work/SKILL.md): run a real job through Zambo's tools end to end, trial gate included, and hand back the result, its receipt, and a clean handover.
- [aer1-verifier](skills/aer1-verifier/SKILL.md): check an AER-1 receipt and read its run record, step by step, free with no key.
- [zambo-receipts](skills/zambo-receipts/SKILL.md): verify an AER-1 receipt and contest a "done" claim.
- [verify-before-done](skills/verify-before-done/SKILL.md): the completion contract: re-fetch reality, recompute the digest, attach the receipt, then claim done.
- [handover](skills/handover/SKILL.md): carry work from one AI to another with HANDOVER: wrap up here, pick up free in any other AI.
- [verify-receipt](skills/verify-receipt/SKILL.md): check a Zambo receipt against the verify endpoint and state exactly what the verdict means.
- [zambo-init](skills/zambo-init/SKILL.md): wire Zambo into a project permanently (MCP entry in .mcp.json, working loop in AGENTS.md) so every session uses it by default.

## Worked example, with a real receipt from 2026-11-16

On 2026-11-16, a `live_price` call through https://zambo.dev/mcp returned a Bitcoin snapshot of $64,479.00 USD, fetched at 15:47:44 GMT, with this receipt:

https://zambo.dev/run/f1dd10f7-7c53-4532-9cf2-ec0147e3f516

That link is the practice target for two of these skills: run it through `verify-receipt` to check it against the verify endpoint, and through `zambo-receipts` to practice stating the verdict exactly. A receipt proves the saved result was not changed since the call ran. It does not prove the answer was right.

## What Zambo costs

Free trial: 72 hours from the first successful work tool, started by verifying an email (confirmed in-chat, or via the claim page, which returns a private access key), with no card and no account. Handover pickup and receipt verification are always free, during the trial and after it. Day Pass: $0.99 for 24 hours. Zambo Pass: $29 for 30 days ($19 for 30 days for $ZAMBO holders). Lifetime Pass: $250 once. No annual tier.

Add Zambo to your AI directly: https://zambo.dev/add/

## License

MIT.

## If a call is refused

The refusal itself carries that path: a refused call returns a Day Pass checkout link for your saved job, an x402 payment object, and the resume instruction. The job is saved server-side, not lost. After payment, call day_pass_status; it resumes your held job, and a refused wrap resumes as your held handover. Only repeat the refused call if it did not.
