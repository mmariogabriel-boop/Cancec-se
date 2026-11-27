CANECO-SE — SITE RESPONSIVO

1. Extraia todo o ZIP. Abra index.html no navegador para visualizar.
2. Para ativar pedidos via WhatsApp, abra config.js em um editor de texto.
   Preencha whatsapp com o número oficial: código do país + DDD + número,
   somente dígitos. Preencha instagram com a URL oficial completa, se houver.
3. Para editar o catálogo, abra app.js e localize a lista products. Cada produto
   tem nome, categoria, descrição, etiqueta e imagens. Os arquivos estão em assets/.
4. Os estilos, cores e layout estão em style.css. O texto institucional está em index.html.
5. Publicação: hospede os arquivos como site estático. Em Cloudflare Pages, crie um
   projeto de upload direto e envie a pasta extraída (index.html na raiz, junto a
   config.js, app.js, style.css e assets/). Não precisa de banco de dados ou servidor.

FUNCIONALIDADES: filtros, galeria de fotos, vídeos, pedido de orçamento com
quantidades, personalização, data desejada, cópia e envio por WhatsApp quando
configurado. A seleção é salva localmente no navegador, não em um banco de dados.

PENDÊNCIAS ANTES DA PUBLICAÇÃO: confirmar contato, preços, prazos, condições de
pagamento/entrega e autorização para publicar as imagens e vídeos (incluindo
fotos de clientes, marcas e personagens). Os produtos estão sob consulta e o
site não recebe pagamentos nem registra pedidos em servidor. Sem WhatsApp
configurado, o usuário pode gerar e copiar a solicitação, mas não enviá-la pelo site.
