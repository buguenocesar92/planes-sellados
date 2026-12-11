# Marca municipal en la consola de operador

Fecha: 2026-09-30. Decisión de César: «Franja + escudo» (no se re-discute).

## Decisión
- Arriba de la barra superior, la franja institucional de 7 colores (5 px).
- En la barra, el escudo oficial + «Municipalidad de Graneros» / «Seguridad Pública»
  en dos líneas, EN LUGAR del nombre genérico de la app (`app.nombre`).
- SIN pie institucional: le quitaría alto a las columnas de la sala.

## Dónde va (estructura real)
- Páginas con `Marco` (Escritorio, Eventos, Mi turno, Reproducción): la franja y la
  marca van dentro del `<header class="consola-barra">`, así el ResizeObserver que
  publica `--consola-alto-barra` ya incluye los 5 px.
- La Sala NO usa `Marco`: es `h-dvh flex-col` con `BarraDeSala`, que no mostraba
  ningún nombre. La franja va como primer hijo de la columna (antes de la barra) y
  la marca como primer elemento de la fila de `BarraDeSala`.
- Un solo componente: `components/ui/MarcaMunicipal.tsx` (`FranjaInstitucional` +
  `MarcaMunicipal`). No se importa nada de `publico/` (bundles separados).

## Costo en alto
- +5 px (la franja). La marca ocupa la misma fila: escudo 28–32 px y dos líneas de
  11–12 px caben en el alto mínimo de 44 px (Marco) / la fila de controles (Sala).
- El `<title>` sigue usando `app.nombre`; solo cambia lo visible en la barra.

## Tokens
Colores de la franja: `--consola-fr1..7` en `consola.css`, copiados de los tokens
oficiales `--mg-*` / `--muni-gob-*` de laravel-muni-ui (`public/vendor/muni-ui/filament.css`)
en el orden oficial: lima, petróleo, oro, naranja, celeste, carmín, gris. Sin hex nuevos.
Son institucionales: iguales en claro, oscuro y modo noche de la sala.

## Accesibilidad
- Franja: decorativa, `aria-hidden="true"`, sin información.
- Escudo: `alt=""` (decorativo), el texto «Municipalidad de Graneros» ya está al lado.
- Texto: hereda `text-barra-txt` (Marco, barra oscura, ~13:1) o `text-texto` (Sala,
  sigue el tema y el modo noche). Se mide por píxel en navegador (pendiente).
- El escudo va sobre un fondo `--marca-papel` para no depender de la barra oscura.
- No es interactivo: sin foco ni área táctil propia. Con `flex-wrap` no fuerza
  scroll horizontal a 320 px.

## Fuera de alcance
Pie institucional, enlace al sitio municipal, cambios en Data classes/tipos.
