# Patrones del kit Grupo A — método ya probado (leer antes de construir)

Todo lo de aquí está **verificado con ensayo real** en los kits ya cerrados (vikunja, limesurvey, vaultwarden, metabase,
snipeit, listmonk, discourse, linkding, drawio, ntfy, easyappointments, nextcloud, pretix, dolibarr, memos).
**Aplícalos de entrada**: son lo que hace que un kit salga bien a la primera.

## Los cinco puntos

1. **Receta única** en `deploy/`: `compose.yaml` (byte a byte del compose canónico de la raíz, atado con un test `cmp`),
   `.env.example` **solo con nombres, nunca valores**, y `README.md` con el orden de instalación, qué se respalda y cada
   cuánto, y qué pasos quedan manuales.
2. **Contrato de respaldo y restauración** `backup.py` / `restore.py` / `check_backup.py`, **probado de verdad**.
3. **Secretos** solo por variable de entorno o gestor; verificado con el escáner.
4. **Entrada en el catálogo** del portal (id, software+licencia+SPDX, receta, variables, despliegue, respaldo, datos
   personales). Si no puedes determinar un dato, **no lo inventes**: deja el hueco documentado.
5. **Estado real de despliegue** en Coolify, o la razón por la que no está.

## Reglas que el ensayo real demostró

- **La línea base se lee de la IMAGEN** (`docker run --pull=never --network none`), nunca de una lista fija: validar el
  destino contra «vacío» hace que la restauración **aborte siempre** en producción (Docker repuebla el volumen con lo de
  la imagen).
- **TLS**: destino no local → **solo `verify-full`** con la CA **dedicada**. `disable`/`allow`/`prefer`/`require`/**`verify-ca`**
  solo para loopback o el **nombre de servicio del compose** (`verify-ca` no comprueba el hostname). Guard `tls_destino.sh`
  **antes de abrir el socket**, con los valores **efectivos** del contenedor, y **abortar el arranque** si no son admisibles.
- **`restore.py`**: escribe con `O_EXCL|O_NOFOLLOW` (**no sigue symlinks** y **no sobrescribe**), **exige `--confirmar`**,
  valida el **sha256 del respaldo antes de escribir**, y **rechaza el destino ocupado con código 5** auditando el aborto.
- **Extracción de tar**: solo se admiten **miembros regulares** (fichero o directorio); **symlink, hard link, nodo de
  dispositivo y FIFO se rechazan**; la misma validación va en `check_backup.py`.
- **Firma del manifiesto**: el manifiesto se **firma con Ed25519** sobre una envoltura canónica (software, versión, base,
  estado, artefactos y todos los sha256) y se verifica con la **clave pública fijada** **antes** de restaurar; la clave
  privada vive **fuera del repo** y aparte del almacenamiento de respaldo.
- **`.gitleaks.toml`**: nunca declares `[allowlist]` y `[[allowlists]]` a la vez (8.19+ rechaza el archivo); allowlist **de
  valor**, no de ruta; y **ancla** los valores exactos (`^GENERAR_CON_SCRIPT$`), porque un comodín de prefijo deja pasar
  secretos reales.
- **Estado de Coolify**: solo lectura, token en fichero **0600** y **nunca en argv**, URL **parseada** (`urllib.parse`), sin
  usuario/contraseña ni caracteres de control, **loopback exacto** (127.0.0.1/::1/localhost: un prefijo `127.*` deja pasar
  `127.0.0.1.atacante.example`), sin seguir redirecciones, y en modo SSH la URL **no se interpola en el shell remoto**.
- **`curl` con `-q` como PRIMER argumento** en las dos llamadas: sin eso lee el `.curlrc` del usuario (puede traer `insecure`).

## Dos reglas más queinzó el revisor de seguridad (aplicar a todo kit nuevo)

- **La puerta de «destino vacío» tiene que fallar CERRADO y estar ATADA a la base que se restaura.** El `psql` que cuenta
  las tablas debe llevar `--dbname=<la misma base>` que luego recibe `pg_restore`: si cuenta la base por defecto del
  contenedor, **puede estar mirando otra** y dejar restaurar encima de datos. Y si la cuenta **falla** (contenedor caído,
  base inexistente, error de permisos), eso es **error**, nunca «0 tablas».
- **El cifrado no es autenticación.** `age` cifra y los checksums **dentro del mismo respaldo** los puede cambiar quien
  pueda escribir en él. Hace falta una **firma Ed25519 desacoplada** sobre un manifiesto canónico que incluya el **SHA-256
  del payload cifrado** y la identidad (software, versión, base), verificada con una **clave pública fijada aparte**,
  **antes de descifrar o de invocar `pg_restore`**.

- **La extracción de tar impone el invariante de miembros planos DENTRO de la función**, no en el que llama: se
  **rechazan** los nombres **absolutos**, con **`/`** o **`\`**, o que sean **`.`**, **`..`** o vacíos; se **valida el
  archivo entero antes de escribir nada**; y cada miembro se crea **relativo al descriptor del destino**
  (`os.open(m.name, …, dir_fd=destino_fd)`), de modo que la ruta no pueda salirse. **`O_NOFOLLOW` no cubre el recorrido
  por `..`**: solo impide seguir un symlink en el componente final.

## Tres reglas más que el revisor destapó (aplícalas a TODO preflight, sea del lenguaje que sea)

1. **El guard nunca se localiza por variable de entorno.** Si el preflight acepta `TLS_DESTINO_GUARD` (o cualquier
   variable que apunte a un script), quien la pueda poner **ejecuta código arbitrario** antes de arrancar el servicio. →
   El guard se ejecuta **siempre** en su ruta **canónica relativa al repo**; si hay que moverlo, por un mecanismo
   privilegiado y **verificando el `realpath`**. Y el guard recibe un **entorno mínimo con lista blanca**, para que **no**
   le lleguen las credenciales de la base.
2. **Todas las variables de modo TLS se validan y se normalizan.** Validar solo `PGSSLMODE` y `POSTGRES_SSLMODE` deja
   abierta la puerta a `DB_SSLMODE` (o cualquier otra que use un cliente): un cliente puede quedarse con un modo **más
   débil** que el validado. → Se recogen **todas** las que usen los clientes desplegados, se **rechaza** si alguna
   diverge, para destino remoto se exige **`verify-full` en todas**, y se **normalizan** (exportan) al modo validado.
3. **La puerta se llama, y el mensaje de éxito va DESPUÉS.** Se han encontrado tres formas de que una puerta exista y no
   bloquee: el mensaje de «contrato cumplido» impreso **antes** de mirar el destino · `verificar_destino()` **definida sin
   llamar** · y el **test de la puerta** apuntando a un stub inexistente (simulaba «no se pudo ejecutar» en vez de «ejecutó y
   falló», o sea **no probaba la puerta**). El test tiene que **romper la fuente** de verdad.

## Bugs que solo aparecen en el ensayo real (y que hay que vigilar)

`pg_restore` **exige `--dbname`** (con `PGDATABASE` solo se queja) · `COMMENT ON SCHEMA public` **aborta** la restauración
si el rol no es dueño del esquema · `GRANT CONNECT` debe apuntar a `current_database()`, no al nombre literal ·
`REVOKE ALL ON EXECUTE ON FUNCTIONS` **no es SQL válido** (rompe el script en Supabase) · `HOME=/root` rompe la
**conexión TLS** del preflight · `chown` de `/var/ncdata` es **imposible** para `www-data` · el `find` de **busybox** no
conoce `--maxdepth` · **solape de red** (`Pool overlaps`) al elegir el segmento de red Docker: elige uno libre entre las
redes Docker y las rutas del kernel, **sin tocar redes ajenas** · `pg_dump` en vez de `pg_restore` · `--profile` mal puesto ·
`CREATE SCHEMA` que el rol no puede crear.

## Método

- **Escribe el plan primero** (Dirección A: `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`;
  `env -C <repo> bash $S/claude-arquitecto.sh planificar <slug> "<objetivo compacto>"`). **Objetivo COMPACTO**: una sesión
  hermana tardó 38 min por un objetivo verboso.
- Tarea por tarea con **TDD** (rojo con `verificar.sh … --rojo`, luego verde), **commit local por tarea** en español con el
  porqué y **sin atribución a IA**, y **nada de push, PR ni merge**.
- Revisión final: `ARQUITECTO_CADENA=minimax bash $S/claude-arquitecto.sh revisar <slug>`. Lo normal es **salida 5** (zona
  sensible: `deploy/`, `.github/workflows/`, `.env.example`): las compuertas mecánicas pasan y la aprobación la da otra casa.
- Verificación final con `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .` y `gitleaks` (los tres en 0).
- **Nunca** `git add -A`, `.` ni `stash`; `verificacion.txt` es de **solo anexar** y solo lo escribe `verificar.sh`.
- El hook de hookify bloquea `cd X && <lectura con ruta relativa>`: usa `env -C` o `git -C`.
- Nunca envuelvas `verificar.sh` en `timeout` ni lo abandones; sin Docker salvo `## Docker permitido` en el plan.
