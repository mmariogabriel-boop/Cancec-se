# Caneco-se — loja + ADM (Cloudflare Workers)

Projeto estático com API Worker e D1. Mantém as cinco linhas iniciais, fotos, vídeos e pedidos por WhatsApp. Não é checkout nem sistema de pagamentos; pedidos são gerados no navegador e não ficam armazenados no ADM. O ADM é de uma única conta (`admin`).

## 1. GitHub e Cloudflare

1. Crie um repositório privado no GitHub chamado `caneco-se`. Extraia o ZIP e envie **o conteúdo da pasta raiz** (incluindo `public`, `src`, `migrations`, `package.json`, `wrangler.jsonc` e `.gitignore`). Não envie o ZIP como único arquivo.
2. No Cloudflare Dashboard, em Storage & Databases > D1, crie `caneco-se-db`. Copie o Database ID e substitua `SUBSTITUA_PELO_ID_REAL_DO_D1` em `wrangler.jsonc`. Faça commit dessa alteração. O ID não é senha.
3. Abra o banco D1 > Console e execute o conteúdo de `migrations/0001_initial.sql` uma única vez (se usar este caminho, NÃO execute a mesma migração via Wrangler posteriormente). Alternativamente, com Node.js e Wrangler instalados, rode `npm install`, `npx wrangler login`, `npm run db:remote` na raiz, antes do deploy. Escolha apenas um caminho. A migração cria as tabelas e as cinco linhas iniciais. Não execute novamente para atualizar produtos.
4. Em Workers & Pages, crie um Worker a partir do GitHub (ou conecte um Worker existente). Escolha `caneco-se`, branch `main`, raiz do repositório `/`, sem comando de build adicional e comando de deploy `npx wrangler deploy`. O nome do Worker deve coincidir com `name` no Wrangler. Se o Cloudflare pedir autorização para GitHub, autorize este repositório.
5. Depois do primeiro deploy, em Settings > Variables and Secrets do Worker, adicione como **Secret** (não texto público):
   - `ADMIN_PASSWORD`: senha exclusiva e forte, pelo menos 12 caracteres (recomendo 20+ aleatórios).
   - `SESSION_SECRET`: segredo aleatório exclusivo, pelo menos 32 caracteres. Pode usar um gerenciador de senhas ou `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`.
   Salve e implante as variáveis caso o painel solicite. Não use os textos de exemplo como valores reais. Não coloque segredos no GitHub, no JS público ou no arquivo Wrangler.
6. Abra a URL real fornecida pelo Cloudflare, acrescente `/admin.html` (o Cloudflare pode redirecionar para `/admin`). Entre com usuário `admin` e a senha definida. A vitrine pode funcionar sem senha; o ADM permanece bloqueado até a configuração dos dois segredos.

## 2. Administrar

- Novo produto / Editar: nome, categoria, descrição, selo, valor opcional, posição, fotos e publicação. A primeira foto é a capa. Desmarque publicação para ocultar; excluir remove a linha do catálogo. Fotos enviadas são públicas quando alguém conhece a URL, inclusive se o produto estiver oculto; não envie material confidencial. Remover uma foto do produto não apaga os bytes do banco.
- Imagens JPG/PNG/WebP: o navegador reduz para JPEG (até 1400 px, até 1 MB por foto armazenada); 12 por produto. Os vídeos originais e a campanha de verão permanecem arquivos estáticos, editáveis pelo código, não pelo ADM. Não requer bucket R2. D1 tem limites de armazenamento; monitore o uso e evite uploads desnecessários.
- Configure WhatsApp com DDI, DDD e número e Instagram com URL HTTPS. Sem WhatsApp, o cliente apenas copia o orçamento. Teste o envio efetivo usando o contato correto.
- Produtos e contatos são persistidos no D1. Atualizações do site via GitHub não sobrescrevem esses dados. A senha e segredo só ficam no Worker. Para trocar a senha, altere o secret; sessões existentes tornam-se inválidas. Sessões expiram após 8h e o logout revoga a sessão. Limite de 8 tentativas de login por IP em 15 minutos.
- Faça backup periódico do D1 pelo painel ou por `npx wrangler d1 export DB --remote --output=backup.sql` e mantenha o arquivo fora do Git. As fotos novas também estão nesse banco.

## 3. Desenvolvimento local (opcional)

Requer Node.js 22.13+ para executar os testes. `npm install`; copie `.dev.vars.example` para `.dev.vars`, defina valores exclusivos; após configurar o ID do D1 no Wrangler, rode `npm run db:local` e `npm run dev`. Abra a URL que o Wrangler mostrar, normalmente `http://localhost:8787`. O banco local não é o banco online. Abrir diretamente `public/index.html` mostra apenas a vitrine inicial (sem ADM conectado).

## 4. Validação

`npm test` roda teste integrado da API contra SQLite local, com adaptador D1 simulado (Node 22). Exercita login, bloqueio sem autenticação, CSRF, catálogo inicial, upload e leitura de mídia, criação/edição/ocultação/exclusão, atualização de contatos, logout e limitação de tentativas. O runtime real do Cloudflare e o envio real do WhatsApp ainda devem ser homologados após publicar. Não há preços nem contatos oficiais pré-definidos.

Documentação: https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/ | https://developers.cloudflare.com/d1/get-started/ | https://developers.cloudflare.com/workers/static-assets/binding/
