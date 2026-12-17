**Site:** https://lucascmazza24-bit.github.io/cleanmy/

# Site CleanMy — como colocar no ar e operar

## Publicar (GitHub Pages, grátis)
1. Crie um repositório no GitHub (ex.: `cleanmy`) e envie todos os arquivos desta pasta: `index.html`, `status.json` e a pasta `img/`.
2. Em Settings → Pages, escolha a branch `main` e a pasta raiz. O site fica em `https://SEU-USUARIO.github.io/cleanmy/`.
3. Coloque esse link na bio do Instagram.

## Operar pelo status.json (sem mexer no código)
- `"pedidosAbertos": false` → pausa os pedidos (o botão de envio trava e o início mostra "pedidos pausados").
- `"aviso": "Sem entrega em 27/12"` → faixa laranja no topo do site.
- `"semEntrega": ["2026-12-27", "2027-01-03"]` → domingos sem entrega; o site joga os pedidos para o domingo seguinte.
- `"pedidos"` → andamento de cada pedido. Use a Área da equipe (link no rodapé) para gerar a linha pronta e a mensagem para o cliente.

Etapas aceitas: recebido, confirmado, preparo, rota, entregue, cancelado.

## Como o pedido chega
O cliente monta o pedido, o site gera um código (ex.: CM2712-K7QF) e abre o WhatsApp da CleanMy com tudo escrito, incluindo o link de acompanhamento. Nada é salvo em servidor: o pedido só existe se o cliente tocar em enviar.

## Preços e cardápio
Ficam em `cardapio.json`: frete, base por marmita, taxa do cartão, desconto do Pix, tamanhos, ingredientes (preço de venda por 100 g) e as prontas com preço P/M/G e selo ("Nova", "Mais pedida"). Ao mudar a planilha, atualize esse arquivo; o site recalcula tudo sozinho.

## Área da equipe (rodapé do site)
- Atualizar pedido: cole a mensagem do cliente, escolha a etapa e copie a linha para o `status.json` + o aviso pronto para o WhatsApp do cliente.
- Produção da semana: cole todas as mensagens de pedido da semana e o site soma marmitas e gramas prontas por ingrediente, com texto pronto para a cozinheira. A compra continua pela planilha (fator de correção + margem).

## Prévia ao compartilhar
`img/og.jpg` é a imagem que aparece quando o link é colado no WhatsApp/Instagram. Depois do site no ar, troque em index.html o `content="img/og.jpg"` pelo endereço completo (ex.: https://cleanmy.github.io/img/og.jpg) e preencha `SITE` no início do script.
