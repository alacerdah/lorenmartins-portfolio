# Portfólio UGC — Loren Martins

> Site-portfólio para a criadora de conteúdo **Loren Martins**, de São José dos Campos (SP), 26 anos.
> Nichos, na ordem das abas: beleza & autocuidado, tech & educação, experiências, moda & acessórios, bem-estar & fit, bebidas & drinks e pet (e Black Friday, em primeiro, só em outubro e novembro).

---

## Stack

| Camada | Tecnologia | Versão |
|---|---|---|
| Framework | Astro | 7.3.x |
| CSS | Tailwind CSS v4 | via `@tailwindcss/vite` |
| Fontes | Fraunces (display, serif) + Instrument Sans (body) + Inter (balões) | Google Fonts |
| Deploy | Netlify | `netlify.toml` na raiz |
| Node mínimo | 22 | definido em `engines` e `netlify.toml` |

## Estrutura de arquivos

```
src/
  pages/
    index.astro          ← página inicial (lorenmartins.com.br): links pra marcas (portfólio, mídia kit) e creators (mentoria); `MIDIA_KIT`, `MENTORIA_LINK` e textos no topo
    portfolio.astro      ← portfólio em português (`<Home lang="pt" />`), em /portfolio
    en/index.astro       ← portfólio em inglês (`<Home lang="en" />`), em /en/
    apps.astro           ← portfólio de UGC para apps, em inglês (`<AppsHome />`), em /apps
    mentoria.astro       ← página de venda da mentoria; preço (`PRECO_MENTORIA`), WhatsApp e textos ficam no topo do arquivo
  layouts/
    Layout.astro         ← shell HTML, meta tags, Google Fonts, IntersectionObserver
  components/
    Home.astro           ← a página inteira (TODOS os dados ficam no frontmatter)
    AppsHome.astro       ← portfólio em inglês para apps: números das contas (Pure, LingoPanda, Tell No One), apps, vídeos em destaque, formatos e contato; dados no topo do arquivo
    ProfileStats.astro   ← seção "Mídia kit" do portfólio (#midia-kit): números do Instagram, gráficos, público e redes; lê os números de src/data/instagram.json
    Photo.astro          ← imagem com placeholder (ícone + legenda quando sem src)
    VideoFrame.astro     ← moldura 9:16 com embed do Instagram (ou placeholder)
    OvalPortrait.astro   ← retrato oval da seção "Quem eu sou" (anel rosa, texto curvo, sparkles animados)
    Sparkle.astro        ← estrela decorativa de 4 pontas (fill ou outline)
  data/
    instagram.json       ← números do mídia kit (seguidores, últimos 30 dias, público) e a data da coleta; atualizado pelo robô
  styles/
    global.css           ← tokens de cor/fonte, utilitários (.stripes, .hard-shadow, .marquee-track, animações)
scripts/
  update-instagram.mjs   ← busca os números na API do Instagram (Meta) e grava src/data/instagram.json
.github/workflows/
  instagram.yml          ← robô semanal (segunda 8h17) que roda o script e faz commit no main quando algum número muda
public/
  images/                ← fotos do portfólio (referenciadas como "/images/nome.ext")
    loren.webp           ← foto principal (hero)
    loren2.png           ← foto da seção "Quem eu sou" (oval portrait)
  favicon.svg
```

## Como editar conteúdo

**Tudo que muda no site** (textos, fotos, marcas, nichos, cases, links de contato) fica no topo do frontmatter de `src/components/Home.astro`, nas constantes. Textos com tradução usam `t("português", "english")`; `/portfolio` e `/en/` renderizam esse mesmo componente (o portfólio de apps, `/apps`, usa `AppsHome.astro`):

| Constante | O que controla |
|---|---|
| `photos` | Caminhos das fotos do hero, "sobre" e da polaroid da última seção (`contato`) |
| `contact` | Email, Instagram, TikTok, WhatsApp, mídia kit (`mediaKit` também liga o botão "Mídia kit" do topo) |
| `brandRows` | Logos do carrossel de marcas (2 faixas). Cada logo é `logo("Nome", "arquivo.png")` e o arquivo fica em `public/images/logos/` |
| `niches` | Lista de nichos na ordem das abas e dos botões do "Sobre". `black-friday` é temporário: faixa, aba e botão só aparecem de 1º/out a 30/nov, e a aba abre primeiro e junta sozinha todos os vídeos com a etiqueta "Black Friday" |
| `videos` / `realVideos` | Vídeos por nicho (quantos quiser; nicho sem nenhum ganha 3 espaços reservados). Em `realVideos` preencha por nicho: `brand`, `src` = arquivo .mp4 (em `public/videos/`) ou `permalink` do Instagram, `badge` opcional (adesivo tipo "+80 mil views"), `embed` = link de vídeo do Canva (`/view?embed`), `first: true` = primeiro da aba |
| `englishVideos` | Vídeos em inglês, só na página `/en/`, logo depois do topo |
| `viralVideos` | Seção "Cases virais": vídeos soltos com balão de views (o do meio, o mais visto, fica um pouco maior), com `logo`, `views`, `text` e `insights` (print em `public/images/insights/`; quando existe, o balão abre o print) |
| `carousels` | Carrosséis do feed; `slides` = array de caminhos de imagem ou vídeo .mp4, `badge` = adesivo na foto |
| `gallery` | Fotos UGC: faixas em movimento. Imagem otimizada em `public/images/galeria-web/` (640 px de largura), `brandName` e `logo` |
| `salesCases` | Cases de venda: marca, vídeo, explicação e números (`kpis`) |
| `feedbacks` | Parede de feedbacks: cada marca vira um card com as mensagens dela. `logo` = `/images/logos/...` |

Para adicionar fotos: colocar em `public/images/` e usar o caminho `/images/nome.ext`.

## Seções da página

1. **Header** — fixo, com navegação, PT/EN e botão "Mídia kit"
2. **Hero** — foto da Loren, tags, headline, CTAs
3. **Marquee de marcas** — carrossel animado duplo (fundo vinho + faixa azul reversa)
4. **Quem eu sou** — seção com fundo listrado, card com bio + retrato oval animado
5. **Trabalhos por nicho** — botões de aba e faixa de vídeos que rola para o lado. Os vídeos com mais views (`views`) sempre vêm primeiro
6. **Carrosséis & fotos** — visualizador com cards empilhados + galeria masonry
7. **Cases de venda** — "Vídeos que venderam", logo depois de "Cases virais": vídeo, explicação e números
8. **Feedbacks** — parede de feedbacks das marcas
9. **Mídia kit** — números do Instagram (últimos 30 dias), gráficos e redes (`ProfileStats.astro`), logo antes do contato
10. **Contato/footer** — fundo vinho, faixa colorida, botões de contato

## Tokens de design (em `global.css`)

```
offwhite: #FAF6EF   (fundo)
wine:     #6B1F2E   (principal)
wine-deep:#3A0F18   (texto escuro)
wine-soft:#5A2A33   (texto secundário)
rose:     #F4C9D2   (rosa bebê)
sky:      #BFD9EE   (azul bebê)
```

## Animações

- **Scroll reveal** (`[data-reveal]`): elementos entram com fade + slide-up ao rolar. O `IntersectionObserver` no `Layout.astro` adiciona `.is-visible`.
- **Marquee**: carrossel de marcas com CSS `translateX(-50%)`, pausa no hover.
- **Sparkle pulse** (`.sparkle-animate`): brilhinhos pulsam com scale + rotação suave, cada um com duração e delay diferentes. Usa `transform-box: fill-box` nos SVGs pra não deslocar do lugar.
- Todas respeitam `prefers-reduced-motion`.

## Abas interativas

O sistema de abas é genérico via `data-tab` e `data-panel`:
- Botão: `data-tab="grupo:id"` + `aria-pressed`
- Painel: `data-panel="grupo:id"` + `hidden`
- Grupos usados: `niche:*` (demais nichos), `car:*` (carrosséis)

## Mídia kit automático

O robô `.github/workflows/instagram.yml` roda toda segunda (ou na hora, em Actions > "Atualizar mídia kit" > Run workflow) e usa os segredos `IG_USER_ID` e `IG_ACCESS_TOKEN` do GitHub (Settings > Secrets and variables > Actions). Ele nunca inventa número: métrica que a API não devolver mantém o valor antigo, e com token inválido o job falha (o GitHub avisa por e-mail) e o site continua com os números da última coleta. Os números também podem ser editados à mão em `src/data/instagram.json`.

O engajamento (`reelsEngagementPct`) é a média por Reel de (curtidas + comentários + compartilhamentos + salvamentos) ÷ contas alcançadas; até 30/11/2026 era ÷ visualizações. A data da coleta (`collectedAt`) fica só no arquivo: a linha de rodapé do cartão saiu em 28/12/2026.

## Contato

Sem formulário: todo contato (marca ou aluna) acontece direto por WhatsApp, e-mail ou Instagram/TikTok, pelos botões da seção de contato. O pop-up de "tabela de investimento" e o formulário final de contato (que usavam Web3Forms) foram removidos — dá preferência pra marca falar direto com a Loren.

## Dev server

```bash
npm run dev          # porta 4321 por padrão
npm run build        # build de produção em dist/
```

## Contato da Loren

- Email: contatolorenmartins@gmail.com
- Instagram: [@bylorenmartins](https://www.instagram.com/bylorenmartins)
- TikTok: [@bylorenmartins](https://www.tiktok.com/@bylorenmartins)

## Pendências

- [ ] Adicionar vídeos reais com `permalink` do Instagram/TikTok
- [ ] Fotos reais na galeria UGC (a seção de carrosséis e fotos só aparece com imagens reais)
- [ ] Slides reais nos carrosséis
- [ ] Mídia kit: configurar o app da Meta e os segredos `IG_USER_ID` e `IG_ACCESS_TOKEN` no GitHub
- [ ] Mídia kit: crescimento de seguidores, que só aparece no app
