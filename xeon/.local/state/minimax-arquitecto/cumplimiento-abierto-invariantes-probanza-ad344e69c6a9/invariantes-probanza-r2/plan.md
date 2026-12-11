# Plan invariantes-probanza-r2 (carril K1, ronda r2): invariantes y defectos del MVP de origen como tests de regresión de la bitácora

Repo `Hefesto-spa/cumplimiento-abierto` (remoto `origin`) · rama **nueva** `feature/invariantes-probanza-r2`, creada desde
`origin/develop` @ `41dfbb4`, publicada como `feature/regresiones-bitacora` · worktree del arquitecto `/home/cesar/ai-worktrees/cumplimiento-abierto-invariantes-probanza`
(queda en su rama vieja `feature/invariantes-probanza`, que no se borra, no se reescribe y no se publica).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Ronda r2 (10-dic): qué cambió respecto del plan `invariantes-probanza` y por qué

El plan `invariantes-probanza` se selló el 1-dic sobre `184d6f5` (estado: `base.txt = ec7fa71`; la única crítica
registrada fue `criticar deepseek enfriamiento`) y nunca se construyó. Medido hoy, 10-dic:

1. **La base cambió.** C1 entró a `develop` como commits nuevos (PR #2, merge `41dfbb4`; release #3). La rama vieja
   quedó 23 commits detrás y 25 adelante (`git rev-list --left-right --count origin/develop...HEAD` → `23 25`), y
   `git cherry origin/develop HEAD` marca con `-` los commits de C1, ya integrados con otro hash. Por eso r2 **no**
   reaprovecha la rama: construye sobre una rama nueva desde `origin/develop` (sin `reset --hard`, sin rebase de la
   vieja, sin force-push).
2. **Lo que este carril prueba no cambió.** `git diff --stat 184d6f5 origin/develop -- privado/sala-limpia
   tests/Pest.php phpunit.xml phpstan.neon composer.json composer.lock src/Canonico src/Bitacora/AsientoNuevo.php
   src/Bitacora/Eslabon.php src/Bitacora/Bitacora.php` sale **vacío**: las líneas del Diagnóstico y los `sed` de los
   rojos (comprobados a mano por la crítica de Opus del 1-dic) siguen valiendo tal cual. Los helpers globales de `develop` se listan **solo para no chocar de nombre**: los
   tests de este plan no los usan y definen sus propios `regresion*` para no depender del orden de carga. Siguen en
   `develop` con el mismo nombre: `filaDeAsiento`, `instantaneaDeTablas`,
   `rechazaSinCambios`, `conexionDeBitacora`, `H1`, `H2` (`tests/Integracion/Bitacora/InmutabilidadEnBaseTest.php:18-67`)
   y `vectoresDelDominio`, `asientosDeVectores`, `mensajeDeAsiento`, `anidarMapas` (`tests/Unidad/Bitacora/DominioTest.php:17-53`);
   además los `verif*` de `tests/Integracion/Bitacora/VerificarCadenaTest.php` (`verifVerificador`, `verifSembrar`,
   `verifEsperado`, `verifInsertarAsiento`, `verifFila` y las constantes `VERIF_INSTANTE`, `VERIF_HASH_FALSO`).
   Ningún test de `develop` declara una función `regresion*` (`git grep "function regresion" origin/develop -- tests`
   vacío) ni un archivo con los nombres nuevos de este plan. `git grep -i -e probanza -e "verificador\.mjs" -e
   "salida-auditada" origin/develop -- tests src` también sale vacío.
3. **C1 ya está completo en la base:** existen `src/Bitacora/BitacoraEnBase.php`, `VerificadorDeCadena.php`,
   `MotivoDeRotura.php`, `Consola/VerificarBitacora.php` y `Eventos/CadenaRota.php`. **R12 y R13 dejan de ser
   pendientes**: los cubre `tests/Integracion/Bitacora/VerificarCadenaTest.php:93-111` («detecta un asiento editado»:
   el asiento 4 editado en seis columnas ⇒ `verifEsperado('inquilino-a', false, 3, 4, MotivoDeRotura::HashNoCoincide)`)
   y `:177-192` («detecta el asiento que falta», caso «el del medio» ⇒ secuencia 4, `falta_asiento`). K1 no los
   duplica: salen de `PendientesTest.php`, que pasa de 30 a **28** `todo`.
4. **Los planes ya no se versionan** (`20b82f7`, «Higiene: los planes internos no se versionan»: `.gitignore` agrega
   `/.superpowers/`). El plan r2 vive sin commitear en el worktree; el orquestador lo **copia** al clon (paso 2) y el
   cierre compara el plan del clon con el sellado por `sha256sum`, no por `git diff`.
5. **DCO obligatorio en CI** (`.github/workflows/ci.yml:57-69`, job `dco`: `bin/comprobar-dco "origin/${BASE}..HEAD"`):
   todo commit del constructor lleva `Signed-off-by` (`git commit -s`).
6. **Publicación.** Ahora hay remoto y el carril publica: tras `revisar` con salida 0, el orquestador empuja
   `feature/invariantes-probanza-r2`, abre la PR a `develop` y espera la CI (incluida la matriz `mariadb`/`pgsql`,
   `ci.yml:79-128`). **No fusiona**: zona sensible (bitácora y datos de consentimiento), queda «pendiente
   confirmación de otra casa».
7. **Dependencias con los carriles hermanos.** Con `auditoria-triggers-caja` (CA-1..CA-3) **no hay dependencia**: K1
   no toca `SentenciasPgsql.php`, `caja.sh`, `caja.bats` ni `src/`, y su caja se toma fija de la base (paso 1), no de la
   rama de ese carril. Si CA-1 llega antes a `develop`, R07-R09 siguen valiendo porque fijan el comportamiento de los
   triggers, no su SQL; la PR se pone al día con un merge de `develop` en otra ronda si hace falta. Con K2
   (`salida-consentida`) la relación es solo de texto: las notas de R28-R31, R34, R36, R37 y R39 nombran tests de K2;
   si K2 los renombra, se corrige la nota en otra ronda, sin bloquear K1.

### Objeciones de la crítica de Opus (1-dic) y cómo quedan en r2

- **B1** (la caja no acepta el worktree) → resuelta en r1 con el clon desechable bajo `~/Dev/personal/_cajas/`; r2 la
  mantiene y la adapta a la base nueva (pasos 1, 2 y 7).
- **M1** (verdes vacíos en R01, R02, R04, R10) → resuelta en r1 con rojos por mutación; r2 no la toca (el código
  mutado no cambió, punto 2).
- **M2** (`tee | grep -q` con `pipefail`) → resuelta en r1; r2 solo cambia `30 todos` por `28 todos`.
- **M3** (roles globales entre carriles) → el candado común `flock ~/.local/share/cumplimiento-motores/motores.lock` sigue igual.
- **M4** (coherencia con K2) → igual que en r1; R12-R13 salen además por el punto 3.

## Motores (solo orquestador; no concede Docker al constructor)

Solo para el **orquestador**, fuera de la caja y nunca dentro del constructor:
`docker compose -f ~/Dev/personal/cumplimiento-abierto/docker-compose.pruebas.yml up -d` (idempotente; los motores los
comparten los carriles `auditoria-triggers-caja`, K1 y K2). **Prohibido** `down`, `rm`, `stop`, `restart`, `inspect`,
`exec`, `logs`, `ps` y cualquier otro subcomando, archivo de compose o proyecto. El constructor **no** usa docker.


**Crítica de zona sensible: Opus solo lectura, 1-dic, CAMBIOS aplicados (ver critica-opus.md).** B1 (la caja no
acepta el worktree) → procedimiento común de clon desechable bajo `~/Dev/personal/_cajas/` con el constructor
dentro de la caja; M1 → rojo demostrado por mutación para R01, R02, R04 y R10 (R10 reescrito: ya no compara la
cadena consigo misma como única prueba); M2 → verificación de la Tarea 4 sin `pipefail` con `tee | grep -q`; M3 →
candado común de motores; M4 → coherencia con K2 (R27-R34 apuntan a K2, R36 sin `Http::assertNothingSent`, ningún
escenario guarda huella del texto enviado, R39 reescrito).

Entradas (sin cambios en r2): diagnóstico `~/Dev/reports/personal/probanza-a-nucleo-diagnostico-20261201.md` (§B.1, §C, §F carril K1);
spec del módulo `feature/cumplimiento-spec` de hefesto-scaffold, `docs/superpowers/specs/2026-11-29-modulo-cumplimiento-design.md`
(commit `d14f2514`: §3.1, §3.2 :79-81, §6.1 :311-313, §6.2, §8, §10, criterios 7, 10-12, 16); auditoría
`~/Dev/reports/personal/auditoria-hefesto-cumplimiento-abierto-20261201.md` (CA-4, solo para usar referencias opacas).

**Decisión de César (1-dic):** el MVP de origen se porta como **ideas y tests, no como código**; `mesa/` queda fuera;
Merkle después; el núcleo abierto tendrá su propio contrato de cifrado. Este carril **solo escribe tests** (y una
clase de datos de prueba en `tests/Soporte/`). No toca `src/`, `database/`, `config/`, `tests/Pest.php`, la caja ni
los archivos del carril paralelo `fix/auditoria-triggers-caja` (`SentenciasPgsql.php`, `caja.sh`, `caja.bats`).

**Sala limpia.** La construcción corre dentro de la caja de C0, sobre un clon desechable
`~/Dev/personal/_cajas/invariantes-probanza-r2` (la caja rechaza el worktree, `caja.sh:29-30`; ver «Procedimiento del
orquestador»). Adentro no existen `~/Dev` ni `~/ai-worktrees`: el constructor **no puede abrir** el repo de origen
ni ningún archivo fuera del clon. El contrato es este plan: todo caso
está escrito aquí. **Ningún archivo del árbol (tests, comentarios, notas de `todo`, commits) nombra el repo de
origen ni cita sus rutas:** el árbol público no puede apuntar a una fuente privada (spec §3.3 punto 2, §4.3). La
trazabilidad origen ↔ test vive solo en este plan, por el identificador `Rnn` con que empieza el nombre de cada test.
Por eso el criterio de K1 del diagnóstico («`pest --filter=Probanza`») se cumple con `pest --group=regresiones`.

## Diagnóstico

### Qué hay en la base `41dfbb4` (`origin/develop`, 10-dic)

- C1 está **completo** en esta base (ver «Ronda r2», punto 3). Lo que sigue era el estado en `184d6f5` y se conserva
  como contexto de r1: «Tareas 1-3 integradas (forma canónica, dominio, tablas y triggers). **No existían**
  `BitacoraEnBase` (C1 Tarea 4), `VerificadorDeCadena`/`MotivoDeRotura` (C1 Tarea 5) ni el comando (C1 Tarea 6).
  Las copias sin commitear del checkout principal (`src/Bitacora/BitacoraEnBase.php`, `tests/Soporte/Cadenas.php`
  modificado, etc.) son trabajo ajeno en curso: **no son base** y no se usan.» En r2 eso ya no aplica: las piezas están en `develop` y la base es `origin/develop`.
- Piezas presentes que este carril prueba:
  - `src/Canonico/FormaCanonica.php:33-38` solo admite entero, cadena y arreglo (rechaza flotante, `null`, `bool`);
    `:98-105` ordena las claves por bytes.
  - `src/Bitacora/AsientoNuevo.php:27-32` constructor `(tipo, actor, objeto, metadatos)`: quien asienta no da
    secuencia, enlace, hash ni instante; `:36-41` actor y objeto obligatorios con `REFERENCIA_OPACA` (`:16`);
    `:125-141` lista blanca de valores (`CODIGO`, `HUELLA`, `REFERENCIA`, ≤6 dígitos, sin 16 hex seguidos).
  - `src/Bitacora/Bitacora.php:9` `asentar(Inquilino, AsientoNuevo): Asiento`.
  - `src/Bitacora/Eslabon.php:13-16` `hash = sha256(anterior . "\n" . canonico)`.
  - Triggers (plan C1 §Inmutabilidad, tabla de ocho): `bitacora_asientos_bi` exige enlazar con la cabeza de su
    inquilino (`secuencia - 1`, `hash_anterior`); `bitacora_cabezas_bu` exige que la cabeza avance a un asiento que
    existe con ese hash; `_bu`/`_bd` de asientos rechazan `UPDATE`/`DELETE`. Mensajes en
    `src/Bitacora/Base/MensajesDeTrigger.php`.
- Modelos de test que se siguen: `tests/Unidad/Bitacora/DominioTest.php` (unidad pura, `it()->with()`, helper con
  `try/catch` que devuelve el mensaje) y `tests/Integracion/Bitacora/InmutabilidadEnBaseTest.php` (inserciones por
  `DB::table`, `rechazaSinCambios` con instantánea antes/después, `DatabaseMigrations` desde `tests/Pest.php:9`).
- Pest `v4.7.8` (`composer.lock`), PHP `^8.4`, PHPStan nivel 8 **sobre `tests/` también** (`phpstan.neon:7-10`):
  ningún test puede nombrar clases que aún no existen. Por eso los pendientes se escriben como
  `it('…')->todo(note: …)` **sin cuerpo** (Pest los informa como `todo`, nunca como verdes).
- `phpunit.xml` tiene `failOnRisky="true"`; las corridas de motor usan `--fail-on-skipped` (plan C1) y un `todo` es
  un `skip` interno de Pest: **todos los `todo` van en `tests/Unidad/`**, nunca en `tests/Integracion/`.
- Pest carga los archivos de test en el mismo proceso: funciones y constantes globales de un test son globales.
  Ya existen `filaDeAsiento`, `instantaneaDeTablas`, `rechazaSinCambios`, `conexionDeBitacora`, `H1`, `H2`,
  `vectoresDelDominio`, `asientosDeVectores`, `mensajeDeAsiento`, `anidarMapas`. Todo helper nuevo empieza por
  `regresion` y no se declara ninguna constante global.
- Guardia de publicación: `12.345.678-5` es relleno admitido (`herramientas/Guardia/ReglaRutValido.php:30-33`);
  correos solo `@example.com`; no escribir la marca propia.

### Defectos del origen, re-verificados en su código (solo lectura, por el arquitecto)

| Defecto | Dónde (origen) | Qué pasa |
|---|---|---|
| D1 orden | `nucleo/verificador.mjs:54-56` | el comparador es `new Date(a.occurred_at) - new Date(a.occurred_at)` (siempre 0): no ordena y la «última» acción es la última **leída**; una revocación puede quedar tapada por una restricción anterior |
| D2 sujeto | `nucleo/verificador.mjs:127` | `if (consent.subject_ref && evento.sujeto_ref && …)`: si falta la referencia en un lado, no compara y el consentimiento de una persona cubre a otra |
| D3 ancla | `nucleo/verificador.mjs:159` | `cadena.anclas[0]`: verifica contra la **primera** ancla; una cola reescrita después de ella pasa |
| D4 envío | `nucleo/salida-auditada.mjs:86-96` | solo exige un consentimiento **declarado**; la vigencia la mira el verificador después de que el texto salió |
| (D5) alcance | `nucleo/verificador.mjs:74-86` | una restricción cuyo alcance no es lista ni `'todo'` deja el consentimiento vigente (falla abierto) |

Nota: el diagnóstico cita `nucleo/ancla.mjs:101-125`; el archivo tiene 108 líneas (`comprobarAnclaje` está en `:87-108`).

### Invariantes: origen, estado en la base y test que los fija

Estados: **cumple** (test activo, verde en la base; su rojo se demuestra quitando la guarda con una mutación de
`src/` restaurada en el mismo comando: R01-R06, R10 en la Tarea 1 y R07-R09 en la Tarea 3; R11 es dato y su rojo es
la clase que falta), **sin pieza** (test `todo` con la tarea que lo activa), **en K2** (el carril
`feature/salida-consentida` lo cubre activo; aquí queda un `todo` que solo apunta allá, sin duplicar el caso). Ninguno resultó **no cumple**: la base no tiene ninguno de los cuatro defectos,
porque aún no tiene las piezas donde vivían (verificador de cobertura, ancla, salida). Lo que la base sí tiene son
las mitades de C1 de D1 y D2, que quedan fijadas con tests activos (R06, R07).

| Id | Invariante | Origen | Estado | Test |
|---|---|---|---|---|
| R01 | la forma canónica no depende del orden de claves | `tests/invariantes.test.mjs:38` | cumple | T1 |
| R02 | sin flotantes, NaN, infinito, `-0.0`, `null` ni `bool` | `tests/invariantes.test.mjs:44,48`; `nucleo/canonica.mjs:24-52` | cumple | T1 |
| R03 | metadatos: RUT, nombre propio y texto enviado se rechazan sin repetir el valor; un identificador nuevo con forma de código, conteos y listas de códigos entran; decimal no | `tests/invariantes.test.mjs:57-81`, `tests/integracion.test.mjs:65` | cumple | T1 |
| R04 | quien asienta no elige secuencia, enlace, hash ni instante | `tests/invariantes.test.mjs:140,154` | cumple | T1 |
| R05 | el hash de un asiento depende del anterior: editar y recalcular su hash obliga a reescribir toda la cola | `tests/invariantes.test.mjs:103-117` | cumple | T1 |
| R06 | todo asiento nombra su objeto (mitad C1 de D2) | D2 | cumple | T1 |
| R10 | datos del caso D3: una cola reescrita desde 4 cambia el hash de la posición 6 y deja igual el de la 3 (el eslabón sella el contenido); la comparación contra un ancla es R18 (C2) | D3; `tests/invariantes.test.mjs:302` | cumple (cálculo de dominio; la pieza `Ancla` es C2) | T1 |
| R11 | escenarios de consentimiento (casos exactos de D1, D2, D5 y veredictos) coherentes y asentables con referencias opacas | `tests/cobertura.test.mjs:34-108`; D1, D2, D5 | cumple (datos) | T2, T3 |
| R07 | en la base, un asiento no se cuelga detrás de uno anterior a la cabeza: el orden es la secuencia, no el instante (mitad C1 de D1) | D1; `tests/invariantes.test.mjs:140` | cumple | T3 |
| R08 | en la base, la cabeza no apunta a una secuencia ni a un hash que no están en la cadena | `nucleo/ancla.mjs:32-40` (`head_not_in_chain`) | cumple | T3 |
| R09 | en la base, borrar el asiento del medio y reenlazar se rechaza | `tests/invariantes.test.mjs:131,302` | cumple | T3 |
| R12-R13 | la verificación informa la secuencia exacta de un asiento editado / borrado por un administrador | `tests/invariantes.test.mjs:119,131` | **cumple en C1**: `VerificarCadenaTest.php:93-111` (editado ⇒ rota en 4, `HashNoCoincide`) y `:177-192` (borrado del medio ⇒ rota en 4, `falta_asiento`) | no se duplica (r2) |
| R14-R26 | ancla y recibo (`head_not_in_chain`, cadena vacía, recibo mínimo, reescritura completa, **D3 última ancla**, sin ancla = reescribible, registro de anclas editado, recibo sin texto, manifiesto editado, otra llave, `kid` desconocido, sin firma, tipos del manifiesto) | `nucleo/ancla.mjs:28-45,87-108`; `tests/invariantes.test.mjs:172-340`; D3 | sin pieza: **C2** | T4 |
| R27-R35 | comprobación de consentimiento vigente (cuatro veredictos con motivo, **D1**, **D2**, otra persona, finalidad, **D5**, revocación posterior a un envío, vencido, sin columna de estado) | `nucleo/verificador.mjs:26-148`; `tests/cobertura.test.mjs:34-177`; criterio 16 | **en K2** el evaluador puro: R28-R31 y R34 (`EvaluadorDeConsentimientoTest`); sin pieza **C4**: R27 sobre los escenarios, R32 (D5, K2 no modela la restricción), R33, R35 y la consulta respaldada por la cadena | T4 |
| R36-R39 | salida a terceros (**D4** comprobación antes del envío, sin consentimiento no sale, veto sin llamada, el asiento de salida sin texto, recibo ni huella de la carga) | `nucleo/salida-auditada.mjs:86-110`; `tests/integracion.test.mjs:65-100,180` | **en K2** R36, R37 y R39 (`SalidaATerceros`, con el contrato `TransporteDeSalida` y su doble); R38 espera el redactor de **C10** | T4 |
| R40-R41 | evidencia de escáner: hallazgo que sigue abierto bloquea; gravedad desconocida bloquea | `puerta/verificador.mjs:139,146` | sin pieza: **C5** | T4 |

Hallazgo para C4 (no se resuelve aquí): **una fecha de vencimiento no cabe en los metadatos** (`2027-01-01` tiene 8
dígitos y la lista blanca admite ≤6, `AsientoNuevo.php:140`). Por eso los escenarios no traen el caso «vencido»; R34
queda pendiente con esa nota y la forma de modelar el vencimiento es decisión del plan de C4. (K2 evalúa un `vence`
en `HechoDeConsentimiento`, pero no lo asienta: el problema sigue abierto para C4.)

**Coherencia con K2 (`feature/salida-consentida`, plan en `99f4e45`).** K2 cubre activos, contra
`EvaluadorDeConsentimiento` y `SalidaATerceros`, los casos de orden por secuencia, titular ausente o ajeno,
finalidad y vencimiento (evaluador), y la salida sin consentimiento vigente, sin envío y sin datos en el asiento.
K1 **no los duplica**: sus `todo` R28-R31, R34, R36, R37 y R39 solo apuntan al test de K2. K2 reemplazó
`Http::fake()`/`assertNothingSent()` por el contrato `TransporteDeSalida` con un doble que registra (sin
`illuminate/http`, `FronteraTest`), y prohíbe guardar cualquier huella de la carga (un `sha256` de un RUT se revierte
por fuerza bruta): ningún escenario de K1 asienta una huella del texto enviado.

Referencias de persona: siempre opacas con forma ULID (`persona:01JEKD4M8Q2V7X9B3N5R6T8W0Y`), como pide §6.1 y
CA-4. Corregir CA-4 (endurecer `REFERENCIA_OPACA`) **no** es de este carril; los tests ya usan la forma que quedará.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** El carril solo agrega tests y una clase de datos de prueba
  (arreglos literales); no hay variantes de comportamiento ni acoplamiento que desacoplar.

## Procedimiento del orquestador: clon desechable, caja, bases y candado (común a `auditoria-triggers-caja`, K1 y K2)

Lo hace el orquestador, **nunca el constructor**, y no se commitea. El texto es el mismo en los tres planes; cambian
`SLUG`, `RAMA`, `WT` y la base (el paso 5 tiene una excepción solo en `auditoria-triggers-caja`).

**Por qué.** `caja.sh:29-30` exige un repo bajo `~/Dev` con `.git` directorio, y los worktrees de los carriles no
cumplen (viven en `~/ai-worktrees` y su `.git` es un archivo). La construcción corre sobre un clon desechable bajo
`~/Dev/personal/_cajas/`: el `.git` del worktree nunca se monta ni lo toca el constructor, el anfitrión no corre git
sobre un árbol con una caja viva (eso cierra la ventana de CA-2 durante la ejecución) y, dentro de la caja, `~/Dev` y
`~/ai-worktrees` no existen (`PROHIBIDAS`, `caja.sh:17`): el repo de origen privado no se puede abrir.

**Hechos del entorno comprobados por el arquitecto el 1-dic** (condicionan el procedimiento):
- bwrap anidado no funciona en este anfitrión (`bwrap: No permissions to create a new namespace…`).
- Dentro de la caja no hay bus de usuario de systemd (`systemd-run --user` sale 1: `$DBUS_SESSION_BUS_ADDRESS and
  $XDG_RUNTIME_DIR not defined`), así que `~/bin/carga-segura` no puede abrir su scope adentro. Abrirle el bus a la
  caja sería una salida de la caja (`systemd-run --user` ejecuta en el anfitrión): **no se hace**. En un carril que
  construye en caja, la caja entera corre bajo `carga-segura` y los comandos del plan no lo llevan.
- `/tmp` de la caja es un tmpfs propio (`caja.sh:58`): un candado en `/tmp` no se comparte entre cajas ni con el
  anfitrión. El candado común vive en `~/.local/share/cumplimiento-motores/motores.lock` (fuera de `PROHIBIDAS`),
  montado `rw` en la caja.

**Variables de este carril:** `SLUG=invariantes-probanza-r2`, `RAMA=feature/invariantes-probanza-r2` (solo local), `RAMA_PUBLICA=feature/regresiones-bitacora` (la que se empuja: el árbol público no nombra el repo de origen, tampoco en el nombre de la rama ni en el «Merge pull request … from …»), `BASE=41dfbb4`,
`WT=/home/cesar/ai-worktrees/cumplimiento-abierto-invariantes-probanza`, `CLON=$HOME/Dev/personal/_cajas/$SLUG`,
`CAJA=$HOME/.local/share/cumplimiento-caja`, `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

1. **Caja fija** (una vez para los tres carriles; si `$CAJA` ya existe, comprobar con `diff` que cada archivo coincide (en `montajes.conf`, salvo la línea `rw ~/.local/share/cumplimiento-motores` que agrega este paso)
   con `git -C "$WT" show "$BASE:privado/sala-limpia/<archivo>"` y no reescribirla). Se toma de la base `$BASE` (r2:
   `41dfbb4`; la caja es idéntica a la de `184d6f5`, ver «Ronda r2», punto 2), nunca del clon: el constructor
   puede editar la caja del clon (el carril `auditoria-triggers-caja` la cambia) y no debe controlar la caja que lo encierra. `git archive`
   no sirve (`privado/` lleva `export-ignore`).
   ```bash
   mkdir -p "$CAJA" "$HOME/.local/share/cumplimiento-motores" "$HOME/Dev/personal/_cajas"
   for f in caja.sh montajes.conf entorno.conf similitud.sh similitud-excepciones.txt; do git -C "$WT" show "$BASE:privado/sala-limpia/$f" > "$CAJA/$f"; done
   chmod +x "$CAJA/caja.sh" "$CAJA/similitud.sh"
   touch "$HOME/.local/share/cumplimiento-motores/motores.lock"
   grep -qx 'rw ~/.local/share/cumplimiento-motores' "$CAJA/montajes.conf" || printf 'rw ~/.local/share/cumplimiento-motores\n' >> "$CAJA/montajes.conf"
   ```
   Lo que el lanzador del constructor necesite adentro se agrega a `$CAJA/montajes.conf` y `$CAJA/entorno.conf`,
   como en C1; `caja.sh` sigue rechazando `~/Dev`, `~/ai-worktrees`, `~/.ssh`, credenciales y variables vedadas.
2. **Rama nueva y clon desechable.** La rama r2 se crea sin tocar la rama ni el árbol del worktree (no hay checkout,
   reset ni rebase); el plan no se versiona (`20b82f7`) y se copia al clon:
   ```bash
   git -C "$WT" fetch origin develop
   test "$(git -C "$WT" rev-parse origin/develop)" = "$(git -C "$WT" rev-parse "$BASE^{commit}")"   # si develop avanzó: parar y re-diagnosticar (r3)
   git -C "$WT" branch "$RAMA" "$BASE"
   git clone --no-hardlinks --branch "$RAMA" "$WT" "$CLON"
   git -C "$CLON" remote remove origin
   mkdir -p "$CLON/.superpowers/minimax/$SLUG"
   cp "$WT/.superpowers/minimax/$SLUG/plan.md" "$CLON/.superpowers/minimax/$SLUG/plan.md"
   sha256sum "$CLON/.superpowers/minimax/$SLUG/plan.md" > "$CAJA/$SLUG.plan.sha256"   # sobrevive entre rondas y sesiones
   ( cd "$CLON/.git" && sha256sum config && find hooks info -type f -exec sha256sum {} + | sort -k2 ) > "$CAJA/$SLUG.huellas"
   ```
3. **Dependencias** del clon, en el anfitrión y antes de construir (el `composer.json` es el de la base):
   `env -C "$CLON" ~/bin/carga-segura "$SLUG-composer" -- composer install --no-interaction --prefer-dist --no-progress`
4. **Sellar desde el clon** (el estado del arquitecto se indexa por la ruta del repo):
   `ARQ_CRITICOS=opus env -C "$CLON" bash $S/claude-arquitecto.sh sellar "$SLUG"`.
5. **Construir dentro de la caja**, con la caja entera bajo `carga-segura`. El constructor es una sesión Sonnet sin
   cabeza (el equivalente de `implementador-tdd`, que como subagente correría fuera de la caja y vería `~/Dev`):
   ```bash
   # 5a. Montajes del lanzador, una vez (idempotente). La CLI es un enlace a ~/.local/share/claude/versions/…
   #     y necesita su credencial; nada más de ~/.claude (projects está vedado por caja.sh:17-18).
   for l in 'ro ~/.local/share/claude' 'ro ~/.claude/.credentials.json'; do grep -qxF "$l" "$CAJA/montajes.conf" || printf '%s\n' "$l" >> "$CAJA/montajes.conf"; done
   # entorno.conf no cambia: HOME, PATH, PHP_INI_SCAN_DIR y las CUMPLIMIENTO_PRUEBAS_* ya pasan por la lista fija
   # de caja.sh:101-103; ninguna credencial viaja por entorno.
   # 5b. Identidad de git adentro: viene de `ro ~/.gitconfig` (montajes.conf, primera línea). Comprobarla antes:
   test "$("$CAJA/caja.sh" "$CLON" -- git config user.email)" = "$(git config --global user.email)"
   # 5c. Prompt del constructor (fuera del clon, para que no quede en el árbol):
   printf '%s\n' "Eres el constructor TDD del plan sellado .superpowers/minimax/$SLUG/plan.md. Lee el plan completo y \
   ejecuta Tarea 1, 2, 3, 4 y la Tarea final en orden, con las «Reglas para el constructor» y el «Aislamiento del \
   constructor» al pie de la letra: cada --rojo y cada verde con bash $S/verificar.sh, commit por tarea con \
   git commit -s --only, nunca editar verificacion.txt, nunca docker, nunca push. Si algo no cuadra, bloqueo.md y \
   sigue con lo independiente. Si ya hay commits de una corrida anterior, revisa git log y git status y continúa \
   desde la primera tarea sin commit. Termina con un resumen por tarea." > "$CAJA/$SLUG.prompt"
   # 5d. Lanzar:
   # env -u: la caja pasa las CUMPLIMIENTO_PRUEBAS_* que encuentre (caja.sh:101-103); sin ellas, toda corrida sin
   # prefijo de motor va a SQLite (ConexionDePrueba.php:13-15) y solo las del prefijo con flock tocan un motor real.
   env -u CUMPLIMIENTO_PRUEBAS_MOTOR -u CUMPLIMIENTO_PRUEBAS_BASE -u CUMPLIMIENTO_PRUEBAS_PUERTO -u CUMPLIMIENTO_PRUEBAS_CLAVE \
     -u CUMPLIMIENTO_PRUEBAS_HOST -u CUMPLIMIENTO_PRUEBAS_USUARIO \
   ~/bin/carga-segura "$SLUG-caja" -- "$CAJA/caja.sh" "$CLON" -- \
     claude -p --model sonnet --permission-mode bypassPermissions "$(cat "$CAJA/$SLUG.prompt")" \
     > "$CLON/.superpowers/minimax/$SLUG/construccion-$(date +%Y%m%dT%H%M%S).log" 2>&1
   ```
   **Riesgo declarado de la credencial:** `ro ~/.claude/.credentials.json` deja el token OAuth al alcance del
   constructor, que corre con `bypassPermissions` y con red (la caja no usa `--unshare-net`). Se acepta porque el
   constructor necesita su credencial para funcionar y la caja ya le niega `~/Dev`, `~/.ssh`, `gh` y el resto de
   credenciales; es el mismo modelo de C1. Antes de lanzar, el orquestador comprueba que la sesión responde
   (`claude -p --model sonnet "di ok"` fuera de la caja sale 0). Como la credencial es de solo lectura, una renovación
   del token a mitad de la corrida falla: si el log de construcción muestra un error de autenticación (`401`,
   `OAuth`, `token`), es **bloqueo de entorno**, no del constructor, y se relanza el paso 5 sobre el mismo clon
   (los commits hechos se conservan; el prompt pide revisar `git log` y seguir).
   La evidencia queda válida: la caja de la base monta `rw` el estado del arquitecto de este clon
   (`caja.sh:32-33,96-98`, `~/.local/state/minimax-arquitecto/<id>`), así que `verificar.sh` escribe adentro el mismo
   `verificacion.espejo` que `revisar` lee afuera. (CA-3, en el carril hermano, lo pasa a solo lectura; este carril
   usa la caja fija de la base, paso 1.)
   El constructor nunca corre fuera de la caja. (Solo `auditoria-triggers-caja` construye sin caja: su suite usa
   bwrap y bwrap anidado no funciona aquí.)
6. **Al terminar cada ronda**, con cualquier código de salida y **antes de cualquier git del anfitrión sobre el
   clon** (si algo falla: no se corre git ahí, no se trae nada, se revisa a mano y se avisa a César):
   ```bash
   test -d "$CLON/.git" && test ! -L "$CLON/.git"
   test ! -e "$CLON/.git/commondir" && test ! -L "$CLON/.git/commondir"
   ( cd "$CLON/.git" && sha256sum config && find hooks info -type f -exec sha256sum {} + | sort -k2 ) | diff - "$CAJA/$SLUG.huellas"
   G=(git -C "$CLON" -c core.fsmonitor=false -c core.hooksPath=/dev/null)
   test -z "$("${G[@]}" ls-files --stage | awk '$1 == 160000')"
   test -z "$("${G[@]}" diff --name-only "$BASE" HEAD -- .gitmodules .gitattributes '*/.gitattributes')"
   test -z "$("${G[@]}" ls-files --others --exclude-standard -- .gitmodules .gitattributes '*/.gitattributes')"
   ```
   Sala limpia, fuera de la caja y con la copia fija (el constructor no ve la fuente). **Límite declarado:**
   `similitud.sh:36-38` solo compara `*.php|*.js|*.jsx|*.ts|*.tsx|*.sql|*.sh` y jscpd no detecta bloques entre
   lenguajes; las fuentes del origen que cita este plan son `.mjs`. Por eso son tres comprobaciones y ninguna sola
   prueba la sala limpia: (a) la de abajo contra el repo de origen, (b) la misma contra una copia de sus `.mjs`
   renombrados a `.js`, y (c) que ningún literal propio del origen aparezca en el árbol:
   ```bash
   ORIGEN=~/Dev/personal/mvp/hefesto-probanza; REF="$(mktemp -d)"
   git -C "$ORIGEN" ls-files -z -- '*.mjs' | while IFS= read -r -d '' f; do mkdir -p "$REF/$(dirname "$f")"; cp -- "$ORIGEN/$f" "$REF/${f%.mjs}.js"; done
   "$CAJA/similitud.sh" /tmp/similitud-k1-mjs "$CLON" "$REF"            # sale 0
   ! git -C "$CLON" grep -n -F -e occurred_at -e subject_ref -e sujeto_ref -e 'anclas[0]' -e comprobarAnclaje -e head_not_in_chain -- tests src   # sale 0
   rm -rf -- "$REF"
   ```
   Escáneres estáticos sobre el clon, fuera de la caja (salida 1 = hallazgo alto: vuelta al paso 5 con la corrección):
   ```bash
   env -C "$CLON" bash $S/verificar.sh "$SLUG" final 'red-team-fuzzer .'
   env -C "$CLON" bash $S/verificar.sh "$SLUG" final 'universal-pattern-detector --with-semgrep .'
   ```
   Y la comparación general:
   `"$CAJA/similitud.sh" /tmp/similitud-k1 "$CLON" ~/Dev/personal/mvp/hefesto-probanza` → sale 0 (ningún bloque
   compartido; umbral de C0).
   Después, desde el clon: `ARQUITECTO_CADENA=claude env -C "$CLON" bash $S/claude-arquitecto.sh revisar "$SLUG"`.
   **Cadena de revisión y constructor de este carril:** solo Claude (Opus revisa, Sonnet construye). Es instrucción
   expresa de César del 10-dic para la tanda de cierre, registrada en el brief del orquestador
   `/tmp/claude-1000/s/077576683779/scratchpad/brief-carril.md` (título: «solo Claude Opus + modelos baratos»; reglas:
   «Crítica y revisión SOLO con Claude… Nada de MiniMax, Codex, Copilot, Gemini ni DeepSeek» y «El código lo escribe un
   subagente implementador-tdd (Sonnet)»): manda sobre la cadena general `copilot → codex → claude…` y sobre
   `minimax-construye.sh` del CLAUDE.md global, solo para esta tanda. Como el diff es zona sensible, la aprobación de Opus no basta para fusionar: la PR queda
   abierta y en el reporte se anota **«pendiente confirmación de otra casa»** (paso obligatorio, a cargo de César;
   nunca Codex, nunca Claude otra vez: la da Gemini con `--model gemini-…` explícito o Copilot, cuando César lo
   decida). Con `revisar` en salida 4 (`APROBADO-PROVISIONAL`) no se empuja nada en este carril: se reporta.
   Salida 2 → vuelta al paso 5 sobre el mismo clon, y otra vez este paso.
7. **Cierre** (solo con salida 0 de la revisión). `git fetch` desde el clon corre `upload-pack` en él: es seguro
   porque el paso 6 comprobó su configuración.
   ```bash
   sha256sum -c "$CAJA/$SLUG.plan.sha256"
   git -C "$WT" fetch "$CLON" "$RAMA:$RAMA"   # solo avanza la rama local r2 (no está en checkout); falla si no es avance rápido
   env -C "$CLON" bin/comprobar-dco "$BASE..HEAD"   # DCO, el mismo script que la CI (ci.yml:69)
   git -C "$WT" push -u origin "$RAMA:$RAMA_PUBLICA"   # el nombre local lleva el slug; el publicado no nombra la fuente
   GH_TOKEN= gh pr create -R Hefesto-spa/cumplimiento-abierto --base develop --head "$RAMA_PUBLICA" --title "K1: invariantes del origen como tests de regresión de la bitácora" --body "<resumen; zona sensible: no fusionar hasta la confirmación de otra casa>"
   GH_TOKEN= gh pr checks "$RAMA_PUBLICA" -R Hefesto-spa/cumplimiento-abierto --watch
   env -C "$CLON" bash "$S/verificar.sh" "$SLUG" final "bash $S/ci-github.sh --repo Hefesto-spa/cumplimiento-abierto --sha $(git -C "$CLON" rev-parse HEAD)"
   # comillas dobles a propósito: $S y el SHA se expanden en el anfitrión (verificar.sh corre el comando con bash -c
   # y S no está exportada). ci-github.sh mira el estado real de cada check (un cancelado no cuenta como verde).
   find "$CLON/.superpowers/minimax/$SLUG" -maxdepth 1 -type f ! -name plan.md -exec cp -t "$WT/.superpowers/minimax/$SLUG/" {} +
   rm -rf -- "$CLON" "$CAJA/$SLUG.huellas" "$CAJA/$SLUG.plan.sha256" "$CAJA/$SLUG.prompt"
   ```
   Informe, aviso y reviews de cierre (orquestador):
   - Informe corto en `~/Dev/reports/personal/cumplimiento-abierto-invariantes-probanza-r2.md` (estado, PR, evidencia,
     «pendiente confirmación de otra casa»; nunca código ni datos).
   - `avisar-telegram "cumplimiento-abierto: invariantes-probanza-r2 aprobado (PR abierta, pendiente confirmación)"`.
   - Avisar a César de que la PR amerita `/code-review` alto y `/security-review` (zona sensible); Ultra lo lanza él.
   (`fetch "$RAMA:$RAMA"` falla si el constructor reescribió la historia; `find -type f` no copia enlaces simbólicos.
   La PR **no** se fusiona: zona sensible.)

**Motores, bases y candado.**
- Un solo proyecto de compose para todos los carriles. Si los motores no escuchan:
  `docker compose -f ~/Dev/personal/cumplimiento-abierto/docker-compose.pruebas.yml up -d` (nunca desde un worktree o
  un clon: sería otro proyecto con los mismos puertos). Los datos están en tmpfs: tras cada `up`, crear las bases de
  nuevo.
- Bases por carril (`cumplimiento_triggers`, `cumplimiento_k1`, `cumplimiento_k2`) en los dos motores, idempotente,
  desde el anfitrión:
  - `~/bin/carga-segura cumplimiento-bases-mariadb -- php -r '$p = new PDO("mysql:host=127.0.0.1;port=33906", "root", "pruebas"); foreach (["cumplimiento_triggers", "cumplimiento_k1", "cumplimiento_k2"] as $b) { $p->exec("CREATE DATABASE IF NOT EXISTS $b CHARACTER SET utf8mb4 COLLATE utf8mb4_bin"); } echo "ok\n";'`
  - `~/bin/carga-segura cumplimiento-bases-pgsql -- env PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql php -r '$p = new PDO("pgsql:host=127.0.0.1;port=35932;dbname=postgres", "postgres", "pruebas"); foreach (["cumplimiento_triggers", "cumplimiento_k1", "cumplimiento_k2"] as $b) { $q = $p->prepare("SELECT 1 FROM pg_database WHERE datname = ?"); $q->execute([$b]); if ($q->fetchColumn() === false) { $p->exec("CREATE DATABASE $b"); } } echo "ok\n";'`
- Roles: `cumpl_app`, `cumpl_rol_previo` y `cumpl_otro_admin` son constantes de `RolDeAplicacionTest.php:12-14` (no
  se configuran) y son globales del servidor en ambos motores; otra base no los aísla. Por eso **toda corrida que
  toque un motor**, en los tres carriles y también en `--rojo`, va envuelta en
  `flock ~/.local/share/cumplimiento-motores/motores.lock …`. Dependencia: C1 (checkout principal) y cualquier otro
  carril con motores tienen que tomar el mismo candado; si no, solo se serializan estos tres.
- Conexión rechazada = bloqueo de entorno (`bloqueo.md`), no se cambia el test.

**Prefijos de motor de este carril** (dentro de la caja: sin `carga-segura`, que ya envuelve la caja entera):
- MariaDB: `flock ~/.local/share/cumplimiento-motores/motores.lock env CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_k1`
- Postgres: `flock ~/.local/share/cumplimiento-motores/motores.lock env PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_k1`
- Las corridas de motor real llevan `--fail-on-skipped`.

## Reglas para el constructor

- TDD: el test del plan primero. Los tests de T1 y T3 pasan en la base (la base cumple): su **rojo se demuestra
  quitando la guarda** con el comando `--rojo` de la tarea, que muta `src/` por `sed`, corre el test y restaura con
  `git checkout -- <archivo>`. Es la **única** escritura permitida en `src/`, y se restaura en el mismo comando;
  tras cada tarea `git status --short src/` está vacío.
- Los tests se copian **tal cual**. Solo se permite `vendor/bin/pint` sobre los archivos nuevos (formato). No se
  editan este plan ni los tests para hacerlos pasar; si un test no pasa en la base o en un motor, `bloqueo.md` con
  la salida.
- Se construye dentro de la caja, sobre el clon. La caja entera ya corre bajo `carga-segura` (la pone el
  orquestador, paso 5): los comandos del plan son exactos y **no** llaman a `~/bin/carga-segura` (adentro no hay bus
  de systemd y no puede abrir su scope). Donde la sección «Aislamiento del constructor» dice «por
  `~/bin/carga-segura`», en este carril eso lo cumple el orquestador alrededor de la caja.
- Toda corrida que toca un motor (también `--rojo`) va con el comando exacto del plan: `flock` sobre
  `~/.local/share/cumplimiento-motores/motores.lock` y base `cumplimiento_k1`.
- **Prohibido** fijar, exportar o pasar variables `CARGA_*`. No tocar `.env`, `.githooks`, `tests/Pest.php`, `src/`
  (salvo la mutación restaurada), la caja ni los archivos del carril `fix/auditoria-triggers-caja`.
- No push, merge, rebase, stash ni cambio de rama. Nada de credenciales en código o logs. Ningún archivo nombra el
  repo de origen.
- Commit por tarea, en español, sin atribución a IA y **con `Signed-off-by`** (job `dco` de la CI):
  `git add -- <rutas> && git commit -s --only -m "<mensaje>" -- <rutas>`. Sin `--no-verify` ni variables `*_OMITIR`.
- Si un test del plan resulta contradictorio con la base (falla en verde sin mutación, o un rojo sale verde): **parar**,
  `bloqueo.md` con la salida literal, y seguir con las tareas independientes. No se ajusta el test ni el plan.

## Tarea 1 — Invariantes de forma canónica, lista blanca, eslabón y objeto (R01-R06, R10)

Archivo nuevo: `tests/Unidad/Regresiones/BitacoraTest.php` (unidad pura, modelo `tests/Unidad/Bitacora/DominioTest.php`).

```php
<?php

declare(strict_types=1);

use CumplimientoAbierto\Bitacora\Asiento;
use CumplimientoAbierto\Bitacora\AsientoNuevo;
use CumplimientoAbierto\Bitacora\Bitacora;
use CumplimientoAbierto\Bitacora\DatoDeBitacoraInvalido;
use CumplimientoAbierto\Bitacora\Eslabon;
use CumplimientoAbierto\Bitacora\Inquilino;
use CumplimientoAbierto\Canonico\FormaCanonica;
use CumplimientoAbierto\Canonico\ValorNoCanonico;

/**
 * @param  array<string, mixed>  $metadatos
 */
function regresionMensajeDeMetadatos(array $metadatos): string
{
    try {
        new AsientoNuevo('prueba.tipo', 'sistema:prueba', 'prueba:1', $metadatos);
    } catch (DatoDeBitacoraInvalido $e) {
        return $e->getMessage();
    }

    return '';
}

/**
 * Cadena sellada en memoria. Desde $reescribirDesde los asientos cambian de tipo: una cola reescrita.
 *
 * @return list<Asiento>
 */
function regresionCadenaEnMemoria(int $n, int $reescribirDesde = PHP_INT_MAX): array
{
    $cadena = [];
    $anterior = Eslabon::GENESIS;
    for ($i = 1; $i <= $n; $i++) {
        $tipo = $i >= $reescribirDesde ? 'prueba.reescrito' : 'prueba.original';
        $sinHash = new Asiento('inquilino-a', $i, Asiento::VERSION, '2026-01-01T00:00:00.000000Z', $tipo, 'sistema:prueba', 'prueba:'.$i, ['indice' => $i], $anterior, '');
        $hash = Eslabon::hash($anterior, $sinHash->canonico());
        $cadena[] = new Asiento('inquilino-a', $i, Asiento::VERSION, '2026-01-01T00:00:00.000000Z', $tipo, 'sistema:prueba', 'prueba:'.$i, ['indice' => $i], $anterior, $hash);
        $anterior = $hash;
    }

    return $cadena;
}

it('R01 la forma canónica no depende del orden de las claves', function (): void {
    expect(FormaCanonica::codificar(['b' => 2, 'a' => 1, 'c' => ['z' => 1, 'y' => 2]]))
        ->toBe(FormaCanonica::codificar(['c' => ['y' => 2, 'z' => 1], 'a' => 1, 'b' => 2]))
        ->toBe('{"a":1,"b":2,"c":{"y":2,"z":1}}');
})->group('regresiones');

it('R02 la forma canónica rechaza los valores sin una sola representación', function (mixed $valor): void {
    expect(fn () => FormaCanonica::codificar(['n' => $valor]))
        ->toThrow(ValorNoCanonico::class, 'forma canónica: solo se admiten cadenas, enteros y arreglos.');
})->with([
    'decimal' => [0.1],
    'NaN' => [NAN],
    'infinito' => [INF],
    'cero negativo' => [-0.0],
    'nulo' => [null],
    'booleano' => [true],
])->group('regresiones');

it('R03 los metadatos rechazan valores disfrazados de etiqueta sin repetirlos', function (array $metadatos, string $esperado, string $oculto): void {
    $mensaje = regresionMensajeDeMetadatos($metadatos);

    expect($mensaje)->toBe($esperado)->and($mensaje)->not->toContain($oculto);
})->with([
    'rut en un dato' => [['rut' => '12.345.678-5'], 'asiento: metadatos.rut no es un valor tipificado.', '12.345'],
    'nombre propio como tipo' => [['tipos' => ['Ana Pérez Soto']], 'asiento: metadatos.tipos.0 no es un valor tipificado.', 'Ana'],
    'nombre en minúsculas con espacio' => [['tipos' => ['rut', 'ana perez']], 'asiento: metadatos.tipos.1 no es un valor tipificado.', 'perez'],
    'texto enviado' => [['texto' => 'mi rut es 12.345.678-5 y mi correo es ana@example.com'], 'asiento: metadatos.texto no es un valor tipificado.', 'ana@'],
])->group('regresiones');

it('R03 un identificador nuevo con forma de código, los conteos y las listas de códigos sí entran', function (): void {
    expect(regresionMensajeDeMetadatos(['tipos' => ['rut', 'discapacidad_sensitiva_v2'], 'cantidad' => 2]))->toBe('');
})->group('regresiones');

it('R03 un conteo decimal no entra', function (): void {
    expect(regresionMensajeDeMetadatos(['cantidad' => 1.5]))->toBe('asiento: metadatos no es válido.');
})->group('regresiones');

it('R04 quien asienta no elige la secuencia, el enlace, el hash ni el instante', function (): void {
    $constructor = (new ReflectionClass(AsientoNuevo::class))->getConstructor();
    if ($constructor === null) {
        throw new LogicException('AsientoNuevo no tiene constructor.');
    }
    $parametros = array_map(static fn (ReflectionParameter $p): string => $p->getName(), $constructor->getParameters());
    $asentar = array_map(
        static fn (ReflectionParameter $p): string => (string) $p->getType(),
        (new ReflectionMethod(Bitacora::class, 'asentar'))->getParameters(),
    );

    expect($parametros)->toBe(['tipo', 'actor', 'objeto', 'metadatos'])
        ->and($asentar)->toBe([Inquilino::class, AsientoNuevo::class]);
})->group('regresiones');

it('R05 el hash depende del anterior: editar un asiento y recalcular su hash obliga a reescribir la cola', function (): void {
    $cadena = regresionCadenaEnMemoria(3);
    $segundo = $cadena[1];
    $editado = new Asiento(
        $segundo->inquilino, $segundo->secuencia, $segundo->version, $segundo->instante, 'prueba.editado',
        $segundo->actor, $segundo->objeto, $segundo->metadatos, $segundo->hashAnterior, '',
    );
    $hashEditado = Eslabon::hash($segundo->hashAnterior, $editado->canonico());

    expect($hashEditado)->not->toBe($segundo->hash)
        ->and($cadena[2]->hashAnterior)->toBe($segundo->hash)
        ->and(Eslabon::hash($hashEditado, $cadena[2]->canonico()))->not->toBe($cadena[2]->hash)
        ->and(Eslabon::hash(Eslabon::GENESIS, $segundo->canonico()))->not->toBe($segundo->hash);
})->group('regresiones');

it('R06 todo asiento nombra su objeto: sin referencia no se asienta', function (string $objeto): void {
    expect(fn () => new AsientoNuevo('consentimiento.otorgado', 'sistema:arcop', $objeto, ['finalidad' => 'atencion']))
        ->toThrow(DatoDeBitacoraInvalido::class, 'asiento: objeto no es válido.');
})->with([
    'vacío' => [''],
    'solo prefijo' => ['persona:'],
    'sin prefijo' => ['01JEKD4M8Q2V7X9B3N5R6T8W0Y'],
])->group('regresiones');

it('R10 una cola reescrita desde 4 cambia el hash de la posición 6 y deja igual el de la 3', function (): void {
    $original = regresionCadenaEnMemoria(6);
    $reescrita = regresionCadenaEnMemoria(6, 4);

    // Datos del caso D3 para C2 (R18): un ancla en 3 no ve la reescritura; un ancla en 6 sí, porque el eslabón
    // sella el contenido de cada asiento.
    expect($reescrita[2]->hash)->toBe($original[2]->hash)
        ->and($reescrita[5]->hash)->not->toBe($original[5]->hash);

    // La cadena reescrita es coherente consigo misma: recorrerla sola no la delata.
    $anterior = Eslabon::GENESIS;
    foreach ($reescrita as $asiento) {
        expect($asiento->hashAnterior)->toBe($anterior)
            ->and(Eslabon::hash($asiento->hashAnterior, $asiento->canonico()))->toBe($asiento->hash);
        $anterior = $asiento->hash;
    }
})->group('regresiones');
```

Verificación (en este orden; cada `--rojo` quita una guarda, corre y restaura; si el `sed` no cambia nada, el
comando sale 0 y `verificar.sh` no lo acepta como rojo):
- R01 sin el orden de claves (`FormaCanonica.php:105`):
  `bash $S/verificar.sh invariantes-probanza-r2 1 --rojo 'sed -i "s/sort(\$claves, SORT_STRING);/\/\/ sin orden/" src/Canonico/FormaCanonica.php; git diff --quiet -- src/Canonico/FormaCanonica.php && exit 0; out="$(vendor/bin/pest tests/Unidad/Regresiones/BitacoraTest.php --filter="R01 " --colors=never)"; r=$?; git checkout -- src/Canonico/FormaCanonica.php; printf "%s\n" "$out"; grep -q "No tests found" <<<"$out" && exit 0; exit $r'`
- R02 con flotantes admitidos (`FormaCanonica.php:34`):
  `bash $S/verificar.sh invariantes-probanza-r2 1 --rojo 'sed -i "s/is_int(\$valor) => self::entero(\$valor),/is_int(\$valor) => self::entero(\$valor), is_float(\$valor) => (string) \$valor,/" src/Canonico/FormaCanonica.php; git diff --quiet -- src/Canonico/FormaCanonica.php && exit 0; out="$(vendor/bin/pest tests/Unidad/Regresiones/BitacoraTest.php --filter="R02 " --colors=never)"; r=$?; git checkout -- src/Canonico/FormaCanonica.php; printf "%s\n" "$out"; grep -q "No tests found" <<<"$out" && exit 0; exit $r'`
- R04 con un constructor que deja elegir la secuencia (`AsientoNuevo.php:31`):
  `bash $S/verificar.sh invariantes-probanza-r2 1 --rojo 'sed -i "s/public array \$metadatos = \[\],/public array \$metadatos = [], public ?int \$secuencia = null,/" src/Bitacora/AsientoNuevo.php; git diff --quiet -- src/Bitacora/AsientoNuevo.php && exit 0; out="$(vendor/bin/pest tests/Unidad/Regresiones/BitacoraTest.php --filter="R04 " --colors=never)"; r=$?; git checkout -- src/Bitacora/AsientoNuevo.php; printf "%s\n" "$out"; grep -q "No tests found" <<<"$out" && exit 0; exit $r'`
- R10 con un eslabón que no sella el contenido (`Eslabon.php:15`):
  `bash $S/verificar.sh invariantes-probanza-r2 1 --rojo 'sed -i "s/\$hashAnterior.self::SEPARADOR.\$canonico/\$hashAnterior/" src/Bitacora/Eslabon.php; git diff --quiet -- src/Bitacora/Eslabon.php && exit 0; out="$(vendor/bin/pest tests/Unidad/Regresiones/BitacoraTest.php --filter="R10 " --colors=never)"; r=$?; git checkout -- src/Bitacora/Eslabon.php; printf "%s\n" "$out"; grep -q "No tests found" <<<"$out" && exit 0; exit $r'`
- R03 sin la lista blanca de formas:
  `bash $S/verificar.sh invariantes-probanza-r2 1 --rojo 'sed -i "s/if (preg_match(self::CODIGO, \$valor) !== 1 && preg_match(self::REFERENCIA, \$valor) !== 1) {/if (false) {/" src/Bitacora/AsientoNuevo.php; git diff --quiet -- src/Bitacora/AsientoNuevo.php && exit 0; out="$(vendor/bin/pest tests/Unidad/Regresiones/BitacoraTest.php --filter="R03 " --colors=never)"; r=$?; git checkout -- src/Bitacora/AsientoNuevo.php; printf "%s\n" "$out"; grep -q "No tests found" <<<"$out" && exit 0; exit $r'`
- R03, filas del RUT y del texto enviado: con solo la mutación anterior el RUT sigue rechazado por el límite de
  dígitos (`AsientoNuevo.php:140`), así que estos dos rojos quitan **las dos** guardas y filtran por el nombre del
  dataset; deciden por el código de salida de Pest, no por el formato de pantalla. Un filtro que no encuentra tests
  hace salir a Pest con 1 («No tests found»): la guarda lo convierte en 0 para que nunca cuente como rojo.
  `bash $S/verificar.sh invariantes-probanza-r2 1 --rojo 'sed -i -e "s/if (preg_match(self::CODIGO, \$valor) !== 1 && preg_match(self::REFERENCIA, \$valor) !== 1) {/if (false) {/" -e "s#return preg_match_all(.*<= 6 && #return #" src/Bitacora/AsientoNuevo.php; git diff --quiet -- src/Bitacora/AsientoNuevo.php && exit 0; out="$(vendor/bin/pest tests/Unidad/Regresiones/BitacoraTest.php --filter="rut en un dato" --colors=never)"; r=$?; git checkout -- src/Bitacora/AsientoNuevo.php; printf "%s\n" "$out"; grep -q "No tests found" <<<"$out" && exit 0; exit $r'`
  `bash $S/verificar.sh invariantes-probanza-r2 1 --rojo 'sed -i -e "s/if (preg_match(self::CODIGO, \$valor) !== 1 && preg_match(self::REFERENCIA, \$valor) !== 1) {/if (false) {/" -e "s#return preg_match_all(.*<= 6 && #return #" src/Bitacora/AsientoNuevo.php; git diff --quiet -- src/Bitacora/AsientoNuevo.php && exit 0; out="$(vendor/bin/pest tests/Unidad/Regresiones/BitacoraTest.php --filter="texto enviado" --colors=never)"; r=$?; git checkout -- src/Bitacora/AsientoNuevo.php; printf "%s\n" "$out"; grep -q "No tests found" <<<"$out" && exit 0; exit $r'`
  (comprobado por el arquitecto sobre una copia de `src/`: con las dos mutaciones, `new AsientoNuevo(…, ['x' =>
  '12.345.678-5'])` y el texto con RUT y correo se aceptan; con una sola, se rechazan. También comprobado que
  `--filter` encuentra un dataset por su nombre: `VerificarCadenaTest.php --filter="el del medio"` corre 1 test.)
- R03, el conteo decimal: solo cae con la mutación de R02 (con flotantes admitidos el mensaje pasa a ser
  «metadatos.cantidad no es un valor tipificado.»):
  `bash $S/verificar.sh invariantes-probanza-r2 1 --rojo 'sed -i "s/is_int(\$valor) => self::entero(\$valor),/is_int(\$valor) => self::entero(\$valor), is_float(\$valor) => (string) \$valor,/" src/Canonico/FormaCanonica.php; git diff --quiet -- src/Canonico/FormaCanonica.php && exit 0; out="$(vendor/bin/pest tests/Unidad/Regresiones/BitacoraTest.php --filter="R03 un conteo decimal" --colors=never)"; r=$?; git checkout -- src/Canonico/FormaCanonica.php; printf "%s\n" "$out"; grep -q "No tests found" <<<"$out" && exit 0; exit $r'`
- R03, lo que sí entra: con un `CODIGO` sin dígitos ni guion bajo, `discapacidad_sensitiva_v2` se rechaza
  (comprobado sobre una copia: «asiento: metadatos.tipos.1 no es un valor tipificado.»):
  `bash $S/verificar.sh invariantes-probanza-r2 1 --rojo 'sed -i "/const string CODIGO =/s/\[a-z0-9_\]/[a-z]/g" src/Bitacora/AsientoNuevo.php; git diff --quiet -- src/Bitacora/AsientoNuevo.php && exit 0; out="$(vendor/bin/pest tests/Unidad/Regresiones/BitacoraTest.php --filter="sí entran" --colors=never)"; r=$?; git checkout -- src/Bitacora/AsientoNuevo.php; printf "%s\n" "$out"; grep -q "No tests found" <<<"$out" && exit 0; exit $r'`
- R06 sin la comprobación del objeto:
  `bash $S/verificar.sh invariantes-probanza-r2 1 --rojo 'sed -i "s/preg_match(self::REFERENCIA_OPACA, \$objeto) !== 1/false/" src/Bitacora/AsientoNuevo.php; git diff --quiet -- src/Bitacora/AsientoNuevo.php && exit 0; out="$(vendor/bin/pest tests/Unidad/Regresiones/BitacoraTest.php --filter="R06 " --colors=never)"; r=$?; git checkout -- src/Bitacora/AsientoNuevo.php; printf "%s\n" "$out"; grep -q "No tests found" <<<"$out" && exit 0; exit $r'`
- R05 con un eslabón que ignora el anterior:
  `bash $S/verificar.sh invariantes-probanza-r2 1 --rojo 'sed -i "s/\$hashAnterior.self::SEPARADOR.\$canonico/\$canonico/" src/Bitacora/Eslabon.php; git diff --quiet -- src/Bitacora/Eslabon.php && exit 0; out="$(vendor/bin/pest tests/Unidad/Regresiones/BitacoraTest.php --filter="R05 " --colors=never)"; r=$?; git checkout -- src/Bitacora/Eslabon.php; printf "%s\n" "$out"; grep -q "No tests found" <<<"$out" && exit 0; exit $r'`
- Verde: `bash $S/verificar.sh invariantes-probanza-r2 1 'git diff --quiet -- src && vendor/bin/pest tests/Unidad/Regresiones/BitacoraTest.php'`

Criterios: los once rojos (R01, R02, R04, R10, R03, R03-RUT, R03-texto, R03-decimal, R03-sí-entran, R06, R05) quedan registrados como rojos en `verificar.sh` (el
test falló sin la guarda); el verde pasa con `src/` intacto. Ningún test activo de esta tarea queda sin un rojo
demostrado.
Commit: `Regresiones de la bitácora: forma canónica, lista blanca, eslabón y objeto obligatorio fijados como tests`
(rutas: `tests/Unidad/Regresiones/BitacoraTest.php`).

## Tarea 2 — Escenarios de consentimiento: casos exactos de D1, D2 y D5 como datos (R11)

Primero el test (rojo: la clase no existe). Archivo nuevo `tests/Unidad/Regresiones/EscenariosDeConsentimientoTest.php`:

```php
<?php

declare(strict_types=1);

use CumplimientoAbierto\Bitacora\AsientoNuevo;
use CumplimientoAbierto\Pruebas\Soporte\EscenariosDeConsentimiento;

it('R11 cada escenario es coherente y sus asientos caben en la bitácora con referencias opacas', function (): void {
    $escenarios = EscenariosDeConsentimiento::todos();
    expect($escenarios)->toHaveCount(13);

    foreach ($escenarios as $nombre => $e) {
        expect(count($e['instantes']))->toBe(count($e['asientos']), $nombre)
            ->and($e['hasta'])->toBeGreaterThanOrEqual(0)
            ->and($e['hasta'])->toBeLessThanOrEqual(count($e['asientos']))
            ->and(in_array($e['veredicto'], EscenariosDeConsentimiento::VEREDICTOS, true))->toBeTrue();

        if ($e['persona'] !== null) {
            expect($e['persona'])->toMatch('/^persona:[0-9A-HJKMNP-TV-Z]{26}$/D');
        }
        foreach ($e['instantes'] as $instante) {
            expect($instante)->toMatch('/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}\.\d{6}Z$/D');
        }
        foreach ($e['asientos'] as $a) {
            $nuevo = new AsientoNuevo($a['tipo'], $a['actor'], $a['objeto'], $a['metadatos']);
            expect($nuevo->objeto)->toBe($a['objeto']);
            if (str_starts_with($a['objeto'], 'persona:')) {
                expect($a['objeto'])->toMatch('/^persona:[0-9A-HJKMNP-TV-Z]{26}$/D');
            }
        }
    }
})->group('regresiones');

it('R11 en el escenario del defecto de orden la revocación es anterior en el reloj y posterior en la cadena', function (): void {
    $e = EscenariosDeConsentimiento::todos()['revocación con el reloj retrocedido'];
    $tipos = array_column($e['asientos'], 'tipo');
    $porInstante = $e['instantes'];
    asort($porInstante, SORT_STRING);
    $ultimoPorInstante = array_key_last($porInstante);

    expect($ultimoPorInstante)->toBeInt()
        ->and($tipos[(int) $ultimoPorInstante])->toBe('consentimiento.restringido')
        ->and($tipos[count($tipos) - 1])->toBe('consentimiento.revocado')
        ->and($e['asientos'][1]['metadatos']['alcance'] ?? null)->toBe([EscenariosDeConsentimiento::FINALIDAD])
        ->and($e['veredicto'])->toBe('revocado');
})->group('regresiones');

it('R11 los escenarios del defecto de sujeto dejan a la persona fuera de un lado', function (): void {
    $todos = EscenariosDeConsentimiento::todos();
    $consulta = $todos['consulta sin persona'];
    $consentimiento = $todos['consentimiento sin persona'];

    expect($consulta['persona'])->toBeNull()
        ->and($consulta['asientos'][0]['objeto'])->toBe(EscenariosDeConsentimiento::PERSONA_A)
        ->and($consulta['veredicto'])->toBe('sin_cobertura')
        ->and($consentimiento['persona'])->toBe(EscenariosDeConsentimiento::PERSONA_A)
        ->and($consentimiento['asientos'][0]['objeto'])->not->toStartWith('persona:')
        ->and($consentimiento['veredicto'])->toBe('sin_cobertura')
        ->and($todos['consentimiento de otra persona']['veredicto'])->toBe('sin_cobertura');
})->group('regresiones');

it('R11 una revocación posterior a un envío no cambia el veredicto de ese envío', function (): void {
    $todos = EscenariosDeConsentimiento::todos();
    $antes = $todos['revocación posterior a un envío'];
    $despues = $todos['revocación posterior, consultada al final'];

    expect($antes['asientos'])->toBe($despues['asientos'])
        ->and($antes['asientos'][$antes['hasta'] - 1]['tipo'])->toBe('salida.enviada')
        ->and($antes['veredicto'])->toBe('cubierto')
        ->and($despues['hasta'])->toBe(count($despues['asientos']))
        ->and($despues['veredicto'])->toBe('revocado');
})->group('regresiones');
```

Luego `tests/Soporte/EscenariosDeConsentimiento.php`, exactamente:

```php
<?php

declare(strict_types=1);

namespace CumplimientoAbierto\Pruebas\Soporte;

/**
 * Escenarios sintéticos de la comprobación de consentimiento vigente (C4).
 *
 * Los asientos van en el orden de la cadena: el estado se deriva de la secuencia, nunca del instante ni del
 * orden en que se lean las filas. `hasta` es cuántos asientos del principio de la cadena mira la consulta.
 * Las personas son referencias opacas (ULID): ningún escenario lleva un RUT, un nombre ni un correo.
 * El vencimiento no está: una fecha no cabe en los metadatos (lo decide C4).
 *
 * @phpstan-type AsientoDeEscenario array{tipo: string, actor: string, objeto: string, metadatos: array<string, mixed>}
 * @phpstan-type Escenario array{asientos: list<AsientoDeEscenario>, instantes: list<string>, persona: string|null, finalidad: string, hasta: int, veredicto: string}
 */
final class EscenariosDeConsentimiento
{
    public const string PERSONA_A = 'persona:01JEKD4M8Q2V7X9B3N5R6T8W0Y';

    public const string PERSONA_B = 'persona:01JEKD4M8Q2V7X9B3N5R6T8W1Z';

    public const string CONSENTIMIENTO = 'consentimiento:c-0001';

    public const string FINALIDAD = 'atencion';

    /** @var list<string> */
    public const array VEREDICTOS = ['cubierto', 'sin_cobertura', 'vencido', 'revocado'];

    /**
     * @return array<string, Escenario>
     */
    public static function todos(): array
    {
        $otorgadoA = self::otorgado(self::PERSONA_A);
        $revocadoA = self::revocado(self::PERSONA_A);
        $conEnvio = [$otorgadoA, self::enviado(self::PERSONA_A), $revocadoA];

        return [
            'consentimiento vigente' => self::escenario([$otorgadoA], self::PERSONA_A, self::FINALIDAD, 'cubierto'),
            'nunca otorgado' => self::escenario([], self::PERSONA_A, self::FINALIDAD, 'sin_cobertura'),
            'consentimiento de otra persona' => self::escenario([self::otorgado(self::PERSONA_B)], self::PERSONA_A, self::FINALIDAD, 'sin_cobertura'),
            'consulta sin persona' => self::escenario([$otorgadoA], null, self::FINALIDAD, 'sin_cobertura'),
            'consentimiento sin persona' => self::escenario(
                [self::asiento('consentimiento.otorgado', 'sistema:arcop', self::CONSENTIMIENTO, ['finalidad' => self::FINALIDAD])],
                self::PERSONA_A,
                self::FINALIDAD,
                'sin_cobertura',
            ),
            'finalidad distinta' => self::escenario([$otorgadoA], self::PERSONA_A, 'prospeccion', 'sin_cobertura'),
            'revocado antes de consultar' => self::escenario([$otorgadoA, $revocadoA], self::PERSONA_A, self::FINALIDAD, 'revocado'),
            'revocación posterior a un envío' => self::escenario($conEnvio, self::PERSONA_A, self::FINALIDAD, 'cubierto', hasta: 2),
            'revocación posterior, consultada al final' => self::escenario($conEnvio, self::PERSONA_A, self::FINALIDAD, 'revocado'),
            'restricción que conserva la finalidad' => self::escenario(
                [$otorgadoA, self::restringido(self::PERSONA_A, [self::FINALIDAD, 'estadistica'])],
                self::PERSONA_A,
                self::FINALIDAD,
                'cubierto',
            ),
            'restricción que excluye la finalidad' => self::escenario(
                [$otorgadoA, self::restringido(self::PERSONA_A, ['estadistica'])],
                self::PERSONA_A,
                self::FINALIDAD,
                'revocado',
            ),
            'restricción con alcance ilegible' => self::escenario(
                [$otorgadoA, self::restringido(self::PERSONA_A, 'parcial')],
                self::PERSONA_A,
                self::FINALIDAD,
                'revocado',
            ),
            'revocación con el reloj retrocedido' => self::escenario(
                [$otorgadoA, self::restringido(self::PERSONA_A, [self::FINALIDAD]), $revocadoA],
                self::PERSONA_A,
                self::FINALIDAD,
                'revocado',
                instantes: ['2026-03-01T10:00:00.000000Z', '2026-03-01T12:00:00.000000Z', '2026-03-01T11:00:00.000000Z'],
            ),
        ];
    }

    /**
     * @param  list<AsientoDeEscenario>  $asientos
     * @param  list<string>|null  $instantes
     * @return Escenario
     */
    private static function escenario(
        array $asientos,
        ?string $persona,
        string $finalidad,
        string $veredicto,
        ?int $hasta = null,
        ?array $instantes = null,
    ): array {
        if ($instantes === null) {
            $instantes = [];
            foreach (array_keys($asientos) as $i) {
                $instantes[] = sprintf('2026-03-01T%02d:00:00.000000Z', 9 + $i);
            }
        }

        return [
            'asientos' => $asientos,
            'instantes' => $instantes,
            'persona' => $persona,
            'finalidad' => $finalidad,
            'hasta' => $hasta ?? count($asientos),
            'veredicto' => $veredicto,
        ];
    }

    /**
     * @return AsientoDeEscenario
     */
    private static function otorgado(string $persona): array
    {
        return self::asiento('consentimiento.otorgado', 'sistema:arcop', $persona, ['consentimiento' => self::CONSENTIMIENTO, 'finalidad' => self::FINALIDAD]);
    }

    /**
     * @return AsientoDeEscenario
     */
    private static function revocado(string $persona): array
    {
        return self::asiento('consentimiento.revocado', 'sistema:arcop', $persona, ['consentimiento' => self::CONSENTIMIENTO]);
    }

    /**
     * @param  list<string>|string  $alcance
     * @return AsientoDeEscenario
     */
    private static function restringido(string $persona, array|string $alcance): array
    {
        return self::asiento('consentimiento.restringido', 'sistema:arcop', $persona, ['alcance' => $alcance, 'consentimiento' => self::CONSENTIMIENTO]);
    }

    /**
     * El asiento de una salida no lleva el texto, el recibo ni ninguna huella de la carga (como en K2).
     *
     * @return AsientoDeEscenario
     */
    private static function enviado(string $persona): array
    {
        return self::asiento('salida.enviada', 'sistema:salida', $persona, [
            'consentimiento' => self::CONSENTIMIENTO,
            'finalidad' => self::FINALIDAD,
        ]);
    }

    /**
     * @param  array<string, mixed>  $metadatos
     * @return AsientoDeEscenario
     */
    private static function asiento(string $tipo, string $actor, string $objeto, array $metadatos): array
    {
        return ['tipo' => $tipo, 'actor' => $actor, 'objeto' => $objeto, 'metadatos' => $metadatos];
    }
}
```

Verificación:
- `bash $S/verificar.sh invariantes-probanza-r2 2 --rojo 'vendor/bin/pest tests/Unidad/Regresiones/EscenariosDeConsentimientoTest.php'` (antes de crear la clase)
- `bash $S/verificar.sh invariantes-probanza-r2 2 'vendor/bin/pest tests/Unidad/Regresiones/EscenariosDeConsentimientoTest.php'`
- Rojo por mutación de los datos (después del verde y antes del commit; la clase aún no está versionada, así que se
  restaura desde una copia en `/tmp`, que dentro de la caja es un tmpfs propio): el instante de la restricción del
  escenario del reloj pasa de 12:00 a 08:00, la última acción por instante deja de ser la restricción y el test cae.
  `bash $S/verificar.sh invariantes-probanza-r2 2 --rojo 'F=tests/Soporte/EscenariosDeConsentimiento.php; cp -- "$F" /tmp/escenarios.bak; sed -i "s/2026-03-01T12:00:00.000000Z/2026-03-01T08:00:00.000000Z/" "$F"; cmp -s /tmp/escenarios.bak "$F" && exit 0; out="$(vendor/bin/pest tests/Unidad/Regresiones/EscenariosDeConsentimientoTest.php --filter="R11 en el escenario del defecto de orden" --colors=never)"; r=$?; cp -- /tmp/escenarios.bak "$F"; printf "%s\n" "$out"; grep -q "No tests found" <<<"$out" && exit 0; exit $r'`
- Y el verde otra vez, para dejar constancia de que la restauración quedó bien:
  `bash $S/verificar.sh invariantes-probanza-r2 2 'vendor/bin/pest tests/Unidad/Regresiones/EscenariosDeConsentimientoTest.php'`

Commit: `Escenarios sintéticos de consentimiento con los casos de orden, sujeto y alcance que C4 debe resolver`
(rutas: `tests/Soporte/EscenariosDeConsentimiento.php`, `tests/Unidad/Regresiones/EscenariosDeConsentimientoTest.php`).

## Tarea 3 — Invariantes en la base, en SQLite, MariaDB y Postgres (R07-R09, R11)

Archivo nuevo `tests/Integracion/Bitacora/RegresionesEnBaseTest.php` (hereda `TestCase` y `DatabaseMigrations` de
`tests/Pest.php:8-9`; modelo `InmutabilidadEnBaseTest.php`). Siembra por `DB::table` con hashes bien calculados
(a propósito, también en r2 aunque `BitacoraEnBase` ya existe: R07-R09 fijan los triggers, no el asentador).

```php
<?php

declare(strict_types=1);

use CumplimientoAbierto\Bitacora\Asiento;
use CumplimientoAbierto\Bitacora\AsientoNuevo;
use CumplimientoAbierto\Bitacora\Base\MensajesDeTrigger;
use CumplimientoAbierto\Bitacora\Base\Tablas;
use CumplimientoAbierto\Bitacora\Eslabon;
use CumplimientoAbierto\Canonico\FormaCanonica;
use CumplimientoAbierto\Pruebas\Soporte\EscenariosDeConsentimiento;
use Illuminate\Database\QueryException;
use Illuminate\Database\Query\Builder;
use Illuminate\Support\Facades\DB;

function regresionSellar(string $inquilino, int $secuencia, string $instante, AsientoNuevo $nuevo, string $anterior): Asiento
{
    $sinHash = new Asiento($inquilino, $secuencia, Asiento::VERSION, $instante, $nuevo->tipo, $nuevo->actor, $nuevo->objeto, $nuevo->metadatos, $anterior, '');

    return new Asiento(
        $inquilino, $secuencia, Asiento::VERSION, $instante, $nuevo->tipo, $nuevo->actor, $nuevo->objeto,
        $nuevo->metadatos, $anterior, Eslabon::hash($anterior, $sinHash->canonico()),
    );
}

/**
 * @return array<string, mixed>
 */
function regresionFila(Asiento $asiento): array
{
    return [
        'inquilino_id' => $asiento->inquilino,
        'secuencia' => $asiento->secuencia,
        'version' => $asiento->version,
        'instante' => $asiento->instante,
        'tipo' => $asiento->tipo,
        'actor' => $asiento->actor,
        'objeto' => $asiento->objeto,
        'metadatos' => FormaCanonica::codificar($asiento->metadatos),
        'hash_anterior' => $asiento->hashAnterior,
        'hash' => $asiento->hash,
    ];
}

function regresionCabeza(string $inquilino): Builder
{
    return DB::table(Tablas::CABEZAS)->where('inquilino_id', $inquilino);
}

function regresionAsentar(string $inquilino, AsientoNuevo $nuevo, string $instante): Asiento
{
    if (! regresionCabeza($inquilino)->exists()) {
        DB::table(Tablas::CABEZAS)->insert(['inquilino_id' => $inquilino, 'secuencia' => 0, 'hash' => Eslabon::GENESIS]);
    }
    $secuencia = (int) regresionCabeza($inquilino)->value('secuencia') + 1;
    $anterior = rtrim((string) regresionCabeza($inquilino)->value('hash'));

    $asiento = regresionSellar($inquilino, $secuencia, $instante, $nuevo, $anterior);
    DB::table(Tablas::ASIENTOS)->insert(regresionFila($asiento));
    regresionCabeza($inquilino)->update(['secuencia' => $secuencia, 'hash' => $asiento->hash]);

    return $asiento;
}

/**
 * @return list<Asiento>
 */
function regresionSembrar(string $inquilino, int $n): array
{
    $cadena = [];
    for ($i = 1; $i <= $n; $i++) {
        $nuevo = new AsientoNuevo('prueba.regresion', 'sistema:prueba', 'prueba:'.$i, ['indice' => $i]);
        $cadena[] = regresionAsentar($inquilino, $nuevo, sprintf('2026-03-01T09:%02d:00.000000Z', $i));
    }

    return $cadena;
}

/**
 * @return array<string, list<array<mixed>>>
 */
function regresionInstantanea(): array
{
    $instantanea = ['asientos' => [], 'cabezas' => []];
    foreach (DB::table(Tablas::ASIENTOS)->orderBy('inquilino_id')->orderBy('secuencia')->get() as $fila) {
        $instantanea['asientos'][] = (array) $fila;
    }
    foreach (DB::table(Tablas::CABEZAS)->orderBy('inquilino_id')->get() as $fila) {
        $instantanea['cabezas'][] = (array) $fila;
    }

    return $instantanea;
}

function regresionRechazaSinCambios(Closure $operacion, string $mensaje): void
{
    $antes = regresionInstantanea();

    expect($operacion)->toThrow(QueryException::class, $mensaje);
    expect(regresionInstantanea())->toBe($antes);
}

it('R07 un asiento no se cuelga detrás de uno anterior a la cabeza: el orden lo da la secuencia, no el instante', function (): void {
    $cadena = regresionSembrar('inquilino-a', 3);
    $revocacion = new AsientoNuevo('consentimiento.revocado', 'sistema:arcop', EscenariosDeConsentimiento::PERSONA_A, ['consentimiento' => EscenariosDeConsentimiento::CONSENTIMIENTO]);

    // Una revocación «con fecha anterior» que se quiere colgar detrás del asiento 2.
    $atrasada = regresionSellar('inquilino-a', 4, '2026-03-01T08:00:00.000000Z', $revocacion, $cadena[1]->hash);
    regresionRechazaSinCambios(
        fn () => DB::table(Tablas::ASIENTOS)->insert(regresionFila($atrasada)),
        MensajesDeTrigger::ASIENTO_NO_ENLAZA,
    );

    // La misma revocación, con el mismo instante anterior, solo entra al final de la cadena.
    $alFinal = regresionSellar('inquilino-a', 4, '2026-03-01T08:00:00.000000Z', $revocacion, $cadena[2]->hash);
    DB::table(Tablas::ASIENTOS)->insert(regresionFila($alFinal));

    expect(DB::table(Tablas::ASIENTOS)->where('inquilino_id', 'inquilino-a')->count())->toBe(4)
        ->and(DB::table(Tablas::ASIENTOS)->where('inquilino_id', 'inquilino-a')->orderByDesc('secuencia')->value('tipo'))
        ->toBe('consentimiento.revocado');
})->group('regresiones');

it('R08 la cabeza no apunta a una secuencia ni a un hash que no están en la cadena', function (): void {
    $cadena = regresionSembrar('inquilino-a', 3);

    // Secuencia que no existe: no hay asiento 4.
    regresionRechazaSinCambios(
        fn () => regresionCabeza('inquilino-a')->update(['secuencia' => 4, 'hash' => Eslabon::hash($cadena[2]->hash, '{}')]),
        MensajesDeTrigger::CABEZA_SOLO_AVANZA,
    );

    // El asiento 4 existe, pero la cabeza no puede llevar el hash de otro asiento.
    $cuarto = regresionSellar('inquilino-a', 4, '2026-03-01T09:04:00.000000Z', new AsientoNuevo('prueba.regresion', 'sistema:prueba', 'prueba:4', ['indice' => 4]), $cadena[2]->hash);
    DB::table(Tablas::ASIENTOS)->insert(regresionFila($cuarto));
    regresionRechazaSinCambios(
        fn () => regresionCabeza('inquilino-a')->update(['secuencia' => 4, 'hash' => $cadena[1]->hash]),
        MensajesDeTrigger::CABEZA_SOLO_AVANZA,
    );

    regresionCabeza('inquilino-a')->update(['secuencia' => 4, 'hash' => $cuarto->hash]);
    expect((int) regresionCabeza('inquilino-a')->value('secuencia'))->toBe(4)
        ->and(rtrim((string) regresionCabeza('inquilino-a')->value('hash')))->toBe($cuarto->hash);
})->group('regresiones');

it('R09 borrar un asiento del medio y reenlazar el siguiente se rechaza', function (): void {
    $cadena = regresionSembrar('inquilino-a', 3);
    $asientos = fn (): Builder => DB::table(Tablas::ASIENTOS)->where('inquilino_id', 'inquilino-a');

    regresionRechazaSinCambios(
        fn () => $asientos()->where('secuencia', 2)->delete(),
        MensajesDeTrigger::ASIENTO_NO_SE_BORRA,
    );
    regresionRechazaSinCambios(
        fn () => $asientos()->where('secuencia', 3)->update(['hash_anterior' => $cadena[0]->hash]),
        MensajesDeTrigger::ASIENTO_NO_SE_MODIFICA,
    );
})->group('regresiones');

it('R11 los escenarios de consentimiento se asientan en su orden, también con el reloj retrocedido', function (): void {
    $n = 0;
    foreach (EscenariosDeConsentimiento::todos() as $escenario) {
        $n++;
        $inquilino = 'escenario-'.$n;
        foreach ($escenario['asientos'] as $i => $a) {
            regresionAsentar($inquilino, new AsientoNuevo($a['tipo'], $a['actor'], $a['objeto'], $a['metadatos']), $escenario['instantes'][$i]);
        }

        $filas = fn (): Builder => DB::table(Tablas::ASIENTOS)->where('inquilino_id', $inquilino)->orderBy('secuencia');
        $secuencias = array_map(static fn (mixed $s): int => (int) $s, $filas()->pluck('secuencia')->all());
        $esperadas = $escenario['asientos'] === [] ? [] : range(1, count($escenario['asientos']));

        expect($secuencias)->toBe($esperadas)
            ->and($filas()->pluck('tipo')->all())->toBe(array_column($escenario['asientos'], 'tipo'))
            ->and($filas()->pluck('instante')->all())->toBe($escenario['instantes']);
    }
})->group('regresiones');
```

Verificación:
- Rojo sin triggers (SQLite; se anula la instalación y se restaura):
  `bash $S/verificar.sh invariantes-probanza-r2 3 --rojo 'sed -i "0,/\$base->unprepared(\$sentencia);/s//continue;/" src/Bitacora/Base/TriggersDeBitacora.php; git diff --quiet -- src/Bitacora/Base/TriggersDeBitacora.php && exit 0; out="$(vendor/bin/pest tests/Integracion/Bitacora/RegresionesEnBaseTest.php --filter="R0[789] " --colors=never)"; r=$?; git checkout -- src/Bitacora/Base/TriggersDeBitacora.php; printf "%s\n" "$out"; grep -q "No tests found" <<<"$out" && exit 0; exit $r'`
- `bash $S/verificar.sh invariantes-probanza-r2 3 'git diff --quiet -- src && vendor/bin/pest tests/Integracion/Bitacora/RegresionesEnBaseTest.php'`
- `bash $S/verificar.sh invariantes-probanza-r2 3 'flock ~/.local/share/cumplimiento-motores/motores.lock env CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_k1 vendor/bin/pest tests/Integracion/Bitacora/RegresionesEnBaseTest.php --fail-on-skipped'`
- `bash $S/verificar.sh invariantes-probanza-r2 3 'flock ~/.local/share/cumplimiento-motores/motores.lock env PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_k1 vendor/bin/pest tests/Integracion/Bitacora/RegresionesEnBaseTest.php --fail-on-skipped'`

Criterios: los 4 casos verdes en los tres motores, sin omisiones; el rojo sale 0. **R11 no se apoya en los
triggers** (queda fuera del `--filter="R0[789] "` del rojo): prueba que los escenarios se pueden asentar en los tres
motores y su rojo es el de la Tarea 2 (la clase de escenarios no existe). No cuenta como invariante de la base. Si un motor rechaza con otro
mensaje (p. ej. clave duplicada antes del trigger), `bloqueo.md` con la salida; no se ajusta el test.
Commit: `Regresiones en base: orden por secuencia, cabeza dentro de la cadena y borrado del medio, en los tres motores`
(rutas: `tests/Integracion/Bitacora/RegresionesEnBaseTest.php`).

## Tarea 4 — Pendientes explícitos con la tarea que los activa (R14-R41)

Archivo nuevo `tests/Unidad/Regresiones/PendientesTest.php`: 28 tests `todo` **sin cuerpo** (r2: R12 y R13 salieron, los cubre C1) (nada que pase en verde
sin comprobar). Quien construya la pieza reemplaza el `todo` por el test real con el caso escrito en la nota.

```php
<?php

declare(strict_types=1);

// Invariantes que esperan una pieza que aún no existe. Cada nota dice qué tarea la activa y el caso exacto.

it('R14 el ancla se niega a anclar una cabeza cuya secuencia o hash no están en la cadena')
    ->todo(note: 'C2 (contrato Ancla).')->group('regresiones');
it('R15 una cadena vacía no se ancla')
    ->todo(note: 'C2 (contrato Ancla).')->group('regresiones');
it('R16 una publicación sin recibo verificable no cuenta como ancla')
    ->todo(note: 'C2 (contrato Ancla).')->group('regresiones');
it('R17 una cadena reescrita entera y coherente se detecta contra lo anclado')
    ->todo(note: 'C2: borrar el asiento del medio y recalcular todo da una cadena coherente; la comparación con el ancla la delata.')->group('regresiones');
it('R18 la verificación compara con la última ancla y no con la primera')
    ->todo(note: 'C2: anclas en 3 y 6, cola reescrita desde 4 (caso de R10) => rota; contra la primera daría íntegra.')->group('regresiones');
it('R19 sin ancla externa la verificación declara la cadena reescribible')
    ->todo(note: 'C2: el resultado lo dice con su motivo; no informa íntegra a secas.')->group('regresiones');
it('R20 un registro de anclas editado se detecta')
    ->todo(note: 'C2: el ancla guarda su propia huella.')->group('regresiones');
it('R21 el recibo no contiene el texto ni datos personales, solo su huella')
    ->todo(note: 'C2: un RUT de relleno y un correo @example.com no aparecen en el recibo serializado.')->group('regresiones');
it('R22 un manifiesto editado después de firmado no verifica')
    ->todo(note: 'C2 (recibos).')->group('regresiones');
it('R23 una firma hecha con otra clave no verifica')
    ->todo(note: 'C2 (recibos).')->group('regresiones');
it('R24 un kid desconocido no verifica y el motivo lo dice')
    ->todo(note: 'C2 (recibos).')->group('regresiones');
it('R25 un recibo sin firma no verifica')
    ->todo(note: 'C2 (recibos).')->group('regresiones');
it('R26 los tipos del manifiesto cumplen la misma lista blanca que los metadatos')
    ->todo(note: 'C2 (recibos): un tipo con mayúscula o espacio se rechaza.')->group('regresiones');

it('R27 la comprobación da el veredicto y su motivo en cada escenario de EscenariosDeConsentimiento')
    ->todo(note: 'C4: recorrer los escenarios con la consulta respaldada por la cadena. Los cuatro veredictos del evaluador puro los fija K2 (EvaluadorDeConsentimientoTest).')->group('regresiones');
it('R28 una revocación posterior en la cadena manda aunque su instante sea anterior')
    ->todo(note: 'Cubierto en K2 (EvaluadorDeConsentimientoTest: «manda el último hecho de la cadena y no el último cargado»); no se duplica. C4 repite el caso con la cadena real.')->group('regresiones');
it('R29 sin referencia de persona en la consulta o en el consentimiento la comprobación no cubre')
    ->todo(note: 'Cubierto en K2 (EvaluadorDeConsentimientoTest: «sin una referencia de titular válida no cubre nunca»; un hecho sin titular válido no se construye); no se duplica.')->group('regresiones');
it('R30 el consentimiento de otra persona no cubre')
    ->todo(note: 'Cubierto en K2 (EvaluadorDeConsentimientoTest: «el consentimiento de un titular nunca cubre a otro»); no se duplica.')->group('regresiones');
it('R31 un consentimiento para otra finalidad no cubre')
    ->todo(note: 'Cubierto en K2 (EvaluadorDeConsentimientoTest: «exige la misma finalidad»); no se duplica.')->group('regresiones');
it('R32 una restricción con alcance ilegible falla cerrado')
    ->todo(note: 'C4: escenario «restricción con alcance ilegible» => revocado. K2 no modela la restricción ni su alcance: el veredicto con restricción sigue siendo de C4.')->group('regresiones');
it('R33 una revocación posterior a un envío no cambia el veredicto de ese envío')
    ->todo(note: 'C4: escenarios «revocación posterior a un envío» (hasta 2) y «…consultada al final».')->group('regresiones');
it('R34 un consentimiento vencido antes de la consulta no cubre')
    ->todo(note: 'El evaluador lo cubre en K2 («vence en el instante indicado»); C4 decide cómo se asienta el vencimiento: una fecha no cabe en los metadatos (máximo 6 dígitos).')->group('regresiones');
it('R35 el estado del consentimiento se deriva de la cadena, sin columna de estado')
    ->todo(note: 'C4.')->group('regresiones');

it('R36 sin consentimiento vigente la salida a terceros no envía nada y deja un asiento de rechazo')
    ->todo(note: 'Cubierto en K2 (RechazoTest: revocación posterior => el doble del contrato TransporteDeSalida no registra envíos y queda salida.rechazada); no se duplica.')->group('regresiones');
it('R37 una salida sin consentimiento declarado no sale')
    ->todo(note: 'Cubierto en K2 (RechazoTest: «sin consentimiento no envía y deja el asiento de rechazo»); no se duplica.')->group('regresiones');
it('R38 un veto por categoría sensible no llama al proveedor y deja asiento')
    ->todo(note: 'C10 (redactor), sobre la puerta de K2.')->group('regresiones');
it('R39 el asiento de una salida no lleva texto, recibo ni huella de la carga')
    ->todo(note: 'Cubierto en K2 (SinDatosPersonalesTest); no se duplica.')->group('regresiones');

it('R40 un hallazgo de escáner que sigue abierto bloquea la puerta')
    ->todo(note: 'C5 (fuentes de escáner).')->group('regresiones');
it('R41 un hallazgo con gravedad desconocida bloquea por definición')
    ->todo(note: 'C5 (fuentes de escáner).')->group('regresiones');
```

Verificación:
- `bash $S/verificar.sh invariantes-probanza-r2 4 --rojo 'vendor/bin/pest tests/Unidad/Regresiones/PendientesTest.php'` (antes de crear el archivo)
- `bash $S/verificar.sh invariantes-probanza-r2 4 'out="$(vendor/bin/pest tests/Unidad/Regresiones/PendientesTest.php --colors=never)"; r=$?; printf "%s\n" "$out"; [ "$r" -eq 0 ] && grep -q "28 todos" <<<"$out" && ! grep -q "passed" <<<"$out"'`
  (sin tubería: con `pipefail`, `grep -q` cerraba la tubería al primer acierto y `tee` podía morir por SIGPIPE,
  141, de forma intermitente).

Criterio: Pest informa exactamente `28 todos` y ningún `passed`. Commit:
`Pendientes de regresión con la tarea que los activa (C2, C4, C5, C10) o el test de K2 que ya los cubre, sin cuerpos que pasen en verde`
(rutas: `tests/Unidad/Regresiones/PendientesTest.php`).

## Tarea final

- `bash $S/verificar.sh invariantes-probanza-r2 final 'bash -c "composer validate --strict && vendor/bin/pest && vendor/bin/pest --group=regresiones && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test && composer audit"'`
- `bash $S/verificar.sh invariantes-probanza-r2 final 'flock ~/.local/share/cumplimiento-motores/motores.lock env CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_k1 vendor/bin/pest tests/Integracion --fail-on-skipped'`
- `bash $S/verificar.sh invariantes-probanza-r2 final 'flock ~/.local/share/cumplimiento-motores/motores.lock env PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_k1 vendor/bin/pest tests/Integracion --fail-on-skipped'`
- `bash $S/verificar.sh invariantes-probanza-r2 final 'php bin/guardia-publicacion && privado/bin/guardia-privada'`
- `bash $S/verificar.sh invariantes-probanza-r2 final '! git grep -n -i -e probanza -e "verificador\.mjs" -e "salida-auditada" -- tests src'` (el árbol no nombra la fuente)
- `bash $S/verificar.sh invariantes-probanza-r2 final 'git diff --quiet 41dfbb4 -- src database config tests/Pest.php privado .github && git status --short | grep -v "^?? .superpowers/" | wc -l | grep -qx 0'`
- Escáneres estáticos: **no** los corre el constructor (adentro de la caja `$HOME` es un tmpfs y faltan `~/Dev` y
  `~/.cache`, `caja.sh:17-18,58`, de los que pueden depender). Los corre el orquestador en el paso 6, fuera de la caja.
- `bash $S/verificar.sh invariantes-probanza-r2 final '! git log --format=%B 41dfbb4..HEAD | grep -i -e probanza -e "\.mjs"'`
  (ningún mensaje de commit nombra la fuente).
- `bash $S/verificar.sh invariantes-probanza-r2 final 'bin/comprobar-dco "41dfbb4..HEAD"'` (DCO: el mismo script que el
  job `dco` de la CI, `ci.yml:69`; exige un `Signed-off-by` con el correo del autor en cada commit).
- PHPStan nivel 8 sin `ignoreErrors` ni línea base. Commits locales por tarea; el constructor no hace push.
- **Después del push (orquestador, paso 7):** CI de la PR en verde real, incluidos `dco` y la matriz de motores,
  registrada con el comando `ci-github.sh … --sha <HEAD del clon>` del paso 7 (comillas dobles: `$S` se expande en
  el anfitrión).

**Fuera de la caja, la corre el orquestador antes de revisar** (paso 6 del procedimiento; el constructor no ve la
fuente): `"$CAJA/similitud.sh" /tmp/similitud-k1 "$CLON" ~/Dev/personal/mvp/hefesto-probanza` → sale 0 (ningún bloque
compartido; umbral de C0), más las comprobaciones (b) `.mjs` como `.js` y (c) literales del origen del paso 6. Se usa la copia fija de la base, no la del clon.

## Fuera de alcance

- Portar código del MVP de origen (decisión de César: solo ideas y tests). `mesa/` y su catálogo por CWE. Merkle (K5).
- Tocar `BitacoraEnBase`, `VerificadorDeCadena` o el comando (C1, ya en `develop`), duplicar R12-R13, construir el ancla y los recibos (C2), la
  Action de consentimiento (C4), `SalidaATerceros` (K2), las fuentes de escáner (C5) o el contrato de cifrado del
  núcleo. Activar los `todo` es trabajo de esas tareas.
- Corregir CA-4 (`REFERENCIA_OPACA` admite RUT y nombres) y CA-1 (triggers de Postgres sin esquema, carril
  `fix/auditoria-triggers-caja`). Tocar `SentenciasPgsql.php`, `caja.sh`, `caja.bats`, `tests/Pest.php` o `src/`.
- Decidir cómo se modela el vencimiento de un consentimiento (C4).
- Fusionar la PR (zona sensible: espera confirmación de otra casa), release a `main` y tags.
- Reutilizar, rebasar, reescribir o borrar la rama vieja `feature/invariantes-probanza` o su historial.


## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` directamente (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), y
  también inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`).
  Tampoco se leen el entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas está fijado** en los comandos de verificación de este plan. Si el script de pruebas del repo
  usa contenedores por dentro, eso es parte del motor: se invoca solo con el comando exacto del plan, por
  `~/bin/carga-segura`, y nunca se reemplaza por llamadas propias a docker. Si el motor no arranca, falta un servicio o
  se necesita algo fuera de lo escrito: **`bloqueo.md`** con el error literal, sin buscar rodeos, y se sigue con las
  tareas que no lo necesitan.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt`. Cualquier aparición sin justificación en el plan rechaza la entrega.

PLAN_LISTO
