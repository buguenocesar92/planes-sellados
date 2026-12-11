# POS-1: decisiones recibidas para ajustar plan-borrador.md antes de sellar

## De dev-a3 (caja/comun), 1-dic noche — quedan en el plan de caja (aún sin sellar)
1. `AutorizaCaja::puede(?Authenticatable $usuario, string $habilidad, ?string $cajaId = null)`; Caja pasa el cajaId en
   cada operación ligada a una caja. El POS implementa AutorizaCaja con la doble llave completa (habilidad + asignación).
2. Contrato `Hefesto\Modulos\Caja\Contratos\ActorDeCaja { actorId(): ?string }` (bindIf por omisión → `auth()->id()`).
   Caja toma el actor solo de ahí; null en operación con actor → falla cerrado. El POS enlaza el cajero activo del
   terminal. **No** fijar el usuario web a mano (descarta la decisión 6 del borrador).
3. Idempotencia: Caja prefija `caja.<op>:<clave>`; el ejecutor del POS prefija `pos.<op>:<clave>` y pasa la cruda a Caja.
4. `en_cierre` vive en el POS; se llama `Caja::cerrarSesion` al final, cuando cierra el cajero dentro del umbral o
   resuelve el supervisor.
5. FQCN: `Hefesto\Modulos\Caja\Contratos\RegistroDeCajas`.
6. `ip_hash`: BlindIndex de comun con contexto `"pos.ip"` (`v{n}:` + 64 hex), columna `string(80)`. **No** HMAC crudo
   (rotar la clave dejaría inservibles los hashes). Descarta la decisión 8 del borrador.

## De dev-f7 (spec), 1-dic noche — aceptó los 10 puntos (SHA de la spec pendiente)
1. Contrato con lista explícita de pendientes por carril; falla si una pendiente ya existe o si una transición queda sin dueño.
2. AbrirSesion sube a POS-1; POS-3 queda con movimientos y cierre.
3. A.2/A.3/A.5 a nivel de dominio en POS-1; las HTTP en POS-2/8/9. `users.tecnico` no existe: el usuario técnico va en POS-11.
4. Arranque del molde, no RefreshDatabase. FQCN `Caja\Contratos\CuentaCorriente`.
5. `Contratos\EscenarioDePrueba` en src; OperacionDeCaja suma clave, sesión, objeto, monto y operación autorizable.
6. TenantRole lo trae U2 (dependencia); mientras, `HabilidadesDeTenant` niega todo.
7. Solo vigencia de 1 h de la entrada al terminal; tope de 8 h de la sesión web en POS-9.
8. `ReglaDePosIncumplida` no final; `AutorizacionPropia extends ReglaDePosIncumplida`.
9. ~~HMAC crudo char(64)~~ → manda la decisión de dev-a3 (punto 6 de arriba): BlindIndex "pos.ip", string(80). Avisado a dev-f7.
10. `bodega_id` string nullable sin FK.

## Spec vigente: 41567600 (PR #177; antes 717c48cb) — ciclo POS-7↔POS-11 roto, pendientes de A.1 que tocan al usuario técnico apuntan a POS-7, D15 con 11 puntos
- Trae los 10 puntos, ip_hash BlindIndex "pos.ip" string(80), ActorDeCaja (cajero R-PIN), AutorizaCaja::puede(?string $cajaId).
- D15 en §14; PC-11 (TenantRole) pedido a U2.
- Usuario técnico `importado` se define en POS-7 (importador); POS-11 lo reutiliza (rompe el ciclo POS-7↔POS-11).
- Anotados sin bloquear POS-1: 4 pendientes sin detector automático; `soloTitular()` sin ejercitar hasta POS-3;
  nombres nuevos `OtorgarAutorizacion::para(autorizador:)` y `GestionarAsignaciones` (usar exactamente esos en el plan).

## Pendiente antes de sellar
- comun y caja en develop; contratos confirmados contra el código real.
- Crítica de Copilot (zona sensible: permisos, pagos, migraciones) con copilot-worker; anotarla en el plan.
- Sellar con `ARQ_CRITICA_PLAN=0` y el porqué escrito.

## Evidencia remota (coordinador, 2-dic; validado por tooling) — aplica a pos-reglas paso final 5 y a POS-1
Comando literal (verde/final), hasta que exista scripts/verificar-pr.sh:
(OBSOLETO, ver «Final remoto, comando nuevo» más abajo) verificar.sh <slug> <N|final> 'gh pr checks P -R buguenocesar92/REPO --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/REPO --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/REPO --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
- HEAD empujado; esperar a que aparezcan los checks tras el push. Rojo solo con checks terminados.
- PENDIENTE: al terminar el constructor de pos-reglas, poner este comando literal en el paso 5 del plan, re-sellar y
  restaurar base.txt a 35eedb03b4094911f30dcd975d60d7faf7ef8b30; cmp plan sellado vs repo antes de revisar.

## carga-segura siempre explícito (coordinador, 2-dic, aviso de seguridad)
Sin argumentos, con --help, -i o VAR=valor sueltos imprime el entorno con tokens. En pos-reglas-r2 y POS-1 todos los
comandos con la forma `~/bin/carga-segura <nombre> -- <comando>` (incluido composer install y los escáneres).
Revisado 2-dic: ningún archivo de .superpowers/minimax/pos-reglas tiene variables de token volcadas.

## Bloques interrumpidos (coordinador, 2-dic) — va literal en POS-1 y todo plan
«Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.»
Cortar un constructor solo sin verificar.sh vivo; antes de relanzar, todos los inicios con su fin; si no, r2 directo.

## Lanzar constructores con timeout de Bash de 1 h (coordinador, 2-dic)
Causa raíz de los inicios sin fin: el Bash del constructor headless corta a los 10 min mientras verificar.sh espera
cupo de carga-segura. Todo lanzamiento: `BASH_DEFAULT_TIMEOUT_MS=3600000 BASH_MAX_TIMEOUT_MS=3600000` antes del script.

## Revisar/confirmar siempre con Opus (coordinador, 2-dic)
Antes de cada revisar/confirmar: `CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus` (con ambos iguales la cadena
claude no cae a sonnet; proveedores.sh `_claude_modelos`). Más `ARQUITECTO_CADENA=gemini,claude` y
`GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high` mientras Codex/Copilot sigan sin cuota.

## De la confirmación Opus de pos-reglas (2-dic) — para POS-1
- La cadena de la bitácora no detecta que se borren las ÚLTIMAS filas: guardar el último hash (y la secuencia) aparte,
  p. ej. en una fila de ancla por tenant, y verificarlo en `primeraRota`/auditoría.
- Lecturas desde BD llegan como stdClass: la verificación de la cadena debe aceptar o convertir esas filas.

## Final remoto, comando nuevo (coordinador, 2-dic; solo planes nuevos)
`gh pr checks P -R buguenocesar92/REPO --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/REPO --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks P -R buguenocesar92/REPO --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"`
Planes ya sellados: al pedir el merge, confirmar que el log del final muestra la lista de checks y no una salida vacía.

Corrección (2-dic): dentro de verificar.sh '…' las comillas internas van DOBLES (".[].bucket" y "%s\n"), como arriba.

## Opus sin cuota semanal hasta 6-dic 13:00 (coordinador, 3-dic)
Revisan Codex, Gemini o Copilot (Hefesto), nunca sonnet como final. En zona sensible (POS = pagos), su APROBADO queda
PROVISIONAL hasta confirmar con Opus el 6-dic; Codex y Copilot no se confirman entre sí. Constructores sonnet/haiku
siguen. Comprobaciones inline de buckets con `command grep` o `bash -c`.

## Contrato con #210, ancla de bitácora (dev-24, 3-dic)
- dev-24: tabla `pos_bitacora_anclas` (tenant_id del tipo real de comun, único; secuencia unsignedBigInteger; hash char(64);
  actualizado_en) y `Seguridad\EscritorDeBitacora::anexar(tenantId, array $fila, callable $insertar): array`
  (transacción propia o la del ejecutor; insertOrIgnore + lockForUpdate del ancla; devuelve hash_anterior, hash y secuencia);
  `CadenaDeBitacora::verificarConAncla(iterable, ?array): ?RupturaDeBitacora` (solo stdClass exacto se convierte).
- POS-1: `pos_operaciones` con `secuencia` unsignedBigInteger, único (tenant_id, secuencia), más hash_anterior y hash
  char(64); el ejecutor escribe la bitácora SOLO vía `EscritorDeBitacora::anexar` dentro de su transacción. `secuencia`
  queda fuera del hash (CAMPOS no cambia); la verificación exige que sea contigua desde 1.
- Contrato final sellado por dev-24 (3-dic, rama feature/pos-bitacora-ancla sobre 7e7e74fb):
  `EscritorDeBitacora::anexar(string $tenantId, array $fila, callable $insertar): array` corre en la transacción del
  ejecutor (savepoint) y rechaza filas que ya traen hash, hash_anterior, secuencia o tenant distinto;
  `CadenaDeBitacora::verificarConAncla(iterable $filasOrdenadasPorSecuencia, mixed $ancla): ?RupturaDeBitacora` con los
  tipos fila_rota, secuencia, truncada, no_cuadra_con_ancla y ancla_invalida. tenant_id es string(64), como comun
  (0002_create_com_outbox_table.php:15). La migración 0001 es la del ancla: las de POS-1 parten en 0002.

## Dudas del plan POS-1 resueltas por el arquitecto (3-dic)
- AutorizacionPos evalúa al actor en curso SOLO mientras corre el ejecutor; fuera del ejecutor niega. Se pregunta a dev-a3
  si caja puede autorizar con ActorDeCaja (si acepta, se simplifica en POS-2).
- ActivarCajeroConPin: con PIN correcto el actor es el cajero activado; con PIN errado el actor es el usuario web dueño
  del terminal (el cajero no quedó probado).
- OtorgarAutorizacion EXIGE la sesión explícita: nada de tomar «la única sesión abierta» (selección implícita = riesgo de
  autorizar sobre la caja equivocada).
- Terminal en la bitácora: lo decide el dueño de la spec (dev-f7); queda fuera de POS-1.
- Cajero no otorga: quien pide puede ser cajero, el autorizador debe ser supervisor o más (lectura de §6 + A.3/A.5).
- Orden de bitácora por `secuencia`, no por id ULID.

## Spec decidida por el coordinador (3-dic)
1. El terminal va DENTRO del hash: POS-1 agrega `terminal_id` (string nullable) a `CadenaDeBitacora::CAMPOS`, antes de
   que exista cualquier dato. Es el único cambio permitido a CadenaDeBitacora en POS-1; sus tests existentes se ajustan
   solo en las filas de ejemplo (campo nuevo), y hay un test de que alterar terminal_id rompe la cadena.
2. Cajero solicita, supervisor o más autoriza, y el autorizador NO puede ser el mismo usuario que solicita (con test).
3. Bitácora ordenada por secuencia.
4. tenant_id en $guarded + TenantInmutable (como nucleo-comun-r2).
comun y caja entran a develop después de Actions y de la confirmación Opus (6-dic o después); POS-1 se sella entonces.
- Integración con #210 (dev-24, 3-dic): la tarea de POS-1 que suma terminal_id a CAMPOS debe agregar también
  `'terminal_id' => null` a anclaFila() (AnclaDeBitacoraTest.php) y concurrenciaFila() (AnclaDeBitacoraConcurrenciaTest.php)
  si #210 ya está en la base; son literales a propósito. EscritorDeBitacora y las tablas de prueba se derivan de CAMPOS.

## Sin autoautorización en POS-1 (coordinador, 3-dic; regla de César del 1-dic)
«El PIN del cajero activo nunca autoriza sus propias operaciones»; §14-D7 aprobada en false. En POS-1 el autorizador
SIEMPRE es distinto del solicitante, sin excepción: no existe `pos.autoautorizacion` (ni config, ni rama de código, ni
fila `operacion = 'autoautorizacion'`). Un test prueba que aunque alguien ponga `config(['pos.autoautorizacion' => true])`
el mismo usuario sigue recibiendo AutorizacionPropia.

## Firmas de nucleo-caja corregidas (dev-a3, 3-dic, antes de construir)
- `AutorizaCaja::puede(string $actorId, string $habilidad, ?string $cajaId = null): bool` (antes ?Authenticatable).
  Caja y `Gate::allows('caja.x', $cajaId)` evalúan al ActorDeCaja.
- `ActorDeCaja::causante(): ?Model` nuevo, con `(string) getKey() === actorId()`; si falta o no cuadra, Caja lanza
  `ActorDeCajaNoDisponible` (falla cerrado) y el causante va como causedBy. activity_log.causer_id es bigint: el actor
  del POS es el `User` (clave entera) del cajero activo, nunca un ULID de terminal o asignación.
- Arranque de caja: esquema raíz completo con REGEXP_REPLACE registrado en SQLite (nucleo-comun-r5).
- Con esto, POS-1 ya no necesita que AutorizacionPos tape a Caja::autorizar: el actor lo entrega el ActorDeCaja del POS.

## Regla de Pest (coordinador, 3-dic; planes nuevos)
Todo Pest de verificación lleva `--fail-on-incomplete` y `--fail-on-skipped` (salvo saltos declarados en el plan con
nombre de test y motivo). Antes de pedir merge: ningún bloque verde de verificacion.txt con «(0 assertions)».
- Coordinador Hefesto tras reinicio (3-dic): dev-8e [c95a5b] (ex dev-8a/dev-86).

## Pendiente al volver Actions (dev-8e, 3-dic)
1. Push con pre-push completo de feature/pos-reglas (e8cce9e1, #196) y feature/pos-reglas-endurecer (59bf69e0, PR a develop tras #196).
2. Final remoto contra esos HEAD (comando nuevo; log con la lista de checks, sin «(0 assertions)»).
3. Al pedir merge a dev-8e [c95a5b]: `git diff --name-only origin/develop...HEAD` sin .superpowers/ + el final remoto.

## Sellado sin atajo de crítica (dev-8e, 3-dic)
ARQ_CRITICA_PLAN=0 no se usa si la crítica objeta: objeción real → se corrige; falsa/marginal → se responde en el plan
con su porqué y se pide crítica a OTRA casa; sin convergencia → escalar a dev-8e con las objeciones textuales. POS-1 se
sella con una crítica CRITICA: OK (Codex u otra casa disponible).

## Jobs obligatorios del final remoto (dev-8e, 3-dic; hefesto-scaffold ci.yml)
Tras el literal genérico, exigir pass por nombre exacto:
`&& for j in "Pint + Pest" "Proyecto generado (mariadb, stan + test)" "Proyecto generado (postgres, stan + test)" "Secretos (gitleaks)" "Trivy (vulnerabilidades)" "Política de workflows"; do test "$(gh pr checks P -R buguenocesar92/hefesto-scaffold --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done`
«Pint + Pest» incluye PHPStan 8 y composer audit (ci.yml:153-181). Saltos aceptados por nombre: «Provenance y attestation
SBOM» y «Firma Cosign keyless» (solo corren en push a ramas protegidas, no en PR).

## Constructor de POS-1 (César vía dev-8e, 3-dic)
POS-1 es zona sensible (autorización de supervisor, PIN, R-PIN = auth): lo construyen sonnet u Opus con
`CONSTRUCTOR_MODELO=sonnet` y el lanzador claude-sub-construye.sh; NUNCA minimax-construye.sh. Si sonnet da límite
semanal, el carril espera.

## Commits del constructor (Brain vía dev-8e, 3-dic)
`git -c core.fsmonitor=false commit --only -- <rutas>`, SIN `-c core.hooksPath=/dev/null` (apaga el pre-commit =
--no-verify). Si un hook exige Docker o suite pesada: «## Hooks omitidos: <motivo>» y `SKIP=<id-del-hook>`, nunca /dev/null.
