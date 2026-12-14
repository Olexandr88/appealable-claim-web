# Appealable Claim Adjudicator: contract and web app

A GenLayer Intelligent Contract for evidence-based claim adjudication with bonds, an appeal window and a second round of consensus, plus a single-page web app that talks to it on GenLayer Studionet. No wallet needed.

- **Live demo:** https://extraordinary-hotteok-c7b064.netlify.app
- **Contract on Studionet:** https://explorer-studio.genlayer.com/address/0x09fF295722515cc38F57E6b5e13CcA4D565edb91
- **Contract address:** `0x09fF295722515cc38F57E6b5e13CcA4D565edb91`

## What it does

Anyone can submit a factual claim with an https evidence URL and a bond (minimum 0.001 GEN). GenLayer validators fetch the evidence and agree on a verdict class: `supported`, `refuted` or `inconclusive`. A challenger can appeal a `supported` verdict by posting a matching bond and their own evidence. Round two reads both pieces of evidence and awards both bonds to the winner. Money moves only by pull-payment (`withdraw`).

| Step | Function | Result |
|---|---|---|
| 1 | `submit_claim(statement, evidence_url)` payable | status `open`, claimant bond held |
| 2 | `adjudicate(claim_id)` | round 1 verdict; `provisional` (appeal window opens) or final refund if inconclusive |
| 3 | `appeal(claim_id, appeal_evidence_url)` payable | status `appealed`, appellant bond held |
| 4 | `adjudicate_appeal(claim_id)` | round 2: bonds go to the winner, or both are refunded |
| 5 | `finalize(claim_id)` | after the window with no appeal: refund if `supported`, bond forfeited to treasury if `refuted` |
| 6 | `withdraw()` | pull-payment of credited balance |
| - | `cancel_claim(claim_id)` | claimant only, while open: bond credited back |
| - | `rescue_appeal(claim_id)` | anyone, 3 days after the appeal window if round 2 never ran: both bonds refunded |

## Repository layout

- `index.html`: the web app (genlayer-js 2.2.1, two throwaway browser accounts, automatic fee estimation and test-GEN top-up)
- `_redirects`: Netlify proxy for `/api/*` to the Studio RPC (Studio sends no CORS headers)
- `contracts/appealable_claim_adjudicator.py`: the Intelligent Contract
- `tests/direct/test_lifecycle.py`: 32 Direct Mode tests
- `pyproject.toml`: test dependencies

## Try the web app

1. Press **Fill demo data**, then **Submit claim** as Account A (claimant).
2. Press **Adjudicate**. Validators read the evidence and rule (1 to 3 minutes).
3. Switch to Account B (challenger), add an https evidence URL and press **Appeal**.
4. Press **Adjudicate appeal**. The winner presses **Withdraw**.

## Consensus design

The leader fetches the evidence and asks an LLM for a JSON verdict. Each validator re-runs the same check and must agree on the verdict class only. Free-text reasoning is never compared. Unreachable pages, HTTP errors, empty pages and binary files count as no evidence, so a bad URL can never lock bonds.

## Known limitations

- Only `supported` verdicts can be appealed.
- Treasury funds currently have no withdrawal path.
- The appeal window is 24 hours (`APPEAL_WINDOW_SECONDS`).
- Page content is untrusted and prompt injection is not fully mitigated.
- Reputation counters can be farmed with cheap claims at the minimum bond.

## Testing

Tests run in GenLayer Direct Mode (in-memory, no Studio or Docker):

```
pip install genlayer-test==0.29.2
gltest tests/ -v
```

## Deploy

Deploy `contracts/appealable_claim_adjudicator.py` in GenLayer Studio (no constructor arguments), put the new address into `CONTRACT` in `index.html`, then publish this folder as a static site (for example Netlify Drop).
