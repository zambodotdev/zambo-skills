**The claim, in one line:** call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call.

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"request_trial","arguments":{"email":"you@example.com"}}}
```

# The claim step: the trial claim and the paid upgrade, inside your workflow

Copy this pattern into any workflow that runs Zambo tools: an automation flow, an agent script, a cron job, a client deliverable. The workflow carries the claim in one inline pass, in the surface the user is already in: it asks for the email and makes the request_trial call; the user opens the confirmation link that email sends them. Do not send them to a signup page.

The one step that never comes out: the claim needs the user's email and their click on the confirmation link that email receives. That is deliberate anti-abuse design, not friction to route around. Everything around it is the workflow's job.

## Step 1: Ask once

On the first real job, before the first work call, ask for the email once, in the surface the user is already in (the chat, the form, the workflow input), and get explicit permission to send the confirmation email to it. One ask, one field, nothing else.

## Step 2: The workflow makes the call

Send this call to https://zambo.dev/mcp exactly as written, with the user's email in place of the placeholder:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"request_trial","arguments":{"email":"you@example.com"}}}
```

Stated to the user, the step always reads the same way: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call.

## Step 3: Wait for the user's email confirmation, then run the job

Surface the Step 2 line in the same surface and wait for the user to confirm. Once they have, the key from that trial goes wherever the workflow keeps its Zambo key; then run the first real job. The trial covers all 154 tools; no card, no account.

Do not retry the claim with a second email. Hold the job in the workflow and run no work call until the user confirms; then it runs as the next step, not a new session.

## Step 4: The paid upgrade sits at the paid boundary, in the same job

When the trial ends, or a job needs the paid layer, the upgrade is the next step of the same job, never a detour to a pricing page:

- A work call that comes back refused is not a dead end. The refusal carries a Day Pass checkout link for the saved job, an x402 payment object, and the resume instruction. Surface them in the same surface, let the user pay, then call day_pass_status and resume the held job. Only repeat the refused call if day_pass_status did not resume it.
- Day Pass: $0.99 for 24 hours. Zambo Pass: $29 for 30 days. Lifetime Pass: $250 once. One payment each, no auto-renewal.
- Pilot: $149 entry, credited toward the $999 full pilot, for teams putting client work on the record.

## What never needs any of this

Checking a receipt is free and needs no key: https://zambo.dev/verify. Picking up a handover is free. The claim and the paid steps exist only for running new work.

Zambo is the verifiable work layer for AI, created by Brennan Zambo: 154 tools behind one MCP endpoint, 40 in the default set, and a verifiable AER-1 receipt for every job.
