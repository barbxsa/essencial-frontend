# Tipografia — Catálogo Essencial

Este arquivo lista as fontes aprovadas para uso com a skill `essencial-frontend`, organizadas por função. Consulte antes de escolher qualquer par tipográfico.

## Princípios

1. **Pareie estilos diferentes**: serifa no display + sans no body (ou o contrário) quase sempre funciona melhor do que dois sans ou duas serifas.
2. **Nunca repita o mesmo par em projetos diferentes**. Vire esse catálogo com variedade.
3. **Peso e tracking fazem mais diferença que fonte**. Uma Söhne Regular em `letter-spacing: -0.01em` já tem personalidade. Uma Inter com o mesmo tratamento continua genérica.
4. **Teste em tamanho real** mentalmente. Serifas finas em body abaixo de 14px falham; sans geométricas em headings muito grandes podem ficar "flutuando".

## Sans-serif para DISPLAY (headings, hero)

| Fonte | Caráter | Carregamento |
|---|---|---|
| PP Neue Montreal | Geométrica contemporânea, muito usada em estúdios suíços | Pangram Pangram (licença) |
| ABC Diatype | Humanista técnica, ótima em UI séria | Dinamo (licença) |
| Geist | Moderna, legível, feita pela Vercel | `@fontsource/geist-sans` |
| Söhne | Clássica contemporânea (New Yorker, Stripe) | Klim (licença) |
| Neue Haas Grotesk Display | A "Helvetica que deu certo" | Commercial Type (licença) |
| Inter Display (variant) | **EVITAR** exceto se for a única opção — muito usada |
| Satoshi | Alternativa gratuita boa | `@fontsource/satoshi` ou Fontshare |
| General Sans | Neutra com personalidade | Fontshare |

## Sans-serif para BODY (texto corrido)

| Fonte | Caráter | Carregamento |
|---|---|---|
| Geist | Default sólido | `@fontsource/geist-sans` |
| IBM Plex Sans | Humanista, muito legível em tela pequena | `@fontsource/ibm-plex-sans` (grátis) |
| Manrope | Arredondada sem ser fofinha | `@fontsource/manrope` |
| Suisse Int'l | Swiss classic refinada | Swiss Typefaces (licença) |
| Söhne Buch | Peso de leitura da Söhne | Klim (licença) |
| Work Sans | Grátis, funcional | `@fontsource/work-sans` |

## Serifas (display OU body, dependendo do projeto)

| Fonte | Caráter | Carregamento |
|---|---|---|
| Fraunces | Serifa contemporânea com variantes opticais e "softness" ajustável. **Favorita** para display editorial | `@fontsource/fraunces` (grátis) |
| Instrument Serif | Display serif elegante, moderna | `@fontsource/instrument-serif` (grátis) |
| PP Editorial New | Didone contemporânea, luxuosa | Pangram Pangram (licença) |
| EB Garamond | Clássica, ótima para body longo | `@fontsource/eb-garamond` (grátis) |
| Cormorant Garamond | Serif elegante, contraste alto | `@fontsource/cormorant-garamond` (grátis) |
| Newsreader | Serif editorial grátis do Google | Google Fonts |
| Domaine Display | Serifa high-end (Stripe Press, Apple) | Klim (licença) |

## Monoespaçadas

| Fonte | Caráter | Carregamento |
|---|---|---|
| JetBrains Mono | Favorita para código em UI | `@fontsource/jetbrains-mono` (grátis) |
| Geist Mono | Combina com Geist Sans | `@fontsource/geist-mono` |
| IBM Plex Mono | Robusta, caráter técnico | `@fontsource/ibm-plex-mono` (grátis) |
| Berkeley Mono | Premium, muito refinada | Berkeley Graphics (licença) |
| Commit Mono | Boa opção grátis moderna | commitmono.com |

## Pares recomendados (copie e cole, varie entre projetos)

1. **Editorial elegante** — Fraunces (display) + Geist (body) + JetBrains Mono (code)
2. **Técnico sério** — PP Neue Montreal (display) + IBM Plex Sans (body) + IBM Plex Mono (code)
3. **Swiss refinado** — Neue Haas Grotesk Display (display) + Söhne (body)
4. **Luxuoso / premium** — PP Editorial New (display) + Suisse Int'l (body)
5. **Institucional grave** — EB Garamond (display) + Work Sans (body)
6. **SaaS moderno** — Geist (display+body) + Geist Mono (code) — usar apenas um de cada 4 projetos, cuidado para não virar default
7. **Editorial brasileiro** — Instrument Serif (display) + Manrope (body)

## Fontes PROIBIDAS

Nunca use como default, mesmo se estiverem "disponíveis":

- **Comic Sans** — qualquer situação
- **Arial** — qualquer situação
- **Times New Roman** — qualquer situação
- **Helvetica padrão do sistema** — use Neue Haas Grotesk em vez
- **Inter** — overused
- **Roboto** — overused
- **Poppins** — marca do "site vibe-codado"
- **Open Sans** — genérica
- **Lato** — genérica
- **Montserrat** (default Google Fonts) — overused
- **Raleway** — overused
- **Nunito** — fofa demais, genérica
- **Source Sans Pro** — genérica

**Exceção**: se o sistema de design do cliente já usa uma dessas e não há opção de trocar, aceite — mas compense com tratamento superior em peso, tracking e hierarquia.

## Como carregar fontes (padrões)

**Com `@fontsource` (recomendado em React/Next)**:
```bash
npm i @fontsource/fraunces @fontsource/geist-sans
```
```js
import "@fontsource/fraunces/400.css";
import "@fontsource/fraunces/600.css";
import "@fontsource/geist-sans/400.css";
import "@fontsource/geist-sans/500.css";
```

**Com Next.js (`next/font`)** — melhor performance:
```jsx
import { Fraunces, Geist } from "next/font/google";
const fraunces = Fraunces({ subsets: ["latin"], variable: "--font-display" });
const geist = Geist({ subsets: ["latin"], variable: "--font-body" });
```

**Com bunny.net CDN (alternativa privacy-friendly ao Google Fonts)**:
```html
<link rel="stylesheet" href="https://fonts.bunny.net/css?family=fraunces:400,600|geist:400,500&display=swap">
```

Sempre use `font-display: swap` para evitar FOIT. Defina `font-feature-settings` quando a fonte suportar (ex: `"ss01"`, `"cv11"` para alternativas estilísticas).
