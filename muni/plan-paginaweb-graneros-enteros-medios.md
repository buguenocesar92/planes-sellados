# Plan

Terminar en `paginaweb-graneros` el barrido de `(int) env()` (gravedad media/baja): una variable vacía, booleana o con texto ya no
deja estos valores en 0.

## Diagnóstico (origin/develop)

| config | variable | omisión | qué hace un 0 hoy |
|---|---|---|---|
| `config/flickr.php:34` | `FLICKR_MAXIMO` | 500 | la galería muestra una sola foto |
| `config/youtube.php:27` | `YOUTUBE_MINUTOS_EN_VIVO` | 5 | ventana de caché [0,0]: cada visita consulta la API de YouTube y agota la cuota diaria |
| `config/youtube.php:29` | `YOUTUBE_MINUTOS_SESIONES` | 60 | ídem |
| `config/youtube.php:31` | `YOUTUBE_MINUTOS_CANAL` | 1440 | ídem |
| `config/youtube.php:58` | `YOUTUBE_SESIONES` | 15 | carrusel del Concejo vacío |

- El repo tiene `app/Support/VariableDeEntorno.php` con `enteroPositivo(mixed $valor, int $porOmision): int` (si no lo
  tiene, agrégalo copiando el de `control-acceso-graneros/app/Support/VariableDeEntorno.php`, con sus tests).
- Test de configuración a seguir: `tests/Unit/ConfigEnvVaciaTest.php` (carga el archivo de config con el entorno
  manipulado).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Se reutiliza el helper `VariableDeEntorno` del repo.

## Tarea 1

- Test primero en `tests/Unit/ConfigEnvVaciaTest.php`: por cada variable de la tabla, con la variable ausente, `''`,
  `'0'`, `'-5'`, `'true'`, `'abc'` → vale su omisión; con `'45'` → 45.
- Arreglo: cada clave pasa a `VariableDeEntorno::enteroPositivo(env('<VAR>'), <omisión>)`; agrega el `use` del helper
  en el archivo de config si falta. Ninguna otra clave cambia.

Verificación (comando de tests del `CLAUDE.md` del repo, registrado tal cual):

```bash
bash "$S/verificar.sh" enteros-medios 1 --rojo '<comando de pest del repo> tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" enteros-medios 1 '<comando de pest del repo> tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" enteros-medios 1 '! git grep -nE "\(int\) ?\(?env\(" -- config/flickr.php config/youtube.php'
```

Salida esperada: rojo exit ≠ 0 por aserción; verde exit 0; el `git grep` sin coincidencias (exit 0).

Commit: `fix(config): los enteros de entorno que quedaban con (int) env() tienen piso`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" enteros-medios final '<comando>'`, todos con exit 0: suite completa, PHPStan
y Pint con los comandos del `CLAUDE.md` del repo, más `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.
Una línea al CHANGELOG.

## Fuera de alcance

- `config/sentry.php`, `config/inertia.php` (configs publicados del vendor) y cualquier clave fuera de la tabla.
- Cambiar valores por omisión.

PLAN_LISTO
