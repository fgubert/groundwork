# groundwork

**Um jeito fácil para começar qualquer projeto de desenvolvimento com o Claude Code.**

O groundwork é um plugin do Claude Code que monta, em minutos, a base que normalmente leva semanas de ajuste: um `CLAUDE.md` com regras claras, subagentes especializados por modelo, segurança em cada passo e uma memória do projeto versionada no próprio repositório. Funciona em projeto novo, gerando a stack inteira, ou em projeto que já existe, sem tocar no seu código.

## Por que usar

- **Plano antes de código.** Toda demanda passa por brainstorming, plano versionado e a sua aprovação explícita. Nada é implementado no escuro.
- **O modelo certo para cada tarefa.** O Opus planeja e revisa, o Sonnet implementa e o Haiku faz o trabalho mecânico. Você gasta menos sem perder qualidade.
- **Segurança embutida.** Código escrito com práticas seguras, revisão de segurança em cada diff e checagem antes do merge.
- **Nada de documentação desatualizada.** Versões, comandos e configuração de hospedagem são consultados na hora (Context7 e npm), nunca de memória, e as versões ficam pinadas.
- **O projeto lembra das decisões.** ADRs, pendências, atalhos técnicos e briefing ficam em `docs/`, versionados junto com o código.
- **Explora antes de mudar.** Um grafo do código (code-review-graph) mostra quem chama o quê e o impacto de cada mudança antes de ela acontecer.
- **Só o necessário.** Sem abstração que ninguém pediu e com testes onde há lógica de verdade.

## Três comandos

| Comando | Quando | O que faz |
|---|---|---|
| `/groundwork:new` | Projeto do zero, numa pasta vazia | Gera a stack inteira e o fluxo de trabalho, verifica tudo e faz o commit inicial. |
| `/groundwork:adopt` | Projeto que já existe, em qualquer stack | Aplica só o fluxo de trabalho, sem alterar código, dependências, CI nem deploy. |
| `/groundwork:architecture` | Projeto que já usa o groundwork | Gera `docs/arquitetura.html`, uma página visual e autocontida com a arquitetura e o porquê de cada escolha. |

### `/groundwork:new`: projeto novo, pronto para produção

Você escolhe as peças e a skill gera um monorepo pnpm com:

- **App mobile** em Expo, **painel web** em Next.js e **API** em Nest com Prisma. Use só as peças de que precisar.
- Biome para lint e format, Vitest para testes e TypeScript único em todas as peças.
- Variáveis de ambiente validadas na subida, `docker-compose` local só com o necessário e CI com permissões mínimas.
- Arquivos de deploy para o provedor que você escolher, ou uma pendência anotada se ainda não souber.
- `CLAUDE.md`, agentes, ADRs e pendências já preenchidos com as decisões tomadas.

Antes de entregar, a skill roda install, lint, typecheck e test e mostra a saída.

### `/groundwork:adopt`: o mesmo fluxo no projeto que você já tem

Com a árvore git limpa, rode o comando na raiz do repositório. A skill:

1. Lê o projeto: stack, comandos de lint, typecheck e test, hospedagem e a configuração do Claude que já existe.
2. Confirma com você o que detectou.
3. Mostra, arquivo por arquivo, o que vai criar ou mesclar. Seu `CLAUDE.md`, seus hooks e seu `.gitignore` são preservados.
4. Aplica tudo numa branch `chore/groundwork-adopt`, pronta para você revisar.

O que estiver fora do padrão, como falta de testes, falta de CI ou um `.env` no git, vira uma lista de pendências, não uma mudança surpresa.

### `/groundwork:architecture`: a arquitetura numa página

Rode na raiz de um projeto criado com `new` ou adotado com `adopt`. A skill lê o que o groundwork já mantém (`docs/briefing.md`, `docs/decisoes.md`, `docs/pendencias.md`, `docs/atalhos-tecnicos.md`, o `CLAUDE.md`) e o grafo do code-review-graph, confirma no código e gera `docs/arquitetura.html` com:

- camadas num diagrama, peças com tecnologia e motivo, e onde a autorização é checada;
- restrições, ordem de construção, decisões (ADRs) e dívidas aceitas;
- uma seção do que não foi verificado, porque a página só afirma o que tem fonte.

Antes de gerar, a skill pergunta para quem é a página. Para gente de fora, falhas de segurança abertas aparecem só como pendentes, sem detalhe. A página abre offline, sem nenhum recurso externo.

## Instalação

```
/plugin marketplace add fgubert/groundwork
/plugin install groundwork@groundwork
```

## Pré-requisitos

- **`/groundwork:new`:** `git`, `node` (LTS atual), `pnpm`, `uv` e, se o projeto tiver API com banco, `docker`.
- **`/groundwork:adopt`:** `git` e `uv`.
- **`/groundwork:architecture`:** `git` e, de preferência, `uv` (sem ele, a skill lê o código direto e avisa).

O `uv` roda o code-review-graph via `uvx`. As skills conferem tudo antes de começar e listam o que falta.

## Idioma

As skills conversam e documentam em português do Brasil. Código, identificadores e mensagens de commit ficam em inglês.

## Ferramentas que o projeto passa a usar

O projeto gerado ou adotado habilita estes plugins e ferramentas, cada um com seu próprio autor e licença:

- [superpowers](https://github.com/anthropics/claude-plugins-official) e [context7](https://github.com/anthropics/claude-plugins-official), do marketplace oficial;
- [ponytail](https://github.com/DietrichGebert/ponytail), para código mínimo;
- [securitymaxxing](https://github.com/kenjichristopherv-del/securitymaxxing), para segurança;
- [taste-skill](https://github.com/Leonxlnx/taste-skill), só com painel web;
- expo, do marketplace oficial, só com app mobile;
- [i-have-adhd](https://github.com/ayghri/i-have-adhd), opcional;
- code-review-graph, graphify e web-design-guidelines (Vercel).

## Riscos conhecidos

Plugins e MCP (`uvx code-review-graph`, marketplaces de terceiros) são baixados sem versão pinada, direto das fontes, por design: as atualizações chegam a todos os projetos automaticamente. Revise os changelogs ao atualizar.

## Contribuindo

### Atualizar uma regra

1. Edite o modelo em `skills/new/templates/` (ou `skills/new/references/`). Os modelos valem para `new` e `adopt`.
2. Suba `version` em `.claude-plugin/plugin.json`.
3. Abra um PR. Depois do merge, quem já instalou recebe a versão nova ao atualizar o plugin. Projetos já gerados não são atualizados.

### Checklist de versão

Antes de cada versão, gere cada combinação numa pasta temporária vazia. Confira que install, lint, typecheck e test passam e que a checagem de sobras do SKILL.md (seção 5, item 7) sai vazia:

- **C1:** app + painel + API, 3 ambientes, hospedagem na API e no painel, EAS no app, push na main = sim, adhd = sim, sem domínio. O `CLAUDE.md` libera push na main.
- **C2:** painel + API, 2 ambientes, hospedagem, push na main = não, adhd = não, com domínio. Nenhuma menção a `i-have-adhd` e `.claude/agents/<dominio>.md` existe.
- **C3:** app + API, 3 ambientes, hospedagem "ainda não sei", push na main = não, adhd = sim, sem domínio. Nenhum arquivo de deploy e `docs/pendencias.md` traz a linha de hospedagem.

Também: pasta com 1 arquivo (a skill para, pergunta e indica o `adopt`) e `PATH` sem `uv` (a skill lista o `uv` e para).

Para o `adopt`, use cópias de repositórios existentes:

- **A1:** projeto Next.js com `CLAUDE.md` próprio, `.claude/settings.json` com hook próprio e `.gitignore`. As regras antigas vão para a seção 7 do `CLAUDE.md`, o hook antigo continua no settings, nenhuma linha do `.gitignore` some e nenhum arquivo de código muda (`git diff --stat main` só mostra `CLAUDE.md`, `.claude/`, `docs/` e `.gitignore`).
- **A2:** projeto sem testes nem CI e com um `.env` rastreado. O `CLAUDE.md` traz `não há` no comando de teste, `docs/pendencias.md` lista testes, CI e o `.env`, e o relatório alerta para trocar os segredos.
- **A3:** árvore suja (a skill para e pede commit) e pasta vazia (a skill indica o `new`).

Para o `architecture`, use um projeto gerado em C1 ou adotado em A1:

- **H1:** público interno. `docs/arquitetura.html` abre offline, as duas checagens do SKILL.md (seção 6, item 8) saem vazias e cada afirmação cita uma fonte.
- **H2:** público externo. O bloco de detalhe da autorização não aparece e pontos pendentes só mostram o status.
- **H3:** pasta sem `docs/decisoes.md` (a skill para e indica `new` ou `adopt`).

## Licença

[MIT](LICENSE).
