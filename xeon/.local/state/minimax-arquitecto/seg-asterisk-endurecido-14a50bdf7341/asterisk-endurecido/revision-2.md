**Revisión ronda 2 de asterisk-endurecido: hacen falta cambios, 3 ítems.**

La evidencia de `verificacion.txt` cuadra con el diff y con el plan:
- **Verificador de fuentes:** el bloque rojo de la Tarea 1 se registró antes de crear el script.
- **Pruebas bats:** los casos d1–d11 pasan. Las dos diferencias con el plan son correcciones válidas, porque al unir las líneas las dos llamadas a `verificar-fuente.sh` quedan en una sola:
  - d7 usa `grep -oE` en vez de `grep -nE`;
  - d3 tiene una expresión regular más amplia.
- **Humo e imagen:** el humo pasa entero sobre la imagen `cd44fe99`, con RTP 13000-13050 (líneas 904-936). Dice `against: 2.18`. ARI y `chan_sip` no están cargados. Los comandos nuevos del plan para `id -u/-g` y `ldd` están en verde (líneas 1179-1182).
- **Lo vivo no se tocó:** las fotos de `:lab`, `asterisk-1511` y `asterisk-f5` dan lo mismo antes y después, en las dos tomas.
- **Suite final:** `bats` completo da 155/155.
- **Ronda 1:** sus ítems ya no aplican. Los humos interrumpidos se repitieron completos y en verde, y los comandos `id`/`ldd` que fallaban los reemplazó el plan.

**Desvíos del plan que acepto:**
- **pjproject compartido en vez de estático:** está justificado en `nota-constructor.md` (los módulos se cargan con `dlopen`, y con la versión estática cada uno tendría su propia copia del estado) y el humo lo confirma.
- **Cambio en `c1b`/`c1c` de `pjsip.bats`:** era necesario porque el plan obliga a nombrar los `cdr_*` en menuselect. Además, `c1c` comprueba que la prueba detecta un `--enable` de `cdr_csv` y tiene su rojo registrado.

1. **`infra/asterisk/README.md:246`**: el ejemplo «Probar la imagen nueva sin tocar la que corre» exporta `ASTERISK_PUERTO_RTP=12000-12050`. El plan cambió a 13000-13050 justamente porque `asterisk-f5` ya publica `127.0.0.1:12000`. Quien siga el README choca con el contenedor vivo y el `up` falla (pasó en la línea 283 de `verificacion.txt`).
   **Corrección:** poner `ASTERISK_PUERTO_RTP=13000-13050` en esa línea, con un comentario corto que diga que 12000 lo ocupa `asterisk-f5`.

2. **`infra/asterisk/Dockerfile:161-163`**: la lista de `--disable` de menuselect no trae **`cdr_syslog`**. Ese módulo existe en Asterisk 20 (`cdr/cdr_syslog.c`), y con musl hay `syslog.h`, así que se compila y queda en `/usr/lib/asterisk/modules/`. El plan exige desactivar en menuselect «todos los `cdr_*` y `cel_*`». Hoy no se carga solo gracias al `noload` de `modules.conf`, que es otra capa. Además, el README y `nota-constructor.md` dicen que los backends CDR/CEL «no se compilan», y eso no es cierto mientras falte este.
   **Corrección:**
   - agregar `--disable cdr_syslog` junto a los demás `cdr_*`;
   - agregar a d11 de `fuentes.bats` una comprobación de `cdr_syslog`;
   - reconstruir la imagen con `carga-segura` y registrar con `verificar.sh` (Tarea 3):
     `test -z "$(docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'ls /usr/lib/asterisk/modules | grep -E "^(cdr|cel)_"')"`;
   - después, la limpieza de la Tarea 3 y `bats --tap infra/asterisk/tests/` de nuevo.

3. **`infra/asterisk/Dockerfile:237-238`** (menor): el staging se copia entero a la imagen final, con `/usr/include` incluido: las cabeceras `pj*` de `make install` de pjproject y las de `asterisk/` de `make install`. El plan pide una etapa final «sin compilador ni `-dev`». Las cabeceras de desarrollo no deben llegar a la imagen de ejecución, por la misma razón por la que ya se borran los `.a` y `pkgconfig`.
   **Corrección:** agregar `rm -rf /staging/usr/include` junto a `rm -f /staging/usr/lib/libpj*.a`. El humo y la verificación de `ldd` se repiten en la misma reconstrucción del ítem 2.

Fuera de la lista, sin bloquear:
- `build/patches/pjproject/0000-remove-third-party.patch` se copia y entra en `SHA512SUMS`, pero no se aplica nunca. Es un archivo muerto, aunque la nota explica por qué.
- La evidencia no muestra el `docker image rm` de `:endurecido` después de la última reconstrucción (líneas 1113-1178), y la verificación posterior a la limpieza no lo comprueba.

VEREDICTO: CAMBIOS
