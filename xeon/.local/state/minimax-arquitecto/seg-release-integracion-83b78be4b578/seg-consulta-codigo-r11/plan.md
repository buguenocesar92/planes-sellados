# seg-consulta-codigo-r11 — El QR del comprobante pinta con tokens y queda claro en los dos temas

Worktree `/home/cesar/ai-worktrees/seg-consulta-codigo`, base = HEAD actual. Sin push: lo hace el arquitecto.

## Diagnóstico (CI de #403, run 46589891090, job «Tests de la app de terreno»)

- `resources/js/publico/components/denuncia/CodigoDeSeguimiento.tsx:49`: el `<img>` del QR usa `className="rounded-lg bg-white p-2"`.
- `tests/js/contraste-de-la-denuncia.test.js:169-188` prohíbe colores fijos en los componentes de la denuncia, y falla con «CodigoDeSeguimiento.tsx usa colores que no cambian con el tema: bg-white».
- El QR **sí** debe quedar blanco en los dos temas, porque un lector escanea mejor oscuro sobre claro. El repo ya tiene el patrón para eso: `.sp-scope.sp-solo-claro` (`resources/css/publico.css:149-160` y `:186-197`) conserva los tokens claros dentro del tema oscuro; así lo usa `UbicacionMapa`. Con esas clases, `--sp-sup` vale `#ffffff` en los dos temas.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Es reemplazar una clase fija por el token y la isla clara que el repo ya usa. No hay estructura nueva.

## Tarea 1 — QR con `sp-solo-claro` y token

1. En `CodigoDeSeguimiento.tsx`, el `className` del `<img>` del QR pasa a ser exactamente `"sp-scope sp-solo-claro rounded-lg bg-[var(--sp-sup)] p-2"`. No se toca nada más del componente.
2. **No** se agrega `bg-white` a `PERMITIDOS` ni se relaja el test de colores fijos.
3. En `tests/js/contraste-de-la-denuncia.test.js`, junto a «la isla de ubicación del afectado se queda en claro», agregar un `it` con este título: «el QR del comprobante se queda en claro». Debe:
   - leer `CodigoDeSeguimiento.tsx`;
   - asertar con `assert.match` que contiene `sp-scope sp-solo-claro` y `bg-[var(--sp-sup)]`;
   - dar un mensaje que explique que, sin la isla clara, el QR quedaría sobre fondo oscuro.

**Rojo primero:** registrar con `--rojo` el comando de verificación antes del cambio en `CodigoDeSeguimiento.tsx`, con el `it` nuevo ya escrito. Fallan «CodigoDeSeguimiento.tsx no usa colores fijos» y el `it` nuevo.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo-r11 1 [--rojo] 'node --test tests/js/contraste-de-la-denuncia.test.js'`

Commit: `fix(consulta): el QR del comprobante pinta con tokens en una isla clara`.

## Verificación final

- `verificar.sh seg-consulta-codigo-r11 final 'node --test tests/js/contraste-de-la-denuncia.test.js'`
- `verificar.sh seg-consulta-codigo-r11 final '~/bin/carga-segura seg-consulta-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-consulta-codigo-r11 final 'red-team-fuzzer .'`
- `verificar.sh seg-consulta-codigo-r11 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- **Nunca** editar `verificacion.txt` a mano.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.

## Fuera de alcance

`publico.css`, los otros componentes, el backend, el README, push, PR y merge.

## Crítica del plan

Es un arreglo de CI de una línea con su test. Se sella con ARQ_CRITICA_PLAN=0 y revisa Opus.

PLAN_LISTO
