VEREDICTO: CAMBIOS

# Crítica adversarial (Opus, solo lectura) — plan `salida-consentida` (K2)

Base comprobada: worktree en `99f4e45` (commit del plan sobre `184d6f5`). Verificado: `AsientoNuevo.php:16-22,125-141`,
migración de la bitácora (`conexionDeBitacora()`), `tests/Pest.php:8-9`, `tests/Soporte/RelojFijo.php`
(constructor con cadena), `Inquilino::de`/`->id`, `psr/clock` en `require`, `Dominios.php:12-14` (`.example`
reservado: `correo.example` y `receptor.example` pasan la guardia).

## Lo que está bien (sin hallazgo)

- SSRF desde el cliente: cerrado por construcción. La solicitud solo trae un código, el `Destino` sale de un
  catálogo validado entero al construirse, el código no puede ser numérico (no hay coerción de claves en PHP) y
  el test de higiene impide `new Destino` en la puerta. La validación de la URL rechaza IP literales (también las
  decimales y hex, porque el último rótulo es solo letras), punto final, mayúsculas, `@`, `\`, espacios, puerto,
  query y fragmento.
- Orden consentimiento → asiento de intención confirmado → envío fuera de transacción → asiento de resultado, con
  actualización optimista en la fase 3 y `EnCurso` sin reenviar: no hay doble envío con dos llamadas concurrentes
  con la misma clave (la fila bloqueada serializa).
- Los tests de D1 y D2 discriminan de verdad: `[revoca, otorga]` hace fallar un evaluador sin orden, `''`/RUT hace
  fallar uno que se salta la comparación, y lo ajeno no cubre.
- Datos personales: el titular inválido se asienta como `titular:no-valido`, la huella de idempotencia usa
  `'no_valido'` (nunca un hash de un RUT), no se lee el mensaje del transporte, y `ResultadoDeSalida` no tiene dónde
  llevar texto. Cubierto por `SinDatosPersonalesTest`.

## BLOQUEANTES

### B1 — Sala limpia «igual que C1» imposible desde este worktree
- Dónde: «Decisión de César» y «Reglas para el constructor» («No abrir ningún archivo fuera del worktree»).
- Qué falla: C1 construye dentro de `caja.sh`, y la caja rechaza este worktree (`caja.sh:29-30`: exige un repo bajo
  `~/Dev` con `.git` directorio). Sin caja, el constructor (con `bypassPermissions`) puede abrir
  `~/Dev/personal/mvp/hefesto-probanza`. La regla queda en manos de la buena fe, en el carril que porta ideas de ese
  repo privado.
- Corrección: construir en un clon con `.git` directorio bajo `~/Dev/caja-trabajo-salida-consentida`, dentro de la
  caja, y traer los commits con `git fetch`; o declarar explícitamente que no hay caja, correr `similitud.sh` contra
  probanza antes de revisar (como hace K1) y que César lo acepte.

### B2 — Base de pruebas compartida con C1 y roles globales
- Dónde: «Preparación» (base `cumplimiento_pruebas`, «los de C1») y todos los comandos de motor de las Tareas 3–5 y
  de la final.
- Qué falla: C1 (en construcción en el checkout principal) y `auditoria-triggers-caja` usan la misma base con
  `DatabaseMigrations` (migrate:fresh por caso). Las migraciones de C1 no traen `salidas_a_terceros`: cuando otro
  carril refresca, esta tabla desaparece a mitad de un caso. Además, la final corre `tests/Integracion` completo,
  que incluye `RolDeAplicacionTest`, y `cumpl_app` y compañía son roles globales del servidor. `carga-segura` admite
  4 trabajos a la vez.
- Escenario: `IdempotenciaTest` inserta en `salidas_a_terceros` mientras C1 corre `migrate:fresh` en la misma base
  → `relation does not exist`, rojo falso, `bloqueo.md` o un constructor que «corrige» `src/`.
- Corrección: base propia `CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_k2` (creada por el orquestador, como en K1) en
  todos los comandos de motor, y un candado común a los cuatro carriles para las corridas de motor
  (`flock ~/.cache/cumplimiento-motores.lock …`).

## MENORES

- M1 — SSRF en el transporte: el plan lo deja al anfitrión (punto 4), pero el contrato no lo exige. El docblock de
  `TransporteDeSalida` solo dice «lanza si no quedó confirmada». Lo que la puerta no puede hacer y la
  implementación HTTP **debe** hacer: no seguir redirecciones, resolver el DNS en el momento de conectar y fijar una
  IP validada como pública (contra el re-enlace de DNS y nombres tipo `127.0.0.1.nip.io`, que pasan la validación al
  cargar), y acotar tiempos y tamaño. Escribirlo en el docblock de la interfaz y exigirlo en `docs/salidas.md`. Que
  el test de higiene pida también las palabras `redirecciones` e `IP pública`. Sin eso, «cierra SSRF» en el mensaje
  de la Tarea 2 promete más de lo que entrega.
- M2 — CA-4 «cerrado en esta vía» es inexacto: `actor` llega libre a `enviar()` y solo lo valida
  `REFERENCIA_OPACA`, que admite `usuario:12345678-5`. El RUT de un funcionario puede quedar en un asiento
  inmutable. O se valida `actor` (`sistema:<código>` o `<prefijo>:<ULID>`) con un test que lo rechace, o se corrige
  el diagnóstico y se pasa `actor` a «Fuera de alcance».
- M3 — Tareas 4 y 5: la verificación dice «como la Tarea 3 con `EnvioTest.php`» y no trae los comandos literales.
  La compuerta indexa por tarea y comando exacto: escribir los cuatro comandos de cada tarea tal cual, como en la 3.
- M4 — El diagnóstico dice que el plan de K1 «no existe todavía»; ya existe (`baa7a71`). K1 trae como `todo` los
  casos R27–R33 que este plan cubre, y su escenario `salida.enviada` asienta `'texto' => 'sha256:…'`, justo la huella
  de la carga que este plan prohíbe. Coordinar: K1 apunta a `EvaluadorDeConsentimiento` y quita la huella del texto.
  Ver la crítica de K1.

## NOTAS

- N1 — La idempotencia no mira los valores (decisión consciente: sin huella de la carga). Reusar la clave con otro
  RUT o correo en las mismas categorías devuelve «enviada, repetida» sin enviar los valores nuevos. Documentarlo en
  `docs/salidas.md`; una HMAC con clave del operador lo resolvería más adelante.
- N2 — Hay un TOCTOU entre el veredicto (fase 1) y el envío (fase 2): una revocación en esa ventana no detiene el
  envío. Es inherente; el asiento de intención deja el veredicto con su secuencia. Dejarlo dicho.
- N3 — La puerta supone que la bitácora usa la misma conexión que `$base` (si no, el asiento no vuelve atrás con la
  fila). No hay nada que lo compruebe. Anotarlo para el cableado.
- N4 — `categorias` (p. ej. `salud`) junto al titular seudónimo es una inferencia sensible en una bitácora
  inmutable. Es necesario para rendir cuentas, pero conviene nombrarlo en `docs/salidas.md` (Ley 21.719).
- N5 — Archivos que comparte con otros: ninguno con K1 ni con `auditoria-triggers-caja`. `tests/Pest.php` y
  `CHANGELOG.md` sí los puede tocar C1 en el checkout principal (conflicto al integrar, no al construir).
- Reglas del flujo: 6 tareas, TDD con un rojo real en cada una (los «hasta la Tarea N» lo garantizan),
  `## Fuera de alcance`, `PLAN_LISTO`, sin `CARGA_*`: correcto.
