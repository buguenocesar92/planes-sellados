# Crítica del plan `deps-laravel-13-46`

El plan es sólido en lo principal. Lo contrasté con el código:

- `composer.json:22` dice `^13.45`.
- Los repos `vcs` con `no-api` están en `composer.json:98-114`.
- `check-composer-audit.sh` devuelve 0, 1 o 2 (`:6`, `:63-67`).
- El paso de CI está en `ci.yml:151-152`.
- `CHANGELOG.md` tiene `### Seguridad` en la línea 26 y la viñeta modelo en las líneas 37-38.
- `.superpowers/` está ignorado (`.gitignore:54`), así que T1.e y la comprobación final de `git status` no ven `checks/` ni `verificacion.txt`.
- El `pre-commit` sale en la línea 36 cuando no hay `.php` en el stage, así que no exige Docker ni `vendor/`.
- El `-m` va antes del `--` en los commits.

Los checks también se sostienen:

- `t1d-control.sh` demuestra que T1.d sabe fallar.
- El `awk` de `t2a-changelog.sh` corta en la siguiente línea que empieza por `##`, lo que acota bien la subsección.

Igual quedan huecos que dejarían al constructor sin una regla clara:

1. **Escáneres de la Tarea final sobre todo el repo, sin regla para hallazgos que ya existían** (plan:148-149). `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` revisan el repo entero, no el diff. El `CLAUDE.md` global dice que se aplican «sobre el diff» y que la salida 1 «se corrige». Si sale 1 por un hallazgo en un archivo fuera de los tres permitidos, el constructor tiene dos instrucciones que chocan: corregirlo y no tocar nada fuera de alcance (plan:40).
   **Corrección:** agregar en «Reglas para el constructor»: «Si `red-team-fuzzer` o `universal-pattern-detector` salen ≠ 0, comparar los archivos de los hallazgos con `git diff --name-only a311244..HEAD`. Si ningún hallazgo cae en `composer.json`, `composer.lock` o `CHANGELOG.md`, no tocar nada y escribir `bloqueo.md` con la salida literal. Si cae en uno de esos tres, también `bloqueo.md`: el constructor no edita para silenciar un escáner.» Mejor aún, si las herramientas lo permiten, que el arquitecto mida las dos sobre la BASE antes de sellar y deje el resultado en el diagnóstico, como hizo con T1.c/T1.d/T1.g.

2. **T1.b no se midió sobre la BASE y no tiene plan B** (plan:91, 104). Se afirma que `composer validate --no-check-publish --no-check-all` da verde, pero no aparece en la lista de mediciones de la línea 57. El riesgo es que salga ≠ 0 por algo ajeno al cambio. Un ejemplo sería la clave `config.policy` (`composer.json:90-94`) con el Composer 2.8.9 local, que es anterior a esa opción. En ese caso el constructor podría «arreglar» `composer.json` fuera de la única línea autorizada.
   **Corrección:** que el arquitecto mida T1.b sobre la BASE y lo anote en la línea 57. Agregar la regla: «Si T1.b sale ≠ 0 y el mensaje no trata del lock desactualizado (`lock file is not up to date`), `bloqueo.md` con la salida literal. Prohibido editar `composer.json` para pasarlo.»

3. **Rojos que salen 2 o con error de red no tienen camino** (plan:65-67). Los rojos se registran con `test $? -eq 1`. Si `check-composer-audit.sh` sale 2 porque Packagist no responde y el JSON es ilegible (`:20`, `:28`), el rojo queda en 1. La única regla aplicable es la de la línea 49, «test contradictorio», y es ambigua para este caso. El constructor podría reintentar en bucle o seguir sin rojo válido.
   **Corrección:** agregar «Si un rojo no da exactamente el código esperado, se reintenta una sola vez, registrado igual. Si persiste, `bloqueo.md` con la salida y no se toca ningún archivo.»

4. **guzzle sube de versión menor sin que el plan lo decida de forma explícita** (plan:84-85, 157). Con el paquete nombrado en la línea de comandos, `--minimal-changes` no se le aplica, y la medición ya muestra `8.6.2 => 8.7.0`. El título y «Fuera de alcance» hablan de «8.6.4+» y de evitar arrastres. Una menor nueva trae funcionalidad nueva al cliente HTTP de Laravel, y T1.g solo atrapa cambios de versión mayor.
   **Corrección:** fijar el alcance con `--with guzzlehttp/guzzle:~8.6.4` en la ejecución 1 (opción de `composer update` de Composer 2.x) para quedar en 8.6.5. Si no, dejar escrito en el diagnóstico y en el cuerpo del commit que 8.7.0 es aceptado a propósito. Con cualquiera de las dos, el revisor no lo marca como deriva.

5. **Matiz en el «espejo del CI»** (plan:96). `ci.yml:152` corre `composer audit --no-dev` sin `--locked`, sobre el `vendor` que se acaba de instalar desde el lock. T1.f usa `--locked`. Para este cambio da lo mismo, pero la etiqueta de espejo no es literal.
   **Corrección:** cambiar el texto a «equivalente al CI: `ci.yml:152` audita lo instalado desde el mismo lock». Así nadie cree que se reprodujo el comando exacto.

CRITICA: OBJECIONES
