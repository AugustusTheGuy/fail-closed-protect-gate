# Fail-Closed Protect Gate: security gating for a self-hosted VPN client (Python)

A curated slice of **PhantomCloak Suite**, my self-hosted VPN and network-hardening suite for macOS (sing-box VLESS+Reality / Hysteria2, pf kill switch, local command center). This repo contains the part I'm proudest of from an engineering standpoint: **the gate that decides whether the user is actually protected**, and the tests that make it impossible to lie about. Server provisioning, key generation, client config generation, obfuscation configs and the commercial layers stay private.

## The rule
> Never tell a user they're protected unless every enabled layer has been verified, in order, right now.

## Gate order (`pcs_preflight_obfuscation_gate`)
1. **Server readiness.** At least one configured, filled server (`pcs_server_readiness`, a k8s-readinessProbe-style classifier that also de-duplicates legacy state)
2. **Optional wipe.** Recorded honestly as `wipe_done=false` if unavailable, and blocks if the hook errors
3. **Profile consistency gate**
4. **Obfuscation preflight** for every enabled layer
5. **Kill-switch arm** (`pcs_killswitch_industrial`): pf rules in a private state dir (never /tmp), privileged/unprivileged split, dry-run by default
6. **Zero-leak verification** (`pcs_zeroleak_gate`, `pcs_verify_bridge`)

Any failure stops the pipeline, returns a structured "blocked" payload with the step it stopped at, and **never** reports `protected=true`.

## Honesty contracts
- **Session resume** (`pcs_session_resume`) restores *selection only* (purpose, location, tier). Disk can never authorize a live protected session, and the gates always re-run live.
- **Accounts** use Argon2id (`pcs_account_manager_argon2`).
- **Secret hygiene** (design doc included): private keys and Hysteria2 passwords live only in 0600 files under a 0700 state dir. Anything client-facing passes a hard public-field allowlist with deep scrubbing, and tests plant sentinel secrets to prove they never leak.
- **Claims discipline** (FTC_HONEST_CLAIMS): "reduces leak risk", never "undetectable" or "zero risk".

## Tests
```bash
pip install pytest argon2-cffi
pytest -q tests     # 42 tests: gate order, fail-closed on every layer, arm-failure-never-protected,
                    # resume honesty, verify-bridge/kill-switch interplay
```
All tests are hermetic: no network, no root, no real pf changes.

## Full suite (private)
183-test industrial build (179 passing, 4 skipped) including multi-location sing-box materialization with dry-run deploy, client config generation, an inventory wizard, a security audit engine, a Command Center readiness API and an Argon2id/RBAC/tiers stack. Ask me for a walkthrough.

**Stack:** Python 3 · pytest · Argon2id · macOS pf · sing-box (VLESS+Reality, Hysteria2)

MIT License
