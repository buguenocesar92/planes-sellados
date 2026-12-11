# Plan

Armar el release R8 (`release/claude-integracion-8-20261119`, partida de `develop` con R6 y R7 ya fusionados) con las ramas aprobadas de sesión inactiva, corte en vivo, deuda técnica, servicios pesados, versión nueva en pantallas, fotos como archivo, rendimiento de la app de terreno y la cadena de posiciones (posiciones en vivo, envío por lotes, subida nativa del rastro, traspaso, un reportero por turno, captura nativa, turno cerrado en la sala) con el rendimiento de la consola.

## Diagnóstico

Cada rama fue aprobada en revisión (Codex/Antigravity) y auditada. Se construyeron sobre bases distintas (`develop` anterior, R6 o la rama de posiciones) y varias tocan los mismos archivos: CHANGELOG.md, contador del README, `config/features.php` e `InterruptoresAdministrables`, `.env.example`, `config/horizon.php` y `docker-compose*.yml` (posiciones agrega la cola `posiciones`; R7 separó `worker-lento`), `resources/js/consola/sala/store.ts` (posiciones y rendimiento de consola), `resources/app-terreno/turno.ts`, `api.js`, `terreno-nativo.js` y `android/` (sesión/corte, fotos, rendimiento de la app, posiciones), y `routes/api.php`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una integración de ramas; no se escribe código nuevo salvo lo que la fusión obligue a conciliar.

## Reglas comunes a todas las tareas

- Cada tarea es una o más fusiones `git merge --no-ff --no-edit <rama>`; resuelve conflictos y termina con `git commit --no-edit`. No uses `git commit --only` para el commit de merge.
- Listas que crecen: conserva AMBOS lados (para CHANGELOG.md y README.md puedes usar `python3 /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/union2.py <archivo> ambos` y revisar a mano). Los tests que fijan listas o conteos deben quedar en verde con la unión.
- Código: si dos ramas cambian la misma función, integra las dos intenciones; los tests de ambas deben pasar. Si conciliar exige DECIDIR comportamiento, `git merge --abort` de esa rama, escríbelo en `bloqueo.md` con la evidencia y sigue con la tarea siguiente.
- `config/horizon.php` y los compose: conserva lo que trae `develop` (R7: `worker-lento`, gracias, memoria) y agrega encima la cola `posiciones` en el worker principal; la cola `avisos` no puede quedar con menos procesos que en `develop`.
- Tipos TypeScript generados: regénéralos con el comando del repo, nunca a mano.
- Migraciones: no se tocan ni se renombran; verifica que el orden por fecha no rompa ninguna.
- Si en la raíz hay un archivo de entorno creado por el arnés de E2E, bórralo antes de Pest.
- Un arreglo que la fusión obligue va en un commit aparte `fix(integracion): …` con su porqué.
- En cada verificación, nunca pases a Pest un archivo y la carpeta que lo contiene en el mismo comando.

## Tarea 1

Fusionar `feature/claude-deuda-tecnica-19nov-20261119` y `feature/claude-servicios-pesados-20261119`.

Verificación:

```bash
bash "$S/verificar.sh" integ8-fusiones 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="ariableDeEntorno|nvVacia|urgaDe|apaOperativo|ilosDeServiciosPesados|igest|nfiguracionDeProduccion|orizon" tests/Feature tests/Unit'
```

Commit: los merges.

## Tarea 2

Fusionar `feature/claude-version-nueva-en-pantallas-20261119` y `feature/claude-fotos-como-archivo-20261119`.

Verificación:

```bash
bash "$S/verificar.sh" integ8-fusiones 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="ersion|arcaDeLaConsola|oto|videncia|nterruptor" tests/Feature'
bash "$S/verificar.sh" integ8-fusiones 2 'npx vitest run resources/js/consola resources/app-terreno'
```

Commit: los merges.

## Tarea 3

Fusionar `feature/claude-sesion-inactiva-y-corte-en-vivo-20261118` (rama del worktree `/tmp/ai-worktrees/seguridad-sesion-inactiva-y-corte-en-vivo`; comprueba su nombre exacto con `git -C /tmp/ai-worktrees/seguridad-sesion-inactiva-y-corte-en-vivo rev-parse --abbrev-ref HEAD` y usa ese).

Verificación:

```bash
bash "$S/verificar.sh" integ8-fusiones 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Sesion'
bash "$S/verificar.sh" integ8-fusiones 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EnVivo'
bash "$S/verificar.sh" integ8-fusiones 3 'npx vitest run resources/js/sesion resources/app-terreno'
```

Commit: el merge.

## Tarea 4

Fusionar `feature/claude-rendimiento-app-terreno-20261119`.

Verificación:

```bash
bash "$S/verificar.sh" integ8-fusiones 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MedicionDeTerrenoTest.php'
bash "$S/verificar.sh" integ8-fusiones 4 'npx vitest run resources/app-terreno'
```

Commit: el merge.

## Tarea 5

Fusionar `feature/claude-rendimiento-consola-20261119` (contiene la cadena completa de posiciones: posiciones en vivo, envío por lotes, subida nativa, ajustes, traspaso, un reportero por turno, captura nativa) y después `feature/claude-posiciones-en-vivo-20261118` (para traer lo que se agregó a esa rama después de que nació la de consola, como el arreglo del turno cerrado en la sala).

Verificación:

```bash
bash "$S/verificar.sh" integ8-fusiones 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="osicion|astro|ecorrido|eportero|olaDeTurno|stadoDeLaSala|orizon" tests/Feature tests/Unit'
bash "$S/verificar.sh" integ8-fusiones 5 'npx vitest run resources/js/consola resources/app-terreno'
bash "$S/verificar.sh" integ8-fusiones 5 'cd android && ./gradlew --offline testDebugUnitTest'
```

Si `--offline` falla porque falta una dependencia en caché, repite sin `--offline` y anótalo en `reporte.md`.

Commit: los merges.

## Tarea final

Cada comando con `bash "$S/verificar.sh" integ8-fusiones final '<comando>'`:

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

- Rendimiento del panel e incidentes en tiempo real, simulacro de respaldos, prueba de carga y APK minificada (siguen en construcción; van en un release siguiente).
- Cualquier cambio de comportamiento que no sea conciliar ramas.
- La suite de navegador (la corre el arquitecto después).

PLAN_LISTO
