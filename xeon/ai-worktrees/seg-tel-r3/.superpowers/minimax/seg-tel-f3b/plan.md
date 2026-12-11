# seg-tel-f3b — ajustes de diseño de la llamada del 1511 en la Sala (decisión de César, 30-nov noche)

Worktree `/home/cesar/ai-worktrees/seg-telefonia`, rama `feature/telefonia-1511`, base = HEAD actual (F3 aprobado @1db77931). Sin push: lo hace el arquitecto. Galería de la parada: https://claude.ai/artifact/96ijKNwGe8Nn4etMBqb79c. César aceptó los 4 ajustes propuestos (vía dev-ec) y eligió el mismo rojo de «Registrar incidente» para el botón de la llamada.

## Diagnóstico

- **`resources/js/consola/pages/Sala.tsx:415-425`:** `BarraLlamadaEntrante` y la sección «Llamadas del 1511» se dibujan **antes** de `<BarraDeSala>` (`:426`). En escritorio quedan encima del encabezado; en móvil, el encabezado queda debajo de toda la lista.
- **`resources/js/consola/components/sala/BarraLlamadaEntrante.tsx:46`:** la llamada que suena solo se distingue por `border-b border-peligro`; no tiene icono ni texto de estado.
- **`TarjetaLlamada1511.tsx:4` y `:64-67`:** botón «Pedir ubicación» deshabilitado, con el aviso «Próximamente…» repetido en cada tarjeta.
- **`Sala.tsx:420`:** la lista renderiza todas las `llamadas`, incluida la que está timbrando, así que esa llamada aparece dos veces (barra + tarjeta «Timbrando»).
- **El rojo de «Registrar incidente»:** está en `BarraDeSala.tsx`, en el botón con nombre accesible «Registrar incidente». El botón de la barra de llamada usa hoy el color de la sala.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: son cambios de maquetación y presentación sobre componentes existentes.

## Tarea 1 — Ubicación: barra fija bajo el encabezado y tarjetas como columna del tablero

1. **Tests primero (Vitest + Testing Library, junto a los existentes de `components/sala`):**
   - **(u1)** En el DOM de la Sala, `BarraLlamadaEntrante` va **después** de `BarraDeSala`: el encabezado (región con el nombre de la Sala) precede a `[data-llamada-entrante]` en el orden del documento.
   - **(u2)** La barra que suena es `sticky` en la parte superior del área de contenido, bajo el encabezado. Comprobar con la clase utilitaria elegida, por ejemplo `sticky top-0` dentro del contenedor desplazable. No debe tapar el foco: el contenedor desplazable recibe `scroll-padding-top` igual a la altura de la barra (WCAG 2.4.11).
   - **(u3)** La sección «Llamadas del 1511» se renderiza dentro del tablero como una columna más (`Tablero` en `Sala.tsx:530`, o junto a sus columnas con el mismo estilo de encabezado de columna, «LLAMADAS DEL 1511 n»). Ya no queda sobre el encabezado.
2. Implementar con el menor cambio: mover los dos bloques en `Sala.tsx` y pasar las llamadas al tablero por props. **No** cambiar la lógica de `useLlamadas1511` ni el Echo compartido.
3. **Móvil (390 px):** el encabezado de la Sala queda arriba, la barra sonando justo debajo y la columna de llamadas apilada como las otras columnas.

## Tarea 2 — «Sonando» con icono y texto, sin depender del color

1. **Tests (`BarraLlamadaEntrante`):**
   - **(s1)** Cuando timbra, la barra muestra un icono de teléfono (SVG con `aria-hidden="true"`, del set de iconos que ya usa la consola: buscarlo con `grep -rn "Icono" resources/js/consola/components | head`) y el texto visible «Sonando».
   - **(s2)** La franja tiene fondo de peligro suave en claro y en oscuro, usando tokens existentes (`bg-peligro/10` o el token equivalente que ya exista, no un hex nuevo), y el texto cumple 4,5:1 sobre ese fondo.
   - **(s3)** La región viva sigue anunciando una sola vez: los tests existentes de anuncio deben seguir en verde.
   - **(s4)** Con `prefers-reduced-motion: reduce` no hay animación. Si agregas un pulso, va solo bajo `motion-safe:`.
2. **Botón «Registrar desde esta llamada»:** usar **exactamente** las mismas clases de color del botón «Registrar incidente» de `BarraDeSala.tsx`. Extraer las clases a una constante compartida en un módulo pequeño (por ejemplo `components/sala/estiloRegistrar.ts`) que importen los dos componentes; no copiarlas.
   - Test **(s5):** los dos botones comparten la constante, es decir, el `className` contiene la misma cadena.

## Tarea 3 — Quitar «Pedir ubicación» y mostrar la tarjeta recién al contestar

1. **Tests:**
   - **(t1)** `TarjetaLlamada1511` ya no renderiza «Pedir ubicación» ni «Próximamente». Actualizar el comentario de cabecera (`:4`): «Pedir ubicación» vuelve con la spec C.
   - **(t2)** Con una llamada en estado `timbrando` y otra `contestada`, la columna de llamadas muestra **solo** la contestada (y las finalizadas o no contestadas recientes, como hoy). La que timbra vive solo en la barra.
   - **(t3)** Cuando la llamada pasa de timbrando a contestada (evento en vivo), aparece en la columna, sin recargar.
2. Ajustar el e2e o los tests de F3 que esperaban la tarjeta «Timbrando» o «Pedir ubicación», sin bajar lo que prueban.

Verificación de las Tareas 1 a 3 (cada una con su número; el rojo se registra con `--rojo` antes de implementar):
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f3b <N> [--rojo] '~/bin/carga-segura seg-tel3b-vitest -- npx vitest run resources/js/consola/components/sala resources/js/consola/pages'`
- `verificar.sh seg-tel-f3b <N> '~/bin/carga-segura seg-tel3b-tsc -- npx tsc --noEmit'`

Commits:
- `feat(sala): la llamada del 1511 va bajo el encabezado y sus tarjetas son una columna del tablero`
- `feat(sala): la llamada que suena dice «Sonando» con icono, y su botón usa el rojo de «Registrar incidente»`
- `feat(sala): sin «Pedir ubicación» hasta la spec C; la tarjeta aparece al contestar`

## Tarea 4 — Docs

`CHANGELOG.md`: una entrada bajo la de F3 con los cuatro ajustes y la decisión de César del 30-nov.

Verificación: `verificar.sh seg-tel-f3b 4 '~/bin/carga-segura seg-tel3b-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/DocumentacionAlDiaTest.php tests/Feature/Telefonia'`

## Verificación final

- `verificar.sh seg-tel-f3b final '<vitest de arriba>'`
- `verificar.sh seg-tel-f3b final '<tsc de arriba>'`
- `verificar.sh seg-tel-f3b final '<Pest de la Tarea 4>'`
- `verificar.sh seg-tel-f3b final '~/bin/carga-segura seg-tel3b-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-tel-f3b final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

**Reglas:**
- No subir `CARGA_MAX_TRABAJOS`.
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- **Nunca** editar `verificacion.txt` a mano: si un comando del plan está mal, anotarlo en `reporte.md` y usar el equivalente con `verificar.sh`.
- No tocar el entorno local `seg-f3env` ni los contenedores de Asterisk.

## Fuera de alcance

El panel de transcripción (F5b), «Pedir ubicación» (spec C), la lógica de `useLlamadas1511` y del Echo, el backend, push, PR y merge.

## Crítica del plan

Ajustes de presentación ya decididos por César; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
