# ferias-api-graneros — avisos-inscritos (API de campañas de aviso)

Rama `bugfix/claude-avisos-inscritos-20261110` · worktree `~/Dev/muni/.worktrees/api-avisos-inscritos-20261110`
· base `946d9ac9` · plan `.superpowers/minimax/avisos-inscritos/plan.md` (sellado, v3).

**Todo queda en local**: sin push, sin PR, sin merge y sin despliegue (el plan los deja fuera de alcance
sin autorización explícita).

## Estado de la aprobación

- **Codex (ronda 13)**: `revision-13.md`, VEREDICTO: APROBADO — salida 4, **APROBADO-PROVISIONAL**:
  el slug queda en la cola de `confirmar`.
- **Codex (ronda 19)**: `revision-19.md`, VEREDICTO: APROBADO — salida 4, **APROBADO-PROVISIONAL**.
- **Codex (ronda 20)**: `revision-20.md`, VEREDICTO: **CAMBIOS** — dos hallazgos sobre el estado del
  registro de envíos y sobre la exclusividad del canal del aviso.
- **Codex (ronda 21)**: `revision-21.md`, VEREDICTO: **CAMBIOS** — un hallazgo sobre el estado
  terminal «omitido»: contaba como activo y podía reabrirse como «enviado».
- **Codex (ronda 22, la de esta corrección)**: `revision-22.md`, VEREDICTO: **APROBADO** — salida 4,
  **APROBADO-PROVISIONAL**: «el hallazgo de la revisión 21 quedó corregido en `RegistroDeEnvios.php`,
  con cobertura real en `EnviarSmsTest.php` y `RegistroDeEnviosActivosTest.php`. No encontré
  incumplimientos del plan, problemas de seguridad ni cambios fuera de alcance».
- **`confirmar` no se pudo completar desde esta sesión (MiniMax)**: salida 6, «SIN ARQUITECTO: nadie en
  la cadena tiene cuota». En una sesión MiniMax la cadena de confirmación es la de menos MiniMax (que
  construyó) y menos Codex (que ya aprobó): quedan Gemini y Copilot. Gemini está vetado para los repos
  de `~/Dev/muni` (`sin-entidad`) y la cuenta `muni-graneros` no tiene Copilot (`cuota`). No es un
  enfriamiento que se cure esperando: cada intento lo reinicia.
- **Segunda opinión de otra casa** (`frontier-architect`, Claude nativo en modo plan, solo lectura):
  **VEREDICTO: APROBADO**. Revisó la tarea 7 completa, la corrección de la ronda 13, el ejecutor y el
  trabajo de cola; no encontró IDOR, SSRF, inyección, secretos ni datos personales.

> Para liberar la cola hace falta una sesión Claude: `bash
> ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh confirmar avisos-inscritos`.

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | Turnos de cita sin huecos: `siguienteTurno()` toma el primer hueco libre y `turnosEnConflicto()` ve los repetidos | `f052976`, `18eec57` |
| 2 | Piezas base: lectura para avisos (7 estados), sobreviviente, registro de envíos, SMS (validación chilena, driver `log`) | `3b33303`, `d9a4496` |
| 3 | Strategy (`Campana`/`PlanDeCampana`/`EjecutorDeCampanas`), campaña «recordar confirmación», HTTP, comando y auditoría | `740409d`, `43b697c`, `b0fccbb` |
| 4 | Campaña «duplicados» (agrupa solo por RUT, una confirmada sobrevive, el aviso va antes del borrado) | `0ea59f7`, `1206f8b` |
| 5 | Campaña «invitar a las rechazadas a reinscribirse» (máx. 2 invitaciones en 72 h, móvil chileno) | `9521253`, `bae952d` |
| 6 | Saneamiento de las cinco rutas fuera de alcance | `1e4449a` |
| 7 | La huella cubre el cupo lleno, el nombre de la feria y la URL del formulario | `e281714`, `da239c2` |
| 8 | Un aviso que no sale no cuenta como recordada ni deja su id | `744e8da` |
| 9 | El SMS simulado no se registra como enviado: la fila queda «omitido» | `b02f89f` |
| 10 | El aviso va por correo **o** por SMS, nunca por los dos | `1f637ee` |
| 11 | Un aviso omitido no cuenta como activo ni se reabre como «enviado» | `53596b4` |
| extra | Rutas, ids anidados en el comando, imports que PHP 8.5 rechaza, dobles de test, huella con el cupo | `c84afea`, `51135ad`, `cd9ea0d`, `04a8751` |
| corrección | `Apoyo::contextoDeAvisos()` sin usos, fuera de los seis archivos de la tarea 7 | `0ae4565` |

### Las correcciones de la última ronda (lo que pedían `revision-20.md` y `revision-21.md`)

**1. El SMS simulado se registraba como enviado.** `app/Jobs/EnviarSms.php` marcaba la fila como
enviada con cualquier resultado que no fuera `Fallido`, así que el driver de registro (`log`, que no
manda nada) dejaba el envío en «enviado». El registro de envíos afirma lo que pasó, y esa fila es la
que contesta «¿a esta persona ya se le avisó?». Ahora solo `ResultadoSms::Enviado` marca «enviado»;
el resultado simulado deja la fila en «omitido» (`EstadoEnvio::Omitido`), con el código
«sms_simulado» y sin `enviado_en`.

**2. El aviso iba por correo y por SMS a la vez.** Con dos correos previos, la campaña encendía el SMS
pero dejaba el correo en pie, y `aplicar()` mandaba los dos canales: una tercera insistencia por
correo, justo lo que el canal nuevo iba a evitar. Ahora, cuando el SMS queda elegido, el correo no se
manda; si no hay móvil válido, el aviso sigue yendo por correo. El conteo `candidatas_correo` cuenta
a los que van por correo: el que va por SMS es una candidata por SMS, y decirlo de las dos formas
hacía que el operador creyera que se avisaba a más gente de la que se avisaba.

**3. Un estado terminal que no era terminal.** «Omitido» significa que el aviso no salió, pero
`activos()` lo seguía contando entre los activos y `marcarEnviado()` podía convertirlo en «enviado»
— la misma mentira del punto 1, por el otro lado. Ahora `activos()` excluye las filas omitidas (como
ya excluía las fallidas y las descartadas) y `marcarEnviado()` no reabre un omitido.

**Consecuencia honesta de la tercera:** con el driver de registro, que no manda nada, el SMS simulado
no cuenta ni para la ventana de 24 h ni para los topes de las campañas. En producción, con un driver
de verdad, el SMS sale, la fila queda «enviado» y los topes cuentan como siempre. Por eso dos conteos
de los tests se ajustaron: en el recordatorio, 3 personas ya avisadas en vez de 4; en la invitación,
4 invitaciones en vez de 5.

### La corrección de la ronda anterior (lo que pedía `revision-18.md`)

En `app/Ferias/Campanas/RecordarConfirmacionCampana.php`, `recordadas` y `ids` se sumaban siempre,
aunque el registro o la cola del correo o del SMS hubieran fallado: el plan dice que «los fallos de
registro o cola no notifican ni cuentan éxitos» (Tarea 3), y el contador decía lo contrario. Ahora
`mandarCorreo()` y `mandarSms()` devuelven `true` solo después de encolar y despachar el aviso, y
`ejecutarRecordatorio()` suma `recordadas` y anota el id **solo si algún canal tuvo éxito**. El valor
de retorno de `ejecutarRecordatorio()` —el que decide si la campaña de duplicados borra el grupo— no
cambia: sigue exigiendo que no haya ningún error.

Dos regresiones en `tests/Feature/Ferias/Campanas/RecordarConfirmacionCampanaTest.php`: con el
registro caído, `recordadas` = 0 e `ids` = []; con la cola del SMS caída, `recordadas` = 3 (los tres
correos que sí salieron) e `ids` = los ids de esos tres. El rojo se comprobó antes del código
(`recordadas` 4 en vez de 3 y de 0).

### La corrección de la última ronda (lo que pedía `revision-12.md`)

El método `Apoyo::contextoDeAvisos()` se había añadido en la tarea 7 sin que nada lo usara, y la tarea 7
del plan se limita a seis archivos exactos (`Apoyo.php` no es uno de ellos). El commit `0ae4565` lo
quita con su documentación: `app/Ferias/Campanas/Apoyo.php` quedó **idéntico a `e281714`** (la versión
previa a la tarea 7), lo que comprueba un bloque de verificación. El nombre de la feria y la dirección
del formulario llegan al plan por otros caminos (`Apoyo::nombreFeria()` y `config(...)` en `planear()`),
así que nada se perdió.

### La tarea 7 en detalle

`PlanDeCampana` lleva ahora `$nombreFeria` y `$urlFormulario`; la huella los hashea en un contexto
asociativo (`campana`, `feriaId`, `excluir`, `acciones`, `cupoLleno`, `nombreFeria`, `urlFormulario`), y
`aplicar()` usa **solo** los valores del plan: `urlDeLaFeria()` desapareció y dentro de `aplicar()` no
queda ninguna lectura de `config(...)` ni de `Apoyo::nombreFeria()`. Si el nombre de la feria o la URL
cambian entre la simulación y la aplicación, la respuesta es `409 huella_distinta` y no se notifica nada.

## Verificación

Todo con `verificar.sh avisos-inscritos <tarea|final> '<comando>'`, con el código de salida real en
`verificacion.txt` (el índice está al principio del archivo).

| Qué | Resultado |
| --- | --- |
| Rojo de la corrección (`rg contextoDeAvisos`) | exit=1 (rojo=1) y después exit=0 |
| Tarea 7 (los dos archivos del plan) | 25 tests, 82 aserciones, exit=0 |
| Rojo mutado de la tarea 7 | con la huella sin nombre ni URL: 2 failed, 23 passed (exit=1, rojo=1) |
| Tarea 7 tras restaurar el producto | 25 passed, exit=0 |
| Alcance de la corrección | solo `Apoyo.php`, idéntico a `e281714`, exit=0 |
| Rojo de la tarea 8 (regresión de `revision-18.md`) | exit=1 (rojo=1): `recordadas` 4 en vez de 3 y de 0 |
| Tarea 8 (regresión de `revision-18.md`) | 10 passed, 73 aserciones, exit=0 |
| Suite de campañas | 51 passed, 282 aserciones, exit=0 |
| Pint + PHPStan 8 + `git diff --check` + tamaño (tarea 8) | exit=0; 6145 bytes (tope del plan: 20 KB) |
| Suite completa `./vendor/bin/pest` | 3366 passed, 20 skipped, exit=0 |
| `red-team-fuzzer --base 946d9ac… .` | 0 ALTO, 0 MEDIO, exit=0 |
| `universal-pattern-detector --with-semgrep --base 946d9ac… .` | 0 ALTO, 0 MEDIO, 107 BAJO, exit=0 |
| `red-team-fuzzer .` (todo el repo) | 0 ALTO, 4 MEDIO, exit=0 — los cuatro en archivos que la rama no toca |
| `universal-pattern-detector --with-semgrep .` (todo el repo) | 0 ALTO, 0 MEDIO, 174 BAJO, exit=0 |
| Compuerta de entrega (`comprobar-entrega.sh`) | sin motivos |
| Rojo de la tarea 9 (SMS simulado, `revision-20.md`) | exit=1 (rojo=1): la fila decía «enviado» en vez de «omitido» |
| Tarea 9 tras el cambio | 14 passed, 88 aserciones, exit=0 |
| Suite de campañas + SMS (tarea 9) | 58 passed, 320 aserciones, exit=0 |
| Rojo de la tarea 10 (correo **o** SMS, `revision-20.md`) | exit=1 (rojo=1): 3 filas de correo en vez de 2, `candidatas_correo` 3 en vez de 2 |
| Tarea 10 tras el cambio | 11 passed, 84 aserciones, exit=0 |
| Rojo de la tarea 11 (omitido terminal, `revision-21.md`) | exit=1 (rojo=1): la fila omitida contaba como activa (1 en vez de 0) y los conteos daban 4 y 5 |
| Tarea 11 tras el cambio | 61 passed, 337 aserciones, exit=0 |
| Suite de ferias (tarea 11) | 1244 passed, 14 skipped, exit=0 |
| Pint + PHPStan 8 + `git diff --check` + tamaño (tareas 9, 10 y 11) | exit=0; 5661, 4889 y 8011 bytes (tope del plan: 20 KB) |
| Suite completa `./vendor/bin/pest` (tras la tarea 11) | 3370 passed, 20 skipped, exit=0 |
| `red-team-fuzzer .` (tras la tarea 11) | 0 ALTO, 4 MEDIO, exit=0 |
| `universal-pattern-detector --with-semgrep .` (tras la tarea 11) | 0 ALTO, 0 MEDIO, 174 BAJO, exit=0 |

- Los 20 omitidos son los de despliegue: la imagen del stack no trae `bash`. Son los mismos que en las
  rondas anteriores.
- El rojo mutado es el que faltaba: el segundo arquitecto señaló que los dos tests nuevos de la tarea 7
  venían con el código en el mismo commit, sin un rojo que probara que detectan la falta de cobertura. Se
  comprueba mutando el producto (la huella sin `nombreFeria` ni `urlFormulario`): los dos tests nuevos
  fallan con 202 en vez de 409 y los otros 23 siguen verdes. El `trap` de restauración dejó el árbol
  limpio.
- Los 107 BAJO del detector de patrones son heurísticas (listas largas de parámetros, clases divinas);
  el patrón que decidió el plan es Strategy y ya está construido, así que no se reestructuró nada.
  Los 174 BAJO de la corrida sobre todo el repo incluyen los del archivo corregido en la tarea 8: los
  mismos heurísticos de estilo (listas largas de parámetros y clase larga), que no cambian la corrección.
- Los 4 MEDIO del `red-team-fuzzer` sobre todo el repo son los mismos de las rondas anteriores, en
  `app/Ferias/Firebase/VerificadorJwks.php` y en tres tests del emulador de Firestore: la URL del
  emulador y la del JWKS vienen de config o del entorno, no de la petición.
- La consecuencia de la tarea 11 se ve en los tests, no en la producción: con el driver `log` —el
  único que hay hoy, porque no hay proveedor de SMS— el SMS no sale de verdad, así que su fila queda
  «omitido» y no cuenta ni para la ventana de 24 h ni para los topes. Cuando haya un driver real, el
  SMS sale, la fila queda «enviado» y los topes cuentan como siempre. Mientras tanto, un operador que
  aplique la campaña de recordatorio muchas veces verá que la misma persona «recibida por SMS» no se
  frena: es porque no recibió nada.

## Lo que queda pendiente

- **La cola de provisionales**: el slug sigue esperando `confirmar` desde una sesión Claude.
- **El panel** (`POST /api/v1/ferias/{feriaId}/avisos/{campana}`) es otro slug, `vp-avisos-inscritos`, ya
  aprobado y también en local. Sin esta API desplegada, el panel responde con su texto de error.
- Sin push, PR, merge ni despliegue.
- `registrarRecordatorio()` sigue escribiendo el testigo y el plazo **antes** de enviar, así que una
  inscripción cuyo aviso falla queda con un enlace nuevo que nadie recibió. Ya venía así y el plan no
  lo pedía tocar, pero conviene revisarlo cuando el panel consuma estas campañas.
