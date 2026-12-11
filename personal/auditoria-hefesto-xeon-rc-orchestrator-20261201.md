# Auditoría xeon-rc-orchestrator (1-dic-2026)

Rama y commit auditados: `origin/develop` @ `c977a09` (worktree `~/ai-worktrees/auditoria-20261201/xeon-rc-orchestrator`)
· Stack: Python 3.12, python-telegram-bot (polling), pydantic-settings, structlog, tmux, unidades systemd --user, bash (CD, Termux)
· Qué hace: bot de Telegram + CLI `rc-fleet` que abren, reinician y cierran sesiones `claude remote-control` en tmux en el Xeon, y un vigilante que traspasa Remote Control cuando cambia la cuenta de Claude
· Toca: auth (allowlist de Telegram) sí / cobro no / datos personales: email de la cuenta de Claude y rutas de repos de varias entidades

Alcance leído: `src/xeon_rc/{bot,paths,config,security_log,tmux_manager,pane,service,traspaso,paneles,cuenta}.py` completos;
`cli.py` y `session_scanner.py` por partes (lectura por stdin, validación de `cwd`); `deploy/*`, `install.sh`,
`scripts/cd-desplegar.sh`, `scripts/cdev`, `termux/*.sh`, `.env.example`, cabecera de `.github/workflows/ci.yml`;
`tests/test_traspaso.py` (fixtures). Se buscó un token de bot (`\d{8,10}:AA…`) en todo el historial: sin resultados.
No se leyó: `.env` real (prohibido: no se sabe qué `PERMISSION_MODE` ni qué `ALLOWED_ROOTS` usa producción),
`procinfo.py`, el resto de los tests, `.superpowers/`, docs. No se ejecutó nada ni se contactó con Telegram.
Accesibilidad y rendimiento: no aplican (no hay interfaz web; los únicos bucles son sobre una decena de ventanas tmux).

## Hallazgos

### [MEDIA] XRC-1 El aviso de traspaso de cuenta manda a Telegram el email y las rutas absolutas de sesiones de cualquier entidad
- Categoría: seguridad (fuga de datos y mezcla de entidades)
- Dónde: `src/xeon_rc/traspaso.py:273-286` (`_mensaje`: `Cuenta nueva: {email}` y `- {p.sesion}:{p.ventana} — {p.cwd}`),
  `traspaso.py:283`, rutas que salen de `paneles.py:42-59` (`pane_current_path` de **todos** los paneles `claude` del
  servidor tmux por defecto, sin filtrar por `ALLOWED_ROOTS`), envío en `traspaso.py:75-95` y `traspaso.py:124-129`.
  El mismo contenido va al informe `traspaso.py:239-270`, que se escribe siempre en `~/Dev/reports/personal`
  (`traspaso.py:144`) aunque las rutas sean de muni o muni-kit.
- Vector: no hace falta atacante. Al cambiar la cuenta de Claude, el vigilante (`xeon-rc-orchestrator-cuenta.path`)
  manda por el bot personal (cuenta Hefesto) el email de la cuenta y la ruta completa (`/home/cesar/Dev/muni/...`,
  `/home/cesar/Dev/muni-kit/...`) de cada sesión pendiente. Eso contradice la regla del propio bot ("en los mensajes
  solo van nombres de carpeta", `bot.py:8-9`) y la regla de no pasar datos de Graneros ni de muni-kit/Codelco a un
  servicio externo con la cuenta de otra entidad. El test actual lo fija como comportamiento esperado:
  `tests/test_traspaso.py:104` exige `"/x/b" in msg`.
- Test que lo reproduce (pytest, en `tests/test_traspaso.py`, con los mismos fixtures):
  ```python
  def test_aviso_no_lleva_rutas_ni_email(tmp_path, settings, base):
      claude_json, a, b = base
      runner = FakeTmuxInteractivo(
          [("%2", "dev", "3", "api", "claude", "/home/u/Dev/muni-kit/secreto")],
          {"%2": OCUPADO},
      )
      manager = ManagerFalso([], {})
      enviados, esperas = [], []
      vigilar_cuenta(_deps(settings, manager, runner, claude_json, tmp_path, enviados, esperas))
      msg = enviados[0]
      assert "/home/u/Dev" not in msg      # hoy falla: va la ruta completa
      assert "muni-kit" not in msg         # hoy falla
      assert "nueva@ejemplo.cl" not in msg # hoy falla: va el email
  ```
- Arreglo sugerido: en el mensaje, solo contadores y la etiqueta `raiz/proyecto` de rutas dentro de `ALLOWED_ROOTS`
  (las demás como "1 sesión fuera de las raíces"); el email, enmascarado. El informe, en la carpeta de la entidad
  de cada ruta o sin rutas ajenas.

### [MEDIA] XRC-2 El traspaso teclea `/remote-control` en todos los paneles `claude` del host, sin filtrar por raíz ni entidad
- Categoría: seguridad (control de acceso y mezcla de entidades)
- Dónde: `src/xeon_rc/paneles.py:42-59` (lista todos los paneles cuyo comando es `claude`, cualquier sesión tmux del
  servidor por defecto), `paneles.py:107-108` (`send-keys … /remote-control` + `Enter`),
  `traspaso.py:200-205` y `traspaso.py:210-216` (sin comprobación de `validate_project_path` sobre `panel.cwd`).
  Las ventanas de la flota sí pasan por `validate_project_path` (`tmux_manager.py:317`); los paneles interactivos no.
- Vector: César cambia de cuenta de Claude (p. ej. a la personal) con sesiones interactivas abiertas en
  `~/Dev/muni-kit/...` o fuera de `ALLOWED_ROOTS`. El vigilante las engancha solas a Remote Control de la **cuenta
  nueva**: esa sesión, con el código y el contexto de otra entidad, queda manejable desde la app de Claude de una
  cuenta que no corresponde, sin que nadie lo haya pedido. `tests/test_traspaso.py:76-110` lo confirma: reconecta
  `%1` con cwd `/x/a`, fuera de las raíces del test.
- Test que lo reproduce (pytest):
  ```python
  def test_no_reconecta_paneles_fuera_de_las_raices(tmp_path, settings, base):
      claude_json, a, b = base
      runner = FakeTmuxInteractivo(
          [("%1", "dev", "1", "kit", "claude", "/fuera/de/raices")],
          {"%1": REPOSO},
          tras_enter={"%1": ACTIVO},
      )
      enviados, esperas = [], []
      vigilar_cuenta(_deps(settings, ManagerFalso([], {}), runner, claude_json, tmp_path, enviados, esperas))
      assert not any(c[1] == "send-keys" and c[3] == "%1" for c in runner.calls)  # hoy falla
  ```
- Arreglo sugerido: en `listar_paneles_claude` (o en `_procesar_panel`) descartar los paneles cuyo `cwd` no pase
  `validate_project_path(cwd, settings.allowed_roots)`, y dejarlos como "fuera de alcance" sin teclear nada.

### [BAJA] XRC-3 Una sola credencial (la cuenta de Telegram) basta para abrir sesiones en repos municipales y aceptar su confianza
- Categoría: seguridad (endurecimiento)
- Dónde: `bot.py:84-99` (allowlist user_id + chat_id + chat privado: correcta), `.env.example` (`ALLOWED_ROOTS=~/Dev/personal:~/Dev/muni`),
  `config.py:48` (mismo valor por omisión), `bot.py:705-743` (confirmar confianza = hooks y MCP del repo se ejecutan),
  `tmux_manager.py:206-207` (`--permission-mode` configurable hasta `bypassPermissions`).
- Vector: quien tome la sesión de Telegram de César (teléfono desbloqueado, sesión web robada) puede, sin segundo
  factor, abrir/cerrar sesiones en `~/Dev/muni/*`, crear carpetas ahí y aceptar el diálogo de confianza. Para manejar
  la sesión necesita además la cuenta de Claude, así que el impacto directo es: cerrar todo (denegación), crear
  carpetas y ejecutar los hooks del repo al confiar. Además el bot es de la cuenta personal y opera repos de Graneros.
- Test que lo reproduce: no aplica como defecto de código; es una decisión de diseño. Si se agrega un PIN o TOTP para
  `c:all`/`t:`, el test sería que `_ruta_z` y `_ruta_confianza` no actúan sin el segundo factor.
- Arreglo sugerido: decidir si `~/Dev/muni` debe estar en `ALLOWED_ROOTS` de un bot personal; si sí, pedir un segundo
  factor para "cerrar todo" y "confiar". No usar `PERMISSION_MODE=bypassPermissions` en este servicio.

### [BAJA] XRC-4 Cada update rechazado escribe un warning en el journal sin tope
- Categoría: seguridad (endurecimiento / DoS de logs)
- Dónde: `bot.py:410-414` (`_log.warning("update_denegado", …)` por update). `security.log` sí tiene tope y rotación
  (`security_log.py:26-50`), el journal no.
- Vector: cualquiera que conozca el @ del bot le escribe miles de mensajes; cada uno deja una línea en journald
  (user_id, chat_id). Impacto acotado: ruido y disco del journal. No hay respuesta al atacante (bien).
- Test que lo reproduce (pytest):
  ```python
  async def test_rechazos_repetidos_no_inundan_el_journal(settings, tmp_path, caplog_structlog):
      guard = make_guard(settings, tmp_path / "security.log")
      for _ in range(1000):
          with pytest.raises(ApplicationHandlerStop):
              await guard(update_de(user_id=999, chat_id=999, chat_type="private"), None)
      assert len([e for e in caplog_structlog if e["event"] == "update_denegado"]) <= 10  # hoy: 1000
  ```
- Arreglo sugerido: muestrear (un warning por user_id cada N minutos) y dejar el detalle solo en `security.log`.

### [BAJA] XRC-5 El CD despliega cualquier commit de `origin/main` cuyas check-runs estén en verde, sin verificar autor ni firma
- Categoría: seguridad (cadena de suministro)
- Dónde: `scripts/cd-desplegar.sh:120-190` (fetch, `check-runs` → `verde` si todas `success|skipped`, `merge --ff-only`,
  `install.sh` → reinicia el bot con el usuario de César). Cualquier check-run de cualquier app cuenta; no se exige el
  check concreto `Pruebas` del workflow propio.
- Vector: quien pueda empujar a `main` (token de GitHub filtrado, colaborador, una acción con `contents: write`)
  ejecuta código en el Xeon como César en ≤ 2 min. Es el riesgo normal de un CD por pull, pero aquí el proceso tiene
  acceso a todos los repos y a las sesiones de Claude.
- Test que lo reproduce (bats/pytest sobre el script con `CD_GH` falso): un `gh api` falso que devuelve solo una
  check-run ajena `{"name":"otra-app","conclusion":"success"}` hace que el script haga `merge` e `install.sh`; debería
  quedarse en "esperando CI".
- Arreglo sugerido: filtrar por `name == "Pruebas"` (y `app.slug == "github-actions"`), y si es posible exigir commits
  firmados (`git verify-commit origin/main`) antes del `merge`.

## Por confirmar
- `PERMISSION_MODE` y `ALLOWED_ROOTS` del `~/.config/xeon-rc-orchestrator/env` real (no se leyó por regla). Si
  producción usa `bypassPermissions`, XRC-3 sube a MEDIA.
- Protección de la rama `main` en GitHub (`buguenocesar92/xeon-rc-orchestrator`): si no hay revisión obligatoria,
  XRC-5 pesa más.
- Llave SSH del teléfono que usan `termux/*.sh`: si en `~/.ssh/authorized_keys` del Xeon no tiene `command=`/`restrict`,
  el teléfono tiene shell completo y no solo `rc-fleet` (no está en el repo; no se verificó).
- `cdev` y el traspaso ponen todo `claude` interactivo en la sesión tmux `dev` y lo enganchan a Remote Control; no se
  revisó si `claude` interactivo hereda secretos del entorno del login (`GH_TOKEN`, etc.), porque ahí no aplica la lista
  blanca de `pane.py`.

## Lo que está bien (breve)
- Autorización: un `TypeHandler` en el grupo -1 corta **todos** los updates (mensajes, callbacks, cualquier tipo) que
  no sean del user_id y chat_id permitidos en chat privado, y falla cerrado (`bot.py:383-416`). Sin
  `TELEGRAM_ALLOWED_USER_ID` el bot no arranca (`bot.py:973-975`). `allowed_updates` solo `message` y `callback_query`
  (no hay mensajes editados ni de canal). Polling, no webhook: no hay `secret_token` que validar.
- Botones con tokens opacos en memoria (`secrets.token_urlsafe`), sin rutas en `callback_data`; los de confianza y
  "cerrar todo" son de un solo uso y atados a id+pid de la ventana o a la huella de la flota.
- Inyección: todo `subprocess` va con lista y sin shell; `-t` con `=sesión`; `--` antes del comando; `#` escapado en
  `-c` y rechazado en rutas (evita `#(cmd)` de tmux); `send-keys` solo con texto fijo (`y`/`n`, `/remote-control`).
  Ningún texto de Telegram llega a tmux ni a un shell.
- Rutas: `validate_project_path` rechaza relativas, `..`, NUL, controles Unicode, y revalida tras `resolve()`;
  nombres nuevos con regex ASCII estricta. El pane hace `-P` y comprueba su cwd real.
- Secretos: el token se carga del archivo `env` 0600 (no `Environment=` en las unidades), es `SecretStr`, no se imprime
  en `InvalidToken`, `httpx` no loguea (no hay `logging` configurado). Las sesiones de Claude heredan un entorno de
  lista blanca (`pane.py:32-53`), sin el token ni `GH_TOKEN`. `security.log` 0600 en dir 0700 con rotación.
- Errores al usuario genéricos ("revisa el journal"); al journal solo el tipo de excepción.
- CI solo en VMs del Xeon, PR de forks descartados, acciones fijadas por SHA, `permissions: contents: read`.
- Sin token de bot en el historial de git.
