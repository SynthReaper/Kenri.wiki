# WOCS 2026 Contributor Guide

## Before Claiming an Issue
1. **Star** [`SynthReaper/Kenri`](https://github.com/SynthReaper/Kenri) on GitHub.
2. Pick an unassigned issue tagged `wocs` + `status/ready`.
3. Comment `/claim` on the issue — the GitHub Actions claim guard checks your star and enforces **at most 2 open assigned issues** per contributor.

## Local Setup & Verification
- Requirements: Go 1.23+, Node.js 24, `pnpm@11.10.0`.
- Run `node scripts/verify.mjs` (or `node scripts/verify.mjs --no-race` on Windows without GCC) before opening a PR.

## Pull Request Rules
- Sign off every commit for DCO: `git commit -s`.
- Link your single assigned open issue in the PR body: `Closes #N`.
- **AI Policy:** AI-assisted contributions are allowed with restrictions and **mandatory human maintainer review**. Disclose AI usage in the PR template and be ready to explain every line.
- **WOCS Scoring Labels (applied by maintainers before merge):** `wocs` + one of `level 1` (2 pts), `level 2` (5 pts), or `level 3` (11 pts).
