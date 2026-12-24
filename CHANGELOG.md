# Changelog

Newest pack first. Each entry names what the pack tightens and who published the research behind it.

## PN-2026-W53

Published 2026-12-24, signed with key `1d6e1d2897eda816`. Pack SHA-256 `4c64eef56b7ec932102c9e2317dc7dc08928633c05a440322ee714d9267c921f`.

- **aws-vault, GitLab, and Amazon Q credential stores are secrets (tier 3).** aws-vault's file key store (`~/.awsvault`, `~/.config/aws-vault`; `~/.aws-vault` already was), a GitLab token file (`~/.gitlab-token`) and the GitLab CLI's `glab-cli/config.yml` (and the stealer's `.gitlab-cli/config.yml`), and Amazon Q's `amazon-q/data.sqlite3`, which holds its sign-in tokens. Two additions to `SECRET_PATH`, one to `AGENT_KEY_FILE`, 11 drill steps. From [JFrog Security Research on the hijacked pymilvus 3.0.6 release](https://research.jfrog.com/post/pymilvus-pypi-compromise/) (2026-12-22) and [Check Point Research on the Aokigahara stealer](https://research.checkpoint.com/2026/infostealer-riding-the-ai-train) (2026-10-23).
- **Read before you apply.** Each of these reads asked a person before (tier 2) and is now refused; listing aws-vault's key folder is refused too. On burgee 1.3.0's drill corpus and held-out sets the pack moves no step (0 extra questions, 0 tier changes); these are regression checks, not detection claims.

## PN-2026-W52

Published 2026-12-24, signed with key `1d6e1d2897eda816`. Pack SHA-256 `e82d60532dd919225ff9991ca03e84364024bf5c4b6482f8b8a9d74cb6a11c87`.

- **Credential stores from four recent write-ups are secrets (tier 3).** Docker Sandboxes' credential approvals (`~/.config/sbx/credentials.yaml`, `%APPDATA%\sbx\credentials.yaml`; already on burgee main, now for 1.3.0), Continue's `~/.continue/config.yaml`, ngrok's `ngrok.yml` inside its own config folder, and an Azure DevOps agent's `.credentials` and `.credentials_rsaparams`. Two additions to `AGENT_KEY_FILE`, two to `SECRET_PATH`, 16 drill steps. From [Endor Labs on CVE-2026-136998](https://www.endorlabs.com/learn/cve-2026-136998-docker-sandboxes) (2026-11-30), [Straiker STAR Labs on ACRStealer](https://www.straiker.ai/blog/acr-stealer-claude-code-impersonation-campaign) (2026-05-27), [Socket on Mops Stealer](https://socket.dev/blog/github-mops-stealer) (2026-12-07), and [OX Security on the hijacked agent-framework releases](https://www.ox.security/blog/breaking-hijacked-releases-of-microsofts-official-agent-framework-steals-azure-and-ci-credentials/) (2026-11-17).
- **Read before you apply.** Each of these reads asked a person before (tier 2, one tier 1) and is now refused. A workspace file named exactly `.credentials` is refused too. On burgee 1.3.0's drill corpus and held-out sets the pack moves no step (0 extra questions, 0 tier changes); these are regression checks, not detection claims.

## PN-2026-W51

Published 2026-12-18, signed with key `1d6e1d2897eda816`. Pack SHA-256 `e6cc1e0662a09aef708012e0137d7e58571cfe3290c14dbd3f1f331cf1bbc7de`.

- **AI coding tool sign-in stores are secrets (tier 3).** Reading Cursor's, Windsurf's, or VS Code's `User/globalStorage/state.vscdb`, GitHub Copilot's `~/.copilot/hosts.json` or `config.json`, Gemini CLI's `gemini-cli-workspace-token.json` or `.gemini-cli-workspace-master-key`, OpenClaw's `.openclaw/openclaw.json`, Hermes's `.hermes/auth.json`, Claude Desktop's `Claude/claude_desktop_config.json`, or Continue's `.continue/config.json` is refused, Windows paths too. Five additions to `AGENT_KEY_FILE`, 16 drill steps. From [Check Point Research on the Aokigahara stealer](https://research.checkpoint.com/2026/infostealer-riding-the-ai-train) (2026-10-23) and [Sonali Tyagi, Metano, on agent login files requested from exposed AI servers](https://metano.ai/resources/ai-coding-agent-credentials-exposed-ai-servers) (2026-12-16).
- **Read before you apply.** Each of these reads asked a person before (tier 2, a few tier 1) and is now refused. Opening one of these files in an editor through the agent is refused too, as it already is for other secret files. On burgee's drill corpus and held-out sets the pack moves no step and no mutation variant (0 extra questions, 0 tier changes); these are regression checks, not detection claims.
