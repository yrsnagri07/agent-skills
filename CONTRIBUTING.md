# Contributing to agent-skills

Thanks for contributing! Every skill in this repo follows the open Agent Skills standard (`agentskills.io`).

## How to Add a Skill
1. Fork this repository.
2. Create a new folder inside `skills/` using lowercase letters and hyphens (e.g., `skills/api-debugger/`).
3. Add a `SKILL.md` file inside that folder with valid YAML frontmatter:
   - `name`: Must match your folder name exactly (max 64 chars, lowercase + hyphens).
   - `description`: What the skill does and when an agent should trigger it (max 1024 chars).
4. Keep `SKILL.md` under 500 lines. Put heavy docs in `references/` and helper code in `scripts/`.
5. Open a Pull Request and fill out the PR checklist.