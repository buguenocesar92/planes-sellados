# Plan u5-comentario-atajos-r2 (rehace u5-comentario-atajos): el comentario de atajos.js nombra el comando de prueba real

Worktree `/home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado`, rama `feature/u5-busqueda-teclado`. Anexo del carril
`u5-busqueda-teclado`, que ya está aprobado (Codex, revision-1). Este plan existe porque `minimax-construye.sh`
sale con «nada que construir» cuando la última revisión del slug está APROBADA, y la revisión cruzada de Copilot
pidió un cambio después.

**Por qué r2:** el `verificacion.txt` de `u5-comentario-atajos` quedó con tres `inicio` sin `fin` (líneas 136 a 138, intentos del constructor cortados mientras `carga-segura` esperaba cupo). Por regla, el slug se rehace con uno nuevo sin tocar el archivo viejo. La Tarea 1 ya está hecha en el commit `3fc29798`. El rojo previo al cambio quedó registrado en el slug viejo (`verificacion.txt` líneas 1 a 135, exit=1, contra el árbol de `a147a762`) y aquí no se puede reproducir porque el comentario ya está corregido. La base de revisión es `a147a762`, la misma del slug viejo, para que la revisión vea el commit `3fc29798`.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

**Crítica del plan omitida (`ARQ_CRITICA_PLAN=0`):** no es zona sensible. El cambio es un comentario de un
archivo JavaScript del panel, sin auth, permisos, datos personales, pagos, infra ni migraciones. El riesgo no
justifica una crítica previa.

## Diagnóstico

- `public/js/atajos.js:9` dice: `El intérprete es una función pura para probarla con \`node --test tests/js/\`.`
- La verificación registrada del carril usa `node --test tests/js/atajos.test.cjs`, y ese es el comando que se
  corre. La revisión cruzada de Copilot del 1-dic lo pidió como hallazgo repetido:
  `/home/cesar/.local/state/minimax-arquitecto/hefesto-u5-busqueda-teclado-b1e5dff5353c/u5-busqueda-teclado/copilot-context/.architect-state/revision-3.md`
  («Actualiza el comentario al comando que se ejecuta y pasa. VEREDICTO: CAMBIOS»).
- El test de aceptación ya está commiteado al final de `tests/js/atajos.test.cjs` (caso «la cabecera de atajos.js
  nombra el comando de prueba que de verdad se corre»). Hoy falla: 13 pasan, 1 falla.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es cambiar el texto de un comentario; no hay estructura que
  diseñar.

## Tarea 1 — Corregir el comentario

Archivos:
- Editar SOLO `public/js/atajos.js`, línea 9: `node --test tests/js/` pasa a `node --test tests/js/atajos.test.cjs`
  (dentro de las mismas comillas invertidas). Nada más cambia en ese archivo.

Test de aceptación (ya commiteado; no se modifica):

```js
test('la cabecera de atajos.js nombra el comando de prueba que de verdad se corre', () => {
    const fs = require('node:fs');
    const fuente = fs.readFileSync(path.join(__dirname, '..', '..', 'public', 'js', 'atajos.js'), 'utf8');
    const cabecera = fuente.slice(0, fuente.indexOf('*/'));

    assert.match(cabecera, /`node --test tests\/js\/atajos\.test\.cjs`/);
    assert.doesNotMatch(cabecera, /`node --test tests\/js\/`/);
});
```

Verificación:

```bash
node --test tests/js/atajos.test.cjs
```

Ya hecho en `3fc29798`: registrar solo el verde con
`bash $S/verificar.sh u5-comentario-atajos-r2 1 '~/bin/carga-segura u5r2 -- node --test tests/js/atajos.test.cjs'`.

Commit: `panel(u5): el comentario de atajos.js nombra el comando de prueba que se corre`, con
`git -c core.fsmonitor=false commit --only -- public/js/atajos.js`. Sin atribución a IA.

## Verificación final

Por `verificar.sh u5-comentario-atajos-r2 final '<comando>'`, cada uno por separado:

```bash
~/bin/carga-segura u5r2-fin -- node --test tests/js/atajos.test.cjs
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

La suite de Pest y PHPStan no cambian con un comentario de JS. El arquitecto corre aparte la verificación final
del carril u5-busqueda-teclado con base de datos.

## Prohibiciones (dev-8a)

- Prohibido usar docker o inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros, y leer `.env`.
- Prohibido editar a mano `verificacion.txt`, cualquier `plan.md`, `pest.sh` o cualquier `revision-*.md`.
- El motor de pruebas queda fijo. **No ejecutes `pest.sh`**, en particular con `U5_DB=mariadb`.
- Prohibido subir `CARGA_MAX_*` y usar nice o ionice.
- Prohibido git stash, push, PR, tags o cambiar de rama.

## Fuera de alcance

- Todo lo que no sea la línea 9 de `public/js/atajos.js`: el test de aceptación, el resto del carril
  u5-busqueda-teclado y su plan, `pest.sh`, `php.sh` y cualquier otro archivo.
- Push, PR, merge y tags.

PLAN_LISTO
