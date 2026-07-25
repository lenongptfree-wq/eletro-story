# EletroZap

Marketplace de eletrônicos em página única (HTML/CSS/JS puro), com visual e estrutura inspirados no estilo Shopee: barra de busca em destaque, faixa de categorias, banners promocionais, ofertas relâmpago com cronômetro regressivo, grade de produtos com selos de desconto e frete grátis, e rodapé completo.

## Estrutura

- `index.html` — loja (site inteiro, não depende de outros arquivos além das fontes do Google Fonts via CDN).
- `admin.html` — painel administrativo com tela de login e gestão de produtos (preço e imagem).

## Painel Administrativo (`admin.html`)

- **Usuário:** `1234`
- **Senha:** `3214`
- Depois de logado, é possível alterar o preço, o preço original e a imagem (URL) de cada produto. O desconto (%) é recalculado automaticamente.
- **Importante:** este é um site 100% estático, sem servidor nem banco de dados. O login e as edições de produto acontecem apenas no navegador (JavaScript), então:
  - As credenciais ficam visíveis para quem inspecionar o código-fonte — **não é uma proteção de segurança real**, serve como uma trava simples de acesso.
  - As alterações de preço/imagem duram apenas enquanto a página está aberta; ao recarregar, tudo volta ao estado original, e nada é refletido automaticamente na loja (`index.html`).
  - Para produtos e login de verdade (persistentes e seguros), seria necessário um backend com banco de dados e autenticação — o GitHub Pages sozinho não hospeda isso.

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub (ex: `eletrozap-site`).
2. Suba o arquivo `index.html` para a raiz do repositório:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Site EletroZap"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/eletrozap-site.git
   git push -u origin main
   ```
   (ou use "Add file → Upload files" direto na interface do GitHub, sem precisar de terminal)
3. No repositório, vá em **Settings → Pages**.
4. Em "Build and deployment", escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e clique em **Save**.
5. Em alguns minutos o site fica no ar em:
   `https://SEU-USUARIO.github.io/eletrozap-site/`

## O que já funciona no site

- Cronômetro da "Oferta Relâmpago" contando regressivamente de verdade (em loop, para fins de demonstração).
- Contador do carrinho aumenta ao clicar em "Adicionar ao Carrinho".
- Menu mobile (ícone de três linhas) abre um painel de navegação em telas pequenas.
- Botão flutuante "voltar ao topo" aparece ao rolar a página.
- Totalmente responsivo (celular, tablet e desktop).

## O que é só ilustrativo (ajuste antes de vender de verdade)

- Preços, avaliações e quantidade de "vendidos" são fictícios.
- Os ícones dos produtos são ilustrações em SVG, não fotos reais — troque pelas fotos dos seus produtos.
- Links de "Entrar", "Cadastre-se", redes sociais e métodos de pagamento são placeholders (`#`).
- Não há backend: o carrinho e a busca são apenas visuais, sem processar pedidos de verdade.
