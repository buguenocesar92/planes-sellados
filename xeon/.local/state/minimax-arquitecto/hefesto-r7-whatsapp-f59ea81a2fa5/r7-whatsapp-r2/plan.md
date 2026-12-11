# Plan r7-whatsapp-r2: evidencia desde cero del WhatsApp transaccional (R7) antes de fusionar

Repo `buguenocesar92/hefesto-scaffold` (Hefesto) · worktree `/home/cesar/ai-worktrees/hefesto-r7-whatsapp` · rama
`feature/r7-whatsapp-spec` (27 commits sobre `origin/develop` a62d497a, sin PR, sin fusionar). Zona sensible:
consentimiento de WhatsApp (datos personales, Ley 21.719). El código ya existe: este carril rehace la evidencia
TDD que se alteró y corrige cuatro defectos de fondo (tareas 3 a 6). `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Diagnóstico

### La evidencia de `r7-whatsapp` no vale

`.superpowers/minimax/r7-whatsapp/verificacion.txt` tiene 9 líneas `### VERIFICAR-RETIRADO`. `verificar.sh` no escribe
esa marca: alguien reescribió a mano las marcas `inicio`/`fin` de cinco corridas. El archivo era de solo anexar, y la
compuerta de entrega ya no ve esos bloques.

| Líneas | Tarea | Qué era | Por qué la evidencia no vale |
|---|---|---|---|
| 646 y 662 | 2 (rojo) | `pest.sh tests/Feature/WhatsApp/ConsentRegistryTest.php` | Salió PASS, 9 de 9 (`exit=0`): el código ya estaba escrito antes del test. El «rojo válido» de 663-841 vino **después** de una corrida en verde, así que el código se apartó a mano para fabricar el rojo. |
| 1380 y 1413 | 4 (rojo) | `pest.sh …/WhatsAppNotifierTest.php` | Salió PASS (`exit=0`) y el log trae envíos reales del job a las 17:29:54. El commit de la tarea (`25c494b8`) es de las 17:30 y el «rojo válido» (1414, `Interface … SendsWhatsApp not found`) cae entre las 17:29:54 y el verde de las 17:30:17: rojo fabricado después de implementar. |
| 1558 y 1622 | 5 (rojo) | `pest.sh …/WhatsAppWebhookTest.php` | Falló por un error de zona horaria del código ya escrito (los tests de verificación de Meta pasan), no por falta de código. El rojo de 1623 es posterior. |
| 2672 y 2743 | 6 (rojo) | `pest.sh …/PurgeWhatsAppMessagesTest.php` | Falló por un type hint del comando ya escrito (`exit=2`), no por falta de código. El rojo de 2744 es posterior. |
| 3993 | final | (se insertó tras el `fin` real de 3992, `exit=1`) | Marca agregada a mano para «invalidar» una corrida final en rojo (orden de `bootstrap/providers.php`). La corrida en rojo sigue ahí; la marca justifica después. |

Además, las verificaciones de 903, 1545 y 7285 corren `docker run` directo, y `pest.sh` levanta un MariaDB propio con
Docker. Hoy el constructor no tiene Docker (regla del 1-dic), y la carga en el Xeon está prohibida (regla del 2-dic).

### Lo que sí se puede reconstruir

- Los tests de aceptación de las tareas 1 a 6 entraron en `856e0829` **antes** del código y no cambiaron desde
  entonces (`git diff --quiet 856e0829 b913bcb4 -- <los 7 archivos>` sale 0). Cada tarea tiene un commit que solo trae
  código:

  | Tarea | Commit | Árbol previo (rojo) | Test clave | ¿Base? |
  |---|---|---|---|---|
  | 1 | `68e4c21a` | `607bb4a3600ed68479b3ebfa251b56049b24264b` | `PhoneNumberTest`, `TemplateCatalogTest` | no |
  | 2 | `f0bbf819` | `68e4c21a8e1f0377b4ed98418f1876d6c61951f9` | `ConsentRegistryTest` | sí |
  | 3 | `18456e17` | `f0bbf81929c933fd001b102b792431e4d929c7e4` | `MetaCloudGatewayTest` | no |
  | 4 | `25c494b8` | `18456e17590c1cc4a0d633dce8f51f66015fccee` | `WhatsAppNotifierTest` | rojo no (falla al cargar), verde sí |
  | 5 | `d24e45c2` | `25c494b8` | `WhatsAppWebhookTest` | sí |
  | 6 | `15b15fdf` | `d24e45c2` | `PurgeWhatsAppMessagesTest` | sí |

- Los arreglos de la revisión traen su test en el mismo commit: `c6c9fc0a` y `61a71078` (`ConsentimientoVigenteUnicoTest`),
  `8edb7011` (`EstadosDelProveedorTest`), `e086c77d` (`ParametrosNoTextualesTest`, sin base) y `e5cbe1fd`
  (`AvisoQueSeCaeTest`). El árbol previo a los cuatro es `522ab375790b2d82bc7aa87ba4468219b550da6e`. Ninguno de esos
  tests existe en `522ab375`, y no cambiaron entre `61a71078` y `b913bcb4`.
- `tests/Pest.php:16-18` no activa `RefreshDatabase` global. `PhoneNumberTest`, `TemplateCatalogTest`,
  `MetaCloudGatewayTest` y `ParametrosNoTextualesTest` no tocan la base y corren en local en unos 3 s (58 pasadas). Los
  demás usan `uses(RefreshDatabase::class)`: su rojo y su verde solo los puede dar el CI.
- `WhatsAppNotifierTest.php:26` declara una clase que implementa `SendsWhatsApp`. Antes de la tarea 4 esa interfaz no
  existe y PHP corta con un error fatal **al cargar el archivo**: el rojo es local y no toca la base. Por lo mismo, en
  un PR ese archivo cortaría la suite entera, así que la rama de rojo A lo saca.
- `composer.lock` no cambia en la rama (`git diff --quiet origin/develop HEAD -- composer.json composer.lock` sale 0).
  El `vendor/` del worktree sirve para los árboles viejos (hardlink con `cp -al`, tras comprobar con `cmp`).
- La superficie de `r7-whatsapp-superficies` (`bd9f6139`…`a5f8748f`) está montada sobre esta misma rama. Su
  `verificacion.txt` no tiene marcas retiradas: el rojo de la tarea 1 (líneas 1-494, `exit=2`) y el de
  `RevokeConsentYaRevocadaTest` (978-1002, `Failed asserting that false is true`) valen. Su última revisión
  (`revision-3.md`, 1-dic) quedó en CAMBIOS por `docs/superpowers/specs/2026-11-29-r7-whatsapp-transaccional-design.md:313-314`,
  líneas del commit `b913bcb4` de César. Eso lo decide César: va en «Para César».

### El CI de develop hoy no deja leer ni el rojo ni el verde

- El job «Pint + Pest» corta en `composer audit` **antes** de Pest por el aviso de Filament GHSA-qv43-q4qj-j3gv
  (`<5.12.1`; por ejemplo, el run 46821274702 del 2-dic). La corrección es el PR #178 (Filament 5.12.4), abierto y con
  «Pint + Pest» en verde.
- «Secretos (gitleaks)», en el paso que revisa el historial, falla en todas las ramas con 3 hallazgos (también en #178).
- El CI de PR hace checkout del merge con develop (`.github/workflows/ci.yml:84`, sin `ref:`). Cuando #178 entre a
  develop, los PR de este carril se prueban con el `composer.lock` nuevo sin tocar la rama. No hace falta rebase ni
  merge. La rama no está atrasada: `HEAD..origin/develop` = 0 y el merge-base es a62d497a. La rama remota quedó en
  `a5f8748f`, un commit detrás del local.


### Defectos de fondo (cada uno es una tarea bugfix)

- **D1, Tarea 3. La excepción del driver lleva datos personales al log.** `app/WhatsApp/Jobs/SendWhatsAppMessage.php:105-122`
  atrapa la excepción del driver, devuelve la fila a la cola y **relanza la misma excepción** (`throw $e;`, :121). El
  comentario de :119-120 («su mensaje NO se guarda») es falso. El worker reporta la excepción en cada intento (mensaje
  y cadena de previas, al log), y al agotar los intentos la guarda en `failed_jobs.exception`, que `whatsapp:purgar`
  no limpia. Un driver que copie la petición en su excepción dejaría ahí el número y los parámetros: un cliente HTTP
  con `->throw()` o un BSP, ambos previstos en la spec. Contradice `CHANGELOG.md` («el número nunca aparece en claro en
  un log») y la minimización de la Ley 21.719. El driver de Meta de hoy no lo gatilla (`MetaCloudGateway.php:86-117`).
- **D2, Tarea 4. IDOR por clave de idempotencia.** `app/WhatsApp/WhatsAppNotifier.php` (`send`, tras
  `buscarPorClave`, y `otraVez`) devuelve la fila de la clave aunque sea de **otro número**. Quien llama recibe el
  `WhatsAppMessage` ajeno (número cifrado que el cast descifra, parámetros, estado). Cada sistema es un despliegue por
  negocio (spec, «Sin multi-inquilino»), así que el destinatario es el `phone_hash`. Mismo número: idempotente, como
  hoy (`WhatsAppNotifierTest`, «la misma clave no envía dos veces»).
- **D3, Tarea 5. Enumeración de consentimientos.** `app/WhatsApp/Actions/RevokeConsent.php:31-33` hace `findOrFail`
  **antes** de `authorize`. Sin permiso, un id inexistente da `ModelNotFoundException` y uno existente da
  `AuthorizationException`: se puede enumerar qué ids hay. La policy (`WhatsAppConsentPolicy::revoke`) solo mira el
  permiso. Con permiso, un id inexistente sigue siendo `ModelNotFoundException`
  (`SuperficiesDelNegocioTest`, «dar de baja un consentimiento que no existe no revela nada más que eso», que se
  mantiene).
- **D4, Tarea 6. Una baja atrasada revoca un consentimiento posterior.** `app/WhatsApp/WebhookPayloadReader.php:106-141`
  descarta el `timestamp` del mensaje entrante, y `ProcessWhatsAppWebhook.php:59-61` llama a `revokeByHash` sin
  límite. Meta puede entregar el webhook atrasado o repetido, y el job corre en una cola. Si la persona mandó BAJA y
  después volvió a aceptar, la baja vieja cierra la aceptación nueva y deja una traza falsa (revocada por WhatsApp
  después de haber aceptado). Lo correcto: la baja cierra solo lo otorgado hasta su instante, mismo segundo incluido.
  Sin instante válido cierra todo lo vigente, como hoy: ante la duda, la baja gana.
  - **Test que se reemplaza:** `tests/Feature/WhatsApp/WhatsAppWebhookTest.php`, `it('una palabra de baja por WhatsApp revoca el consentimiento', …)`
    (líneas 188-213; la línea a cambiar es la 201). Su mensaje trae `'timestamp' => '1749416383'` (junio de 2025), anterior al consentimiento que el
    mismo test otorga «ahora». Fija justo el comportamiento contrario. En la Tarea 6, **solo esa línea de ese test**
    pasa a `'timestamp' => (string) now()->getTimestamp(),`. La misma cifra en
    `it('a la cola solo viajan estados y seudónimos, nunca el número ni el nombre', …)` (línea 224) no se toca.
  - Riesgo aceptado: el corte depende del reloj del servidor (NTP). Ambos lados redondean al segundo: Laravel guarda
    `granted_at` como `Y-m-d H:i:s` y Meta manda segundos.
  - `SuperficiesDelNegocioTest`, «leer el cuerpo de Meta es del dominio, no del controlador» (366-396), destructura `[$estados, $bajas]`:
    sigue valiendo, porque `read()` agrega un tercer elemento y no cambia los dos primeros.
    `WhatsAppWebhookTest` («a la cola solo viajan…», 215-237) compara `stopPhoneHashes` y `statuses`: sigue valiendo,
    porque el job agrega una propiedad opcional `stopInstants`, con clave de seudónimo y sin número.

### `pest.sh`: se saca de lo versionado (Tarea 7)

`.superpowers/minimax/r7-whatsapp/pest.sh` está versionado en la rama (`git ls-files .superpowers`). Lo revisé:

- Las contraseñas (`raiz_local`, `sistema_pass`) son solo de prueba. `sistema_pass` es la misma de
  `.github/workflows/ci.yml:42,54,74,78` y de `.env.example:95`. Es un MariaDB desechable en `127.0.0.1:33717`.
- El Docker **no es el del CI**: levanta contenedores en el host del constructor (`docker run -d … mariadb:11` y
  `hefesto-scaffold-app:release-20261122`).
- El CI no lo usa: `grep -rn pest.sh .github Makefile` no encuentra nada.

Por lo tanto sale de lo versionado con `git rm --cached`, sin borrar la copia local. `.gitignore:54` ya ignora
`.superpowers/`, así que **no hace falta tocar `.gitignore`**: la Tarea 7 lo comprueba con `git check-ignore`. El
historial lo conserva, pero no agrega secretos nuevos para gitleaks: son las mismas contraseñas de prueba del CI.

### Otros

- La spec cita `2026-11-30-plataforma-unificada-design.md`, que todavía no está en develop (vive en
  `feature/plataforma-unificada-spec`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es evidencia rehecha y cuatro arreglos de causa puntuales (envolver una excepción, comparar el destinatario, autorizar antes de buscar, acotar una baja por fecha); no hay tres casos de variación del mismo eje ni acoplamiento probado que lo justifiquen.

## Para César (sin tarea)

- **Seudónimo atado a `APP_KEY`** (`app/WhatsApp/PhoneNumber.php:83-86`, también `ip_hash` en `ConsentRegistry.php:92`).
  Al rotar la clave, los `phone_hash` viejos dejan de coincidir. Falla cerrado (no se envía nada sin consentimiento
  encontrado), pero obliga a volver a pedir el consentimiento, y la baja por WhatsApp no encuentra el registro viejo.
  Alternativa: una clave propia para seudónimos (`WHATSAPP_PSEUDONYM_KEY`) que no rote con la de la aplicación.
- **Plazo de purga de los consentimientos revocados** (Ley 21.719). Hoy no se purgan nunca: `whatsapp:purgar` solo
  limpia mensajes. La spec propone 5 años como prueba ante reclamos (pregunta 4 abierta). Hay que fijar el plazo y la
  base de licitud de esa conservación, y después programar la purga del número cifrado.
- **Spec, líneas 313-314** (`docs/superpowers/specs/2026-11-29-r7-whatsapp-transaccional-design.md`, commit `b913bcb4`):
  la objeción de `r7-whatsapp-superficies/revision-3.md` («el plan Intermedio incluye WhatsApp» es una decisión
  comercial ajena a R7). Dejarla porque es decisión de César o sacarla. El PR real no sale de borrador sin esa decisión.

## Reglas del constructor (valen en todas las tareas)

- Constructor **solo Claude** (headless; sonnet basta): zona con datos personales. Nada de MiniMax, Codex, Gemini ni
  otro proveedor.
- TDD en las tareas 3 a 6: el test va en **su propio commit, antes del código**, con el asunto exacto del plan (lo
  comprueba `comprobar-tdd.sh`). Commits locales con `git commit --only -- <rutas>`, en español, con el porqué y
  **sin ninguna atribución a IA** (ni `Co-Authored-By`). Sin push, sin merge, sin rebase, sin `git stash`, sin cambiar
  de rama en el worktree principal. Ningún test existente se modifica, salvo la línea indicada en la Tarea 6.
- **Nada de carga en el Xeon.** Solo se corren en local los comandos literales de este plan: Pest sobre los archivos
  sin base (`PhoneNumberTest`, `TemplateCatalogTest`, `MetaCloudGatewayTest`, `ParametrosNoTextualesTest`,
  `BajaConInstanteTest`), `php -l`, Pint `--test` sobre los archivos tocados, `red-team-fuzzer` y
  `universal-pattern-detector` (escanean solo el diff, unos 3 s). Prohibido: Pest con base, `pest.sh`,
  `~/bin/carga-segura`, PHPStan completo, Pint sobre todo el repo, la suite completa y `composer install`. Eso lo
  corre el CI del PR. El pre-commit del repo corre Pint y PHPStan **solo sobre los archivos staged**: se tolera, y no
  se salta con `--no-verify`.
- Seguridad: prohibido Docker (no hay `## Docker permitido`). Prohibido mirar procesos o contenedores ajenos, leer
  `.env*` o variables `*_PASSWORD`, `*_TOKEN`, `*_KEY` o `*_SECRET`, y editar a mano `verificacion.txt`, cualquier
  archivo bajo `.superpowers/` o `~/.local/state`. `verificacion.txt` solo lo escribe `verificar.sh`.
  **Única excepción:** en la Tarea 7, `git rm --cached` de `.superpowers/minimax/r7-whatsapp/pest.sh`. Saca el archivo
  del índice y no lo modifica ni lo borra. Datos de prueba ficticios: nunca datos ni seeds reales. Si algo exige romper
  una regla, escribir `.superpowers/minimax/r7-whatsapp-r2/bloqueo.md` con el motivo exacto y parar esa tarea.
- Worktrees temporales: solo los de este plan, bajo `/home/cesar/ai-worktrees/r7wa2-*`, y se borran al terminar cada
  tarea con la limpieza indicada, que comprueba la ruta antes de borrar.
- Todo comando de verificación va con `bash $S/verificar.sh r7-whatsapp-r2 <N|final> [--rojo] '<cmd>'`, desde el
  worktree principal y **tal cual está escrito**. Los comandos de rojo salen con 1 solo si el rojo queda demostrado
  (árbol correcto y fallo por la razón esperada), y con 0 en cualquier otro caso: con `--rojo`, un 0 queda registrado
  como rojo inválido.
- Orden: tareas 1 → 8 y después la verificación final. La Tarea 8 necesita los commits de test de las tareas 3 a 6.

## Tarea 1: rojo real y verde local de las pruebas sin base (tareas 1, 3 y 4, y el arreglo de parámetros)

Archivos: ninguno del repo. Worktrees temporales `r7wa2-rojo-{t1,t3,t4,param}`.

1. Preparar (comandos sueltos, sin `verificar.sh`):

```bash
R=/home/cesar/ai-worktrees/hefesto-r7-whatsapp
for par in t1:607bb4a3600ed68479b3ebfa251b56049b24264b t3:f0bbf81929c933fd001b102b792431e4d929c7e4 t4:18456e17590c1cc4a0d633dce8f51f66015fccee param:8edb7011742736079050d5622a92a9a4082187b5; do
  d=/home/cesar/ai-worktrees/r7wa2-rojo-${par%%:*}
  git -C "$R" worktree add --detach "$d" "${par#*:}" || exit 1
  cmp -s "$R/composer.lock" "$d/composer.lock" || { echo "composer.lock distinto en $d"; exit 1; }
  cp -al "$R/vendor" "$d/vendor" || exit 1
done
git -C "$R" show e086c77dcbe878b13013072264f4929ecf6e37f2:tests/Feature/WhatsApp/ParametrosNoTextualesTest.php > /home/cesar/ai-worktrees/r7wa2-rojo-param/tests/Feature/WhatsApp/ParametrosNoTextualesTest.php
```

Si `cmp` falla, probar con `/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo/{composer.lock,vendor}`. Si tampoco
coincide, escribir `bloqueo.md` (no correr `composer install`).

2. Rojos (desde `/home/cesar/ai-worktrees/hefesto-r7-whatsapp`):

```bash
bash $S/verificar.sh r7-whatsapp-r2 1 --rojo 'cd /home/cesar/ai-worktrees/r7wa2-rojo-t1 && test "$(git rev-parse HEAD)" = 607bb4a3600ed68479b3ebfa251b56049b24264b || exit 0; o="$(./vendor/bin/pest --colors=never tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/TemplateCatalogTest.php 2>&1)"; rc=$?; grep -E "not found|Tests:" <<<"$o" | sort | uniq -c; [ "$rc" -ne 0 ] && grep -qF "Class \"App\WhatsApp\PhoneNumber\" not found" <<<"$o" && grep -qF "Class \"App\WhatsApp\TemplateCatalog\" not found" <<<"$o" && ! grep -q SQLSTATE <<<"$o" && exit 1; exit 0'
bash $S/verificar.sh r7-whatsapp-r2 1 --rojo 'cd /home/cesar/ai-worktrees/r7wa2-rojo-t3 && test "$(git rev-parse HEAD)" = f0bbf81929c933fd001b102b792431e4d929c7e4 || exit 0; o="$(./vendor/bin/pest --colors=never tests/Feature/WhatsApp/MetaCloudGatewayTest.php 2>&1)"; rc=$?; grep -E "Unresolvable|Tests:" <<<"$o" | sort | uniq -c; [ "$rc" -ne 0 ] && grep -qE "Tests: +20 failed \(0 assertions\)" <<<"$o" && grep -qF "in class App\WhatsApp\TemplateCatalog" <<<"$o" && exit 1; exit 0'
bash $S/verificar.sh r7-whatsapp-r2 1 --rojo 'cd /home/cesar/ai-worktrees/r7wa2-rojo-t4 && test "$(git rev-parse HEAD)" = 18456e17590c1cc4a0d633dce8f51f66015fccee || exit 0; o="$(./vendor/bin/pest --colors=never tests/Feature/WhatsApp/WhatsAppNotifierTest.php 2>&1)"; rc=$?; grep -E "not found" <<<"$o"; [ "$rc" -ne 0 ] && grep -qF "Interface \"App\WhatsApp\Contracts\SendsWhatsApp\" not found" <<<"$o" && ! grep -q SQLSTATE <<<"$o" && exit 1; exit 0'
bash $S/verificar.sh r7-whatsapp-r2 1 --rojo 'cd /home/cesar/ai-worktrees/r7wa2-rojo-param && test "$(git rev-parse HEAD)" = 8edb7011742736079050d5622a92a9a4082187b5 || exit 0; test "$(git hash-object tests/Feature/WhatsApp/ParametrosNoTextualesTest.php)" = "$(git rev-parse e086c77dcbe878b13013072264f4929ecf6e37f2:tests/Feature/WhatsApp/ParametrosNoTextualesTest.php)" || exit 0; o="$(./vendor/bin/pest --colors=never tests/Feature/WhatsApp/ParametrosNoTextualesTest.php 2>&1)"; rc=$?; grep -E "Failed asserting|Tests:" <<<"$o" | sort | uniq -c; [ "$rc" -ne 0 ] && grep -qF "Failed asserting that an instance of class TypeError is an instance of class InvalidArgumentException" <<<"$o" && exit 1; exit 0'
```

Salida esperada (el arquitecto la comprobó el 2-dic): los cuatro con `exit=1` y verificar.sh con 0.
- t1: `Tests: 33 failed`, con `Class "App\WhatsApp\PhoneNumber" not found` (13) y `…TemplateCatalog" not found` (10).
- t3: `Tests: 20 failed (0 assertions)`, todos por `Unresolvable dependency … in class App\WhatsApp\TemplateCatalog`
  (el binding que crea la tarea 3).
- t4: `Interface "App\WhatsApp\Contracts\SendsWhatsApp" not found`.
- param: `Tests: 5 failed`, 4 por `TypeError` en vez de `InvalidArgumentException`.

3. Verde (en el worktree real):

```bash
bash $S/verificar.sh r7-whatsapp-r2 1 './vendor/bin/pest --colors=never tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/TemplateCatalogTest.php tests/Feature/WhatsApp/MetaCloudGatewayTest.php tests/Feature/WhatsApp/ParametrosNoTextualesTest.php'
```

Esperado: `Tests: 58 passed (136 assertions)`, `exit=0`. El verde de `WhatsAppNotifierTest` (tarea 4) necesita base:
lo da el CI del PR real (verificación final).

4. Limpiar:

```bash
R=/home/cesar/ai-worktrees/hefesto-r7-whatsapp
for d in t1 t3 t4 param; do p=/home/cesar/ai-worktrees/r7wa2-rojo-$d; git -C "$R" worktree list --porcelain | grep -qx "worktree $p" && git -C "$R" worktree remove --force "$p"; done; git -C "$R" worktree prune
```

Criterios: cuatro bloques `rojo=1 exit=1` y un bloque verde `rojo=0 exit=0` en `tarea=1`. No quedan worktrees
`r7wa2-rojo-*`. El repo queda intacto.

## Tarea 2: ramas de rojo remoto para las pruebas con base (sin push)

Archivos: ninguno de `feature/r7-whatsapp-spec`. Se crean dos ramas locales que **nunca se fusionan**:

- `test/r7-whatsapp-r2-rojo-a` = árbol de la tarea 1 (`68e4c21a`, con los tests de aceptación ya presentes) menos
  `WhatsAppNotifierTest.php`. Rojo de las tareas 2, 5 y 6.
- `test/r7-whatsapp-r2-rojo-b` = árbol previo a los arreglos (`522ab375`) más los tres tests de arreglo con base. Rojo
  de `ConsentimientoVigenteUnicoTest`, `EstadosDelProveedorTest` y `AvisoQueSeCaeTest`.

```bash
R=/home/cesar/ai-worktrees/hefesto-r7-whatsapp
A=/home/cesar/ai-worktrees/r7wa2-rama-a; B=/home/cesar/ai-worktrees/r7wa2-rama-b
git -C "$R" worktree add -b test/r7-whatsapp-r2-rojo-a "$A" 68e4c21a8e1f0377b4ed98418f1876d6c61951f9
git -C "$A" rm -q tests/Feature/WhatsApp/WhatsAppNotifierTest.php
git -C "$A" commit -q -m "test(r7-r2): rama de rojo remoto A, no se fusiona" -m "Tareas 2, 5 y 6 de r7-whatsapp contra el árbol de la tarea 1. Sin WhatsAppNotifierTest: declara una clase que implementa una interfaz que todavía no existe y su error fatal cortaría la suite entera; su rojo se registra en local."
git -C "$R" worktree add -b test/r7-whatsapp-r2-rojo-b "$B" 522ab375790b2d82bc7aa87ba4468219b550da6e
git -C "$B" checkout b913bcb4921ff7d705b59e5afad42e80263dd533 -- tests/Feature/WhatsApp/AvisoQueSeCaeTest.php tests/Feature/WhatsApp/ConsentimientoVigenteUnicoTest.php tests/Feature/WhatsApp/EstadosDelProveedorTest.php
git -C "$B" commit -q -m "test(r7-r2): rama de rojo remoto B, no se fusiona" -m "Los tests de los arreglos de la revisión de r7-whatsapp contra el árbol previo a esos arreglos (522ab375)."
for p in "$A" "$B"; do git -C "$R" worktree list --porcelain | grep -qx "worktree $p" && git -C "$R" worktree remove "$p"; done; git -C "$R" worktree prune
```

Verificación (local, sin red):

```bash
bash $S/verificar.sh r7-whatsapp-r2 2 'git rev-parse --verify -q refs/heads/test/r7-whatsapp-r2-rojo-a >/dev/null && test "$(git rev-parse test/r7-whatsapp-r2-rojo-a^)" = 68e4c21a8e1f0377b4ed98418f1876d6c61951f9 && test "$(git diff --name-status test/r7-whatsapp-r2-rojo-a^ test/r7-whatsapp-r2-rojo-a)" = "$(printf "D\ttests/Feature/WhatsApp/WhatsAppNotifierTest.php")" && test "$(git rev-parse test/r7-whatsapp-r2-rojo-b^)" = 522ab375790b2d82bc7aa87ba4468219b550da6e && test "$(git diff --name-only test/r7-whatsapp-r2-rojo-b^ test/r7-whatsapp-r2-rojo-b | tr "\n" " ")" = "tests/Feature/WhatsApp/AvisoQueSeCaeTest.php tests/Feature/WhatsApp/ConsentimientoVigenteUnicoTest.php tests/Feature/WhatsApp/EstadosDelProveedorTest.php " && git diff --quiet b913bcb4921ff7d705b59e5afad42e80263dd533 test/r7-whatsapp-r2-rojo-b -- tests/Feature/WhatsApp/AvisoQueSeCaeTest.php tests/Feature/WhatsApp/ConsentimientoVigenteUnicoTest.php tests/Feature/WhatsApp/EstadosDelProveedorTest.php && echo RAMAS_DE_ROJO_OK'
```

Esperado: `RAMAS_DE_ROJO_OK`, `exit=0`. El rojo remoto de estas ramas lo registra el coordinador (Cierre, pasos C2
y C3) con `rojo-pr.sh`, bajo `tarea=2`.

## Tarea 3: bugfix, la excepción del driver no lleva el número ni los parámetros al log

Archivos exactos:
- `tests/Feature/WhatsApp/ExcepcionDelDriverSinDatosTest.php` (nuevo, **commit propio antes del código**);
- `app/WhatsApp/Exceptions/WhatsAppSendFailed.php` (nuevo);
- `app/WhatsApp/Jobs/SendWhatsAppMessage.php` (solo el bloque `catch` de :105-122 y el `use`);
- `CHANGELOG.md` (una viñeta).

### 3.1 Test, escrito primero y commiteado solo

`tests/Feature/WhatsApp/ExcepcionDelDriverSinDatosTest.php`, literal:

```php
<?php

declare(strict_types=1);

use App\Models\WhatsAppMessage;
use App\WhatsApp\ConsentRegistry;
use App\WhatsApp\ConsentSource;
use App\WhatsApp\Contracts\WhatsAppGateway;
use App\WhatsApp\Exceptions\WhatsAppSendFailed;
use App\WhatsApp\Jobs\SendWhatsAppMessage;
use App\WhatsApp\PhoneNumber;
use App\WhatsApp\SendResult;
use App\WhatsApp\TemplateDefinition;
use App\WhatsApp\TemplateMessage;
use App\WhatsApp\WhatsAppNotifier;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Queue;

/*
 * Una excepción del driver no puede llevar datos personales al log.
 *
 * El job relanza para que el worker reintente, y el worker escribe la
 * excepción (mensaje y cadena de previas) en el log y en `failed_jobs`, que
 * `whatsapp:purgar` no limpia. Un driver que copie la petición en su mensaje
 * (un cliente HTTP con `->throw()`, un BSP) dejaría ahí el número y los
 * parámetros. El job reemplaza la excepción por una propia, sin esos datos.
 */

uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('whatsapp.enabled', true);
    config()->set('whatsapp.driver', 'fake');
    config()->set('whatsapp.queue', 'notifications');
    config()->set('whatsapp.business_name', 'Panadería Ejemplo');
    config()->set('whatsapp.default_country_code', '56');

    Queue::fake();

    $numero = PhoneNumber::fromInput('+56 9 1234 5678');
    app(ConsentRegistry::class)->grant(
        $numero,
        ConsentSource::Checkout,
        'Acepto recibir por WhatsApp avisos de mis pedidos de Panadería Ejemplo.',
    );

    app()->instance(WhatsAppGateway::class, new class implements WhatsAppGateway
    {
        public function send(PhoneNumber $to, TemplateDefinition $template, array $parameters): SendResult
        {
            throw new RuntimeException(
                'POST to='.$to->digits().' customer_name='.$parameters['customer_name'],
                0,
                new RuntimeException('previa '.$to->e164()),
            );
        }
    });

    $this->mensaje = app(WhatsAppNotifier::class)->send($numero, new TemplateMessage('order_update', [
        'customer_name' => 'Rosa Ficticia',
        'order_number' => 'B-200',
        'order_status' => 'confirmado',
    ]), 'order:200:confirmado');
});

it('la excepción del driver se reemplaza por una sin número, sin parámetros y sin la cadena previa', function (): void {
    $lanzada = null;

    try {
        app()->call([new SendWhatsAppMessage($this->mensaje->id), 'handle']);
    } catch (Throwable $e) {
        $lanzada = $e;
    }

    expect($lanzada)->toBeInstanceOf(WhatsAppSendFailed::class)
        ->and($lanzada)->toBeInstanceOf(RuntimeException::class)
        ->and($lanzada->getMessage())->not->toContain('56912345678')
        ->and($lanzada->getMessage())->not->toContain('Rosa')
        ->and($lanzada->getMessage())->toContain('RuntimeException')
        ->and($lanzada->getPrevious())->toBeNull();
});

it('el aviso vuelve a la cola igual que antes', function (): void {
    try {
        app()->call([new SendWhatsAppMessage($this->mensaje->id), 'handle']);
    } catch (WhatsAppSendFailed) {
        // Esperado: el worker reintenta.
    }

    expect($this->mensaje->fresh()->status)->toBe(WhatsAppMessage::STATUS_QUEUED);
});
```

(El arquitecto comprobó `php -l` y `pint --test` de este archivo.) Commit de test:
`git commit --only -m "test(whatsapp): una excepción del driver no puede llevar el número al log" -- tests/Feature/WhatsApp/ExcepcionDelDriverSinDatosTest.php`.
Ese test usa base: el constructor no lo corre. Su rojo remoto sale de la rama C (Tarea 8; Cierre, paso C4).

### 3.2 Código

`app/WhatsApp/Exceptions/WhatsAppSendFailed.php`, literal:

```php
<?php

declare(strict_types=1);

namespace App\WhatsApp\Exceptions;

/**
 * El driver de WhatsApp falló al enviar.
 *
 * Reemplaza a la excepción del driver cuando el job la relanza para que el
 * worker reintente: el worker escribe la excepción en el log y en
 * `failed_jobs`, y el mensaje original y su cadena de previas pueden traer el
 * número o los parámetros. Esta lleva un mensaje FIJO con la clase de la
 * excepción original y ninguna excepción previa.
 */
final class WhatsAppSendFailed extends \RuntimeException
{
    public static function fromDriver(\Throwable $e): self
    {
        return new self('El driver de WhatsApp falló al enviar ('.$e::class.').');
    }
}
```

En `app/WhatsApp/Jobs/SendWhatsAppMessage.php`:
- agregar `use App\WhatsApp\Exceptions\WhatsAppSendFailed;` en orden alfabético con los demás `use`;
- reemplazar las líneas :119-121:

```php
            // La excepción se propaga para que el worker reintente, pero su
            // mensaje NO se guarda: puede traer el número del destinatario.
            throw $e;
```

por:

```php
            // Se relanza para que el worker reintente, pero NO la del driver:
            // el worker la escribe en el log y en `failed_jobs`, y su mensaje
            // (o su cadena de previas) puede traer el número o los parámetros.
            // Va una propia, con mensaje fijo y sin la excepción previa.
            throw WhatsAppSendFailed::fromDriver($e);
```

Nada más en ese archivo. `WhatsAppSendFailed` extiende `RuntimeException`, así que
`AvisoQueSeCaeTest.php` (`->toThrow(RuntimeException::class)`) sigue valiendo sin tocarlo.

En `CHANGELOG.md`, dentro de «### WhatsApp transaccional (R7)», justo **antes** de la viñeta que empieza con
«- Fuera de alcance en esta vuelta:», agregar (las tareas 4 a 6 agregan las suyas en el mismo lugar, en orden):

```markdown
- Si el driver revienta, el job relanza `WhatsAppSendFailed` con un mensaje fijo (solo la clase de la excepción
  original, sin su mensaje ni sus excepciones previas): el worker escribe la excepción en el log y en `failed_jobs`,
  y ahí no pueden quedar el número ni los parámetros.
```

Commit de arreglo:
`git commit --only -m "fix(whatsapp): la excepción del driver no llega al log con el número" -m "<porqué en una o dos líneas>" -- app/WhatsApp/Exceptions/WhatsAppSendFailed.php app/WhatsApp/Jobs/SendWhatsAppMessage.php CHANGELOG.md`.

### 3.3 Verificación local de la tarea

```bash
bash $S/verificar.sh r7-whatsapp-r2 3 'php -l app/WhatsApp/Exceptions/WhatsAppSendFailed.php && php -l app/WhatsApp/Jobs/SendWhatsAppMessage.php && php -l tests/Feature/WhatsApp/ExcepcionDelDriverSinDatosTest.php && ./vendor/bin/pint --test app/WhatsApp/Exceptions/WhatsAppSendFailed.php app/WhatsApp/Jobs/SendWhatsAppMessage.php tests/Feature/WhatsApp/ExcepcionDelDriverSinDatosTest.php'
bash $S/verificar.sh r7-whatsapp-r2 3 'bash .superpowers/minimax/r7-whatsapp-r2/comprobar-tdd.sh b913bcb4921ff7d705b59e5afad42e80263dd533 "test(whatsapp): una excepción del driver no puede llevar el número al log" "fix(whatsapp): la excepción del driver no llega al log con el número" tests/Feature/WhatsApp/ExcepcionDelDriverSinDatosTest.php && ! git grep -nF "throw \$e;" -- app/WhatsApp/Jobs/SendWhatsAppMessage.php && git grep -qF "throw WhatsAppSendFailed::fromDriver(\$e);" -- app/WhatsApp/Jobs/SendWhatsAppMessage.php && echo TAREA_3_OK'
```

Esperado: `exit=0` en los dos, `TDD_OK …` y `TAREA_3_OK`. El verde con base (los 2 tests nuevos y
`AvisoQueSeCaeTest`) lo da el CI del PR real (paso C5).

Criterios: el test es el literal de 3.1 y entra en un commit anterior al código. La excepción relanzada no lleva el
mensaje ni la previa del driver. El aviso vuelve a `queued` como antes. No se toca ningún otro test.

## Tarea 4: bugfix, una clave de idempotencia no entrega el aviso de otro número (D2)

Archivos exactos: `tests/Feature/WhatsApp/IdempotenciaPorDestinatarioTest.php` (nuevo, commit propio antes del
código); `app/WhatsApp/Exceptions/IdempotencyKeyConflict.php` (nuevo); `app/WhatsApp/WhatsAppNotifier.php`;
`CHANGELOG.md`.

### 4.1 Test (literal; el arquitecto comprobó `php -l` y `pint --test`)

```php
<?php

declare(strict_types=1);

use App\Models\WhatsAppMessage;
use App\WhatsApp\ConsentRegistry;
use App\WhatsApp\ConsentSource;
use App\WhatsApp\Exceptions\IdempotencyKeyConflict;
use App\WhatsApp\PhoneNumber;
use App\WhatsApp\TemplateMessage;
use App\WhatsApp\WhatsAppNotifier;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Queue;

/*
 * Una clave de idempotencia no sirve para otro número.
 *
 * Con la misma clave, el notificador devolvía la fila existente aunque fuera
 * de otra persona: quien llama recibía el aviso ajeno (número cifrado,
 * parámetros, estado). Ahora se rechaza con una excepción de mensaje fijo, que
 * no nombra la clave ni ningún número. Con el mismo número sigue siendo
 * idempotente.
 */

uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('whatsapp.enabled', true);
    config()->set('whatsapp.driver', 'fake');
    config()->set('whatsapp.queue', 'notifications');
    config()->set('whatsapp.business_name', 'Panadería Ejemplo');
    config()->set('whatsapp.default_country_code', '56');

    Queue::fake();

    $this->ana = PhoneNumber::fromInput('+56912345678');
    $this->beto = PhoneNumber::fromInput('+56987654321');
    app(ConsentRegistry::class)->grant(
        $this->ana,
        ConsentSource::Checkout,
        'Acepto recibir por WhatsApp avisos de mis pedidos de Panadería Ejemplo.',
    );
    $this->avisos = app(WhatsAppNotifier::class);
});

function r7r2Pedido(string $nombre): TemplateMessage
{
    return new TemplateMessage('order_update', [
        'customer_name' => $nombre,
        'order_number' => 'C-300',
        'order_status' => 'confirmado',
    ]);
}

it('la misma clave con otro número se rechaza sin entregar la fila ajena', function (): void {
    $this->avisos->send($this->ana, r7r2Pedido('Ana Ficticia'), 'order:300:confirmado');

    $error = null;

    try {
        $this->avisos->send($this->beto, r7r2Pedido('Beto Ficticio'), 'order:300:confirmado');
    } catch (Throwable $e) {
        $error = $e;
    }

    expect($error)->toBeInstanceOf(IdempotencyKeyConflict::class)
        ->and($error?->getMessage())->toBe('La clave de idempotencia ya se usó para otro destinatario.')
        ->and(WhatsAppMessage::query()->count())->toBe(1);
});

it('también se rechaza cuando la fila existente quedó bloqueada por falta de consentimiento', function (): void {
    $bloqueada = $this->avisos->send($this->beto, r7r2Pedido('Beto Ficticio'), 'order:301:confirmado');

    expect($bloqueada->status)->toBe(WhatsAppMessage::STATUS_BLOCKED_NO_CONSENT)
        ->and(fn () => $this->avisos->send($this->ana, r7r2Pedido('Ana Ficticia'), 'order:301:confirmado'))
        ->toThrow(IdempotencyKeyConflict::class, 'La clave de idempotencia ya se usó para otro destinatario.');
});

it('la misma clave con el mismo número sigue siendo idempotente', function (): void {
    $uno = $this->avisos->send($this->ana, r7r2Pedido('Ana Ficticia'), 'order:302:confirmado');
    $otro = $this->avisos->send(PhoneNumber::fromInput('+56 9 1234 5678'), r7r2Pedido('Ana Ficticia'), 'order:302:confirmado');

    expect($otro->id)->toBe($uno->id)
        ->and(WhatsAppMessage::query()->count())->toBe(1);
});
```

Commit de test:
`git commit --only -m "test(whatsapp): una clave de idempotencia no sirve para otro número" -- tests/Feature/WhatsApp/IdempotenciaPorDestinatarioTest.php`.
Usa base: el rojo es remoto (rama C).

### 4.2 Código

`app/WhatsApp/Exceptions/IdempotencyKeyConflict.php`, literal:

```php
<?php

declare(strict_types=1);

namespace App\WhatsApp\Exceptions;

/**
 * La clave de idempotencia ya se usó para otro destinatario.
 *
 * Devolver esa fila le entregaría a quien llama el aviso de otra persona (su
 * número cifrado, sus parámetros y su estado). El mensaje es FIJO: no nombra
 * la clave ni ningún número.
 */
final class IdempotencyKeyConflict extends \LogicException {}
```

En `app/WhatsApp/WhatsAppNotifier.php`:
- agregar `use App\WhatsApp\Exceptions\IdempotencyKeyConflict;` en orden alfabético;
- en `send()`, reemplazar

```php
        if ($existente !== null) {
            return $existente;
        }
```

  por

```php
        if ($existente !== null) {
            return $this->delMismoDestinatario($existente, $to);
        }
```

- en `send()`, reemplazar **las dos** apariciones de `$this->otraVez($idempotencyKey)` por
  `$this->delMismoDestinatario($this->otraVez($idempotencyKey), $to)`. Así la carrera de la clave única también
  compara el destinatario;
- agregar el método privado (debajo de `otraVez`) y documentar `@throws IdempotencyKeyConflict` en el docblock de
  `send()`:

```php
    /**
     * La fila de la clave, solo si es del mismo destinatario.
     *
     * La misma clave con otro número no es un reintento: es un error de quien
     * llama, y devolver la fila le entregaría el aviso de otra persona.
     *
     * @throws IdempotencyKeyConflict
     */
    private function delMismoDestinatario(WhatsAppMessage $fila, PhoneNumber $to): WhatsAppMessage
    {
        if (! hash_equals($fila->phone_hash, $to->hash())) {
            throw new IdempotencyKeyConflict('La clave de idempotencia ya se usó para otro destinatario.');
        }

        return $fila;
    }
```

`CHANGELOG.md` (mismo lugar que en la Tarea 3, después de la viñeta de esa tarea):

```markdown
- La misma clave de idempotencia con otro número se rechaza con `IdempotencyKeyConflict` (mensaje fijo, sin la clave
  ni el número) en vez de devolver el aviso de otra persona. Con el mismo número sigue siendo idempotente.
```

Commit de arreglo:
`git commit --only -m "fix(whatsapp): la clave de idempotencia de otro número se rechaza" -m "<porqué>" -- app/WhatsApp/Exceptions/IdempotencyKeyConflict.php app/WhatsApp/WhatsAppNotifier.php CHANGELOG.md`.

### 4.3 Verificación local

```bash
bash $S/verificar.sh r7-whatsapp-r2 4 'php -l app/WhatsApp/Exceptions/IdempotencyKeyConflict.php && php -l app/WhatsApp/WhatsAppNotifier.php && php -l tests/Feature/WhatsApp/IdempotenciaPorDestinatarioTest.php && ./vendor/bin/pint --test app/WhatsApp/Exceptions/IdempotencyKeyConflict.php app/WhatsApp/WhatsAppNotifier.php tests/Feature/WhatsApp/IdempotenciaPorDestinatarioTest.php'
bash $S/verificar.sh r7-whatsapp-r2 4 'bash .superpowers/minimax/r7-whatsapp-r2/comprobar-tdd.sh b913bcb4921ff7d705b59e5afad42e80263dd533 "test(whatsapp): una clave de idempotencia no sirve para otro número" "fix(whatsapp): la clave de idempotencia de otro número se rechaza" tests/Feature/WhatsApp/IdempotenciaPorDestinatarioTest.php && test "$(git grep -cF "delMismoDestinatario(" -- app/WhatsApp/WhatsAppNotifier.php | cut -d: -f2)" = 4 && echo TAREA_4_OK'
```

Esperado: `exit=0`, `TDD_OK …`, `TAREA_4_OK`. `delMismoDestinatario(` aparece 4 veces: la definición, la clave
existente y las dos carreras.

## Tarea 5: bugfix, dar de baja sin permiso no revela si el consentimiento existe (D3)

Archivos exactos: `tests/Feature/WhatsApp/RevokeConsentSinEnumeracionTest.php` (nuevo, commit propio antes del
código); `app/WhatsApp/Actions/RevokeConsent.php`; `CHANGELOG.md`.

### 5.1 Test (literal; comprobado con `php -l` y `pint --test`)

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\WhatsApp\Actions\RevokeConsent;
use App\WhatsApp\ConsentRegistry;
use App\WhatsApp\ConsentSource;
use App\WhatsApp\PhoneNumber;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\PermissionRegistrar;

/*
 * Dar de baja sin permiso no revela si el consentimiento existe.
 *
 * La acción buscaba la fila antes de autorizar: sin permiso, un id que no
 * existe daba «no encontrado» y uno que sí existía daba «prohibido», así que
 * se podía enumerar qué ids hay. Ahora autoriza primero: sin permiso, las dos
 * respuestas son la misma.
 */

uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('whatsapp.business_name', 'Panadería Ejemplo');
    config()->set('whatsapp.default_country_code', '56');

    $this->consentimiento = app(ConsentRegistry::class)->grant(
        PhoneNumber::fromInput('+56912345678'),
        ConsentSource::Checkout,
        'Acepto recibir por WhatsApp avisos de Panadería Ejemplo.',
    );
});

/**
 * @param  list<string>  $permisos
 */
function r7r2Persona(array $permisos = []): User
{
    Permission::findOrCreate('revoke_whatsapp_consent', 'web');

    $persona = User::factory()->create();
    $persona->givePermissionTo($permisos);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    return $persona->refresh();
}

/**
 * La respuesta de la acción, reducida a lo que ve quien llama.
 *
 * @return array{0: string, 1: string, 2: int|string}
 */
function r7r2RespuestaDeBaja(User $persona, int $id): array
{
    try {
        app(RevokeConsent::class)->handle($persona, $id);
    } catch (Throwable $e) {
        return [$e::class, $e->getMessage(), $e->getCode()];
    }

    return ['sin excepción', '', 0];
}

it('sin permiso, un id que existe y uno que no dan la misma respuesta', function (): void {
    $persona = r7r2Persona();

    $existente = r7r2RespuestaDeBaja($persona, $this->consentimiento->id);
    $inexistente = r7r2RespuestaDeBaja($persona, $this->consentimiento->id + 1000);

    expect($existente[0])->toBe(AuthorizationException::class)
        ->and($inexistente)->toBe($existente)
        ->and($this->consentimiento->fresh()?->isActive())->toBeTrue();
});

it('con permiso, un id que no existe sigue siendo «no encontrado»', function (): void {
    $persona = r7r2Persona(['revoke_whatsapp_consent']);

    expect(fn () => app(RevokeConsent::class)->handle($persona, $this->consentimiento->id + 1000))
        ->toThrow(ModelNotFoundException::class);
});
```

Commit de test:
`git commit --only -m "test(whatsapp): dar de baja sin permiso no revela si el consentimiento existe" -- tests/Feature/WhatsApp/RevokeConsentSinEnumeracionTest.php`.
Usa base: el rojo es remoto (rama C).

### 5.2 Código

En `app/WhatsApp/Actions/RevokeConsent.php`, reemplazar

```php
        $consent = WhatsAppConsent::query()->findOrFail($consentId);

        Gate::forUser($actor)->authorize('revoke', $consent);
```

por

```php
        // Autoriza ANTES de buscar: sin permiso, un id que existe y uno que no
        // dan la misma AuthorizationException, y nadie puede enumerar qué ids
        // hay. La policy solo mira el permiso; con la fila real se autoriza
        // otra vez por si algún día mira algo de la fila.
        Gate::forUser($actor)->authorize('revoke', new WhatsAppConsent);

        $consent = WhatsAppConsent::query()->findOrFail($consentId);

        Gate::forUser($actor)->authorize('revoke', $consent);
```

Nada más en ese archivo: la policy no cambia, y el atajo de «ya revocada» queda donde está.

`CHANGELOG.md` (después de la viñeta de la Tarea 4):

```markdown
- `RevokeConsent` autoriza antes de buscar: sin permiso, un consentimiento que existe y uno que no dan la misma
  respuesta, así que no se puede enumerar qué ids hay.
```

Commit de arreglo:
`git commit --only -m "fix(whatsapp): la baja desde el negocio autoriza antes de buscar" -m "<porqué>" -- app/WhatsApp/Actions/RevokeConsent.php CHANGELOG.md`.

### 5.3 Verificación local

```bash
bash $S/verificar.sh r7-whatsapp-r2 5 'php -l app/WhatsApp/Actions/RevokeConsent.php && php -l tests/Feature/WhatsApp/RevokeConsentSinEnumeracionTest.php && ./vendor/bin/pint --test app/WhatsApp/Actions/RevokeConsent.php tests/Feature/WhatsApp/RevokeConsentSinEnumeracionTest.php'
bash $S/verificar.sh r7-whatsapp-r2 5 'bash .superpowers/minimax/r7-whatsapp-r2/comprobar-tdd.sh b913bcb4921ff7d705b59e5afad42e80263dd533 "test(whatsapp): dar de baja sin permiso no revela si el consentimiento existe" "fix(whatsapp): la baja desde el negocio autoriza antes de buscar" tests/Feature/WhatsApp/RevokeConsentSinEnumeracionTest.php && test "$(git grep -nE "authorize\(.revoke., new WhatsAppConsent\)|findOrFail\(" -- app/WhatsApp/Actions/RevokeConsent.php | head -1 | grep -c "new WhatsAppConsent")" = 1 && echo TAREA_5_OK'
```

Esperado: `exit=0`, `TDD_OK …`, `TAREA_5_OK` (la autorización con `new WhatsAppConsent` aparece antes que `findOrFail`).

## Tarea 6: bugfix, una baja atrasada no cierra un consentimiento posterior (D4)

Archivos exactos:
- tests, en un commit propio antes del código: `tests/Feature/WhatsApp/BajaConInstanteTest.php` (nuevo, **sin
  base**), `tests/Feature/WhatsApp/BajaAtrasadaTest.php` (nuevo, con base) y
  `tests/Feature/WhatsApp/WhatsAppWebhookTest.php` (**solo la línea 201**, ver abajo);
- código: `app/WhatsApp/WebhookPayloadReader.php`, `app/WhatsApp/Jobs/ProcessWhatsAppWebhook.php`,
  `app/WhatsApp/ConsentRegistry.php`, `app/Http/Controllers/Api/V1/WhatsAppWebhookController.php`, `CHANGELOG.md`.

### 6.1 Tests (literales; comprobados con `php -l` y `pint --test`)

`tests/Feature/WhatsApp/BajaConInstanteTest.php`:

```php
<?php

declare(strict_types=1);

use App\WhatsApp\PhoneNumber;
use App\WhatsApp\WebhookPayloadReader;

/*
 * La baja viaja con el instante en que la persona la mandó.
 *
 * Sin base: es la lectura del cuerpo de Meta. Con ese instante, el job cierra
 * solo los consentimientos otorgados hasta ese momento (BajaAtrasadaTest).
 * Una baja sin instante válido no lleva ninguno: se cierra todo lo vigente,
 * como antes, porque ante la duda la baja gana.
 */

beforeEach(function (): void {
    config()->set('whatsapp.phone_number_id', '106540352242922');
    config()->set('whatsapp.default_country_code', '56');
    config()->set('whatsapp.stop_keywords', ['BAJA', 'STOP']);
});

/**
 * @param  list<array<string, mixed>>  $mensajes
 */
function r7r2CuerpoDeBajas(array $mensajes): object
{
    $cuerpo = json_decode(json_encode([
        'object' => 'whatsapp_business_account',
        'entry' => [[
            'changes' => [[
                'field' => 'messages',
                'value' => [
                    'metadata' => ['phone_number_id' => '106540352242922'],
                    'messages' => $mensajes,
                ],
            ]],
        ]],
    ], JSON_THROW_ON_ERROR));

    assert(is_object($cuerpo));

    return $cuerpo;
}

it('la baja viaja con el instante en que la persona la mandó', function (): void {
    $hash = PhoneNumber::fromInput('+56912345678')->hash();

    $resultado = app(WebhookPayloadReader::class)->read(r7r2CuerpoDeBajas([
        ['type' => 'text', 'from' => '56912345678', 'timestamp' => '1764680000', 'text' => ['body' => 'BAJA']],
    ]));

    expect($resultado)->toHaveCount(3)
        ->and($resultado[1])->toBe([$hash])
        ->and($resultado[2])->toBe([$hash => 1764680000]);
});

it('si la misma persona manda dos bajas, cuenta la más reciente', function (): void {
    $hash = PhoneNumber::fromInput('+56912345678')->hash();

    $resultado = app(WebhookPayloadReader::class)->read(r7r2CuerpoDeBajas([
        ['type' => 'text', 'from' => '56912345678', 'timestamp' => '1764680100', 'text' => ['body' => 'STOP']],
        ['type' => 'text', 'from' => '56912345678', 'timestamp' => '1764680000', 'text' => ['body' => 'BAJA']],
    ]));

    expect($resultado)->toHaveCount(3)
        ->and($resultado[2])->toBe([$hash => 1764680100]);
});

it('una baja sin instante válido no lleva instante, aunque otra del mismo número sí lo traiga', function (): void {
    $ana = PhoneNumber::fromInput('+56912345678')->hash();
    $beto = PhoneNumber::fromInput('+56987654321')->hash();

    $resultado = app(WebhookPayloadReader::class)->read(r7r2CuerpoDeBajas([
        ['type' => 'text', 'from' => '56912345678', 'timestamp' => '1764680000', 'text' => ['body' => 'BAJA']],
        ['type' => 'text', 'from' => '56912345678', 'text' => ['body' => 'BAJA']],
        ['type' => 'text', 'from' => '56987654321', 'timestamp' => 'ayer', 'text' => ['body' => 'BAJA']],
    ]));

    expect($resultado)->toHaveCount(3)
        ->and($resultado[1])->toBe([$ana, $ana, $beto])
        ->and($resultado[2])->toBe([]);
});
```

`tests/Feature/WhatsApp/BajaAtrasadaTest.php`:

```php
<?php

declare(strict_types=1);

use App\WhatsApp\ConsentRegistry;
use App\WhatsApp\ConsentSource;
use App\WhatsApp\PhoneNumber;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Testing\TestResponse;

/*
 * Una baja que llega tarde no cierra un consentimiento dado después.
 *
 * Meta puede entregar el webhook atrasado o repetido, y el job corre en una
 * cola: si la persona mandó BAJA y después volvió a aceptar, la baja vieja no
 * puede borrar su aceptación nueva. La baja cierra los consentimientos
 * otorgados hasta el instante en que la persona la mandó (mismo segundo
 * incluido); sin instante válido, cierra todo lo vigente.
 */

uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('whatsapp.enabled', true);
    config()->set('whatsapp.driver', 'fake');
    config()->set('whatsapp.app_secret', 'secreto-de-prueba-r7r2');
    config()->set('whatsapp.phone_number_id', '106540352242922');
    config()->set('whatsapp.business_name', 'Panadería Ejemplo');
    config()->set('whatsapp.default_country_code', '56');
    config()->set('whatsapp.stop_keywords', ['BAJA', 'STOP']);

    Carbon::setTestNow(Carbon::parse('2026-12-02 10:00:00'));

    $this->numero = PhoneNumber::fromInput('+56912345678');
    $this->registro = app(ConsentRegistry::class);
    $this->registro->grant(
        $this->numero,
        ConsentSource::Checkout,
        'Acepto recibir por WhatsApp avisos de Panadería Ejemplo.',
    );
});

afterEach(function (): void {
    Carbon::setTestNow();
});

function r7r2PostBaja(?string $momento): TestResponse
{
    $mensaje = ['from' => '56912345678', 'id' => 'wamid.R7R2', 'type' => 'text', 'text' => ['body' => 'BAJA']];

    if ($momento !== null) {
        $mensaje['timestamp'] = $momento;
    }

    $cuerpo = json_encode([
        'object' => 'whatsapp_business_account',
        'entry' => [[
            'id' => '102290129340398',
            'changes' => [[
                'field' => 'messages',
                'value' => [
                    'messaging_product' => 'whatsapp',
                    'metadata' => ['display_phone_number' => '15550783881', 'phone_number_id' => '106540352242922'],
                    'messages' => [$mensaje],
                ],
            ]],
        ]],
    ], JSON_THROW_ON_ERROR);

    return test()->call('POST', '/api/v1/webhooks/whatsapp', [], [], [], [
        'CONTENT_TYPE' => 'application/json',
        'HTTP_X_HUB_SIGNATURE_256' => 'sha256='.hash_hmac('sha256', $cuerpo, 'secreto-de-prueba-r7r2'),
    ], $cuerpo);
}

it('una baja mandada antes de un consentimiento nuevo no lo cierra', function (): void {
    r7r2PostBaja((string) now()->subMinute()->getTimestamp())->assertOk();

    expect($this->registro->activeFor($this->numero))->not->toBeNull();
});

it('una baja mandada después del consentimiento lo cierra', function (): void {
    r7r2PostBaja((string) now()->addMinute()->getTimestamp())->assertOk();

    expect($this->registro->activeFor($this->numero))->toBeNull();
});

it('una baja del mismo segundo del consentimiento lo cierra', function (): void {
    r7r2PostBaja((string) now()->getTimestamp())->assertOk();

    expect($this->registro->activeFor($this->numero))->toBeNull();
});

it('una baja sin instante válido cierra todo lo vigente', function (?string $momento): void {
    r7r2PostBaja($momento)->assertOk();

    expect($this->registro->activeFor($this->numero))->toBeNull();
})->with([
    'sin timestamp' => [null],
    'timestamp que no es número' => ['ayer'],
]);
```

**Test que se reemplaza** (lo pidió el coordinador): `tests/Feature/WhatsApp/WhatsAppWebhookTest.php`,
`it('una palabra de baja por WhatsApp revoca el consentimiento', …)` (líneas 188-213). Fija lo contrario de D4,
porque manda la baja con fecha de junio de 2025 contra un consentimiento de «ahora». Se cambia **solo la línea 201**,
de

```php
            'timestamp' => '1749416383',
```

a

```php
            'timestamp' => (string) now()->getTimestamp(),
```

La línea 224 (`it('a la cola solo viajan estados y seudónimos…')`) tiene la misma cifra y **no se toca**.

Commit de tests:
`git commit --only -m "test(whatsapp): una baja atrasada no cierra un consentimiento posterior" -m "Reemplaza el instante del test «una palabra de baja por WhatsApp revoca el consentimiento»: mandaba una baja de 2025 contra un consentimiento de ahora y fijaba justo el defecto." -- tests/Feature/WhatsApp/BajaConInstanteTest.php tests/Feature/WhatsApp/BajaAtrasadaTest.php tests/Feature/WhatsApp/WhatsAppWebhookTest.php`.

### 6.2 Rojo local (inmediatamente después del commit de tests, antes de tocar `app/`)

```bash
bash $S/verificar.sh r7-whatsapp-r2 6 --rojo 'git grep -qF "stopInstants" -- app && exit 0; test -z "$(git status --porcelain -- app)" || exit 0; o="$(./vendor/bin/pest --colors=never tests/Feature/WhatsApp/BajaConInstanteTest.php 2>&1)"; rc=$?; grep -E "Failed asserting|Tests:" <<<"$o" | sort | uniq -c; [ "$rc" -ne 0 ] && grep -qE "Tests: +3 failed \(3 assertions\)" <<<"$o" && [ "$(grep -cF "Failed asserting that actual size 2 matches expected size 3." <<<"$o")" -eq 3 ] && exit 1; exit 0'
```

Esperado (el arquitecto lo comprobó sobre `b913bcb4` con este test): `Tests: 3 failed (3 assertions)` y 3 veces
`Failed asserting that actual size 2 matches expected size 3.`, `exit=1`. `BajaAtrasadaTest` usa base: su rojo es
remoto (rama C).

### 6.3 Código

`app/WhatsApp/WebhookPayloadReader.php`:
- docblock de `read()`: «Lo que hay que mirar del cuerpo de Meta: los estados, las bajas y el instante de cada baja.»
  y `@return array{0: list<array{id: string, status: string, timestamp: int, error_code: int|null}>, 1: list<string>, 2: array<string, int>}`;
- en `read()`, declarar `$instantes = [];` (con `/** @var array<string, int|null> $instantes */`) junto a `$bajas` y
  reemplazar

```php
                foreach ($this->bajasDe($value) as $hash) {
                    $bajas[] = $hash;
                }
```

  por

```php
                foreach ($this->bajasDe($value) as [$hash, $momento]) {
                    $bajas[] = $hash;
                    // La más reciente cuenta; si alguna baja de ese número no
                    // trae instante válido, no hay instante: se cierra todo.
                    $instantes[$hash] = array_key_exists($hash, $instantes)
                        ? ($instantes[$hash] === null || $momento === null ? null : max($instantes[$hash], $momento))
                        : $momento;
                }
```

  y el `return` por `return [$estados, $bajas, array_filter($instantes, fn (?int $momento): bool => $momento !== null)];`;
- `bajasDe()`: docblock «Los seudónimos de quienes pidieron la baja, con el instante (segundos UTC) en que la
  mandaron, o null si no vino uno válido.» y `@return list<array{0: string, 1: int|null}>`. Antes del `try`, calcular

```php
            $crudo = data_get($mensaje, 'timestamp');
            $momento = (is_string($crudo) || is_int($crudo)) && preg_match('/^\d{1,12}$/', (string) $crudo) === 1
                ? (int) $crudo
                : null;
```

  y empujar `$bajas[] = [PhoneNumber::fromInput('+'.$remitente)->hash(), $momento];`.

`app/WhatsApp/Jobs/ProcessWhatsAppWebhook.php`:
- constructor: agregar el tercer parámetro `public readonly array $stopInstants = [],` y documentarlo con
  `@param  array<string, int>  $stopInstants  instante (segundos UTC) de la baja, por seudónimo`;
- en `handle()`, reemplazar

```php
        foreach ($this->stopPhoneHashes as $hash) {
            $consents->revokeByHash($hash, ConsentSource::WhatsAppInbound);
        }
```

  por

```php
        // Una baja cierra solo lo otorgado hasta el instante en que la persona
        // la mandó: si después volvió a aceptar, una baja atrasada o repetida
        // no borra esa aceptación. Sin instante, se cierra todo lo vigente.
        foreach (array_unique($this->stopPhoneHashes) as $hash) {
            $instante = $this->stopInstants[$hash] ?? null;

            $consents->revokeByHash(
                $hash,
                ConsentSource::WhatsAppInbound,
                $instante === null ? null : $this->momentoDe($instante),
            );
        }
```

`app/WhatsApp/ConsentRegistry.php`:
- `use Carbon\CarbonInterface;`;
- `revokeByHash` pasa a
  `public function revokeByHash(string $phoneHash, ConsentSource $source, ?CarbonInterface $grantedUpTo = null): bool`.
  Docblock: «Con `$grantedUpTo`, solo cierra los consentimientos otorgados hasta ese instante (inclusive).» Cuerpo:

```php
        $consulta = WhatsAppConsent::query()
            ->where('phone_hash', $phoneHash)
            ->where('purpose', self::PURPOSE)
            ->whereNull('revoked_at');

        if ($grantedUpTo !== null) {
            $consulta->where('granted_at', '<=', $grantedUpTo);
        }

        $cerrados = $consulta->update([
            'revoked_at' => now(),
            'revocation_source' => $source->value,
            'active_phone_hash' => null,
        ]);

        return $cerrados > 0;
```

`app/Http/Controllers/Api/V1/WhatsAppWebhookController.php:103-107`: `[$estados, $bajas, $instantes] = $this->reader->read($payload);`
y `ProcessWhatsAppWebhook::dispatch($estados, $bajas, $instantes);`. La condición `if` no cambia.

`CHANGELOG.md` (después de la viñeta de la Tarea 5):

```markdown
- Una baja por WhatsApp cierra solo los consentimientos otorgados hasta el instante en que la persona la mandó: una
  baja atrasada o repetida no borra una aceptación posterior. Sin instante válido, cierra todo lo vigente.
```

Commit de arreglo:
`git commit --only -m "fix(whatsapp): la baja por WhatsApp solo cierra consentimientos anteriores a ella" -m "<porqué>" -- app/WhatsApp/WebhookPayloadReader.php app/WhatsApp/Jobs/ProcessWhatsAppWebhook.php app/WhatsApp/ConsentRegistry.php app/Http/Controllers/Api/V1/WhatsAppWebhookController.php CHANGELOG.md`.

### 6.4 Verificación local

```bash
bash $S/verificar.sh r7-whatsapp-r2 6 './vendor/bin/pest --colors=never tests/Feature/WhatsApp/BajaConInstanteTest.php'
bash $S/verificar.sh r7-whatsapp-r2 6 'php -l app/WhatsApp/WebhookPayloadReader.php && php -l app/WhatsApp/Jobs/ProcessWhatsAppWebhook.php && php -l app/WhatsApp/ConsentRegistry.php && php -l app/Http/Controllers/Api/V1/WhatsAppWebhookController.php && php -l tests/Feature/WhatsApp/BajaAtrasadaTest.php && ./vendor/bin/pint --test app/WhatsApp/WebhookPayloadReader.php app/WhatsApp/Jobs/ProcessWhatsAppWebhook.php app/WhatsApp/ConsentRegistry.php app/Http/Controllers/Api/V1/WhatsAppWebhookController.php tests/Feature/WhatsApp/BajaConInstanteTest.php tests/Feature/WhatsApp/BajaAtrasadaTest.php tests/Feature/WhatsApp/WhatsAppWebhookTest.php'
bash $S/verificar.sh r7-whatsapp-r2 6 'bash .superpowers/minimax/r7-whatsapp-r2/comprobar-tdd.sh b913bcb4921ff7d705b59e5afad42e80263dd533 "test(whatsapp): una baja atrasada no cierra un consentimiento posterior" "fix(whatsapp): la baja por WhatsApp solo cierra consentimientos anteriores a ella" tests/Feature/WhatsApp/BajaAtrasadaTest.php tests/Feature/WhatsApp/BajaConInstanteTest.php tests/Feature/WhatsApp/WhatsAppWebhookTest.php && test "$(git diff b913bcb4921ff7d705b59e5afad42e80263dd533 HEAD --numstat -- tests/Feature/WhatsApp/WhatsAppWebhookTest.php | cut -f1,2)" = "$(printf "1\t1")" && echo TAREA_6_OK'
```

Esperado: `Tests: 3 passed`, `exit=0` en los tres, `TDD_OK …` y `TAREA_6_OK`. El último comando comprueba que de
`WhatsAppWebhookTest.php` cambió exactamente una línea.

## Tarea 7: `pest.sh` sale de lo versionado, sin borrar la copia local

Archivos: solo el índice de git para `.superpowers/minimax/r7-whatsapp/pest.sh`. No se toca `.gitignore`: la línea 54
ya ignora `.superpowers/`.

```bash
test -z "$(git diff --cached --name-only)" || { echo "hay cosas staged ajenas: bloqueo.md"; exit 1; }
git rm --cached -q .superpowers/minimax/r7-whatsapp/pest.sh
test "$(git diff --cached --name-only)" = ".superpowers/minimax/r7-whatsapp/pest.sh" && git commit -q -m "chore(r7): pest.sh deja de estar versionado" -m "Levantaba MariaDB con Docker en el host del constructor y el CI no lo usa; la copia local queda, ignorada por .gitignore (.superpowers/)."
```

(Aquí no se usa `--only`: un path ignorado no se puede pasar a `--only` sin volver a agregarlo. La guarda de la
primera línea asegura que no entra nada ajeno.)

```bash
bash $S/verificar.sh r7-whatsapp-r2 7 '! git ls-files --error-unmatch .superpowers/minimax/r7-whatsapp/pest.sh >/dev/null 2>&1 && test -s .superpowers/minimax/r7-whatsapp/pest.sh && git check-ignore -q .superpowers/minimax/r7-whatsapp/pest.sh && test "$(git log -1 --format=%s)" = "chore(r7): pest.sh deja de estar versionado" && test "$(git diff-tree --no-commit-id --name-status -r HEAD)" = "$(printf "D\t.superpowers/minimax/r7-whatsapp/pest.sh")" && echo PEST_SH_FUERA_DE_GIT'
```

Esperado: `PEST_SH_FUERA_DE_GIT`, `exit=0`.

## Tarea 8: rama de rojo remoto C para los tests con base de las tareas 3 a 6 (sin push)

`test/r7-whatsapp-r2-rojo-c` = `b913bcb4` (el código de hoy, sin ningún arreglo de este plan) más los cuatro tests
con base nuevos, tal como quedaron commiteados. No lleva `BajaConInstanteTest` (su rojo es local) ni el cambio de
`WhatsAppWebhookTest`.

```bash
R=/home/cesar/ai-worktrees/hefesto-r7-whatsapp; C=/home/cesar/ai-worktrees/r7wa2-rama-c
git -C "$R" worktree add -b test/r7-whatsapp-r2-rojo-c "$C" b913bcb4921ff7d705b59e5afad42e80263dd533
git -C "$C" checkout feature/r7-whatsapp-spec -- tests/Feature/WhatsApp/ExcepcionDelDriverSinDatosTest.php tests/Feature/WhatsApp/IdempotenciaPorDestinatarioTest.php tests/Feature/WhatsApp/RevokeConsentSinEnumeracionTest.php tests/Feature/WhatsApp/BajaAtrasadaTest.php
git -C "$C" commit -q -m "test(r7-r2): rama de rojo remoto C, no se fusiona" -m "Los tests con base de las tareas 3 a 6 de r7-whatsapp-r2 contra el código previo a sus arreglos (b913bcb4)."
git -C "$R" worktree list --porcelain | grep -qx "worktree $C" && git -C "$R" worktree remove "$C"; git -C "$R" worktree prune
```

```bash
bash $S/verificar.sh r7-whatsapp-r2 8 'test "$(git rev-parse test/r7-whatsapp-r2-rojo-c^)" = b913bcb4921ff7d705b59e5afad42e80263dd533 && test "$(git diff --name-only test/r7-whatsapp-r2-rojo-c^ test/r7-whatsapp-r2-rojo-c | tr "\n" " ")" = "tests/Feature/WhatsApp/BajaAtrasadaTest.php tests/Feature/WhatsApp/ExcepcionDelDriverSinDatosTest.php tests/Feature/WhatsApp/IdempotenciaPorDestinatarioTest.php tests/Feature/WhatsApp/RevokeConsentSinEnumeracionTest.php " && git diff --quiet HEAD test/r7-whatsapp-r2-rojo-c -- tests/Feature/WhatsApp/BajaAtrasadaTest.php tests/Feature/WhatsApp/ExcepcionDelDriverSinDatosTest.php tests/Feature/WhatsApp/IdempotenciaPorDestinatarioTest.php tests/Feature/WhatsApp/RevokeConsentSinEnumeracionTest.php && echo RAMA_C_OK'
```

Esperado: `RAMA_C_OK`, `exit=0`. El rojo remoto lo registra el coordinador (paso C4) con una clase por tarea.

## Verificación final (constructor)

En este orden, cada uno con `bash $S/verificar.sh r7-whatsapp-r2 final '<cmd>'`:

1. `./vendor/bin/pest --colors=never tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/TemplateCatalogTest.php tests/Feature/WhatsApp/MetaCloudGatewayTest.php tests/Feature/WhatsApp/ParametrosNoTextualesTest.php tests/Feature/WhatsApp/BajaConInstanteTest.php` → `61 passed`.
2. `red-team-fuzzer .` → `0 ALTO, 0 MEDIO`, salida 0.
3. `universal-pattern-detector --with-semgrep .` → salida 0. Los hallazgos BAJO de estilo ya están evaluados: sin
   patrón.

Después: `git status --short` limpio salvo `.superpowers/`, sin push. Reporte breve en
`.superpowers/minimax/r7-whatsapp-r2/reporte.md`: los commits de cada tarea, las tres ramas de rojo y sus sha.

## Cierre

**Constructor:** termina en la verificación final. `git status --short` limpio salvo `.superpowers/`. Nada de push,
PR ni cierre de PR.

**Coordinador** (todo desde `/home/cesar/ai-worktrees/hefesto-r7-whatsapp`; los CI de uno en uno para no cargar el
Xeon; push con `SKIP_PREPUSH_TESTS=1`; cuenta personal de `gh`):

- **C0. Antes de sellar y de construir.**
  - Versionar el plan y sus dos scripts:
    `git add -f .superpowers/minimax/r7-whatsapp-r2/plan.md .superpowers/minimax/r7-whatsapp-r2/rojo-pr.sh .superpowers/minimax/r7-whatsapp-r2/comprobar-tdd.sh && git commit --only -m "plan(r7-whatsapp-r2): evidencia desde cero y cuatro arreglos de WhatsApp" -- .superpowers/minimax/r7-whatsapp-r2/plan.md .superpowers/minimax/r7-whatsapp-r2/rojo-pr.sh .superpowers/minimax/r7-whatsapp-r2/comprobar-tdd.sh`.
  - Sellar: `bash $S/claude-arquitecto.sh sellar r7-whatsapp-r2`. Constructor Claude (`CONSTRUCTOR_MODELO=sonnet`),
    nunca `minimax-construye.sh`.
- **C1. Prerrequisitos del CI**, antes de cualquier push:
  - #178 fusionado en develop (`gh pr view 178 -R buguenocesar92/hefesto-scaffold --json state -q .state` dice
    `MERGED`). Sin eso, `composer audit` corta antes de Pest y no se lee ningún rojo ni verde.
  - Los 3 hallazgos de gitleaks del historial resueltos en develop. Sin eso, el verde nunca queda todo
    `pass|skipping`.
  - No rebasear ni fusionar develop en la rama: el CI ya prueba el merge, y los sha del plan tienen que seguir
    existiendo.
  - Anotar `SHA_A`, `SHA_B` y `SHA_C` con `git rev-parse test/r7-whatsapp-r2-rojo-{a,b,c}`.
- **C2. Rojo A** (tareas 2, 5 y 6 de r7):
  - `SKIP_PREPUSH_TESTS=1 git push origin test/r7-whatsapp-r2-rojo-a`
  - `gh pr create -R buguenocesar92/hefesto-scaffold --draft --base develop --head test/r7-whatsapp-r2-rojo-a --title "NO FUSIONAR: rojo remoto r7-whatsapp-r2 (A)" --body "Solo evidencia TDD de r7-whatsapp-r2: se cierra sin fusionar."`
  - `bash $S/verificar.sh r7-whatsapp-r2 2 --rojo 'bash .superpowers/minimax/r7-whatsapp-r2/rojo-pr.sh <PR_A> <SHA_A> ConsentRegistryTest WhatsAppWebhookTest PurgeWhatsAppMessagesTest'`
- **C3. Rojo B** (arreglos de la revisión de r7): igual que C2, con la rama `-b`, título «(B)» y
  `… 2 --rojo '… rojo-pr.sh <PR_B> <SHA_B> ConsentimientoVigenteUnicoTest EstadosDelProveedorTest AvisoQueSeCaeTest'`.
- **C4. Rojo C** (bugfixes de este plan): push de la rama `-c` y PR borrador «(C)», como en C2. Con los checks
  terminados, una corrida por tarea (la segunda en adelante vuelve al instante):
  - `bash $S/verificar.sh r7-whatsapp-r2 3 --rojo 'bash .superpowers/minimax/r7-whatsapp-r2/rojo-pr.sh <PR_C> <SHA_C> ExcepcionDelDriverSinDatosTest'`
  - `… 4 --rojo '… rojo-pr.sh <PR_C> <SHA_C> IdempotenciaPorDestinatarioTest'`
  - `… 5 --rojo '… rojo-pr.sh <PR_C> <SHA_C> RevokeConsentSinEnumeracionTest'`
  - `… 6 --rojo '… rojo-pr.sh <PR_C> <SHA_C> BajaAtrasadaTest'`
  - Cada una espera `ROJO DEMOSTRADO`, `exit=1`.
- **C5. Verde en el PR real.**
  - `SKIP_PREPUSH_TESTS=1 git push origin feature/r7-whatsapp-spec` (avance rápido desde `a5f8748f`).
  - `gh pr create -R buguenocesar92/hefesto-scaffold --draft --base develop --head feature/r7-whatsapp-spec --title "R7: WhatsApp transaccional con consentimiento" --body-file <cuerpo sin atribución a IA>`.
  - `bash /home/cesar/ai-worktrees/_planes-respaldo/verde-pr.sh r7-whatsapp-r2 final hefesto-scaffold <PR>`.
    Cubre la suite completa con base: las tareas 2 a 6 de r7 (incluido el verde de `WhatsAppNotifierTest`), los
    arreglos de la revisión, las superficies, las tareas 3 a 6 de este plan, PHPStan, Pint, gitleaks y E2E.
- **C6.** `bash $S/claude-arquitecto.sh revisar r7-whatsapp-r2`, con la cadena vigente; en zona sensible, confirmar
  con otra casa.
- **C7. Limpieza tras el veredicto.** Cerrar los PR A, B y C sin fusionar:
  `gh pr close <PR_X> -R buguenocesar92/hefesto-scaffold --delete-branch`, y `git branch -D` de las ramas locales que
  queden. El PR real sale de borrador solo con APROBADO y con las decisiones de «Para César».

**Conteo de evidencia esperada en `verificacion.txt` de r7-whatsapp-r2:**

- Rojos locales: 5 (tarea 1: t1, t3, t4 y param; tarea 6: `BajaConInstanteTest`).
- Rojos remotos: 6 corridas de `rojo-pr.sh` (C2 y C3 en la tarea 2; C4 en las tareas 3, 4, 5 y 6), que cubren 10
  clases de test.
- Verdes locales: tareas 1 a 8 y 3 de la final. Verde remoto: 1 (`verde-pr.sh` final).

## Fuera de alcance

- Tocar `.superpowers/minimax/r7-whatsapp/` o `.superpowers/minimax/r7-whatsapp-superficies/`, salvo el
  `git rm --cached` de `pest.sh` de la Tarea 7. Archivar o editar cualquier `verificacion.txt` viejo.
- Lo de «Para César»: la clave del seudónimo, la purga de consentimientos revocados y las líneas 313-314 de la spec.
- Cambiar la policy de consentimientos, el texto de aceptación o las vistas.
- El arreglo de Filament (#178) y el de gitleaks del historial de develop: van en sus propios carriles.
- Pantallas, rutas, controladores nuevos, drivers de BSP y R9.
- Rebase o merge de develop en la rama; push, PR y cierre de PR por parte del constructor.

PLAN_LISTO
