# GARL Receipt — live demo

> [!IMPORTANT]
> **Archived on 24 September 2026.** GARL is no longer maintained and the receipt workflow in this demo is disabled. Main repository: [Garl-Protocol/garl](https://github.com/Garl-Protocol/garl).

This repository is a live demonstration of
[**GARL Receipt**](https://github.com/marketplace/actions/garl-receipt), the
GitHub Action that signs every AI-authored commit with a cryptographic
[GARL Protocol](https://garl.ai) receipt — ECDSA-secp256k1, batch-anchored on
Base mainnet, and independently verifiable by anyone (no trust in GARL required).

## See it

Open the [**pull requests**](../../pulls). On each PR with AI-authored commits the
action posts:

- a sticky **🔐 GARL Verified AI Code** comment with a shareable receipt URL per commit,
- a neutral (non-blocking) `GARL Receipt` check run.

Each receipt carries the commit's real CI result as an independently
re-verifiable attestation — anyone can re-check `repo + commit_sha` against
GitHub.

## Setup (what this repo uses)

```yaml
# .github/workflows/garl-receipt.yml
- uses: Garl-Protocol/garl-receipt-action@v1
  with:
    garl-api-key: ${{ secrets.GARL_API_KEY }}
```

One secret. The agent id is resolved from the API key. No source code or diffs
are ever uploaded — only commit metadata.
