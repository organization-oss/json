# Token matrix

One operator account, two organization GitHub Apps, and no long-lived token with
platform administration.

The live state (which credential is registered, expiry, probe result) stays
outside the repository. Token values never appear in this repository.

## Principles

- **Operator access is explicit.** Local organization work uses either a
  temporary admin session for setup or a read-heavy, org-scoped fine-grained PAT
  / `gh auth login` session for daily work.
- **PATs are for people and bots only when needed.** A bot or operator token
  lives outside repository files and never in a shell profile or remote URL.
- **The UI handles platform operations.** Cancel or rerun a run, disable a
  workflow, change settings, create or delete repositories.
- **No token holds Administration, Secrets, or organization permissions for
  routine work.**

## Credentials

| Identity | Method | Permissions | Used for |
| --- | --- | --- | --- |
| operator | `gh auth login` over HTTPS | temporary bootstrap/admin scopes | settings, rulesets, org setup |
| operator daily | fine-grained PAT, org-scoped | read-heavy: metadata, contents, pull requests, issues, actions, checks, statuses, deployments, environments, pages, releases, rulesets, projects read; contents, pull requests, issues, workflows write | local opencode, issue/PR work |
| `agent-reactive` | GitHub App | issues, contents, pull requests write; metadata read | event-driven issue/PR work |
| `agent-scheduled` | GitHub App | issues, contents, workflows, pull requests write; metadata read | scheduled runs |
| PR CI, release, Pages | `GITHUB_TOKEN` | declared per workflow | per repository |

No token is shared between two bots or between personal and organization work.

## Job permissions

| Workflow | Needs | Identity |
| --- | --- | --- |
| PR CI | contents: read | `GITHUB_TOKEN` |
| Release and publish | contents: write, packages: write, id-token | `GITHUB_TOKEN` |
| Reactive issue/PR work | issues, contents, pull requests write | `agent-reactive` |
| Scheduled runs | issues, contents, workflows, pull requests write | `agent-scheduled` |
| Interactive local work | read-heavy org-scoped fine-grained PAT | operator |
| Backup | contents: read | operator |

`agent-reactive` and `agent-scheduled` exist for one reason beyond permissions:
pull requests opened with `GITHUB_TOKEN` do not trigger other workflows, so their
CI never runs. App-authored pull requests do.

## Repository selection

- All **42** organization repositories; personal `private`, `wiki`, and
  `records` are excluded.
- Fine-grained tokens allow 50 repositories; per-domain tokens remain possible
  if isolation is ever needed.
- Per-identity is preferred over per-domain because permissions differ by job,
  while a domain is a routing label, not a security boundary.

## Storage and rotation

- Never commit tokens, private keys, or token exports to a repository.
- Organization Apps store credentials in organization secrets only.
- Rotate PATs every 90 days, or immediately when a device or token is suspected
  lost.
- Remove temporary admin sessions when setup work is complete.
- The private personal account is operator-only: no org token, no bot token, no
  automated clone.

## UI checklist

1. Use the GitHub UI for platform administration: repository settings, rulesets,
   app installations, and secrets.
2. Keep personal repositories separate from organization credentials.
3. Configure `agent-reactive` and `agent-scheduled` only on organization repos.
4. Keep no PATs in Actions or repository files.
5. Remove `Actions`, `Workflows`, and `Administration` from routine tokens; use
   the UI or a temporary bootstrap session for those operations.

## Related

- [Identity and naming](https://github.com/organization-oss/json/blob/main/docs/runbooks/identity-naming.md)
- [Operating model](https://github.com/organization-oss/json/blob/main/docs/runbooks/operating-model.md)
- [Auth policy](https://github.com/organization-oss/json/blob/main/governance/auth.json)
