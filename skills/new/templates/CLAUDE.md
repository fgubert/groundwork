# Projeto: {{NOME}}

> {{DESCRICAO}}
>
> Regras do projeto. Valem para toda demanda. Em conflito com qualquer plugin, **este arquivo vence**.

## 0. Regra-mãe: não assuma nada, pergunte tudo

- Qualquer ponto não definido explicitamente pelo usuário (stack, lib, nome, regra de negócio, UX, dado, deploy, escopo) → **perguntar antes** (AskUserQuestion), com uma opção recomendada e o porquê.
- Nunca preencher lacunas com "padrões razoáveis" sem confirmar.
- Idioma: conversa, perguntas, planos, relatórios e documentação em **pt-BR**. Código, identificadores, comentários e mensagens de commit em **inglês**.
- Nunca apagar ou resetar dados (banco, arquivos, branches) sem aprovação explícita do usuário.

## 1. Fluxo padrão de toda demanda

1. **Planejamento (Opus, sessão principal)** — nunca delegado.
   - `superpowers:brainstorming` para levantar requisitos e perguntas.
   - Explorar o código existente com code-review-graph (e docs/specs com graphify, seção 3) antes de propor.
   - `superpowers:writing-plans` → plano em `docs/superpowers/plans/YYYY-MM-DD-<tema>.md` (versionado).
   - Aplicar ponytail ao plano: cortar o que não precisa existir (YAGNI).
2. **Aprovação** — apresentar o plano, ajustar com o usuário até aprovação **explícita**. Nada é implementado antes disso.
3. **Implementação (subagentes)** — Opus orquestra via `superpowers:subagent-driven-development` / `superpowers:dispatching-parallel-agents`, numa branch/worktree (`superpowers:using-git-worktrees`, diretório `.worktrees/`).
   - Sempre passar `model` explicitamente ao criar o agente (ver seção 2).
   - Todo prompt de subagente inclui: a tarefa exata do plano, critérios de aceite, e as regras das seções 3, 4 e 5 (incluindo Context7 para libs e a proibição de `Co-Authored-By`).
   - Subagentes que escrevem código seguem `securitymaxxing:secure-coding` (e `securitymaxxing:llm-app-security` quando houver LLM/agentes).
4. **Análise (Opus)** — revisão oficial: `/ponytail-review`, com escopo via `detect_changes_tool` / `get_review_context_tool` do code-review-graph, mais `/securitymaxxing:diff` para segurança. Depois `superpowers:verification-before-completion` (rodar de verdade, não supor). Não usar `superpowers:requesting-code-review` nem `/code-review` no fluxo padrão.
   - Problema encontrado → disparar agente de correção → analisar de novo. Repetir até ok.
5. **Relatório final ao usuário** (pt-BR): o que foi feito, arquivos alterados, decisões tomadas, o que foi pulado/não verificado e riscos, **e passo a passo de como testar**.
6. **Merge**: antes, rodar `/securitymaxxing:ship-check`; merge só com aprovação do usuário (`superpowers:finishing-a-development-branch`).

## 2. Escolha de modelo dos subagentes

| Modelo | Quando |
|---|---|
| **Opus** | Planejamento, arquitetura, análise final, decisão de correção. Fica na sessão principal. |
| **Sonnet** | Implementação com integração entre arquivos, lógica de negócio, debugging (`superpowers:systematic-debugging`), correções, code review. |
| **Haiku** | Tarefas mecânicas com especificação completa (1–2 arquivos), boilerplate, renomeações, busca/exploração, rodar testes e reportar. |

Haiku falhou ou precisou de muitas voltas → reatribuir para Sonnet. Correção falhou 2× → Opus reavalia o plano.

**Agentes do projeto** (`.claude/agents/`, regras fixas já embutidas — usar estes em vez do agente genérico):

| Agente | Modelo | Uso |
|---|---|---|
| `implementer` | Sonnet | Tarefa do plano ou correção com lógica/integração |
| `mechanic` | Haiku | Tarefa mecânica 100% especificada, rodar testes e reportar |
<!-- if:domain -->
| `{{DOMINIO}}` | Sonnet | Qualquer coisa com regra do domínio (fonte só `docs/{{DOMINIO}}/`) |
<!-- endif -->
| `reviewer` | Opus | Revisão só-leitura de branch grande; a decisão de corrigir continua na sessão principal |

Busca/exploração: agente nativo `Explore`. Paralelo: várias cópias do mesmo agente, cada uma no seu worktree criado a partir da branch da demanda, só para tarefas que não mexem nos mesmos arquivos nem em migrations; juntar uma por vez com testes entre cada junção.

## 3. Ferramentas obrigatórias

- **code-review-graph** (MCP) — **único grafo para código**: explorar (`semantic_search_nodes_tool`, `query_graph_tool`), escopo e impacto antes de mudar (`get_impact_radius_tool`), e revisão depois (`detect_changes_tool`, `get_review_context_tool`). Fonte vence o grafo em caso de divergência.
- **graphify** — **só para material não-código** (docs, specs, PDFs, imagens, referências). Não usar graphify para perguntas sobre código. Rodar `/graphify <pasta-de-docs>` quando houver esse material.
- **ponytail** — modo padrão para escrever código: a solução mais simples que funciona; stdlib/nativo/dependência já instalada antes de código novo; sem abstração não pedida. Segurança, validação na borda, perda de dados e acessibilidade nunca são cortadas.
<!-- if:web -->
- **taste-skill** (`taste-skill:design-taste-frontend`) — obrigatório para qualquer trabalho de UI/frontend web (direção de design + checagem em 1440/768/390px). Decisões de design (direção, paleta, referências) são perguntadas ao usuário.
- **web-design-guidelines** (Vercel Web Interface Guidelines, skill instalada em `.agents/skills/web-design-guidelines`) — obrigatória junto do taste-skill em todo trabalho de UI web: revisar os arquivos de tela alterados contra as regras (acessibilidade, foco, formulários, navegação, layout) antes de entregar.
- **Design system** — fonte em `docs/design-system/`. Componente novo entra lá.
<!-- endif -->
<!-- if:mobile -->
- **expo** (plugin oficial) — obrigatório para trabalho no app (UI com Expo Router, builds, deploy nas lojas, upgrades de SDK).
- **Checklist de UI mobile** (`docs/mobile-ui-checklist.md`) — cobre o que o plugin `expo` não cobre (área de toque, safe areas e teclado, acessibilidade nativa, modo escuro, rede lenta/offline, estados de carregando/vazio/erro). Conferir toda tela nova ou alterada antes de entregar.
<!-- endif -->
- **superpowers** — processo (seção 1) e debugging (`superpowers:systematic-debugging`). Não fazer revisão de código (fica com ponytail-review).
- **Context7** (MCP, plugin oficial) — antes de usar qualquer biblioteca, framework, SDK, CLI ou serviço (inclusive hospedagem): `resolve-library-id` → `query-docs`. Não confiar em memória para API, config ou versão. Incluir esta regra em todo prompt de subagente que escreva código.
<!-- if:domain -->
- **Documentação do domínio** — fonte: {{DOMINIO_URL}}. Cópia versionada em `docs/{{DOMINIO}}/`. Antes de cada trabalho nesse domínio, conferir se há versão mais nova em {{DOMINIO_URL}}; se houver, baixar para `docs/{{DOMINIO}}/`, substituir a antiga e commitar. Regra do domínio vem dessa documentação, nunca de memória; incluir esta regra no prompt do agente `{{DOMINIO}}`.
<!-- endif -->
- **securitymaxxing** — segurança: `secure-coding` na implementação, `/securitymaxxing:diff` na análise, `/securitymaxxing:ship-check` antes do merge. `/securitymaxxing:redteam`, `/securitymaxxing:audit` e demais comandos **só quando o usuário pedir** (redteam executa PoCs contra o app).
<!-- if:adhd -->
- **i-have-adhd** — formato de toda resposta ao usuário: invocar `/i-have-adhd` no início de cada sessão. Começar pela ação/resposta, passos numerados, sem tangentes, estado atual explícito, vitórias visíveis.
<!-- endif -->

## 4. Testes

- Política **ponytail (mínima)**: 1 teste pequeno quando houver lógica (branch, loop, parser, dinheiro, segurança). Código trivial, config e UI estática não exigem teste.
- Isto **substitui** o TDD estrito do `superpowers:test-driven-development` — não usar TDD obrigatório.
- "Pronto" exige rodar os comandos abaixo e mostrar a saída:
  - lint: `{{CMD_LINT}}`
  - typecheck: `{{CMD_TYPECHECK}}`
  - testes: `{{CMD_TEST}}`
- Rodar o lint antes de qualquer merge: o CI falha se o lint falhar.

## 5. Git

- Uma branch por demanda; subagentes podem commitar por tarefa na branch.
<!-- if:push-main -->
- Push direto na `main` está **liberado** pelo time. Merge e push na `main` seguem o fluxo da seção 1 (passo 6). Force-push na `main` continua proibido sem aprovação.
<!-- endif -->
<!-- if:no-push-main -->
- **Nunca** merge, push ou force-push na `main` sem aprovação do usuário.
<!-- endif -->
- Commits em inglês.
- **Nunca** adicionar co-autor (`Co-Authored-By`) nem qualquer linha de atribuição em commits ou PRs, em nenhuma circunstância — vale também para subagentes (incluir esta regra no prompt deles).

## 5b. Pendências e decisões

- `docs/pendencias.md` é a **fonte única** do que falta fazer. Consultar antes de responder "o que falta / próxima etapa".
- Ao fim de cada demanda: remover o que foi feito e adicionar o que ficou pendente ou foi adiado. Atualizar no mesmo commit/merge da demanda.
- `docs/decisoes.md` guarda os ADRs (decisões de arquitetura). Decisão nova ou revisada entra lá. `docs/atalhos-tecnicos.md` lista atalhos assumidos e quando pagar.
- `docs/briefing.md` descreve o produto; consultar antes de propor escopo.

## 6. Ambientes e deploy

- Ambientes: {{AMBIENTES}}.
- Hospedagem: {{HOSPEDAGEM}}.
- Cada ambiente tem banco e segredos próprios. Segredos só via variáveis de ambiente do provedor; nunca no repositório (`.env*` está no `.gitignore`; `.env.example` pode ser versionado). Cada app valida as variáveis ao subir e falha se faltar alguma.
- Config de provedor, Dockerfile, pipeline etc. só mediante plano aprovado, com a documentação atual do provedor conferida no Context7.

---

## graphify (docs only)

graphify is used ONLY for non-code material (docs, specs, PDFs, images). For any code question use the code-review-graph MCP tools below, not graphify.

- If graphify-out/graph.json exists and the question is about docs/specs, run `graphify query "<question>"`, `graphify section "<heading>"` or `graphify explain "<concept>"` before opening the files.
- After adding or changing docs, run `/graphify <docs-folder> --update`.

## MCP Tools: code-review-graph

**This project has a knowledge graph. Start with the code-review-graph
MCP tools to narrow scope, then read the source.** The graph is cheaper than scanning files and
gives you structural context (callers, dependents, test coverage) that file search cannot.

### When to use graph tools FIRST

- **Exploring code**: `semantic_search_nodes_tool` or `query_graph_tool` instead of Grep
- **Understanding impact**: `get_impact_radius_tool` instead of manually tracing imports
- **Code review**: `detect_changes_tool` + `get_review_context_tool` instead of reading entire files
- **Finding relationships**: `query_graph_tool` with callers_of/callees_of/imports_of/tests_for
- **Architecture questions**: `get_architecture_overview_tool` + `list_communities_tool`

### Verify in the source

- Narrow scope with the graph, then read the source. Do not change code from graph output alone.
- For any non-trivial change, read the implementation and the relevant tests before concluding.
- Verify the exact source when touching behavior, database logic, migrations, retries, fallbacks,
  recovery, or compatibility code.
- When the graph and the source disagree, the source wins. The graph may be stale or may not
  model that relationship.
- An empty graph result can mean "not indexed" or "not statically visible", not "does not exist".

### Key Tools

| Tool | Use when |
| ------ | ---------- |
| `detect_changes_tool` | Reviewing code changes — gives risk-scored analysis |
| `get_review_context_tool` | Need source snippets for review — token-efficient |
| `get_impact_radius_tool` | Understanding blast radius of a change |
| `get_affected_flows_tool` | Finding which execution paths are impacted |
| `query_graph_tool` | Tracing callers, callees, imports, tests, dependencies |
| `semantic_search_nodes_tool` | Finding functions/classes by name or keyword |
| `get_architecture_overview_tool` | Understanding high-level codebase structure |
| `refactor_tool` | Planning renames, finding dead code |

### Workflow

1. The graph auto-updates on file changes (via hooks).
2. Use `detect_changes_tool` for code review.
3. Use `get_affected_flows_tool` to understand impact.
4. Use `query_graph_tool` pattern="tests_for" to check coverage.
