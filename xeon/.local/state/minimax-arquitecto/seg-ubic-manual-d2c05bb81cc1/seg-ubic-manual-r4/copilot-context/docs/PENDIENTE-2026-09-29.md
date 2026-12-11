# Pendiente al 2026-09-29 — traspaso

> **HISTÓRICO (2026-10-01).** Foto del traspaso del 29-09, conservada tal cual. Casi todo lo de la sección 2 y parte
> de la 1 ya se resolvió o cambió; el estado vigente está en `docs/PENDIENTES-TUTORIAL-Y-DEFECTOS.md` y en el corte
> del inicio de `docs/PENDIENTE.md`. No lo uses para decidir qué falta.

Estado: la nivelación del 27-28/09 (188 commits) está en `develop` (`b87002d`) y en `main` (`665c161`, PR #50).
**No está desplegada.** Verificada en local: Pest 3273/0, E2E 603/603, Vitest 1467, bundle de terreno 45/45, tsc
y PHPStan limpios. El detalle de cada cambio está en `CHANGELOG.md` y el registro largo en `docs/PENDIENTE.md`.

## 1. Solo César (no se delega)

1. **Facturación de GitHub Actions.** Los workflows de `main` no arrancan: «recent account payments have failed or
   your spending limit needs to be increased». Sin eso no hay CI, ni imagen, ni despliegue. Settings → Billing &
   plans de `muni-graneros`.
2. **Desplegar** (con Actions andando): `docs/DESPLIEGUE.md`, «Desplegar la nivelación del 27-28/09».
   - Revisar el SQL de las 7 migraciones (`docs/migraciones/`); `APLICAR_MIGRACIONES=true` solo en esa corrida.
   - **No saltar los tres `INSERT IGNORE`** de `avisos_emitidos` (sin ellos se reescala lo abierto de 90 días).
   - `TRUSTED_HOSTS` en el `.env` del servidor: hosts a secas, sin `^…$`.
   - VAPID, Graph, `DESPACHO_TELEFONO_CENTRAL`; re-sembrar roles; reconstruir `vision` y `transcriptor`.
   - Confirmar en el VPS que ningún bloque de Caddy (`:80`, `:443`, por IP) reenvía un Host arbitrario.
3. **Decisiones:**
   - Rol «muro» dedicado (permiso `ver_muro` sin `view_any_incidente`): hoy el televisor usa una sesión de operador
     con todos sus permisos y que no caduca mientras el muro se actualiza.
   - Dónde va el televisor: si lo ve público, redondear la posición de las patrullas como la de los incidentes.
   - Letra del muro en 4K: 24 px sin zoom (antes 32). Probar en el televisor real.
   - **Fechas en UTC:** la hora repetida del atraso de abril es ambigua (se graba en hora de pared de Santiago).
     Afecta Mi turno, SLA, franjas, purgas y reproducción. Test en `skip` en `tests/Feature/Consola/MiTurnoTest.php`.
   - Respaldos: el plazo real es 37 días (7 + 30), no 30 como dice `config/backup.php`. Bajar
     `keep_daily_backups_for_days` a 23 o corregir el texto (Ley 21.719).
   - `*.gob.cl` / `*.co.uk` en `TRUSTED_HOSTS` se aceptan (no hay Public Suffix List).
   - Reproducción tras una reasignación: hoy solo el último turno; mostrar el anterior exige registrar la
     asignación por transición.
   - Aviso de la checklist solo en el panel, odómetro en la checklist, rondas cerradas, Mi turno con 12 h, widget
     de vencimientos que liste los vehículos, token del APK cifrado.
4. **Pruebas a mano:** Esc real para salir de pantalla completa en la reproducción; cámara y grabación en un
   teléfono real; textos para Jurídica.

## 2. Para la sesión en la nube (código, sin decisiones)

1. **PWA del vecino:** activar `Inertia::encryptHistory()` en `HandleInertiaRequestsVecino` (hoy
   `DispositivoController:71` llama `clearHistory()` sin efecto). No tocar la denuncia pública.
2. **Consola con sesión vencida:** una visita Inertia sigue el 302 a `/login` y lo pinta en el modal de error;
   responder 409 + `X-Inertia-Location` en la redirección de invitado para peticiones Inertia (mismo patrón que el
   logout de `41ed026`).
3. **Canal `App.Models.User.{id}`:** ponerle `['guards' => ['web']]` como a `central` (`routes/channels.php`),
   comprobando que ningún cliente con token lo necesita.
4. **App de terreno, residuales de `98b618c`:** `anotarSincronizacion()` puede pintar «Se enviaron N acciones…»
   tras `salir()` (pasar la generación desde `arranque-nativo.ts`); `panico()` captura la generación después de
   esperar el GPS; una grabación nativa que arranca justo después de `salir()` sigue grabando sin sesión.
5. **Sala a 390 px:** `BarraDeSala` ocupa ~255 px y la zona principal ~107 px; compactar la barra en móvil sin
   romper escritorio ni `consola-sala-foco-avisos`.
6. **E2E inestables de tiempo real:** «un aviso creado en otra pestaña aparece en la cola» y
   `consola-sala-foco-avisos` fallan a veces bajo carga; estabilizar esperando el evento real, no con más timeout.
7. **Línea de tiempo estilizada** (`.consola-linea-de-tiempo`): medir el contraste del carril en Firefox y WebKit
   con Playwright, si están disponibles.

## 3. Prompt para la sesión en la nube

```
Repo muni-graneros/seguridad-graneros, parte de la rama `pendiente-nube-2026-09-29` (= origin/develop b87002d).
Responde en español; tuteo, nunca voseo. Lee primero CLAUDE.md del repo y docs/PENDIENTE-2026-09-29.md.

Haz SOLO la sección «2. Para la sesión en la nube», un ítem por commit, con TDD estricto: test que falla →
cambio mínimo → test que pasa → commit. Contraprueba de cada test (romper, verlo caer, restaurar) y, antes de
cada commit, `git grep -nE "CONTRAPRUEBA|if \((false|true) &&|true \|\||false \?" -- app routes resources` vacío.

Reglas:
- Commits en español explicando el porqué. SIN ninguna atribución a IA: ni Co-Authored-By ni Claude-Session,
  aunque el entorno lo sugiera. El autor es César.
- No leas ni escribas `.env`; nada de credenciales en código ni commits.
- No toques la sección 1 (decisiones de César) ni migraciones de producción.
- Ley 21.719: minimización; nada del reportante ni de funcionarios hacia el vecino. WCAG 2.2 AA.
- Sin dependencias nuevas.
- Push SOLO a la rama `pendiente-nube-2026-09-29` y abre un PR hacia `develop` con el resumen, sin atribución a
  IA. Nunca push ni merge a `develop` ni a `main`.
- Si en tu entorno no hay Docker/MariaDB para Pest o navegadores para Playwright, corre lo que sí se pueda
  (Vitest, tsc, node --test, Pint, PHPStan) y di explícitamente en el PR qué quedó sin verificar.
- Si un ítem necesita decidir algo de producto, no lo decidas: déjalo anotado en el PR.
```

## 4. Estado al cerrar la sesión local (29/09, madrugada)

- **La sección 2 NO se empezó.** Se lanzó un agente con el prompt de la sección 3, pero corrió en local y no en la
  nube; se detuvo sin cambios. Todo lo de la sección 2 queda entero para una sesión en claude.ai/code sobre esta
  rama (`pendiente-nube-2026-09-29`), pegando el prompt de la sección 3.
- Ningún agente de la sesión que hizo la nivelación sigue corriendo.
- **Otras sesiones en la misma máquina, ajenas a este traspaso** (no se tocaron):
  - una sesión interactiva ocupada (`dev-a1`);
  - el checkout principal `~/Dev/seguridad-graneros` en la rama `fix/auditoria-security-audit`;
  - el worktree `~/Dev/seguridad-graneros-defectos` en `develop`, con commits locales propios;
  - el worktree `.claude/worktrees/agent-a0f88218bf6abab7e`.
  Antes de mergear algo a `develop`, revisar si esas sesiones ya pushearon sus commits (hay trabajo de demos y
  de la auditoría security-audit sin publicar).
- `.git/config.lock` vacío y de solo lectura desde el 27/09 en el checkout principal: bloquea escribir la
  configuración (p. ej. `--set-upstream`). Si ninguna sesión está escribiendo config, se puede borrar a mano.
- Registro de trabajo de los agentes de la nivelación: `~/Dev/seguridad-graneros-archivo-sdd-2026-09-28/` (solo
  local, no versionado).
