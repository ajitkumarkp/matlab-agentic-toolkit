# Kiro Setup Guidance

**Status: EXPERIMENTAL — untested, provided as-is**

This reference file contains Kiro-specific instructions for Phase 3b of the setup skill.

## Overview

Kiro uses a JSON-based MCP configuration and discovers skills from `~/.kiro/skills/` (user-level) or `.kiro/skills/` (workspace-level). Steering files provide additional context and instructions.

Setup automates:

1. **Global MCP config** — write to `~/.kiro/settings/mcp.json`
2. **Global skills** — create symlinks in `~/.kiro/skills/` pointing to `skills-catalog/`

This matches the target workflow: **clone once, setup once, use everywhere**.

---

## Phase 3b: Automation Steps

### Step 1: Read existing config

Read `~/.kiro/settings/mcp.json` as JSON:

```bash
cat ~/.kiro/settings/mcp.json 2>/dev/null
```

If the file exists, parse it. If it doesn't exist, start with an empty config:

```json
{
  "mcpServers": {}
}
```

### Step 2: Add or update MATLAB MCP entry

Merge the MATLAB entry into the `mcpServers` block. Use Python for safe JSON manipulation:

```python
import json
import os

mcp_config_path = os.path.expanduser('~/.kiro/settings/mcp.json')
config = {}
if os.path.exists(mcp_config_path):
    with open(mcp_config_path, 'r') as f:
        config = json.load(f)

if 'mcpServers' not in config:
    config['mcpServers'] = {}

config['mcpServers']['matlab'] = {
    'command': '<MCP_SERVER_PATH>',
    'args': [
        '--matlab-root', '<MATLAB_ROOT>',
        '--matlab-display-mode', '<DISPLAY_MODE>'
    ],
    'disabled': False,
    'autoApprove': []
}

os.makedirs(os.path.dirname(mcp_config_path), exist_ok=True)
with open(mcp_config_path, 'w') as f:
    json.dump(config, f, indent=2)
```

Replace placeholders:
- `<MCP_SERVER_PATH>` — absolute path to the binary (detected in Phase 1)
- `<MATLAB_ROOT>` — absolute path to the MATLAB installation (detected in Phase 1)
- `<DISPLAY_MODE>` — `desktop` (default) or `nodesktop` (from Phase 2 plan)

**Important:** Preserve all other entries in `~/.kiro/settings/mcp.json` — only add or update the `mcpServers.matlab` entry. Do NOT modify the `powers` section or any other existing MCP server entries.

### Step 3: Register global skills

Skills are registered via the shared step (3b-shared in SKILL.md) using the cross-platform helper scripts. For Kiro, skills should be symlinked into `~/.kiro/skills/`:

**macOS / Linux:**
```bash
mkdir -p ~/.kiro/skills

# Create symlinks for each published skill
TOOLKIT_ROOT="<TOOLKIT_ROOT>"
for manifest in $(find "$TOOLKIT_ROOT/skills-catalog" -path '*/skills-catalog/*/*/manifest.yaml' | sort); do
  skill_dir=$(dirname "$manifest")
  skill_name=$(basename "$skill_dir")
  ln -sfn "$skill_dir" "$HOME/.kiro/skills/$skill_name"
  printf 'Linked %s -> %s\n' "$HOME/.kiro/skills/$skill_name" "$skill_dir"
done
```

**Windows PowerShell:**
```powershell
$skillsDir = "$env:USERPROFILE\.kiro\skills"
New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null

Get-ChildItem -Path "<TOOLKIT_ROOT>\skills-catalog" -Recurse -Filter "manifest.yaml" |
  Where-Object { $_.FullName -match '\\skills-catalog\\[^\\]+\\[^\\]+\\manifest\.yaml$' } |
  ForEach-Object {
    $skillDir = $_.DirectoryName
    $skillName = Split-Path $skillDir -Leaf
    $linkPath = Join-Path $skillsDir $skillName
    if (Test-Path $linkPath) { Remove-Item $linkPath -Force -Recurse }
    New-Item -ItemType SymbolicLink -Path $linkPath -Target $skillDir | Out-Null
    Write-Host "Linked $linkPath -> $skillDir"
  }
```

Additionally, run the shared helper script which installs skills to `~/.agents/skills/` (Kiro may also discover skills from there):

```bash
bash "<TOOLKIT_ROOT>/skills-catalog/toolkit/matlab-agentic-toolkit-setup/scripts/install-global-skills.sh" "<TOOLKIT_ROOT>"
```

### Step 4: Create steering file (optional)

Optionally create a workspace-level steering file for the toolkit directory:

```bash
mkdir -p "<TOOLKIT_ROOT>/.kiro/steering"
```

Write `<TOOLKIT_ROOT>/.kiro/steering/matlab-toolkit.md`:

```markdown
---
inclusion: auto
---

# MATLAB Agentic Toolkit

Use the toolkit's setup skill when the user asks to install, configure, update, or validate this repository for an AI coding agent.

- Primary setup skill: `skills-catalog/toolkit/matlab-agentic-toolkit-setup/SKILL.md`

For MATLAB implementation tasks, prefer the domain skills under `skills-catalog/`. Each plugin directory (e.g., `matlab-core/`) contains skills with a `SKILL.md` and `manifest.yaml`.
```

---

## Platform Details

| Setting | Value |
|---------|-------|
| User-level MCP config | `~/.kiro/settings/mcp.json` |
| Workspace-level MCP config | `.kiro/settings/mcp.json` |
| MCP key name | `"mcpServers"` |
| User-level skills | `~/.kiro/skills/` |
| Workspace-level skills | `.kiro/skills/` |
| Steering files | `~/.kiro/steering/` (global) or `.kiro/steering/` (workspace) |

**Quirks:**
- Kiro merges MCP configs with precedence: user config < workspace1 < workspace2 (later workspaces override)
- In multi-root workspaces, each workspace folder can have its own config at `.kiro/settings/mcp.json`
- Skills can be delivered via user-level `~/.kiro/skills/` or workspace-level `.kiro/skills/`
- Steering files with `inclusion: auto` in front matter are automatically included in context
- Steering files with `inclusion: manual` require explicit user reference via `#` in chat
- Kiro supports Powers (marketplace integrations) but these are separate from direct MCP config
- The `autoApprove` array in the MCP config lists tool names the user wants auto-approved
- The `disabled` field allows enabling/disabling an MCP server without removing its config

---

## Fallback (Manual Setup)

If automation encounters an error, provide the user with manual instructions:

### Option A: Global setup (manual)

> 1. Open `~/.kiro/settings/mcp.json` in a text editor (create the file and directory if they don't exist)
> 2. Add or merge the `matlab` entry under `"mcpServers"`:
>    ```json
>    {
>      "mcpServers": {
>        "matlab": {
>          "command": "/path/to/matlab-mcp-core-server",
>          "args": [
>            "--matlab-root", "/path/to/MATLAB/R2025b",
>            "--matlab-display-mode", "desktop"
>          ],
>          "disabled": false,
>          "autoApprove": []
>        }
>      }
>    }
>    ```
> 3. Kiro will automatically reconnect to the new MCP server (or use the command palette: "Reconnect MCP Servers")

### Option B: Project-level setup

> For a single project, create `.kiro/settings/mcp.json` in the project root:
> ```json
> {
>   "mcpServers": {
>     "matlab": {
>       "command": "/path/to/matlab-mcp-core-server",
>       "args": [
>         "--matlab-root", "/path/to/MATLAB/R2025b",
>         "--matlab-display-mode", "desktop"
>       ],
>       "disabled": false,
>       "autoApprove": []
>     }
>   }
> }
> ```

For skills, create symlinks in `~/.kiro/skills/`:
```bash
mkdir -p ~/.kiro/skills
for manifest in $(find /path/to/matlab-agentic-toolkit/skills-catalog -path '*/skills-catalog/*/*/manifest.yaml' | sort); do
  skill_dir=$(dirname "$manifest")
  skill_name=$(basename "$skill_dir")
  ln -sfn "$skill_dir" "$HOME/.kiro/skills/$skill_name"
done
```

---

## Verification

After the setup skill completes:

1. **Check config file:**
   ```bash
   cat ~/.kiro/settings/mcp.json | grep -A5 matlab
   ```
   Should contain the `matlab` entry with correct paths.

2. **Check skills symlinks:**
   ```bash
   ls -la ~/.kiro/skills/
   ```
   Should show symlinks to skill directories.

3. **In Kiro:**
   - Kiro auto-reconnects MCP servers on config changes (or use command palette "Reconnect MCP Servers")
   - Ask: "What version of MATLAB is running?"
   - If MATLAB tools are available, setup was successful

---

## Implementation Notes for Setup Skill

The setup skill (SKILL.md Phase 3b) should:

1. Call this reference and follow the steps above
2. Use Python `json` module for safe JSON merge (always available, no extra dependencies)
3. Always preserve existing entries (no wholesale replacement)
4. Create symlinks in `~/.kiro/skills/` in addition to the shared `~/.agents/skills/` location
5. Echo back the path written to and skill symlinks created
6. If anything fails, provide the manual fallback instructions above

See SKILL.md Phase 3b for the implementation.

----

Copyright 2026 The MathWorks, Inc.

----
