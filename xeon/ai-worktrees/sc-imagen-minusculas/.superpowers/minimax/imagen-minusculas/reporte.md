# Reporte: la imagen del despliegue va en minúsculas

## Qué se hizo

`.github/workflows/desplegar.yml` armaba el nombre de la imagen con
`ghcr.io/${{ github.repository }}` en el `env:` global y en el `env:` del paso
«Desplegar y verificar». Cuando el dueño del repositorio trae mayúsculas,
buildx rechaza el nombre (`repository name must be lowercase`) y el despliegue
de main muere en «Construir la imagen».

Ahora `IMAGEN` se calcula en minúsculas con un paso propio que escribe en
`$GITHUB_ENV`, en los dos jobs que la usan (`construir` y `desplegar`):

```yaml
      - name: Nombre de la imagen en minúsculas
        shell: bash
        run: echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"
```

El paso va PRIMERO en cada job, sin `if:` y sin `working-directory`, para que
`IMAGEN` exista antes de su primer uso. Se quitó `IMAGEN` de los dos `env:`
que la declaraban: un `env:` de job o de paso tapa lo escrito en
`GITHUB_ENV`, y con él declarado el arreglo no habría tenido efecto.

La variable se toma de `GITHUB_REPOSITORY` (entorno del runner) y no de una
expresión `${{ }}` interpolada en el `run:`: es la forma segura de meter un
valor en un script, y `GITHUB_REPOSITORY` solo puede contener letras, números
y guiones.

## Test nuevo

`tests/Unit/ImagenEnMinusculasTest.php` (4 tests):

- que ningún `env:` del archivo arme la imagen con `github.repository` tal cual;
- que ningún `env:` global, de job ni de paso declare `IMAGEN`;
- que `construir` y `desplegar` fijen `IMAGEN` en minúsculas en el paso 0,
  sin `if:`, con `shell: bash`, escribiendo en `$GITHUB_ENV`, y antes de
  cualquier uso.

El rojo del TDD falló los 4 casos (ver `verificacion.txt`, bloque `rojo=1`).

## Tests existentes ajustados (y por qué)

Dos tests estaban atados a la POSICIÓN de un paso, y el paso nuevo se les
adelanta. No se quitó ni se debilitó ninguna aserción: se exigió lo mismo,
con el paso nuevo delante.

| Archivo | Antes | Ahora | Por qué |
|---|---|---|---|
| `tests/Feature/DespliegueEsperaAlCiTest.php:90` | `->and($pasos->search($verificacion))->toBe(0)` | `->toBe(1)` **y** `->and($pasos->get(0)['name'] ?? null)->toBe('Nombre de la imagen en minúsculas')` | Exigía que «Exigir CI verde para este commit» fuera el primer paso del job `construir`: nada construye ni publica antes de ese control. Sigue siendo el primer paso que HACE algo; el que está delante solo calcula el nombre de la imagen. La aserción se Fortalece: ahora fija las DOS posiciones. |
| `tests/Feature/WorkflowDeDespliegueTest.php:91,110` | `$yaml['jobs']['desplegar']['steps'][0]['run']` y `['steps'][0]['env']` | el paso se busca por NOMBRE (`firstWhere('name', 'Desplegar y verificar')`) | El paso del deploy era el índice 0 del job `desplegar`; ahora el índice 0 es el que calcula el nombre. Se sigue mirando EXACTAMENTE el mismo script y el mismo `env:` (el de la compuerta `APLICAR_MIGRACIONES`), solo que por nombre y no por posición. |

## Verificaciones

Todo queda en `verificacion.txt` con su código de salida real.

- Test nuevo en rojo (4 fallos) y en verde (4 pasan).
- La lista de tests que leen workflows del plan: **80 pasan, 0 fallos, 0 omitidos**.
- `tests/Unit` completo: **189 pasan, 0 fallos, 0 omitidos**.
- Pint: `pint --test` en verde.
- actionlint sin hallazgos nuevos respecto de `origin/develop`.
- `red-team-fuzzer --base origin/develop .`: 0 alto, 0 medio.
- `universal-pattern-detector --with-semgrep --base origin/develop .`: 0 alto, 0 medio, 0 bajo.

## Commit

```
$ git log --oneline origin/develop..HEAD
1a959ed fix(cd): la imagen del despliegue se nombra en minúsculas
```

`origin/develop` es la base de la rama: el cambio es un commit.

## Notas del entorno (no son parte del cambio)

1. **`actionlint` se cuelga con su integración de shellcheck.** En este equipo
   `actionlint` queda esperando el EOF de la tubería de shellcheck —que él
   mismo mantiene abierta—, y el proceso no termina nunca: se comprobó con
   1.7.7 y con 1.7.12, y el proceso colgado se queda con los dos extremos de
   esa tubería abiertos y sin hijos. `shellcheck` por su lado es estable
   (30/30 sin cuelgues). Por eso el auxiliar
   `.superpowers/minimax/imagen-minusculas/actionlint-sin-nuevos.sh` ahora
   corre `actionlint` SIN esa integración (`-shellcheck=`) y comprueba la parte
   de shellcheck aparte, con `shellcheck` directo sobre cada script `run:` de
   cada versión: es lo que actionlint le delega, y no se cuelga. Se comprobó
   que el auxiliar sigue DETECTANDO hallazgos nuevos (un `SC2086` y una
   etiqueta de runner inventada lo hacen salir con 1) y que da 0 en 12/12
   corridas.
2. **`.env` local.** El worktree no traía `.env` y sin él `phpdotenv` avisa
   en cada test de `Feature` (y Pest sale con 1 por los avisos). Se creó con
   `cp .env.example .env` + `php artisan key:generate`, igual que hace el CI.
   El archivo está en `.gitignore` y NO va en el commit.
3. **Extensión `yaml` de PHP.** El plan usa `--fail-on-skipped` y
   `WorkflowDeDespliegueTest` omite un test sin `ext-yaml`; el envoltorio
   `/tmp/pest-privado-develop-verde/bin/php` no la traía. Se instaló el
   `yaml.so` de `php8.5-yaml` (2.2.4) en el directorio privado del envoltorio
   y se cargó desde su `conf.d`. Es entorno, no código del repo.
4. **La suite con base de datos no se corrió.** `phpunit.xml` fuerza
   `DB_DATABASE=sistema_test` y `.env.example` apunta a `DB_HOST=db`, que no
   resuelve fuera del stack de Docker; el constructor no tiene Docker. En el
   host hay una MariaDB de otra sesión, y `sistema_test` es la misma base
   forzada: correr la suite contra ella borraría las tablas de esa sesión.
   El plan acota la verificación a los tests que leen YAML, que no necesitan
   base, y con esos el cambio queda cubierto.

## Fuera de alcance

No se tocaron el resto de los workflows, el Dockerfile ni el script de
despliegue.
