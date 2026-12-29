---
name: aws-credential-daemon
description: >-
  Use AWS Credential Daemon (credsd) for all local AWS CLI, SDK, Terraform, CDK,
  and third-party token authentication instead of reading or writing plaintext
  files in ~/.aws/. Activate whenever a task needs AWS credentials, profile setup,
  or local secret access on macOS or Linux.
---

# AWS Credential Daemon (`credsd`) Usage Skill

Use this workflow whenever an AI coding assistant or developer runs AWS CLI, AWS SDK, Terraform, CDK, or authenticated API commands on a workstation configured with `credsd`.

## Guardrails

1. **Never read, create, or export plaintext credentials.**
   - Do not inspect `~/.aws/credentials`, `~/.aws/sso/cache/`, or `~/.aws/login/cache/`.
   - Never write `AWS_ACCESS_KEY_ID` or `AWS_SECRET_ACCESS_KEY` into `.env`, shell profiles, or `mcp.json`.
2. **Verify daemon custody before running AWS commands:**
   ```bash
   credsd status
   creds list
   ```
   Confirm `running: true` and a hardware-backed backend (`data-protection-keychain`, `secure-enclave`, or `tpm`).
3. **Authenticate via `credsd` with explicit agent attribution:**
   - Prefer an `AWS_PROFILE` backed by `credential_process` in `~/.aws/config`:
     ```ini
     [profile ai-agent]
     region = us-east-1
     credential_process = creds get --credential ai-agent --agentic --format credential-process
     ```
   - When calling `creds get` directly from a tool or script, always pass `--agentic`:
     ```bash
     eval "$(creds -q get --credential ai-agent --agentic --format shell)"
     ```
4. **Respect presence gates — never bypass approvals.**
   - Operations that replace, delete, or widen credentials (`creds remove`, `creds boundary unset`, credential overwrites) return `Approval required` with a pending `req-<id>`.
   - Stop and present the `req-<id>` challenge so the human approves it via Touch ID or `sudo creds request approve <id>`.
5. **Prefer scoped boundaries or Strands Box for autonomous tasks.**
   - Use a dedicated `--identity-type agent` credential constrained with `creds boundary set` (`sts:GetScopedCredentials`).
   - If running inside Strands Box (`box.toml` with `secret.ref = "credsd://..."`), rely on the egress gateway and placeholder keys rather than dialing `credsd.sock` directly.

## Validation

Confirm the active AWS identity and verify no plaintext keys were written:

```bash
aws sts get-caller-identity --profile ai-agent
test ! -f ~/.aws/credentials || echo "Warning: remove leftover plaintext ~/.aws/credentials"
```
