# Symlinks y respaldo: el tar del volumen se crea sin enlaces (10-dic-2026)

## 1. Qué opción elegí y por qué

**Opción 1: `--dereference` al crear el tar, con rechazo de los enlaces que
apuntan fuera del volumen.** La regla canónica de la restauración **no se
relaja**.

El motivo es que la regla fuerte y la flexibilidad no tienen por qué estar en
el mismo lado:

- La **restauración** es la parte que puede ser atacada: un enlace simbólico
  en el archivo extraído escribe fuera del directorio de destino. Ahí la
  regla sigue estricta y sin excepciones: `validar_miembros_tar()` (módulo
  común) y `scripts/validar_tar.py` (kit Langfuse) **siguen rechazando**
  cualquier miembro que no sea fichero regular o directorio. **No se han
  tocado.**
- El **respaldo** es el lado controlado: el que escribe el archivo decide
  qué mete dentro. Si al empaquetar resuelve los enlaces, el archivo que sale
  **nunca lleva symlinks**, y el validador puede seguir siendo tan estricto
  como sea sin tocar los 30 repos.

La alternativa (admitir symlinks en la restauración, comprobando contención)
era peor: obligaba a que el extractor resolviera y comprobara cada enlace, y
dejaba abierta la puerta a que un enlace apuntara a un sitio *dentro* que
después se usara para escribir *fuera*. Con la opción 1, esa clase de
ataque no existe: el archivo extraído no contiene enlaces.

## 2. Qué estaba roto (con evidencia)

1. `scripts/backup-langfuse.sh` archivaba el volumen con
   `tar czf ... -C /source -T -`: los symlinks se guardaban **como symlinks**.
2. `scripts/check_backup.py` valida **todo** `.tar.gz` del respaldo con
   `scripts/validar_tar.py`, que solo admite miembros regulares → el
   respaldo del kit Langfuse era **rechazado entero**.
3. **El volumen real de ClickHouse sí tiene symlinks.** Medido levantando la
   imagen real (`clickhouse/clickhouse-server@sha256:8a790dd3…`) sobre un
   volumen limpio:
   ```
   /data/system/trace_log      -> ../../store/0c6/0c693b39-…
   /data/system/part_log       -> ../../store/6c0/6c0f9e57-…
   /data/system/asynchronous_metric_log -> ../../store/ea8/…
   /data/system/text_log       -> ../../store/348/…
   /data/system/metric_log     -> ../../store/5f4/…
   /metadata/system            -> ../store/9ab/9abd651c-…
   ```
   Son 6 symlinks, **relativos**, y todos apuntan **dentro** del volumen.

## 3. Qué se cambió (kit Langfuse)

Repositorio: `~/Dev/personal/mvp/hefesto-observabilidad-ia-langfuse`.
El trabajo de este contrato vive en la rama `feature/minimax-langfuse-kit`
(`scripts/ensayo_respaldo.sh`, `scripts/validar_tar.py` y `tests/` solo
existen ahí), así que se hizo en su worktree
`~/ai-worktrees/hefesto-observabilidad-ia-langfuse-kit`. El checkout de
`~/Dev/personal/mvp/…` está en `plan/langfuse-backup-var-postgres`, que es
otra línea de trabajo y **no** lleva el validador estricto.

**Commit `a1c6314`** — `fix(respaldo): el archivo del volumen se crea sin
enlaces simbolicos`

| Fichero | Qué hace |
| --- | --- |
| `scripts/archivar_volumen.sh` (nuevo) | Crea el archivo del volumen. Antes de empaquetar **rechaza** todo enlace que (a) apunte fuera del volumen, (b) no se pueda resolver (ciclo), (c) apunte a un destino inexistente, o (d) apunte a un directorio que lo contiene (el archivo crecería sin fin). Después empaqueta con `--dereference --hard-dereference` |
| `scripts/backup-langfuse.sh` | `archivar_volumen()` usa el script nuevo; monta el volumen **en la ruta que usa el servicio** (`/var/lib/clickhouse`, `/data`) para que un enlace absoluto se resuelva dentro; guarda la salida del contenedor en un registro para que el motivo del rechazo se lea en pantalla |
| `tests/symlinks_volumen.bats` (nuevo) | Los 7 casos del punto 5 |
| `docs/05-RESPALDOS-Y-RESTAURACION.md` | Sección nueva: "Los enlaces simbólicos del volumen" |

Dos detalles que la primera implementación no tenía y que los tests destaparon:

- **`--hard-dereference` es obligatorio.** Al resolver un enlace, el fichero
  destino aparece dos veces en el volumen (una como enlace y otra como
  fichero) y `tar` lo guardaba como **enlace duro**, que la validación
  también rechaza. Sin esa opción el archivo seguía siendo inválido.
- **Un symlink a un directorio que lo contiene hace crecer el archivo sin
  fin.** Medido: `tar --dereference` con `auto -> .` produjo **91 MB en 8
  segundos** antes de que lo cortara el temporizador. Por eso el caso (d) se
  rechaza antes de empaquetar.

## 4. La regla fuerte se queda donde protege

| Fichero | Estado |
| --- | --- |
| `scripts/validar_tar.py` (kit Langfuse) | **Sin cambios.** Sigue rechazando symlink, enlace duro, dispositivo, FIFO y nombres que se salen |
| `scripts/extraer_tar.py` (kit Langfuse) | **Sin cambios.** Sigue validando el archivo entero antes de escribir un byte |
| `scripts/respaldo_contrato.py::validar_miembros_tar()` (módulo común) | **Sin cambios.** Sigue rechazando todo miembro que no sea fichero regular o directorio |

El validador común **no se relaja**. Lo único que cambia es de dónde sale el
archivo: ahora sale sin enlaces.

> **Hallazgo colateral (no tocado, para que lo decida César):**
> `validar_miembros_tar()` del módulo común rechaza además cualquier nombre
> que contenga `/` (`or "/" in nombre`): solo admite archivos **planos**. Un
> tar de volumen, que es jerárquico (`store/0c6/…`), **nunca** pasaría ese
> validador. El kit Langfuse no usa ese módulo: usa `scripts/validar_tar.py`,
> que sí admite rutas anidadas. Los dos validadores no son equivalentes y el
> común no puede validar un tar de volumen.

## 5. Los casos del test, con su resultado

`tests/symlinks_volumen.bats` (nuevo). **Rojo registrado antes de
implementar**: los 7 casos fallaban, `bats` salió con **código 1** y el
archivador todavía no existía (`exit 127`, "Command not found").

| # | Caso | Rojo | Verde |
| --- | --- | --- | --- |
| 1 | Enlace **dentro** del volumen → el tar se crea y **no lleva symlinks**; el contenido del enlace va como fichero regular | 127 | **ok** (0) |
| 2 | El tar de un volumen con enlaces **pasa** `validar_tar.py` | 127 | **ok** (0) |
| 3 | Enlace **fuera** del volumen (ruta absoluta) → **rechazado**, código **3**, mensaje con el enlace y "fuera del volumen" | 127 | **ok** (3) |
| 4 | Enlace que se sale con ruta **relativa** (`../fuera.txt`) → rechazado | 127 | **ok** (3) |
| 5 | Enlace que **no se puede resolver** (ciclo) → rechazado | 127 | **ok** (3) |
| 6 | Enlace a un destino **inexistente** → rechazado | 127 | **ok** (3) |
| 7 | El script de respaldo **usa** el archivador (y no queda ningún `tar czf` a pelo) | falló | **ok** |

Suite completa del kit: **83 tests, `bats tests/` → código 0**.

## 6. El ensayo real

`scripts/ensayo_respaldo.sh` → **ENSAYO OK**, código de salida **0**:

```
[ensayo]   Negado con codigo 6 y la base destino sigue intacta.
[ensayo]   Filas restauradas: 3
[ensayo]   Negado con codigo 5 y auditado.
[ensayo] ENSAYO OK: respaldo cifrado y firmado, restauracion sobre base vacia con
[ensayo] las tres filas, y el destino ocupado rechazado con codigo 5.
```

## 7. Comprobación contra el volumen real de ClickHouse

Con el volumen real (los 6 symlinks de arriba), dentro del contenedor de
respaldo (`postgres@sha256:2d2b8998…`, el mismo que usa el kit):

```
$ bash /kit/archivar_volumen.sh /var/lib/clickhouse /backup/ch.tar.gz
rc=0   ->   12.6M
miembros: {'dir': 512, 'file': 5710}      <- 0 symlinks, 0 enlaces duros
$ python3 scripts/validar_tar.py /backup/ch.tar.gz
rc=0
```

Con un symlink que apuntaba **fuera** del volumen:

```
ERROR: el enlace simbolico /var/lib/clickhouse/enlace-fuera apunta fuera del volumen (/ajeno/secreto.txt).
       El respaldo se rechaza: no se empaqueta un enlace y no se copia contenido ajeno al volumen.
rc=3   ->   no se creó ningún archivo
```

**El precio de resolver los enlaces**: su contenido se copia una vez más (el
destino ya estaba en el volumen). En este volumen de prueba, 34.0 MB reales →
63.0 MB en el archivo (**×1.85**), porque el volumen es diminuto y lo
duplicado son las tablas del sistema. En un volumen real, `store/` domina y
lo duplicado es una fracción pequeña.

## 8. El criterio, generalizado al módulo común

**El módulo común `scripts/respaldo_contrato.py` NO tiene función de
creación de tar**: solo valida y extrae (`validar_miembros_tar()`,
`extraer_tar_seguro()`). Cada kit crea su propio archivo. Por eso el criterio
va **documentado** en el contrato común y **aplicado** en el kit Langfuse,
que es la implementación de referencia.

**`docs/CONTRATO-RESPALDO.md`** (documento normativo, una copia por kit):
regla **13** nueva en "Las reglas" y sección **7** nueva, "Los enlaces
simbólicos de un volumen", con la tabla de qué hace el creador y qué hace el
validador, y las cuatro reglas para quien cree el archivo de un volumen.

- **sha256 nuevo (byte a byte): `7ce52cca539fc251185fbb7e6949cce13eb1558270c9e960fd80668d784d86d3`**
  (el anterior era `bfb9f6783fda0308250e28185ac942436eb243e643d78fe99318c296c8831afa`, 25 copias)
- **24 copias** actualizadas al sha nuevo (22 commits locales, uno por kit,
  en la rama que ya tenía cada uno; en `hefesto-antispam-rspamd` y
  `hefesto-apps-internas-appsmith` el documento **no estaba versionado** y ha
  entrado con este commit).
- `hefesto-enlaces-shlink-supabase`: **saltado** (marcador de sesión ajeno y
  vivo: `quien=cesar@xeon-x99`).
- `hefesto-proyectos-openproject-postgresql-supabase` y
  `hefesto-reservas-odoo`: **no son repositorios git**; el fichero se copió
  actualizado, pero **no hay commit**.

Commits de la propagación (uno por kit, mismo mensaje):

```
2ea67d6 hefesto-academia-moodle-supabase        fa9ee4a hefesto-activos-snipeit-mariadb
94fdaf4 hefesto-agenda-easyappointments-mariadb f502e8b hefesto-analitica-metabase-supabase
4a8025c hefesto-antispam-rspamd                 4b59d47 hefesto-apps-internas-appsmith
a5de6f6 hefesto-archivo-paperless-supabase      f310512 hefesto-atencion-chatwoot-supabase
5c44aa4 hefesto-base-datos-baserow              f7d6de2 hefesto-biblioteca-linkding-supabase
57e7572 hefesto-boletines-listmonk-supabase     fb823d8 hefesto-boveda-vaultwarden-sqlite
23ff68f hefesto-correo-mailu                     628224f hefesto-diagramas-drawio
bfc423d hefesto-documentos-nextcloud-supabase   b330eeb hefesto-eventos-pretix-supabase
eb9e1d2 hefesto-ia-aplicada-dify                 3101a9c hefesto-ideas-fider-supabase
a1aa87a hefesto-metricas-umami-supabase         2ded20b hefesto-monitor-uptime-kuma
a769249 hefesto-respaldo-kopia                   89c7b34 hefesto-reuniones-rallly-supabase
```

Escáneres sobre la propagación, kit por kit: `red-team-fuzzer` **0 ALTO /
0 MEDIO** en los 25; `universal-pattern-detector --with-semgrep` **0 ALTO /
0 MEDIO** en los 25 (los "BAJO" que aparecen son de código preexistente de
esos repos —`scripts/check_backup.py`, `scripts/restore_files.py`—, no del
documento); `gitleaks` **sin fugas** en los 25. En los cinco kits que no
traen `.gitleaks.toml` se corrió con la configuración por defecto: sin
fugas también.

## 9. Kits que deben adoptar el criterio

**Con volumen real y symlinks (mismo defecto que Langfuse, pendiente):**

| Kit | Dónde | Nota |
| --- | --- | --- |
| `hefesto-observabilidad-signoz` | `scripts/backup-signoz.sh:166,179` | `tar -czf /backup/clickhouse-telemetria.tar.gz -C /src .` y lo mismo con el keeper: **volúmenes de ClickHouse**, con los mismos symlinks. Es el kit que tiene el módulo común, así que es el siguiente más urgente |
| `hefesto-ia-aplicada-dify` | `scripts/backup-dify.sh:215` | `tar czf "/backup/volumen-${vol}.tar.gz" -C /source .`: tar de volúmenes |
| `hefesto-antispam-rspamd` | `scripts/backup-rspamd.sh:283` | `tar -czf "$TMP/$NOMBRE.tar.gz" -C "$RUTA_BASE" "$NOMBRE"` |

**Con documento propio (variante del contrato):** la regla 13 y la sección 7
hay que **fusionarlas** con su sección propia (en ocho de ellos la sección 7
ya está ocupada por "la firma digital del manifiesto"), no se pueden copiar
byte a byte:
`hefesto-actas-hedgedoc-supabase`, `hefesto-finanzas-actual-budget`,
`hefesto-observabilidad-signoz`, `hefesto-secretos-privatebin-supabase`,
`hefesto-suscripciones-wallos-sqlite`, `hefesto-transferencias-gokapi-sqlite`,
`hefesto-utilidades-it-tools`, `hefesto-wiki-bookstack-mariadb` (documento
canónico + sección propia), y los de documento propio:
`hefesto-comunidad-discourse`, `hefesto-crm-dolibarr-mariadb`,
`hefesto-encuestas-limesurvey-mariadb`, `hefesto-firmas-docuseal-supabase`,
`hefesto-notas-memos-supabase`, `hefesto-publicaciones-ghost-mysql`,
`hefesto-radar-freshrss-supabase`, `hefesto-secretos-infisical`,
`hefesto-tareas-vikunja-supabase`, `hefesto-tiempo-kimai-mariadb`,
`hefesto-traducciones-libretranslate`, `hefesto-vigilancia-changedetection`,
`hefesto-enlaces-shlink-supabase` (pendiente por el marcador de sesión).

## 10. Pendientes y avisos

- **Nada de push, PR ni merge.** Todos los commits son locales. En los 22
  kits de la propagación, el commit quedó en la rama que ya tenía cada uno.
- **Quedó un volumen de Docker de prueba**: `chv-symlink-prueba` (vacío). El
  arnés deniega `docker volume rm`; se borra a mano con
  `docker volume rm chv-symlink-prueba`. El contenedor `chv-prueba` **sí** se
  borró.
- La rama `plan/langfuse-backup-var-postgres` del kit Langfuse (la del
  checkout principal) **también** archiva los volúmenes con un `tar` a pelo
  (`scripts/backup-langfuse.sh`, función `archivar_volumen`). No lleva
  validador estricto, así que el síntoma no aparece, pero el criterio
  debería adoptarse también ahí cuando se integre.
- La clave de firma **sigue fuera del repositorio**
  (`~/.config/hefesto/respaldo-firma-llave.pem`, 0600). No se ha commiteado,
  impreso ni copiado.
