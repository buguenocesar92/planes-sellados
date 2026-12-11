# ley-19628 — laravel-muni-ui: la Ley 21.719 entra en vigencia el 15 de octubre de 2027

Base: `origin/develop` = `5e4b711`. Rama `docs/claude-ley-19628-vigencia-20261201`.

## Diagnóstico

La Ley 21.855 (Diario Oficial del 23-nov-2026, BCN idNorma 1230520) sustituyó la fecha del
artículo primero transitorio de la Ley 21.719: entra en vigencia el **15 de octubre de 2027**.
Hasta esa fecha rige la **Ley 19.628**. Orden de César (1-dic): «no sacarlo, sino que ya estamos
preparados para eso, y solo cambiar a la nueva fecha».

Redacción obligatoria: «estamos preparados para la Ley 21.719, que entra en vigencia el 15 de
octubre de 2027». Nunca «ya cumplimos», «cumple con la Ley 21.719» ni decir que la 21.719 rige
hoy. Lo que rige hoy es la Ley 19.628.

Textos de cara al vecino que hoy dicen o implican que la Ley 21.719 ya rige («conforme a la
Ley 21.719», «protegidos bajo la Ley 21.719»):

- `resources/views/components/gob-footer.blade.php:41` — pie institucional de cada subdominio.
- `resources/views/components/auth-shell.blade.php:57` — panel lateral de la pantalla de ingreso.
- `demo/catalogo.html:1590` y `demo/catalogo.html:21809` — copias renderizadas de `gob-footer`.
- `demo/catalogo/ejemplos/checkbox.blade.php:2` y sus copias en `demo/catalogo.html:8999`
  (renderizada) y `demo/catalogo.html:9123` (código resaltado).
- Maquetas: `demo/landing-feria.html:337`, `demo/landing-licencias.html:275`,
  `demo/landing-discapacidad.html:302`, `demo/intranet-hub.html:253`,
  `demo/intranet-control-acceso.html:264`, `demo/templates.html:170`.

No cambian (neutros, no afirman vigencia): los comentarios y PHPDoc que citan la Ley 21.719 como
fundamento de minimización/trazabilidad, `README.md`, `docs/`, los tests y
`demo/login-mfa.html:112` («Tus datos no salen del municipio — Ley 21.719»). Ningún test asserta
los textos que cambian (verificado con `git grep` de «Tratamos tus datos», «protegidos bajo» y
«Conforme a la» en `tests/`).

`demo/catalogo.html` lo genera `demo/catalogo/build.php`; se edita a mano en las cuatro líneas
para que quede idéntico a lo que el build produciría desde los fuentes editados (no se regenera:
el build necesita Alpine y reescribe el archivo entero).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un cambio de texto literal en vistas y maquetas, sin lógica.

## Tarea 1 — Textos de cara al vecino

Cambiar SOLO el texto indicado; el resto de cada línea (etiquetas, clases, estilos, indentación)
queda igual. Controles, lógica y diseño no cambian.

1. `resources/views/components/gob-footer.blade.php:41`, `demo/catalogo.html:1590` y
   `demo/catalogo.html:21809`: el párrafo
   `<p>Tratamos tus datos personales conforme a la <b>Ley 21.719</b>. La información no sale de los sistemas del municipio.</p>`
   pasa a ser exactamente
   `<p>Tratamos tus datos personales conforme a la <b>Ley 19.628</b>. Estamos preparados para la <b>Ley 21.719</b>, que entra en vigencia el 15 de octubre de 2027. La información no sale de los sistemas del municipio.</p>`
2. `resources/views/components/auth-shell.blade.php:57`: el texto
   `Tus datos están protegidos bajo la Ley 21.719 y no salen del municipio.`
   pasa a ser exactamente
   `Tus datos están protegidos bajo la Ley 19.628 y no salen del municipio. Estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.`
3. `demo/catalogo/ejemplos/checkbox.blade.php:2`, `demo/catalogo.html:8999` y
   `demo/catalogo.html:9123`: el texto
   `Conforme a la Ley 21.719. Puedes revocarlo en cualquier momento.`
   pasa a ser exactamente
   `Conforme a la Ley 19.628. Estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Puedes revocarlo en cualquier momento.`
   (en la línea 9123 va entre `&quot;` como hoy).
4. `demo/landing-feria.html:337`: `Tratamos tus datos personales conforme a la <b>Ley 21.719</b>.`
   → `Tratamos tus datos personales conforme a la <b>Ley 19.628</b>. Estamos preparados para la <b>Ley 21.719</b>, que entra en vigencia el 15 de octubre de 2027.`
5. `demo/landing-licencias.html:275`: misma sustitución que el punto 4 (el resto del párrafo,
   «La verificación biométrica…», queda igual).
6. `demo/landing-discapacidad.html:302`:
   `Se tratan conforme a la <b>Ley 21.719</b>, con acceso restringido por rol y sin salir del municipio.`
   → `Se tratan conforme a la <b>Ley 19.628</b>, con acceso restringido por rol y sin salir del municipio. Estamos preparados para la <b>Ley 21.719</b>, que entra en vigencia el 15 de octubre de 2027.`
7. `demo/intranet-hub.html:253`:
   `Todos los sistemas tratan datos conforme a la <b>Ley 21.719</b>.`
   → `Todos los sistemas tratan datos conforme a la <b>Ley 19.628</b> y están preparados para la <b>Ley 21.719</b>, que entra en vigencia el 15 de octubre de 2027.`
8. `demo/intranet-control-acceso.html:264`:
   `Los datos biométricos se tratan conforme a la <b>Ley 21.719</b> y no salen de la red municipal.`
   → `Los datos biométricos se tratan conforme a la <b>Ley 19.628</b> y no salen de la red municipal. Estamos preparados para la <b>Ley 21.719</b>, que entra en vigencia el 15 de octubre de 2027.`
9. `demo/templates.html:170`:
   `atención con datos protegidos bajo la Ley 21.719.`
   → `atención con datos protegidos bajo la Ley 19.628, preparada para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.`

Test de aceptación (comando; rojo hoy, verde al terminar): ninguna afirmación de vigencia actual
de la 21.719 en vistas ni demos, y la fecha nueva presente en cada texto de cara al vecino.

Rojo antes de editar:

```
bash $S/verificar.sh ley-19628 1 --rojo '! grep -rnE "conforme a la (<b>)?Ley 21\.719|Conforme a la Ley 21\.719|protegidos bajo la Ley 21\.719|ya cumplimos|cumple con la Ley 21\.719|21\.719[^.]*ya rige" resources/views demo && grep -q "Estamos preparados para la <b>Ley 21.719</b>, que entra en vigencia el 15 de octubre de 2027" resources/views/components/gob-footer.blade.php && grep -q "Estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027" resources/views/components/auth-shell.blade.php && grep -q "15 de octubre de 2027" demo/catalogo/ejemplos/checkbox.blade.php && test "$(grep -c "15 de octubre de 2027" demo/catalogo.html)" -eq 4 && for f in demo/landing-feria.html demo/landing-licencias.html demo/landing-discapacidad.html demo/intranet-hub.html demo/intranet-control-acceso.html demo/templates.html; do grep -q "15 de octubre de 2027" "$f" || exit 1; done'
```

Verde después (mismo comando sin `--rojo`, salida 0):

```
bash $S/verificar.sh ley-19628 1 '! grep -rnE "conforme a la (<b>)?Ley 21\.719|Conforme a la Ley 21\.719|protegidos bajo la Ley 21\.719|ya cumplimos|cumple con la Ley 21\.719|21\.719[^.]*ya rige" resources/views demo && grep -q "Estamos preparados para la <b>Ley 21.719</b>, que entra en vigencia el 15 de octubre de 2027" resources/views/components/gob-footer.blade.php && grep -q "Estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027" resources/views/components/auth-shell.blade.php && grep -q "15 de octubre de 2027" demo/catalogo/ejemplos/checkbox.blade.php && test "$(grep -c "15 de octubre de 2027" demo/catalogo.html)" -eq 4 && for f in demo/landing-feria.html demo/landing-licencias.html demo/landing-discapacidad.html demo/intranet-hub.html demo/intranet-control-acceso.html demo/templates.html; do grep -q "15 de octubre de 2027" "$f" || exit 1; done'
```

Criterios de aceptación: el comando verde sale 0; `git diff --stat` muestra solo los 11 archivos
listados; en cada línea cambiada lo único distinto es el texto indicado.

Commit: `git commit --only -- <los 11 archivos>` con mensaje en español, p. ej.
«Textos de privacidad: la Ley 21.719 entra en vigencia el 15 de octubre de 2027», sin
atribución a IA.

## Tarea 2 — CHANGELOG

En `CHANGELOG.md`, bajo `## [Sin publicar]` (línea 13), agregar:

```
### Cambiado

- **Textos de privacidad con la fecha nueva de la Ley 21.719.** La Ley 21.855 la hizo entrar en
  vigencia el 15 de octubre de 2027; hasta entonces rige la Ley 19.628. El pie `gob-footer`, el
  panel lateral de `auth-shell`, el ejemplo de `checkbox`, el catálogo y las maquetas de `demo/`
  ya no dicen que la 21.719 rige hoy: dicen que se tratan los datos conforme a la Ley 19.628 y que
  estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Solo
  texto: nada que configurar. Un sistema que publicó esas vistas (`vendor:publish`) tiene que
  volver a publicarlas para ver el texto nuevo.
```

Verificación:

```
bash $S/verificar.sh ley-19628 2 'sed -n "/^## \[Sin publicar\]/,/^## \[0/p" CHANGELOG.md | grep -q "15 de octubre de 2027"'
```

Commit: `git commit --only -- CHANGELOG.md`.

## Final

Instalar dependencias en el worktree (no tiene `vendor/`) y correr todo con `carga-segura`
(un trabajo a la vez):

```
bash $S/verificar.sh ley-19628 final '/home/cesar/bin/carga-segura muniui-ley-composer -- composer install --no-interaction --no-progress'
bash $S/verificar.sh ley-19628 final '/home/cesar/bin/carga-segura muniui-ley-pest -- ./vendor/bin/pest'
bash $S/verificar.sh ley-19628 final '/home/cesar/bin/carga-segura muniui-ley-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh ley-19628 final 'red-team-fuzzer --base 5e4b711 .'
bash $S/verificar.sh ley-19628 final 'universal-pattern-detector --with-semgrep --base 5e4b711 .'
```

Si la suite tiene un rojo que también falla en `5e4b711` sin estos cambios, registrarlo con la
evidencia en `verificacion.txt` (corriendo el mismo test sobre la base) y no tocar código para
arreglarlo.

## Fuera de alcance

- No tocar `~/.claude`, el arnés, `verificar.sh`, `CARGA_MAX_*` ni ningún `.env` (no leerlo).
- Sin push, PR ni merge.
- No cambiar controles, lógica, diseño, comentarios/PHPDoc neutros, `README.md`, `docs/` ni
  `docs/superpowers/`.
- No regenerar `demo/catalogo.html` con `build.php`.
- No tocar el worktree `laravel-muni-ui-foco-primario` ni otros worktrees.

PLAN_LISTO
