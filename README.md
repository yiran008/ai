# ai

A personal mirror of selected AI Agent Skills, cherry-picked from upstream
repositories so that I can install them without cloning huge source repos.

Most skills here originate from [wenerme/ai](https://github.com/wenerme/ai),
which in turn aggregates skills from the broader community.

## Install a skill

Using the [`skills`](https://www.npmjs.com/package/skills) CLI
(from [vercel-labs/skills](https://github.com/vercel-labs/skills)):

```bash
# Install a specific skill globally for Cursor
npx skills add yiran008/ai --skill <skill-name> -g -a cursor -y

# Install for Claude Code instead
npx skills add yiran008/ai --skill <skill-name> -g -a claude-code -y

# List skills available in this repo without installing
npx skills add yiran008/ai --list

# Update all installed skills that came from this repo
npx skills update -g -y
```

Skills install into `~/.agents/skills/<skill-name>/`, which is auto-discovered
by Cursor, Claude Code, Codex, and most other agents.

## Available skills

| Skill      | Source                                                                                      | Description                                                              |
| ---------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `glab-cli` | [wenerme/ai](https://github.com/wenerme/ai/tree/main/skills/glab-cli)                       | Interact with GitLab via the `glab` CLI — merge requests, issues, CI/CD. |

## Adding a new skill from upstream

When I want to mirror another skill from `wenerme/ai` (or any source):

```bash
# 1. Pick the skill name and fetch its files directly from raw.githubusercontent.com
SKILL_NAME=your-skill-name
BASE=https://raw.githubusercontent.com/wenerme/ai/main/skills/$SKILL_NAME

mkdir -p skills/$SKILL_NAME/references
curl -fsSLo skills/$SKILL_NAME/SKILL.md "$BASE/SKILL.md"
# Then fetch each file under references/ (list via the GitHub contents API)

# 2. Commit and push
git add skills/$SKILL_NAME
git commit -m "Add $SKILL_NAME skill"
git push

# 3. Install from this repo
npx skills add yiran008/ai --skill $SKILL_NAME -g -a cursor -y
```

For doc-heavy skills (those ending in `-docs`) which can contain hundreds of
MDX files, prefer a one-shot sparse-checkout install directly from the upstream
repo rather than mirroring into this one.

## License

MIT, following the upstream sources.
