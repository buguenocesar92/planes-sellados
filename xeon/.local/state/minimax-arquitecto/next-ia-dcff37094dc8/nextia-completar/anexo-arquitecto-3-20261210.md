# Anexo 3 del arquitecto (10-dic) — Tarea 1, halos del hero

Medido por el constructor: sin el `blur-[120px]`/`blur-[130px]` de los dos halos parallax de `Hero.astro:29` y `:35`,
`[2c]` pasa (mediana 136 ms; 41 PASS, 0 FAIL).

**Decisión: se permite tocar `astro-front/src/components/Hero.astro` líneas de los dos halos (29 y 35), y solo eso.**
- Mismo arreglo que en FondoAurora: quitar las clases `blur-[…]`/`filter` de los halos y suavizar con paradas del
  `radial-gradient` usando tokens con `color-mix`. Nada de `filter` animado ni durante el scroll.
- `tests/fondoAurora.test.ts` (o un `tests/heroHalos.test.ts` hermano) amplía la comprobación a esos dos halos: rojo antes,
  verde después.
- Si el test 8 de la Tarea 2 lee colores/alfas de esos halos, ajusta sus valores esperados a los nuevos **solo si el contraste
  resultante sigue ≥ 4,5:1**; si baja, para y reporta.
- A (FondoAurora) y estos halos salen en el mismo commit de la Tarea 1.
- `[5e]` intermitente: si vuelve a fallar en la verificación, investiga la causa (scroll suave + cabecera fija) y repórtala;
  no relajes la comprobación.
