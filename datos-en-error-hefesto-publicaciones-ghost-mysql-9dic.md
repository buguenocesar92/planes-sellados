# hefesto-publicaciones-ghost-mysql: el mensaje de error de la restauracion llevaba credenciales

Correccion del hallazgo MEDIUM del revisor automatico: los scripts de
restauracion metian en el **mensaje de error** el stderr crudo de la consulta a
la base (y, en un kit, la DSN con usuario y clave). Ese texto acaba en los
logs, en la salida de la CI y en el informe del respaldo, que son canales mas
accesibles que el propio `.env`.

## Que tenia

La puerta de "destino vacio" metia en el mensaje de error el stderr del cliente de base de datos (MySQL) recortado a 200 caracteres.

Antes:

```
((proc.stderr or "").strip()[:200] or "la consulta fallo")
```

## Que queda

El stderr se filtra y va al log de auditoria; al mensaje solo queda un codigo de motivo fijo (consulta-cuenta-tablas).

El helper unico del kit es `scripts/seguridad.py`:

- `host_sin_credenciales(destino)`: devuelve el host (con puerto) sin usuario
  ni clave. Acepta una DSN (`esquema://usuario:clave@host:puerto/base`), un
  `usuario:clave@host` o un nombre suelto.
- `redacta(texto, limite)`: filtra `://usuario:clave@` -> `://[REDACTED]@` y
  `password=`, `passwd=`, `pwd=`, `PGPASSWORD=`, `sslpassword=`,
  `db_password=` -> `[REDACTED]`, y recorta.
- `MOTIVO_*`: codigos de motivo fijo, sin datos del destino.

El stderr filtrado va a **logs/restore.log**. En el camino de error no se escribe informe: el stderr no llega ahi.

## Copia corregida (1)

| Copia | Rama | HEAD |
|---|---|---|
| `/home/cesar/Dev/personal/mvp/hefesto-publicaciones-ghost-mysql` | `feature/minimax-datos-error-9dic` | `08eb72d` |

Worktree de trabajo: `/home/cesar/ai-worktrees/datos-error-hefesto-publicaciones-ghost-mysql-9dic`. Sin push, PR ni merge.

## Ficheros y lineas tocados

- `scripts/restore.py`
  - lineas 15-22, 53-64.
- `tests/credenciales_error.bats (nuevo, 5 pruebas)`
- `tests/stubs/docker (1-4: nueva variable STUB_SQL_ERR)`
- `scripts/seguridad.py` (nuevo, 71 lineas): el helper unico del kit.

## Test que lo fija

`tests/credenciales_error.bats` (5 pruebas nuevas):

- el mensaje de error **no** contiene ni la clave ni el par `usuario:clave`
  (se busca la cadena completa, no solo el secreto);
- el mensaje **si** dice que fallo, donde y por que (codigo de motivo);
- el log de auditoria guarda el stderr **filtrado** y sin la credencial;
- el informe del respaldo no lleva la credencial;
- el helper devuelve el host sin usuario ni clave y filtra un texto libre con
  credenciales.

Estado: **rojo antes del arreglo** (3 de las 5 pruebas nuevas dan rojo con
el codigo viejo) y **verde despues**.

Suite completa del kit: **33/33**.

## Verificacion

| Escaner | Resultado |
|---|---|
| `red-team-fuzzer .` | 0 (0 alto, 0 medio) |
| `universal-pattern-detector --with-semgrep .` | 0 (0 alto, 0 medio; solo avisos BAJOS preexistentes) |
| `gitleaks` | 0 |


## Recuento final

Recuento sobre los 84 kits de `~/Dev/personal/mvp` (el barrido se hizo con un
analizador de arbol sintactico: cuenta los `raise`, `die` y `SystemExit` que
meteen un stderr, una DSN o una salida cruda en el texto).

| | Scripts | Sitios |
|---|---|---|
| Con el patron, **corregidos** en este encargo | 13 | 36 |
| Con el patron, **saltados** (carril vivo) | 15 | 36 |
| Con el patron, **documentados sin corregir** | 1 | 1 |
| **Total con el patron** | **29** | **73** |

- Corregidos: 12 repos, 13 scripts. Quedan **0** fugas de credencial: los 3
  sitios que el barrido sigue viendo son el **numero de tablas** en el
  mensaje (un entero, no una credencial).
- Saltados por carril vivo (11 repos, todos de la lista de carriles):
  `hefesto-archivo-paperless-supabase`, `hefesto-base-datos-baserow`,
  `hefesto-biblioteca-linkding-supabase`,
  `hefesto-documentos-nextcloud-supabase`, `hefesto-enlaces-shlink-supabase`,
  `hefesto-eventos-pretix-supabase`, `hefesto-firmas-docuseal-supabase`,
  `hefesto-metricas-umami-supabase`, `hefesto-notas-memos-supabase`,
  `hefesto-secretos-infisical` y `hefesto-tareas-vikunja-supabase`. Los toca
  su carril.
- Documentado sin corregir: `hefesto-bundle/scripts/lib/aplicar.py`: mete la
  primera linea del stderr de `wp-cli` en el mensaje. No lleva DSN ni clave
  (wp-cli corre dentro del contenedor) y el bundle no es un kit del traspaso:
  tiene nueve carriles vivos. Queda anotado, no tocado.
