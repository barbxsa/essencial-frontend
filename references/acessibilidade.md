# Acessibilidade — Checklist WCAG AA Obrigatório

Acessibilidade é **requisito inegociável** nesta skill. Seguir esse checklist é o que separa um site profissional de um "site bonito que ninguém consegue usar com teclado".

## O mínimo que TODA entrega precisa ter

- [ ] HTML semântico correto (nunca `<div>` no papel de elemento interativo).
- [ ] Contraste de texto ≥ 4.5:1 (3:1 para texto grande ≥18pt bold / 24px regular).
- [ ] `:focus-visible` estilizado em todo elemento interativo.
- [ ] Navegação 100% por teclado (Tab, Shift+Tab, Enter/Space, Esc).
- [ ] `alt` em imagens informativas, `alt=""` em decorativas, nunca omitir.
- [ ] `<label>` associado a todo input (via `for`/`id` ou envoltório).
- [ ] `aria-label` em botões só de ícone e links sem texto.
- [ ] `prefers-reduced-motion` respeitado em TODA animação.
- [ ] Ordem de tab lógica (nunca `tabindex` positivo > 0).
- [ ] Headings em ordem hierárquica (`h1` → `h2` → `h3`, sem pular).

## HTML semântico — mapeamento rápido

| Uso | Tag correta | Errado |
|---|---|---|
| Barra de navegação | `<nav>` | `<div class="nav">` |
| Conteúdo principal | `<main>` | `<div class="main">` |
| Rodapé | `<footer>` | `<div class="footer">` |
| Seção de conteúdo | `<section>` com `<h2>` | `<div>` |
| Artigo independente | `<article>` | `<div>` |
| Barra lateral | `<aside>` | `<div>` |
| Ação clicável | `<button type="button">` | `<div onClick>` |
| Navegação interna/externa | `<a href>` | `<div onClick>` (nunca!) |
| Lista | `<ul>`/`<ol>` + `<li>` | `<div>` em sequência |

## Foco visível — padrão base

```css
/* Remove outline padrão apenas quando há substituto */
:focus { outline: none; }

/* Foco visível: aparece apenas em navegação por teclado */
:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
  border-radius: var(--radius-sm);
}

/* Para cards/links grandes, ring com box-shadow fica mais elegante */
.card:focus-visible {
  outline: none;
  box-shadow: 0 0 0 2px var(--bg), 0 0 0 4px var(--accent);
}
```

Nunca use `outline: none` sem um substituto visual claro. Isso quebra a11y em WCAG 2.4.7.

## Contraste

Ferramentas para testar: WebAIM Contrast Checker, `color-contrast()` CSS (quando suportar). Regras:

- Texto normal: **≥ 4.5:1** contra fundo.
- Texto grande (≥ 18pt bold ou 24px regular): **≥ 3:1**.
- Elementos de UI (bordas de input focados, ícones informativos): **≥ 3:1**.

Em tema escuro, não use branco puro (`#fff`) em fundo preto puro (`#000`) — gera halation ("vibração"). Prefira `oklch(96% 0.01 90)` em `oklch(14% 0.015 250)`.

## Formulários acessíveis

```jsx
<form>
  <div className="field">
    <label htmlFor="email">Email</label>
    <input
      id="email"
      name="email"
      type="email"
      required
      aria-describedby="email-help email-error"
      aria-invalid={hasError}
    />
    <p id="email-help" className="help">Usaremos apenas para contato.</p>
    {hasError && (
      <p id="email-error" className="error" role="alert">
        Email inválido.
      </p>
    )}
  </div>
  <button type="submit">Enviar</button>
</form>
```

Pontos:
- `<label htmlFor>` sempre associado.
- `aria-describedby` aponta para ajuda e erro.
- `aria-invalid={true}` quando há erro.
- Mensagem de erro com `role="alert"` para screen reader anunciar.
- `required` para validação nativa (o navegador cuida do aria também).

## Botões só com ícone

```jsx
import { X } from "lucide-react";

<button type="button" aria-label="Fechar modal" onClick={close}>
  <X aria-hidden="true" />
</button>
```

- `aria-label` no botão descreve a ação.
- `aria-hidden="true"` no ícone SVG (ele é decorativo — o nome acessível já está no botão).

## Links sem texto visível

```jsx
<a href="/github" aria-label="GitHub do projeto">
  <GitHubIcon aria-hidden="true" />
</a>
```

## Modal/Dialog acessível

Use `<dialog>` nativo quando possível (HTML5 + `dialog.showModal()` / `dialog.close()`). Ele já gerencia foco, Esc, e `aria-modal`.

```jsx
import { useRef, useEffect } from "react";

function Modal({ open, onClose, title, children }) {
  const ref = useRef(null);

  useEffect(() => {
    if (open) ref.current?.showModal();
    else ref.current?.close();
  }, [open]);

  return (
    <dialog
      ref={ref}
      onClose={onClose}
      aria-labelledby="modal-title"
    >
      <h2 id="modal-title">{title}</h2>
      {children}
      <button type="button" onClick={onClose} aria-label="Fechar">×</button>
    </dialog>
  );
}
```

Se precisar de uma implementação custom (framer-motion, animação complexa), garanta:
- Foco trap dentro do modal.
- Esc fecha.
- Foco retorna ao elemento que abriu.
- `role="dialog"` + `aria-modal="true"` + `aria-labelledby`.

## Dropdown/menu (disclosure)

```jsx
<button
  type="button"
  aria-expanded={open}
  aria-controls="menu-content"
  onClick={() => setOpen(!open)}
>
  Menu
</button>
<div id="menu-content" hidden={!open}>
  {/* ...itens */}
</div>
```

Para menus de navegação com setas (keyboard navigation), considere a lib `@radix-ui/react-dropdown-menu` — ela já resolve a11y completa.

## Imagens

```jsx
{/* Informativa */}
<img src="/hero.jpg" alt="Vista aérea da cidade ao amanhecer" />

{/* Decorativa (puramente estética) */}
<img src="/texture.png" alt="" aria-hidden="true" />

{/* Com legenda */}
<figure>
  <img src="/chart.png" alt="Gráfico de crescimento de 2020 a 2026" />
  <figcaption>Fonte: relatório anual 2026</figcaption>
</figure>
```

SVG inline com significado:
```jsx
<svg role="img" aria-label="Logo da empresa" viewBox="...">...</svg>
```

SVG decorativo:
```jsx
<svg aria-hidden="true" focusable="false" viewBox="...">...</svg>
```

## prefers-reduced-motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

No GSAP:
```js
const mm = gsap.matchMedia();
mm.add("(prefers-reduced-motion: no-preference)", () => {
  // animações aqui
});
```

## Skip link (navegação por teclado)

Todo site com navegação deve ter:

```jsx
<a href="#main" className="skip-link">Pular para o conteúdo</a>
<nav>...</nav>
<main id="main">...</main>
```

```css
.skip-link {
  position: absolute;
  left: -9999px;
}
.skip-link:focus {
  left: var(--space-4);
  top: var(--space-4);
  z-index: 999;
  background: var(--bg);
  color: var(--fg);
  padding: var(--space-2) var(--space-4);
  border-radius: var(--radius);
  box-shadow: 0 0 0 2px var(--accent);
}
```

## Cores para comunicar estado

Nunca use apenas cor para transmitir informação. "O campo ficou vermelho" não basta — adicione ícone de erro, texto de erro, ou mudança de borda/background.

## Zoom e responsividade

- Suporte zoom até 200% sem quebra.
- Nunca desabilite zoom (`<meta viewport>` não deve ter `user-scalable=no`).
- Use `rem`/`em` em vez de `px` em tamanhos de fonte e espaçamento quando possível.

## Leitor de tela — teste mínimo

Antes de entregar, teste pelo menos um fluxo crítico com:
- **VoiceOver** (Mac: `Cmd+F5`)
- **NVDA** (Windows, grátis)

Confira se a ordem de leitura faz sentido e se os elementos interativos têm nome acessível claro.

## Recursos de consulta

- WCAG 2.2 AA — https://www.w3.org/WAI/WCAG22/quickref/ (filtre por Level A e AA)
- Inclusive Components — https://inclusive-components.design/
- A11y Project Checklist — https://www.a11yproject.com/checklist/
