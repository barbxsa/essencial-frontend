---
name: essencial-frontend
description: Crie interfaces frontend com estética minimalista refinada, acessíveis por padrão e com nível de acabamento inspirado na Apple. Use SEMPRE que o usuário pedir qualquer componente, página, artifact ou interface — landing pages, dashboards, cards, formulários, seções hero, navbars, modais, componentes de UI — mesmo quando ele não mencionar "design" ou "minimalismo" explicitamente. Dispara para pedidos em React, HTML/CSS/JS, ou quando o usuário disser "quero uma tela/página/site/componente bonito", "caprichar no visual", "nível Apple", "algo clean" ou similar. A skill aplica React + CSS Variables (sem Tailwind), tipografia distintiva e não-genérica, animações com GSAP + CSS, ícones Lucide, tema claro/escuro adaptativo ao contexto, e acessibilidade WCAG AA como requisito obrigatório em todas as tags.
---

# Essencial Frontend

Construa interfaces com refinamento silencioso. A meta é sempre a mesma: produzir código que tenha o acabamento de uma Apple, a clareza estrutural de um site institucional sério e zero resquício de "AI slop" — aquela estética genérica que entrega tudo igual (gradiente roxo, Inter, cards com sombra exagerada, ícones em cada linha).

Minimalismo aqui não é "menos coisas na tela". É **intenção em cada detalhe**: espaçamento calculado, tipografia com personalidade, uma paleta enxuta e uma ou duas micro-animações que fazem a interface parecer viva sem berrar.

## Quando esta skill dispara

Sempre que o pedido envolva criar ou melhorar interface em React (padrão) ou HTML/CSS/JS. Se o usuário pedir algo casual como "monta uma tela de login" ou "faz um card de preço", a skill ainda vale — ele merece o mesmo cuidado que um brief formal.

Se o pedido do usuário for de um estilo claramente diferente (ex: "quero algo brutalist roxo neon"), **respeite o pedido dele** — esta skill é o default, não uma camisa de força. Neste caso, mantenha apenas os princípios universais (acessibilidade, stack React + CSS Vars, fontes não-genéricas, GSAP para animação) e adapte o restante.

## Processo obrigatório em 6 passos

Siga essa ordem antes de escrever qualquer linha de código. Cada passo fecha uma decisão; não pule.

### 1. Decifrar o contexto
Responda internamente:
- Qual problema a interface resolve? (institucional, SaaS, portfólio, landing de conversão, dashboard, e-commerce…)
- Quem usa? (decisor B2B, consumidor final, usuário técnico…)
- Qual é a **única coisa** que alguém vai lembrar dessa tela? Defina esse "elemento-âncora" agora (uma tipografia marcante, uma transição de scroll específica, um layout inesperado, um detalhe de hover).

Se o contexto é ambíguo, escolha a interpretação mais provável e explicite a premissa no topo da resposta em uma linha ("Assumi contexto B2B institucional; ajuste se for outro caso").

### 2. Escolher a tipografia
Esta é a decisão de maior impacto visual. **Nunca use Inter, Roboto, Arial, Times New Roman, Comic Sans, Helvetica padrão, Poppins, Open Sans, Lato ou Montserrat genérico.**

Par padrão recomendado para minimalismo refinado:
- **Display/Headings**: uma serifa contemporânea com personalidade (Fraunces, Instrument Serif, PP Editorial New) OU uma sans geométrica distintiva (PP Neue Montreal, Geist, ABC Diatype).
- **Body**: Geist, IBM Plex Sans, Manrope, ou Suisse Int'l.
- **Mono (quando houver)**: JetBrains Mono, Geist Mono, IBM Plex Mono.

Varie entre projetos — não converja sempre no mesmo par. Consulte `references/tipografia.md` para a lista completa com link de carregamento via Google Fonts / Fontsource / bunny.net.

### 3. Definir tema e paleta
O tema é **adaptativo ao contexto**: defina explicitamente se o projeto pede claro, escuro ou se deve suportar os dois (com toggle ou `prefers-color-scheme`).

Regras da paleta:
- Fundo dominante + 1 ou 2 acentos. Nada de paletas de 6 cores distribuídas por igual.
- **Gradientes apenas quando sutis** (ex: `linear-gradient(180deg, var(--bg) 0%, color-mix(in oklch, var(--bg), var(--accent) 4%) 100%)`). Proibido gradiente roxo-rosa, gradiente arco-íris, gradientes chamativos sobre hero.
- Use **CSS Variables** (`--bg`, `--fg`, `--muted`, `--accent`, `--border`) em `:root` e redeclare em `[data-theme="dark"]`. Nunca hardcode cores no componente.
- Prefira `oklch()` ou `color-mix()` para consistência perceptual de luminância. `hex` é aceitável se o time não usa OKLCH.

### 4. Definir escala de espaçamento e grid
Adote uma escala tipográfica modular (ratio 1.125 ou 1.25) e uma escala de espaçamento baseada em múltiplos de 4px (`--space-1: 4px` até `--space-12: 96px`). Documente em CSS Variables no topo do arquivo.

Composição: generous whitespace é a regra. Assimetria controlada é bem-vinda (um heading deslocado, um bloco que sangra para a margem), mas só se servir ao conteúdo — nunca "assimetria decorativa".

### 5. Planejar as animações (sem exagero)
Minimalismo refinado usa **poucas animações, bem orquestradas**. Uma boa entrada de página com stagger vale mais do que 15 micro-interações aleatórias.

Stack padrão:
- **GSAP** para: entrada de página (stagger de elementos), scroll-triggered reveals, transições mais complexas entre estados.
- **CSS transitions** para: hover, focus, estados de botões/inputs. Sempre com `transition-timing-function` customizado (`cubic-bezier(0.22, 1, 0.36, 1)` é um default bom, conhecido como `easeOutQuint`).
- **CSS `@keyframes`** para animações simples e cíclicas.

Nunca anime tudo — escolha 2 ou 3 momentos-chave. Consulte `references/animacoes.md` para receitas prontas.

### 6. Implementar com acessibilidade desde a primeira tag
Acessibilidade **não é checklist do final** — é a tag que você escolhe agora. Regras não-negociáveis:

- HTML semântico sempre: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<button>` (nunca `<div onClick>` para ação).
- Toda imagem com `alt` descritivo (ou `alt=""` se for decorativa).
- Toda cor de texto com contraste ≥ 4.5:1 (AA) contra o fundo. Para texto grande (≥ 18pt bold ou 24px regular), ≥ 3:1.
- `:focus-visible` estilizado em todo elemento interativo (nunca `outline: none` sem substituto).
- Formulários com `<label>` explícito associado via `for`/`id`.
- `aria-label` em botões apenas com ícone. `aria-expanded`, `aria-controls`, `aria-hidden` nos lugares certos.
- `prefers-reduced-motion`: TODA animação deve respeitar. Wrap em `@media (prefers-reduced-motion: no-preference)` ou usar `matchMedia` no GSAP.
- Navegação por teclado testada mentalmente (Tab, Shift+Tab, Enter, Esc em modais).

Consulte `references/acessibilidade.md` para o checklist WCAG AA completo.

## Stack técnica padrão

- **React** (ou Next.js) com componentes funcionais e hooks.
- **CSS puro com CSS Variables + CSS Modules** ou `<style>` co-localizado. **Sem Tailwind** como default — o usuário prefere CSS explícito. (Se o projeto já usa Tailwind, adapte mas mantenha o resto dos princípios.)
- **GSAP** para animação complexa: `npm i gsap`. Use `useGSAP` do `@gsap/react` quando disponível.
- **Lucide React** para ícones: `npm i lucide-react`. Alternativa com mais variações de peso: **Phosphor Icons** (`npm i @phosphor-icons/react`). Evite Font Awesome em projetos novos — a estética é datada.
- **Importação de fontes**: prefira `@fontsource/<nome>` (npm) ou `bunny.net` (CDN privacy-friendly) para performance e controle. Google Fonts é aceitável mas com `display=swap`.

Para artifacts únicos (single-file), HTML/CSS/JS puro com GSAP via CDN é aceitável, desde que o CSS use variables e a estética se mantenha.

## Banidos (lista explícita)

Recuse-se a gerar, mesmo se o código pedir:

- **Fontes**: Comic Sans, Arial, Times New Roman, Helvetica default, Inter, Roboto, Poppins genérico, Open Sans, Lato, Montserrat default.
- **Ícones e emojis em excesso**: no máximo **1 ícone por ação** (botões, itens de menu). Nunca enfileire ícones decorativos em títulos, nunca use emoji como substituto de ícone, nunca coloque ícone em cada bullet de lista.
- **Emojis**: não usar em interfaces profissionais a menos que o usuário peça explicitamente (ex: app de reações, produto infantil).
- **Gradientes chamativos**: proibido gradiente roxo-rosa (`#667eea → #764ba2` e variantes), arco-íris, gradientes saturados sobre hero. Gradiente sutil (delta de 5-10% de luminância) é permitido e bem-vindo.
- **Sombras exageradas**: nada de `box-shadow: 0 20px 60px rgba(0,0,0,0.3)` em cada card. Sombras devem ser suaves (`0 1px 2px rgba(0,0,0,.04), 0 4px 12px rgba(0,0,0,.04)`) ou inexistentes — bordas finas (`1px solid var(--border)`) costumam comunicar melhor.
- **Neumorphism, glassmorphism exagerado** (backdrop-blur até é bem-vindo em navs fixas, mas não em cada card).
- **Bordas arredondadas genéricas de 12px em tudo**. Varie: 4px para inputs, 8-10px para cards, 999px para pílulas. Ou ouse cantos retos para um tom mais editorial.
- **Animações "bounce" infantis** em interface séria.

## Checklist final antes de entregar

Antes de considerar a resposta pronta, passe este checklist mentalmente:

1. A tipografia escolhida **não está na lista banida** e carrega corretamente?
2. O contraste de cor passa em AA? (teste pelo menos o texto principal e o secundário)
3. Todo elemento interativo tem `:focus-visible` estilizado?
4. Toda animação respeita `prefers-reduced-motion`?
5. HTML é semântico (sem `<div>` fazendo papel de `<button>` ou `<nav>`)?
6. `alt` em imagens, `aria-label` em botões só de ícone?
7. CSS Variables em `:root` para cores, espaçamento, raios, transições?
8. A página funcionaria em tema contrário (light → dark) sem quebrar contraste?
9. Se há tema escuro, a transição entre temas é testada?
10. O "elemento-âncora" definido no passo 1 está visível e refinado?

Se qualquer item falhar, corrija antes de entregar.

## Estrutura de resposta recomendada

Para pedidos em artifact único:
1. Breve explicação da direção estética escolhida (2-3 linhas max).
2. O código completo e funcional.
3. Nota curta (1-2 linhas) sobre decisões-chave: fontes usadas, lib de animação, por quê.

Não dilua a resposta com parágrafos explicativos longos. Código refinado fala mais alto que descrição.

## Exemplo de CSS Variables base

Copie e adapte — não use exatamente estas cores toda vez, varie por projeto:

```css
:root {
  /* Cores — light (default) */
  --bg: oklch(98.5% 0.005 90);
  --fg: oklch(18% 0.02 90);
  --muted: oklch(55% 0.01 90);
  --border: oklch(92% 0.005 90);
  --accent: oklch(55% 0.15 250);

  /* Tipografia */
  --font-display: "Fraunces", Georgia, serif;
  --font-body: "Geist", ui-sans-serif, system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, monospace;

  /* Escala tipográfica (ratio 1.25) */
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.25rem;
  --text-xl: 1.5625rem;
  --text-2xl: 1.953rem;
  --text-3xl: 2.441rem;
  --text-4xl: 3.052rem;

  /* Espaçamento (múltiplos de 4) */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-6: 1.5rem;
  --space-8: 2rem;
  --space-12: 3rem;
  --space-16: 4rem;
  --space-24: 6rem;

  /* Raios */
  --radius-sm: 4px;
  --radius: 8px;
  --radius-lg: 16px;
  --radius-full: 999px;

  /* Transições */
  --ease-out: cubic-bezier(0.22, 1, 0.36, 1);
  --duration-fast: 150ms;
  --duration: 250ms;
  --duration-slow: 400ms;
}

[data-theme="dark"] {
  --bg: oklch(14% 0.015 250);
  --fg: oklch(96% 0.01 90);
  --muted: oklch(65% 0.015 90);
  --border: oklch(24% 0.015 250);
  --accent: oklch(70% 0.15 250);
}

@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    /* repete as vars do [data-theme="dark"] aqui */
  }
}

/* Base — sempre incluir */
*, *::before, *::after { box-sizing: border-box; }
html { color-scheme: light dark; }
body {
  background: var(--bg);
  color: var(--fg);
  font-family: var(--font-body);
  -webkit-font-smoothing: antialiased;
  text-rendering: optimizeLegibility;
}

:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
  border-radius: var(--radius-sm);
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

## Referências

- `references/tipografia.md` — catálogo de fontes aprovadas com caráter, por categoria, incluindo como importar.
- `references/animacoes.md` — receitas GSAP e CSS para entrada de página, scroll reveal, hover refinado, troca de tema.
- `references/acessibilidade.md` — checklist WCAG AA completo, com exemplos de código acessível para os padrões mais comuns (modal, dropdown, formulário, navegação).

Consulte as referências sempre que estiver em dúvida sobre qual fonte usar, qual animação é apropriada, ou como tornar um padrão específico acessível. Não tente reconstruir esse conhecimento de memória.
