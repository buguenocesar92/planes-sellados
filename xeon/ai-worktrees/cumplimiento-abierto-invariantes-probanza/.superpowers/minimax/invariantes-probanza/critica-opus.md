VEREDICTO: CAMBIOS

# Crítica adversarial (Opus, solo lectura) — plan `invariantes-probanza` (K1)

Base comprobada: worktree en `baa7a71` (commit del plan sobre `184d6f5`). Verificado contra el código:
`AsientoNuevo.php:16,36-41,125-141`, `Eslabon.php:15`, `Asiento.php:29-41` (el canónico **no** incluye
`hash_anterior`), `TriggersDeBitacora.php:14-15`, `phpunit.xml` (`failOnRisky`, sin `failOnSkipped`),
`ConexionDePrueba.php:35,45` (`CUMPLIMIENTO_PRUEBAS_BASE`), Pest 4.7.8 `TestCall::todo(note:)` = `skip('__TODO__')`
y el resumen de Collision («30 todos»).

## Los sed de los rojos sí rompen la guarda (comprobado a mano)

- R03: el patrón casa literal con `AsientoNuevo.php:136` (en BRE `$`, `(`, `&` y `{` en medio son literales). Sin
  esa guarda, «nombre propio» y «nombre con espacio» pasan la lista blanca (0 dígitos) → el test falla. El caso del
  RUT sigue rechazado por la regla de dígitos (no prueba esta guarda, pero el filtro igual sale rojo).
- R06: reemplaza solo la línea 39 (`$objeto`; la 36 usa `$actor`). Los tres casos dejan de lanzar → rojo real.
- R05: deja `hash('sha256', $canonico)`. Como el canónico no lleva el anterior, las aserciones 3 y 4 fallan → rojo real.
- T3: `0,/…/s//continue;/` toca solo el `unprepared` de `instalar()`; sin triggers, el asiento «atrasado» entra → rojo.
- Y la guarda `git diff --quiet … && exit 0` hace que un sed que no cambia nada deje el `--rojo` **sin** probar
  (`verificar.sh:89-92` exige salida distinta de 0). Bien diseñado.

## BLOQUEANTES

### B1 — La sala limpia que el plan promete no se puede montar desde este worktree
- Dónde: cabecera «Sala limpia. Igual que C1: la construcción corre dentro de la caja de C0».
- Qué falla: `caja.sh:29-30` rechaza con salida 2 todo repo que no esté bajo `~/Dev` o cuyo `.git` no sea un
  directorio. Este worktree está en `~/ai-worktrees/…` y su `.git` es un archivo (el plan hermano
  `auditoria-triggers-caja` lo dice explícitamente). O el constructor no arranca, o (lo probable) se lanza fuera de
  la caja, y entonces nada le impide abrir `~/Dev/personal/mvp/hefesto-probanza`, justo el repo privado de origen
  que este carril porta «como ideas y tests, nunca como código» (decisión de César, Ley 17.336). Es el carril donde
  la sala limpia más importa.
- Corrección: el plan tiene que decir cómo se construye dentro de la caja de verdad, por ejemplo con un clon con
  `.git` directorio bajo `~/Dev/caja-trabajo-invariantes-probanza` (lanzar la caja ahí y traer los commits al
  worktree con `git fetch`), o declarar que no hay caja y que la comprobación de `similitud.sh` es la única
  garantía. En ese caso hay que decirlo y que César lo acepte.

## MENORES

- M1 — Tests que no fallan ante ninguna regresión de `src/` (verde vacío): R10 compara la cadena consigo misma
  usando el mismo `Eslabon::hash` que el helper. Ningún sed de una guarda lo pone en rojo, y el «solo la última lo
  delata» no prueba ninguna pieza (no hay `Ancla`). Pasarlo a dato (como R11) o dejarlo como `todo` de C2. R01, R02 y
  R04 son activos pero sin rojo demostrado, aunque las reglas dicen «su rojo se demuestra quitando la guarda»:
  agregar un sed para R01 (quitar el `ksort`/orden por bytes de `FormaCanonica.php:98-105`) y otro para R02 (aceptar
  `is_float` en `:33-38`), o cambiar la regla.
- M2 — Tarea 4, verificación `set -o pipefail; … | tee /dev/stderr | grep -q "30 todos"`: `grep -q` sale al primer
  acierto. Si Pest escribe la línea «Duration» después, `tee` recibe SIGPIPE y con `pipefail` el comando sale 141 →
  verde falso **negativo**, intermitente. Usar `out="$(vendor/bin/pest … --colors=never)"; printf '%s\n' "$out";
  grep -q '30 todos' <<<"$out"` (y de paso `! grep -q passed`, que es el criterio escrito).
- M3 — Roles globales: la base propia `cumplimiento_k1` aísla las tablas, pero la verificación final corre
  `tests/Integracion` completo, que incluye `RolDeAplicacionTest`, y `cumpl_app`/`cumpl_rol_previo`/`cumpl_otro_admin`
  son globales del servidor. Con C1, `auditoria-triggers-caja` y K2 corriendo la misma suite a la vez
  (`carga-segura` admite 4), `DROP ROLE` falla o un caso ve el rol de otro carril. Serializar las corridas de motor
  con un candado común (`flock ~/.cache/cumplimiento-motores.lock …`), el mismo en los cuatro carriles.
- M4 — Choques con K2 (`salida-consentida`), que ya existe aunque K2 diga lo contrario:
  - R27–R33 repiten como `todo` «para C4» los casos que K2 ya cubre activos contra `EvaluadorDeConsentimiento`
    (orden por secuencia, titular ausente o ajeno, finalidad). K2 pidió no duplicarlos. Apuntar las notas a K2.
  - La nota de R36 exige `Http::assertNothingSent()`. K2 lo reemplazó a propósito por el contrato
    `TransporteDeSalida` (sin `illuminate/http`, `FronteraTest`). Corregir la nota.
  - El escenario `enviado()` asienta `'texto' => 'sha256:…'` y R39 dice «solo la huella del texto». K2 decidió **no**
    guardar ninguna huella de la carga (un sha256 de un RUT se revierte por fuerza bruta). La fixture deja como norma
    algo que el carril de salida prohíbe por protección de datos. Quitar `texto` del escenario y reescribir R39 como
    «el asiento de salida no lleva texto, recibo ni huella de la carga».
  - K2 no modela `consentimiento.restringido` ni el alcance (D5). Dejar dicho en la nota de R32 que el veredicto con
    restricción sigue siendo de C4.

## NOTAS

- N1 — Choque de nombres entre carriles: ninguno. Helpers `regresion*` frente a `cons*`/`sal*` de K2. Clases
  `EscenariosDeConsentimiento` frente a `EscenarioDeSalida`. K1 no toca archivos de los otros dos carriles.
- N2 — Hallazgo del vencimiento (8 dígitos no caben en metadatos): bien registrado. K2 tiene `vence` en
  `HechoDeConsentimiento`, pero sin asentarlo, y queda el mismo problema para C4.
- N3 — Reglas del flujo: 4 tareas, `## Fuera de alcance`, `PLAN_LISTO`, `carga-segura` sin `CARGA_*`, `todo` solo
  en `tests/Unidad/` (compatible con `--fail-on-skipped` en Integración): correcto. La preparación usa
  `docker compose exec`, pero la hace el orquestador, no el constructor: está bien.
