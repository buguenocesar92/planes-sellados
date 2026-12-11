# Traspaso de la sesión dev-f4 a dev-b4 (2026-11-24)

Sin secretos. Estado verificado con `git` y `gh` al escribir este documento. Ningún constructor mío está corriendo: los `claude -p` vivos en el Xeon (`seguridad-busqueda` y otro «CONSTRUCTOR…») son de otras sesiones.

## Flujo vigente (César, 24-nov ~12:30)

- Arquitecto: Claude Opus. Revisa Antigravity y confirma Claude.
- Constructor según la complejidad: opus para lo complejo o de seguridad, sonnet para lo medio y haiku para lo mecánico. **Fable sin cuota hasta el 29-nov 13:00 y claude-api sin crédito**: no lanzar con fable.
- En repos municipales, Gemini necesita `ARQ_GEMINI_MUNI=1`. Por defecto está vetado y DeepSeek también: `sellar` avisa rc=6.
- Lanzar al constructor desde el worktree: `ARQUITECTO_ESTRICTO=0 claude -p "$(cat prompt.txt)" --model <opus|sonnet|haiku> --permission-mode bypassPermissions < /dev/null`. Los prompts de ejemplo están en el scratchpad de la sesión y en este documento.
- Revisión: `ARQUITECTO_CADENA=gemini,copilot,codex,claude,claude-api COPILOT_ARQUITECTO_MODEL=auto bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh revisar <slug>`, desde el worktree.
- Bases de test aisladas: los nombres tienen que terminar en `_test` (`tests/bootstrap.php`).

## Cola, en orden (decisión de César)

1. Despliegue de #153 venta-puestos (en manos de dev-b4).
2. **1b grilla `topes_sector`**, que se construye mañana con **opus**.
3. Sesión persistente (venta-puestos).
4. Precio en puestos extra (venta-puestos).
5. `dashboard-tdz` (venta-puestos).
6. Destinatarios del reporte diario editables desde el panel (seguridad-graneros).

## venta-puestos (ferias)

Nota de push: el `origin` de los checkouts es https y el pre-push de strix revisaba toda la historia. Hay que empujar con el remoto SSH `graneros` (`git@github-graneros:muni-graneros/venta-puestos.git`), que ya está en la config compartida del repo. Traer `develop` con `git fetch graneros develop`.

### #152 permisos Superadmin

- **Rama:** `hotfix/claude-permisos-superadmin-20261124`, worktree `/tmp/ai-worktrees/vp-permisos-superadmin`, último commit `2be1f209`.
- **Estado:** MERGED a develop (`8e8aad2b`); la release #153 también está MERGED. CI: 11 pass y 1 skipping.
- **Qué hace:**
  - agregar o quitar extras, matriz, tarifas y sectores (también los sectores heredados), solo `devs`, en reglas y en UI;
  - `adminGuardarSectores` usa `editar_matriz`.
- **Al desplegar:**
  - las funciones salen en el mismo `workflow_dispatch` (DEPLOY_FUNCTIONS=true, las cuatro FUNCIONES_*_EXIGIR_MFA=true);
  - **verificar que `adminGuardarSectores` quedó con updateTime de hoy**, porque `deploy --only functions` se salta las funciones «sin cambios»; si no se actualizó, desplegarla sola con `--only functions:adminGuardarSectores`.
- **Informe:** `docs/informes/2026-11-24-cuentas-superadmin.md`, con 5 cuentas devs. «test 2» es la cuenta de prueba de César.
- **Revisión:** APROBADO por Claude Opus en la ronda 1.

### 1b grilla `topes_sector` (se construye mañana)

- **Rama:** `hotfix/claude-grilla-mapa-20261124`, worktree `/tmp/ai-worktrees/vp-grilla-mapa`, base `8e8aad2b` (develop con #152). Árbol limpio, sin commits.
- **Plan sellado:** `/tmp/ai-worktrees/vp-grilla-mapa/.superpowers/minimax/grilla-mapa/plan.md` (estado: `~/.local/state/minimax-arquitecto/vp-grilla-mapa-*/grilla-mapa/`).
- **Diseño (César):**
  - mapa plano `topes_sector` en la feria;
  - la **clave es el nombre EXACTO del sector**, en UTF-8 y tal como el cliente lo pone en `puesto.sector`;
  - el valor es `{total, prefijo}`, donde el prefijo es byte a byte el del id;
  - la regla no transforma texto: `topes != null && d.sector in topes && 1 <= d.numero <= topes[d.sector].total && puestoId == topes[d.sector].prefijo + '_' + string(d.numero)`.
- **Quién mantiene el mapa:**
  - un trigger `onDocumentWritten(ferias/{id})`, que cubre todos los caminos;
  - la callable `adminRecalcularGrillaSectores` (solo devs);
  - el script `backfillGrillaSectores.mjs --dry-run`.
- **Tests:** paridad con el generador REAL de ids del cliente, con 22 nombres reales con tilde, Ñ o espacios; presupuesto de reglas con 11 sectores (el último cuesta lo mismo que el primero, sin bajar pisos); regresión de venta, liberación y anulación.
- **Datos de producción** (solo lectura): 50 nombres de sector, 22 con caracteres especiales. En la feria activa (`wtRy7JllD8EOFrES4tRX`, 5 sectores, sin `ventaServidor`), 719 de 719 puestos cumplen `id == slug(sector)_numero`. Hay nombres que comparten slug («INTERIOR PLAZA » e «Interior Plaza »).
- **Despliegue en 3 pasos, NO en un solo `workflow_dispatch`:**
  1. funciones;
  2. backfill, verificando que `actualizadas` = número de ferias;
  3. reglas.
  - Una feria sin el mapa **niega todas las ventas**.
- **Antecedente:** el intento con recorrido de sectores (`/tmp/ai-worktrees/vp-grilla-rango`, rama `hotfix/claude-grilla-en-rango-20261124`, sin commits) agotó el tope de 1000 expresiones. Allí están `bloqueo.md`, `mediciones/` y `propuesta-v3.patch`, cuyo test de 14 casos se reutiliza. Ese worktree se puede borrar después de construir el 1b.
- **Vigilante de dev-b4:** solo avisa de puestos fuera de rango; no borra nada.

### Precio en puestos extra (en pausa)

- **Rama:** `bugfix/claude-puestos-extra-precio-20261124`, worktree `/tmp/ai-worktrees/vp-puestos-extra`, último commit `1751171a`. **8 archivos con trabajo sin commitear** de la Tarea 3-4 que dejó el constructor detenido: reglas, `agregarPuestoExtra.js`, `funcionesCliente.js` y tests nuevos.
- **Plan sellado:** `.superpowers/minimax/puesto-extra-precio/plan.md` (5 tareas).
  - **Hechas:** T1 `preciosBaseParaExtra` y T2 callable `adminAgregarPuestoExtra` (puesto, regla de precio número a número, versión de tarifa, `creadoPor`, `motivo`, historial, aviso en `avisos_admin`).
- **Hay que replanificarlo**, porque #152 cambió la política:
  - la callable autoriza `agregar_puesto`, que ahora es solo devs;
  - las reglas de `puestos_extra` ya las cambió #152, así que hay conflicto con el WIP de reglas;
  - rebasar sobre develop y resolver.
- **Decisiones de César:**
  - el precio se exige al agregar, precargado con el último tramo y una fila por residencia;
  - solo `editar_feria`/devs cambia el precio;
  - la regla se crea en la misma transacción;
  - el servidor rechaza un extra sin regla;
  - aviso informativo a los admins (no hay canal de correo: solo en el panel);
  - `creadoPor` y `motivo`;
  - las etiquetas «A-» de Tranque NO se tocan.
- **Despliegue:** reglas, funciones y hosting juntos.

### dashboard-tdz (en pausa)

- **Plan escrito, sin sellar:** `/tmp/ai-worktrees/vp-puestos-extra/.superpowers/minimax/dashboard-tdz/plan.md`. Conviene moverlo a una rama propia desde develop.
- **Bug real:** en `app/src/components/Dashboard.jsx`, el `useMemo` de la línea 286 llama a `formatearNumeroPuesto`, sombreado por un `const` local en la 307. Al escribir en el buscador del modal «Ventas del usuario» se lanza `ReferenceError` y el panel se cae.
- **Arreglo:** filtro puro `filtrarVentasUsuario` y un candado contra el sombreado. Las etiquetas visibles no cambian.

### Sesión persistente (en cola), spec definitivo de César

1. `useAuth.js:88` y `:162`: `browserLocalPersistence`. Firebase renueva el token mientras haya actividad.
2. SIN tope duro de 4 h: eliminar cualquier corte por `auth_time + 14400`. La sesión no se corta en medio de una venta ni en jornadas largas con actividad.
3. `lib/sesion.js`: inactividad de 60 min exactos. El temporizador se reinicia con cada interacción y hay un aviso previo antes del cierre para no perder formularios abiertos.
4. Revocación sin lecturas extra: `revokeRefreshTokens` + `sesion_valida_desde` (en segundos) al cerrar sesión, cambiar la contraseña o desactivar. Las reglas validan `auth_time >= sesion_valida_desde` REUTILIZANDO el mismo get() del rol, sin consultas adicionales. Si hoy alguna regla no hace ese get, documentar cuáles y no agregar uno nuevo sin avisar a dev-b4.
5. Cache-Control `no-store, no-cache, must-revalidate, max-age=0` en las rutas protegidas. En el cierre manual, el cierre por inactividad o la revocación, limpiar el estado de React y la caché local de Firestore.
6. Tests: la sesión persiste al reabrir; con actividad sigue después de 4 h; se cierra exacto a los 60 min de inactividad; se rechaza de inmediato tras revocar en el servidor.

Rama sugerida: `bugfix/claude-persistencia-sesion-20261124` (gitflow), salvo que César quiera `fix/persistencia-sesion-firebase`.

### Cancelado o fuera de alcance (César)

- **PR 2** (anular, modificar, pago, editar o eliminar feria): CANCELADO; todo sigue como estaba.
- `adminCrearFeriaDesdePlantilla`: no se toca.
- Auditoría de solo lectura enviada a dev-b4. Hallazgo anotado: un admin del mismo municipio puede eliminar ferias sin permiso (`rules:1252`). Sin decisión de cambio.

## seguridad-graneros

### F7 #314: reporte diario a jefatura

- **Rama:** `feature/claude-reporte-diario-jefatura-20261124`, worktree `/tmp/ai-worktrees/seguridad-reporte-diario`, último commit `5a65ff40`.
- **PR #314:** abierto, CI con 1 pass y 5 pending (el Xeon estuvo dedicado a venta-puestos). APROBADO por Claude Opus en la ronda 1. Falta mergear cuando el CI quede verde.
- **Al desplegar:** `REPORTE_DIARIO_DESTINATARIOS` (ya en `secretos-graneros` #41, con 3 correos provisionales). Sin migraciones.
- **Recursos temporales sin borrar** (se rechazó el permiso):
  - contenedores `seg-mfa-db-c8c9e8` y `seg-mfa-redis-c8c9e8`;
  - `/tmp/reporte-diario-scratch` (PDF de muestra y `env.sh`);
  - `phpunit.reporte-diario.xml` en el worktree y su línea en `info/exclude`;
  - la base `sistema_reporte_diario_test`.
- **Siguiente carril (cola #6):** destinatarios editables en el panel. Página o ajuste «Reporte diario: destinatarios», solo para jefatura o admin, con validación de correos y registro en `activity_log`; el env queda como valor por defecto; botón «Enviar prueba ahora».

### F8 #316: aviso al denunciante

- **Rama:** `feature/claude-aviso-denunciante-20261124`, worktree `/tmp/ai-worktrees/seguridad-aviso-denunciante`, último commit `8b16cfc9`.
- **PR #316:** abierto, CI con 6 pending. APROBADO, tanto la feature como la corrección de la baja (una denuncia nueva NO levanta la baja: la dirección no está verificada).
- **Al desplegar:** 3 migraciones. El texto de licitud (`VECINO_AVISO_CORREO`) es un **borrador pendiente de Jurídica**.
- **Pendiente:** revisar en el navegador las pantallas de baja y la casilla (no se hizo).
- **Recursos temporales:** contenedores `avisoden-db` y `avisoden-redis`, `phpunit.aviso-denunciante.xml` y su línea en `info/exclude`. Borrarlos al mergear.

## requerimientos-graneros (pausado)

- **Repo:** `muni-graneros/requerimientos-graneros` (privado), con `main` y `develop` en `14aa645`. Hoy es el CLI `reqs` (`~/.local/bin/reqs` → `~/Dev/muni/requerimientos-graneros`) y usa el scaffold municipal por decisión de César.
- **Diseño en pausa:** está en la memoria `project-plataforma-requerimientos-diseno.md`.
  - **Qué es:** una plataforma web. El departamento pide un sistema, la IA lo separa en ítems de checklist, el desarrollador marca factible o no factible con el porqué y los días, se itera, se genera un documento oficial de Graneros, se firma con la opción A (cuenta, MFA y huella; FirmaGob después) y se entregan URL, video, manuales y RAG.
  - **Hallazgo:** 6 servicios que nombra la especificación que pegó César no existen.
  - **Pregunta pendiente para César:** fase 1 núcleo + camino A (servicios como piezas internas reemplazables).

## Procesos vivos

- Constructores míos: ninguno.
- Contenedores de test míos: `seg-mfa-db-c8c9e8`, `seg-mfa-redis-c8c9e8`, `avisoden-db` y `avisoden-redis`.
- Marcadores `sesion`: tomé los de seguridad-graneros. El marcador es común a todos los worktrees de ese repo, y pisé uno vencido de «Resumen de hoy».

## Decisiones de César (textuales, vía dev-b4)

- «Super admin» = rol devs (Superadmin).
- «agregar puestos y crear o editar reglas de precio y sectores es solo para SUPER ADMIN».
- «Tranque se queda con el prefijo «A-», porque ya hay puestos vendidos con ese nombre, y Ambulantes no usa letra. No toques las etiquetas.»
- «el PR 2 queda CANCELADO completo. Eliminar o editar feria, pago, anular y modificar siguen como estaban.»
- «Hueco 2: NO. César dejó crear y editar ferias como estaban. adminCrearFeriaDesdePlantilla no se toca.»
- 1b: «NO recorrer sectores ni transformar texto en las reglas: nada de lower() ni normalización … la clave … BYTE A BYTE … El despliegue en 3 pasos … se hace MAÑANA».
- «test 2» es una cuenta de prueba de César: se queda como está, con su rol.
- Sesión persistente: el spec definitivo de arriba, punto por punto.
- requerimientos-graneros: «finalmente usa muni scafolding por ahora»; firma = opción A; «DEPSUES DE CONSTRUIR TODO METEREMOS FIRMA GOB».
