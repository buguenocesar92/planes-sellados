# Plan B: `hefesto-studio-docker` listo para Coolify (rama `coolify`), versión 3

Repo: `/home/cesar/Dev/hefesto-studio-docker`, rama `coolify`. No cambies de rama. Coolify lo despliega desde `https://github.com/buguenocesar92/hefesto-studio-docker`, rama `coolify`, con el build pack Docker Compose. Traefik va delante y pone el TLS y el dominio.

## Diagnóstico

### Estado actual de la rama, ya revisado y correcto (NO tocar)
- `compose.yaml:1-49`: no tiene `name:` raíz, ni servicio `caddy`, ni `ports:`, ni `env_file`. Las variables van explícitas en `environment` (`compose.yaml:19-30`). El healthcheck de `app` está en `compose.yaml:34-44`.
- `scripts/coolify-check.sh`: ya cumple los ítems 1, 2 y 3 de la revisión 1 (binds, `--project-directory`, argumento opcional con el compose).
- `README.md:35-57`: la sección «Despliegue en Coolify (MVP Hefesto)» ya está corregida.
- `.superpowers/minimax/coolify/verificacion.txt`: ya tiene la salida roja contra `aa16c39` y la verde final.

### Lo que falta: `portable/README.md` todavía describe Caddy y el puerto 8080 publicado
- `portable/README.md:3`: dice «Node.js 24, PostgreSQL 17 y Caddy», pero Caddy ya no existe.
- `portable/README.md:29` (dentro del bloque de código) y `:32`: apuntan a `http://localhost:8080`, que ya no se publica sin un override.
- `portable/README.md:36`: el párrafo de «Producción» empieza hablando del «uso local sin Coolify». No dice que en producción enruta Coolify ni que `APP_URL` debe ser el dominio público.
- `portable/README.md:38`: dice «Caddy recibe tráfico y fija la IP de origen…». Es falso. **[REPETIDO]**: falló dos veces porque solo se editó la línea 36.

Causa probable de los fallos: se pidió «ajustar 36-38» sin dar el texto exacto de cada línea. En esta versión, cada línea se reemplaza **entera** por un texto literal, y un test comprueba línea por línea con `grep -xF` (coincidencia exacta de línea completa).

## Tarea 1: test de aceptación del contrato (CUMPLIDA, no repetir)
`scripts/coolify-check.sh` ya existe y ya se registró su salida roja. No lo modifiques.

## Tarea 2: cambios del contrato en compose y README raíz (CUMPLIDA, no repetir)
No toques `compose.yaml` ni `README.md`.

## Tarea 3: verificación del contrato (CUMPLIDA; se vuelve a correr en la Tarea 5)

## Tarea 4: corregir `portable/README.md` (reescribe los ítems [REPETIDO] y el ajuste menor)

Archivo a modificar: **solo** `portable/README.md`.

### Paso 4.1: escribir el test primero (TDD)
Crea el archivo **fuera del repo** con este comando exacto. No lo commitees.

```bash
cat > /tmp/check-portable-readme.sh <<'EOF'
#!/usr/bin/env bash
set -uo pipefail
f="portable/README.md"
fail=0

L3='Incluye la web completa, Node.js 24 y PostgreSQL 17. Conserva portada, catálogo, legales, KraftDo y fichas de productos. **No es Laravel**: el frontend puede migrarse después a Blade y las migraciones/contratos sirven de referencia.'
L32='Abre http://localhost:8080. En Linux también puedes usar `sh portable/scripts/setup.sh`. `seed` actualiza el catálogo, no borra solicitudes. Las migraciones registran versiones y usan bloqueo y transacciones.'
NOTA='Requiere el override con `ports: ["8080:3000"]` descrito en Producción.'
PROD='En producción el dominio lo enruta Coolify (o el proxy inverso propio del operador) hacia el servicio `app`, y `APP_URL` debe ser el dominio público exacto. Este compose ya no incluye Caddy ni publica puertos; para uso local sin Coolify agrega un override propio que publique `app` (p. ej. `ports: ["8080:3000"]`). Las variables `SITE_ADDRESS`, `HTTP_PORT` y `HTTPS_PORT` ya no aplican. **Esto sustituiría el alojamiento Sites actual; el paquete no cambia DNS ni migra la publicación por sí solo.** Puedes validar primero con otro subdominio de tu propiedad.'
PROXY='No publiques el puerto de PostgreSQL ni el de Node. El proxy inverso (Traefik en Coolify) recibe el tráfico y debe fijar la IP de origen para el límite de solicitudes. El límite es local a cada proceso; antes de escalar a varias réplicas utiliza un almacén compartido y medidas antiabuso. No copies tokens al JavaScript del navegador.'

chk() { if grep -qxF -- "$2" "$f"; then echo "OK: $1"; else echo "FALLA: $1"; fail=1; fi; }
chk "linea 3 sin Caddy" "$L3"
chk "linea 32 intacta" "$L32"
chk "nota del override" "$NOTA"
chk "parrafo Produccion" "$PROD"
chk "frase del proxy" "$PROXY"

if grep -n 'Caddy recibe' "$f"; then echo "FALLA: sigue 'Caddy recibe'"; fail=1; else echo "OK: sin 'Caddy recibe'"; fi
n=$(grep -c 'Caddy' "$f")
if [ "$n" = "1" ]; then echo "OK: Caddy solo aparece 1 vez"; else echo "FALLA: Caddy aparece $n veces (esperado 1)"; fail=1; fi

# orden: linea 32, linea vacia, nota
a=$(grep -nxF -- "$L32" "$f" | cut -d: -f1)
b=$(grep -nxF -- "$NOTA" "$f" | cut -d: -f1)
if [ -n "$a" ] && [ -n "$b" ] && [ "$b" = "$((a+2))" ]; then echo "OK: nota justo despues de la linea 32"; else echo "FALLA: nota no esta en la linea $((${a:-0}+2))"; fail=1; fi

echo "resultado=$fail"
exit $fail
EOF
```

Corre el test **antes** de editar y guarda la salida roja:
```bash
cd /home/cesar/Dev/hefesto-studio-docker
bash /tmp/check-portable-readme.sh 2>&1 | tee -a .superpowers/minimax/coolify/verificacion.txt
```
Salida esperada: aparecen varias líneas `FALLA:` (como mínimo `linea 3 sin Caddy`, `nota del override`, `parrafo Produccion`, `frase del proxy` y `sigue 'Caddy recibe'`) y la última línea es `resultado=1`.

### Paso 4.2: cuatro ediciones exactas con la herramienta Edit
Reglas obligatorias:
- Cada `old_string` es la línea **completa** actual. Cada `new_string` es la línea completa nueva.
- Cada párrafo sigue en **una sola línea física**. No partas líneas, no cambies acentos, no conviertas las comillas tipográficas.
- No toques ninguna otra línea.

**Edición A (línea 3).**
- `old_string`: `Incluye la web completa, Node.js 24, PostgreSQL 17 y Caddy. Conserva portada, catálogo, legales, KraftDo y fichas de productos. **No es Laravel**: el frontend puede migrarse después a Blade y las migraciones/contratos sirven de referencia.`
- `new_string`: el valor de `L3` del test, tal cual.

**Edición B (después de la línea 32).** Inserta una línea vacía y la nota.
- `old_string`: el valor de `L32` del test (la línea 32 actual, que no cambia).
- `new_string`: esa misma línea, un salto de línea, una línea vacía y luego `Requiere el override con `ports: ["8080:3000"]` descrito en Producción.` Es decir:
```
Abre http://localhost:8080. En Linux también puedes usar `sh portable/scripts/setup.sh`. `seed` actualiza el catálogo, no borra solicitudes. Las migraciones registran versiones y usan bloqueo y transacciones.

Requiere el override con `ports: ["8080:3000"]` descrito en Producción.
```
La línea vacía que ya existía antes de `## Producción` se conserva.

**Edición C (párrafo de Producción, antes la línea 36).**
- `old_string`: `Este compose ya no incluye Caddy ni publica puertos; para uso local sin Coolify agrega un override propio que publique `app` (p. ej. `ports: ["8080:3000"]`). Las variables `SITE_ADDRESS`, `HTTP_PORT` y `HTTPS_PORT` ya no aplican. **Esto sustituiría el alojamiento Sites actual; el paquete no cambia DNS ni migra la publicación por sí solo.** Puedes validar primero con otro subdominio de tu propiedad.`
- `new_string`: el valor de `PROD` del test, tal cual.

**Edición D (antes la línea 38) [REPETIDO]: no la omitas.**
- `old_string`: `No publiques el puerto de PostgreSQL ni el de Node. Caddy recibe tráfico y fija la IP de origen para el límite de solicitudes. El límite es local a cada proceso; antes de escalar a varias réplicas utiliza un almacén compartido y medidas antiabuso. No copies tokens al JavaScript del navegador.`
- `new_string`: el valor de `PROXY` del test, tal cual.

Antes de pasar al paso siguiente, confirma que se hicieron las cuatro:
```bash
grep -c 'Caddy recibe' portable/README.md
```
Esperado: `0`. Si sale `1`, falta la Edición D: hazla.

### Paso 4.3: el test pasa a verde
```bash
bash /tmp/check-portable-readme.sh 2>&1 | tee -a .superpowers/minimax/coolify/verificacion.txt
```
Salida esperada, exactamente 9 líneas:
```
OK: linea 3 sin Caddy
OK: linea 32 intacta
OK: nota del override
OK: parrafo Produccion
OK: frase del proxy
OK: sin 'Caddy recibe'
OK: Caddy solo aparece 1 vez
OK: nota justo despues de la linea 32
resultado=0
```

### Criterios de aceptación
- `bash /tmp/check-portable-readme.sh` termina con `resultado=0` y código de salida 0.
- `git diff --stat -- portable/README.md` muestra solo ese archivo con cambios. `git diff -- portable/README.md` muestra únicamente las líneas 3, 33-34 (nuevas), 36 (o 38 tras el corrimiento) y 38 (o 40).
- La línea 29 (`Invoke-RestMethod http://localhost:8080/api/health`) queda sin cambios: la nota nueva la cubre.

## Tarea 5: verificación final y commit

```bash
cd /home/cesar/Dev/hefesto-studio-docker
bash scripts/coolify-check.sh 2>&1 | tee -a .superpowers/minimax/coolify/verificacion.txt; echo "exit=${PIPESTATUS[0]}" | tee -a .superpowers/minimax/coolify/verificacion.txt
git commit --only -m "Actualiza portable/README.md al compose sin Caddy: Coolify enruta el dominio y el uso local requiere publicar app con un override" -- portable/README.md
git diff main --stat 2>&1 | tee -a .superpowers/minimax/coolify/verificacion.txt
git status --short
```
Salida esperada:
- `exit=0` tras `coolify-check.sh`.
- `git diff main --stat` lista exactamente 4 archivos: `README.md`, `compose.yaml`, `portable/README.md` y `scripts/coolify-check.sh`.
- `git status --short` no muestra nada de `portable/`, `compose.yaml`, `README.md` ni `scripts/`. Si `.superpowers/` está ignorado, no aparece; si aparece, **no** lo agregues.

Criterios de aceptación:
- `git log -1 --format=%s` coincide con el mensaje de arriba.
- `git log -1 --format=%B` no menciona `.superpowers`, planes, MiniMax, IA ni `Co-Authored-By`.
- `git show --stat HEAD` toca solo `portable/README.md`.

## Cambios al plan
- No cambia ningún criterio de aceptación de las versiones anteriores.
- Se añade la Tarea 4, con criterios comprobables mediante `grep -xF`, para resolver los ítems de la revisión 2:
  - Ítem 1 [REPETIDO]: líneas 3, 32 y 38.
  - Ítem 2: línea 36.
- La línea 3 dice «Node.js 24 y PostgreSQL 17», no «Node.js 24, PostgreSQL 17», para que la frase quede gramatical al quitar «y Caddy».
- La Tarea 5 usa `${PIPESTATUS[0]}` en vez de `$?`. Con `| tee`, `$?` devolvía el código de `tee` y no el del script.

## Fuera de alcance
- Modificar `compose.yaml`, `README.md`, `scripts/coolify-check.sh`, `Dockerfile`, `server.mjs` o cualquier otro archivo distinto de `portable/README.md`.
- Commitear `/tmp/check-portable-readme.sh` o `.superpowers/`.
- Hacer push (lo hace el orquestador), tocar `main`, `git stash`, `reset`, `rebase` o `--amend`.
- Leer `.env` reales, llaves o certificados.
- Cambiar versiones de imágenes o agregar funcionalidades.
- Reescribir otras secciones de `portable/README.md`: Inicio, API, Respaldo, GitHub, Verificación.

PLAN_LISTO
