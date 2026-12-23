# Guia de Order Bump para o Checkout — Guia da Virada 2027

Em ofertas digitais de **R$ 19,90**, o **Order Bump** (caixa de 1 clique dentro da tela de pagamento, logo antes do Pix/cartão) aumenta o ticket médio sem adicionar distração nem rolagem na página de vendas principal.

> **Regra de ouro:** o complemento precisa ter **utilidade diferente** da oferta principal (não parecer que faltou algo no guia de R$ 19,90, e sim facilitar a aplicação em grupo ou ao longo do ano).

---

## Opção 1 (Recomendada para os dias 23/12 a 31/12)
### Kit Imprimível “Mesa & Ceia com Intenção” (Família e Convidados)
Transforma o ritual individual em um momento bonito na mesa da virada com quem estiver junto.

- **Preço sugerido no bump:** `R$ 9,90` *(leva o pedido total para R$ 29,80 — faixa de altíssima aceitação no Pix)*
- **Título da caixinha no checkout (até 60 caracteres):**
  `Sim! Adicionar o Kit Imprimível Mesa da Família (+ R$ 9,90)`
- **Descrição curta no checkout (2–3 linhas):**
  `Vai passar com família ou amigos? Receba cartões prontos de “O que deixo em 2026 / O que convido para 2027” para colocar nos pratos, tags de significado dos alimentos da ceia e envelope da Carta de 2027 para imprimir em A4.`
- **O que entregar nesse PDF complementar (4 a 6 páginas A4 fáceis de montar na mesma identidade visual):**
  1. **6 cartões recortáveis de intenção** para os lugares da mesa (*“Meu desejo para 2027”*).
  2. **8 mini-tags de mesa** explicando o símbolo de cada prato/item (*Lentilha, Romã, Uvas, Louro, Velas*).
  3. **Molde de envelope dobrável** para guardar a Carta de 2027 até dezembro do próximo ano.
  4. **Folha “Nossa cápsula do tempo 2027”** para preencher em família ou casal na noite do dia 31.

---

## Opção 2 (Funciona tanto antes da virada quanto em janeiro inteiro)
### Planner Lunar Mensal 2027 — 12 Páginas Imprimíveis
O guia principal já traz o calendário lunar anual em 1 página; o bump entrega **1 página por mês** com espaço para anotar intenções na Lua Nova e revisões na Lua Cheia.

- **Preço sugerido no bump:** `R$ 12,90` *(pedido total R$ 32,80)*
- **Título da caixinha no checkout:**
  `Sim! Quero o Planner Lunar 2027 mês a mês (+ R$ 12,90)`
- **Descrição curta no checkout:**
  `Acompanhe o ano inteiro: 12 páginas mensais (Jan a Dez/2027) com espaço para escrever sua intenção de cada Lua Nova, colheitas da Lua Cheia e desapegos da Minguante — na mesma arte do guia.`
- **O que entregar nesse PDF complementar (13 páginas):**
  - Capa + 12 folhas mensais (Janeiro a Dezembro de 2027) com as 4 datas das fases principais daquele mês já preenchidas e 4 caixas de escrita.

---

## Checklist final antes de ligar os anúncios

1. No topo do `<script>` em `index.html`, preencher:
   - `var CHECKOUT_URL = "SUA_URL_DO_CHECKOUT";`
   - `var GARANTIA_DIAS = "7";` *(se confirmado na plataforma)*
   - `var SUPORTE_CONTATO = "seuemail@dominio.com";` *(ou link `https://wa.me/55...`)*
2. No `<head>` de `index.html`, trocar `assets/og-cover.jpg` em `og:image` e `twitter:image` pela URL pública completa (`https://seudominio.com.br/assets/og-cover.jpg`) para o WhatsApp carregar a miniatura em qualquer celular.
3. Fazer **1 teste real no celular** (clicando no link com `?utm_source=teste` → conferindo se a UTM chegou no checkout → verificando valor de R$ 19,90 + Order Bump opcional → conferindo o e-mail de entrega).
