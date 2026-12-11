# Bloqueo: la copia literal de los tests de aceptación choca con Pint

## Qué pasa

Dos criterios del plan no se pueden cumplir a la vez para los archivos
`tests/Feature/HeadlessApiEscrituraInvalidaTest.php` y
`tests/Feature/HeadlessTokenRechazosTest.php`:

1. **Regla del constructor (obligatoria):** los tests de aceptación se copian
   **literales** a `tests/Feature/` «sin cambiar una línea» y «la revisión los
   compara con `diff`». La verificación final, punto 1, es exactamente
   `diff -q aceptacion/<archivo>.php tests/Feature/<archivo>.php` con salida 0.
2. **Verificación final, punto 4:** `./vendor/bin/pint --test` sobre los archivos
   tocados, con salida 0.

Los dos archivos de aceptación usan el FQCN en el tipo de retorno:

```php
function escribirPorApi(string $metodo, string $ruta, array $datos): Illuminate\Testing\TestResponse
```

y el fixer `fully_qualified_strict_types` de Pint lo reescribe (agrega el
`use Illuminate\Testing\TestResponse;` y acorta el tipo). Evidencia:

```
$ ./vendor/bin/pint --test <copia literal>
{"tool":"pint","result":"fail","files":[{"path":"...","fixers":["fully_qualified_strict_types"]}]}
EXIT=1
```

O sea: la copia literal **no** pasa `pint --test`. Y al revés: si se deja que
Pint la reformatee, el `diff` de la verificación final falla.

## Por qué no es cosa del constructor

- `.githooks/pre-commit:43` corre Pint sobre lo staged y **re-agrega los cambios
  al commit** (`pre-commit: Pint aplicó cambios de formato y se incluyeron en el
  commit`). El hook mismo documenta `git commit --no-verify` para saltárselo
  puntualmente, y el plan prohíbe tocar `.githooks`.
- `.github/workflows/ci.yml:154` corre `./vendor/bin/pint --test` sobre el
  proyecto entero. El plan prohíbe tocar `.github/`.
- No hay `pint.json` en el repo (ni en `presets/`): aplica el preset por
  defecto de Pint 1.30.5, que incluye `fully_qualified_strict_types`.
- `tests/` viaja a los proyectos generados (lo único que se excluye es
  `tests/Generador`, `generador/Operaciones/Exclusiones.php:100`), y esos
  proyectos tienen su propio job de Pint: el conflicto se propaga a todo
  sistema que nazca del scaffold.

## Qué se hizo mientras tanto

- Las copias en `tests/Feature/` quedan **literales** (las cinco verificadas con
  `diff -q`, salida 0): manda la regla explícita del constructor y la revisión
  compara con `diff`.
- Los dos commits que llevan esas copias (`seguridad: una escritura invalida de
  la API headless responde 422, no 500` y `pruebas: los caminos de error de los
  tokens de la API headless`) van con `--no-verify`, y lo dejan escrito en el
  mensaje del commit. El resto de las comprobaciones del hook se corrieron
  aparte: gitleaks sobre lo staged (`no leaks found`) y PHPStan nivel 8 sin
  baseline (`[OK] No errors`).
- `pint --test` pasa en todos los archivos de `app/` tocados y en los otros
  tres tests de aceptación. Los dos que fallan son exactamente los dos de
  arriba, y fallan solo por el fixer cosmético.

## Qué decide el arquitecto

Tres salidas, todas de una línea:

1. **Pegar los dos archivos de aceptación ya limpios de Pint** (con el `use` y
   el tipo corto). Es la recomendada: deja la copia literal intacta, `pint --test`
   en verde y el CI de este repo y el de todos los sistemas generados en verde.
2. Excluir esos dos archivos de Pint (un `pint.json` con `exclude`), lo que
   además deja el conflicto vivo en los sistemas generados.
3. Relajar la regla de copia literal y dejar que el hook reformatee, aceptando
   que el `diff` de la verificación final falle.

Mientras tanto, la rama queda con el CI en rojo solo por el paso de Pint: el
código de `app/` y los tests pasan.
