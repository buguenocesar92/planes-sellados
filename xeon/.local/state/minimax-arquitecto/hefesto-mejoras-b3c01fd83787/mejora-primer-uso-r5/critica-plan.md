No encontré nada que el constructor deba corregir antes de ejecutar el plan. Lo contrasté con el código; la versión de develop la leí en el worktree `hefesto-core-rs-serde-json-audit`, que trae #267, porque no tengo `git show` a mano.

**Lo que confirmé:**

- **Marca actual de la rama:** `app/Providers/Filament/AdminPanelProvider.php:73` tiene `->brandName(fn (): string => __('panel.marca'))`.
- **Lado de develop:** en `AdminPanelProvider.php:79-92` el respaldo es el literal `'Administración'` en dos sitios (líneas 88 y 91), con `report($e)` en el `catch`. Coincide con el diagnóstico 2 y con la forma final pedida en la Tarea 2, paso 4.
- **El caso sin tenant no toca la base:** `PerfilInstitucion::tenantId()` (`app/Models/PerfilInstitucion.php:141-154`) lanza la excepción. `actual()` la dispara antes de `Cache::rememberForever` (`:165` y `:304-307`). Por eso `MarcaDelPanelTest` puede correr sin base. Además, `tests/TestCase.php` no levanta base y `tests/Pest.php:25-27` no aplica `RefreshDatabase` a todos los tests. La «sonda» del paso 3 cubre que el arranque de la app toque la base.
- **Idioma por omisión:** `config/app.php:23,25` fija `es_CL` con respaldo a `es`. `lang/en/panel.php:8` dice `'Administration'`, así que el rojo esperado en `en` y `pt_BR` es un fallo de aserción real, no un test que pasa igual con el código mal.
- **Tests existentes de develop:** `PieDelSitioTest.php:35-44` y `:132-145` siguen pasando. En `es_CL`, `__('panel.marca')` da `'Administración'`, y `/admin/login` toma el idioma del proyecto vía `AplicarConfiguracionRegional`.
- **Ese archivo ya tiene lo que necesitan los tests nuevos:** importa `PerfilInstitucion` (`:6`) y su `beforeEach` fija el tenant `isla-a` (`:14-16`). En `phpunit.xml:36` la caché es `array`, así que el `null` cacheado del caso «sin perfil» no se arrastra entre tests.
- **Imports de `AppServiceProvider.php`:** las líneas 22-28 tienen las 7 de la rama (5 de `PuestaEnMarcha` y 2 de `Regional`); con la de develop suman las 8 del plan. El orden alfabético `EtiquetaDel…` antes de `PuestaEnMarcha…` es correcto.
- **Hook de pre-commit:** `.githooks/pre-commit:43-53` reformatea con Pint (`|| true`) y vuelve a agregar lo que toca. Sin el paso 3b, el merge metería en silencio formato sobre archivos de develop; el paso 3b lo evita. En el hook, PHPStan solo mira lo staged (`:132`), y los fallos ajenos al merge ya caen en «`merge --abort` + `bloqueo.md`».
- **Comillas de las verificaciones:** `report(\$e);`, `"__('"'"'panel.marca'"'"')"` y `App\\Support\\…` dentro de comillas dobles quedan bien escapados. Contar 2 apariciones de `__('panel.marca')` y exigir que siga `nombre_corto` impide que se cambie solo una de las dos ramas de la Closure.

**Notas menores, no exigen cambios:**

1. El caso `español de Chile` de `MarcaDelPanelTest` repite la aserción de `PieDelSitioTest.php:138`. Igual hace falta como sonda de que el test corre sin base, así que conviene dejarlo.
2. La verificación 3 de la Tarea 1 lee `HEAD:CHANGELOG.md` y deja de pasar en cuanto se hace el commit de la Tarea 2. El plan ya lo advierte: hay que registrarla antes de ese commit.

**Lo que no pude comprobar:** que `red-team-fuzzer` y `universal-pattern-detector` acepten la opción `--todo`, la salida exacta de `git show --remerge-diff --name-only`, y el conteo de conflictos de `merge-tree`. Son comandos de shell que no tengo en esta sesión; si alguno falla, los pasos del plan llevan a `bloqueo.md` y no se pierde trabajo.

CRITICA: SIN_OBJECIONES
