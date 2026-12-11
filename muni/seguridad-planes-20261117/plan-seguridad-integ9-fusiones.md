# Plan

Armar el release R9 (`release/claude-integracion-9-20261120`, partida de `develop` con R8 ya fusionado) con las ramas aprobadas de rendimiento del panel e incidentes en tiempo real, íconos de vehículos, APK minificada y operación (simulacro de respaldos y prueba de carga).

## Diagnóstico

Ramas aprobadas en revisión y auditadas, con sus ajustes de auditoría:

- `feature/claude-rendimiento-panel-y-denuncia-20261119`: rendimiento del panel y de `/denuncia`, incidentes en tiempo real y sus ajustes (base: release R6).
- `feature/claude-iconos-de-vehiculos-20261119`: íconos de auto/moto/bicicleta con rumbo y sus ajustes (base: `feature/claude-rendimiento-consola-20261119`, ya integrada en R8).
- `feature/claude-apk-r8-y-splash-20261119`: R8 y splash WebP con sus ajustes (base: `develop` del 19-nov).
- `feature/claude-operacion-carga-y-respaldos-20261119`: simulacro de restauración de respaldos y prueba de carga (base: `develop` del 19-nov).

Tocan archivos que también cambió R8: CHANGELOG.md, contador del README, `config/features.php` e `InterruptoresAdministrables`, `.env.example`, `docker-compose*.yml` (R7/R8 y `VIEW_COMPILED_PATH` de incidentes en vivo), `resources/js/consola/` (íconos sobre rendimiento de consola), `resources/js/mapa.js`, `android/` y los workflows (`apk.yml`, `ci.yml`), y `routes/console.php`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una integración de ramas; no se escribe código nuevo salvo lo que la fusión obligue a conciliar.

## Reglas comunes a todas las tareas

- Cada tarea es una fusión `git merge --no-ff --no-edit <rama>`; resuelve conflictos y termina con `git commit --no-edit`. No uses `git commit --only` para el commit de merge.
- Listas que crecen: conserva AMBOS lados (para CHANGELOG.md y README.md puedes usar `python3 /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/union2.py <archivo> ambos` si existe; si no, a mano). Los tests que fijan listas o conteos deben quedar en verde con la unión.
- Código: si dos ramas cambian la misma función, integra las dos intenciones; los tests de ambas deben pasar. Si conciliar exige DECIDIR comportamiento, `git merge --abort` de esa rama, escríbelo en `bloqueo.md` con la evidencia y sigue con la siguiente.
- Compose y workflows: conserva lo que trae `develop` (en producción) y agrega encima lo de la rama.
- Tipos TypeScript generados: regénéralos con el comando del repo, nunca a mano. Migraciones: no se tocan.
- Si en la raíz hay un archivo de entorno creado por el arnés de E2E, bórralo antes de Pest. Nunca pases a Pest un archivo y la carpeta que lo contiene juntos; nunca corras dos `seg-test.sh` a la vez.
- Un arreglo que la fusión obligue va en un commit aparte `fix(integracion): …` con su porqué.

## Tarea 1

Fusionar `feature/claude-operacion-carga-y-respaldos-20261119` y `feature/claude-apk-r8-y-splash-20261119`.

Verificación:

```bash
bash "$S/verificar.sh" integ9-fusiones 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="espaldo|imulacro|arga|ocumentacionAlDia" tests/Feature'
bash "$S/verificar.sh" integ9-fusiones 1 'node --test tests/js/*.test.js'
```

Commit: los merges.

## Tarea 2

Fusionar `feature/claude-rendimiento-panel-y-denuncia-20261119`.

Verificación:

```bash
bash "$S/verificar.sh" integ9-fusiones 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="nVivo|iempoReal|ieDeLaLista|estanas|squeleto|achesDeArranque|scritorio" tests/Feature'
bash "$S/verificar.sh" integ9-fusiones 2 'npx vitest run resources/js/publico resources/js/consola'
```

Commit: el merge.

## Tarea 3

Fusionar `feature/claude-iconos-de-vehiculos-20261119`.

Verificación:

```bash
bash "$S/verificar.sh" integ9-fusiones 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="conosDeVehiculos|arcaDeLaConsola|nterruptor" tests/Feature'
bash "$S/verificar.sh" integ9-fusiones 3 'npx vitest run resources/js/consola resources/js/geo'
```

Commit: el merge.

## Tarea final

Cada comando con `bash "$S/verificar.sh" integ9-fusiones final '<comando>'`:

```bash
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia
npm run test:js
node --test tests/js/*.test.js
npx tsc --noEmit
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

En `reporte.md`, por cada fusión: conflictos, cómo se resolvió cada archivo, y las migraciones del conjunto con su orden.

## Fuera de alcance

- Cualquier cambio de comportamiento que no sea conciliar ramas.
- La suite de navegador (la corre el arquitecto después).

PLAN_LISTO
