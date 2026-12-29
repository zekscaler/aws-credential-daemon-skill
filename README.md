# AWS Credential Daemon (`credsd`) Agent Skill

A portable Agent Skill (`SKILL.md`) and starter IDE configuration templates that guide AI coding assistants (**Kiro**, **VS Code**, **Cursor**, **Claude Code**, and compatible agents) to authenticate through **[AWS Credential Daemon (`credsd`)](https://github.com/aws/credential-daemon)** instead of reading or writing plaintext credentials in `~/.aws/`.

## Install the Skill

### Option 1: Skills CLI (Recommended)

```bash
npx skills add zekscaler/aws-credential-daemon-skill
```

### Option 2: Copy Into Any Repository

Copy [`skills/aws-credential-daemon/SKILL.md`](./skills/aws-credential-daemon/SKILL.md) to `.agents/skills/aws-credential-daemon/SKILL.md` in your project repository so coding agents load it automatically.

## What This Skill Enforces

- **No plaintext key handling:** Blocks reading `~/.aws/credentials`, `~/.aws/sso/cache/`, or writing static `AWS_*` environment variables.
- **Daemon health verification:** Checks `credsd status` and `creds list` before running AWS commands.
- **Explicit agent attribution:** Uses `AWS_PROFILE=ai-agent` (`credential_process` with `--agentic`) or `creds -q get ... --agentic --format shell`.
- **Presence-gate compliance:** Never attempts to bypass `Approval required` (`req-<id>`) challenges; hands them back for Touch ID or `sudo` approval.
- **Least-privilege containment:** Recommends `--identity-type agent`, `creds boundary set` (`sts:GetScopedCredentials`), and [Strands Box](https://github.com/strands-agents/box) egress signing.

## Ready-to-Use IDE & Sandbox Examples

- [`examples/aws-config.ini`](./examples/aws-config.ini) — `~/.aws/config` profile routing calls through `creds get --agentic`.
- [`examples/vscode-settings.json`](./examples/vscode-settings.json) — `.vscode/settings.json` pinning `aws.profile` and `AWS_PROFILE` for VS Code, Kiro, and Cursor.
- [`examples/box.toml`](./examples/box.toml) — [Strands Box](https://github.com/strands-agents/box) egress gateway configuration for zero credential visibility inside a sandbox.

## References

- [AWS Credential Daemon (`aws/credential-daemon`)](https://github.com/aws/credential-daemon)
- [Introducing AWS Credential Daemon (AWS Security Blog)](https://aws.amazon.com/blogs/security/introducing-aws-credential-daemon/)
- [Strands Box (`strands-agents/box`)](https://github.com/strands-agents/box)
