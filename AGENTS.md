# AGENTS.md — unitree-mcp

## Project Identity
- **Name**: unitree-mcp
- **Purpose**: FastMCP wrapper for Unitree Robotics open-source stack
- **Stack**: FastMCP 3.2+, Python 3.11+, MuJoCo, ROS 2
- **Ports**: 11052 (backend + MCP HTTP), 11053 (Vite dashboard)
- **External repos**: `D:\Dev\repos\external\unitree_mujoco`

## Tools (14)
- **9 Sim**: sim_status, load_model, start_sim, stop_sim, get_state, apply_control, list_models, list_jobs, export_frame
- **5 AI**: agentic_sim_workflow, natural_language_control, analyze_sim_state, analyze_sim_logs, discover_model

## Robots
go2, go2w, b2, b2w, h1, h1_2, g1, h2, a2, r1


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
