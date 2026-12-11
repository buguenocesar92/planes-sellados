## Crítica del plan `calidad-sin-herencia-muni-r4`

No encontré objeciones que bloqueen el plan. Esto es lo que comprobé contra el código real:

- **El orden de la lista de archivos en la Tarea 0 ya está corregido.** r3 se detuvo porque `sort` ordenaba según el idioma del sistema (`calidad-sin-herencia-muni-r3/bloqueo.md:7-11`). Con `LC_ALL=C` el orden por bytes deja `.claude/skills/blade…`, luego `.claude/skills/inertia…`, luego `CHANGELOG.md` y al final `tests/…`. Es justo la cadena que el plan espera en `plan.md:64`.
- **Las referencias a `claude-arquitecto.sh` son correctas:**
  - `:732` escribe `base.txt` con HEAD.
  - `:733-736` borra `revision-*.md` y `revisado-head.txt`.
  - `:1138` lee la base de `$STATE/base.txt`.

  Por eso el `printf` de la base entre `sellar` y la construcción hace falta, y la primera comprobación de la Tarea 0 sí lo verifica. Hoy `base.txt` no existe, lo cual es esperable porque todavía no se ha sellado.
- **Las líneas del test que cita la Tarea 1 coinciden con el archivo:**
  - La comuna en base64 está en `:18-34`.
  - El patrón con la comuna en la alternativa está en `:28` y el de imagen con `escudo` en `:33`.
  - El primer caso está en `:71-83`.
  - El segundo caso está en `:85-111`, con `toHaveCount(5)` en `:108` y `not->toContain('limpio.css')` en `:110`.

  El argumento de 4 o 6 hallazgos se sostiene: el segundo caso no da verde por casualidad.
- **La copia de aceptación existe** en `.superpowers/minimax/calidad-sin-herencia-muni-r4/aceptacion/` y su cabecera es igual a la del test. El hash completo lo comprobará el `diff -q` de la Tarea final.
- **La comprobación de árbol limpio antes del push (Publicación, paso 1) no se rompe con la evidencia.** `.superpowers/` está ignorado en git (`.gitignore:54`), así que `verificacion.txt` y `bloqueo.md` no ensucian `git status --porcelain --untracked-files=no`.
- **Los riesgos de publicación están cubiertos:**
  - Se vuelve a comprobar `origin/develop` antes del push.
  - Se exige que lo publicado sea lo revisado (`revisado-head.txt`).
  - El merge lleva `--match-head-commit`.
  - Se prohíbe `--admin`.
  - El informe y el aviso salen solo si el merge salió 0.
- **Seguridad:** no se cambia código y no se tocan secretos ni datos de personas. El nombre de la comuna no aparece en claro en el test ni en el plan.

**Detalle menor, sin efecto en la ejecución:** el texto todavía dice «r3» en `plan.md:7` («Base de revisión de r3») y en `plan.md:26` («en este slug r3»). Todos los comandos usan `r4`, así que no confunde al implementador. Si se vuelve a sellar por otro motivo, conviene cambiar ambos a «r4».

CRITICA: SIN_OBJECIONES
