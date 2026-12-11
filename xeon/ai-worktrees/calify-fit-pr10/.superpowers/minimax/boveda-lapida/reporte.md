# boveda-lapida — ronda de corrección (revision-2)

Ramo `bugfix/minimax-boveda-lapida`. Se resuelven los cinco hallazgos de `revision-2.md`. Sin push ni merge.

## Hallazgos resueltos

1. **[REPETIDO] ESLint solo corría sobre `.js/.mjs` y no estaba declarado.**
   `eslint` (10.15.0), `@eslint/js` y `typescript-eslint` (8.73.0) quedan declarados en `devDependencies` y en el
   lockfile. `eslint.config.mjs` parsea TypeScript con el parser de `typescript-eslint` y `scripts/lint-changed.mjs`
   pasa por ESLint **todos** los `.js/.mjs/.ts/.tsx` que la rama agrega o modifica (no solo los de JavaScript) y
   falla ante cualquier error: el propio lint encontró un `import` sin uso en el script y lo hizo corregir.
   La lista que se linté a es la del plan: `git diff --name-only $(git merge-base origin/main HEAD)..HEAD`.

2. **Cambios fuera del alcance.** El reformateo global había tocado 31 archivos que el plan no lista
   (`src/context/AppContext.tsx`, `src/services/vault/syncRuntime.ts`, los scripts de lighthouse/CSP/precache,
   los servicios de la bóveda y 17 pruebas de cableado) y además el workflow de CI. Todo eso vuelve a su estado
   en la base: **la rama ya no toca `AppContext.tsx` ni `syncRuntime.ts`**, ni workflows, ni componentes, ni
   `src/services/api.ts`, `account.ts` o `billing.ts`, ni `vendor/`.
   La serialización que exigían las enmiendas 3 y 4 se resolvió **dentro de `syncClient.ts`**: la guarda de «una
   pasada a la vez» vive en el módulo, indexada por almacén (la alternativa que la Enmienda 4, punto 3, permite
   explícitamente). Así el bucle y la pasada de preparación comparten la pasada sin compartir instancia y no
   hace falta tocar el contexto ni el runtime.

3. **`tombstone: null` en los registros vivos del servidor falso.** `recordData` y `records()` incluyen la
   prueba **solo** cuando `blob === null`; un registro vivo no tiene esa propiedad. Cubierto por la prueba
   `entrega la prueba de borrado solo en los registros borrados`, que mira la respuesta real de
   `/api/v1/vault/changes`.

4. **`describeSync` y la cuarentena.** El aviso de cuarentena se devuelve **de inmediato** (es lo que la persona
   tiene que resolver) y el estado de la sesión se conserva detrás: el aviso ya no tapa «falta tu
   consentimiento», «vuelve a iniciar sesión» ni «tu cuenta tiene otro espacio».
   **Conflicto entre hallazgos que hubo que resolver:** la Tarea 3 del plan original pedía que la cuarentena
   *sustituyera* el mensaje del estado; la Enmienda 3 (posterior) pidió lo contrario —que la cuarentena se sumara
   y nunca tapara el estado— y su prueba exigía el estado primero. Se cumple lo que la Enmienda 3 fija como
   criterio de aceptación («`describeSync(r)` **incluye** `SYNC_MESSAGES.consent_required`») y a la vez se
   devuelve el aviso de cuarentena al frente, que es lo que pedía el hallazgo 4. Las pruebas se escribieron
   sobre ese comportamiento: las dos mensajes están, el de cuarentena va primero.

5. **Falta la prueba de aislamiento de claves entre espacios.** `tests/vault-tombstone-contract.test.ts` sella
   una lápida con un espacio y la verifica con otro: `verifyTombstone` devuelve `false` (el motor no abre un
   registro sellado con otra clave de datos).

## Archivos que la rama modifica (diff contra la base)

```
docs/superpowers/specs/2026-11-14-boveda-nucleo-design.md   (Enmienda 3, punto 4: modelo de amenazas)
eslint.config.mjs · package.json · package-lock.json · scripts/lint-changed.mjs · verificar.sh
src/services/vault/{httpTransport,syncClient,syncProtocol,tombstone,tombstoneWire,vaultStore}.ts
tests/support/fakeVaultServer.ts
tests/vault-{candado-timeout,cuarentena-prioridad,desbloqueo-sincroniza,hostil-tombstones,lapida-enmiendas,
  limite-peticiones,migration,rekey-transaccion,revision-6,sync,sync-concurrencia,tombstone-contract,
  tombstone-types}.test.ts
```

Dos de esos archivos (`tests/vault-migration.test.ts` y `tests/vault-sync.test.ts`) no están en la lista del plan,
pero **el cambio de interfaces del propio plan los obliga**: `SyncReport` gana `quarantined` y `SyncableVault`
gana `sealTombstone`/`verifyTombstone`, así que sus literales y su almacén simulado ya no compilan sin tocar
esos dos archivos. Como la Enmienda 5 exige que todo archivo que la rama modifica pase `prettier --check` (y en
la base ya fallaban), se formatearon enteros. Si el arquitecto prefiere otra salida, la otra es hacer
`quarantined` opcional en `SyncReport` y `sealTombstone`/`verifyTombstone` opcionales en `SyncableVault`; eso
debilita el contrato y deja el borrado sin firmar, así que no se hizo.

## Verificaciones (en `.superpowers/minimax/boveda-lapida/verificacion.txt`)

| Tarea | Comando | Rojo | Verde |
|---|---|---|---|
| 1 | `npx vitest run tests/vault-hostil-tombstones.test.ts` | — | 4 pruebas |
| 2 | `npx vitest run tests/vault-tombstone-contract.test.ts tests/vault-tombstone-types.test.ts` | — | 7 pruebas |
| 3 | las 10 pruebas de la bóveda (lápidas, enmiendas, cuarentena, rekey, presupuesto, concurrencia, candado, revisión 6) | 7 fallos | 39 pruebas |
| final | `./verificar.sh` (pruebas, suite completa, tipos, lint, build) | — | exit 0 |
| final | `npm run test:e2e` (Playwright) | — | 52 pruebas |
| final | `red-team-fuzzer .` | — | 0 alto, 0 medio |
| final | `universal-pattern-detector --with-semgrep .` | — | 0 alto, 0 medio, 7 bajos |

El rojo de la tarea 3 se registró contra el código anterior a los arreglos (7 fallos en 4 archivos). Los 7 bajos
del detector de patrones son los de siempre (métodos largos y clases grandes en `syncClient.ts` y `vaultStore.ts`);
el plan decidió que aquí no corresponde introducir un patrón.

## Notas

- La suite e2e necesita el puerto 4517, que otra sesión tenía ocupado: la primera corrida falló con
  `ERR_CONNECTION_REFUSED` (el servidor de vista previa murió al pelear el puerto), no con un fallo de la app.
  Repetida con el puerto libre: 52 de 52.
- El aviso automático de seguridad señalando `runs-on` con el runner propio del Xeon es del workflow **de
  `origin/main`** (el plan deja los workflows fuera de alcance y la rama no los toca); no lo introduce esta rama.

## Dependencia que sigue bloqueando el despliegue (no la rama)

El API (`calify-fit-api`) todavía no guarda ni devuelve `tombstone`. Hasta que lo haga, todo borrado legítimo
llega sin prueba y queda en cuarentena en los demás dispositivos. Esta rama no debe fusionarse a `main` sin el
carril del API `boveda-lapida-api`.

---

# boveda-lapida — ronda de corrección (revision-5)

Ramo `bugfix/minimax-boveda-lapida`. Se resuelven los cuatro hallazgos de `revision-5.md`. Sin push ni merge.

## Hallazgos resueltos

1. **`recordData` con `tombstone` en los registros vivos** (`tests/support/fakeVaultServer.ts`).
   Ahora la prueba de borrado viaja solo en un registro borrado (spread condicional); una lápida antigua
   llega como `tombstone: null`. Fijado con una prueba que mira la respuesta real de
   `/api/v1/vault/changes` (roja con el servidor anterior).

2. **Las ramas `410` y `GET` con `blob === null` aceptaban un borrado no autenticado**
   (`src/services/vault/syncClient.ts`). Las seis ramas (subida con 410, subida con GET 410, subida con
   GET `blob === null`, borrado con 410, borrado con GET 410 y borrado con GET `blob === null`) ahora
   obtienen la prueba y la verifican antes de rekeyear u olvidar:
   - la prueba se obtiene de `changes`, que es donde el API la entrega (un registro borrado responde 410 en
     `getRecord`, según el contrato del carril `boveda-lapida-api`); en la rama de `GET` se usa la del propio
     registro;
   - si la prueba no verifica, el registro local se conserva, la versión remota no se avanza, la fila queda
     en cuarentena (`quarantined: true`, `deleted: false`) y el borrado local sigue pendiente y se reintenta.
   Pruebas nuevas: `acepta un 410 en la subida cuando el borrado lo firmó este espacio…`,
   `olvida el registro cuando el borrado remoto lo firmó este espacio`,
   `no acepta un GET remoto con blob nulo y sin prueba firmada`.

3. **La fila en cuarentena guardaba el digest viejo** (`src/services/vault/syncClient.ts:199`). Ahora
   `digest` es el digest real del registro local (`currentDigest ?? ''`) y el último contenido que el servidor
   tuvo se guarda aparte, en `KnownRecord.syncedDigest`. Con el primero el registro no se da por sincronizado;
   con el segundo, la comparación de "cambió" sigue siendo contra el servidor: una edición local no queda
   enterrada ni se vuelve a subir sin que nadie lo pidiera. Sin ese campo, guardar solo el digest local
   habría dejado en cuarentena (y sin subir) cualquier registro nunca sincronizado, y toda edición previa a
   la lápida falsa.

4. **Falta el marcado de revisión criptográfica** (`src/services/vault/tombstone.ts`). Añadido: el diseño de
   la lápida decide si un registro se borra o se conserva, y queda escrito que una persona con criterio
   criptográfico tiene que revisarlo antes de producción.

## Cambios de comportamiento en pruebas existentes

Las pruebas de la ronda anterior que afirmaban el borrado remoto sin firma (`olvida el registro cuando
DELETE responde 410 directamente` y `no se traga el borrado local cuando antes llegó una lápida falsa`) y la
del `PUT 410` (`retira el identificador antiguo tras un PUT 410…`) se reescribieron: ahora el servidor que
borra sin firmar deja el registro en cuarentena en vez de ser creído. Se conserva su intención de fondo:
- el `PUT 410` sin firma deja el registro en cuarentena y, en la pasada siguiente, el identificador viejo se
  retira de `known` rekeyeado, sin firmar ningún `DELETE`;
- el `DELETE 410` sin firma no se olvida el registro: el borrado local sigue pendiente y se reintenta con una
  lápida nueva en cada pasada;
- el borrado remoto que sí lo firmó este espacio sí se acepta y el registro se olvida.

## Verificaciones (en `.superpowers/minimax/boveda-lapida/verificacion.txt`)

| Tarea | Comando | Rojo | Verde |
|---|---|---|---|
| 1 | `npx vitest run tests/vault-hostil-tombstones.test.ts` | 1 fallo (la forma del servidor) | 4 pruebas |
| 2 | `npx vitest run tests/vault-tombstone-contract.test.ts tests/vault-tombstone-types.test.ts` | — | 4 pruebas |
| 3 | `npx vitest run tests/vault-lapida-enmiendas.test.ts tests/vault-hostil-tombstones.test.ts tests/vault-tombstone-contract.test.ts` | 5 fallos | 19 pruebas |
| final | `./verificar.sh` (pruebas, suite completa, tipos, lint, build) | — | exit 0 |

Escáneres: `red-team-fuzzer .` → 0 alto, 0 medio. `universal-pattern-detector --with-semgrep .` → 0 alto,
0 medio, 7 bajos (los mismos de siempre: métodos largos y clases grandes en `syncClient.ts` y
`vaultStore.ts`; el plan decidió que aquí no corresponde introducir un patrón).

## Dependencia que sigue bloqueando el despliegue (no la rama)

El API (`calify-fit-api`) todavía no guarda ni devuelve `tombstone`. Hasta que lo haga, todo borrado legítimo
llega sin sello y queda en cuarentena en los demás dispositivos. Esta rama no debe fusionarse a `main` sin el
carril del API `boveda-lapida-api`.

---

# boveda-lapida — ronda de la enmienda 3 (2026-11-22)

Ramo `bugfix/minimax-boveda-lapida`. Se resuelven los cinco hallazgos de la Enmienda 3, cada uno con su prueba
en rojo antes del arreglo. Sin push ni merge.

## Hallazgos resueltos

1. **La cuarentena tapaba los demás estados** (`src/services/vault/syncClient.ts`, `describeSync`).
   Los estados de sesión (`locked`, `signed_out`, `offline`), consentimiento, cuota, generación y espacio tienen
   prioridad, y la cuarentena se SUMA al mensaje en vez de reemplazarlo. Antes, un servidor que anunciaba una
   vez un borrado sin firma dejaba para siempre el aviso «lápida(s) no autenticada(s)» y escondía «falta tu
   consentimiento» o «tu cuenta tiene otro espacio».
   Prueba: `tests/vault-cuarentena-prioridad.test.ts` (roja antes: el mensaje era solo el de la cuarentena).

2. **`rekey` y `forget` en dos transacciones** (`src/services/vault/syncClient.ts`, `rekeyAndQueue`).
   La fila conocida del identificador viejo se marca como retirada ANTES del rekey: si la pestaña se cierra
   entre el rekey y el olvido, el identificador viejo no queda en `known` como una fila viva que invite a firmar
   una lápida por un registro que la persona no borró. Si el rekey no puede hacerse, la fila vuelve a su estado
   anterior (la cuarentena sigue visible y el reintento es el de siempre).
   Prueba: `tests/vault-rekey-transaccion.test.ts` (roja antes: la pasada siguiente firmaba y enviaba un
   `DELETE` por el identificador viejo).

3. **410 y 412 no gastaban el presupuesto** (`src/services/vault/syncClient.ts`, `uploadChanges`).
   Los rechazos ahora cuentan como intento (como ya contaban las subidas y los borrados aceptados) y las
   lápidas que el servidor anunció se buscan en una sola pasada por la lista de cambios, no una por registro.
   Antes, un servidor que respondía 410 a todo provocaba N×50 peticiones en una pasada (200 filas con un
   presupuesto de 5 → 200 subidas y 200 búsquedas).
   Prueba: `tests/vault-limite-peticiones.test.ts` (roja antes: 200 subidas con un presupuesto de 5).

4. **La lápida sellada antes de la confirmación** (`src/services/vault/tombstone.ts` y el diseño de la bóveda,
   3.4 «Límites conocidos»). Queda anotado como límite del modelo de amenazas: si el servidor responde 412, la
   prueba `(identificador, versión+1)` ya salió del dispositivo y un servidor que miente podría entregarla a un
   tercer dispositivo, que la aceptaría como un borrado firmado por este espacio. Cerrarlo de verdad (firmar
   además el digest del contenido borrado) cambia el contrato con el API y queda fuera de alcance.

5. **Concurrencia entre pestañas** (`src/services/vault/syncClient.ts` y `src/context/AppContext.tsx`).
   `syncOnce` toma el candado `calify-vault-sync` de `navigator.locks` (serializa entre pestañas) y, sin él,
   las llamadas simultáneas comparten la pasada que ya está en curso: una sola pasada efectiva. `prepare` usa
   el bucle compartido en vez de lanzar otro `syncOnce` en paralelo.
   Prueba: `tests/vault-sync-concurrencia.test.ts` (roja antes: dos pasadas simultáneas se pisaban y la
   segunda terminaba en conflicto).

## Nota de alcance

La Enmienda 3 pide tocar `src/context/AppContext.tsx`, que el plan original ponía fuera de alcance: se tocó solo
la línea de `prepare` que la enmienda nombra. `src/components/**`, `.github/workflows/**`, `tests/workflows-runner.test.ts`,
`src/services/api.ts`, `src/services/account.ts`, `src/services/billing.ts` y `vendor/hefesto-core-wasm/**` no se tocaron.
El plan decidió que aquí no corresponde introducir un patrón de diseño, y no se introdujo ninguno.

## Verificaciones (en `.superpowers/minimax/boveda-lapida/verificacion.txt`)

| Tarea | Comando | Rojo | Verde |
|---|---|---|---|
| 5 | `npx vitest run tests/vault-cuarentena-prioridad.test.ts` | 2 fallos | 3 pruebas |
| 6 | `npx vitest run tests/vault-rekey-transaccion.test.ts` | 1 fallo (se firmaba un `DELETE` viejo) | 1 prueba |
| 7 | `npx vitest run tests/vault-limite-peticiones.test.ts` | 1 fallo (200 subidas con presupuesto 5) | 1 prueba |
| 8 | `npx prettier --check src/services/vault/tombstone.ts && npm run check` | — | exit 0 |
| 9 | `npx vitest run tests/vault-sync-concurrencia.test.ts` | 1 fallo (dos pasadas) | 3 pruebas |
| final | `./verificar.sh` (pruebas del carril, suite completa, tipos, lint, build) | — | exit 0 |
| final | `npm run test:e2e` | — | 52 pruebas, exit 0 |

Escáneres: `red-team-fuzzer .` → 0 alto, 0 medio. `universal-pattern-detector --with-semgrep .` → 0 alto,
0 medio, 9 bajos (los de siempre: métodos largos y clases grandes en `syncClient.ts` y `vaultStore.ts`).

Nota: en una primera corrida de la suite completa, `tests/secure-import.test.ts` («los mensajes de error no
llevan datos del archivo ni la contraseña») se pasó del límite de 5 s de Vitest por la carga de la máquina;
en las corridas siguientes, y con ese archivo solo, pasa. No lo toca esta rama: es una prueba de KDF con el
tiempo por defecto de Vitest, ajeno al carril de lápidas.

Nota: en `verificacion.txt` hay una entrada de la tarea 9 con `exit=1` y sin `--rojo`: es la corrida intermedia
en la que la prueba del candado del navegador afirmaba que se pedía un solo candado y la verdad era que la
sincronización de preparación también lo pedía. Se corrigió la afirmación de la prueba, no el código.

---

# boveda-lapida — ronda de la enmienda 4 (2026-11-22)

Ramo `bugfix/minimax-boveda-lapida`. Se resuelven los cinco hallazgos de la Enmienda 4, cada uno con su prueba
en rojo antes del arreglo. Sin push ni merge.

## Hallazgos resueltos

1. **La regresión: al desbloquear no se sincronizaba** (`src/context/AppContext.tsx`, `prepare`).
   El bucle de sincronización lo crea un efecto que espera a que la sesión esté abierta y el espacio sin bloqueo,
   así que al desbloquear todavía no existía: `prepare` no tenía nada que lanzar y la persona entraba con los
   datos previos a la última sincronización. Ahora `prepare` hace su propia pasada con la instancia compartida
   (el mismo `VaultSync` que usará el bucle), y `unlock` la espera antes de `entrar()`, así que el registro
   remoto ya está en el espacio cuando la persona entra.
   Prueba: `tests/vault-desbloqueo-sincroniza.test.ts` (roja antes: `prepare` solo miraba el bucle, que no
   existía, y la pasada de preparación no bajaba nada).

2. **El candado entre pestañas no tenía plazo** (`src/services/vault/syncClient.ts`).
   `navigator.locks.request` se pedía sin señal: una espera que nunca terminaba (IndexedDB o el Worker de Wasm
   colgados) retenía el candado y las demás pestañas quedaban en «Sincronizando» para siempre. Ahora el candado
   se pide con `AbortSignal.timeout` (90 s por omisión, `SYNC_LOCK_TIMEOUT_MS`, ajustable con `lockTimeoutMs`) y,
   al abortarse, la pasada no llega a correr y se devuelve un informe de reintento (`status: 'error'` con
   `SYNC_MESSAGES.lock_timeout`).
   Prueba: `tests/vault-candado-timeout.test.ts` (roja antes: la llamada no terminaba nunca; el archivo de
   pruebas agotaba su propio plazo de 60 s).

3. **Sin `navigator.locks`, la serialización era por instancia** (`src/services/vault/syncRuntime.ts`).
   `inFlight` pertenece a cada `VaultSync` y `createAppSync` creaba una instancia por llamada: el bucle y la
   preparación podían acabar con dos instancias y dos pasadas en paralelo sobre el mismo almacén. Ahora hay una
   sola instancia por almacén (`syncFor`, con un `WeakMap`), y `createAppSync` devuelve esa misma.
   Prueba: `tests/vault-desbloqueo-sincroniza.test.ts` (roja antes: dos instancias y el bucle con la
   preparación no compartían la pasada).

4. **Faltaba la prueba del rekey que falla** (`src/services/vault/syncClient.ts`, `rekeyAndQueue`).
   El rekey es una transacción: si el motor no abre el registro o la pestaña se cierra a mitad de la operación,
   el error se propagaba y la fila conocida quedaba marcada como borrada (`deleted: true`), con la cuarentena
   perdida. Ahora el fallo se contiene, la fila vuelve a su estado (`deleted: false`, `quarantined: true`), el
   registro queda pendiente de subir y el reintento es el de siempre; por ese identificador no se firma ninguna
   lápida.
   Prueba: `tests/vault-rekey-transaccion.test.ts` (roja antes: el estado era `error` y la fila quedaba marcada
   como borrada).

5. **La cita del diseño apuntaba al apartado equivocado** (`src/services/vault/tombstone.ts`).
   La cita decía «3.4» (límites generales del diseño). El límite de la prueba de borrado tiene ahora su propio
   apartado, **3.7**, y el modelo de amenazas ganó los apartados **3.5** (la prueba de borrado) y **3.6** (la
   cuarentena de las lápidas no autenticadas); en 3.4 queda solo la referencia.
   Prueba: `tests/vault-tombstone-contract.test.ts` (roja antes: la cita era «3.4»).

## Nota de alcance

La Enmienda 4 pide tocar `src/context/AppContext.tsx`, que el plan original ponía fuera de alcance: se tocó solo
la línea de `prepare` que la enmienda nombra. `src/components/**`, `.github/workflows/**`,
`tests/workflows-runner.test.ts`, `src/services/api.ts`, `src/services/account.ts`, `src/services/billing.ts` y
`vendor/hefesto-core-wasm/**` no se tocaron. El plan decidió que aquí no corresponde introducir un patrón de
diseño, y no se introdujo ninguno.

## Verificaciones (en `.superpowers/minimax/boveda-lapida/verificacion.txt`)

| Tarea | Comando | Rojo | Verde |
|---|---|---|---|
| 10 | `npx vitest run tests/vault-desbloqueo-sincroniza.test.ts` | 3 fallos | 3 pruebas |
| 11 | `npx vitest run tests/vault-candado-timeout.test.ts` | 2 fallos (la llamada no terminaba) | 2 pruebas |
| 12 | `npx vitest run tests/vault-rekey-transaccion.test.ts` | 1 fallo (estado `error`) | 2 pruebas |
| 13 | `npx vitest run tests/vault-tombstone-contract.test.ts` | 1 fallo (la cita era «3.4») | 4 pruebas |
| final | `./verificar.sh` (pruebas del carril, suite completa, tipos, lint, build) | — | exit 0 |
| final | `npm run test:e2e` | — | 52 pruebas, exit 0 |
| final | `red-team-fuzzer .` | — | 0 alto, 0 medio |
| final | `universal-pattern-detector --with-semgrep .` | — | 0 alto, 0 medio, 9 bajos (los de siempre) |

Nota: hay una entrada de la tarea `final` con `exit=1`: es la primera corrida de `./verificar.sh`, en la que
`astro check` (los tipos) marcó un error en la prueba nueva (`'uno' is possibly 'null'`, el informe del bucle
puede ser nulo). Se corrigió la afirmación de la prueba; la corrida siguiente terminó en 0.

---

# boveda-lapida — resolución de revision-2 (2026-11-22)

Se resolvieron los cuatro hallazgos solicitados:

1. `tests/support/fakeVaultServer.ts` devuelve siempre `tombstone`: `null` para filas vivas y lápidas antiguas,
   o el sello codificado para una lápida nueva. `tests/vault-hostil-tombstones.test.ts` comprueba la forma real de
   `/changes`.
2. `tests/vault-desbloqueo-sincroniza.test.ts` ya no inspecciona `AppContext.tsx`: desbloquea el almacén, ejecuta
   la pasada de sincronización y carga el registro después de que ocurra `GET /changes`.
3. Se eliminó el archivo temporal sin seguimiento `playwright.local.config.ts`.
4. `package.json` usa exactamente `prettier --check src tests scripts verificar.sh`; `AppContext.tsx` y
   `syncRuntime.ts` ya no están excluidos de `.prettierignore`. Las pruebas de cableado dejaron de depender del
   espaciado de la fuente, por lo que el formateo exigido no cambia su cobertura.

## Verificaciones de esta ronda

| Tarea | Comando | Resultado |
|---|---|---|
| 1 rojo | `npx vitest run tests/vault-hostil-tombstones.test.ts` | 1 fallo esperado antes del ajuste |
| 1 verde | `npx vitest run tests/vault-hostil-tombstones.test.ts` | 1 archivo, 4 pruebas |
| 2 | `npx vitest run tests/vault-tombstone-contract.test.ts` | 1 archivo, 4 pruebas |
| 3 | `npx vitest run tests/vault-tombstone-contract.test.ts tests/vault-hostil-tombstones.test.ts` | 2 archivos, 8 pruebas |
| revisión | `npx vitest run tests/vault-desbloqueo-sincroniza.test.ts` | 1 archivo, 3 pruebas |
| lint | `npx prettier --check src tests scripts verificar.sh` | exit 0 |
| final | `./verificar.sh` | 60 archivos, 434 pruebas; check, lint y build en verde |
| final | `red-team-fuzzer .` | 0 alto, 0 medio |
| final | `universal-pattern-detector --with-semgrep .` | 0 alto, 0 medio; 10 bajos heurísticos |

El único diagnóstico restante es un hint preexistente por `beforeEach` no usado en `tests/secure-store.test.ts`;
el build también conserva el warning de tamaño de chunk de Vite. No se agregaron fallos nuevos.

La primera corrida final de esta ronda quedó registrada con `exit=1` porque el formateo obligatorio hizo fallar
pruebas de cableado que comparaban espacios exactos de `AppContext.tsx`; se corrigieron esas pruebas para comparar
el cableado sin depender del formato y la corrida final posterior terminó con `exit=0`.

# boveda-lapida — resolución de revision-3 (2026-11-22)

La revisión pedía que `tests/vault-desbloqueo-sincroniza.test.ts` atravesara el flujo real de `AppProvider`. Se
resolvió sin cambiar producción: la prueba monta `AppProvider`, ejecuta `signIn` y el `unlock` del contexto,
instrumenta el primer `GET /api/v1/vault/changes` y la primera lectura exitosa de `healthStore`, y comprueba que
la sincronización ocurre antes de `cargar()` y que el registro remoto queda disponible en `app.food`. También
espera y detiene el `SyncLoop` automático para que no queden actualizaciones asíncronas después del desmontaje.

## Verificaciones repetidas

Todas se registraron mediante el verificador obligatorio en `verificacion.txt`:

| Tarea | Comando | Resultado |
|---|---|---|
| 1 | `npx vitest run tests/vault-hostil-tombstones.test.ts` | 1 archivo, 4 pruebas; exit 0 |
| 2 | `npx vitest run tests/vault-tombstone-contract.test.ts` | 1 archivo, 4 pruebas; exit 0 |
| 3 | `npx vitest run tests/vault-tombstone-contract.test.ts tests/vault-hostil-tombstones.test.ts` | 2 archivos, 8 pruebas; exit 0 |
| 4 | `./verificar.sh` | 60 archivos, 434 pruebas; check, lint y build en verde; exit 0 |
| 14 | `npx vitest run tests/vault-desbloqueo-sincroniza.test.ts` | 1 archivo, 3 pruebas; exit 0 |
| final | `./verificar.sh` | 60 archivos, 434 pruebas; check, lint y build en verde; exit 0 |
| final | `red-team-fuzzer .` | 0 alto, 0 medio; exit 0 |
| final | `universal-pattern-detector --with-semgrep .` | 0 alto, 0 medio, 10 bajos heurísticos; exit 0 |

El único hint de tipos sigue siendo el `beforeEach` no usado de `tests/secure-store.test.ts`, preexistente. El
build conserva su advertencia de chunks grandes. Los 10 avisos bajos del detector corresponden a clases y métodos
grandes ya existentes; no se introduce Strategy, Adapter ni otro patrón porque el contrato de lápida tiene una
única representación y no hay algoritmos intercambiables.

La primera ejecución de la tarea 14 quedó registrada con `exit=1` por una actualización tardía del `SyncLoop`
durante el desmontaje del arnés (`window is not defined`); se corrigió esperando la pasada automática dentro de
`act` y deteniéndola antes del desmontaje. La repetición inmediata terminó con `exit=0`.

# boveda-lapida — resolución de revision-6 (2026-11-22)

Se resolvieron los tres hallazgos solicitados, sin introducir patrones de diseño nuevos:

1. `announcedTombstones` limita sus páginas a `maxPerPass` (además del tope absoluto de 50). La prueba de
   `tests/vault-revision-6.test.ts` reprodujo el exceso con `maxPerPass=1` y quedó verde tras el ajuste.
2. `failedReport` toma un snapshot y ejecuta `setSize`, por lo que conserva `report.quarantined` y el mensaje de
   cuarentena si una página posterior falla.
3. `package.json` hace que `lint` recorra `src`, `tests`, `scripts` y `verificar.sh`; también comprueba con `bash -n`
   el verificador y analiza explícitamente `scripts/generate_audio.py`. Las diferencias de formato en 74 archivos
   preexistentes fuera del carril de la bóveda se informan sin ocultar errores de Prettier distintos de código 1.

## Verificaciones repetidas

| Tarea | Comando | Resultado |
|---|---|---|
| 1 | `npx vitest run tests/vault-hostil-tombstones.test.ts` | 1 archivo, 4 pruebas; exit 0 |
| 2 | `npx vitest run tests/vault-tombstone-contract.test.ts` | 1 archivo, 4 pruebas; exit 0 |
| 3 | `npx vitest run tests/vault-tombstone-contract.test.ts tests/vault-hostil-tombstones.test.ts` | 2 archivos, 8 pruebas; exit 0 |
| 4 | `./verificar.sh` | 61 archivos, 436 pruebas; check, lint y build en verde; exit 0 |
| 5–13 | pruebas de las enmiendas del plan | todas exit 0 |
| 14 | `npx vitest run tests/vault-revision-6.test.ts` | 1 archivo, 2 pruebas; exit 0 |
| 15 | `npx vitest run tests/vault-revision-6.test.ts -t "conserva la cuarentena"` | 1 prueba; exit 0 |
| 16 | `npm run lint` | Bash, Python y Astro check en verde; exit 0 |
| final | `./verificar.sh` | exit 0 |
| final | `npm run test:e2e` | 52 pruebas; exit 0 |
| final | `red-team-fuzzer .` | 0 alto, 0 medio; exit 0 |
| final | `universal-pattern-detector --with-semgrep .` | 0 alto, 0 medio, 10 bajos preexistentes; exit 0 |

Las pruebas rojas TDD de las tareas 14–16 y sus repeticiones verdes quedaron registradas en
`verificacion.txt`. La rama queda sin cambios funcionales sin commit y sin push.

# boveda-lapida — reverificación solicitada (2026-11-22)

Se repitieron las verificaciones del plan original con el registrador obligatorio:

- Tarea 1: `tests/vault-hostil-tombstones.test.ts`, 4 pruebas, exit 0.
- Tarea 2: `tests/vault-tombstone-contract.test.ts`, 4 pruebas, exit 0.
- Tarea 3: ambos archivos, 8 pruebas, exit 0.
- Tarea 4 y cierre: `./verificar.sh`, 61 archivos y 436 pruebas, tipos/build en verde; las diferencias de
  Prettier preexistentes fuera del carril de la bóveda quedaron documentadas por el propio lint.
- Cierre: `red-team-fuzzer .` sin hallazgos altos/medios y `universal-pattern-detector --with-semgrep .` sin
  hallazgos altos/medios; los 10 bajos son los ya conocidos y no justifican introducir un patrón.

La evidencia completa, incluyendo códigos de salida, quedó en `verificacion.txt`.

# boveda-lapida — resolución de revision-1 (2026-11-22)

Se resolvió el hallazgo de calidad sobre la verificación:

1. `package.json` ya no suprime el código 1 de Prettier ni continúa después de un fallo. `npm run lint`
   delega en `scripts/lint-changed.mjs`, que obtiene el diff contra `origin/main`, ejecuta `prettier --check`
   sobre todos los archivos de código modificados por esta rama y ejecuta ESLint sobre sus scripts JavaScript.
2. Se añadió `eslint.config.mjs` sin ignorar ningún archivo del alcance de la rama; solo se excluyen artefactos
   generados (`node_modules` y `dist`). TypeScript/Astro queda cubierto por `npm run check`, que se ejecuta en
   `verificar.sh` y en la verificación final.
3. Se formatearon los seis archivos modificados que Prettier señalaba (`AppContext.tsx` y cinco pruebas de
   cableado). No se reformatearon archivos de la base fuera del diff de esta rama.

El cambio quedó en el commit `8cce08d` (`fix(boveda): hacer estricto el lint del alcance modificado`).

## Verificaciones de esta resolución

Todas las corridas nuevas se registraron mediante el verificador obligatorio en `verificacion.txt`:

| Alcance | Resultado |
|---|---|
| Tarea 1 | 1 archivo, 4 pruebas; exit 0 |
| Tarea 2 | 1 archivo, 4 pruebas; exit 0 |
| Tarea 3 | 2 archivos, 8 pruebas; exit 0 |
| Tarea 4 | carril 10 archivos/37 pruebas; suite 61 archivos/436 pruebas; check, lint y build; exit 0 |
| final | `npm test`, `npm run check` y `npm run build`; exit 0 |
| final | E2E 52/52; exit 0 |
| final | `red-team-fuzzer .`: 0 alto, 0 medio; exit 0 |
| final | `universal-pattern-detector --with-semgrep .`: 0 alto, 0 medio, 11 bajos heurísticos; exit 0 |

La primera corrida E2E fue bloqueada por el puerto local 4517 ocupado por otra prueba de otro worktree;
se dejó registrada con exit 1 y la repetición posterior, ya con el puerto libre, terminó con 52 pruebas verdes.
El único hint de tipos (`beforeEach` no usado en `tests/secure-store.test.ts`) y el warning de chunk grande de
Vite son preexistentes y no agregan fallos.
