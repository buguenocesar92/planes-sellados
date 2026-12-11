# hefesto-correo-mailu — cierre del kit del Grupo A (9-dic-2026)

**Slug:** `mailu-kit` · **HEAD:** `f63f537365f7e7310de77d8cb60e931eac0e1d29` · **Rama:** `feature/minimax-mailu-kit`
**Worktree:** `~/ai-worktrees/mailu-kit` (aislado; el checkout principal `~/Dev/personal/mvp/hefesto-correo-mailu` quedó intacto)
**Repo:** `Hefesto-spa/hefesto-correo-mailu` · **Software:** Mailu 2024.06.64 (8 servicios, 8 volúmenes)

> **Nada de push, PR ni merge**: este carril deja el trabajo local, como manda el método del Grupo A.

---

## 0. Aviso de datos personales (esto es correo de vecinos)

Este kit guarda **el correo, los adjuntos, las cuentas del panel y las claves de los vecinos** (Ley 21.719). Queda
comprobado y escrito en el código, no solo en la documentación:

- **El respaldo no queda en claro.** Los 7 volúmenes con datos (`mail data dkim certs mailqueue filter webmail`) se
  empaquetan **dentro de un contenedor** y se cifran **con `age`** (`<volumen>.tar.gz.age`). El texto en claro nunca
  toca el disco: el `tar` va por un pipe directo al cifrador. El `.env` sale como `env.vars` (solo nombres) y
  `env.age` (cifrado).
- **Sin receptor `age` el respaldo ABORTA con código 5** (no hay modo degradado a texto plano). Evidencia registrada
  en `verificacion.txt` (tarea 2, bloque rojo): el comando sale con `exit=5` y el motivo es *"No hay receptor age
  configurado (AGE_RECIPIENT o SOPS_AGE_RECIPIENT): el correo de los vecinos no puede quedar en claro en el
  respaldo"*. La puerta **bloquea**: código de salida distinto de cero, no un aviso.
- **Ningún token en el repo ni en los logs**: `gitleaks detect --source .` sobre los 18 commits → **0 filtraciones**;
  el `.env` está en `.gitignore` (y ahora también `backups/` y `*.age`); la clave privada `age` es un **insumo
  externo** (`AGE_IDENTITY_FILE`), nunca se genera ni se versiona; el token de Coolify vive en un fichero 0600 y
  **nunca en argv**; la auditoría `logs/restore.log` es append-only y registra **solo nombres, origen, destino y
  resultado** (probado: el valor de la clave de ensayo no aparece en el log).

## 1. Los cinco puntos y su evidencia

| Punto | Qué quedó | Evidencia |
|---|---|---|
| **1. Receta única** | `deploy/compose.yaml` (referencia el compose canónico con `include`, no lo copia: su `env_file: .env` y sus binds `./config/overrides/…` se resuelven desde la raíz del repo), `deploy/.env.example` (**índice** de las 52 variables, sin un solo valor), `deploy/README.md` (orden de instalación, qué se respalda y cada cuánto, aviso del puerto 25, red interna libre, qué queda manual). **Defecto corregido:** `.env.example:88` decía `WEBMAIL=webmail`; en Mailu `WEBMAIL` es el **tipo** de webmail, y con ese valor el bind apuntaba a `config/overrides/webmail`, que no existe → ahora `roundcube`. | `tests/receta.bats` (8 tests, verde): la receta incluye el compose canónico; **el render de `deploy/` es idéntico al del compose de la raíz, atado con `cmp`** (se quitan las claves de extensión `x-*`); el índice no declara valores; declara las 52 variables; el `WEBMAIL` corregido; la receta renderiza con el índice y con el `.env` de ejemplo. |
| **2. Contrato de respaldo probado** | `scripts/backup.py`, `scripts/check_backup.py`, `scripts/restore.py` + `scripts/respaldo_contrato.py` (copiado **byte a byte** del módulo común ya cerrado en los kits del Grupo A) + `scripts/kit_mailu.py` (lo que comparten). `manifest.json` con las cinco claves y `status=completed`; `check_backup` con códigos 0/1/2/4; `restore` que exige `--confirmar CONFIRMAR_RESTAURACION`, valida sha256 y **miembros del tar** (symlink, hard link, nodo de dispositivo y FIFO se rechazan), exige **destino vacío frente a la línea base de la IMAGEN** (`docker run --pull=never --network none`, no una lista fija), escribe con `O_EXCL\|O_NOFOLLOW` y deja `restore-report.json` + `logs/restore.log`. **Los dos scripts en bash se retiraron** (leían el `Mountpoint` del host, que es de root, y relanzaban el stack con `up -d`, que publica el 25): dos contratos distintos para lo mismo son una trampa. | `tests/backup_restore.bats`: 24 tests verdes (Docker simulado con `tests/stubs/docker`): manifiesto, nada en claro, sin receptor aborta con 5, `check_backup` rechaza artefacto alterado (2), `.env` en claro (4), tar en claro (4), `status` distinto de `completed` (2), falta el correo (2), `restore --dry-run` no escribe, sin `--confirmar` no restaura (3), con `--confirmar` restaura y deja informe y auditoría, destino ocupado → 5 auditado, destino solo con línea base → 0, imagen ausente → 5, tar con symlink → 2, el informe no se escribe a través de un symlink. Bloque rojo registrado: la puerta del receptor `age` sale con `exit=5`. |
| **3. Secretos** | Todo por variable de entorno o gestor. `deploy/.env.example` solo nombres; el `.env` real se genera a partir del `.env.example` de la raíz (que ya trae los valores por defecto **verificados** de Mailu) y vive en la raíz con 0600. `scripts/cifrar-env.sh` cifra el `.env` con `age` sin borrarlo. `backups/` y `*.age` añadidos al `.gitignore`. | `gitleaks detect --source . --no-banner --redact` → **0 filtraciones** (18 commits); tests de `.env.example` sin secretos y de cifrado/descifrado byte a byte. |
| **4. Entrada de catálogo** | `catalogo.yaml` (id, software, **licencia SPDX**: Mailu MIT y las de sus componentes — Dovecot GPL-2.0-or-later, Rspamd MIT, Roundcube GPL-3.0-or-later, Redis BSD-3-Clause —, receta, variables, documentación, despliegue, respaldo, secretos, datos personales, pendientes) + `VALIDACION.txt` + `docs/COOLIFY.md`. **Los huecos quedan documentados, no inventados**: el digest de las imágenes de Mailu **sigue sin resolverse** (VERSION.md §2). | `tests/receta.bats` (tests 7 y 8: el catálogo declara software/licencia/receta/respaldo con ensayo/despliegue y es YAML válido; `VALIDACION.txt` deja escrito `restored_rows=1`, el cifrado y el aborto). |
| **5. Estado de despliegue** | **Verificado: NO desplegado.** Consulta **de solo lectura** a la API v4 del panel el 2026-12-09: *0 aplicaciones, 0 bases de datos, 1 servicio (el supabase compartido, que no es de este kit)* → el kit **no está dado de alta** y no hay URL pública que registrar. Se añade `scripts/estado-coolify.sh` (token en fichero 0600, **nunca en argv**, URL parseada con `urllib.parse`, sin usuario/contraseña ni caracteres de control, `http` solo para loopback exacto, sin seguir redirecciones, y en modo SSH la URL **no se interpola** en el shell remoto). | Salida registrada en `verificacion.txt` (tarea 4): el comando termina con el código esperado **3** (*kit no dado de alta*). Consulta reproducible: `COOLIFY_SSH_HOST=contabo COOLIFY_URL=http://10.77.0.1:8000 bash scripts/estado-coolify.sh`. |

## 2. El ensayo real: qué fue REAL y qué fue SINTÉTICO

**Comando:** `/home/cesar/bin/carga-segura ensayo-hefesto-correo-mailu -- bash tests/ensayo-restauracion.sh`

```
seeded_rows=1
tables_after_drop=0
restored_rows=1
restored_files=7 (mail data dkim certs mailqueue filter webmail)
```

**REAL:**
- Docker de verdad y las **imágenes reales de Mailu 2024.06.64** (`ghcr.io/mailu/{front,admin,imap,smtp,antispam,webmail}`).
- Los **7 volúmenes de verdad** del compose, sembrados con un archivo testigo cada uno, respaldados **cifrados con
  `age`**, **destruidos** (`docker volume rm`) y **restaurados**: los 7 vuelven **byte a byte** (comparados con `cmp`).
- El **cifrado real**: el contenido sembrado no aparece en claro en ningún artefacto (`grep -R` sobre el respaldo).
- El **destino ocupado se rechaza con código 5** y el aborto queda auditado.
- La línea base de cada volumen **leída de la imagen** (`docker run --pull=never --network none`), no de una lista fija.

**SINTÉTICO (y declarado como tal en el ensayo, en `VALIDACION.txt` y en el catálogo):**
- **El esquema de la base del panel**: el stack de Mailu **no se levanta** (el ensayo nunca ejecuta `docker compose up`,
  que publicaría el puerto 25), así que `main.db` es un SQLite sintético con una tabla `testigo` y **1 fila**.
- **El producto no participa**: no se prueba el envío ni la recepción de correo, ni SPF/DKIM/DMARC/PTR.
- **Las redes** llevan su propio segmento (`tests/compose.ensayo.yaml`) porque los pools de direcciones por defecto de
  Docker están agotados en este host (*"all predefined address pools have been fully subnetted"*).

**Lo que el ensayo NO demuestra** (queda escrito en `VALIDACION.txt`): el envío/recepción real, el schema real del
panel de Mailu y el estado en Coolify (el kit no está dado de alta). Falta una instancia real: `docs/07-PRUEBAS-DE-ACEPTACION.md`.

## 3. Los tres escáneres (salida 0, registrados en `verificacion.txt`)

| Escáner | Resultado |
|---|---|
| `gitleaks detect --source . --no-banner --redact` | **exit 0** — 18 commits, 0 filtraciones |
| `red-team-fuzzer .` | **exit 0** — 0 ALTO, 0 MEDIO (35 archivos del diff) |
| `universal-pattern-detector --with-semgrep .` | **exit 0** — 0 ALTO, 0 MEDIO, 6 BAJO (los BAJO son `main` de 66 líneas en `backup.py` y el módulo común `respaldo_contrato.py`, que es copia byte a byte del contrato ya cerrado en los demás kits del Grupo A) |

Además: `bats tests/receta.bats tests/backup_restore.bats` → 32 tests verdes; la **compuerta de entrega**
(`comprobar-entrega.sh`) → **rc=0** (cada tarea con su verificación en verde, los escáneres corridos y nada sin
commitear).

## 4. Veredicto de `revisar`

```
ARQUITECTO_CADENA=minimax bash $S/claude-arquitecto.sh revisar mailu-kit
→ rc=5 · BLOQUEADO: zona sensible, MiniMax no puede aprobar:
  .env.example .github/workflows/ci.yml deploy/.env.example deploy/README.md
  deploy/compose.yaml tests/compose.ensayo.yaml
```

**Salida 5 = zona sensible**: las compuertas mecánicas pasan y **la aprobación la tiene que dar otra casa**
(`confirmar`), no MiniMax. Es el resultado normal de un kit que toca `deploy/`, `.env.example` y
`.github/workflows/`. No es un rechazo del trabajo.

**El plan se selló sin crítica** (`ARQ_CRITICA_PLAN=0`, con el porqué escrito en el plan): el 9-dic la cadena de
críticos no tenía a nadie disponible — `copilot` sin cuenta resoluble para esta ruta, `deepseek` con **HTTP 402 sin
saldo** y `opus` vetado en la sesión MiniMax.

## 5. Guard de TLS

**No se escribió ningún `tls_destino.sh`** (el canónico lo rehace otro carril). Mailu **no tiene servidor de base de
datos**: el panel usa **SQLite** dentro del volumen `data` y Redis es cache efímera. Por eso aquí **no aplica** el
contrato del guard de TLS de destino (`DB_DESTINO_SERVICIOS`, `PGHOST`, `PGSSLMODE`, `PGSSLROOTCERT`): declarar esas
variables literales en este compose sería declarar variables que el producto no usa. El TLS que este kit sí declara es
el **propio del servidor de correo**, en el compose canónico y en el `.env`: `TLS_FLAVOR` (`cert` / `letsencrypt` /
`notls`), `TLS_CERT_FILENAME`, `TLS_KEYPAIR_FILENAME` y `ENCRYPTION_KEY`.

**Las puertas que este kit sí tiene bloquean de verdad** (código de salida distinto de cero, no un aviso), y están
probadas:

| Puerta | Código | Probado en |
|---|---|---|
| Respaldo sin receptor `age` | **5** | bloque rojo registrado + `tests/backup_restore.bats` |
| Respaldo con `.env` o tar en claro | **4** | `check_backup.py` |
| Respaldo con artefacto alterado o `status != completed` | **2** | `check_backup.py` |
| Restauración sin `--confirmar` | **3** | `tests/backup_restore.bats` |
| Restauración con tar con symlink/dispositivo/FIFO | **2** | `tests/backup_restore.bats` |
| Restauración sobre destino ocupado | **5** (auditado) | `tests/backup_restore.bats` + **ensayo real** |
| Restauración con la imagen ausente en el host | **5** | `tests/backup_restore.bats` |

## 6. Qué queda pendiente

1. **Confirmación de la revisión por otra casa** (la salida 5 de `revisar`): `confirmar` con un arquitecto frontier.
2. **Alta en Coolify** (manual): recurso Compose, dominio con **PTR**, DNS, volumen, credenciales del propietario y el
   25 abierto en los dos sentidos. Hasta entonces el kit está *preparado, sin despliegue*.
3. **Fijar por digest las imágenes de Mailu** (VERSION.md §2): el digest de una etiqueta no lo devuelve la API de
   Docker Hub y ghcr no expone cabeceras de manifest. Redis **sí** va fijada por digest.
4. **Programar el respaldo diario** y cargar el receptor `age` (clave pública en el entorno del kit; la privada es
   un insumo externo).
5. **Instancia real**: `docs/07-PRUEBAS-DE-ACEPTACION.md` sigue con las pruebas de envío/recepción, TLS y
   reputación de IP **pendientes**; la restauración se ha probado contra el esquema sintético, no contra el real.
6. **No publicado**: este carril no hace push, PR ni merge.

## 7. Commits del carril (locales)

```
7af01b6 feat(deploy): deja la receta unica con su indice de variables
2f609bf feat(respaldo): contrato de respaldo en Python, cifrado y probado
333fd5e test(respaldo): ensayo real de respaldo y restauracion con Docker
004b88f feat(catalogo): entrada de catalogo y estado real de despliegue
f63f537 ci: anade el render de la receta y el analisis de los scripts nuevos
```

Mensajes en español, con el porqué, **sin atribución a IA**.
