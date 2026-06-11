# Codex Bug Bounty — Agent Guide

This repo is a Codex-first bug bounty toolkit for authorized hunting across HackerOne, Bugcrowd, Intigriti, and Immunefi.

## What’s Here

### Skills

| Skill | Domain |
|---|---|
| `skills/bug-bounty/` | Master workflow — recon to report, all vuln classes, LLM testing, chains |
| `skills/bb-methodology/` | Hunting mindset + 5-phase non-linear workflow + tool routing + session discipline |
| `skills/web2-recon/` | Subdomain enum, live host discovery, URL crawling, nuclei |
| `skills/web2-vuln-classes/` | Bug classes with bypass tables, including SSRF, open redirect, file upload, and Agentic AI |
| `skills/security-arsenal/` | Payloads, bypass tables, gf patterns, always-rejected list |
| `skills/web3-audit/` | Smart contract bug classes, Foundry PoC template, pre-dive kill signals |
| `skills/meme-coin-audit/` | Meme coin rug pull detection, token authority checks, bonding curve exploits, LP attacks |
| `skills/report-writing/` | H1/Bugcrowd/Intigriti/Immunefi report templates, CVSS 3.1, human tone |
| `skills/triage-validation/` | 7-Question Gate, never-submit list, conditionally valid table |
| `skills/credential-attack/` | Password spray methodology with legal guardrails and hard stops |

### Commands

> Commands are installed into `.codex/commands/` for project-local use.

| Command | Usage |
|---|---|
| `/recon` | `/recon target.com` — full recon pipeline |
| `/hunt` | `/hunt target.com` — start hunting |
| `/validate` | `/validate` — run the 7-Question Gate on a finding |
| `/report` | `/report` — write a submission-ready report |
| `/chain` | `/chain` — build A→B→C exploit chain |
| `/scope` | `/scope <asset>` — verify asset is in scope |
| `/scope-aggregate` | `/scope-aggregate <program>` — pull every in-scope asset across H1/Bugcrowd/Intigriti/YWH/Immunefi |
| `/triage` | `/triage` — quick 7-Question Gate |
| `/web3-audit` | `/web3-audit <contract.sol>` — smart contract audit |
| `/autopilot` | `/autopilot target.com --normal` — autonomous hunt loop |
| `/surface` | `/surface target.com` — ranked attack surface |
| `/pickup` | `/pickup target.com` — continue a previous hunt |
| `/remember` | `/remember` — log finding to hunt memory |
| `/intel` | `/intel target.com` — fetch CVE + disclosure intel |
| `/token-scan` | `/token-scan <contract>` — meme coin/token rug pull scanner |
| `/memory-gc` | `/memory-gc [--rotate|--purge-backups]` — inspect or rotate hunt-memory JSONL files |
| `/secrets-hunt` | `/secrets-hunt --js-bundle <recon-dir>` — leaked credential scan |
| `/takeover` | `/takeover --recon <recon-dir>` — subdomain takeover candidates |
| `/cloud-recon` | `/cloud-recon --keyword <name>` — public cloud exposure checks |
| `/param-discover` | `/param-discover <url>` — hidden HTTP parameters |
| `/bypass-403` | `/bypass-403 <url>` — header, method, and encoding bypass attempts |
| `/arsenal` | `/arsenal [tool]` — list installed external tools or get an install hint |
| `/scan-cves` | `/scan-cves <host>` — focused nuclei CVE sweep |

## Start Here

```bash
./install.sh --agent codex --project
```

Then in Codex:

```text
/recon target.com
/hunt target.com
/validate
/report
```

## Notes

- The repo still supports Claude Code, OpenCode, Pi Agent, and shared agent skills.
- Keep hunts scoped and authorized.
- Prefer WSL/Linux for scanner tooling on Windows.
