Coordinador (ex dev-ec; la sesión actual se llama «Nuevo cerebro»), pendientes al 1-dic 19:50. Copia durable: los
reinicios borran el scratchpad. El relevo completo está en dev-ec-relevo-20261201.md.

## Qué pasó
- El Xeon se reinició 17:17, 17:48 y las sesiones se relanzaron ~19:25 por cambio de hardware: 121 GB de RAM (antes
  62), segundo NVMe de 916 GB en /srv/rapido. Los nombres de las sesiones cambian en cada reinicio: ubicarlas por su
  sesión de tmux con ListAgents, no por el nombre del relevo.
- ~/ai-worktrees y /var/lib/ci-xeon ya viven en /srv/rapido por bind persistente (lo hizo dev-2c con César).
- PATH: el servidor de tmux nacía sin ~/.local/bin, ~/bin ni node; por eso fallaban rtk, npx, claude-switch. Corregido
  en el PATH global de tmux y en ~/bin/sesion-rc (19:34). Las sesiones abiertas antes siguen con el PATH corto hasta
  que se reinicien.
- Vigilante del despliegue de seguridad: ~/.local/state/dev-ec/vigilar-release.sh (ruta durable). Relanzarlo con
  run_in_background tras cada reinicio.

## Mapa de sesiones (tmux → nombre a las 19:45)
seguridad-graneros-dev49 → dev-e4 · inventario-graneros → dev-ae · inventario-graneros-2 (Asterisk 3b, #396) → dev-fa
· venta-puestos → dev-2a · muni-ui-deps (ex dev-5d) → dev-1d · plane-graneros (dueño del checkout vivo de ci-xeon) →
dev-5b · coordinador-dev-1e (coordinador Hefesto) → dev-8a · hefesto-obsidian (acceso, mfa) → dev-88 · hefesto-import
(respaldos, IC-02, arriendos) → dev-3b · hefesto-requerimientos (10 sistemas nuevos) → dev-f7 · hefesto-md-crud
(Filament scaffold, gitleaks, piezas comunes) → dev-a3 · dev-2c = sesión municipal con César en vivo (hardware y demo
de telefonía 1511), NO es de Hefesto.
Reabiertas por mí a las 19:35 (no están en tasks.json de VS Code): hefesto-portal → dev-cc (df01ed36) ·
hefesto-traductor → dev-34 (c4c769be) · setup-xeon → dev-86 (01ca20be) · hefesto-portafolio → dev-77 (02af8415) ·
hefesto-servicios → dev-6a (d98137e2) · hefesto-plataforma → dev-64 (aafb4642). Falta ubicar la del kit
hefesto-laravel-ui.

## Seguridad (prioridad 1)
- #407 abierto, head 5b9a819a, 5 checks en fail. Producción en 9b6c2102.
- Cadena de dev-e4: suite ~21:00 → Codex ~21:20 → r2 ~22:15 → PR a develop verde ~23:15 → CI de #407 ~00:15 →
  release 2 entre 00:30 y 01:30 del 2-dic. Después release 3, F5b (capturas para César) y 3b.
- Telegram final a César cuando TODO esté en producción y verificado en el VPS.
- Tras los releases 2 y 3: ventana de CI con 0 VMs (ver abajo), RUNNER_CI_LIVIANO, descongelar develop (#406, 429,
  #396).

## CI del Xeon con el hardware nuevo (dev-5b)
- Plan: ci-xeon-hardware-nuevo-plan-20261201.md; script de sudo: ci-xeon-hardware-nuevo-sudo-20261201.sh.
- 7 slots (hoy 5), VMs de 6 vCPU / 6 GB, caché al NVMe 2. Le pedí corregir: worktrees ya migrados; no bajar el slice
  de usuario sin medir; juntar con el script de imagen #41+#43 de dev-86 en UN solo sudo para César.
- Limpieza del raíz (89 %): 140 GB viejos tapados por el bind, data-root de Docker, /var/lib/ci-xeon.old. Lo hace
  dev-2c después de la demo.

## Otros
- venta-puestos #179: César ya confirmó la ventana; despliegue hoy después de las 22:00 (un solo workflow_dispatch).
- dev-1d: dispositivos (deploy relanzado), discapacidad #145 con vigilante, Filament 5.12.3 en 9 repos,
  laravel-muni-candados H-01..H-03 aceptado. Codex sin cuota hasta el 4-dic: revisa Opus.

## Decisiones de César abiertas
- ALERTA cobro Hefesto: b-cobranza.json:618 cobra el período impago y borra el servicio el día 31, contra su decisión
  de hoy. ¿Está desplegado con clientes? (dev-6a verifica en solo lectura).
- IC-01 respaldos de Contabo y Bucket Lock R2; IC-02 PSK y llave root en el VPS municipal.
- calify: Filament 5.11.0 vulnerable en producción, ¿quién publica?
- D8b razón social; tags acceso v0.2.0 (2a43783) y panel-base v0.1.1; token del CI con acceso a candados.
- Briefs Cobra, Karin, Licita, Caja y Vuelve («ok recomendaciones»); D1–D4 de piezas comunes; Studio→Astro,
  subencargados, passkey del Dueño, ASISTENTE_APAGADO=true; lienzos de portafolio y portal; PR #6 en su chat.
- 7 decisiones del resumen hefesto-pruebas-faltantes-resumen.md (pago tras día 60, prorrateo, MFA del núcleo, API
  headless, Coolify vs islas, rama canónica del cobro, TOTP/passkeys).
- Solo César: autenticar agy; sudo de la ventana de CI; rotar APP_SECRETO histórico de paginaweb (e55ddfd); recargar
  DeepSeek; tokens de Telegram/WhatsApp para MFA.
- Guarda de carga de la orden de roles (8 GB / carga 30) quedó chica para 121 GB y 7 VMs: propuesta 16 GB / carga 48,
  que es lo que ya aplica carga-segura.

## Encargo de César 1-dic ~21:30: manual y video de seguridad-graneros (tras producción)
- AVISARLE cuando seguridad y todo lo nuevo (releases 2, 3, F5b, 3b) esté en producción y verificado.
- Recién entonces: (1) manual nuevo, muy completo y detallado, con informe-graneros (branding y escudo de Graneros,
  índice y subíndices enlazables), capturas REALES punta a punta: instalación de la APK, actualizaciones, sistemas,
  roles, cómo se usa todo. (2) Video demo regrabado con demo-engine, MUY resumido: solo el flujo principal a grandes
  rasgos, con todo lo nuevo, para que no aburra.
- Preparación adelantable sin tocar el release: catálogo funcional (skill catalogo-funcional), guion y lista de capturas.

## Al quedar el release 2 de seguridad verificado en producción (además del Telegram del vigilante)
- Avisar a la sesión muni-ui-deps (dev-1d): arranca el carril de verificación MFA + EncryptedSeguro (solo lectura sobre
  origin, tests en worktree, informe en ~/Dev/reports/muni/; push/tag de laravel-muni-mfa son de César).
- Avisar a César que ya puede pedirse el manual y el video (prep en ~/Dev/reports/muni/seguridad-manual-prep/).
- Ley 21.719: fecha 15-oct-2027 (Ley 21.855, BCN idNorma 1230520); fórmula «estamos preparados», nunca «ya rige».

## 1-dic ~22:30
- Cuenta de Claude cambiada por César (Fable agotado hasta 3-dic 13:00). Todas las sesiones en Opus 5.5. ABIERTO: ¿la
  cuenta nueva es personal o municipal? Si municipal, Hefesto mezcla entidades; artifacts de Hefesto detenidos.
- MiniMax: sin saldo y minimax-construye.sh falla «MiniMax-M3 unrecognized model»; construyen sonnet/haiku.
- Seguridad: modal de registro en R2; llamadas = FRANJA (no popup) en R3; popup real no construido (decisión de César).
- Pasos de César cuando registro-tls esté aprobado (infra-contabo, con su sops): make registro-tls-ca →
  registro-tls-emitir → registro-tls-revisar (OK) → commit de los dos sops → make apply → desplegar registro → portal.
- Esperan su visto: animaciones del kit (8), modo asesor, endurecer la skill (constructor sin docker, evidencia de solo
  anexar), arreglar nombre de modelo MiniMax y argon→neon, cuenta dueña de los artifacts de Hefesto.

## Decisiones de César 1-dic ~21:00 (por pregunta directa)
- Docker tapado al constructor (excepción en CLAUDE.md global, commit 41aa769); artifacts de Hefesto en la cuenta ANTERIOR
  (lienzos en local hasta el 3-dic); llamadas 1511: probar la franja, sin popup; historia git: solo código vigente por ahora.
- Línea municipal: marca blanca con pie discreto; spec y prompt maestro del inventario los redactó César por su cuenta;
  datos en isla propia de Hefesto; paso 0 se construye ya, las otras 4 specs esperan revisión legal.
- Bóveda Hefesto: sops + llave offline. Prueba de descifrado del retiro: en Contabo, nunca en el Xeon.
- Auth: seudonimizar al olvidar; 2.º factor obligatorio por rol; correo oculto como factor si hay TOTP/passkey.
- Lead Finder: solo encontrar y exportar. Ordenia: quitar el enlace. CV: nombrar la municipalidad. Tema: oscuro siempre.
- MiniMax principal con saldo: MINIMAX_CUENTAS_DIR=/var/empty fuerza esa cuenta. agy autenticado (neon-high).
- Pendientes suyos de retiro: bucket R2 hefesto-retiro, token de escritura y otro de lectura, regla 75 días, 2 claves age.
