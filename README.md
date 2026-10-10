# Cidadão.AI Skills

Skills do Anthropic [Skill format](https://github.com/anthropics/skills) para trabalhar no ecossistema **Cidadão.AI** — plataforma multi-agente de transparência governamental brasileira.

**Audiência:** estagiários, contribuidores e qualquer dev que precise navegar o backend, frontend, dashboard ou hub da Cidadão.AI.

## Skills incluídas

| Skill | Quando carrega | Propósito |
|-------|----------------|-----------|
| `cidadao-ai-agents` | Trabalho com agentes (zumbi.py, anita.py, etc.) | Catálogo dos 20 agentes, categorias, padrão de invocação |
| `cidadao-ai-architecture` | Mudanças em arquitetura, services, LLM providers | Request flow, fallback Maritaca→Anthropic, lazy loading, CQRS+Events |
| `cidadao-ai-conventions` | Editar/testar/deployar | env vars obrigatórias, RLS, Alembic, pytest-asyncio auto, lint/format |
| `cidadao-ai-data` | Integração com Portal da Transparência, dadosabertos | APIs federais, datasets, federal_apis routes |
| `cidadao-ai-onboarding` | Estagiário novo / primeira contribuição | Setup, primeira PR, code review checklist |

## Instalação

### Para Claude Code (CLI)

```bash
# clone ao lado do seu workspace
git clone https://github.com/anderson-ntlabs/cidadao-ai-skill.git /media/anderson-henrique/ARQUIVOS/07-ferramentas/skills/cidadao-ai-skill

# linkar como user-level skills (persistem entre projetos)
mkdir -p ~/.claude/skills
ln -sfn /media/anderson-henrique/ARQUIVOS/07-ferramentas/skills/cidadao-ai-skill/cidadao-ai-agents       ~/.claude/skills/cidadao-ai-agents
ln -sfn /media/anderson-henrique/ARQUIVOS/07-ferramentas/skills/cidadao-ai-skill/cidadao-ai-architecture ~/.claude/skills/cidadao-ai-architecture
ln -sfn /media/anderson-henrique/ARQUIVOS/07-ferramentas/skills/cidadao-ai-skill/cidadao-ai-conventions  ~/.claude/skills/cidadao-ai-conventions
ln -sfn /media/anderson-henrique/ARQUIVOS/07-ferramentas/skills/cidadao-ai-skill/cidadao-ai-data         ~/.claude/skills/cidadao-ai-data
ln -sfn /media/anderson-henrique/ARQUIVOS/07-ferramentas/skills/cidadao-ai-skill/cidadao-ai-onboarding   ~/.claude/skills/cidadao-ai-onboarding
```

### Para o repo Cidadão.AI especificamente

```bash
cd cidadao.ai-backend
mkdir -p .claude/skills
git clone https://github.com/anderson-ntlabs/cidadao-ai-skill.git .claude/skills/_cidadao-ai
# .gitignore: .claude/skills/_cidadao-ai/
```

## Atualização

```bash
cd /media/anderson-henrique/ARQUIVOS/07-ferramentas/skills/cidadao-ai-skill && git pull
```

## Manutenção

- Owner: [@anderson-ntlabs](https://github.com/anderson-ntlabs)
- Reports/PRs: bem-vindos
- Conteúdo derivado de `cidadao.ai-backend/CLAUDE.md` e `.claude/rules/cidadao-ai.md`

## Licença

MIT — ver `LICENSE.txt`. Skills são instruções para LLMs; não contêm código proprietário do Cidadão.AI.
