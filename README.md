# Portfólio — Mateus Mancini

Site estático (HTML, CSS e JavaScript puros). Não precisa de build nem de dependências.

## Estrutura

```
index.html            estrutura e conteúdo
css/style.css         estilos
js/main.js            comportamento (menu, animações, abertura com a logo, links de demonstração)
assets/photo.jpg      foto da seção Sobre
assets/og-image.png   imagem de compartilhamento (1200 × 630)
assets/projects/      capturas dos quatro projetos
```

## Hospedar

Suba a pasta inteira (com `index.html` na raiz) em qualquer hospedagem estática: Netlify, Vercel, Cloudflare Pages, GitHub Pages ou um servidor comum.

Para testar localmente, use um servidor (a abertura com partículas precisa de http):

```
python3 -m http.server 8000
```

e abra http://localhost:8000. Abrir o `index.html` com duplo clique também funciona.

## Abertura com a logo

A animação de partículas roda uma vez por sessão do navegador (por aba). Ao recarregar a página na mesma aba ela não aparece de novo. Para rever: abra em uma aba anônima, feche e abra a aba novamente, ou acesse o site com `?intro` no endereço (por exemplo `http://localhost:8000/?intro`).

## Depois de publicar

1. **Domínio:** no `<head>` do `index.html` há um bloco comentado com `canonical`, `og:url`, `og:image` e `twitter:image`. Descomente e troque `SEU-DOMINIO` pelo seu endereço. A imagem de compartilhamento só aparece nas redes com URL absoluta.
2. **Demonstrações:** em `js/main.js`, no objeto `DEMOS` (primeira linha), cole a URL https de cada projeto. O botão "Ver demonstração" só aparece quando houver URL. O Eniac Academy tem apenas o botão "Visitar site", porque o repositório é privado.
3. **Cores:** Deep Void `#0D0E12`, White `#FFFFFF` e Purple `#6336E8`. As variáveis estão no início de `css/style.css`.
