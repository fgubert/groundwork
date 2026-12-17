---
name: new
description: Cria um projeto novo com a arquitetura padrão do groundwork (app Expo, painel Next.js, API Nest com Prisma, monorepo pnpm, CLAUDE.md, agentes, ADRs). Usar ao pedir "novo projeto", "iniciar projeto", "scaffold" ou "groundwork" numa pasta vazia. Para projeto existente, usar groundwork:adopt.
---

# groundwork:new

Gera um projeto novo na pasta atual. Siga os passos em ordem, em pt-BR. Código, identificadores e commits em inglês. Não assuma nada: o que não foi respondido, pergunte.

Caminhos abaixo são relativos à pasta desta skill: `templates/` e `references/`. A `references/stack.md` é lida e seguida, nunca copiada nem preenchida.

## 1. Pasta

Ignorando `.git`, a pasta precisa estar vazia. Se não estiver, pare, liste o que há nela e pergunte o que fazer (se for um projeto existente, indique `/groundwork:adopt`). Nunca apague nada.

## 2. Pré-requisitos

Cheque com `command -v git node pnpm uv` (funciona no Git Bash e em macOS/Linux), um por vez. Confira também o Node: ele precisa ser um LTS suportado (ativo ou em manutenção; descubra quais são na hora, em nodejs.org ou no Context7; não fixe número). Se for LTS em manutenção, só avise e registre no ADR-001; se não for LTS ou estiver fora de suporte, trate como pré-requisito faltando. Docker (`command -v docker`) só é exigido se o projeto tiver API com banco: cheque logo após a resposta 2 da seção 3. Se faltar algo, liste o que falta com o comando de instalação (resolvido no Context7 quando não for óbvio) e pare. `graphify` é opcional: só avise; a skill pergunta antes de instalar o CLI e, se o usuário recusar, pula a skill e registra em `docs/pendencias.md`.

## 3. Perguntas

Uma rodada, com uma opção recomendada e o porquê em cada. Pode usar AskUserQuestion (máx. 4 por chamada, então duas chamadas) ou texto. Guarde as respostas só na conversa.

1. Nome e descrição do produto (vira `{{NOME}}`, `{{DESCRICAO}}` e o briefing).
2. Peças: app mobile (`mobile`), painel (`web`), API (`api`). Se houver API: usa Prisma (`prisma`)?
3. Domínio regulado com documentação oficial? Se sim: nome legível, um slug curto em minúsculas com hífens, sem espaços nem acentos (`{{DOMINIO}}`: usado no nome do agente, do arquivo do agente e da pasta `docs/`) e URL da documentação (`{{DOMINIO_URL}}`).
4. Ambientes (2 ou 3) e hospedagem de cada peça. "Ainda não sei" é resposta válida.
5. Push direto na `main` liberado? (`push-main` ou `no-push-main`)
6. i-have-adhd ligado? Recomendado: sim (`adhd`).
7. Só se houver painel ou app: design system existente (link) ou começar do zero? Recomendado: começar do zero.

## 4. Resumo

Mostre as respostas e as condições resultantes. Só siga com confirmação explícita.

## 5. Geração

1. **Modelos.** Copie e preencha, na raiz do projeto:
   - `templates/CLAUDE.md` → `CLAUDE.md`
   - `templates/agents/{implementer,mechanic,reviewer}.md` → `.claude/agents/`
   - `templates/agents/domain.md` → `.claude/agents/{{DOMINIO}}.md` (só com domínio)
   - `templates/settings.json` → `.claude/settings.json` (remover chaves conforme o topo de `references/stack.md`)
   - `templates/gitignore` → `.gitignore`
   - `templates/docs/*` → `docs/`
   - `references/mobile-ui-checklist.md` → `docs/mobile-ui-checklist.md` (só com mobile)
   - crie `docs/superpowers/specs/.gitkeep` e `docs/superpowers/plans/.gitkeep`.
2. **Lacunas.** Preencha todas as `{{...}}`: `{{NOME}}`, `{{DESCRICAO}}`, `{{CMD_LINT}}`, `{{CMD_TYPECHECK}}`, `{{CMD_TEST}}`, `{{AMBIENTES}}` (lista separada por vírgula, ex.: "local, testes, produção"), `{{HOSPEDAGEM}}` (uma linha `  - peça: provedor` por peça, com o recuo de dois espaços e o hífen, porque entra como sublista no `CLAUDE.md`; para "ainda não sei", escreva `  - peça: a definir (ver docs/pendencias.md)`), `{{DOMINIO}}`, `{{DOMINIO_URL}}`, `{{DATA}}` (data de hoje) e, para N de 1 a 4, `{{ADR_00N_CONTEXTO}}`, `{{ADR_00N_DECISAO}}`, `{{ADR_00N_ALTERNATIVAS}}` (em `docs/decisoes.md`). Escreva os ADRs com o que foi decidido e resolvido nesta execução (versões e exceções no ADR-001, hospedagem e ambientes no ADR-004).
3. **Condições.** Em `CLAUDE.md` e nos agentes, resolva `<!-- if:X -->` … `<!-- endif -->` (X: mobile, web, api, prisma, domain, adhd, push-main, no-push-main). Bloco mantido perde só os marcadores; bloco descartado some inteiro.
4. **Partes voláteis.** Siga `references/stack.md` seção por seção: Versões, Geradores, Monorepo, Ambientes, Local, CI, Deploy, Skills externas (e `docs/design-system/`). Context7 antes de qualquer comando ou versão.
5. **Domínio.** Baixe o que for possível da documentação oficial (`{{DOMINIO_URL}}`) para `docs/{{DOMINIO}}/`. O que não der para baixar vira linha em `docs/pendencias.md`.
6. **Hospedagem "ainda não sei":** sem arquivos de deploy; adicione a linha correspondente em `docs/pendencias.md`.
7. **Checagem de sobras**, que precisa sair vazia:
   `grep -rE "\{\{|<!-- if:|<!-- endif" CLAUDE.md .claude/agents .claude/settings.json docs --exclude-dir="{{DOMINIO}}"` (com o nome real do domínio; a documentação oficial baixada pode conter `{{` legitimamente; `.claude/skills` é de terceiros e fica de fora; não rode o grep no código das peças, onde `{{` é JSX válido)

## 6. Verificação

Rode `pnpm install` e os comandos de lint, typecheck e test, mostrando a saída. Se algo falhar, tente corrigir 1 vez; falhou de novo, pare e relate o que ficou pronto e o que falhou. Nunca apague nada para passar.

## 7. Git e grafo

1. `git init` (se não houver `.git`).
2. `uvx code-review-graph build` (pule se não houver `uv`).
3. `git add -A` e commit inicial em inglês, **sem** `Co-Authored-By` nem qualquer linha de atribuição.

## 8. Relatório (pt-BR)

O que foi criado, ADRs registrados, pendências (incluindo hospedagem e documentação do domínio, se houver) e o próximo passo: a primeira demanda pelo fluxo normal do `CLAUDE.md`.
