# groundwork

Plugin do Claude Code que cria projetos novos com a arquitetura padrão do time: monorepo pnpm com app Expo, painel Next.js e API Nest (Prisma), mais `CLAUDE.md`, agentes por modelo, ADRs e pendências. Em projetos existentes, aplica só o fluxo do time (`CLAUDE.md`, agentes, ADRs e pendências), sem mexer na stack. Regras estáveis ficam em modelos neste repo; versões, comandos e config de hospedagem são resolvidos na hora de gerar (Context7 e npm).

## Instalação

```
/plugin marketplace add fgubert/groundwork
/plugin install groundwork@groundwork
```

## Pré-requisitos

`git`, `node` (LTS atual), `pnpm`, `uv` (roda o code-review-graph via `uvx`) e, se o projeto tiver API com banco, `docker`. A skill confere tudo e para listando o que falta.

## Uso

| Comando | Quando |
|---|---|
| `/groundwork:new` | Projeto do zero, numa pasta vazia. |
| `/groundwork:adopt` | Projeto que já existe. |

**Projeto novo:** abra uma pasta vazia no Claude Code e rode `/groundwork:new`. Responda às perguntas, confirme o resumo e a skill gera o projeto, roda install, lint, typecheck e test, e faz o commit inicial.

**Projeto existente:** com a árvore git limpa, rode `/groundwork:adopt` na raiz do repositório. A skill lê o projeto, confirma com você as peças e os comandos detectados e mostra, arquivo por arquivo, o que vai criar ou mesclar. Depois aplica só a camada do Claude (`CLAUDE.md`, agentes, `.claude/settings.json`, `docs/` com ADRs e pendências) numa branch `chore/groundwork-adopt`. Código, dependências, CI e deploy não são alterados: o que estiver fora do padrão do time vira pendência.

## Atualizar uma regra

1. Edite o modelo em `skills/new/templates/` (ou `skills/new/references/`). Os modelos valem para `new` e `adopt`.
2. Suba `version` em `.claude-plugin/plugin.json`.
3. Faça push. Quem já instalou recebe a versão nova ao atualizar o plugin. Projetos já gerados não são atualizados.

## Checklist de versão

Antes de cada versão, gere cada combinação numa pasta temporária vazia e confira install, lint, typecheck e test verdes e a checagem de sobras do SKILL.md (seção 5, item 7) vazia:

- **C1:** app + painel + API, 3 ambientes, hospedagem na API e no painel, EAS no app, push na main = sim, adhd = sim, sem domínio. O `CLAUDE.md` libera push na main.
- **C2:** painel + API, 2 ambientes, hospedagem, push na main = não, adhd = não, com domínio. Nenhuma menção a `i-have-adhd` e `.claude/agents/<dominio>.md` existe.
- **C3:** app + API, 3 ambientes, hospedagem "ainda não sei", push na main = não, adhd = sim, sem domínio. Nenhum arquivo de deploy e `docs/pendencias.md` traz a linha de hospedagem.

Também: pasta com 1 arquivo (a skill para, pergunta e indica o `adopt`) e `PATH` sem `uv` (a skill lista o `uv` e para).

Para o `adopt`, use cópias de repositórios existentes:

- **A1:** projeto Next.js com `CLAUDE.md` próprio, `.claude/settings.json` com hook próprio e `.gitignore`. As regras antigas vão para a seção 7 do `CLAUDE.md`, o hook antigo continua no settings, nenhuma linha do `.gitignore` some e nenhum arquivo de código muda (`git diff --stat main` só mostra `CLAUDE.md`, `.claude/`, `docs/` e `.gitignore`).
- **A2:** projeto sem testes nem CI e com um `.env` rastreado. O `CLAUDE.md` traz `não há` no comando de teste, `docs/pendencias.md` lista testes, CI e o `.env`, e o relatório alerta para trocar os segredos.
- **A3:** árvore suja (a skill para e pede commit) e pasta vazia (a skill indica o `new`).

## Riscos conhecidos

Plugins e MCP (`uvx code-review-graph`, marketplaces de terceiros) são baixados sem versão pinada, direto das fontes, por design: atualizações chegam a todo o time. Revise os changelogs ao atualizar.
