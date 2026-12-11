# Hallazgos de la auditoría (2026-10-27) que quedan fuera del alcance del plan

## 1. Tres rutas obsoletas en `/home/cesar/Dev/mani.yaml`

La auditoría del ecosistema (Tarea D) procesó 133 repos: 130 con datos y 3 con
`error: la ruta no existe`. Las tres son entradas del manifiesto, no fallos del auditor:

| Repo declarado | Entidad | Ruta del manifiesto | Existe en disco |
| --- | --- | --- | --- |
| `rescate-admin-muni` | muni | `/home/cesar/Dev/rescate-admin-muni` | no |
| `muni-kit-host` | munikit | `/home/cesar/Dev/muni-kit-host` | no |
| `sistema-universal` | kraftdo | `/home/cesar/Dev/sistema-universal` | no |

Búsqueda exhaustiva en `~/Dev` (maxdepth 4, por nombre y por patrón) no encuentra
ninguno de los tres. No es un problema de rutas relativas mal resueltas: las entradas
apuntan a la raíz de `~/Dev` y los repos no están en ninguna parte del árbol.

**Comportamiento observado:** el auditor avisa y sigue (`error: la ruta no existe: ...`),
la fila queda con `-` en todas las columnas y el proceso termina con `exit=0`. Es
justo el comportamiento que el plan exige para la tolerancia, y por eso no es un bug
del auditor.

**No se corrige en esta tarea.** El manifiesto está fuera del alcance del plan
("no se modifica ningún repo auditado" y el plan no menciona `mani.yaml`). Se reporta
para que César decida si actualiza el manifiesto o si esos repos se movieron a otra
máquina (los tres pertenecen a entidades distintas: municipal, joint venture y KraftDo).

## 2. La columna "Alto" queda en 0 sin semgrep

El reporte dice "Semgrep: no". La columna `Alto` solo la alimenta semgrep, y la
corrida completa se hizo sin `--con-semgrep` para no multiplicar el tiempo de la
auditoría. Los 8 hallazgos ALTO de `red-team-fuzzer` (ver `verificacion.txt`) NO son
de esta rama: están en `strix-guard/tests/*.bats`, que son fixtures deliberados
de otra sesión y ya existían en la base `051c30c`.

## 3. Cero hallazgos `conveniente = no` en la matriz

La matriz tiene 133 filas: **110 con `sí`**, **0 con `no`** y **23 con `-`** (20 repos
con 0 smells y los 3 con error de ruta). No es que el detector solo produzca
`conveniente = true`: verificado sobre `web-graneros` con el detector real, la muestra
de 50 items trae 49 `conveniente: true` y 1 `conveniente: false`. La columna refleja
el hallazgo MÁS URGENTE de cada repo (mayor severidad; a igualdad, el patrón más
numeroso), y en esos 110 repos con hallazgos el más urgente sí conviene. Los `false`
existen y se reportan en el detalle por repo y en la sección "Resumen de conveniencia".

## 4. Investigación posterior: qué pasó con cada uno (2026-10-27, subagente de búsqueda)

Los tres **sí existieron** en la raíz de `~/Dev` (la ruta que el manifiesto declara).
Hoy no están en disco. La reubicación de octubre (19-26 oct, cuando `~/Dev/muni/` y
`~/Dev/personal/`ypasaron a ser los contenedores) los dejó fuera y se borraron.
Rastro común: `/home/cesar/.respaldos-dev/incompleto-descartable/<repo>` (snapshot
manual del 26-ago). Ninguno aparece en los respaldos diarios (01-10 → 27-10).

| Repo | En disco | En GitHub | Veredicto |
| --- | --- | --- | --- |
| `rescate-admin-muni` | no (solo snapshot 287 MB) | **SÍ**: `muni-graneros/rescate-admin-muni` (privado, mismo SHA `47f90b6`) | **ruta mal puesta**: el código no se perdió |
| `muni-kit-host` | no (solo snapshot 15 MB) | no (404 con el token personal) | eliminado, sin copia fuera de esta máquina |
| `sistema-universal` | no (solo snapshot 4 MB) | no (404 con el token personal) | eliminado; era un placeholder del grupo KraftDo |

### `rescate-admin-muni` — el `path:` le falta el prefijo `muni/`

`mani.yaml:134-138` declara `path: rescate-admin-muni`. Las otras 25 entradas
municipales declaran `path: muni/<repo>`. El remoto
`muni-graneros/rescate-admin-muni` está VIVO y tiene **exactamente el mismo SHA**
(`47f90b6`) que la copia local: es el mismo repo. El error es solo el prefijo del
`path`.

**Recomendación**: `path: muni/rescate-admin-muni`. Con eso el auditor lo
auto-descubre por `~/Dev/muni` y deja de hacer falta la entrada del manifiesto. Si el
proyecto está retirado, borrar las líneas 134-138.

### `muni-kit-host` — decisión de César (entidad JV)

`mani.yaml:145-151`. Es la entidad `munikit` (joint venture con Gastón Leiva), no
municipal ni KraftDo. El remoto configurado (`git@github.com:buguenocesar92/muni-kit-host.git`)
da **404**: no existe bajo ningún dueño. El código de la rama `fix/mfa-fuerza-bruta`
**nunca se subió**; la única copia es el snapshot del 26-ago. Ya estaba vacío en
disco antes de desaparecer (un listado del 13-sep lo muestra como directorio vacío, y
el `bash_history` dice literal: "muni-kit-host/ (directorio local vacío, hay que
clonar desde GitHub para auditar)").

**Recomendación**: si se retoma, restaurar desde el snapshot y poner el `path:` real
(el auditor solo escanea `muni/` y `personal/`, así que la entrada debe quedar). Si no,
borrar las líneas 145-151.

### `sistema-universal` — placeholder de un esquema viejo

`mani.yaml:152-157`. La spec `personal/ecosistema-obsidian/docs/superpowers/specs/2026-09-07-mapa-mental-ecosistema-design.md:45-49`
dice que `mani.yaml` no enumera los repos de `~/Dev/kraftdo/` y "solo trae el
placeholder `sistema-universal`". El código real de KraftDo estaba en `~/Dev/kraftdo/`
(que ya no existe; sus equivalentes viven hoy en `~/Dev/personal/` con prefijo
`hefesto-*`). `sistema-universal` no tiene sucesor `hefesto-*`: es un generador Python
standalone.

**Recomendación**: borrar las líneas 152-157.

### Efecto de quitar las tres entradas

El auditor deja de imprimir `error: la ruta no existe: …` y la matriz queda en 130
repos sin errores. Ningún otro repo pierde cobertura: las tres entradas apuntaban a
rutas inexistentes y el auto-descubrimiento de `~/Dev/muni` y `~/Dev/personal/` no
depende del manifiesto.

**NO se editó `mani.yaml`**: el plan lo deja fuera de alcance, y en dos de los tres
casos la decisión (retirar o recuperar el proyecto, y en el caso del JV, si se toca
la entidad compartida) es de César.
