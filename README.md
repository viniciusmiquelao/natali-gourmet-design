# Natali Gourmet: design

Telas e protótipo clicável do sistema de pedidos da Natali Gourmet (v1, dezembro de 2026). O código fica em [natali-gourmet](https://github.com/viniciusmiquelao/natali-gourmet).

## Escopo do design

Não há site de pedido. O WhatsApp é o único canal do cliente. O painel (admin) tem login e 3 telas: pedidos, cardápio do dia e impressão do cupom. Sem fidelidade nem cashback (decisão da Natali).

## Telas

| Tela | Arquivo | Cards do Trello |
|---|---|---|
| Admin: login (padrão, senha errada, bloqueado, sessão expirada, mobile) | telas/login-admin*.png, prototipo/index.html#/login | 2 |
| Admin: cardápio do dia | telas/admin-cardapio.jpg | 3 |
| Cardápio do dia em imagem (enviada no WhatsApp) | telas/cardapio-dia-imagem.png, prototipo/cardapio-dia.html | 3, 9 |
| Admin: pedidos | telas/admin-pedidos.jpg | 4 |
| Admin: impressão | telas/admin-impressao-cupom.jpg | 4, 10 |
| Cupom 80 mm | telas/cupom-80mm.jpg | 10 |
| Atendente no WhatsApp (5 momentos) | telas/whatsapp-atendente.jpg, prototipo/whatsapp.html | 6, 7, 8, 9 |

As telas de setup, homologação, testes e go-live (cards 1, 11, 12, 13) não têm tela desenhada.

## Como ver

- Protótipo clicável: abrir `prototipo/index.html` no navegador (rotas `#/admin-pedidos`, `#/admin-cardapio`, `#/cupom`). O atendente está em `prototipo/whatsapp.html`.
- Apresentação: `apresentacao/index.html`.

## Dados de exemplo

Preços dos extras (exceto o ovo), sobremesas, a cliente Mariana e os pedidos são inventados. Os valores reais entram depois.

## Arquivo

`arquivo-versao-com-site/` guarda as telas da primeira versão, com site de pedido, carrinho, checkout e perfil de fidelidade. Saíram do escopo em 08/12/2026. Não usar de referência.
