---
name: adopt
description: Aplica o fluxo de trabalho do groundwork (CLAUDE.md, agentes, settings, ADRs, pendências) a um projeto que já existe, sem mexer no código nem na stack. Usar ao pedir "adotar groundwork", "projeto existente", "aplicar o padrão neste projeto". Para pasta vazia, usar groundwork:new.
---

# groundwork:adopt

Aplica a camada do Claude Code do groundwork a um projeto existente, na pasta atual. Siga os passos em ordem, em pt-BR. Código, identificadores e commits em inglês. Não assuma nada: o que não foi respondido, pergunte.

Os modelos são os mesmos da skill `new`: caminhos abaixo são relativos à pasta desta skill, em `../new/templates/` e `../new/references/`. A `../new/references/stack.md` só é seguida nas seções citadas aqui; nunca copiada nem preenchida.

**Regra de ouro:** esta skill não altera código, dependências, scripts, versões, CI nem deploy do projeto. O que estiver fora do padrão do groundwork vira linha em `docs/pendencias.md`, não mudança. Nunca apague nem sobrescreva arquivo existente sem confirmação.

## 1. Pasta

1. Precisa ser um repositório git (`git rev-parse --show-toplevel`) e você precisa estar na raiz dele. Se não for git, pare e pergunte se pode rodar `git init` (nada é criado antes da resposta).
2. A árvore precisa estar limpa (`git status --porcelain` vazio). Se não estiver, pare, liste o que está pendente e peça para o usuário commitar ou guardar antes. Assim a adoção inteira fica num commit fácil de revisar ou desfazer.
3. Se a pasta estiver vazia (ignorando `.git`), pare e indique `/groundwork:new`.

## 2. Pré-requisitos

Cheque `command -v git uv` (o `uv` roda o code-review-graph via `uvx`). Se faltar algo, liste com o comando de instalação (resolvido no Context7 quando não for óbvio) e pare. Node, pnpm e Docker **não** são exigidos: a stack é a que o projeto já tem. `graphify` é opcional, como na `new`.

## 3. Levantamento (só leitura)

Leia o projeto antes de perguntar qualquer coisa e monte um retrato:

1. **Stack e peças.** Manifestos (`package.json`, `composer.json`, `pyproject.toml`, `go.mod`, `Gemfile` etc., inclusive em subpastas de workspace) e dependências: há app mobile (ex.: `expo`, `react-native`) → `mobile`; interface web (ex.: `next`, `react`, `vue`, views server-side) → `web`; API/backend → `api`; Prisma → `prisma`.
2. **Comandos.** Lint, typecheck e test que o projeto já define (scripts do `package.json`, `Makefile`, `composer.json`, config de CI). Use exatamente o comando que o projeto usa, com o gerenciador de pacotes do lockfile presente. Não invente comando: o que não existir fica como "não há".
3. **Pastas de código** (ex.: `src/`, `app/`, `apps/`, `packages/`), para o `docs/atalhos-tecnicos.md`.
4. **Ambientes e hospedagem**, pelo que houver: arquivos de config de provedor, workflows de CI/deploy, `.env.example`, `eas.json`, `docker-compose`.
5. **Material existente do Claude e de docs:** `CLAUDE.md`, `AGENTS.md`, `.claude/` (settings, agents, skills), `docs/`, `.gitignore`, `README.md`.
6. **Desvios do padrão do groundwork** (anote, não corrija): sem lint, typecheck ou testes; sem CI; segredos ou `.env*` rastreados pelo git (`git ls-files | grep -E '(^|/)\.env'`, exceto `.env.example`); portas do `docker-compose` fora de `127.0.0.1`; workflows sem `permissions` de menor privilégio.

## 4. Perguntas

Uma rodada, com uma opção recomendada e o porquê em cada; quando o levantamento já tiver a resposta, ofereça-a como recomendada para o usuário confirmar. Pode usar AskUserQuestion (máx. 4 por chamada) ou texto. Guarde as respostas só na conversa.

1. Nome e descrição do produto (proponha a partir do `README.md` e dos manifestos).
2. Peças detectadas (`mobile`, `web`, `api`, `prisma`): confirmar ou corrigir.
3. Comandos de lint, typecheck e test detectados: confirmar ou corrigir.
4. Domínio regulado com documentação oficial? Mesmas regras da `new` (nome legível, slug `{{DOMINIO}}`, URL `{{DOMINIO_URL}}`).
5. Ambientes e hospedagem de cada peça (proponha o que foi detectado). "Ainda não sei" é resposta válida.
6. Push direto na `main` liberado? (`push-main` ou `no-push-main`)
7. i-have-adhd ligado? Recomendado: sim (`adhd`).
8. Só se houver `web` ou `mobile`: design system existente (pasta ou link) ou nenhum ainda?

## 5. Resumo e plano de arquivos

Mostre as respostas, as condições resultantes e, **arquivo por arquivo**, o que vai acontecer: criar, mesclar (com o que muda) ou pular. Regras para o que já existe:

- **`CLAUDE.md`:** o novo é gerado do modelo; as regras do antigo que forem específicas do projeto (comandos, convenções, avisos de negócio) entram numa seção `## 7. Regras específicas do projeto` no fim, antes do `---`. Mostre o que entra e o que sai; em conflito com o modelo, pergunte qual vence.
- **`AGENTS.md`:** não mexer; se tiver regras que não estão no `CLAUDE.md` novo, proponha levá-las para a seção 7.
- **`.claude/settings.json`:** mesclar. Manter todas as chaves e hooks existentes; acrescentar os hooks do modelo que ainda não existirem e unir `enabledPlugins` e `extraKnownMarketplaces`. Em conflito de valor, perguntar.
- **`.claude/agents/<nome>.md` com o mesmo nome de um modelo:** perguntar entre substituir ou manter e pular o do modelo.
- **`.gitignore`:** acrescentar no fim só as linhas do modelo que faltam, sob o comentário `# --- groundwork ---`, e só as que se aplicam (sem `.expo/` sem mobile, sem `.next/` sem Next etc.). Nunca remover linhas.
- **`docs/<arquivo>` com o mesmo nome de um modelo:** perguntar entre mesclar o conteúdo no formato do modelo ou manter e pular.

Só siga com confirmação explícita.

## 6. Aplicação

Crie a branch `chore/groundwork-adopt` a partir da branch atual e trabalhe nela.

1. **Modelos**, conforme o plano confirmado:
   - `../new/templates/CLAUDE.md` → `CLAUDE.md`
   - `../new/templates/agents/{implementer,mechanic,reviewer}.md` → `.claude/agents/`
   - `../new/templates/agents/domain.md` → `.claude/agents/{{DOMINIO}}.md` (só com domínio)
   - `../new/templates/settings.json` → `.claude/settings.json` (remover chaves conforme o topo de `../new/references/stack.md`, depois mesclar com o existente)
   - `../new/templates/gitignore` → linhas faltantes no `.gitignore`
   - `../new/templates/docs/{briefing,pendencias,atalhos-tecnicos}.md` → `docs/`
   - `../new/references/mobile-ui-checklist.md` → `docs/mobile-ui-checklist.md` (só com mobile)
   - crie `docs/superpowers/specs/.gitkeep` e `docs/superpowers/plans/.gitkeep`.
2. **`docs/decisoes.md`:** use o cabeçalho e o formato de `../new/templates/docs/decisoes.md`, mas **sem** os ADR-001 a 004 do modelo (são da stack padrão, que este projeto não adotou). No lugar, um único `## ADR-001: adoção do groundwork`, com: contexto (projeto existente e a stack encontrada), decisão (manter a stack e adotar o fluxo do groundwork; comandos de lint, typecheck e test; ambientes e hospedagem) e alternativas (migrar para a stack padrão: descartado, fora do escopo da adoção). Se já houver ADRs, acrescente este com o próximo número em vez de criar o arquivo.
3. **Lacunas.** Preencha as mesmas `{{...}}` da `new` (seção 5, item 2), exceto os ADRs, que seguem o item anterior. Comando inexistente vira `não há (ver docs/pendencias.md)`. Em `docs/atalhos-tecnicos.md`, troque `` `apps/` e `packages/` `` pelas pastas de código levantadas.
4. **Condições.** Resolva `<!-- if:X -->` … `<!-- endif -->` como na `new` (seção 5, item 3).
5. **Domínio.** Igual à `new` (seção 5, item 5).
6. **Skills externas.** Siga só a seção "Skills externas" de `../new/references/stack.md` (web-design-guidelines, graphify e `docs/design-system/`). Se já houver design system, o `README.md` de `docs/design-system/` só aponta para ele.
7. **Pendências.** Em `docs/pendencias.md`, uma linha por desvio do levantamento (seção 3, item 6), por comando inexistente e por hospedagem "ainda não sei". `.env*` rastreado pelo git também vai para o relatório como alerta de segurança (os segredos precisam ser trocados; tirar do git não basta).
8. **Checagem de sobras**, que precisa sair vazia:
   `grep -rE "\{\{|<!-- if:|<!-- endif" CLAUDE.md .claude/agents .claude/settings.json docs/briefing.md docs/pendencias.md docs/atalhos-tecnicos.md docs/decisoes.md`
   (só nos arquivos desta skill: `docs/` do projeto pode ter `{{` legítimo). Confira também que `.claude/settings.json` parseia.

## 7. Verificação

Rode os comandos de lint, typecheck e test que existirem, mostrando a saída. A adoção não muda código, então isto é só a **linha de base**: não corrija nada. O que falhar vira linha em `docs/pendencias.md` e entra no relatório.

## 8. Git e grafo

1. `uvx code-review-graph build`.
2. `git add` só dos arquivos criados ou alterados por esta skill (nunca `git add -A`) e commit em inglês na branch `chore/groundwork-adopt`, **sem** `Co-Authored-By` nem qualquer linha de atribuição. Não faça push nem merge.

## 9. Relatório (pt-BR)

O que foi criado, mesclado e pulado; a regra do `CLAUDE.md` antigo que foi levada (ou não) para a seção 7; o resultado da linha de base; pendências e alertas de segurança; e o próximo passo: revisar o diff da branch, fazer o merge e seguir a primeira demanda pelo fluxo normal do `CLAUDE.md`.
