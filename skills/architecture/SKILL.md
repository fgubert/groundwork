---
name: architecture
description: Gera docs/arquitetura.html, uma visão visual e autocontida da arquitetura do projeto (camadas, peças, autorização, restrições, ordem de construção, decisões e dívidas), a partir do que o groundwork já mantém em docs/ e do code-review-graph. Usar ao pedir "arquitetura visual", "documentar a arquitetura", "mapa da arquitetura" ou "groundwork architecture" num projeto que já passou por groundwork:new ou groundwork:adopt.
---

# groundwork:architecture

Gera `docs/arquitetura.html` no projeto da pasta atual: uma página única, sem dependências externas, que mostra como o sistema está montado e por quê. Siga os passos em ordem, em pt-BR. Código, identificadores e commits em inglês. Não assuma nada: o que não foi respondido, pergunte.

O modelo da página fica em `references/arquitetura.html`, relativo à pasta desta skill. Ele é copiado e preenchido, nunca editado no lugar.

**Regra de ouro:** a página só afirma o que tem fonte (um arquivo de `docs/`, o `CLAUDE.md`, um manifesto, o código ou o grafo). O que não tiver fonte não é inventado: vai para a seção "O que não foi verificado". Esta skill não altera código, dependências, CI nem deploy.

## 1. Pasta

1. Precisa ser um repositório git e você precisa estar na raiz dele (`git rev-parse --show-toplevel`).
2. O projeto precisa ter a base do groundwork: `CLAUDE.md` e `docs/decisoes.md`. Se faltar, pare e indique `/groundwork:new` (pasta vazia) ou `/groundwork:adopt` (projeto existente).
3. Se `docs/arquitetura.html` já existir, pergunte entre regenerar (substitui o arquivo) ou parar. Nunca sobrescreva sem confirmação.

## 2. Pré-requisitos

Cheque `command -v uv` (o `uv` roda o code-review-graph via `uvx`). Se faltar, avise e siga lendo o código direto; anote na seção "O que não foi verificado" que o grafo não foi usado.

## 3. Levantamento (só leitura)

Leia tudo antes de perguntar qualquer coisa. Para cada informação, guarde de onde ela veio: a página cita a fonte.

1. **Produto:** `docs/briefing.md` (nome, descrição, público).
2. **Stack, ambientes e hospedagem:** `CLAUDE.md` e os manifestos (`package.json`, `pyproject.toml`, `go.mod` etc., inclusive em subpastas de workspace).
3. **Decisões:** `docs/decisoes.md` (cada ADR vira linha da seção de decisões, com o número).
4. **Dívidas aceitas:** `docs/atalhos-tecnicos.md` e os comentários `shortcut:` no código.
5. **Ordem de construção:** `docs/pendencias.md` (próximas entregas, na ordem em que estão) e os planos em `docs/superpowers/plans/`, se houver.
6. **Estrutura do código**, com o code-review-graph: `uvx code-review-graph build` se o grafo não existir, depois `get_architecture_overview_tool` para as camadas e módulos, `query_graph_tool` (callers_of, callees_of, imports_of) para quem fala com quem e `semantic_search_nodes_tool` para achar pontos de entrada, guards, middlewares, políticas e checagens de permissão. O grafo só aponta onde olhar: confirme cada ponto lendo o código. Quando grafo e código divergirem, o código vence.
7. **Autorização:** para cada camada, onde a permissão é checada (borda, rota, serviço, banco) e o que fica sem checagem. Um ponto sem checagem é um achado, não uma suposição: cite o arquivo.
8. **Restrições:** regras de negócio, limites, requisitos de conformidade e de domínio citados no briefing, nos ADRs ou no código.

## 4. Perguntas

Uma rodada, com uma opção recomendada e o porquê em cada. Pode usar AskUserQuestion (máx. 4 por chamada) ou texto. Guarde as respostas só na conversa.

1. **Para quem é a página?** Equipe interna ou pessoas de fora (cliente, parceiro, auditoria). Recomendado: equipe interna. Para fora, falhas de segurança abertas **não** entram com detalhe: a seção de autorização mostra só o status ("pendente") e aponta para `docs/pendencias.md`, porque a página pode circular além de quem precisa saber.
2. **Escopo:** o sistema inteiro ou um módulo. Recomendado: o sistema inteiro.
3. **Título e subtítulo** da página (proponha a partir do briefing).
4. **Algo que o levantamento não achou** e que precisa estar na página (uma restrição combinada fora do repositório, por exemplo). O que vier daqui é citado como "informado na conversa".

## 5. Resumo

Mostre as respostas e o rascunho de cada seção em texto curto: camadas e peças, pontos de autorização com status, restrições, fases, decisões e dívidas, e a lista do que não foi verificado. Só siga com confirmação explícita.

## 6. Geração

1. **Modelo.** Copie `references/arquitetura.html` → `docs/arquitetura.html`.
2. **Lacunas.** Preencha todas as `{{...}}`: `{{TITULO}}`, `{{SUBTITULO}}`, `{{NOME}}`, `{{DATA}}` (data de hoje), `{{FONTES}}` (lista curta dos arquivos lidos, em `<code>`), `{{LEGENDA_CAMADAS}}` (uma frase sobre o que o diagrama mostra), `{{AUT_DETALHE_INTERNO}}` (só com público interno), as do diagrama (item 4) e as de cada bloco repetível. Status de autorização: `ok`, `parcial` ou `pendente`, repetido em `{{AUT_STATUS_CLASSE}}`.
3. **Blocos repetíveis.** Cada `<!-- repeat:X -->` … `<!-- endrepeat -->` vira uma cópia do conteúdo por item (por camada, peça, ponto de autorização, restrição, fase, ADR, atalho, item não verificado). Os marcadores somem. Seção sem nenhum item mantém o cabeçalho e uma linha "Nada registrado em `<fonte>`".
4. **Diagrama de camadas.** O SVG da seção 1 tem uma faixa por camada (de cima para baixo: quem usa, entrada, aplicação, dados e serviços externos, só as que existirem) e uma caixa por peça. Calcule as posições: faixas com 92 de altura e 20 de espaço entre elas, a partir de y = 16, com o rótulo em `{{CAMADA_ROTULO_Y}}` = y da faixa + 20; caixas com 180 de largura, 56 de altura e 24 de espaço entre elas, a partir de x = 160, centradas na faixa (y da faixa + 18), com o texto em x da caixa + 14 e as linhas em y da caixa + 24 e + 42. `{{SVG_LARGURA}}` cabe a faixa mais longa mais 32, `{{CAMADA_LARGURA}}` é `{{SVG_LARGURA}}` - 32 e `{{SVG_ALTURA}}` cabe a última faixa mais 16. `{{PECA_CLASSE}}` fica vazio, `key` (peça central) ou `bad` (problema de autorização confirmado). `{{LIGACAO_CAMINHO}}` é um `path` (ex.: `M x1,y1 L x2,y2`) da borda de uma caixa à da outra. Ligações usam `{{LIGACAO_CLASSE}}` = `ln` (chamada direta) ou `ln-d` (assíncrona ou opcional). Só marque `bad` o que foi confirmado no código.
5. **Condições.** Resolva `<!-- if:interno -->` … `<!-- endif -->`: com público interno, o bloco fica e perde só os marcadores; com público externo, some inteiro.
6. **Escrita.** Frases curtas, sem jargão desnecessário, cada afirmação com a fonte (`ADR-003`, `docs/pendencias.md`, `src/auth/guard.ts`). Nada de dado sensível na página: segredos, credenciais, URLs internas, dados pessoais ou de clientes, nem trechos de `.env`.
7. **Autocontido.** Nada de fonte, script, imagem ou CSS externo: tudo inline. A página precisa abrir offline, direto do arquivo.
8. **Checagem de sobras**, que precisa sair vazia:
   `grep -nE "\{\{|<!-- (repeat|endrepeat|if:|endif)" docs/arquitetura.html`
   e, para garantir que é autocontida:
   `grep -nE "<(script|link|img)[^>]+(src|href)=\"(https?:)?//" docs/arquitetura.html`

## 7. Git

`git add docs/arquitetura.html` (só este arquivo) e commit em inglês, `docs: add architecture overview` (ou `docs: update architecture overview` ao regenerar), **sem** `Co-Authored-By` nem qualquer linha de atribuição. Não faça push nem merge.

## 8. Relatório (pt-BR)

O caminho do arquivo, o resumo de cada seção, os achados de autorização (com o alerta, se houver ponto sem checagem), o que não foi verificado e o próximo passo: abrir a página no navegador, revisar e regenerar com `/groundwork:architecture` sempre que um ADR novo entrar em `docs/decisoes.md`.
