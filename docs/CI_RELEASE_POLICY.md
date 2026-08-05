# CI and Release Execution Policy

This repository follows `/home/beyondfashion/RELEASE_CI_PLAYBOOK.md`.

- There is currently no proven GitHub Actions application CI/deployment lane. Local build and test evidence is therefore canonical; do not describe it as a fallback for a hosted gate that does not exist.
- If pull-request CI is introduced, run the full hosted suite once on the PR. Keep default-branch work to the confirmed deployment/runtime verification instead of repeating the same suite.
- A Docker artifact does not prove a production deployment. Production remains blocked until the target host/runbook is confirmed and live-trading safety authority is explicit.
- Never use CI streamlining to weaken trading, credential, order-placement, or rollback gates.
