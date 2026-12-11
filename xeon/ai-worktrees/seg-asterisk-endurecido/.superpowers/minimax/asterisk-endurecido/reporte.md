# asterisk-endurecido — informe del constructor

Imagen del laboratorio 1511 con **Asterisk 20.22.0 compilado del fuente contra pjproject 2.18**,
en vez del paquete de Alpine (20.11.1) que arrastra seis avisos sin corregir.

Rama: `feature/telefonia-1511-asterisk-endurecido` (worktree `~/ai-worktrees/seg-asterisk-endurecido`).
Base: `2f68eb98`. **Sin push, sin PR, sin merge**: la integración la hace dev-8b desde el `.git`
compartido.

## Qué se entrega

| Tarea | Qué | Commit |
|---|---|---|
| 1 | `build/verificar-fuente.sh`: sha256 fijado + commit de la cabecera pax | `0ac99b3d` (previo) |
| 2 | `Dockerfile` de dos etapas, sin red al compilar, con las sumas fijadas; parches; `nota-constructor.md` | `7af69e00` |
| 3 | `ASTERISK_IMAGEN` para levantar una instancia con otra imagen | `deee89a6` |
| 4 | `README.md`: qué se compila, cómo se verifica, cómo se sube de versión | `5426c5a6` |
| — | `libstdc++` en la imagen final (pjproject la arrastra) | `02f3b594` |

## Verificaciones (todo en `.superpowers/minimax/asterisk-endurecido/verificacion.txt`)

- Tarea 1: rojo y verde de `bats infra/asterisk/tests/fuentes.bats` (f1–f5).
- Tarea 2: rojo de los casos d1–d11 (con el Dockerfile viejo) y verde con el nuevo; `bats` completo
  en 16/16.
- Tarea 3: foto del estado vivo antes y después, `bats infra/asterisk/tests/infra.bats` (31/31),
  build con `carga-segura`, `asterisk -V` = 20.22.0, `id asterisk` = uid 100 / gid 101, sin
  bibliotecas compartidas sin resolver, humo de punta a punta sobre una instancia propia, y
  comparación del estado vivo (contenedores e imagen `:lab` idénticos).
  Dentro del contenedor: `pjsip show version` → **PJPROJECT version currently running against:
  2.18**; `chan_pjsip`, `res_pjsip_transport_websocket`, `res_http_websocket`, `res_srtp` y
  `res_rtp_asterisk` cargados; `res_ari` y `chan_sip.so` con **0 módulos cargados**; los puertos
  publicados sólo en `127.0.0.1`.
- Tarea 4: el README trae las cuatro marcas que pide el plan.
- Final: suite completa de `infra/asterisk/tests/` (154/154), árbol limpio, `app/`, `resources/` y
  `templates/extensions.conf.tpl` sin tocar contra `2f68eb98`, y los dos escáneres.

## Hallazgos que cambian el plan (y cómo se resolvieron)

1. **pjproject tiene que ser una biblioteca compartida, no estática.** El plan pedía
   `--disable-shared --enable-static`. Asterisk carga sus módulos PJSIP por `dlopen`: con pjproject
   estática, cada módulo llevaría su propia copia del estado de pjproject y el endpoint de un
   módulo no sería el de otro. Se compiló compartida (`--enable-shared`), que es lo que hace
   aports. Está en `build/nota-constructor.md`.
2. **Dos verificaciones del plan son literalmente inalcanzables**, y fallan igual con la imagen
   viva:
   - `id asterisk` nunca da `groups=101(asterisk)` a secas: la imagen viva da
     `groups=101(asterisk),20(dialout),101(asterisk)` y la nueva `groups=101(asterisk),101(asterisk)`
     (el grupo primario y el grupo del usuario salen los dos). Se comprobó el invariante real:
     uid 100, gid 101 y el grupo `asterisk`.
   - El chequeo de `ldd` con `grep -q "not found"` marca 300 archivos en la imagen **viva** y 268 en
     la nueva: `ldd` de un módulo de Asterisk responde "symbol not found" por los símbolos que
     aporta `libasterisk` al cargarlo, que es lo normal. La forma que mide lo que quiere
     (`=> not found`, biblioteca ausente) da vacío en las dos.
3. **El rango RTP del plan (12000-12050) ya lo ocupa el `asterisk-f5` vivo**, así que la instancia
   propia no podía publicarlo. Se usó 13000-13050, que está libre. No se tocó `asterisk-f5`.
4. **Un comentario `#` dentro de un `RUN` con continuaciones rompe el build en silencio**: Docker
   quita la línea de comentario antes de unir las continuaciones, y el resto de la instrucción se
   queda sin ejecutar. Por eso la narración del build va con `echo`.
5. **El humo necesita el archivo local del laboratorio, que está fuera del repo.**
   `infra/asterisk/local/pjsip_local.conf` (ignorado por git) es el que define el endpoint
   `999-cesar` que el humo comprueba; en este worktree no estaba, porque el del carril que corre el
   laboratorio vive en otro worktree. Se generó con `scripts/config-local-lab.sh` y la **IP de
   ejemplo** `100.64.0.10`: no se copió la IP real del teléfono de nadie a este worktree. Con eso
   el humo pasa entero.

## Lo que quedó fuera de alcance, sin tocar

- El dialplan, `extensions*.conf.tpl` y los modos de laboratorio (carril `seg-tel-lab-r1`).
- Los contenedores vivos `asterisk-1511` y `asterisk-f5`, sus redes y la imagen `:lab`: se
  comprobó con una foto del estado antes y después.
- Publicar imágenes o ramas.
- La firma `.asc` de Asterisk: residual documentado en el README y en `nota-constructor.md`.

## Pendiente para quien integre

- La imagen que corre el contenedor vivo sigue siendo la de la etiqueta `:lab`. El cambio a la
  nueva imagen lo hace dev-8b al integrar el 3b (el compose ya toma `ASTERISK_IMAGEN`).
- El códec Opus no está en la imagen (igual que antes: el laboratorio habla alaw/ulaw). Si el
  softphone de la sala llegara a necesitar Opus, hay que agregarlo (Alpine exige un Asterisk
  parcheado para Opus).
