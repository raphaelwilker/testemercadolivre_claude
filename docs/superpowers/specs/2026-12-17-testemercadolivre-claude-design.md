# testemercadolivre_claude — Design

Data: 2026-12-17 · Status: aprovado em conversa (resumo), aguardando leitura deste documento.

## Intenção e porquê

Refazer o teste de Front-End do Mercado Livre (repositório original `raphaelwilker/testemercadolivre`, AngularJS 1.6 + gulp) com uma stack moderna: **Angular (SSR) + TypeScript + Tailwind**.
A busca de produtos continua; o que muda é o **layout**, que passa a imitar o site real do Mercado Livre Brasil.
Uso provável: entrega de teste técnico / portfólio. Por isso o app precisa **rodar com um único comando, sem credenciais**, e parecer com o site real.

## Objetivos

- Três telas fiéis aos prints fornecidos pelo autor:
  - **Home** `/` — header amarelo (logo + busca + navegação de categorias), banner, cartões de benefícios, carrosséis de produtos, grade de categorias, rodapé.
  - **Busca** `/search?q=<termo>&page=<n>` — filtros à esquerda (categorias, condição, preço, etc.), grade de produtos (4 colunas no desktop), ordenação, paginação.
  - **Produto** `/item/:id` — galeria com miniaturas, título, preço, painel de compra à direita ("Comprar agora", "Adicionar ao carrinho"), características, descrição, perguntas, opiniões, produtos relacionados.
- Busca com o termo na URL: abrir ou recarregar `/search?q=notebook` mostra os resultados de "notebook" (bug do projeto original que não deve se repetir).
- Layout responsivo (mobile, tablet, desktop) com Tailwind.
- Estados explícitos: carregando, sem resultados, erro.
- Segredos do Mercado Livre nunca chegam ao navegador.

## Não objetivos

- Login, carrinho funcional, checkout, favoritos, conta do usuário.
- Pixel-perfect: fidelidade visual de estrutura, cores e hierarquia, não cópia de cada detalhe.
- Perguntas e opiniões reais: dependem do que a API expõe; no provedor de exemplo são dados fictícios.

## Anti-objetivos (seria falha mesmo que "funcione")

- Chave ou segredo da API no código do navegador ou no repositório.
- Interface que quebra (tela em branco, `undefined` na busca, `R$ undefined`) quando a API falha.
- App que só roda com credenciais.

## Restrições

- A API pública do Mercado Livre (`api.mercadolibre.com`) responde **403** sem autenticação. A API real exige aplicação cadastrada no DevCenter (no Brasil, 1 aplicação por conta, redirect URI HTTPS) e token OAuth (validade informada de ~6 h, renovável).
- GitHub Pages não executa servidor: o SSR exige hospedagem com Node (Render, Fly, Railway ou similar). Deploy fica fora deste design.
- O repositório é **público**: nenhum segredo, nem em histórico.
- Imagens e logo do Mercado Livre vêm de `mlstatic.com`; no provedor de exemplo usar imagens locais ou SVG gerados.

## Abordagens consideradas

1. **Angular SSR com rotas de API no servidor embutido (escolhida).** Um repositório, um deploy, SEO nas páginas de produto, segredo só no servidor.
2. Angular estático + pasta `server/` Express separada. Mais simples de entender, mas dois deploys e sem SSR.
3. Next.js. Resolve o servidor, mas troca Angular por React; contraria o pedido.

O autor escolheu a 1 e acrescentou Tailwind para o layout.

## Decisões (do autor)

- Angular SSR, TypeScript, Tailwind.
- Repositório público `raphaelwilker/testemercadolivre_claude`.
- Três telas descritas acima; busca mantida.
- Header com o logo do Mercado Livre.

## Decisões (minhas, a confirmar)

- **Versões:** Angular estável mais recente na criação do projeto, componentes standalone, signals, TypeScript `strict`, Tailwind na versão mais recente compatível.
- **Servidor:** no servidor do Angular SSR (Express), rotas `GET /api/home`, `GET /api/search?q&page&sort&filters`, `GET /api/items/:id`. O navegador só fala com essas rotas.
- **Dados:** interface `CatalogProvider` com dois provedores:
  - `MockCatalogProvider` (padrão): dados fictícios determinísticos, funciona offline, cobre busca, filtros, paginação, detalhe, perguntas e opiniões.
  - `MercadoLivreCatalogProvider`: ativa quando `ML_CLIENT_ID` e `ML_CLIENT_SECRET` existem no ambiente; busca e renova o token no servidor; mapeia a resposta da API para os mesmos tipos de domínio.
- **Tipos de domínio** próprios (`Product`, `ProductSummary`, `SearchResult`, `Filter`, ...), independentes do formato da API.
- **Logo:** SVG local simples, substituível pelo arquivo oficial.
- **Testes:** unitários para provedores e mapeamentos, para o serviço de busca e para componentes-chave (estados de carregando, vazio e erro, busca por URL).
- **README:** como rodar, variáveis de ambiente, como criar a aplicação no DevCenter, limitações.

## O que fica para quem constrói

- Estrutura de pastas, nomes, divisão em componentes, escolha do runner de testes.
- Quais filtros a tela de busca mostra com a API real (depende de `available_filters`).
- Detalhes visuais finos, ícones, animação do carrossel.
- Estratégia de cache no servidor para o token e respostas.
- Pipeline de deploy.

## Perguntas em aberto

- O autor vai criar a aplicação no DevCenter? Até lá, só o provedor de exemplo é verificável.
- O logo oficial será fornecido ou fica o SVG local?
