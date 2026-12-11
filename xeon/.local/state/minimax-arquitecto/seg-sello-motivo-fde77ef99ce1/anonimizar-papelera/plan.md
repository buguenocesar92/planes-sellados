# Plan: Persona::anonimizar incluye los incidentes en la papelera (Ley 21.719)

Rama bugfix/claude-anonimizar-incluye-papelera-20261127 desde origin/develop bec55033. Worktree
/home/cesar/ai-worktrees/seg-anonimizar-papelera. Los tests de aceptación YA están commiteados (f4c54279) y NO se
modifican.

REGLAS DE MEMORIA (obligatorias): todo Pest/PHPStan SOLO bajo flock y SOLO los tests del área:
`PEST='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-anonimizar-papelera'`
(seg-test.sh levanta MariaDB y Redis propios de este worktree). PHPStan/pint en docker y bajo el mismo flock:
`flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-anonimizar-papelera:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G app/Models/Persona.php`
(pint: `./vendor/bin/pint --test app/Models/Persona.php` en lugar de phpstan).
Sin `pkill -f`, sin push, sin gh, sin atribución a IA en commits (mensajes en español, sin Co-Authored-By). Commit por
tarea con `git commit --only -- <rutas>`. No tocar phpunit.xml. vendor/ está sin seguimiento y NO se commitea. El aviso
de phpdotenv «Failed to open stream» que imprime Pest es del entorno (el worktree no tiene archivo de entorno) y no es
un fallo: Pest sale 0 igual.

## Diagnóstico
1. app/Models/Persona.php:233 — el candado `$this->incidentes()->abiertos()->exists()` ignora los incidentes en la
   papelera (Incidente usa SoftDeletes, app/Models/Incidente.php:87). Un incidente ABIERTO en la papelera se puede
   restaurar (app/Services/Incidentes/PapeleraDeIncidentes.php:55) y volver a necesitar al denunciante.
2. app/Models/Persona.php:239 — `$this->incidentes()->update([...])` aplica el scope global de SoftDeletes: los
   incidentes en la papelera conservan reportado_por, reportante_telefono, reportante_correo (+ índice),
   reportante_rut_norm (+ índice), persona_id, ip_hash y calle_id. Reproducido por
   tests/Feature/PersonaTitularDeDatosTest.php («anonimizar también limpia los incidentes ... papelera» y «se niega a
   anonimizar ... abierto en la papelera»): hoy fallan los dos.
3. app/Console/Commands/AnonimizarDenunciantes.php:89,138,159,176 — las cuatro consultas YA usan
   `Incidente::withTrashed()`: el comando no tiene el hueco. Los dos tests nuevos de
   tests/Feature/AnonimizarDenunciantesTest.php (papelera fuera de plazo / dentro de plazo) pasan hoy y quedan como
   candado de regresión. El comando NO se modifica.
4. `direccion` no se toca en ninguno de los dos caminos: es una decisión abierta de César y Jurídica. Los tests lo fijan.

## Patrones de diseño (Refactoring Guru)
- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa de dos líneas (añadir `withTrashed()` al candado y al update), sin variación de comportamiento ni acoplamiento que lo justifique.

## Tarea 1: Persona::anonimizar con withTrashed en el candado y en el update
Archivo: app/Models/Persona.php, método `anonimizar()` (líneas 220-253). Cambios EXACTOS:
- Línea 233: `if ($this->incidentes()->abiertos()->exists()) {` → `if ($this->incidentes()->withTrashed()->abiertos()->exists()) {`
  con un comentario `//` encima (líneas ≤ 120 columnas): «withTrashed: un incidente en la papelera sigue siendo dato
  personal (Ley 21.719) y se puede restaurar; uno abierto ahí también frena.» El mensaje de la excepción queda IGUAL.
- Línea 239: `$this->incidentes()->update([` → `$this->incidentes()->withTrashed()->update([`. El arreglo de columnas
  queda IDÉNTICO (no añadir `direccion`, no quitar nada). `update()` del builder no toca `deleted_at`: el incidente
  sigue en la papelera.
- Docblock del método: añadir al final una frase: «Incluye los incidentes en la papelera: siguen guardando quién avisó
  y se pueden restaurar, así que cuentan igual para el candado y para la limpieza. `direccion` no se toca (decisión
  pendiente).»
- NO tocar `purgarDatosSensibles()` ni ningún otro método ni archivo de app/.
Verificación (cada una con `bash $S/verificar.sh anonimizar-papelera 1 '<comando>'`):
- `$PEST tests/Feature/PersonaTitularDeDatosTest.php tests/Feature/AnonimizarDenunciantesTest.php` → todos verdes
  (los 2 que hoy fallan pasan; los demás siguen verdes).
- `$PEST tests/Feature/Busqueda/IndiceDeRutTest.php tests/Feature/Vecino/IndiceDeCorreoTest.php` → verdes.
- PHPStan sobre app/Models/Persona.php → `[OK] No errors`.
- Pint `--test` sobre app/Models/Persona.php → sin diferencias.
Commit: `Persona::anonimizar también limpia los incidentes en la papelera` (cuerpo con el porqué: Ley 21.719, el
candado ahora ve los abiertos en la papelera porque se pueden restaurar).

## Tarea 2: CHANGELOG
Archivo: CHANGELOG.md, sección `## [Sin publicar]` → `### Corregido` (línea 207): añadir como PRIMER ítem, con el
estilo de los vecinos (líneas ≤ 120 columnas, sangría de dos espacios):
```
- **Anonimizar a una persona ya no deja sus datos en los incidentes de la papelera** (Ley 21.719).
  `Persona::anonimizar()` sólo limpiaba los incidentes vivos: los que estaban en la papelera conservaban nombre,
  teléfono, correo, RUT, `ip_hash` y calle de quien avisó. Ahora los limpia igual, sin sacarlos de la papelera, y un
  incidente abierto en la papelera también impide anonimizar (se puede restaurar y volver a necesitar al
  denunciante). `incidentes:anonimizar-denunciantes` ya incluía la papelera; queda un candado de regresión.
  `direccion` no se toca (decisión pendiente). Candados: `tests/Feature/PersonaTitularDeDatosTest.php` y
  `tests/Feature/AnonimizarDenunciantesTest.php`.
  **Al desplegar:** nada.
```
Verificación: `bash $S/verificar.sh anonimizar-papelera 2 '$PEST tests/Feature/DocumentacionAlDiaTest.php'` → verde.
Commit: `Registra en el CHANGELOG que anonimizar incluye la papelera`.

## Final
Con `bash $S/verificar.sh anonimizar-papelera final '<comando>'`: `red-team-fuzzer .` y
`universal-pattern-detector --with-semgrep .`, y otra vez el Pest de la Tarea 1. `git status --short` sin cambios
rastreados pendientes (vendor/ está ignorado).

## Fuera de alcance
- `direccion` (decisión abierta de César y Jurídica).
- AnonimizarDenunciantes.php (ya incluye la papelera) y `purgarDatosSensibles()`.
- Borrar los códigos de consulta en `Persona::anonimizar()` (el comando sí los borra; hallazgo aparte para César).
- Envolver `anonimizar()` en transacción; cualquier otro archivo de app/; los tests de aceptación; phpunit.xml;
  CHANGELOG fuera del ítem indicado; push, PR, gh; la suite completa.

PLAN_LISTO
