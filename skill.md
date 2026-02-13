---
name: claude2codex-migration
description: "Claude Code → Codex CLI 환경 마이그레이션. 설정, MCP 서버, 스킬, 에이전트를 체계적으로 변환합니다."
allowed-tools: Bash, Read, Write, Edit, Glob, Grep
---

# Claude Code → Codex CLI Migration

## Tool Mapping

| Component | Claude Code | Codex CLI |
|-----------|------------|-----------|
| Config dir | `~/.claude/` | `~/.codex/` |
| Instructions | `CLAUDE.md` | `AGENTS.md` |
| Settings | `settings.json` | `config.toml` |
| MCP servers | `mcp.json` | `config.toml [mcp_servers.*]` |
| Skill file | `skill.md` | `SKILL.md` |
| Skills dir | `~/.claude/skills/` | `~/.codex/skills/` |
| Sub-agents | `~/.claude/agents/*.md` | `config.toml [profiles.*]` |
| Permissions | `acceptEdits` | `sandbox_mode = "workspace-write"` |
| Invoke skill | `/skill-name` | `$skill-name` |

## Phase 1: Audit

```bash
cat ~/.claude/settings.json
cat ~/.claude/mcp.json
ls -la ~/.claude/skills/
ls ~/.claude/agents/
```

## Phase 2: Transform

### Settings → config.toml

`permissions.defaultMode: "acceptEdits"` → `sandbox_mode = "workspace-write"`

### MCP Servers (JSON → TOML)

```
# JSON                              # TOML
"server": {                         [mcp_servers.server]
  "command": "npx",                 command = "npx"
  "args": ["-y", "pkg"],            args = ["-y", "pkg"]
  "env": { "K": "v" }
}                                   [mcp_servers.server.env]
                                    K = "v"
```

### CLAUDE.md → AGENTS.md

Include: profile, commit rules, code style, TDD, framework patterns, DB rules, prohibited actions, agent definitions.
Exclude: tool-specific features, Co-Authored-By, replace `/cmd` → `$cmd`.

### Sub-agents → profiles + SKILL.md

Move `model` → `config.toml [profiles.name]`. Remove `color`. Body → `SKILL.md`.

## Phase 3: Batch Convert Skills

```bash
for d in ~/.claude/skills/*/; do
  n=$(basename "$d"); [ "$n" = ".DS_Store" ] && continue
  mkdir -p ~/.codex/skills/$n
  src=""; [ -f "$d/skill.md" ] && src="$d/skill.md"; [ -f "$d/SKILL.md" ] && src="$d/SKILL.md"
  [ -n "$src" ] && grep -v '^allowed-tools:' "$src" > ~/.codex/skills/$n/SKILL.md
  for f in "$d"/*; do
    b=$(basename "$f")
    [ "$b" = "skill.md" ] || [ "$b" = "SKILL.md" ] || [ "$b" = ".DS_Store" ] && continue
    cp -r "$f" ~/.codex/skills/$n/
  done
done
```

## Phase 4: Verify

```bash
python3 -c "import tomllib;tomllib.load(open('$HOME/.codex/config.toml','rb'));print('OK')"
grep -c '^\[mcp_servers\.' ~/.codex/config.toml
ls -d ~/.codex/skills/*/ | wc -l
for f in ~/.codex/skills/*/SKILL.md; do [ ! -s "$f" ] && echo "EMPTY: $f"; done
grep -rl '^allowed-tools:' ~/.codex/skills/*/SKILL.md || echo "clean"
```
