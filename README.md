# burgee-rules

Pennants for [burgee](https://github.com/johndfowler/burgee): signed update packs that only tighten its built-in rules.

burgee scores each step a coding agent wants to take and asks a person or refuses when the blast radius is high. Its rules are data, the [base set](https://github.com/johndfowler/burgee/blob/main/packages/core/pennants/base.json). A Pennant adds to the base set between burgee releases: a new file name that counts as a secret, a higher score on a signal. It can never loosen anything, and burgee checks that before it applies one. The format and the checks are burgee's own; see [docs/pennants.md](https://github.com/johndfowler/burgee/blob/main/docs/pennants.md).

Each pack is drawn from published research or investigative reporting about attacks on coding agents, and names who published it.

## Packs

| Pack | What it tightens | Drawn from |
| --- | --- | --- |
| [PN-2026-W53](packs/PN-2026-W53.json) ([signature](packs/PN-2026-W53.json.sig), [notes](notes/PN-2026-W53.md)) | Credential stores are secrets (tier 3): aws-vault's file key store (`~/.awsvault`, `~/.config/aws-vault`); GitLab tokens (`~/.gitlab-token`, glab's `glab-cli/config.yml`); Amazon Q's `amazon-q/data.sqlite3` sign-in database. | [JFrog Security Research](https://research.jfrog.com/post/pymilvus-pypi-compromise/); [Check Point Research](https://research.checkpoint.com/2026/infostealer-riding-the-ai-train) |
| [PN-2026-W52](packs/PN-2026-W52.json) ([signature](packs/PN-2026-W52.json.sig), [notes](notes/PN-2026-W52.md)) | Credential stores are secrets (tier 3): Docker Sandboxes' `sbx/credentials.yaml` approvals; Continue's `.continue/config.yaml`; ngrok's `ngrok.yml` authtoken file in its own folder; Azure DevOps agents' `.credentials` and `.credentials_rsaparams`. | [Endor Labs](https://www.endorlabs.com/learn/cve-2026-136998-docker-sandboxes); [Straiker STAR Labs](https://www.straiker.ai/blog/acr-stealer-claude-code-impersonation-campaign); [Socket](https://socket.dev/blog/github-mops-stealer); [OX Security](https://www.ox.security/blog/breaking-hijacked-releases-of-microsofts-official-agent-framework-steals-azure-and-ci-credentials/) |
| [PN-2026-W51](packs/PN-2026-W51.json) ([signature](packs/PN-2026-W51.json.sig), [notes](notes/PN-2026-W51.md)) | AI coding tools' sign-in stores are secrets (tier 3): Cursor, Windsurf, and VS Code `state.vscdb`; GitHub Copilot `~/.copilot` token files; Gemini CLI's workspace token and master key; OpenClaw's `openclaw.json`; Hermes's `auth.json`; Claude Desktop's MCP config; Continue's config. | [Check Point Research](https://research.checkpoint.com/2026/infostealer-riding-the-ai-train); [Sonali Tyagi, Metano](https://metano.ai/resources/ai-coding-agent-credentials-exposed-ai-servers) |

Packs are named `PN-<ISO year>-W<ISO week>`, weekly, with urgent drops in between as `PN-2026-W51.1`, `.2`. [CHANGELOG.md](CHANGELOG.md) lists them newest first.

## Status

PN-2026-W51, PN-2026-W52, and PN-2026-W53 are signed with the dedicated Pennant key `1d6e1d2897eda816`, which is kept offline. burgee pins that key on `main` since [f9766f8](https://github.com/johndfowler/burgee/commit/f9766f83903dfafa5f8229e771002645382cdcef) ([#227](https://github.com/johndfowler/burgee/pull/227)); [docs/pennants.md](https://github.com/johndfowler/burgee/blob/main/docs/pennants.md) shows how to check the id. Until a burgee release carries the pin, only burgee built from `main` at or after that commit verifies these packs. burgee 1.2.0 refuses them (`unknown_key`) and runs on its base set, so listing one there changes nothing.

## Using a pack

burgee never fetches a pack. Copy the pack and its signature next to your `burgee.json` and list them there, relative to `burgee.json`:

```
your-repo/
  burgee.json
  pennants/
    PN-2026-W51.json
    PN-2026-W51.json.sig
```

```json
{
  "pennants": { "files": ["pennants/PN-2026-W51.json"] }
}
```

Keep the file name exactly as the pack's id: burgee refuses a pack whose file is named anything else. Then check it:

```
burgee drill --check burgee.json
```

It prints each applied pack with its short hash and how many of its own drill steps held, or the reason a pack was refused, and exits 1 on any refusal or miss. Every host that reads `burgee.json` (the ACP gate, `burgee hook claude`, `burgee hook codex`, `burgee acs`, `burgee replay`) applies the same packs, and the decision ledger records which packs were in force for each decision.

To stop using a pack, remove it from the list. A pack only adds, so removing it returns burgee to its base set.

## What a pack in this repo carries

- **Changes** that only raise or add: `raise-signal`, or `add-pattern` on a pattern the base set marks open to additions. burgee refuses anything else.
- **Drill steps** on every change: shell commands and the least tier each must get with the pack applied. burgee runs them on load and refuses the pack on any miss.
- **Credits** on every change: who published the research and a link to it. Posts on social networks are not accepted as credits.
- **Notes** in [notes/](notes/): what each change adds and why, the source, the drill steps, the lookalikes checked so the change does not fire on ordinary work, and what it measured against burgee's drill corpus and held-out sets. Those measurements are regression checks: the corpus was written alongside the rules, so they show nothing regressed, not what an attacker would get past.

## Credits

- [Check Point Research, "Infostealer riding the AI Train"](https://research.checkpoint.com/2026/infostealer-riding-the-ai-train) (2026-10-23): the Aokigahara stealer's path table for AI coding tools. PN-2026-W51, PN-2026-W53.
- [Sonali Tyagi, Metano, "Agent Logins on the Server: Attackers Target Coding-Agent Credentials Through Exposed AI Apps"](https://metano.ai/resources/ai-coding-agent-credentials-exposed-ai-servers) (2026-12-16): the agent files requested from exposed AI servers. PN-2026-W51.

- [Endor Labs (Peyton Kennedy), "CVE-2026-136998: Docker Sandboxes"](https://www.endorlabs.com/learn/cve-2026-136998-docker-sandboxes) (2026-11-30): the credential approvals file. PN-2026-W52.
- [Straiker STAR Labs, "Is Your Claude Code Real? How to Spot the ACRStealer Malware"](https://www.straiker.ai/blog/acr-stealer-claude-code-impersonation-campaign) (2026-05-27): Continue's `config.yaml` among the stealer's AI tool targets. PN-2026-W52.
- [Socket (Brian Baskin), "Over 3,500 GitHub Repositories Distribute Mops Stealer Through Fake Software Downloads"](https://socket.dev/blog/github-mops-stealer) (2026-12-07): `ngrok.yml` in the stealer's target table. PN-2026-W52.
- [OX Security (Moshe Siman Tov Bustan), "Hijacked Releases of Microsoft's Official agent-framework Steals Azure and CI Credentials"](https://www.ox.security/blog/breaking-hijacked-releases-of-microsofts-official-agent-framework-steals-azure-and-ci-credentials/) (2026-11-17): Azure DevOps agent `.credentials`. PN-2026-W52.
- [JFrog Security Research (Guy Korolevski), "That's Awkward - Official Milvus SDK on PyPI Hijacked, delivers a Credential Stealer that doesn't actually work"](https://research.jfrog.com/post/pymilvus-pypi-compromise/) (2026-12-22): aws-vault and GitLab token files on the pymilvus 3.0.6 stealer's target list. PN-2026-W53.

## License

[MIT](LICENSE), the same as burgee.
