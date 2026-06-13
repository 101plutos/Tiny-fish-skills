# CLAUDE.md — Tiny-fish-skills

This file documents the repository structure, conventions, and workflows for AI assistants working in this codebase.

## Repository Purpose

This is the **skills repository for TinyFish services**. It contains standalone AI agent skill definitions that Claude Code (and similar agents) can load to unlock capabilities. Each skill is a self-contained directory with a `SKILL.md` that describes how to use a service.

## Repository Structure

```
Tiny-fish-skills/
├── skills/
│   ├── tinyfish-web-agent/     # Web scraping & browser automation via TinyFish API
│   │   ├── SKILL.md            # Skill definition loaded by agents
│   │   └── scripts/
│   │       └── extract.sh      # Bash helper: wraps the TinyFish API curl call
│   └── tunneling/              # Expose local ports via tinyfi.sh SSH tunnels
│       └── SKILL.md
├── .github/
│   ├── workflows/
│   │   ├── secrets-scanner.yml     # TruffleHog secret scanning (PR + merge_group)
│   │   └── vuln-scanner-pr.yml     # OSV-Scanner dependency vulnerability scan
│   └── config/
│       └── .pre-commit-config-template.yaml
├── Makefile                    # Dev environment setup
├── golden-images.yaml          # Approved Docker base image versions
├── renovate.json               # Automated dependency updates
├── .yamllint                   # YAML lint rules (Terraform-managed)
├── .semgrepignore              # Semgrep exclusions
└── gen_secrets.sh              # .env file generator from secret templates
```

## Skills

### tinyfish-web-agent

Spins up a cloud browser agent to extract data, scrape sites, or automate web interactions using natural language goals.

- **API endpoint:** `https://agent.tinyfish.ai/v1/automation/run-sse`
- **Auth:** `TINYFISH_API_KEY` environment variable (required)
- **Protocol:** Server-Sent Events (SSE); read the stream until `type == "COMPLETE"` and `status == "COMPLETED"`, then use `resultJson`
- **Helper script:** `skills/tinyfish-web-agent/scripts/extract.sh <url> <goal> [--stealth] [--proxy COUNTRY]`

Key options in the POST body:

| Field | Type | Purpose |
|---|---|---|
| `url` | string | Target URL |
| `goal` | string | Natural-language instruction; specify JSON output shape inline |
| `browser_profile` | `"stealth"` | Bypass bot-protection |
| `proxy_config` | `{"enabled": true, "country_code": "US"}` | Route through a specific country |

**Critical rules from SKILL.md:**
1. Always run the pre-flight check (`[ -n "$TINYFISH_API_KEY" ]`) before any call. If the key is missing, stop and direct the user to `https://agent.tinyfish.ai/api-keys`.
2. For multiple independent extractions, make **parallel** `curl` calls — never combine unrelated targets into one prompt.
3. Always specify the exact JSON structure you want in the `goal` string.

### tunneling

Exposes a local port to the internet instantly via SSH, using the free `tinyfi.sh` service. No API key, no installation beyond SSH.

```bash
# Random subdomain
ssh -o StrictHostKeyChecking=accept-new -R 80:localhost:<PORT> tinyfi.sh

# Custom subdomain (gives https://myname.tinyfi.sh)
ssh -o StrictHostKeyChecking=accept-new -R myname:80:localhost:<PORT> tinyfi.sh

# Long-running tunnel
ssh -o StrictHostKeyChecking=accept-new -o ServerAliveInterval=60 -R 80:localhost:<PORT> tinyfi.sh
```

Rate limits: 5 SSH connections/min, 100 HTTP req/min, 50 concurrent connections, 48-hour idle timeout.

## Adding a New Skill

1. Create a directory under `skills/<skill-name>/` (kebab-case).
2. Add a `SKILL.md` with YAML frontmatter and Markdown documentation:

```markdown
---
name: <skill-name>
description: <one-line description for agent skill selection>
homepage: <optional URL>
requires:
  env:
    - REQUIRED_ENV_VAR   # only if needed
---

# Skill Title

...pre-flight check, usage examples, best practices...
```

3. Place any helper scripts under `skills/<skill-name>/scripts/`.
4. Shell scripts must start with `set -euo pipefail`.

## Development Setup

```bash
make init   # Copies pre-commit template, installs TruffleHog check, installs pre-commit hooks
```

Requirements: Python (for `pip install pre-commit`), TruffleHog.

Install TruffleHog:
- macOS: `brew install trufflehog`
- Linux: `curl -sSfL https://raw.githubusercontent.com/trufflesecurity/trufflehog/main/scripts/install.sh | sh -s -- -b /usr/local/bin`

## CI/CD

All workflows run on GitHub Actions and are partially Terraform-managed (via `github-control`).

| Workflow | Trigger | What it does |
|---|---|---|
| `secrets-scanner.yml` | PR, merge_group | TruffleHog scan; only verified secrets fail the check |
| `vuln-scanner-pr.yml` | PR | OSV-Scanner dependency vulnerability scan; uploads SARIF |

**Do not bypass CI** (`--no-verify` or similar) — the secret scanner must pass before merging.

## Code Conventions

### Shell Scripts
- Shebang: `#!/usr/bin/env bash`
- Always start with `set -euo pipefail`
- Escape user-controlled strings with `sed 's/\\/\\\\/g; s/"/\\"/g'` before embedding in JSON
- Write errors to stderr (`>&2`), data to stdout

### YAML
- Max line length: 120 characters (warning, not error)
- `comments.min-spaces-from-content: 1`
- Truthy rule disabled
- Files under `.github/workflows/` and `.yamllint` itself are Terraform-managed — **do not edit them directly**; changes must go through the `github-control` repository

### Docker / Images
- All image references in `golden-images.yaml` use SHA256 digests (floating tags are prohibited)
- Approved images: Node 24 LTS, Python 3.13, Playwright v1.58.2
- Quarterly image review cadence (last: Feb 27, 2026)

### Security
- Secrets are managed via AWS SSO (`ih-secrets`) and `.env` files generated by `gen_secrets.sh`
- Never commit `.env` files or secret values
- TruffleHog runs on every commit via pre-commit hook and on every PR via CI

## Secret Management

`gen_secrets.sh` generates `.env` files from `env.config` templates by pulling values from AWS Secrets Manager.

```bash
./gen_secrets.sh [--fill]   # --fill preserves existing values, default regenerates
```

Supported value sources in `env.config`:
- `~hex:N` — random N-byte hex string
- `~base64:N` — random N-byte base64 string
- `aws_profile=1p` — fetch from Dev Secrets backend

## Dependency Updates

Renovate is configured (`renovate.json`) with the recommended preset and handles automated dependency PRs.

## Code Ownership

- `@tinyfish-io/security_team` owns all files under `.github/workflows/` and security scanning configuration
- Changes to Terraform-managed files (`.yamllint`, workflow files) must be made in the `github-control` repository
