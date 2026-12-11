# Anexo del carril vault2fa-mvp-r3 (cierre, 11-dic-2026)

## Por qué este slug y no `vault2fa-mvp`

El slot `vault2fa-mvp` (restaurado el 10-dic) conservaba el plan r1 y su revisión, pero su
`verificacion.txt` quedó con un bloque en rojo: una corrida de verificación registró un comando
mal formado (el detector de olores con un argumento de más) que salió con código 2.
`verificacion.txt` es de solo anexar, así que ese par (tarea, comando) queda rojo para siempre y la
compuerta de entrega rechaza el slot. Ella misma lo dice: «rehaz con un slug r2 y evidencia desde
cero». Este slug es ese hermano: misma base (`ba08721`), misma verificación y desde cero. El slot
`vault2fa-mvp` queda con su historia (plan r1 y su revisión, en `anexo-plan-r1.md` y
`anexo-revision-1-r1.md`).

**Dos bloques de este slot hay que leerlos con contexto**: para las tareas 2 y 3, el primer intento
de registrar el rojo corrió el test contra el árbol ya corregido (el test pasó y el bloque quedó
como `rojo=1 exit=0`: no prueba nada). El rojo de verdad se registró después, contra el árbol de la
base (`ba08721`, con el test nuevo copiado encima) y está en los bloques que salen con
`rojo=1 exit=1`. Los rojos de la tarea 1 sí se registraron bien desde el principio.

## Qué se hizo

| Tarea | Qué | Commit |
|---|---|---|
| 1 | La puerta de destino TLS juzga todos los servicios que declaran destino, rechaza los valores interpolados y exige que las dos listas sean iguales | `d1556de` |
| 1 (fix) | El chequeo de valor interpolado pasa por `grep`: el patrón de shell con un `$` entre comillas simples lo marca shellcheck (SC2016) en nivel style, y el lint de la CI corre en ese nivel | `637d8ba` |
| 2 | El token admin del despliegue no viaja en el argv de `docker run`: llega por un archivo de entorno de 0600 | `0bf9ebe` |
| 3 | El contrato publicado (`api/openapi.json` y `API.md`) declara `/v1/privacidad` | `b559971` |
| 1 y 2 (ronda 2) | La puerta lee el entorno en los dos formatos de Compose (mapa y lista) y el archivo del token se borra aunque el paso falle | `d9360a7` |
| 1 (ronda 3) | La puerta lee también la lista con el valor entre comillas (`- "CLAVE=valor"`) | `4ed85d9` |

**Ronda 1 de la revisión (Codex, CAMBIOS) y qué se hizo con sus tres objetiones:**

1. *La verificación final no coincidía con el plan* (el plan pide `--base ba08721` y se había
   corrido `--todo .`): se volvió a registrar la cadena con el comando literal del plan
   (`verificacion.txt`, bloque `tarea=final`), y el alcance real del diff se deja además en dos
   bloques aparte (el detector sobre todo el repo y `semgrep` directo sobre los archivos del diff).
2. *La puerta solo leía el entorno en formato de mapa* (`CLAVE: valor`): Compose admite también
   `- CLAVE=valor`, y un destino declarado así no lo juzgaba la puerta. Ahora se leen las dos
   formas, con un caso bats nuevo (`un destino declarado en formato de lista tampoco se escapa de
   la puerta`).
3. *Si `docker run` fallaba, el archivo con el token se quedaba en el runner* (`set -e` cortaba el
   paso antes del `rm -f`): ahora hay un `trap` de salida que lo borra, y un test lo comprueba
   ejecutando el paso con un `docker` que falla.

**Ronda 2 de la revisión (Codex, CAMBIOS) y qué se hizo con sus dos objeciones:**

1. *El detector de olores corría con `--base ba08721` y reportaba `0 archivos analizados`*: el
   detector solo parsea `.php`, `.ts`, `.js`, `.jsx`, `.tsx`, `.py`, `.go` y `.rs`, y excluye
   `tests/`. El diff de este carril es de shell, bats, yaml, json y md (más dos tests): **su
   alcance en modo diff es 0 por construcción**, no por un fallo de la corrida. El plan deja
   escrito por qué y la cadena final corre el detector contra la base original del carril
   (`31a49d6`), que sí trae el código Python del API; el diff de este carril lo cubren el fuzzer
   («Alcance: diff contra ba08721 · 8 archivos analizados») y `semgrep` directo sobre los archivos
   del diff.
2. *La puerta no reconocía `- "PGHOST=destino.example.com"`* (lista con el valor entre comillas):
   ahora se leen las dos formas de lista, con y sin comillas, y hay un caso bats propio
   (`un destino declarado en forma de lista con comillas tampoco se escapa de la puerta`), con su
   rojo contra el commit anterior (`d9360a7`).

**Rama**: los cuatro primeros commits están en `feature/minimax-vault2fa-mvp`; los de las rondas 2 y
3 (`d9360a7` y `4ed85d9`) están en `feature/minimax-vault2fa-mvp-r3` porque la rama del carril está
puesta en otro worktree (`/home/cesar/Dev/ai-worktrees/tlsfix-vault2fa`, con trabajo viejo staged de
otra sesión) y git no deja actualizar una rama que otro worktree tiene puesta. Quien cierre el
carril tiene que integrar esa rama.

## La auditoría que dio origen a las tres tareas

Auditoría del diff del carril (`31a49d6..ba08721`, 44 archivos): siete hallazgos.

| # | Hallazgo | Destino |
|---|---|---|
| 1 | La puerta leía la primera coincidencia de `PGHOST` en todo el compose: un servicio declarado antes tapaba el destino del API y el stack arrancaba con un destino remoto sin verificar (reproducido) | **Tarea 1** |
| 2 | La lista que juzga la puerta era la literal y la que recibía el contenedor, interpolada: no podían dejar de divergir (la comprobación era textual) | **Tarea 1** |
| 3 | `/v1/privacidad` no estaba en `api/openapi.json` ni en `API.md`: un cliente generado desde el contrato recibía 404 | **Tarea 3** |
| 4 | El token admin del despliegue viajaba en el argv de `docker run` | **Tarea 2** |
| 5 | La CA del destino no está montada en el contenedor (`/certs/ca.crt` sin volumen) | Fuera de alcance: consecuencia del 6 |
| 6 | La puerta juzga variables que ningún componente consume (no hay PostgreSQL: el destino real es el montaje FUSE local) | Fuera de alcance: rediseñar el guard canónico es otro carril |
| 7 | La verificación visual no está en la CI (meter un navegador en el runner es otro carril, y la CI es zona sensible) | Fuera de alcance |

## Verificación

La cadena final (suite real, bats, shellcheck, secretos, gitleaks, los dos escáneres y el árbol
limpio) está registrada en `verificacion.txt` con su código de salida real. Los dos escáneres
miran el diff contra la base del carril: `red-team-fuzzer` sobre los 8 archivos del diff y
`universal-pattern-detector --todo` sobre el repo, más `semgrep` directo sobre los archivos del diff
(el detector de olores no parsea `.sh`, `.bats`, `.yml`, `.json` ni `.md`, así que en modo diff
analizaría 0 archivos: un verde vacío).

## Estado del carril

- El código de la transformación del carril ya estaba fusionado en `develop` (`94c8540`) y con el CI
  en verde; este carril solo cierra lo que quedó.
- Nada de push, PR ni merge: los hace el arquitecto.
- El segundo factor sigue siendo el de Authelia, en el perímetro; no se reimplementa TOTP.
