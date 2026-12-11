# Seguimiento de correo-resto: aviso de datos modificados y guarda de fila en el reenvío (21-nov)

Slug `correo-resto-2`. Rama `feature/claude-correo-resto-2-20261121` en `/tmp/ai-worktrees/ferias-api-claude-correo-resto-2`, base `bbb14d1` (`origin/develop`).

## Qué cambió

**Tarea 1 — `app/Http/Controllers/Ferias/ModificarDatosController.php` (`avisar`).**
El aviso de datos corregidos se mandaba a la casilla anterior con un «no vacío» suelto. Una dirección guardada con una IP literal (`usuario@[192.0.2.1]`) o con bytes que no son UTF-8 recibía un correo que el transporte no puede armar. Ahora las dos condiciones usan el mismo predicado que el resto de los envíos del sistema, `NormalizadorInscripcion::elCorreoSePuedeEnviar(trim(...))`.

Diferencia deliberada: un anterior de solo espacios (`'  '`) hoy se encolaba; con el recorte deja de enviarse, igual que el vacío. No se pierde trazabilidad: la función no deja fila ni log por envío (solo `report($e)` si la cola falla) y la auditoría no cambia.

**Tarea 2 — `tests/Feature/Ferias/Panel/ReenvioDeVoucherTest.php`.**
El test «no asignada, sin correo o inexistente» miraba resultado y cola, pero no el registro de envíos: un rechazo que escribiera una fila bloqueada pasaba inadvertido. Ahora se afirma que no queda ninguna fila, en el dataset y en el caso IDOR (ni en la feria pedida ni en la otra).

No hay migraciones, ni cambios de ruta, permiso o entrada. Los destinarios siguen saliendo de lo guardado y de lo validado. Ley 21.719: un aviso menos a una dirección que no es un buzón de la persona; no se agrega registro de datos.

## Evidencia

Todo en `.superpowers/minimax/correo-resto-2/verificacion.txt` (índice arriba; 12 bloques, 10 verdes y 2 rojos intencionales de TDD).

- Tarea 1, rojo: 4 fallos (solo espacios, IPv4, IPv6, byte FF) — el caso «vacío» ya pasaba. Verde: 50 pruebas.
- Tarea 2: sin rojo natural (el código ya cumplía), así que la aserción se probó mutando el producto — una fila bloqueada antes del `return` de `SinCorreo` — y las 4 aserciones la detectaron (cuenta 4 en vez de 0). La mutación se borró con la herramienta de edición, nunca con `checkout`/`restore`: `grep -c MUTACION-TEMPORAL` = 0 y el diff del archivo contra `origin/develop` está vacío.
- Final: suite completa **4485 pasan / 60 omitidos / 0 fallos** (los omitidos son del emulador de Firestore, despliegue y `COMUNAS_CONTRATO`: entorno, no código), Pint `PASS 914 files`, PHPStan nivel 8 `[OK] No errors`, `red-team-fuzzer` 0 ALTO/0 MEDIO, `universal-pattern-detector --with-semgrep` 0 ALTO/0 MEDIO.

## Revisión

Codex, tres rondas: 1) faltaba evidencia registrada de tres comprobaciones; 2) el tipo de commit `test(...)` no está en la lista de `CLAUDE.md`/`AGENTS.md`, se enmendó a `chore(voucher):` con el árbol intacto; 3) **APROBADO**.

## Commits

- `35db734 fix(correo): el aviso de datos modificados no va a una casilla no enviable`
- `3703669 chore(voucher): el reenvío rechazado no deja fila en el registro`

Sin push ni merge: el plan pide commit local y no incluye publicación.
