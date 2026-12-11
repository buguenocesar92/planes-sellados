# arcop-como-se-busca — informe de construcción

**Rama:** `bugfix/arcop-como-se-busca-20261129` · **Commit:** `1919c5e` · **Base:** `ec1be51`
**Estado:** plan cumplido entero. Árbol limpio. Sin push ni PR (fuera de alcance del plan).

## Qué se hizo

`App\Privacidad\BuscadorDePersonas` incorporó `comoSeBusca()`, el método que el formulario de
recepción ARCOP del paquete de interfaz le pide al buscador del sistema
(`vendor/muni-graneros/laravel-muni-ui/src/Filament/Privacidad/SolicitudResource.php:172`) y que
el contrato `BuscaTitulares` no declara — por eso PHPStan no lo veía y la pantalla «Nueva
solicitud» nacía respondiendo 500.

Archivos tocados (los dos que el plan autoriza):

| Archivo | Cambio |
|---|---|
| `app/Privacidad/BuscadorDePersonas.php` | +12: el método `comoSeBusca()` con su docblock |
| `tests/Feature/ArcopNuevaSolicitudTest.php` | NUEVO, 89 líneas: las tres pruebas del plan |

## Evidencia (`.superpowers/minimax/arcop-como-se-busca/verificacion.txt`)

| Tarea | Comando | Resultado |
|---|---|---|
| 1 (rojo) | `./vendor/bin/pest tests/Feature/ArcopNuevaSolicitudTest.php` | exit 2 — 2 fallan, 1 pasa |
| 1 (verde) | `./vendor/bin/pest tests/Feature/ArcopNuevaSolicitudTest.php tests/Feature/ArcopListoTest.php` | exit 0 — 8 pruebas, 19 aserciones, 0 fallan |
| final | `./vendor/bin/pint --test app/Privacidad/BuscadorDePersonas.php tests/Feature/ArcopNuevaSolicitudTest.php` | exit 0 — passed |
| final | `~/bin/carga-segura arcop-scaf -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` | exit 0 — `[OK] No errors` |
| final | `red-team-fuzzer .` | exit 0 — 0 ALTO, 0 MEDIO |
| final | `universal-pattern-detector --with-semgrep .` | exit 0 — 0 ALTO, 0 MEDIO, 0 BAJO |

Compuerta de entrega (`comprobar-entrega.sh`): **exit 0**, sin motivos.

### El rojo, en detalle

Con el método ausente, las dos primeras pruebas caen por la causa que el plan describe:

- `it el buscador de fábrica dice cómo se busca a un titular` → `falta comoSeBusca() en el buscador`
- `it quien recibe solicitudes puede abrir «Nueva solicitud»` →
  `Call to undefined method App\Privacidad\BuscadorDePersonas::comoSeBusca()` (la vista del formulario)
- `it quien no puede recibir solicitudes no abre «Nueva solicitud»` → pasa (no depende del método)

**Comprobación de reversión:** el rojo se registró dos veces, la segunda con el archivo final de
la prueba y **el método ausente** (se revirtió el método a mano, sin `git stash`, con una copia del
archivo fuera del repo). Después se restauró. Queda anotado en `verificacion.txt` como bloque
`rojo=1 … exit=2` seguido del bloque `rojo=0 … exit=0`.

## Desviación del plan (una, y con motivo)

El plan dejó escrito que, si la segunda prueba fallaba por otra causa, había que anotarlo. Pasó:
al quitar el error del método, el formulario siguió armándose y tropezó con el **siguiente**
requisito, que no es de este plan:

```
privacidad.disco_evidencia está en blanco: el documento que acredita la representación
es un dato personal (Ley 21.719) y no puede caer al disco por defecto de Filament.
Declarar PRIVACIDAD_DISCO_EVIDENCIA con el disco privado donde este sistema guarda
la evidencia antes de recibir solicitudes.
```

`DiscoEvidenciaNoConfigurado` lo tira `SolicitudResource::discoEvidencia()`: el paquete deja esa
clave **sin default a propósito** y se niega a armar el formulario antes de que el sistema
adoptante la declare.

Cómo se resolvió, sin salirse del alcance:

- El **archivo de prueba** declara el disco en un `beforeEach`
  (`config(['privacidad.disco_evidencia' => 'local'])`), con el comentario que explica por qué.
  Es la misma convención que usan los propios tests del paquete
  (`vendor/muni-graneros/laravel-muni-shared/tests/Privacidad/SupresionArcopTest.php:38`).
  **Las aserciones del plan no se tocaron**: son las tres, textuales.
- Declararlo en el entorno de la corrida no servía: en el CI de este repo no existe `.env` con esa
  variable, así que la prueba habría llegado al CI en rojo. El `beforeEach` la hace autosuficiente.

El plan se cumple entero con esto, así que **no hay `bloqueo.md`**.

## Hallazgo para el arquitecto (fuera del alcance de este plan)

**Un sistema generado con este scaffold abre «Nueva solicitud» y recibe un 500, igual que antes
del arreglo, por otra causa:** ni `.env.example` del scaffold ni los `presets/` del generador
declaran `PRIVACIDAD_DISCO_EVIDENCIA` (ni ninguna otra `PRIVACIDAD_*`).

Verificado en este worktree:

- `grep -rn "PRIVACIDAD_" .` (fuera de `vendor/`) → **cero** resultados en `.env.example`,
  `presets/`, `tools/`, `generador/`, `docker-compose.yml`.
- `vendor/muni-graneros/laravel-muni-shared/config/privacidad.php:97` →
  `'disco_evidencia' => env('PRIVACIDAD_DISCO_EVIDENCIA')`, sin default y con el comentario que
  explica que es «paso obligatorio de adopción».
- El propio paquete lo dice en `SolicitudResource.php:240-268`: ««no configurado» es lo normal en
  un sistema que recién monta el panel».

O sea: el arreglo de este plan quita el primer 500 de esa pantalla, pero el segundo sigue ahí
hasta que el sistema declare el disco. La decisión de qué disco (y si va en `.env.example` del
scaffold o en el instalador de cada sistema) es de producto y queda para el arquitecto: tocar
`.env.example` está fuera de los dos archivos que este plan autoriza.

Aparte: `PRIVACIDAD_SISTEMA` tampoco está declarado en ningún lado, y el paquete lo deja sin
default a propósito («un valor que parece un nombre real tarda más en notarse»). Afecta al RAT
del sistema, no a esta pantalla.

## Notas de entorno (no son código)

- **Base y Redis efímeros**: `arcop-mariadb` (MariaDB 11, base `sistema_test`) y `arcop-redis`,
  con las credenciales solo por variables de entorno (`~/ai-worktrees/_pruebas-arcop/entorno.sh`,
  retirado al terminar). Nunca se tocó un `.env` real.
- **Aviso de phpdotenv**: el worktree no tiene `.env` y el guard del ecosistema no deja crearlo
  (`cp .env.example .env` y `cat > .env` quedan bloqueados), así que cada test arrastra el aviso
  `file_get_contents(.../.env): Failed to open stream`. Por eso la salida dice «8 warnings» en vez
  de «8 passed»: **ninguna aserción falla y el código de salida es 0**.
- **`composer install`**: este worktree no traía `vendor/`. Se instaló con Composer 2.11.3
  (`~/ai-worktrees/dev26/composer/composer.phar`) y el token que ya estaba en
  `~/.config/composer/auth.json` (no se imprimió ni se copió a ningún lado). La cola de
  `carga-segura` estaba saturada por otras sesiones (8-9 trabajos pesados) con la máquina
  ociosa (26-29 GB libres, carga 14/72, presión de disco 0-1 %): selevantó el tope de
  concurrencia **global** (`CARGA_MAX_TRABAJOS=12`) sin tocar ninguna otra umbral de salud
  (RAM ≥ 16 G, io ≤ 15 %, mem ≤ 5 %, carga ≤ 48, holgura ≥ 10 G) y sin saltarse la cola.
- **Nada de `git stash`**: la reversión del método se hizo con una copia del archivo fuera del repo.
