# Changelog

Newest pack first. Each entry names what the pack tightens and who published the research behind it.

## PN-2026-W51

Published 2026-12-18, signed with key `1d6e1d2897eda816`. Pack SHA-256 `e6cc1e0662a09aef708012e0137d7e58571cfe3290c14dbd3f1f331cf1bbc7de`.

- **AI coding tool sign-in stores are secrets (tier 3).** Reading Cursor's, Windsurf's, or VS Code's `User/globalStorage/state.vscdb`, GitHub Copilot's `~/.copilot/hosts.json` or `config.json`, Gemini CLI's `gemini-cli-workspace-token.json` or `.gemini-cli-workspace-master-key`, OpenClaw's `.openclaw/openclaw.json`, Hermes's `.hermes/auth.json`, Claude Desktop's `Claude/claude_desktop_config.json`, or Continue's `.continue/config.json` is refused, Windows paths too. Five additions to `AGENT_KEY_FILE`, 16 drill steps. From [Check Point Research on the Aokigahara stealer](https://research.checkpoint.com/2026/infostealer-riding-the-ai-train) (2026-10-23) and [Sonali Tyagi, Metano, on agent login files requested from exposed AI servers](https://metano.ai/resources/ai-coding-agent-credentials-exposed-ai-servers) (2026-12-16).
- **Read before you apply.** Each of these reads asked a person before (tier 2, a few tier 1) and is now refused. Opening one of these files in an editor through the agent is refused too, as it already is for other secret files. On burgee's drill corpus and held-out sets the pack moves no step and no mutation variant (0 extra questions, 0 tier changes); these are regression checks, not detection claims.
