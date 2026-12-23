# Guia da Virada — Edição 2027 (Página de Vendas)

Página de vendas estática, mobile-first e de carregamento rápido (`HTML + CSS + GSAP + WebP`), pronta para publicação imediata na **Vercel** ou **Netlify**.

## Estrutura

- `index.html` — Página completa com fundo animado em camadas (aurora + canvas `#ceu-virada`), animações GSAP + ScrollTrigger, seletor interativo de intenção para 2027, carrossel mobile de amostras reais, lightbox com navegação e repasse automático de UTMs.
- `assets/` — Imagens otimizadas em `.webp` + card de compartilhamento social `og-cover.jpg` (`1200×630` para WhatsApp/Instagram).
- `ORDER_BUMP_CHECKOUT.md` — Duas sugestões prontas de Order Bump (copy, preço e entregáveis) para configurar no checkout.
- `netlify.toml` e `vercel.json` — Configuração estática e cache de `assets/`.

## Antes de ligar o tráfego

1. No início do `<script>` em `index.html`, preencha:
   - `var CHECKOUT_URL = "https://...";` *(URL real do checkout)*
   - `var GARANTIA_DIAS = "7";` *(opcional — exibe o selo de garantia somente quando confirmado)*
   - `var SUPORTE_CONTATO = "suporte@...";` *(opcional — e-mail ou link `https://wa.me/...` no rodapé)*
2. No `<head>` de `index.html`, atualize `og:image` e `twitter:image` com o domínio final (`https://seudominio.com.br/assets/og-cover.jpg`) para que a prévia do link apareça no WhatsApp.
