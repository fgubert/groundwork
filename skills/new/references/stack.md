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
- Conferir a compatibilidade entre peças (ex.: versão de TypeScript aceita pelo framework da API).
- Registrar o resultado e as exceções no ADR-001 de `docs/decisoes.md`.

## Geradores

- Usar o gerador oficial de cada peça: app (Expo), painel (Next.js), API (Nest CLI).
- O comando e as flags atuais vêm do Context7 na hora (`resolve-library-id` → `query-docs`). Não escrever de memória.
- Gerar dentro do monorepo, em `apps/<peça>`, e ajustar o que o gerador cria (lockfile próprio, git próprio, workspace) para o workspace pnpm.
- Se o gerador falhar: corrigir 1 vez; se falhar de novo, parar e relatar.

## Monorepo

- pnpm workspaces, sem Turborepo (ADR-002). `pnpm -r` e filtros bastam.
- Peças ligáveis, conforme as respostas: `apps/mobile`, `apps/web`, `apps/api`, `packages/shared`.
- `packages/shared`: schemas zod e tipos usados pelas peças presentes. Só criar se houver mais de uma peça que consuma.
- Biome para lint e format, Vitest para testes (ADR-003). Scripts raiz `lint`, `typecheck` e `test` rodam todas as peças; são os comandos de `{{CMD_LINT}}`, `{{CMD_TYPECHECK}}` e `{{CMD_TEST}}`.
- Se a API tiver Prisma: migrations novas em SQL escrito à mão; nunca `migrate dev` nem `reset` (ver agentes).

## Ambientes

- 2 ou 3 ambientes (local, testes, produção), conforme a resposta.
- Cada ambiente tem banco e segredos próprios.
- O repo só guarda `.env.example`. Cada app valida as variáveis ao subir e falha se faltar alguma.
- Mobile: um perfil de build por ambiente, apontando para a API certa. O mecanismo (ex.: EAS) vem do Context7 na hora.

## Local

- `docker-compose` só com o que as peças escolhidas usam (ex.: Postgres se houver API com banco). Sem serviço "por garantia".
- Imagens e versões consultadas no Context7. Portas: perguntar se houver risco de conflito na máquina do dev.

## CI

- Pipeline com lint, typecheck, test e build, conforme a hospedagem respondida.
- Sintaxe e versões das actions/imagens vêm do Context7 na hora.
- Rodar localmente os mesmos comandos antes de declarar pronto.

## Deploy

- Não há lista fixa de provedores. Para o provedor respondido por peça, buscar no Context7 a config atual e gerar os arquivos.
- Build e envio do app seguem o mesmo princípio (EAS, se for a resposta).
- "Ainda não sei": não gerar deploy; adicionar uma linha em `docs/pendencias.md` (ex.: "Definir hospedagem de <peça>").
- Nada é criado no provedor. Segredos só como variáveis do provedor.
- Registrar hospedagem e ambientes no ADR-004.

## Skills externas

- **web-design-guidelines** (se houver web): instalar da fonte `vercel-labs/agent-skills`; o comando atual vem do Context7 na hora.
- **graphify** (pacote PyPI `graphifyy`): instalado do mesmo jeito, com o comando atual resolvido na hora.
- Se houver web ou mobile, criar `docs/design-system/` com um `README.md` vazio; se o usuário deu o link do design system, o README só aponta para ele.
