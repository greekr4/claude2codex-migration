# claude2codex-migration

Claude Code에서 Codex CLI로 개발 환경을 체계적으로 마이그레이션하는 스킬입니다.

## 개요

Claude Code의 설정, MCP 서버, 스킬, 에이전트를 Codex CLI 형식으로 자동 변환합니다.

## 설치

```bash
# Claude Code
npx claude-code skill install greekr4/claude2codex-migration

# 수동 설치
git clone https://github.com/greekr4/claude2codex-migration.git ~/.claude/skills/claude2codex-migration
```

## 사용법

```
/claude2codex-migration          # Claude Code
$claude2codex-migration          # Codex CLI
```

## 변환 대상

| 항목 | Claude Code | Codex CLI |
|------|------------|-----------|
| 설정 디렉토리 | `~/.claude/` | `~/.codex/` |
| 프로젝트 지침 | `CLAUDE.md` | `AGENTS.md` |
| 설정 파일 | `settings.json` | `config.toml` |
| MCP 서버 | `mcp.json` | `config.toml [mcp_servers.*]` |
| 스킬 파일 | `skill.md` | `SKILL.md` |
| 권한 모드 | `acceptEdits` | `sandbox_mode = "workspace-write"` |

## 마이그레이션 4단계

1. **Audit** - 기존 Claude Code 환경 조사
2. **Transform** - 설정, MCP, CLAUDE.md, 에이전트 변환
3. **Batch Convert** - 스킬 일괄 변환
4. **Verify** - TOML 문법, 파일 수, 빈 파일 검증

## 알려진 이슈

| 이슈 | 해결 |
|------|------|
| SKILL.md YAML frontmatter 누락 | `---` frontmatter + name/description 수동 추가 |
| MCP env 변수 미적용 | `[mcp_servers.name.env]` 섹션으로 분리 |
| 심볼릭 링크 스킬 내용 누락 | `readlink -f`로 resolve 후 수동 확인 |

## 참고 자료

- [Codex CLI GitHub](https://github.com/openai/codex)
- [AGENTS.md 오픈 스탠다드](https://agents.md/)
