# seguridad-graneros — sala-consistencia (10-nov-2026)

Rama `bugfix/claude-sala-consistencia` (worktree `/tmp/ai-worktrees/seguridad-sala-consistencia`, base
`8d410b63` = `origin/develop` al sellar el plan). **Aprobado** por Codex (`revision-2.md`, exit 0, ronda 2).
Rama local: el plan pide **sin push**, sin merge y sin despliegue.

## Qué hace

Seis arreglos de la sala de operaciones (`/consola/sala`), todos de la auditoría funcional del 2026-11-10:

1. **La reconciliación no borra lo que llegó en vivo.** Todo evento de Reverb que crea o cambia un incidente
   (`incidente/creado`, `incidente/asignado`, `incidente/estado`, `incidente/acusado`) sube la `generacion`: un
   `GET /consola/sala/estado` que estaba en el aire y vuelve con una foto anterior se descarta y se programa
   otra reconciliación. Un pánico recién creado ya no desaparece de la sala.
2. **El acuse de recibo se transmite y se limpia.** Evento nuevo `IncidenteAcusado`
   (`ShouldBroadcastNow` + `ShouldDispatchAfterCommit` + `ShouldRescue`, canal `central`, sólo `id` y
   `recibido_en`). `PatrulleroController::recibido()` escribe con un `UPDATE` condicional sobre `recibido_en`
   nulo: sólo el primer acuse avisa a la central. La sala aplica el sello y lo limpia en exactamente los casos
   que lo limpia el servidor (asignación a otra patrulla, desasignación, vuelta a «pendiente» y corrección de
   un pánico autoasignado).
3. **Asignar con el estado que vio el operador.** El POST lleva `turno_esperado` (el `turno_id` que la tarjeta
   mostraba; `null` = lo vio pendiente). El servidor lo compara con la fila **bloqueada** y responde 409
   `{"message": …, "motivo": "concurrencia"}` sin tocar nada; el cliente lo manda siempre y congela el valor
   al abrir el modal. Un cliente viejo (sin la clave) conserva el comportamiento de siempre.
4. **Sin botones imposibles.** Reasignar, Desasignar y el «Asignar» de «Cercanas» sólo se ofrecen en
   «asignado» y cuando la máquina de estados del servidor admite volver a «pendiente» (en «En sitio» y en
   «aceptado» desaparecen). El prefijo «Otra persona cambió este incidente antes que tú» se pone sólo cuando
   el 409 trae `motivo === 'concurrencia'`.
5. **«Cercanas» ofrece sólo lo despachable y el modal no cambia la elegida en silencio.**
   `OpcionesDeDespacho::esDespachable()` es la única fuente de la regla y el sala la recibe como
   `PatrullaDeSalaData::$despachable`. Si la patrulla elegida ya no está en la lista del servidor, el modal lo
   dice en texto (`role=status`) y deja «Asignar» deshabilitado, en vez de preseleccionar otra.
6. **El selector de un pánico con titular no ofrece a la titular** (su lista sólo sirve para sumar apoyo).

Además, en la primera revisión, Codex encontró una **carrera IDOR** en el acuse (la titularidad se comprobaba
antes de escribir, sin bloqueo): ahora se revalida con la fila bloqueada dentro de una transacción, la
escritura lleva la titularidad en la misma sentence y el aviso sale tras el commit; si el incidente ya no es
de quien acusa, no se escribe, no se avisa y el teléfono recibe un 409.

## Verificación

- `php -d memory_limit=1G ./vendor/bin/pest --parallel --processes=8` → **5281 pruebas, 0 fallos** (42 335
  aserciones, 857 s).
- `npm run test:js` → **248 archivos, 2746 pruebas, 0 fallos**.
- `npx tsc --noEmit` → sin errores. `./vendor/bin/pint --test` → pasó. `./vendor/bin/phpstan analyse
  --memory-limit=2G` → sin errores.
- `red-team-fuzzer .` → 0 alto, 0 medio. `universal-pattern-detector --with-semgrep .` → 0 alto, 0 medio,
  101 bajo (olores preexistentes de los archivos tocados; el plan evalúa que **no** amerita un patrón de
  diseño, así que no se refactorizó nada).
- E2E `e2e/tests/consola-sala-asignar-con-un-clic.spec.ts` → 3 casos en verde.
- `comprobar-entrega.sh` (la compuerta que contrasta la evidencia con el plan) → exit 0, sin motivos.

## Notas para quien siga

- **Un test inestable ajeno a la rama queda abierto**: `tests/Feature/EventosEnVivoDeUbicacionYTurnoTest.php`
  afirma que el payload del evento de ubicación no trae datos del reportante, pero busca el substring «Juana» y
  el payload **sí** lleva la `direccion` del lugar; `fake()->streetAddress()` en es_ES produce «Calle Juana…»
  una de cada 400 veces. La primera vuelta lo arregló fijando la dirección en el test (como ya hace
  `MapaOperativoTest`), y la revisión pidió devolver el archivo al estado base por estar fuera del alcance.
  Va en otro plan: una de cada 400 corridas de la suite puede fallar por eso.
- **«Aceptado» ya no se puede devolver a la cola desde la sala.** Es la regla literal del plan («reasignar y
  desasignar sólo en ‘asignado’»); el servidor lo seguiría admitiendo. Si hay que devolverlo, se decide con
  otro plan.
- La fixture de las E2E (`e2e/tests/patrullas-datos.ts`) lleva `assignRole("patrullero")` sólo en local, sin
  commitear: `origin/develop` ya trae esa línea y la rama lo hereda al integrar.
- Entorno: se levantaron `seguridad-graneros-app-mariadb` y `seguridad-graneros-app-redis` (estaban
  detenidos) para correr el E2E, y quedan arriba. Se quitó el enlace `public/storage`, que apuntaba a la ruta
  interna del contenedor (`/app/storage/app/public`) y bloqueaba la revisión por salir del repo.
