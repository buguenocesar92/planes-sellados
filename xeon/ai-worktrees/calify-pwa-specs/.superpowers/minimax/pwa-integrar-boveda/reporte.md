# pwa-integrar-boveda — informe de construcción

Rama `bugfix/minimax-pwa-integrar-boveda` (base `14ef9ab`, la de `origin/feature/claude-integracion-20261121`).
Commits: `c8e790d` (fusión de la lápida), `92fbc94` (fusión de los avisos), `4ce6027` y `38cf93e` (tarea 3),
`280a13a` y `14b972d` (ronda de corrección).

## Qué se hizo

- **Tarea 1 y 2** (fusiones): hechas y verificadas en la corrida anterior; la evidencia está en
  `verificacion.txt` (tareas 1 y 2 en verde).
- **Tarea 3** (contrato de la prueba de borrado contra el API del PR #32): el test de contrato
  `tests/vault-lapida-contrato-api.test.ts` y el servidor falso `tests/support/fakeVaultServer.ts`
  configurado como el API real.
- **Ronda de corrección** (lo que pidió `revision-1.md`): el lint mide contra la base de la
  integración y corre en verde, y el `npm ci` del `package-lock.json` resultante queda registrado.

## Tres diferencias entre el servidor falso y el API (PR #32, `calify-fit-api`)

El servidor falso respondía distinto que el API: la suite podía pasar mientras la PWA fallaba contra
el API de verdad. Las tres diferencias están en el API de la rama `feature/minimax-boveda-lapida-api`:

1. **La forma de la prueba de borrado no se comprobaba.** El API solo admite base64 canónico que
   decodifique a la forma de un registro sellado (`0x01`, de 30 a 512 bytes) y responde
   `422 invalid_tombstone` sin borrar nada
   (`app/Support/Calify/Vault/OpaqueFormat.php:80`, `app/Http/Controllers/Api/V1/VaultRecordController.php:132`).
   El falso guardaba cualquier texto.
2. **Borrar lo ya borrado.** El falso respondía `410 record_deleted`; el API devuelve el registro como
   está (`200`), sin tocar la fila ni reemplazar la prueba guardada
   (`app/Support/Calify/Vault/VaultStore.php`, `deleteRecord`: `if ($record->isDeleted()) return $record;`).
   El `410` del API es el del `GET` de un registro borrado, no el del `DELETE`.
3. **La clave `tombstone` en `changes`.** El API la manda en toda fila (`VaultRecordData::fromModel`),
   en null en las vigentes; el falso solo la mandaba en las borradas.

## Tests que hubo que ajustar (y por qué)

Los tests siguientes codificaban el contrato viejo del servidor falso; con el contrato del API su
expectación era otra. Se ajustaron al del API, sin tocar el código de la PWA:

- `tests/vault-hostil-tombstones.test.ts`: la clave `tombstone` viaja siempre (null en las vivas).
- `tests/vault-lapida-enmiendas.test.ts` (tres casos): el `DELETE` de lo ya borrado lo confirma el API
  con `200`, así que el dispositivo da por cumplida su intención de borrar en vez de dejarla en
  cuarentena. La propiedad de seguridad que sí se mantiene se comprueba en el camino de descarga: un
  borrado remoto **sin firma** no borra en los demás dispositivos (queda en cuarentena), y la prueba
  que el API conserva es la que no tiene firma.

Además, el caso del tercer dispositivo mezclaba claves con identificadores (el orden de subida de los
registros es aleatorio porque el identificador es un UUID): ahora borra un registro cada vez y toma el
identificador de lo que el servidor dice que quedó borrado.

**Lo que NO se tocó**: el cliente de sincronización. Con el API real, la rama `error.status === 410`
del `DELETE` (`src/services/vault/syncClient.ts:483`) queda como camino defensivo: el `410` del API
llega por el `getRecord` que sigue a un `412` (`syncClient.ts:502`), y ese caso sí está cubierto.

## Ronda de corrección: los dos hallazgos de `revision-1.md`

### 1. El lint medía contra la base equivocada y ESLint nunca corría

**Qué pasaba**: `scripts/lint-changed.mjs` tomaba `git merge-base origin/main HEAD`, así que el
alcance del lint incluía los 67 archivos que la rama de integración ya traía. Entre ellos está
`src/layouts/AppLayout.astro`, que Prettier no puede analizar (no está instalado
`prettier-plugin-astro`): Prettier salía con código 2 y la línea siguiente —ESLint— nunca llegaba a
ejecutarse en toda la corrida.

**Qué se hizo** (`280a13a`):

- La base de comparación es ahora la rama de integración: `git merge-base <ref> HEAD`, probando
  `LINT_BASE` (para fijarla a mano), `origin/feature/claude-integracion-20261121`,
  `feature/claude-integracion-20261121` y, como último recurso, `origin/main`. Con la integración
  presente la base es `14ef9ab`.
- Los `.astro` quedan fuera de la lista de Prettier mientras no haya `prettier-plugin-astro`
  instalado (el script lo comprueba); si algún día se instala, vuelven a entrar.
- El alcance son los **49** archivos que la rama agrega o modifica contra `14ef9ab`: 49 con Prettier
  y 47 con ESLint. Los dos passes corren siempre: si Prettier falla, el script falla, y si no, sigue
  con ESLint.

**El formato heredado**: las ramas fusionadas traen una configuración de Prettier (`singleQuote`,
`printWidth: 1000`) que el repositorio no cumple: el repositorio escribe en un estilo denso
(`src/components/views/Goals.tsx` son 78 líneas; con Prettier serían 584). Trece de los archivos que
la rama hereda en ese estilo **no** cumplen la regla y reformatearlos es una pasada propia del
repositorio, fuera del alcance de esta rama. Se listan en `.prettierignore` (mismo mecanismo y mismo
sentido que usó la rama de la lápida), con el encabezado que lo explica. Lo que la rama agregue o
modifique sí se revisa con Prettier y con ESLint.

**`lint:cuenta`**: los cinco archivos de la cuenta que revisaba el lint heredado (`src/services/account.ts`,
`src/components/AccountDeleteDialog.tsx`, `tests/account.test.ts`, `tests/account-ui-cableado.test.ts`,
`e2e/cuenta-derechos.e2e.ts`) tampoco cumplen esa configuración de Prettier y esta rama no los toca.
La comprobación pasa a ESLint sobre esos mismos cinco archivos: sigue siendo una comprobación real
sobre el carril de la cuenta (encuentra variables sin usar, constantes, promesas perdidas) y sale en
verde. Con Prettier sería una comprobación vacía: para pasarla en verde habría que listar esos cinco
archivos en `.prettierignore`, como los heredados, y Prettier no revisaría nada.

### 2. Faltaba el `npm ci` del `package-lock.json` resultante

La tarea 1 del plan exige comprobar que, tras regenerar el `package-lock.json`, `npm ci` sale 0.
Ahora está registrado: `npm ci --no-audit --no-fund` (los mismos flags que usa el CI del repositorio)
sale con **exit 0** y reinstala 572 paquetes desde el lockfile.

### Además: el contrato de la lápida entra al carril de pruebas

`verificar.sh` listaba en `pruebas_boveda` las pruebas de la lápida pero no el contrato contra el API
real: era la prueba que fija la forma del servidor falso, así que el carril la cubría y podía dar por
verde un servidor con otra forma. `14b972d` la agrega.

## Verificación (todo en `verificacion.txt`, con el código de salida real)

| Comando | Resultado |
| --- | --- |
| `npm ci --no-audit --no-fund` (tarea 1) | **exit 0** — 572 paquetes desde el lockfile |
| `node scripts/lint-changed.mjs` | **exit 0** — 49 archivos con Prettier, 47 con ESLint, base `14ef9ab` |
| `npx prettier --check <los 49 archivos tocados>` | **exit 0** |
| `npx eslint --config eslint.config.mjs <los 47 tocados>` | **exit 0** |
| `npm run lint:cuenta` | **exit 0** |
| `npx prettier --check <los 4 archivos de la tarea 3> && npx eslint <los mismos>` | **exit 0** |
| `npx vitest run <carril de la bóveda>` (11 archivos) | **exit 0** — 44 pruebas |
| `./verificar.sh green` (cadena completa, corrida sola) | **exit 0** — carril + suite + tipos + lint + build |
| `npm test -- --maxWorkers=4` | **exit 0** — 84 archivos, 649 pruebas, 1 omitida |
| `npm run check` | **exit 0** — 0 errores, 2 avisos |
| `npm run build` | **exit 0** |
| `E2E_PORT=4521 npx playwright test` | exit 0 — 114 pruebas (incluye `boveda.e2e.ts` y el tema claro) |
| `red-team-fuzzer .` | exit 0 — 0 alto, 1 medio (en un `plan.md` de otra tarea, no es código) |
| `universal-pattern-detector --with-semgrep .` | exit 0 — 0 alto, 0 medio, 17 bajos (preexistentes) |
| `git merge-base --is-ancestor` de las dos ramas fusionadas | exit 0 (las dos quedan contenidas) |
| `npx vitest run tests/vault-lapida-contrato-api.test.ts` (rojo antes del código) | exit 1 (rojo registrado) |

### Una corrida en rojo que no es del código

`./verificar.sh green` aparece una vez con **exit 1** en `verificacion.txt`. No es un fallo de la
rama: en esa corrida el host estaba saturado (load average 227, con tres máquinas QEMU del CI y
otras sesiones corriendo) y Vitest, que lanza un worker por núcleo (72 en esta máquina), dejó los
tests sin schedular: todos agotaron el tiempo de espera de 60 s. Con cuatro workers la misma suite
pasa en 77 s (`npm test -- --maxWorkers=4`, exit 0), y el archivo suelto que fallaba pasa en 6,4 s.

La cadena completa se volvió a correr sola, con el host descargado (load 14): **exit 0**
(`verificar.sh green`, la última entrada del archivo). Los pasos que encadena quedan registrados
aparte y en verde en esta ronda.

## Fuera de alcance respetado

- El API (PR #32) y su despliegue, y el push/PR/fusión con la rama de integración: no se tocaron.
- No se reformateó ningún archivo heredado: la pasada de formato del repositorio es aparte, y
  reformatear 13 archivos en estilo denso (uno de ellos de 78 a 584 líneas) ensuciaría el diff que
  el arquitecto va a fusionar con la rama de integración.
- No hay `bloqueo.md`: el plan se cumple entero.
