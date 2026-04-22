# Animações — Receitas Essenciais

GSAP + CSS transitions são a stack padrão. Este arquivo traz receitas prontas para os padrões mais comuns em interfaces refinadas. Adapte durações e easings, mas mantenha os princípios.

## Princípios

1. **Menos é mais**: uma entrada bem orquestrada > dez micro-animações soltas.
2. **Timing > tudo**: easing errado estraga qualquer animação. Evite `linear` para movimento físico e `ease` genérico.
3. **Respeite `prefers-reduced-motion`**: sempre. Nenhuma exceção.
4. **Duração humana**: 150-250ms para hover/estados, 400-800ms para entradas e transições de seção. Acima disso só para narrativa (scroll storytelling).

## Easings favoritos

```css
/* Saída natural — default para quase tudo */
--ease-out: cubic-bezier(0.22, 1, 0.36, 1); /* easeOutQuint */

/* Entrada suave */
--ease-in-out: cubic-bezier(0.65, 0, 0.35, 1); /* easeInOutQuart */

/* Expressivo, com overshoot sutil (use com moderação) */
--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1); /* easeOutBack suave */

/* Rápido e seco (ideal para dismiss/close) */
--ease-sharp: cubic-bezier(0.4, 0, 0.6, 1);
```

No GSAP, equivalentes: `"power3.out"`, `"power4.inOut"`, `"back.out(1.2)"`, `"power2.inOut"`.

## Receita 1 — Entrada de página (hero com stagger)

Bem-vinda, uma vez por página. Dá a sensação de "tudo encaixou no lugar".

```jsx
import { useGSAP } from "@gsap/react";
import gsap from "gsap";
import { useRef } from "react";

export default function Hero() {
  const root = useRef(null);

  useGSAP(() => {
    const mm = gsap.matchMedia();
    mm.add("(prefers-reduced-motion: no-preference)", () => {
      gsap.from("[data-animate]", {
        y: 24,
        opacity: 0,
        duration: 0.9,
        ease: "power3.out",
        stagger: 0.08,
      });
    });
  }, { scope: root });

  return (
    <section ref={root}>
      <p data-animate>Apresentando</p>
      <h1 data-animate>O título da página.</h1>
      <p data-animate>Subtítulo que complementa o título.</p>
      <div data-animate><a href="#">Call to action</a></div>
    </section>
  );
}
```

## Receita 2 — Scroll reveal (ScrollTrigger)

Revela blocos conforme aparecem no viewport. Usar em no máximo 2-3 seções por página.

```jsx
import { useGSAP } from "@gsap/react";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { useRef } from "react";

gsap.registerPlugin(ScrollTrigger);

export default function RevealSection() {
  const root = useRef(null);

  useGSAP(() => {
    const mm = gsap.matchMedia();
    mm.add("(prefers-reduced-motion: no-preference)", () => {
      gsap.utils.toArray("[data-reveal]").forEach((el) => {
        gsap.from(el, {
          y: 40,
          opacity: 0,
          duration: 1,
          ease: "power3.out",
          scrollTrigger: {
            trigger: el,
            start: "top 80%",
            toggleActions: "play none none reverse",
          },
        });
      });
    });
  }, { scope: root });

  return (
    <section ref={root}>
      <h2 data-reveal>Seção</h2>
      <div data-reveal>Conteúdo</div>
    </section>
  );
}
```

## Receita 3 — Hover refinado (CSS puro, nunca GSAP)

Hover é território de CSS. GSAP em hover é exagero e prejudica performance.

```css
.btn {
  background: var(--fg);
  color: var(--bg);
  padding: var(--space-3) var(--space-6);
  border-radius: var(--radius-full);
  font-weight: 500;
  transition:
    transform var(--duration-fast) var(--ease-out),
    background var(--duration) var(--ease-out),
    box-shadow var(--duration) var(--ease-out);
}
.btn:hover {
  transform: translateY(-1px);
  background: color-mix(in oklch, var(--fg), var(--accent) 15%);
  box-shadow: 0 4px 20px -8px color-mix(in oklch, var(--accent) 40%, transparent);
}
.btn:active {
  transform: translateY(0);
  transition-duration: 80ms;
}
```

## Receita 4 — Entrada de card em grid (intersection observer sem GSAP)

Quando você não quer importar GSAP:

```css
@keyframes rise-in {
  from { opacity: 0; transform: translateY(16px); }
  to   { opacity: 1; transform: translateY(0); }
}

.card {
  opacity: 0;
  animation: rise-in 0.7s var(--ease-out) forwards;
}
.card:nth-child(1) { animation-delay: 0.05s; }
.card:nth-child(2) { animation-delay: 0.12s; }
.card:nth-child(3) { animation-delay: 0.19s; }
.card:nth-child(4) { animation-delay: 0.26s; }

@media (prefers-reduced-motion: reduce) {
  .card { opacity: 1; animation: none; }
}
```

## Receita 5 — Troca de tema (transição global)

Cuidado: animar TODAS as cores do site é caro. Anime apenas `background-color` e `color` na raiz, e deixe o resto herdar.

```css
html {
  transition:
    background-color var(--duration) var(--ease-out),
    color var(--duration) var(--ease-out);
}
/* NÃO faça `* { transition: ... }` — é caro e gera jank */
```

Para elementos específicos (borders, sombras) que você quer que acompanhem, aplique transição local.

## Receita 6 — Texto que "respira" no hero (GSAP timeline)

Para aquele toque Apple onde o título tem vida própria.

```jsx
useGSAP(() => {
  const mm = gsap.matchMedia();
  mm.add("(prefers-reduced-motion: no-preference)", () => {
    const tl = gsap.timeline({ defaults: { ease: "power3.out" } });
    tl.from("h1 .char", {
      y: "100%",
      opacity: 0,
      stagger: 0.02,
      duration: 0.8,
    })
      .from("h1", {
        letterSpacing: "0.05em",
        duration: 1.4,
        ease: "power2.out",
      }, "<");
  });
}, { scope: root });
```

Requer splitar o texto em spans por char (use `SplitText` do GSAP ou faça manual).

## Receita 7 — Cursor magnético (hover sutil)

Usar em, no máximo, 1 elemento-âncora por página (CTA principal do hero).

```jsx
const btnRef = useRef(null);

useGSAP(() => {
  const mm = gsap.matchMedia();
  mm.add("(prefers-reduced-motion: no-preference) and (hover: hover)", () => {
    const btn = btnRef.current;
    const onMove = (e) => {
      const rect = btn.getBoundingClientRect();
      const x = e.clientX - rect.left - rect.width / 2;
      const y = e.clientY - rect.top - rect.height / 2;
      gsap.to(btn, { x: x * 0.15, y: y * 0.15, duration: 0.4, ease: "power2.out" });
    };
    const onLeave = () => gsap.to(btn, { x: 0, y: 0, duration: 0.6, ease: "elastic.out(1, 0.5)" });
    btn.addEventListener("mousemove", onMove);
    btn.addEventListener("mouseleave", onLeave);
    return () => {
      btn.removeEventListener("mousemove", onMove);
      btn.removeEventListener("mouseleave", onLeave);
    };
  });
});
```

## O que NÃO fazer

- Anime propriedades que forçam layout (`width`, `height`, `top`, `left`). Prefira `transform` e `opacity`.
- Animações de bounce em tudo (infantiliza a interface).
- `animation-duration` maior que 1s em interação de UI (só em scroll storytelling).
- Fade-in de tudo na página sem stagger — parece "página carregando", não animação intencional.
- GSAP em hover (use CSS).
- Esquecer `prefers-reduced-motion`.
