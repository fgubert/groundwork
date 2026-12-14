# Stack: procedimento de geração

Procedimento para o Claude durante a geração. Nada aqui fixa versão ou comando: tudo isso é resolvido na hora (Context7 e npm).

Antes de tudo: `templates/settings.json` traz a versão completa, com as chaves condicionais. JSON não aceita comentário, então remova as chaves que não se aplicam:
- `taste-skill@taste-skill` (e seu marketplace): só se houver **web**;
- `expo@claude-plugins-official`: só se houver **mobile**;
- `i-have-adhd@i-have-adhd` (e seu marketplace): só se a resposta for sim.
Os demais ficam sempre. Confira que o JSON resultante parseia.

## Versões

- Para cada pacote da stack: última estável de cada major, **pinada exata** (sem `^` nem `~`), confirmada no Context7 e no npm (`npm view <pacote> version` e `dist-tags`).
- Se a tag `latest` do npm for pré-lançamento (RC, beta), usar a última estável e dizer por quê.
- Pacotes que o gerador oficial já traz: manter o major que ele escolheu e pinar a última versão estável desse major. Só subir de major se o gerador estiver atrás e a compatibilidade estiver confirmada no Context7. Registrar a diferença no ADR-001.
- Um único TypeScript, no mesmo major, em todas as peças (o exigido pelos geradores); o mesmo vale para Vitest e zod.
- Para pinar: depois do primeiro `pnpm install`, trocar cada faixa (`^`, `~`) pela versão instalada em `node_modules` e instalar de novo. Faixas que o gerador escreve (o Expo usa `~`) também viram exatas.
- Conferir a compatibilidade entre peças (ex.: versão de TypeScript aceita pelo framework da API).
- Registrar o resultado e as exceções no ADR-001 de `docs/decisoes.md`.

## Geradores

- Usar o gerador oficial de cada peça: app (Expo), painel (Next.js), API (Nest CLI).
- O comando e as flags atuais vêm do Context7 na hora (`resolve-library-id` → `query-docs`). Não escrever de memória.
- Gerar dentro do monorepo, em `apps/<peça>`, sem instalar dependências e sem git próprio (flags do `--help` de cada gerador), e ajustar o que ele cria para o workspace pnpm:
  - nome do pacote `@<nome-do-projeto>/<peça>`;
  - Expo: definir `name`, `slug` e `scheme` do `app.json` a partir do nome do projeto (`slug` e `scheme` na forma minúscula-com-hífens de `{{NOME}}`); nunca deixar o `mobile` padrão do gerador;
  - remover `.git`, lockfile e `pnpm-workspace.yaml` do app, README, LICENSE e scripts de reset do template. O que o `pnpm-workspace.yaml` do gerador permitia ou negava em `allowBuilds` vai para o `pnpm-workspace.yaml` da raiz (o pnpm bloqueia scripts de build não listados);
  - remover `.claude/` e `.vscode/` do gerador (o Expo cria os dois dentro do app; a config do Claude Code é só a da raiz) e `CLAUDE.md` e `AGENTS.md` do gerador (conflitam com o `CLAUDE.md` do projeto) e desligar a instalação de agent skills que o gerador oferecer;
  - remover ESLint, oxlint e Prettier (config, dependências, scripts `lint` e `format`), porque o lint é do Biome; remover integrações de terceiros que o gerador liga por padrão (telemetria, observabilidade, deploy do fornecedor);
  - `.gitignore`: o da raiz cobre tudo; o do app só fica se o CLI do gerador o recria (Expo);
  - `typecheck` por app, sem depender de build: o painel e o app geram os próprios tipos (rotas, `*.css`) antes do `tsc`; o comando vem do Context7.
- Se o gerador falhar: corrigir 1 vez; se falhar de novo, parar e relatar.

## Monorepo

- pnpm workspaces, sem Turborepo (ADR-002). `pnpm -r` e filtros bastam.
- Peças ligáveis, conforme as respostas: `apps/mobile`, `apps/web`, `apps/api`, `packages/shared`.
- `packages/shared`: schemas zod e tipos usados pelas peças presentes. Só criar se houver mais de uma peça que consuma.
- `packages/shared` é consumido como `workspace:*`, com `exports` apontando `types` para o fonte e `default` para o build (`tsc`). O script raiz `test` constrói os pacotes antes de rodar os testes.
- Biome para lint e format, Vitest para testes (ADR-003). Scripts raiz `lint`, `typecheck` e `test` rodam todas as peças; são os comandos de `{{CMD_LINT}}`, `{{CMD_TYPECHECK}}` e `{{CMD_TEST}}`.
- `biome.json` único na raiz, com a versão pinada no `$schema`. Confira no Context7 e ajuste até `lint` ficar verde, sem apagar código:
  - usar o `.gitignore` (`vcs`) e excluir `.claude`, `skills-lock.json`, SVG, saídas de build e, se houver domínio, `docs/<domínio>` (documentação baixada, HTML/PDF de terceiros);
  - ligar o parser de diretivas do Tailwind se houver CSS com Tailwind;
  - `useImportType` desligada em `apps/api` (Nest injeta dependência por tipo; a regra quebra isso);
  - desligar `noReactNativeRawText` se o app usar componentes de texto próprios (falso positivo).
- Rodar `biome check --write .` (formata e ordena imports) no código dos geradores; só então rodar `lint`. Depois, conferir que `app.controller.ts` (e qualquer classe injetada) não virou `import type`. Rodar de novo no fim da geração, depois de criados `CLAUDE.md` e `docs/` (o Biome formata os `.md`).
- Se a API tiver Prisma: migrations novas em SQL escrito à mão; nunca `migrate dev` nem `reset` (ver agentes).
  - Iniciar com o `init` do Prisma (flag para não instalar agent skills), manter o nome de arquivo de config que ele gerar, apagar o `.env` e o `.gitignore` que ele cria (o `.env.example` é seu) e gerar o client com um script `postinstall`.
  - A pasta de saída do client entra no `.gitignore` da raiz e fica fora do Biome.
  - Sem models nem serviço de acesso ao banco: o primeiro plano decide. A pendência da primeira migration vai para `docs/pendencias.md`.

## Ambientes

- 2 ou 3 ambientes (local, testes, produção), conforme a resposta.
- Cada ambiente tem banco e segredos próprios.
- O repo só guarda `.env.example`. Cada app valida as variáveis ao subir (zod) e falha se faltar alguma. Importar a validação no ponto de entrada do app (API: `main`; painel: layout raiz; app: layout raiz), nunca na config do framework, senão `typecheck` e CI sem variáveis quebram. Variáveis públicas do app e do painel devem ser lidas pelo nome literal (o bundler só substitui assim).
- Mobile: um perfil de build por ambiente, apontando para a API certa. O mecanismo (ex.: EAS) vem do Context7 na hora. Se a hospedagem do app for "ainda não sei", não criar perfis de build nem `eas.json`: só uma linha em `docs/pendencias.md`; o `.env.example` do app basta.

## Local

- `docker-compose` só com o que as peças escolhidas usam (ex.: Postgres se houver API com banco). Sem serviço "por garantia". Portas publicadas só em `127.0.0.1` (ex.: `"127.0.0.1:5432:5432"`).
- Imagens e versões consultadas no Context7, inclusive o caminho do volume de dados da imagem do banco (muda entre majors); validar o arquivo com o comando de validação do compose. Portas: perguntar se houver risco de conflito na máquina do dev.

## CI

- Pipeline com lint, typecheck, test e build das peças que têm build. CI não é deploy: é gerado mesmo com hospedagem "ainda não sei"; só os arquivos de deploy dependem do provedor.
- Todo workflow gerado declara `permissions: contents: read` (menor privilégio).
- Sintaxe e versões das actions/imagens vêm do Context7 na hora.
- Mesma versão de Node que rodou a verificação local; variáveis exigidas pela validação de ambiente entram no job com valores falsos (nunca segredos).
- O build do pipeline cobre as peças que têm build no repo (API e painel). O app é compilado no provedor do app.
- Rodar localmente os mesmos comandos antes de declarar pronto.

## Deploy

- Não há lista fixa de provedores. Para o provedor respondido por peça, buscar no Context7 a config atual e gerar os arquivos.
- Build e envio do app seguem o mesmo princípio (EAS, se for a resposta).
- "Ainda não sei": não gerar deploy; adicionar uma linha em `docs/pendencias.md` (ex.: "Definir hospedagem de <peça>").
- Num monorepo, um arquivo de config por serviço dentro de `apps/<peça>/`, com build e start filtrando a peça (`pnpm --filter`); confira no Context7 se o provedor resolve o caminho do arquivo a partir da raiz do repo e anote isso na pendência.
- App: um perfil de build por ambiente. URLs de API que ainda não existem entram como placeholder claramente falso (domínio reservado `.invalid`) e viram uma linha em `docs/pendencias.md`.
- Nada é criado no provedor. Segredos só como variáveis do provedor. Serviços a criar no provedor viram linhas em `docs/pendencias.md`.
- Registrar hospedagem e ambientes no ADR-004.

## Skills externas

- Instalar sempre no escopo do **projeto** (nunca global, para não mexer na máquina do dev), como cópia e não symlink (symlink absoluto quebra em outro clone), para o Claude Code. O comando atual vem do Context7 na hora.
- **web-design-guidelines** (se houver web): da fonte `vercel-labs/agent-skills`.
- **graphify** (pacote PyPI `graphifyy`): só a skill entra no projeto. Se o CLI já existir na máquina, instalar a skill no projeto; se não existir, **perguntar** ao usuário antes de instalar o CLI (nunca instalar global sem perguntar). Se ele recusar, pular a skill e adicionar uma linha em `docs/pendencias.md`. Depois da instalação, remover do `.claude/settings.json` os hooks que o graphify adiciona (PreToolUse `Bash|Grep` e `Read|Glob` com `graphify hook-guard ...`, e SessionStart `compact`): quebram ou bloqueiam chamadas em máquinas sem graphify e empurram o graphify para código, contra a regra de uso só para não-código; manter só a skill e as chaves do modelo, e conferir que o JSON parseia. A instalação cria `.claude/CLAUDE.md` e deixa um `.claude/settings.json.graphify-bak`: apague o backup antes do commit.
- Se houver web ou mobile, criar `docs/design-system/` com um `README.md` vazio; se o usuário deu o link do design system, o README só aponta para ele.
