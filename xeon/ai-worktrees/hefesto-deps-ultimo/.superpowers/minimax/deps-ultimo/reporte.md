# Reporte — `deps-ultimo`

Worktree `/home/cesar/ai-worktrees/hefesto-deps-ultimo`, rama `feature/deps-ultimo`,
desde `origin/develop`. Entidad Hefesto (cuenta personal `buguenocesar92`); nada
municipal.

## Qué quedó hecho

El plan se cumple entero, tarea por tarea, sin ninguna desviación de alcance y sin
ningún bloqueo (`bloqueo.md` no existe: nada impedía cumplir el plan).

### Tarea 1 — línea base de la suite (sin cambios de código)

- `composer install` del lock vigente: código 0, `git status --porcelain` **vacío**
  (los assets que `filament:upgrade` republicó en `public/` salieron byte a byte
  iguales a los versionados; no hubo que restaurar nada).
- MariaDB y Redis desechables propios del carril, en la red `hefesto-depsultimo-test`
  con los alias `db` y `redis` que espera `tools/dev/test-aislado.sh`. Las claves se
  generaron de una sola vez, vivieron sólo en el entorno del contenedor y no se
  imprimieron.
- Línea base (modo A, PHP 8.5.13 de `hefesto-scaffold-app:release-20261122`):
  **1439 pasan, 0 fallan, 45 omitidos, 2 riesgosos** (1486 casos en el JUnit).
  La base estaba enteramente verde: cualquier rojo posterior sería de la subida.

### Tarea 2 — Laravel 13.44.1, Filament 5.12.0 y predis

Restricciones en `composer.json` y resolución acotada en `composer.lock`:

| Paquete | Antes | Después |
|---|---|---|
| laravel/framework | v13.42.0 | **v13.44.1** |
| filament/* (10 de producción + `filament/upgrade`, de desarrollo) | v5.11.0 / v5.10.1 | **v5.12.0** |
| livewire/livewire | v4.4.8 | **v4.4.10** |
| predis/predis | — | **v3.7.1** (nuevo, en `require`) |

- `composer update laravel/framework 'filament/*' predis/predis --with-dependencies
  --with 'predis/predis:3.7.1'` resolvió a la primera: no hizo falta el
  `--with-all-dependencies` de respaldo.
- Los paquetes `hefesto/*` **no cambiaron** de versión ni de commit ni de `dist`
  (`ElLockDeLosPaquetesHefestoTraeDistTest` lo verifica y pasa).
- `predis/predis` quedó **fijado a 3.7.1**, no a 3.8.0 (publicada el 2026-11-23, cinco
  días): es la última con más de dos semanas.
- Se commitearon también los 25 assets de `public/js/filament/**` y
  `public/css/filament/filament/app.css` que republicó `filament:upgrade`: son los que
  viajan al proyecto generado.
- `CLAUDE.md`: sólo la tabla «Versiones de ESTE repo» — las tres filas del núcleo con la
  versión real del lock y la fila nueva de `predis/predis`. Ninguna otra parte del
  archivo se tocó.

### Tarea 3 — `REDIS_CLIENT` explícito y documentado

- `.env.example`: las cuatro líneas del bloque de Redis, **inmediatamente después** de
  `REDIS_PORT=6379`, tal como las dictate el plan. Nada más del archivo cambió.
- `config/database.php` **no se tocó**: el framework fusiona su sección `redis` y una
  clave `redis` local la reemplazaría entera (cliente y conexiones).
- `tests/Feature/ClienteDeRedisTest.php` (5 casos) y la entrada del CHANGELOG.

## La ruptura que apareció, y por qué no es una regresión del scaffold

`tests/Feature/MfaProtegeAccionesTest.php` — 3 casos en rojo con 404 en vez de 302/200.

**Causa**: `filament/support` 5.12.0 exige `livewire/livewire ^4.4.9`, y **Livewire
4.4.9** (2026-11-20) ató el snapshot al **origen** y a la **ruta** de donde salió el
componente. `PersistentMiddleware::getApplicablePersistentMiddleware()` compara ese
contexto con el de la ruta que resuelve `memo.path` y hace `abort(404)` **antes** de
reaplicar middleware alguno.

El test tomaba un snapshot legítimo de `App\Livewire\VerificarMfa` y reetiquetaba sólo
`memo.path` y `memo.method` para simular un componente montado en `/admin/usuarios`; su
`memo.route` seguía apuntando al endpoint de pruebas de Livewire. Con 4.4.9 ese 404 lo
daba Livewire, no el segundo factor.

**La aplicación real nunca estuvo expuesta**: en el navegador el snapshot lo firma la
página que lo sirvió, así que `memo.route` es siempre el de la ruta desde la que se
montó el componente. Lo desactualizado era el truco del test.

**Arreglo** (único archivo tocado fuera de los previstos):
`actualizacionLivewireDesde()` ahora captura la ruta que resuelve `$path` —que ya
buscaba, para fallar con un mensaje útil si no existiera— y escribe
`$snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()]`
antes de volver a firmar el snapshot. El snapshot reetiquetado pasa a ser
indistinguible del que firmaría un navegador para esa ruta.

**El test sigue detectando la regresión**: con `TwoFactorAuthentication::class`
comentado en `app/Providers/AppServiceProvider.php`, el archivo vuelve a rojo en 2
casos (el que comprueba la lista de persistentes y el que exige el redirect). Se
comprobó y se revirtió; `AppServiceProvider.php` no aparece en el diff.

Detalle completo en `rupturas.md`.

## Verificaciones

Todas en verde, en serie, con su código de salida real en `verificacion.txt`.

| # | Verificación | Resultado |
|---|---|---|
| 1 | Comparador JUnit base ↔ nuevo | `base: 1486 casos, 0 fallan \| nuevo: 1499 casos, 0 fallan` — sin FALLA NUEVA |
| 2 | PHPStan nivel 8 | `[OK] No errors` |
| 3 | Pint (`--test`) sobre los dos tests adjuntos y sobre el test corregido | `passed` |
| 4 | `composer validate` | `./composer.json is valid` |
| 5 | `composer audit --locked` | `No security vulnerability advisories found.` |
| 6 | Diff contra `origin/develop` sin tocar lo prohibido | vacío (código 0) |
| 7 | `cmp` de los dos tests contra los adjuntos | idénticos (código 0) |
| 8 | `red-team-fuzzer .` | 0 ALTO, 0 MEDIO sobre 38 archivos |
| 9 | `universal-pattern-detector --with-semgrep .` | 0 ALTO (código 0) |
| 10 | Árbol limpio (`git status --porcelain` vacío) | código 0 |
| 11 | Limpieza del carril (contenedores y red fuera) | `contenedores y red del carril: fuera` |
| 12 | Cobertura del escáner: semgrep con `--timeout 240` sobre los archivos que el escáner del diff no alcanzó | sin hallazgos de severidad ERROR |

Sobre los hallazgos del escáner 9: **todos** están en `public/js/filament/**`, los
assets publicados por el propio `filament:upgrade` (código de Filament, no del
scaffold). Los `innerHTML` con valor no literal ya estaban en los assets de 5.11.0 con
la misma cantidad —el escáner los ve ahora porque esos archivos cambian en el diff— y
el resto son «olores» de switch grandes sobre JavaScript compilado por el proveedor.
Ningún hallazgo apunta a `app/`, `config/`, `resources/`, `lang/` ni a los tests
nuevos. `red-team-fuzzer` no vio nada.

**Cobertura del escáner**: el escáner del diff se salta los archivos grandes cuando
semgrep agota su tiempo, así que el número de archivos «sin analizar» cambia de una
corrida a otra según la carga del equipo (7 en una, 6 en otra). Para no dejar ese hueco
dependiente de la suerte, la verificación 12 corre semgrep sobre los siete archivos
grandes de `public/js/filament/**` con `--timeout 240`: 31 hallazgos, **todos** de la
regla `js-innerhtml-variable` (severidad WARNING) en el código de Filament, con el
mismo recuento que en la versión 5.11.0 (`support.js` sube de 7 a 8 y el resto no se
mueve), y **ninguno** de severidad ERROR. Tres de los siete archivos son JavaScript
minificado que el parser de semgrep no puede leer ni con tiempo de sobra: es un límite
de la herramienta, no un defecto del código.

## Revisión del arquitecto

`claude-arquitecto.sh revisar deps-ultimo` (cadena de esta sesión: codex → gemini →
copilot → minimax).

- **Ronda 1**: Codex no pudo arrancar — `bwrap: No permissions to create a new namespace`.
  El script aísla al revisor con `bwrap` y Codex intenta aislarse otra vez por dentro:
  un namespace dentro de otro no se puede crear. El revisor lo dijo explícito («no
  emito hallazgos inventados») y devolvió CAMBIOS sin ningún hallazgo.
- **Ronda 2** (`CODEX_SIN_AISLAR=1`, la vía que el propio script ofrece para este
  caso): Codex revisó de verdad y devolvió **dos hallazgos, ambos ciertos**:
  1. El CHANGELOG decía «los doce `filament/*`» y en el lock hay **diez** de
     producción más `filament/upgrade` (once). Corregido en `1a75f59`: ahora dice «los
     diez `filament/*` de producción … y `filament/upgrade`, que es de desarrollo».
  2. Faltaba en `verificacion.txt` la evidencia del árbol limpio y de la limpieza de
     contenedores y red. Corregido: ahora están las verificaciones 10 y 11.
- **Ronda 3**: Codex volvió a revisar y dio **APROBADO** — «no encontré incumplimientos,
  problemas de seguridad ni cambios fuera de alcance». Quedó como
  **APROBADO-PROVISIONAL** sólo porque el diff toca `.env.example`, que está en la
  lista de zonas sensibles: en esa zona la aprobación queda provisional y la da otra
  casa (nunca Codex, que comparte proveedor con Copilot).
- **Confirmación** (`claude-arquitecto.sh confirmar deps-ultimo`): **Copilot (auto)
  aprobó** — «no encontré incumplimientos del plan ni hallazgos confirmados de
  seguridad o alcance». Salida 0, y la cola de pendientes quedó vacía.

  Para que la confirmación llegara a Copilot hubo que resolver dos cosas del entorno,
  ninguna del código:
  - `COPILOT_CUENTA=buguenocesar92`: el worker deduce la cuenta de la ruta del repo, y
    este worktree vive en `~/ai-worktrees/`, no en `~/Dev/personal/`.
  - `COPILOT_MAX_ESTADO_BYTES=12582912`: el tope por defecto de 2 MiB rechazaba el
    `diff.patch`, que pesa 6,9 MB — casi todo los 25 assets minificados de Filament,
    que son líneas de un megabyte. Sin subir el tope, el worker se negaba a mandar un
    contexto incompleto.
  - Y las quotas: Gemini estaba en enfriamiento y `gpt-6.1-sol` también; con
    `COPILOT_ARQUITECTO_MODEL=auto` (que es lo que el propio CLAUDE.md recomienda
    cuando el plan de Copilot no ofrece `gpt-6.1-sol`) la confirmación entró.

**Veredicto final: APROBADO**, con la segunda opinión de otra casa.

## Suite completa

| | Base | Final |
|---|---|---|
| Pasan | 1439 | **1452** |
| Fallan | 0 | **0** |
| Omitidos | 45 | 45 |
| Riesgosos | 2 | 2 |
| Casos en el JUnit | 1486 | 1499 |

Los 13 casos de más son los nuevos (8 de `VersionesDelNucleoPhpTest`, 5 de
`ClienteDeRedisTest`). Ninguna falla ignorada por instability: `--inestable=ComandoNewTest`
no tuvo que intervenir.

## Commits

```
1ca1f5e  Sube Laravel a 13.44.1 (soporte PHP 8.6), Filament a 5.12.0 (cierra cinco GHSA) y agrega predis 3.7.1 como cliente Redis
30c7d6c  Reetiqueta el contexto de ruta del snapshot en el test del segundo factor
28ebcc3  Fija y documenta REDIS_CLIENT en .env.example
1a75f59  Corrige el número de paquetes filament/* en el CHANGELOG
```

Todos locales, en español y sin atribución a IA. **No hubo push, PR, CI, merge ni
despliegue**: están fuera del alcance del plan.

## Dos cosas que conviene que sepa quien revise

1. **Desfase previo en la tabla de `CLAUDE.md`** (no lo introdujo esta tarea): la fila
   de `spatie/laravel-csp` dice `3.29.0` y el lock tiene `3.28.3` — ya estaba así antes
   de este carril, y este `composer update` no tocó ese paquete. El plan pedía cambiar
   sólo las tres filas del núcleo y agregar la de `predis`, así que no se tocó. Queda
   anotado aquí para que se corrija en otro momento: la tabla dice «verificado en
   composer.lock» y en esa fila no lo está.
2. **`symfony/polyfill-php86` ya estaba en el lock viejo.** El diagnóstico del plan lo
   daba como nuevo; en realidad Laravel 13.42.0 ya lo requería (`^1.36`) y el lock lo
   traía en v1.43.0. La subida a 13.44.1 no lo agrega: lo mantiene. No cambia nada del
   objetivo (13.44.1 es la primera 13.x con soporte para PHP 8.6), pero la premisa del
   diagnóstico era inexacta.

## Fuera de alcance, respetado

No se tocaron `docker/`, `Dockerfile`, `docker-compose*.yml`, `.github/`, `presets/`,
`generador/`, `tools/`, `packages/`, `e2e/`, `config/database.php`,
`packages/hefesto-php/composer.json`, `bezhansalleh/filament-shield` (sigue en `~4.2.0`),
npm ni `package-lock.json`. El carril `php86-runtime` (imágenes PHP 8.6 y
`REDIS_CLIENT=predis` en ellas) queda para otro carril: este sólo deja el cliente
disponible y documentado.
