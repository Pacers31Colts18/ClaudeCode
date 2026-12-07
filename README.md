# ClaudeCode

Claude Code instructions, subagents and settings for IT and endpoint-management work: Intune, Entra, ConfigMgr, Ansible and PowerShell. Copy what you want and change it to fit your environment.

## What's here

| File | Goes to | What it does |
|---|---|---|
| `global/CLAUDE.md` | `~/.claude/CLAUDE.md` | Who you are and how you like to work, for every project |
| `global/agents/doc-lookup.md` | `~/.claude/agents/` | Answers questions from Microsoft Learn and cites the URLs |
| `global/agents/log-triage.md` | `~/.claude/agents/` | Summarizes IME, ConfigMgr, event and Ansible logs |
| `global/agents/ps-reviewer.md` | `~/.claude/agents/` | Read-only PowerShell review against the standard in `workspace/CLAUDE.md` |
| `global/settings.json` | `~/.claude/settings.json` | Model, theme and skill settings |
| `workspace/CLAUDE.md` | The folder that holds your repos | Assistant boot rules and a PowerShell coding standard |
| `workspace/.mcp.json` | The folder you start Claude Code in | Microsoft Learn and Intune settings catalog MCP servers |

## Requirements

- [Claude Code](https://claude.com/claude-code)
- Node.js, for the `intune-settings-catalog-viewer` MCP server, which runs through `npx`

## Install

Clone the repo, then run this from its root in PowerShell. It copies the agents and skips any you already have.

```powershell
git clone https://github.com/Pacers31Colts18/ClaudeCode.git
Set-Location ClaudeCode

$agentPath = Join-Path $HOME '.claude/agents'
$null = New-Item -ItemType Directory -Path $agentPath -Force
Get-ChildItem -Path ./global/agents -Filter *.md |
    Where-Object { -not (Test-Path -LiteralPath (Join-Path $agentPath $_.Name)) } |
    Copy-Item -Destination $agentPath
```

Merge the other files by hand. You may already have your own `CLAUDE.md`, `settings.json` or `.mcp.json`, and copying over them loses your settings.

## Change these before you use them

The files describe my setup. Edit these parts or Claude will follow my habits and look for folders you don't have.

| File | Change |
|---|---|
| `global/CLAUDE.md` | "Who I am", your shell and OS, and the repo path |
| `global/agents/ps-reviewer.md` | The path to the PowerShell standard, `C:\Users\jlove\GitHub\CLAUDE.md` |
| `workspace/CLAUDE.md` | The assistant name (Jarvis), my name and the Obsidian vault path |
| `global/settings.json` | `model`, `theme`, `remoteControlAtStartup` (turns on Remote Control in every session) and `skillOverrides` (turns off skills you may not have) |

If you don't keep notes in Obsidian, delete everything in `workspace/CLAUDE.md` above the `# AGENTS.md: PowerShell Engineer Standard` heading. The standard works without it, apart from its `PSE` function prefix, which you should replace with your own.

## Known limitations

- Paths are written for Windows.
- `.mcp.json` runs the latest version of `intune-settings-catalog-viewer-mcp` through `npx -y`. Review the package and pin a version if that matters to you.
- `CLAUDE.md` files are instructions to a model, not enforced controls. Use permission settings for anything that must not happen.

## Credits

The PowerShell Engineer Standard in `workspace/CLAUDE.md` is by Jim Tyler (powershellengineer.com), published under the MIT licence.
