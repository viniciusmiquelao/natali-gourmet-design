# Natali Gourmet: design

Telas e protótipo clicável do sistema de pedidos da Natali Gourmet (v1, dezembro de 2026). O código fica em [natali-gourmet](https://github.com/viniciusmiquelao/natali-gourmet).

## Escopo do design

Não há site de pedido. O WhatsApp é o único canal do cliente. O painel (admin) tem login e 3 telas: pedidos, cardápio do dia e impressão do cupom. Sem fidelidade nem cashback (decisão da Natali).

## Telas

Tudo em HTML (sem imagem de referência). Cada arquivo de `telas-html/` é a tela renderizada, estática e autocontida, pronta pra ler como código. O protótipo clicável em `prototipo/` é a fonte e continua navegável.

| Tela | Arquivo | Cards do Trello |
|---|---|---|
| Admin: login (padrão) | telas-html/login.html | 2 |
| Admin: login, senha errada | telas-html/login-erro.html | 2 |
| Admin: login, bloqueado por tentativas | telas-html/login-bloqueado.html | 2 |
| Admin: login, sessão expirada | telas-html/login-sessao-expirada.html | 2 |
| Admin: cardápio do dia | telas-html/admin-cardapio.html | 3 |
| Cardápio do dia em imagem (enviada no WhatsApp) | prototipo/cardapio-dia.html | 4, 9 |
| Admin: pedidos | telas-html/admin-pedidos.html | 5 |
| Admin: impressão | telas-html/admin-impressao-cupom.html | 5, 10 |
| Cupom 80 mm | telas-html/cupom-80mm.html | 10 |
| Atendente no WhatsApp (5 momentos) | prototipo/whatsapp.html | 6, 7, 8, 9 |

O login mobile é o mesmo `login.html`, responsivo (abrir com largura de celular). As telas de setup, homologação, testes e go-live (cards 1, 11, 12, 13) não têm tela desenhada.

## Como ver

- Protótipo clicável: abrir `prototipo/index.html` no navegador (rotas `#/login`, `#/admin-pedidos`, `#/admin-cardapio`, `#/cupom`). O atendente está em `prototipo/whatsapp.html`.
- Apresentação: `apresentacao/index.html`.

## Dados de exemplo

Preços dos extras (exceto o ovo), sobremesas, a cliente Mariana e os pedidos são inventados. Os valores reais entram depois.

## Arquivo

`arquivo-versao-com-site/` guarda as telas da primeira versão, com site de pedido, carrinho, checkout e perfil de fidelidade. Saíram do escopo em 08/12/2026. Não usar de referência.
