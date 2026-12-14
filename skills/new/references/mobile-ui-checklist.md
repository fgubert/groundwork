# Checklist de UI mobile

> O plugin oficial `expo` cobre: UI com Expo Router, componentes e estilo nativos, animação, busca de dados, builds e deploy (EAS), upgrades de SDK. Este checklist cobre só o que ele não cobre; conferir toda tela nova ou alterada.

## Toque
- [ ] Alvos tocáveis com no mínimo 44x44 pt (iOS) / 48x48 dp (Android); usar `hitSlop` se o visual for menor.
- [ ] Espaço entre alvos vizinhos suficiente para não tocar no errado.

## Safe areas e teclado
- [ ] Conteúdo não fica sob notch, barra de status nem indicador home, inclusive em telas fora das abas.
- [ ] Teclado não cobre campo nem botão de envio; o formulário rola e o campo focado fica visível.
- [ ] `returnKeyType` e ordem de foco entre campos fazem sentido; o teclado certo por campo (e-mail, número).

## Acessibilidade nativa
- [ ] Todo elemento interativo tem `accessibilityLabel` e `accessibilityRole`; estados com `accessibilityState`.
- [ ] Ícones sem texto têm label; elementos decorativos ficam fora da leitura.
- [ ] Layout não quebra com fonte dinâmica no maior tamanho (sem altura fixa em texto).
- [ ] Contraste suficiente; informação não depende só de cor.
- [ ] Testado com VoiceOver ou TalkBack em pelo menos o fluxo principal.

## Modo escuro
- [ ] Cores vêm de tokens do tema, não de valores fixos; a tela funciona nos dois modos.
- [ ] Imagens e ícones legíveis no escuro.

## Rede lenta ou offline
- [ ] A tela avisa quando está sem conexão e não trava.
- [ ] Ações que falham por rede podem ser tentadas de novo, sem perder o que o usuário digitou.
- [ ] Requisições têm timeout; sem spinner infinito.

## Estados
- [ ] Carregando: indicador ou esqueleto; sem tela em branco.
- [ ] Vazio: mensagem e próxima ação, não lista vazia muda.
- [ ] Erro: mensagem em português claro, com ação de tentar de novo.
