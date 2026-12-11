# Cola de constructores (sesión dev-64, plataforma unificada) — 1-dic-2026

Regla de dev-8a (20:35): UN trabajo pesado por sesión a la vez; ninguno nuevo con carga 1 min > 40. Todo por
carga-segura, sin nice/ionice ni CARGA_*. Constructor: Claude headless con
`scratchpad/construir-claude.sh <worktree> <slug> <modelo> [extra]` (MiniMax sin saldo). Tras cada uno: grep de
docker/inspect/_PASSWORD/environ/CARGA_ en diff, log y verificacion.txt; luego `revisar`; PR de a uno.

| # | Carril | Worktree (~/ai-worktrees/) | Slug | Modelo | Estado |
|---|---|---|---|---|---|
| 1 | spaudit (solo Claude, datos de cliente) | spaudit-corregido-auditoria-anonimizar | auditoria-anonimizar | sonnet | corriendo |
| 2 | mora 0021 | hefesto-registro-mora-calendario | mora-calendario | opus | en cola |
| 3 | pu-contratos (MiniMax llegó a T6) | hefesto-pu-contratos | pu-contratos | sonnet | detenido, retomar |
| 4 | registro R1 0020 (MiniMax llegó a T2) | hefesto-registro-auditoria-rls | auditoria-rls | sonnet | detenido, retomar |
| 5 | shared rut-bitacora (MiniMax llegó a T2) | hefesto-laravel-shared-auditoria-rut-bitacora | auditoria-rut-bitacora | sonnet | detenido, retomar |
| 6 | panel-reader 0022 | hefesto-registro-panel-reader | panel-reader | sonnet | en cola |
| 7 | shared borrado de rutas | hefesto-laravel-shared-auditoria-borrado-rutas | auditoria-borrado-rutas | sonnet | en cola |
| 8 | probanza anonimizar (solo Claude) | hefesto-probanza-auditoria-anonimizar | auditoria-anonimizar | sonnet | en cola |
| 9 | arcop diálogos/contraste/texto legal | arcop-open-gen-auditor-sistema-completo-auditoria-modales-contraste | auditoria-modales-contraste | sonnet | en cola |
| 10 | recordatorios-mvp telegram | recordatorios-mvp-auditoria-telegram | auditoria-telegram | sonnet | detenido, retomar |
| 11 | cumplimiento triggers-caja (levantar motores antes) | cumplimiento-abierto-auditoria-triggers-caja | auditoria-triggers-caja | sonnet | en cola |
| 12 | K1 invariantes (motores + base cumplimiento_k1) | cumplimiento-abierto-invariantes-probanza | invariantes-probanza | sonnet | en cola |
| 13 | K2 salida consentida | cumplimiento-abierto-salida-consentida | salida-consentida | opus | en cola |
| 14 | scaffold S1/S3 (comprobar stack hefesto-scaffold-app-* antes) | hefesto-scaffold-auditoria-frontera-rls | auditoria-frontera-rls | sonnet | en cola |
| 15 | registro-tls | hefesto-registro-tls | registro-tls | sonnet | en cola |
| 16 | signudoc: re-verificar (apartar verificacion.txt como evidencia) | hefesto-signudoc-auditoria-puente | auditoria-puente | — | en cola |
| 17 | calify composer Filament 5.12.3 + release | calify-fit-api-filament-5123 | — | — | en cola |

| 18 | recordatorios-mvp sin identidad muni (muni-ui, municipalidadgraneros.cl) | recordatorios-mvp-sin-identidad-muni | sin-identidad-muni | MiniMax | SELLADO (no sensible): plan histórico + candado ampliado; Graneros en comunas.csv se queda |
| 19 | arcop retirar copia PHP (César decidió retirar; NOTICE de procedencia; v1.0.0) | arcop-sistema-completo-retirar-php | retirar-copia-php | MiniMax | escrito, sin sellar: falta confirmar nombre del titular; va después de modales-contraste |
| 20 | shared procedencia de documentos (dev-8a/dev-2c) | hefesto-laravel-shared-acreditacion-procedencia | acreditacion-procedencia | MiniMax | Copilot OBJECIONES en corrección; va después de borrado-rutas (rebase + re-sellar) |

Notas:
- spaudit: su `probar_anonimato.py` guarda los términos del cliente en base64 (reversible), el mismo defecto que la
  crítica Opus halló en probanza. Antes de revisar/publicar: carril correctivo (solo Claude, crítica Opus) que pase a
  huellas HMAC-SHA256 con sal fija, sin términos en claro ni reversibles. El commit aplastado no puede llevar el base64.
- Críticas Opus 1-dic (scaffold, shared borrado, probanza): las tres CAMBIOS; en corrección por sus planificadores.
- MiniMax cuenta principal: `MINIMAX_CUENTAS_DIR=/var/empty bash $S/minimax-construye.sh <slug> > log 2>&1`. Escalonar:
  un 429 enfría la cuenta 30 min para todas las sesiones.
- MiniMax (orden vigente vía dev-8a): con «Token Plan usage limit reached» (2056) MiniMax NO está disponible y se construye con sonnet/haiku headless por carga-segura, uno a la vez; los 429 de ritmo puro esperan. dev-8a sondea cada 30 min. spaudit y probanza: solo Claude.
- Artifacts de Hefesto: viven en la cuenta ANTERIOR de claude.ai. «Mi Hefesto» sigue en local
  (`~/Dev/reports/personal/mi-hefesto-diseno-borrador-20261201/`) y se publica el 3-dic.
- Revisión (dev-8a, 1-dic noche, corregido): `export ARQUITECTO_CADENA=codex,gemini,claude` y
  `GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high` antes de `revisar`. agy solo revisa: la skill no
  tiene crítica de planes con Gemini (solo DeepSeek, sin saldo). Planes nuevos: sellar con `ARQ_CRITICA_PLAN=0` y el
  porqué escrito en el plan. EXCEPCIÓN: spaudit y probanza anonimizar, solo Claude (`ARQUITECTO_CADENA=claude`).
- Constructor (César vía dev-8a): en carriles SIN datos de clientes, primero `minimax-construye.sh <slug>` (el
  «sin saldo» suele ser un 429 de ritmo); si falla, `construir-claude.sh` con sonnet. spaudit y probanza: solo Claude.
- Crítica de zona sensible en planes sin datos de clientes: COPILOT (`COPILOT_CUENTA=buguenocesar92
  COPILOT_CONTEXT_DIR=$TMPDIR/ctx copilot-worker "…CRITICA: SIN_OBJECIONES|OBJECIONES"`, con plan.md y los archivos
  que cita copiados a ctx). spaudit y probanza: nunca Copilot. Las tres críticas Opus ya lanzadas se dejan terminar
  (el gasto ya está hecho); Copilot rige para los planes nuevos.
- ZONA SENSIBLE (auth, permisos, datos personales, pagos, infra, migraciones): no se sella sin crítica de un
  subagente Opus de solo lectura (`critica-opus.md` junto al plan), anotada en el plan. Lanzadas 1-dic noche para los
  planes 2, 6, 7, 8, 11-15 (sellados antes con DeepSeek sin saldo). Ninguno de esos se construye hasta tener su
  crítica aplicada y re-sellar. spaudit (1) ya construía cuando llegó la regla: si se re-sella, crítica Opus antes.
- Despliegue TLS (orden final con dev-3b y dev-cc): libpq ≥ 14 → CA y certificado (César en persona) → down/up de
  control con registro-tls SIN migraciones (REGISTRO_MIGRAR=0, test con stub) → release del portal con verify-full y
  app.tenant_uuid por conexión (dev-cc, test contra vistas viejas y nuevas) → 0020 → 0021 → 0022 → secreto del
  panel-reader → recrear portal. dev-3b avisa antes del corte; el tag del portal arriba lo resuelve dev-3b con dev-cc.
- Migraciones del registro: se aplican 0020 → 0021 → 0022 en ese orden estricto.
- spaudit: publicar como rama nueva con UN commit aplastado sobre main tras revisión con Claude; César aprobó.
- Archivado: hefesto-arcop-open-gen-auditor (su plan texto-legal queda sin efecto).
- Cumplimiento (triggers/K1/K2), críticas Opus aplicadas y commiteadas (49944ac, 7c48396, 9be2474), SIN sellar: se
  sellan DESDE EL CLON en ~/Dev/personal/_cajas/<slug> (el estado se indexa por ruta). Procedimiento del orquestador
  en cada plan (caja fija en ~/.local/share/cumplimiento-caja, candado ~/.local/share/cumplimiento-motores/motores.lock,
  bases cumplimiento_triggers/_k1/_k2, carga-segura envolviendo la caja entera). Pendiente antes de construir: qué
  monta la caja para la CLI del constructor (ver cómo lo hizo C1); C1 debe tomar el mismo candado.
- shared procedencia: sellado con Copilot aplicado; re-sellar tras rebasar sobre borrado-rutas construido.
- registro-tls: re-sellado con orden v3 (isla portal vacía: alta desde cero con verify-full, tenant por transacción).
