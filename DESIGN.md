---
name: "Rougger Xavier — Índice aberto"
description: "Grafite e cobre sobre cinza claro; a foto do projeto é o que abre."
colors:
  paper: "#e6e7e8"
  poster: "#d5d7d9"
  ink: "#1a1c1f"
  ink-soft: "#4d5157"
  line: "#1a1c1f59"
  band: "#30363c"
  on-band: "#eff0f1"
  close: "#5c2f1f"
  on-close: "#f3ebe6"
  poster-close: "#714332"
  mark: "#8c4427"
  mark-dark: "#e3b294"
  button: "#8c4427"
  on-button: "#ffffff"
typography:
  family: "Inter Tight"
  display: { fontSize: "clamp(46px,8.8vw,144px)", fontWeight: 700, lineHeight: ".94", letterSpacing: "-.04em" }
  row: { fontSize: "clamp(34px,6.2vw,96px)", fontWeight: 500, letterSpacing: "-.04em" }
  body: { fontSize: "17px", fontWeight: 400, lineHeight: 1.5 }
---

# DESIGN.md

Referência declarada: jozue.fr. Fundo cinza claro, grotesca pesada e apertada, um cartaz de `://` atrás dos títulos no lugar da assinatura.

## Cor

- Dois escuros de matiz diferente, sobre um cinza claro: grafite (`band`) na faixa dos trabalhos e na abertura, cobre escuro (`close`) no contato. É a dupla que dá ritmo, sem cor viva.
- Cobre médio (`mark`, `button`) só no que se clica, no foco e no `://` da marca.
- `poster` e `poster-close` são o `://` gigante, um tom acima do fundo onde ele está.
- Todas as cores ficam no `@theme` de `src/index.css`. A cor do navegador e o fundo antes do carregamento ficam em `index.html` e acompanham `paper`.
- Cada projeto tem `tone` em `src/data/projects.ts`, usado no painel e no bloco da captura. É um tom fechado: a cor do projeto com metade da força, para não destoar do grafite e do cobre (OKLCH, luz até .37 e croma até .055). Precisa de 4.5:1 com branco.
- Marca: letras em `currentColor`, `://` em `--mark-accent`: `mark` sobre `paper`, `mark-dark` sobre os escuros.

## Índice

Linhas sempre fechadas. O cursor ou o foco abre a faixa a partir da linha central, 12% além da linha em cima e embaixo, sem empurrar as vizinhas; em toque não há estado aberto, o toque já abre o projeto. O `crop` de cada projeto escolhe uma área da captura sem texto, para não brigar com o nome. Capturas só de interface usam `tint`.

## Motion

Um momento autoral: a foto que abre. GSAP, `power4.inOut` em 0.62s, alinhada ao pixel com a linha (`alignToRow`). Depois, a página desce e o painel entra acima da foto, com `expo.out`. Painel e foto fazem parte do fluxo e rolam juntos. No desktop, as camadas com `data-depth` derivam contra o cursor (`src/lib/cursorDepth.ts`) e o nome da linha se inclina para ele. Com `prefers-reduced-motion`, tudo aparece sem movimento e o clique só navega.

## Regras

Sem kicker, sem numeração de seção, sem cards, sem texto em mono. Divisórias pontilhadas de 1px.
