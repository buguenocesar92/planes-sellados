Hay 14 objeciones al plan. Tres harían fracasar la construcción tal como está escrito (1–3), dos pueden afectar a los contenedores vivos (4–5) y una deja abierta la integridad de las fuentes (6). Solo leí archivos y lancé un contenedor desechable de `alpine:3.22` para probar `adduser`; no leí ningún `.env`.

**1. Tarea 2, etapa final: `adduser -S asterisk` crea el usuario sin grupo `asterisk` (comprobado).**
Con el digest fijado del plan, `adduser -S asterisk` da `uid=100(asterisk) gid=65533(nogroup)`. Con eso falla `chown -R asterisk:asterisk` en el mismo `RUN` y fallaría `exec asterisk -U asterisk -G asterisk` (`entrypoint.sh:86`). Además, `certificado-lab.sh:24-25` entrega la llave TLS (modo 600) al uid 100 y gid 101; si el uid cambia, el contenedor no puede leerla.
**Corrección:** escribir literal `addgroup -S -g 101 asterisk && adduser -S -D -H -u 100 -G asterisk -h /var/lib/asterisk -s /sbin/nologin asterisk`. Agregar un caso bats que exija `-u 100` y `-g 101`, más una verificación `docker run --rm --entrypoint id <imagen> asterisk | grep -qx 'uid=100(asterisk) gid=101(asterisk) groups=101(asterisk)'`.

**2. Tarea 2: no se habla de compilar Asterisk sobre musl.**
El paquete de Alpine que se reemplaza se construye con parches propios para musl; recuerdo los de cdefs, ALLPERMS y la inicialización de mutex, pero no los confirmé. Tampoco aparece `bsd-compat-headers` entre las dependencias. Sin eso, lo previsible es un `bloqueo.md` a mitad de compilación. Nada de esto contradice la regla de no bajar de versión, que sí está bien.
**Corrección:** tomar como referencia los APKBUILD de `asterisk` y `pjproject` de aports en la rama 3.22: dependencias de compilación, parches con su sha512 y opciones de `configure`. Indicar al constructor que los parches de musl de aports se copian a `infra/asterisk/build/patches/` con su suma y se verifican igual que los tarballs. Agregar `bsd-compat-headers` y `linux-headers`.

**3. Tarea 1, caso f6: «`grep -n 'verificar-fuente.sh'` muestra 2 líneas» no puede cumplirse.**
El propio plan exige `COPY build/verificar-fuente.sh …`, así que habrá al menos 3 líneas. El caso queda en rojo o empuja al constructor a deformar el Dockerfile.
**Corrección:** contar solo las invocaciones, por ejemplo `grep -nE 'verificar-fuente\.sh +[^ ]+\.tar\.gz +[0-9a-f$]'`, que deben dar 2. Para la comparación con `tar x`, unir antes las líneas continuadas con `\`, porque el `RUN` va partido en varias líneas.

**4. Tarea 3: el `.env` nuevo hace que el humo escriba en los certificados que monta el contenedor vivo.**
El plan dice que el certificado queda en `infra/asterisk/`, y no es así. Cuando falta el `.env`, `humo.sh:18-19` llama a `certificado-lab.sh` y a `clave-anexo-web.py`, que usan por omisión `~/.local/share/asterisk-lab-certs` y su subcarpeta `montado`. Es el mismo directorio que monta `asterisk-1511` (compose, línea 50). En ese caso:
- `certificado-lab.sh` reinstala `montado/xeon.key` con otro dueño;
- si al certificado le quedan menos de 7 días, lo regenera;
- si el `docker run` del `chown` falla, borra con `rm -f "$MONTADO/xeon.key"` (línea 104) la llave del contenedor vivo, que ya no arrancaría al reiniciarse.

En el worktree no hay `.env`, así que este camino se ejecuta seguro.
**Corrección:** antes del humo, exportar `LAB_CERT_DIR=$(mktemp -d)/certs` y `LAB_CERT_MONTADO=$LAB_CERT_DIR/montado`. `clave-anexo-web.py` lee esas variables y deja `TLS_CERT_DIR` apuntando allí. Borrar ese directorio en la limpieza. Prohibir de forma explícita tocar `~/.local/share/asterisk-lab-certs`.

**5. Tarea 3 y Reglas: nada prueba que no se tocaron `asterisk-1511`, `asterisk-f5` ni la imagen `:lab`.**
Con un solo `docker compose build` sin variables, la imagen nueva toma el tag `:lab`, y la próxima vez que se recree el contenedor vivo la usaría.
**Corrección:** antes de la Tarea 3, registrar con `verificar.sh` lo siguiente, y repetirlo al final para comparar que no cambió:
- `docker image inspect seguridad-graneros/asterisk-1511:lab --format '{{.Id}}'`;
- `docker inspect -f '{{.Id}} {{.State.StartedAt}}' asterisk-1511 asterisk-f5`;
- `docker network ls --format '{{.ID}} {{.Name}}' | grep -E 'asterisk(-f5)?_'`.

Ese chequeo es solo lectura. Si se quiere evitar del todo cualquier comando sobre los vivos, comparar únicamente el Id de la imagen `:lab`.

**6. Tarea 2: la compilación puede bajar código sin verificar.**
`make install` baja por defecto los sonidos `CORE-SOUNDS-EN-GSM` desde la red. `configure`/`make` pueden bajar los paquetes «bundled»: pjproject 2.17, y quizá jansson o libjwt según las opciones, cosa que no verifiqué para la 20.22. Todo eso sin pasar por `verificar-fuente.sh`. Además, sin un comprobante, el plan no puede asegurar que en ejecución se use la 2.18 y no la incluida.
**Corrección:**
- un `RUN` solo descarga y verifica;
- `configure`, `make` e `install` van en un `RUN --network=none`, sin agregar una línea `# syntax=` sin digest;
- `configure --without-pjproject-bundled --without-jansson-bundled` (y lo mismo para libjwt si la opción existe);
- en menuselect, `--disable-category MENUSELECT_CORE_SOUNDS --disable-category MENUSELECT_MOH --disable-category MENUSELECT_EXTRA_SOUNDS`; el dialplan no usa `Playback`;
- caso bats: el `RUN` que llama a `make` lleva `--network=none`.

**7. Tarea 2: no se dice cómo llegan las bibliotecas de pjproject a la etapa final.**
La etapa final enumera paquetes de Alpine, pero no las `libpj*.so` del prefijo. Si se compila como biblioteca compartida y se instala en otro `DESTDIR`, `res_pjsip` no carga.
**Corrección:** elegir una forma:
- estática con `-fPIC` (`--disable-shared`), enlazada dentro de los módulos como hace la incluida;
- o `make install DESTDIR=/staging` de pjproject en el mismo árbol que Asterisk.

En los dos casos, agregar la verificación `docker run --rm --entrypoint sh <img> -c 'for f in /usr/lib/asterisk/modules/*.so /usr/sbin/asterisk; do ldd "$f" 2>&1 | grep -q "not found" && echo "$f"; done' | grep -c . | grep -qx 0`. Ojo: `grep -c` sale con 1 cuando cuenta 0, así que la línea correcta es `test -z "$(…)"`.

Indicar además `--with-external-srtp`, o desactivar el srtp interno de pjproject, para que no choquen los símbolos con el `libsrtp` que usa `res_srtp`. Y fijar `--prefix=/usr --sysconfdir=/etc --localstatedir=/var --libdir=/usr/lib`, porque los scripts esperan `/var/lib/asterisk/static-http` y `/var/run/asterisk`.

**8. Tarea 2: compilar todo agranda la superficie de ataque.**
El paquete de Alpine reparte módulos en subpaquetes; compilar entero trae `res_ari*`, `res_phoneprov`, `res_pjsip_phoneprov`, `chan_sip`, `pbx_dundi` y otros. Con `autoload=yes`, se cargan todos los que `modules.conf.tpl` no excluye. El propio diagnóstico cita un aviso de ARI sobre WebSocket y otro de AMI por HTTP, y el listener HTTPS 8089 está activo.
**Corrección:**
- menuselect `--disable` obligatorio (no «si lo permite») de `chan_sip`, `chan_iax2`, `chan_unistim`, `pbx_dundi`, `pbx_ael`, `pbx_lua`, `res_ari*`, `app_stasis`, `res_stasis*`, `res_phoneprov`, `res_pjsip_phoneprov_provider`, `res_pjsip_history` y de todos los `cdr_*`/`cel_*`, salvo los que exija el dialplan;
- quitar «opus si se usa» (`codec_opus` no es libre): sin opus;
- verificación nueva: `asterisk -rx 'module show like res_ari'` debe decir `0 modules loaded`.

**9. Tarea 3, primera verificación: la compuerta de carga dentro de `verificar.sh` deja un rojo permanente.**
Si la memoria o la carga no alcanzan, el registro queda en rojo y bloquea la entrega. Además contradice «se espera hasta 30 min», y es redundante: `carga-segura` ya espera tranquilidad (16 GB mínimos, carga 48). Por otro lado, `docker build` corre dentro de `dockerd`, fuera del scope de `carga-segura`, y `-j"$(nproc)"` dentro del build son 72 trabajos sin tope de memoria.
**Corrección:**
- registrar solo `$HOME/bin/carga-segura asterisk-endurecido -- docker build -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk`;
- reemplazar `-j"$(nproc)"` por `ARG MAKE_JOBS=8` y `make -j"$MAKE_JOBS"`;
- quitar la medición con `free`/`loadavg` de `verificar.sh` y la espera manual.

**10. Tarea 3, verificaciones posteriores al humo: hay chequeos que pasan sin probar nada.**
- La línea 197 (`test -z "$(docker ps … | grep '^asterisk-endurecido ' …)"`) también pasa si el contenedor no existe.
  **Corrección:** anteponer `docker ps --format '{{.Names}}' | grep -qx asterisk-endurecido &&` y exigir que todos los puertos empiecen por `127.0.0.1:`.
- La línea 195 (`grep -q "2\.18"`) es floja.
  **Corrección:** `grep -qE 'against: 2\.18$'`; la salida de `pjsip show version` en la 20.x es `PJPROJECT version currently running against: …`. El plan B con `pjproject show buildopts` probablemente no imprime la versión; mejor quitarlo y que, si no está, sea un bloqueo.

**11. Tarea 3: el test nuevo se llama `i5`, pero ese nombre ya existe en `infra.bats:108` (transcripción).**
**Corrección:** llamarlo `i8: la imagen se parametriza con :lab por omisión` y, además de buscar el literal, renderizar sin variables y comprobar que `services["asterisk-1511"].image` sea `seguridad-graneros/asterisk-1511:lab`, como hace i4b.

**12. Tarea 2, tests d3 y d4: no prueban lo que dicen.**
- d3 busca línea por línea, y el `apk add` va partido con `\`: un `asterisk` en la línea siguiente no se detecta.
- d4 rechaza cualquier `-dev`, así que fallaría con un `2>/dev/null` legítimo.

**Corrección:** unir las líneas continuadas antes de buscar (`sed -e :a -e '/\\$/N; s/\\\n//; ta'`), restringir la búsqueda a las líneas `apk add` y usar `(^| )[a-z0-9+-]+-dev( |$)`. Agregar también un `--rojo` de la Tarea 2 antes de tocar el Dockerfile (TDD).

**13. Diagnóstico y Tarea 4: la comprobación del commit del tarball no agrega integridad.**
La cabecera pax `comment` la escribe quien genera el tarball: un tarball alterado puede traer cualquier commit. Toda la integridad descansa en el sha256 fijado. Además, GitHub genera ese tarball al vuelo y ya cambió el formato una vez, así que la suma puede romperse sin que haya ataque (falla cerrada, lo cual está bien).
**Corrección:** decirlo así en el README, y que el sha256 de Asterisk se obtuvo de su `.sha256` oficial verificando la firma `.asc` del Asterisk Development Team, con la huella de la llave anotada. Opcional: verificar la `.asc` en el build.

**14. Pasos ambiguos para el constructor.**
- «Si `humo.sh` se para antes de levantar el contenedor, el humo hay que levantarlo con el `up` del propio humo» no se puede ejecutar. Reemplazarlo por: «si el humo falla, se corrige y se vuelve a correr completo; nunca un `up` a mano».
- «Hay que comprobar con `git status --ignored`» no dice qué se espera. Escribir: «`git status --porcelain --ignored infra/asterisk` no lista `.env`».
- En el fixture de `fuentes.bats`, el commit tiene que llevar `git -c user.name=t -c user.email=t@example.invalid commit`. Sin eso falla en un entorno sin identidad de git configurada.

No encontré fugas de secretos ni de IP en el plan. El `100.64.0.10` de ejemplo está bien, y la `100.88.136.51` que aparece en `humo.sh` y `certificado-lab.sh` ya estaba antes de este plan.

VEREDICTO: OBJECIONES
