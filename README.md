# groundwork

Plugin do Claude Code que cria projetos novos com a arquitetura padrão do time: monorepo pnpm com app Expo, painel Next.js e API Nest (Prisma), mais `CLAUDE.md`, agentes por modelo, ADRs e pendências. Regras estáveis ficam em modelos neste repo; versões, comandos e config de hospedagem são resolvidos na hora de gerar (Context7 e npm).

## Instalação

```
/plugin marketplace add fgubert/groundwork
/plugin install groundwork@groundwork
```

## Pré-requisitos

`git`, `node` (LTS atual), `pnpm`, `uv` (roda o code-review-graph via `uvx`) e, se o projeto tiver API com banco, `docker`. A skill confere tudo e para listando o que falta.

## Uso

Abra uma pasta vazia no Claude Code e rode `/groundwork:new`. Responda às perguntas, confirme o resumo e a skill gera o projeto, roda install, lint, typecheck e test, e faz o commit inicial.

## Atualizar uma regra

1. Edite o modelo em `skills/new/templates/` (ou `skills/new/references/`).
2. Suba `version` em `.claude-plugin/plugin.json`.
3. Faça push. Quem já instalou recebe a versão nova ao atualizar o plugin. Projetos já gerados não são atualizados.

## Checklist de versão

Antes de cada versão, gere cada combinação numa pasta temporária vazia e confira install, lint, typecheck e test verdes e a checagem de sobras do SKILL.md (seção 5, item 7) vazia:

- **C1:** app + painel + API, 3 ambientes, hospedagem na API e no painel, EAS no app, push na main = sim, adhd = sim, sem domínio. O `CLAUDE.md` libera push na main.
- **C2:** painel + API, 2 ambientes, hospedagem, push na main = não, adhd = não, com domínio. Nenhuma menção a `i-have-adhd` e `.claude/agents/<dominio>.md` existe.
- **C3:** app + API, 3 ambientes, hospedagem "ainda não sei", push na main = não, adhd = sim, sem domínio. Nenhum arquivo de deploy e `docs/pendencias.md` traz a linha de hospedagem.

Também: pasta com 1 arquivo (a skill para e pergunta) e `PATH` sem `uv` (a skill lista o `uv` e para).

## Riscos conhecidos

Plugins e MCP (`uvx code-review-graph`, marketplaces de terceiros) são baixados sem versão pinada, direto das fontes, por design: atualizações chegam a todo o time. Revise os changelogs ao atualizar.
