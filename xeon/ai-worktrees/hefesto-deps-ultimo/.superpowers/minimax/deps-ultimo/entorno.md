# Entorno de la corrida — `deps-ultimo`

Datos del host y de la línea base de la suite, para que la verificación final se pueda
comparar con la base sin adivinar.

## Modo usado

**Modo A** (suite completa dentro del contenedor de la imagen del scaffold, con una
MariaDB y un Redis desechables propios de este carril).

- Imagen: `hefesto-scaffold-app:release-20261122`
- PHP dentro de la imagen: **8.5.13** (ZTS); el `php` del host es 8.4.28 (el único con
  dom, xml, simplexml, mbstring, intl, sqlite y redis: el `php8.5` del host no los trae).
- Composer, PHPStan, Pint y los tests sin base: `php8.4`.
- Runner: `tools/dev/test-aislado.sh depsultimo` con
  `TEST_AISLADO_DB=hefesto-depsultimo-mariadb` y
  `TEST_AISLADO_IMAGEN=hefesto-scaffold-app:release-20261122`.
- Red propia: `hefesto-depsultimo-test` (alias `db` para MariaDB, `redis` para Redis).
  Las claves se generaron de una sola vez, vivieron sólo en el entorno del contenedor y
  no se imprimieron.
- Base de la suite: `sistema_def_depsultimo_test` (creada por el runner en el contenedor
  de la base, con el usuario que el propio contenedor declara).

El modo B (Pest en el host con `php8.4`) **no se usó**: la suite completa necesita
MariaDB y el modo A correría.

## Tarea 1 — línea base (lock vigente, antes de la subida)

Comando:

```
TEST_AISLADO_DB=hefesto-depsultimo-mariadb TEST_AISLADO_IMAGEN=hefesto-scaffold-app:release-20261122 \
  tools/dev/test-aislado.sh depsultimo --log-junit .superpowers/minimax/deps-ultimo/junit-base.xml
```

Totales de `pest-base.log`:

| Métrica | Valor |
|---|---|
| Pasan | 1439 |
| Fallan | 0 |
| Omitidos (skipped) | 45 |
| Riesgosos (risky) | 2 |
| Casos en `junit-base.xml` | 1486 |
| Duración | 108.07 s |

**Fallos de la base: ninguno.** La línea base queda enteramente verde, así que cualquier
rojo de la corrida final es de la subida y no estaba antes.

Los 45 omitidos son los que el propio suite omite por herramienta ausente o por red
(por ejemplo `ComandoNewTest`, que depende de npm y del registro). No hay que tratarlos
como ruido: el comparador sólo mira los casos que aparecen en el JUnit.

## Nota sobre `composer install` (Tarea 1, paso 1)

`composer install` salió con código 0 y `git status --porcelain` quedó **vacío**: los
scripts de Composer (`package:discover` y `filament:upgrade`) republicaron los assets de
Filament en `public/` y el resultado fue **byte a byte igual** a lo que ya estaba
versionado (Filament 5.11.0 no había cambiado esos assets). No hubo que restaurar nada
de `public/`.

## Comparación final

La verificación final usa **el mismo modo A** y las mismas variables
(`TEST_AISLADO_DB` y `TEST_AISLADO_IMAGEN`) que esta línea base, con el comparador
`adjuntos/comparar-junit.php` y `--inestable=ComandoNewTest` (ese test depende de npm y
de la red del host: es el único caso que puede fallar por el entorno y no por el código).

## Corrida final (después de la subida y del arreglo de la ruptura)

Mismo modo A, misma imagen, mismo runner, mismo nombre de base.

| Métrica | Base (Tarea 1) | Final |
|---|---|---|
| Pasan | 1439 | 1452 |
| Fallan | 0 | 0 |
| Omitidos (skipped) | 45 | 45 |
| Riesgosos (risky) | 2 | 2 |
| Casos en el JUnit | 1486 | 1499 |
| Duración | 108.07 s | 104.04 s |

Los 13 casos de diferencia son los nuevos: 8 de `VersionesDelNucleoPhpTest` y 5 de
`ClienteDeRedisTest`.

**Fallas ignoradas por inestables: ninguna.** `--inestable=ComandoNewTest` estaba
apuntado por si el test del generador (que depende de npm y de la red) fallaba por el
entorno: en esta corrida pasó, así que no hubo que ignorar nada.

Salida del comparador:

```
base: 1486 casos, 0 fallan | nuevo: 1499 casos, 0 fallan
```

Sin `FALLA NUEVA`. La única ruptura que apareció (los 3 casos de
`tests/Feature/MfaProtegeAccionesTest.php`, por el cambio de contrato del snapshot de
Livewire 4.4.9) se corrigió antes de esta corrida; está documentada en `rupturas.md`.

## Lo que este carril dejó en el host

Nada: los contenedores `hefesto-depsultimo-mariadb` y `hefesto-depsultimo-redis` y la
red `hefesto-depsultimo-test` se borran al terminar, y la base
`sistema_def_depsultimo_test` vivía dentro del contenedor desechable.
