# seg-consulta-codigo-r4 — la emergencia sin JavaScript tampoco guarda el código en claro

Worktree `/home/cesar/ai-worktrees/seg-consulta-codigo`, rama `feature/consulta-por-codigo`, base = HEAD actual. Sin push. Zona sensible. Hallazgos de la segunda casa (Opus, `~/ai-worktrees/_logs/opus2-consulta-codigo-r3.md`).

## Diagnóstico

1. **El código queda en claro en la sesión.** `app/Http/Controllers/EmergenciaCiudadanaController.php:103`: la emergencia sin JavaScript (petición que no espera JSON) guarda `'codigo' => $codigo` en claro con `->with(...)`. Con `SESSION_ENCRYPT=false` (`.env.example:143`) queda en claro en la tabla `sessions`. Desde esta rama el código basta para abrir el aviso. Es el mismo hallazgo que se corrigió para la denuncia, en otro camino.
2. **La vista lee el código crudo.** `resources/views/denuncia/emergencia.blade.php:45-46` lee `session('codigo')` directo. Con el punto 1 corregido mostraría el texto cifrado.
3. **Falta el test de este camino.** No hay test de la emergencia sin JavaScript.
4. **Observación para el despliegue.** Los avisos creados el día del corte pero antes del despliegue no tienen código y no pueden canjearlo, porque `admite()` exige `created_at` anterior al corte. Fijar el corte al día **siguiente** de la publicación lo evita.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se reutiliza el cifrado y el descifrado que ya usa la denuncia.

## Tarea 1 — Cifrar y descifrar en la emergencia sin JavaScript

1. **Tests primero (rojo)**, en `tests/Feature/Publico/ComprobanteConCodigoTest.php`:
   - **(m1)** POST de emergencia sin `Accept: application/json` ni `X-Inertia`: lo guardado en la sesión **no** contiene el código en claro. Revisar `Session::all()` y, con el driver `database`, la fila de `sessions`.
   - **(m2)** Al seguir el redirect, `GET /denuncia/emergencia` muestra el código **legible**, su enlace `#c=` y el QR, y **nunca** el texto cifrado. El código mostrado es el que abre el aviso en `/consultar`.
   - **(m3)** Con un valor ilegible en la sesión, por ejemplo un cifrado con otra clave, la página muestra el comprobante **sin** código y responde 200, nunca 500.

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo-r4 1 --rojo '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/ComprobanteConCodigoTest.php'`
2. **Implementación:**
   - En el controlador, guardar con `Crypt::encryptString` igual que la denuncia.
   - En la acción que muestra la vista, descifrar con la **misma** lógica de `DenunciaRecibidaData::descifrar`: reutilizarla, no duplicarla.
   - Pasar a la vista solo el código ya descifrado, o `null`. La vista deja de leer `session('codigo')`.
3. **Despliegue:** en `docs/DESPLIEGUE.md`, junto a `CONSULTA_CANJE_CORTE`, una línea que pida fijar el corte al día **siguiente** de la publicación y diga por qué.

Verificación (verde): el mismo Pest sin `--rojo`, más `tests/Feature/Publico` y `tests/Feature/EmergenciaCiudadanaTest.php` (o el test de emergencia que exista), en un solo comando con `verificar.sh seg-consulta-codigo-r4 1 '…'`.

Commit: `fix(consulta): la emergencia sin JavaScript guarda el código cifrado y lo muestra legible`.

## Verificación final

- `verificar.sh seg-consulta-codigo-r4 final '<el Pest verde de la Tarea 1>'`
- `verificar.sh seg-consulta-codigo-r4 final '~/bin/carga-segura seg-concod-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-consulta-codigo-r4 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`.

## Fuera de alcance

`SESSION_ENCRYPT` global, el canje que anula el código previo (aceptado por el spec), push, PR y merge.

## Crítica del plan

Ronda acotada por hallazgo de revisión; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
