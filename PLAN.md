# Plan: mimi tablas — un 2048 con tema pastel 🍬

Proyecto de codemimi. Juego 2048 recreado desde cero con colores pastel.
Nombre elegido por codemimi: **mimi tablas**.
Este archivo es el punto de partida para la sesión de OpenCode en esta carpeta.

## Objetivo de aprendizaje

- Lógica de estado: el tablero es un array 4×4; cada movimiento desliza y fusiona fichas.
- Reglas clave del 2048:
  - Una ficha se fusiona como máximo UNA vez por movimiento (2,2,2,2 → 4,4, no 8).
  - Tras cada movimiento que cambia el tablero aparece un 2 (90%) o un 4 (10%) en una casilla libre.
  - Se pierde cuando el tablero está lleno y no hay fusiones posibles.
  - Al llegar a 2048 se puede seguir jugando (4096, 8192...).
- Puntuación y récord guardados en localStorage (solo en el navegador, sin servidor).
- Animaciones con CSS (deslizar y "pop" al fusionar).
- Variables CSS para el tema: cambiar de piel = tocar un solo sitio.

## Stack (reglas del stack homogéneo)

- Astro (sitio estático, sin backend). Node con fnm, paquetes con npm.
- IMPORTANTE: la CPU (Xeon Ivy Bridge-EP, sin AVX2/BMI2) no soporta el compilador
  nativo de Astro 7. Aplicar `overrides` en package.json fijando
  `@astrojs/compiler-rs` a `0.5.2` (truco ya probado en el repo portfolio).
  Verificar que `npm run dev` y `npm run build` funcionan antes de seguir.
- Despliegue final: Vercel. Después, añadir al portfolio
  (github.com/codemimi-lab/portfolio).

## Tema pastel (piel elegida por codemimi)

Fondo general: lavanda muy claro `#faf5ff`. Tablero: arena suave.
Texto oscuro `#5c5470` sobre fichas claras; texto blanco sobre fichas oscuras (contraste/accesibilidad).

| Ficha | Fondo | Texto |
|-------|---------|-------|
| 2 | rosa empolvado `#f8d7da` | `#5c5470` |
| 4 | melocotón `#ffe5d0` | `#5c5470` |
| 8 | menta `#d4f0db` | `#5c5470` |
| 16 | lila `#e2d9f3` | `#5c5470` |
| 32 | azul cielo `#d6e8f7` | `#5c5470` |
| 64 | lavanda `#cdb4db` | blanco |
| 128+ | tonos más intensos según sube el valor | blanco |

Idea futura (opcional): botón para cambiar de tema (neón arcade, océano, atardecer).

## Pasos sugeridos

1. Inicializar Astro con el override del compilador; comprobar dev y build.
2. Git init + primer commit (firmado SSH, user.name=codemimi, correo noreply de GitHub).
3. Maqueta estática: tablero 4×4 con el tema pastel (HTML + CSS, variables CSS).
4. Lógica del juego en JS: estado, movimientos (flechas/WASD + táctil), fusiones, spawn, fin de partida.
5. Puntuación, récord en localStorage, botón nueva partida.
6. Animaciones CSS y detalles (deshacer un paso, si apetece).
7. Build, desplegar en Vercel, añadir al portfolio.

## Reglas de privacidad y git (no olvidar)

- Solo el nick `codemimi` en repo y web. Nada de datos personales.
- Commits firmados con SSH (~/.ssh/id_ed25519.pub), mensajes en español, pequeños y descriptivos.
- Correo de commit: 361740385+codemimi-lab@users.noreply.github.com
- Sin force-push ni borrar trabajo sin confirmación.

## Referencia para probar el original

- https://2048.name/es/ (clásico, sin anuncios)
- Código abierto original (MIT): https://github.com/gabrielecirulli/2048
  (podemos leerlo para aprender, pero escribimos nuestro propio código)
