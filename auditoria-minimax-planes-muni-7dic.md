# Auditoría de planes municipales (MiniMax, 7-dic-2026) — encargo B2

Auditoría de forma y contenido de 5 planes, sin llamadas a LLM externos, solo lectura. No se modificó ningún plan,
worktree ni repo. Para los tres planes sin sellar el veredicto es **de forma y contenido**, no un sellado.

Planos auditados (rutas absolutas):

1. `/home/cesar/ai-worktrees/control-acceso-graneros-volcado-cifrado/.superpowers/minimax/volcado-previo-cifrado/plan.md` (muni, sin sellar, r5)
2. `/home/cesar/ai-worktrees/plat-notebook-islas/.superpowers/minimax/notebook-todas-las-islas/plan.md` (plataforma, sin sellar, r5)
3. `/home/cesar/ai-worktrees/ferias-api-graneros-respaldo-cifrado/.superpowers/minimax/rotar-credenciales-h1/plan.md` (ferias, sin sellar)
4. `/home/cesar/.local/state/minimax-arquitecto/mfa-passkey-admin-5bfeca65cdd1/mfa-minimo-por-rol-a/plan.md` (MFA, sellado)
5. `/home/cesar/.local/state/minimax-arquitecto/mfa-passkey-admin-5bfeca65cdd1/mfa-minimo-por-rol-b/plan.md` (MFA, sellado)

En el informe, «plan.md:N» sin ruta es el plan del apartado correspondiente; cuando se cita código del repo se da la
ruta completa.

---

## 1. control-acceso-graneros — `volcado-previo-cifrado` (sin sellar)

**Veredicto: OBJECIONES — 2 de fondo, 2 de forma/media.**

### Preguntas de la sección D (4)

**D1.1 ¿El volcado va en pipe `mariadb-dump | gzip | age -r <pública de respaldo-graneros>` sin escribir nunca un `.sql` en claro, ni siquiera temporal?**
Sí, y con prueba automática en dos niveles.
- Implementación exigida: `plan.md:558-562` — `if ! $COMPOSE exec -T db sh -c 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-dump -uroot … --databases "$MARIADB_DATABASE" --add-drop-database' | LC_ALL=C awk … | gzip -6 | age -r "$CLAVE_AGE" -o "$PARCIAL"; then`. El `age` escribe con `-o`, nunca con `>` (`plan.md:562`), y el archivo final se renombra desde `<destino>.sql.gz.age.parcial` (`plan.md:549-550`, `571-572`).
- Test estático (a) `plan.md:354-377`: ninguna redirección `>` a archivo dentro del bloque (solo `>/dev/null`), ningún nombre `.sql`/`.sql.gz` en todo el workflow y ningún `mariadb-dump -u` fuera del bloque (`plan.md:358-363`).
- Test de comportamiento `plan.md:324-334` (`volcadoCifradoSinNadaEnClaro`): en runtime no queda ningún `.sql`, `.sql.gz`, `.parcial` ni `.cola`, y el centinela `VECINO-CENTINELA-SIN-CIFRAR` no aparece en ningún archivo (invocado en `plan.md:422` y `434`).

**D1.2 ¿Hay un test que falle si queda algún `.sql` o `.sql.gz` en claro, y otro que confirme que la clave es la PÚBLICA, sin ninguna privada en el VPS ni en el repo?**
La primera parte, sí; la segunda, a medias.
- En claro: `plan.md:354-377` (estático) y `plan.md:324-334` + `422`/`434` (runtime).
- Clave pública: la constante `VOLCADO_CIFRADO_CLAVE` (`plan.md:110`) es la misma clave pública de `plataforma-graneros/deploy/respaldos/lib-respaldo.sh` (`plan.md:23-24`, `60-63`), el test (b) exige la literal en el bloque (`plan.md:396`) y el test (d) exige la llamada `age -r <clave pública> -o …` en la bitácora (`plan.md:419`).
- **Falta**: nada comprueba que no exista una clave **privada** en el repo ni en el VPS. El plan solo lo afirma en un comentario (`plan.md:529-530`) y en el diagnóstico (`plan.md:65`, `98`). Ver objeción 3.

**D1.3 ¿El despliegue falla si falta la clave pública, en lugar de seguir sin cifrar?**
Sí: no hay ninguna ruta que continúe sin cifrar.
- Falta el binario `age`: se corta antes de volcar, con `::error::Falta age …` y el PATH (`plan.md:543-544`), y el test exige que no se intente el volcado (`plan.md:452`).
- Clave inválida o fallo de `age`/`gzip`/volcado: con `set -euo pipefail` en el subshell (`plan.md:541`), la tubería falla y el paso se corta con `::error::` (`plan.md:562-565`), sin dejar archivo (`trap 'rm -f "$PARCIAL"' EXIT`, `plan.md:551`; test `plan.md:428-453`).
- La clave es literal en el workflow (`plan.md:531`), de modo que «falta la clave pública» no tiene forma de ocurrir; si se borra, `age -r` falla y la tubería corta. No hay modo degradado sin cifrar.

**D1.4 ¿La reversa documenta `age -d` con la clave de César y está probada con un volcado de prueba sin datos reales?**
**No.** Es la objeción 1 de este plan.

### Objeciones

**1. [FONDO] La reversa no documenta `age -d` ni está probada en seco.**
Qué está mal: el plan no menciona `age -d` en ningún punto (búsqueda en todo el archivo: las únicas apariciones de «privada» son `plan.md:65`, `98` y `529`; ninguna de un comando de descifrado). El aviso de restauración (`plan.md:592`) delega el descifrado en `restaurar-graneros.sh` —cuyo `:144` descifra, según `plan.md:62`— y el test (`plan.md:484-497`) solo exige que ese texto exista.
Por qué importa: el riesgo declarado en el paquete es «que la reversa quede sin poder restaurar sin la clave de César»; sin un `age -d` documentado ni un ensayo, el día que haya que restaurar un `.sql.gz.age` se depende de un script de otro repo y de la memoria del operador. Un `.age` que nadie ha abierto nunca puede tener un problema de formato, de versión de `age` o de la clave.
Qué la resuelve: documentar en `docs/WIKI.md` y en el CHANGELOG el procedimiento literal de descifrado con la clave de César (`age -d -i <clave privada>` o el paso equivalente de `restaurar-graneros.sh`), y añadir una prueba en seco con un volcado de prueba **sin datos reales** que compruebe el ciclo completo (dump de prueba → `age` → `age -d` → carga y marca de cierre).

**2. [FONDO] El `.sql.gz.age` de `previo-despliegue/` no tiene copia fuera del VPS y su restauración es manual.**
Qué está mal: el propio plan lo dice en «Fuera de alcance» (`plan.md:677-679`): el nocturno rotaría el `.age` a 7 días, el notebook copia solo `/*/respaldos/*.age` del primer nivel (`respaldo-pull.sh:55-61`) y R2 solo sube el nocturno; o sea, el volcado previo a migrar queda **solo en el disco del VPS**.
Por qué importa: es el artefacto que motivó el plan (datos personales de vecinos, Ley 21.719, `plan.md:14-16`) y es el único punto de retorno si una migración deja la base inconsistente. Si el disco falla, se pierde; y el plan no pone ningún plazo de retención ni copia para él más allá de los 37 días de poda (`plan.md:573`).
Qué la resuelve: decidir (y documentar) el destino fuera del servidor del volcado previo —mismo circuito que el nocturno— o, si no se quiere, dejar constancia escrita de que ese respaldo es local y efímero y que la reversa depende de una reextracción desde el proveedor.

**3. [MEDIA] No hay verificación de que no exista una clave privada en el repo ni en el VPS.**
Qué está mal: el test (b) fija que la clave del bloque es la pública (`plan.md:396`, `419`), pero nada comprueba la ausencia de `AGE-SECRET-KEY-…` en el repositorio, en el workflow o en la imagen del runner; la ausencia se afirma en comentarios (`plan.md:529-530`).
Por qué importa: es la diferencia entre «cifrado que nadie puede abrir» y «cifrado que cualquiera con acceso al repo abre»; la pregunta D1.2 lo pide explícitamente.
Qué la resuelve: un test de grep sobre `.github/workflows/`, `config/` y el árbol del repo que falle si aparece `AGE-SECRET-KEY` (o `AGE-SECRET-KEY-1`), más una línea en «Pendiente para el coordinador» que lo compruebe en el VPS (el plan ya tiene esa sección para el runner y `age`, `plan.md:659-665`).

**4. [FORMA] La regla del subshell contradice el bloque exigido.**
Qué está mal: `plan.md:582` dice que «el subshell `( … )` va como comando suelto (no dentro de `if`, `||` ni `&&`) para que su fallo corte el paso», pero el bloque exigido lo pone dentro de `if [ -n "$(…)" ]; then … fi` (`plan.md:538-574`).
Por qué importa: en rigor es correcto —con `bash -e` de Actions el cuerpo del `if` también aborta el paso— pero la regla escrita es contradictoria y un constructor que la obedezca literalmente movería el subshell fuera del `if`, con lo que la creación de `respaldos/` y la poda quedarían fuera del bloque o el `else` («no hay base previa») se ejecutaría siempre.
Qué la resuelve: reescribir la regla como «el subshell es el cuerpo del `if`, no su condición; su código de salida debe ser el del paso» y decirlo en el propio comentario del bloque.

---

## 2. plataforma-graneros — `notebook-todas-las-islas` (sin sellar)

**Veredicto: OBJECIONES — 2 de fondo, 3 de forma/media.**

### Preguntas de la sección D (5)

**D2.1 ¿La ACL de `respaldo-notebook` da solo lectura sobre `/srv/*/respaldos/` y `/srv/respaldos-assets`?**
Sí, pero por dos mecanismos distintos, y el plan no lo dice.
- `/srv/*/respaldos/` y `/home/*/respaldos/`: la nueva función `dar_lectura_respaldos` (`plan.md:126-144`) pone `---` en cada entrada del home salvo `respaldos/` (`plan.md:131-137`), `r-x` en `respaldos/` (`plan.md:139`), `r--` en cada `.age` ya terminado (`plan.md:140`) y `r-x` en el home **al final** (`plan.md:142`). Sin escritura en ningún punto; los bucles que la llaman sobre `/srv/*/respaldos` y `/home/*/respaldos` están en `plan.md:296-305`.
- `/srv/respaldos-assets`: el plan **no lo toca**. Sigue el mecanismo anterior: `chgrp "$USUARIO" "$RAIZ_ASSETS"; chmod 750` en `preparar-origen-en-vps.sh:117-122` (sección 4, que el plan no toca: solo reemplaza la sección 3, `plan.md:281-306`). Es lectura por grupo, no por la ACL nueva.
Por qué importa para la auditoría: la pregunta D2.1 pide cobertura de las dos rutas; el plan cubre la primera y deja la segunda como estaba, sin decirlo. Ver objeción 4.

**D2.2 ¿Hay un test que demuestre que no lee `repo/`, `actions-runner/`, `secretos*` ni `.env`?**
Parcialmente: hay test del mecanismo, pero no de esos nombres.
- El test «dar_lectura_respaldos niega cada entrada del home y lo abre al final» (`plan.md:189-202`) exige `---` en `repo` y en `.secreto`, `r--` en `respaldos/a.age`, `r-x` en `respaldos/` y `r-x` en el home, y que la **última** llamada sea la del home (`plan.md:201`).
- «no sigue enlaces simbólicos ni toca copias en claro» (`plan.md:204-210`): no toca `atajo` (enlace), `enlace.age` (enlace a `/etc/hostname`), `.copia` en claro, ni `-d`/`--default`.
- «no abre el home si no pudo negar una entrada» (`plan.md:212-220`).
- Lo que **no** hay: ningún test que nombre `actions-runner/`, `secretos*` ni `.env`, aunque la regla es genérica (todo hijo del home salvo `respaldos/`, `plan.md:131-137`) y por tanto los cubre. Ver objeción 5.

**D2.3 ¿La ACL se vuelve a aplicar cada noche y es idempotente?**
Cada noche, sí; idempotente, afirmada pero no probada.
- La pasada nocturna: `plan.md:330-341` — bucle sobre `${RAIZ_ISLAS:-/srv}/*/respaldos` que llama `dar_lectura_respaldos` y, si falla, deja aviso para el correo del día (`plan.md:338-340`, `anotar_aviso` en `plan.md:326-328`).
- Test: «el respaldo nocturno vuelve a negar lo nuevo del home y deja leer respaldos/» (`plan.md:422-430`) y «si no puede dejar la lectura mínima, el correo diario lo dice» (`plan.md:432-440`).
- Idempotencia: la afirma el comentario (`plan.md:334`, `123`) pero **no hay test** que la aplique dos veces y compare. Ver objeción 3.

**D2.4 ¿El marcador de «último pull» se escribe aunque rsync termine con 23, y el 23 se reporta como advertencia y no como éxito silencioso?**
**No, y este plan ni lo responde ni lo delega.** Es la objeción 1 de este plan.

**D2.5 ¿Se retiran los grupos de isla que daban acceso de más a la llave?**
Parcialmente, y como paso fuera del plan.
- El plan **deja de dar** los grupos: elimina el `usermod -aG` y el `chmod g+rx` de la sección 3 (`plan.md:281-306`), y un test exige que no reaparezcan (`plan.md:350-363`).
- Los grupos ya existentes **no se quitan**: está en «Fuera de alcance» (`plan.md:320`, `623`) con una precondición explícita (correr el `preparar-origen` nuevo y simular el pull `bd` como usuario sin grupos de isla, exigiendo `rc=0`).

### Objeciones

**1. [FONDO] El marcador de «último pull» y el código 23 quedan sin cubrir, justo en el camino que este plan cambia.**
Qué está mal: el plan declara «Cambios en el notebook (`respaldo-pull.sh`, verificador): no hacen falta» (`plan.md:627`), pero el comportamiento que pregunta la sección D está roto hoy en el repo:
- `deploy/respaldos/notebook/respaldo-pull.sh:118` escribe el marcador `estado/ultimo-$QUE` **solo si el script llega al final**.
- En `bd` (`:55-64`) el `rsync` va con `set -euo pipefail` (`:5`): si termina con 23, el script muere y **no** se escribe el marcador, y el 23 no se reporta en texto (solo queda el stderr de rsync).
- En `media` (`:95-105`) el 23 se reporta como aviso (`:101`) pero se hace `[ "$codigo" -ne 24 ] && exit "$codigo"` (`:104`), o sea sale con 23 y **tampoco** escribe el marcador.
Por qué importa: este plan cambia el mecanismo de acceso (de grupo a ACL de usuario) y es justo el cambio que puede producir un 23 en el pull (un `.age` sin ACL, una ruta nueva). Con el código actual, ese 23 produce un fallo silencioso: el verificador del día siguiente dirá «nunca corrió» sin decir por qué, que es exactamente lo que el propio `respaldo-pull.sh:92-94` dice que se quiere evitar.
Qué la resuelve: o entregar en este plan el arreglo (escribir el marcador aunque rsync termine 23 y reportar el 23 como advertencia con salida 0 o con un código propio, nunca como éxito silencioso), o dejar un plan hermano con dueño y fecha, y que la precondición de «Fuera de alcance» (`plan.md:623`) lo incluya.

**2. [FONDO] La decisión «pendiente de César» se implementa igual, y de ella dependen código, test y documentación.**
Qué está mal: el plan marca «Decisión pendiente de César» para `respaldos/` de `root:<isla>` (`plan.md:323`, `649`) y a la vez dice «el constructor la implementa tal cual» (`plan.md:648`). Además, el texto de `docs/RESPALDOS.md:37` y su test quedan atados a esa decisión (`plan.md:570`).
Por qué importa: si César elige la alternativa (b) —no cambiar el dueño— hay que revertir código (`respaldo-graneros.sh:61`), un test (`plan.md:374-379`) y un bloque de documentación (`plan.md:570`), con el constructor sin poder preguntar.
Qué la resuelve: que la decisión se cierre antes de construir (o que el plan deje la Tarea 3b punto 0 y el test correspondiente sin hacer, con un `## Fuera de alcance` explícito y un punto de corte), y que la línea del documento y su test se escaleen juntos.

**3. [MEDIA] La idempotencia de la ACL se afirma pero no se prueba.**
Qué está mal: `plan.md:334` y `plan.md:123` declaran que es idempotente; ningún test la aplica dos veces ni compara el resultado.
Por qué importa: es la propiedad que sostiene la pasada nocturna (se ejecuta cada día sobre el mismo árbol); si un `setfacl` acumulado dejara ACLs redundantes o un `r--` sobre un archivo nuevo, el fallo sería silencioso y se descubriría en el peor momento.
Qué la resuelve: un test que llame dos veces a `dar_lectura_respaldos` sobre el mismo árbol y compare el conjunto de llamadas `setfacl` de ambas (el doble ya está instrumentado con `LLAMADAS`, `plan.md:160-171`).

**4. [MEDIA] El plan no dice que `/srv/respaldos-assets` sigue con acceso por grupo, no con la ACL nueva.**
Qué está mal: la pregunta D2.1 abarca las dos rutas; el plan solo documenta el cambio de `/srv/*/respaldos/` y deja `/srv/respaldos-assets` con el mecanismo anterior (`preparar-origen-en-vps.sh:117-122`), sin decirlo en ninguna parte.
Por qué importa: el riesgo declarado por el propio plan (`plan.md:624`: «`respaldo-assets.sh:83` da la ACL solo si existe el GRUPO `respaldo-notebook`. Si alguien recrea el usuario sin grupo propio, los snapshots dejan de ser legibles sin avisar») queda en un segundo mecanismo que nadie revisa al leer el plan.
Qué la resuelve: una frase en el Diagnóstico y otra en «Fuera de alcance» que digan que la ruta de assets conserva el acceso por grupo a propósito y que su riesgo es distinto del de las islas.

**5. [MEDIA] El test del «no leer el repo» no nombra `actions-runner/`, `secretos*` ni `.env`.**
Qué está mal: la cobertura es genérica (`plan.md:131-137`) y el test solo usa `repo/` y `.secreto` (`plan.md:179-202`).
Por qué importa: son justo los tres nombres que la pregunta D2.2 pide; un test que los nombre釐araría de una vez la garantía y serviría de regresión si mañana se cambiara el `find`.
Qué la resuelve: ampliar `home_falso` (`plan.md:179-187`) con `runner/`, `secretos/` y `.env` y añadirlos a la lista de `---` esperada (`plan.md:193-199`).

---

## 3. ferias-api-graneros — `rotar-credenciales-h1` (sin sellar)

**Veredicto: OBJECIONES — 2 de fondo, 2 de forma/media, 1 bloqueante de construibilidad.**

### Preguntas de la sección D (5)

**D3.1 ¿APP_KEY se rota con APP_PREVIOUS_KEYS, y hay un test que lee las columnas ARCOP cifradas con la llave vieja después de rotar y recifrar?**
Sí, en las tres partes.
- El mecanismo: `.env.example` gana `APP_PREVIOUS_KEYS=` con su explicación (`plan.md:707-716`), el runbook copia la clave vieja a esa variable sin imprimirla (`plan.md:1102`) y la vacía al final (`plan.md:1220`).
- El test: «con la clave nueva y la vieja en APP_PREVIOUS_KEYS, lo cifrado con la vieja se sigue leyendo» (`plan.md:451-467`) lee `privacidad_bloqueos.motivo`, `privacidad_solicitudes.detalle` y `.verificacion_identidad`; y «el recifrado deja todo legible solo con la clave nueva, y la vieja ya no lo abre» (`plan.md:469-501`) comprueba además el `failed_jobs.payload`.
- Verificación en producción: `art seguridad:recifrar --comprobar` debe salir 0 ya sin `APP_PREVIOUS_KEYS` (`plan.md:1226-1228`).
- Comprobado contra el paquete: `CifradoCast::estaCifrado()` y `columnasCifradasDe()` existen (`vendor/muni-graneros/laravel-muni-shared/src/Privacidad/CifradoCast.php:115` y `:143` en el worktree), y las columnas cifradas son las que el plan nombra.

**D3.2 ¿La caducidad de `FERIAS_QR_CLAVE_ANTERIOR` está fijada en el CÓDIGO, con fecha y test, y no depende de borrarla a mano?**
Sí: la regla está en el código y falla cerrado; la fecha es un dato que se fija al rotar.
- Código: `CodigoDeVerificacion::anteriorValeHasta()` valida el formato y la fecha y devuelve el instante exclusivo (`plan.md:982-985`); `firmaValida()` arma la lista en cada llamada y solo incluye la anterior si `now()->lt($anteriorValeHasta)` (`plan.md:980-981`); el proveedor pasa la anterior **solo** si hay fecha (`plan.md:991-992`).
- Fecha: `config/ferias.php` gana `'clave_anterior_hasta' => env('FERIAS_QR_CLAVE_ANTERIOR_HASTA') ?: null` (`plan.md:989`).
- Tests: borde inclusive (`:907-912`), rejection desde las 00:00 del día siguiente (`:914-921`), borde con Octane (`:923-932`), borde de zona horaria Chile (`:934-940`), y sin fecha o con fecha inválida se rechaza siempre (`:942-955`, con cinco casos).
- Sin fecha, la anterior se rechaza desde el primer arranque (`plan.md:41-43`, `1112`): no depende de borrar nada a mano.

**D3.3 ¿El runbook exige el OK explícito de César y una ventana después de las ferias (no se ejecuta solo)?**
Sí.
- Calendario: «esta noche no se rota nada… la rotación en producción la hace César cuando avise, después de las ferias» (`plan.md:45-48`).
- Runbook: «Cuándo: cuando César avise, después de las ferias; no esta noche» (`plan.md:1029`) y «Lo ejecuta César o el arquitecto, nunca el constructor» (`plan.md:1033`).
- Reglas del constructor: «Push, PR, merge, `sops` y el runbook: el constructor no los ejecuta» (`plan.md:1276`).
- La ventana de corte está acotada y con plan de parada (16 minutos de cola + 1-2 minutos de API, `plan.md:1118-1121`, `1126`).

**D3.4 ¿La reversa está probada en seco, con respaldo age previo verificado y los valores viejos en sops como `*_ANTERIOR`?**
**No.** Ver objeciones 1 y 2.

**D3.5 ¿El respaldo ya no incluye `.env` ni `bootstrap/cache`?**
Sí.
- `config/backup.php` gana en `exclude`: `base_path('.env*')` y `base_path('bootstrap/cache')` (`plan.md:328-329`), más credenciales, claves, los zips anteriores y los logs (`plan.md:330-334`).
- Test: «el respaldo de archivos no lleva .env, credenciales, claves, respaldos ni logs» (`plan.md:278-289`), que evalúa la config real de spatie sobre un árbol falso y espera exactamente tres entradas.
- El runbook cuenta los zips viejos con `.env` sin abrirlos (`plan.md:1070-1078`).

### Objeciones

**1. [FONDO] No hay reversa probada en seco.**
Qué está mal: el paso R3 (`plan.md:1087-1092`) verifica que el zip nuevo salga AES-256 y que se copie fuera del VPS, pero en todo el plan no hay **ninguna** restauración de prueba (no aparece «seco» ni «restaurar» en ninguna línea): nada demuestra que ese zip sea restaurable antes de rotar `APP_KEY`, `DB_PASSWORD` y `DB_ROOT_PASSWORD`. Y el respaldo verificado es un zip de spatie con `BACKUP_ARCHIVE_PASSWORD` (`plan.md:1080`), no un respaldo `age`.
Por qué importa: el riesgo declarado en el paquete es «perder datos» en el recifrado de columnas ARCOP. Si el respaldo no se puede restaurar, la rotación no tiene salida; el R9 (`plan.md:1224-1235`) verifica el estado *después* de rotar, no la reversibilidad *antes*.
Qué la resuelve: un paso R3-bis que restaure el zip (el de `backup:run --only-db` o el.age previo que corresponda) en una base descartable del mismo `pest-con-db.sh` y compruebe que las tablas ARCOP se leen, antes de la fase R5.

**2. [FONDO] Los valores viejos de base y Redis no quedan en sops como `*_ANTERIOR`: el rollback depende del historial de git del repo de secretos.**
Qué está mal: el runbook solo crea dos variables «anteriores»: `copiar APP_KEY APP_PREVIOUS_KEYS` (`plan.md:1102`) y `copiar FERIAS_QR_CLAVE FERIAS_QR_CLAVE_ANTERIOR` (`plan.md:1105`). Las contraseñas viejas de `DB_PASSWORD`, `DB_ROOT_PASSWORD` y `REDIS_PASSWORD` se recuperan del commit anterior del repo de secretos: `PREV=$(git -C "$SEC" rev-parse HEAD)` y `git show "$PREV:ferias/produccion.enc.env"` (`plan.md:1127-1129`).
Por qué importa: (a) la credencial filtrada queda recuperable indefinidamente en el historial de git de `secretos-graneros` —es el mismo valor que estaba en claro en el zip filtrado—, y el plan no dice si ese historial se reescribe; (b) el rollback deja de existir si alguien reescribe ese historial o cambia la forma de `secretos-graneros`.
Qué la resolves: guardar también `DB_PASSWORD_ANTERIOR`, `DB_ROOT_PASSWORD_ANTERIOR` y `REDIS_PASSWORD_ANTERIOR` en sops, igual que las otras dos, y que el rollback lea de ahí y no de `$PREV`; y decidir por escrito qué se hace con el historial.

**3. [BLOQUEANTE, forma] La precondición de construcción no está satisfecha y falta el script de pruebas.**
Qué está mal: el plan exige `PRECONDICION_OK` antes de construir (`plan.md:11-27`) y deja `pest-con-db.sh` en el directorio del slug (`plan.md:176-180`, `1289`). En `/home/cesar/ai-worktrees/ferias-api-graneros-respaldo-cifrado/.superpowers/minimax/rotar-credenciales-h1/` solo hay `plan.md` y `critica-plan.md`: **no existe `pest-con-db.sh`**, y la rama está en `0cf0fae`, sin el listener de `respaldo-cifrado-obligatorio-a` que la precondición exige (`plan.md:11-14`).
Por qué importa: tal como está, el constructor se detiene en el primer comando (`plan.md:1289`) y el plan no es construible; además el trabajo de A (`respaldo-cifrado-obligatorio-a`) tiene que estar commiteado antes.
Qué la resuelve: que el arquitecto deje `pest-con-db.sh` en el slug y se mergee A, o que el propio plan se re-selle con esa precondición resuelta.

**4. [MEDIA] El R9 afirma «todo legible» sin la salvedad de la cola, y los trabajos retrasados se pierden por defecto.**
Qué está mal: `seguridad:recifrar` recifra filas y `failed_jobs.payload` (`plan.md:687-690`), pero **no** la cola de Redis ni la tabla `jobs` (`plan.md:1270-1271`); el R8 decide por defecto quitar la clave vieja ya y acepta que esos trabajos «fallan al descifrar» (`plan.md:1210-1215`). El R9, en cambio, concluye que «todo lo cifrado se abre solo con la clave nueva» (`plan.md:1226-1228`) sinexceptuar la cola.
Por qué importa: un trabajo retrasado que no se puede descifrar es una inscripción o un correo que se pierde; y el `--comprobar` (que solo mira filas) no lo detecta, así que la afirmación del R9 es más fuerte que lo que el plan verifica.
Qué la resuelve: que el R9 mida y reporte también la cola (ya está la medición en `plan.md:1206-1208`) y que la frase de «todo legible» quede acotada a lo que `--comprobar` cubre; y que el R8 decida explícitamente qué se hace con los retrasados antes de quitar la clave.

**5. [MEDIA] El runbook pone un placeholder literal `AAAA-MM-DD` en la fecha de la QR.**
Qué está mal: `printf '%s' "AAAA-MM-DD" | poner FERIAS_QR_CLAVE_ANTERIOR_HASTA` (`plan.md:1106`) es el comando literal; si alguien copia la línea sin cambiar el valor, la fecha es inválida y, por la regla del código (`plan.md:981`, `991-992`), **la clave anterior se rechaza de inmediato**.
Por qué importa: falla hacia el lado seguro (no se acepta una clave filtrada) pero rompe los vouchers ya impresos de golpe, que es justo lo que la gracia de un día pretende evitar.
Qué la resuelve: que el paso exija un valor real («poner la fecha que decide César») y que `largos` (línea 1107) verifique el formato de esa variable como ya verifica los largos de las demás.

---

## 4. MFA `mfa-minimo-por-rol-a` (sellado) — validación de la sección C

**Veredicto: SIN_OBJECIONES de fondo; 1 objeción de fondo potencial (media-alta) y 2 medias.**

### C.1 — ¿Los roles administrativos exigen un factor fuerte y WhatsApp/Telegram/email nunca bastan como factor principal?

**CONFIRMADO, con una salvedad que el plan debe documentar.**

- Las fuerzas están tomadas del registro de canales: `email` 1, `telegram` 1, `whatsapp` 1, `totp` 2, `passkey` 3, `recuperacion` 0 (`plan.md:52`). El plan **no cambia ninguna fuerza** ni ningún canal: «Fuera de alcance: Cambiar las fuerzas de los métodos, los canales o el step-up» (`plan.md:1390`).
- La regla que impide el factor débil: `MinimoPorRol::cumple()` exige, en este orden, canal no-de-último-recurso, `fuerza() >= $fuerzaMinima`, que esté en `metodos_permitidos`, que esté `habilitado()` y que esté `disponiblePara()` (`plan.md:89-96`). Con un rol mapeado a `totp` (2) o `passkey` (3), **WhatsApp, Telegram y email (fuerza 1) no pueden cumplir el mínimo**, y el canal apagado tampoco (`plan.md:93`).
- El mínimo efectivo es **el más fuerte** entre el global y el del rol (`plan.md:133-151`, `149`), y entre los roles del mapa gana el más fuerte (`plan.md:88`).
- El plan **no trae gracia** (`plan.md:21`), y lo dice: quien no cumple solo entra con rescate (`plan.md:1377`).

**Salvedad (objeción 1):** nada impide —ni el código ni la documentación— que un sistema mapee un rol administrativo a un método de fuerza 1. En ese caso el correo, Telegram o WhatsApp pasan a ser el factor principal de ese rol, y además la protección de canales de los ajustes descarta las fuerzas ≤ 1 (`plan.md:438`), de modo que no queda ningún canal protegido y se podría apagar TOTP y passkey. El propio plan lo admite al probar el caso contrario («con minimo_por_rol que exige el correo no se protege ningún canal», `plan.md:508-522`). Como lo que va a leer quien configure las islas es el comentario de `config/muni-mfa.php` (`plan.md:75-81`) y el README (`plan.md:677-683`), ahí debería decirse literal que un rol mapeado a `email`, `telegram` o `whatsapp` no exige factor fuerte, y que los roles administrativos deben mapearse a `totp` o `passkey`.

### C.2 — ¿Ni logs, ni configuración, ni mensajes, ni excepciones exponen códigos OTP, secretos TOTP, números de teléfono completos ni tokens?

**CONFIRMADO.**
- El plan no introduce ningún registro de credenciales: no hay `Log::`, ni `logger`, ni llamadas a log en todo el plan (búsqueda sobre el archivo: ninguna coincidencia). La auditoría que aporta el plan B solo guarda el método usado y el motivo (`-b:768`), y el test fija las claves exactas (`-b:1117-1118`).
- Configuración: las dos claves que agrega son `minimo_por_rol` (`plan.md:75`) y, en B, `minimo_por_rol_gracia_hasta` (`-b:94`); ninguna lleva secretos, y el test de documentación prohíbe explícitamente una asignación con valor (`MFA_[A-Z_]+=…`) en la sección del CHANGELOG (`plan.md:1336`, `-b:1293`).
- Mensajes: los textos de la interfaz son fijos y nombran métodos, no cuentas (`plan.md:677-683`; en B, `-b:747-763`); no aparecen números de teléfono, códigos OTP, secretos TOTP ni tokens. Los avisos de WhatsApp/Telegram que ya existen en el paquete muestran el número enmascarado (`$whatsappNumeroEnmascarado`, base `4bc09b0:resources/views/metodos-de-verificacion.blade.php:382`) y este plan no los toca.
- Excepciones: `MinimoPorRol::fuerzaDe()` captura `InvalidArgumentException` y devuelve un centinela (`plan.md:84-87`), sin relanzarla ni incluir datos; `AjusteMfaNoPermitido` lleva un mensaje estático (`plan.md:442`).
- El código de rescate de 6 dígitos solo lo emite el operador por consola (`panel:codigo-de-rescate`), comportamiento preexistente; los tests lo leen de la salida del comando (`plan.md:769-772`), no de un log del sistema.

### C.3 — ¿El plan habilita WhatsApp para un rol que hoy no lo tiene?

**CONFIRMADO QUE NO.**
- WhatsApp aparece **una sola vez** en el plan A: en la tabla de fuerzas (`plan.md:52`), como `whatsapp` = 1.
- El mapa por rol es de lectura: `MinimoPorRol::para()`, `cumple()` y `pendiente()` (`plan.md:88-116`) restringen; no habilitan canales. Para que un canal de fuerza 1 sirva, además, tiene que estar en `metodos_permitidos` y `habilitado()` (`plan.md:92-93`).
- Ningún cambio del plan toca la sección `canales` de `config/muni-mfa.php`: A solo agrega `minimo_por_rol` después de `metodo_minimo` (`plan.md:75`); B solo agrega `minimo_por_rol_gracia_hasta` (`-b:94`).
- `whatsapp` es hoy un canal del paquete (base `4bc09b0:config/muni-mfa.php:41,140,229-233`), con su propio interruptor de configuración; ninguno de los dos planes lo enciende para ningún rol.

### Objeciones del plan A

**1. [MEDIA-ALTA] Un rol administrativo mapeado a un método de fuerza 1 degrada la exigencia sin que nada lo advierta.**
Qué está mal: `cumple()` compara fuerzas (`plan.md:89-96`), de modo que un mapa `['admin' => 'email']` (o `'telegram'`, o `'whatsapp'`) queda satisfecho por un canal de fuerza 1; y `canalesProtegidosPorElMinimoPorRol()` descarta precisamente las fuerzas ≤ 1 (`plan.md:438`), con lo que en ese caso **no queda ningún canal protegido** y se podrían apagar TOTP y passkey desde `/mfa/ajustes` (`plan.md:443`, `508-522`).
Por qué importa: es la diferencia entre «WhatsApp nunca basta como factor principal de un rol admin» (lo que pide la sección C) y «WhatsApp puede ser el factor principal de un rol admin si alguien configura mal el mapa». La sección C pide la primera; el plan, tal como está, solo garantiza la primera **si** el mapa está bien puesto, y nada lo dice.
Qué la resuelve: (a) una frase literal en el comentario de `config/muni-mfa.php` (`plan.md:75-81`) y en el README (`plan.md:677-683`) que diga que un rol mapeado a un método de fuerza 1 no exige factor fuerte y que los roles administrativos deben mapearse a `totp` o `passkey`; y, mejor aún, (b) que `AjustesMfa::avisoDelMinimoPorRol()` (que B agrega en `-b:1174-1184`) avise también cuando el método del mapa es de fuerza 1 para un rol del mapa, no solo cuando es «imposible».

**2. [MEDIA] `fuerzaDe()` usa `PHP_INT_MAX` como centinela de «método no utilizable» y ese centinela gana la comparación contra el mínimo del rol.**
Qué está mal: `fuerzaDe()` devuelve `PHP_INT_MAX` para un id desconocido o para un método de último recurso (`plan.md:84-87`), y `PoliticaMfa::metodoMinimo()` compara fuerzas directamente (`plan.md:149`): si el mínimo **global** fuera `'recuperacion'` o un id mal escrito, ese global (PHP_INT_MAX) ganaría sobre el `'passkey'` del rol y el selector quedaría con un mínimo imposible, mientras `pendiente()` (`plan.md:112`) seguiría exigiendo la passkey: bloqueo sin salida ni mensaje. Los tests del plan cubren global fuerte (`plan.md:313`) y global email (`plan.md:318`), no global inválido con rol fuerte.
Por qué importa: es un error de configuración (una palabra mal escrita) que deja al administrador sin panel y sin diagnóstico, justo el escenario que el resto del plan trata con mucho cuidado (id desconocido → nadie cumple → aviso; `plan.md:77`, `1379`).
Qué la resuelve: al comparar, tratar `PHP_INT_MAX` como «no utilizable» (es decir, el mínimo utilizable más fuerte gana) y añadir un test con global inválido + rol `passkey`.

**3. [FORMA] `A` no se puede activar en producción antes de `B`, y `B` depende de un merge y de un worktree nuevo.**
Qué está mal: `plan.md:21` y `1377` lo dicen, y el plan B lo formaliza (`-b:23-32`: «Hasta el merge de A y la creación del worktree de B, nada de este plan se puede sellar ni construir»).
Por qué importa: no es una falla del plan, pero es la condición operativa que hay que cumplir al activar `minimo_por_rol` en las islas; conviene que quede en el informe de cierre de A, no solo en el CHANGELOG.

---

## 5. MFA `mfa-minimo-por-rol-b` (sellado) — validación de la sección C

**Veredicto: SIN_OBJECIONES de fondo; 2 medias.**

### C.1 — ¿Los roles administrativos exigen un factor fuerte y la fuerza no degrada la exigencia?

**CONFIRMADO en lo esencial, con una salvedad sobre la gracia.**
- **Durante la gracia** la regla es la que decidió César: se exige **el factor más fuerte que la cuenta ya tiene** (`-b:12`, `144`), implementado por `factorMasFuerte()` (`-b:148-192`) y aplicado por la política (`-b:195-213`). Con TOTP registrado, se exige TOTP y **no** basta el correo: test «en gracia, el administrador sin passkey entra con su factor más fuerte (TOTP), no con el correo» (`-b:279-297`), que además comprueba que no puede soltar TOTP para bajar al correo (`-b:291`). El mínimo global más fuerte que el factor de la cuenta sigue mandando (`-b:308-315`).
- **Fuera de gracia** se vuelve al mínimo del rol (`-b:333-340`), y la exigencia para **inscribir** el método rige siempre, también fuera de gracia (`-b:388-394`, `409-441`, `688-706`): una sesión verificada con el correo no inscribe ni por la página ni por la ruta directa (`-b:545-561`, `583-594`), y el rescate es la salida (`-b:649-666`).
- **WhatsApp/Telegram/email nunca son el factor principal de un rol administrativo fuera de gracia**: con el rol en `passkey` o `totp`, la comparación por fuerza (`-a:89-96`) los descarta. Durante la gracia, el factor exigido es el más fuerte disponible, y solo sería de fuerza 1 si la cuenta no tuviera TOTP ni passkey (ver objeción 1).

### C.2 — ¿Ni logs, ni configuración, ni mensajes, ni excepciones exponen códigos OTP, secretos TOTP, números de teléfono completos ni tokens?

**CONFIRMADO.**
- La auditoría que agrega B registra solo `metodo` y `motivo` (`-b:768`), sobre la lista blanca de `Auditoria::registrar` (`-b:68`), y el test fija que las propiedades sean exactamente `['metodo','motivo','ip_hash','dispositivo','cuando']` (`-b:1117-1118`): ni código, ni token, ni teléfono, ni IP en claro (`ip_hash` es un hash).
- No hay `Log::`, ni `logger`, ni llamadas a log en el plan B (búsqueda sobre el archivo: ninguna coincidencia); `show_code` se pone en `false` en todos los `beforeEach` (`-b:506`, `889`), es decir, el plan no habilita el modo que muestra el OTP en pantalla.
- Configuración: solo `minimo_por_rol_gracia_hasta` (`-b:94`), una fecha; el test de documentación prohíbe una asignación con valor en el CHANGELOG (`-b:1293`).
- Mensajes: los textos son fijos y nombran métodos (`-b:747-763`, `-b:407`, `-b:746`); no hay números, códigos ni secretos.
- Excepciones: ninguna nueva; la respuesta 403 de las rutas de passkey devuelve un mensaje estático (`-b:463-469`).

### C.3 — ¿El plan habilita WhatsApp para un rol que hoy no lo tiene?

**CONFIRMADO QUE NO.**
- WhatsApp aparece **una sola vez** en el plan B: en la condición del botón «Enviar otro código» (`-b:847`).
- Esa línea **no habilita nada**: el botón ya existía con `'whatsapp'` en la base del paquete —verificado en `laravel-muni-mfa` commit `4bc09b0:resources/views/verificar-mfa.blade.php:317`: `@if ($metodo === 'email' || $metodo === 'telegram' || $metodo === 'whatsapp')`—. El plan B solo le antepone `! $avisoSinMetodo` (`-b:847`); es compatibilidad con el paquete, no un canal nuevo.
- Ningún cambio del plan B toca la sección `canales` de la configuración (`-b:94` solo agrega la fecha de gracia) ni habilita WhatsApp para ningún rol. El propio aviso en texto lo dice: el plan B «no habilita WhatsApp ni Telegram para ningún rol» no aparece porque no hay tal acción; el mapa por rol es de lectura (igual que en A, `plan.md:88-116`).

### Objeciones del plan B

**1. [MEDIA] Durante la gracia, un administrador sin TOTP ni passkey entra con un factor de fuerza 1, y el aviso no lo dice.**
Qué está mal: `factorMasFuerte()` devuelve el canal más fuerte disponible (`-b:172-187`); si la cuenta solo tiene correo, Telegram o WhatsApp, el mínimo efectivo pasa a ser ese canal de fuerza 1 y el administrador **entra** con él. El test lo fija explícitamente: «en gracia, quien solo tiene el correo entra con el correo: es su factor más fuerte» (`-b:299-306`).
Por qué importa: la sección C pide que la fuerza de los factores **no degrade** la exigencia de TOTP o passkey para los roles administrativos. Durante la ventana de gracia la exigencia sí puede caer a fuerza 1 (es la decisión de César del 6-dic, `-b:12`), y el aviso que se muestra al usuario —«Puedes entrar con tu método más fuerte…» (`-b:755`, `1059`)— no dice que ese método puede ser el correo ni que es de fuerza 1. Quien lo lea puede creer que está entrando con un factor equivalente al que le van a exigir.
Qué la resuelve: (a) que el texto de la gracia nombre el factor concreto que la cuenta va a usar y que diga que es inferior al que exige el rol («vas a entrar con el correo (fuerza 1); el rol exige una passkey»), o (b) que en gracia un rol del mapa exija al menos TOTP cuando la cuenta lo tenga y, si no lo tiene, que el aviso lo diga de forma explícita.

**2. [MEDIA] El desempate entre dos canales de la misma fuerza depende del orden del registro y no está fijado.**
Qué está mal: `factorMasFuerte()` recorre los canales registrados y se queda con el primero de mayor fuerza (`-b:174-187`: `continue` cuando `$fuerza <= $fuerzaDelMejor`), así que con correo (1) y WhatsApp (1) registrados, el exigido depende del orden del registro, no de una preferencia declarada.
Por qué importa: el factor que se exige durante la gracia no queda determinado por el código, y con el mismo plan instalado en dos islas podría exigir uno u otro. No hay test que fije el desempate (los tests usan un solo canal de esa fuerza: `-b:299-306`, `-b:279-297`).
Qué la resuelve: fijar el desempate de forma determinista y documentada (por ejemplo, excluyendo del cálculo en gracia los canales de fuerza 1, o ordenando por `fuerza` y luego por un orden explícito de preferencia), y añadir un test con dos canales de la misma fuerza.

---

## Tabla resumen

| Plan | Veredicto | Objeciones de fondo | Objeciones de forma/media |
|---|---|---|---|
| 1. `volcado-previo-cifrado` (control-acceso, sin sellar) | OBJECIONES | 2 (reversa sin `age -d` ni prueba en seco; volcado previo sin copia fuera del VPS) | 2 (falta comprobar ausencia de clave privada; regla del subshell contradictoria) |
| 2. `notebook-todas-las-islas` (plataforma, sin sellar) | OBJECIONES | 2 (marcador de pull y código 23 sin cubrir; decisión pendiente de César implementada de todos modos) | 3 (idempotencia sin test; assets por grupo no documentado; test sin `actions-runner/`, `secretos*`, `.env`) |
| 3. `rotar-credenciales-h1` (ferias, sin sellar) | OBJECIONES | 2 (sin reversa probada en seco; valores viejos de BD/Redis fuera de sops como `*_ANTERIOR`) | 2 + 1 bloqueante (cola fuera del «todo legible»; placeholder `AAAA-MM-DD`; falta `pest-con-db.sh` y precondición `PRECONDICION_OK`) |
| 4. `mfa-minimo-por-rol-a` (MFA, sellado) | SIN_OBJECIONES DE FONDO | 0 | 3 (rol administrativo mapeado a fuerza 1 no documentado ni avisado; `PHP_INT_MAX` gana al mínimo global inválido; dependencia operativa de B) |
| 5. `mfa-minimo-por-rol-b` (MFA, sellado) | SIN_OBJECIONES DE FONDO | 0 | 2 (en gracia un admin sin TOTP entra con factor de fuerza 1 y el aviso no lo dice; desempate por orden de registro) |

**Total: 6 objeciones de fondo y 10 de forma/media sobre los 5 planes.** Los dos planes de MFA (sellados) no tienen objeción
de fondo: los tres puntos de la sección C quedan confirmados con evidencia, y la única condición que los matiza es que
un rol administrativo debe mapearse a `totp` o `passkey` (documentación que falta, no código roto).

**Límites de esta auditoría:** no se ejecutó ningún test, no se leyó ningún `.env` ni secreto, no se llamó a Codex,
Gemini, agy ni Copilot y no se modificó ningún plan, worktree, repo ni commit. Para los tres planes sin sellar el
veredicto es de forma y contenido; el sellado corresponde a la cadena de revisión formal.
