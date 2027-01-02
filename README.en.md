# Fangcuntai Skills

Turn a school message into a homework checklist, make a read-along card, or explain a jump in household spending. Each of these five open-source Agent Skills can work with material you paste. Connect Fangcuntai MCP 1.9.0 to use the same study tasks, ledger and notes as the mobile app.

[简体中文](README.md) · [Desktop setup guide](https://www.fangcuntai.com/en/posts/desktop-assistant-mcp/) · [MCP on npm](https://www.npmjs.com/package/@fangcuntai/fangcuntai-mcp)

## Try a school message

Install the study skill and paste this prompt. You can try it without a Fangcuntai account.

> Use $fangcuntai-study to make a checklist only. The teacher wrote on December 8: Math workbook page 14, parent signature tonight. Correction, page 15. Read Unit 3 three times in total from December 8 through 10. Submit one recording on the 10th.

| Date | Assignment | Hand in |
|---|---|---|
| Dec 8 | Math workbook, page 15 | Parent signature tonight |
| Dec 8–10 | Unit 3, three readings in total | One recording on Dec 10 |

With MCP connected, try “The year is 2026. Check Sam’s collection for duplicates, attach `English/Unit3.mp3` to the English task and show me the changes before saving.”

## Pick a skill

| Skill | Example request |
|---|---|
| [Study planner](skills/fangcuntai-study/SKILL.md) | Count this week's assignments once each, even if one spans three days. What materials do we need? |
| [Reading practice](skills/fangcuntai-reading/SKILL.md) | Make a read-along card from the Unit 3 audio. Check for an existing transcript and translation first. |
| [Spending review](skills/fangcuntai-spending/SKILL.md) | Last month we spent 1200 on food and 300 on transit. This month it was 980, 360 and 680 for glasses. Why did spending rise? |
| [Bookkeeping](skills/fangcuntai-bookkeeping/SKILL.md) | Reconcile my wallet and bank statements by order ID. Flag uncertain matches. |
| [Family notes](skills/fangcuntai-notes/SKILL.md) | Group the renovation note by room, highlight delivery dates and check off the paid deposit. Show me a preview first. |

## Install

These commands track the `main` branch on GitHub. The first lists available skills and the second installs all five for your Codex user account.

```bash
npx skills add curtis-go/fangcuntai-skills --list
npx skills add curtis-go/fangcuntai-skills --skill '*' --agent codex -g
```

Claude Code users can install just the two study skills.

```bash
npx skills add curtis-go/fangcuntai-skills --skill fangcuntai-study fangcuntai-reading --agent claude-code -g
```

Alternatively, copy individual folders from `skills/` into `~/.agents/skills/` for Codex or `~/.claude/skills/` for Claude Code. Start a new session and select a skill or describe the task. The instructions are written in Chinese and ask the assistant to reply in your language.

## Versions and updates

All five skills share one version and can be installed individually. See [GitHub Releases](https://github.com/curtis-go/fangcuntai-skills/releases) for tagged versions and the [changelog](CHANGELOG.md) for changes and MCP requirements. Working with pasted material requires no MCP server.

| Skills version | Minimum MCP version for mobile access |
|---|---|
| `v1.0.0` | `1.9.0` |

To pin a release, append its tag to the repository name. Run the command again with a different tag to upgrade or roll back. Replace `'*'` with `fangcuntai-study` to install only the study planner.

```bash
npx skills add curtis-go/fangcuntai-skills@v1.0.0 --skill '*' --agent codex -g
```

If you installed from `main` above, check for updates and update just the Fangcuntai skills installed for your user account. For manual installations, copy the complete skill folders again.

```bash
npx skills check -g --source curtis-go/fangcuntai-skills
npx skills update -g --source curtis-go/fangcuntai-skills
```

## Connect the mobile app

1. Use Node.js 18+ and a client that can run a local MCP server. In Fangcuntai, open **Me → AI settings → Connect desktop assistant**. Choose a family and permissions. Generate a new token if you need different permissions.
2. For clients using `mcpServers`, merge the entry below and replace the placeholder locally. In Codex, set the same `command` and `args` under `[mcp_servers.fangcuntai]` in `~/.codex/config.toml` and add the variables under `[mcp_servers.fangcuntai.env]`. Keep the token out of chats and source control.
3. Restart the client and ask “List the current family's study collections, read only.” Look for `list_study_collections` in the tool list if upgrading from an earlier version.

```json
{
  "mcpServers": {
    "fangcuntai": {
      "command": "npx",
      "args": ["-y", "@fangcuntai/fangcuntai-mcp@1.9.0"],
      "env": {
        "FANGCUNTAI_API": "https://api-service.fangcuntai.com",
        "FANGCUNTAI_TOKEN": "hm_at_REPLACE_ME"
      }
    }
  }
}
```

| Task | Token permissions |
|---|---|
| Read collections, calendar, tasks and existing recognition results | View today's learning |
| Add collections or tasks and upload files | Manage learning. Add View today's learning for duplicate checks, edits, recognition and translation |
| Review spending | View transactions for details and View stats for summaries |
| Save entries or notes | Add / delete entries or Write notes. Select both for linking |

**Study attachments.** To upload images, audio, video or PDFs, add `"FANGCUNTAI_STUDY_DIR": "/Users/me/Study"` to `env` using the absolute path to a dedicated folder. Refer to files by relative path. Each file can be up to 50 MB. Text tasks need no folder. Family members with study access can see collections and attachments.

**Confirmation.** The assistant shows a preview and asks for your approval once before saving. Image OCR, audio transcription and reference translation each require separate approval. You can revoke access at any time in the app.

## Contribute

Share a redacted example, expected result and actual behavior. Keep each new skill independently installable under `skills/<name>/SKILL.md`. The skills and examples in this directory are available under the [MIT License](LICENSE).
