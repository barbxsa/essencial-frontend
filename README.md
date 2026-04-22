# essencial-frontend

Uma skill para o Claude Code que gera interfaces frontend com estética minimalista refinada — acabamento nível Apple, zero AI slop.

## O que faz

Sempre que você pedir ao Claude para construir um componente, página ou interface — seja com "deixa bonito" ou só "faz uma tela de login" — a skill entra em ação e aplica uma filosofia de design consistente:

- **Tipografia distintiva** — pares de fontes com personalidade, nunca Inter, Roboto ou Poppins
- **CSS Variables** com cores OKLCH para um sistema de tokens sustentável e temável
- **Animações GSAP** usadas com parcimônia — 2-3 momentos orquestrados valem mais que 15 micro-interações aleatórias
- **Ícones Lucide React** com limite rígido de 1 ícone por ação
- **Acessibilidade WCAG AA** embutida desde a primeira tag, não adicionada no final
- **Temas claro/escuro** via `[data-theme]` e `prefers-color-scheme`

**Stack:** React + CSS Variables (sem Tailwind por padrão) · GSAP · Lucide React · HTML semântico

## Instalação

```bash
claude skills add https://github.com/barbxsa/essencial-frontend
```

Ou via npm se publicado:

```bash
npx claude skills add essencial-frontend
```

## Uso

Após instalar, a skill dispara automaticamente. Basta pedir ao Claude para construir qualquer UI:

```
Cria uma página de preços para um produto SaaS
```

```
Faz um dashboard com nav lateral e cards de dados
```

```
Quero uma seção hero — acabamento nível Apple
```

O Claude seguirá um processo obrigatório de 6 passos antes de escrever qualquer código: decifrar contexto → escolher tipografia → definir paleta → definir escala de espaçamento → planejar animações → implementar com acessibilidade.

Se você quiser uma estética diferente (ex: "brutalist neon roxo"), o Claude respeita o pedido e mantém apenas os princípios universais (acessibilidade, CSS Variables, fontes não-genéricas, GSAP).

## Filosofia de design

Minimalismo aqui significa **intenção em cada detalhe** — espaçamento calculado, tipografia com personalidade, uma paleta enxuta e uma ou duas micro-animações que fazem a interface parecer viva sem berrar.

O objetivo: código com o acabamento do Apple.com, a clareza estrutural de um site institucional sério, e zero resquício de estética genérica de IA (gradiente roxo, Inter, cada card com sombra exagerada, ícone em cada linha).

### O que é proibido

| Categoria | Banido |
|---|---|
| Fontes | Comic Sans, Arial, Times New Roman, Helvetica padrão, Inter, Roboto, Poppins, Open Sans, Lato, Montserrat |
| Visual | Gradientes roxo-rosa, arco-íris, neumorphism, glassmorphism exagerado |
| Sombras | `box-shadow: 0 20px 60px rgba(0,0,0,0.3)` em cada card |
| Animações | Animações "bounce" em interfaces sérias |
| HTML | `<div onClick>` no lugar de `<button>` |
| Ícones | Mais de 1 ícone por ação; emoji como substituto de ícone |

## CSS Variables base

Todo projeto recebe essa fundação (adapte os valores — não use a mesma paleta toda vez):

```css
:root {
  --bg: oklch(98.5% 0.005 90);
  --fg: oklch(18% 0.02 90);
  --muted: oklch(55% 0.01 90);
  --border: oklch(92% 0.005 90);
  --accent: oklch(55% 0.15 250);

  --font-display: "Fraunces", Georgia, serif;
  --font-body: "Geist", ui-sans-serif, system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, monospace;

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
```

## Referências incluídas

A skill vem com três guias de referência que o Claude consulta na geração:

- **`references/tipografia.md`** — catálogo de fontes aprovadas por categoria com instruções de carregamento
- **`references/animacoes.md`** — 7 receitas de animação GSAP + CSS (entrada de página, scroll reveal, hover refinado, troca de tema, cursor magnético)
- **`references/acessibilidade.md`** — checklist WCAG AA completo com exemplos de código para modais, dropdowns, formulários e navegação

## Dependências

Instale no seu projeto conforme necessário:

```bash
npm i gsap @gsap/react
npm i lucide-react
npm i @fontsource/fraunces @fontsource/geist-sans
```

Opcional:
```bash
npm i @radix-ui/react-dialog @radix-ui/react-dropdown-menu  # primitivos acessíveis
```

## Estrutura de arquivos

```
essencial-frontend/
├── SKILL.md                    # definição da skill (ponto de entrada)
├── references/
│   ├── tipografia.md           # catálogo de fontes
│   ├── animacoes.md            # receitas de animação
│   └── acessibilidade.md       # checklist WCAG AA
└── README.md
```

## Licença

MIT
