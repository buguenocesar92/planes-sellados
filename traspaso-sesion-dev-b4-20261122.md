# Traspaso de la sesión dev-b4 — 22-nov-2026 ~18:00

Sesión coordinadora: llevó todo el CI/CD al Xeon, juntó el estado de los chats y destrabó con César 49 decisiones, repartidas a cada chat.

## Lo que corre solo (cada chat ya tiene su autorización)
| Chat | Qué hace ahora | Espera |
|---|---|---|
| dev-d0 | Publicar Calify: infra #59 → #54 → apply firewall/islas → API #37 → migraciones → PWA #10 | CI del Xeon en verde. **Antes de `--force` manda el SQL a César** |
| dev-9e | Revisa lo de Calify; portal Astro sin datos personales, «Hefesto Studio», plural, portada corta | Capturas nuevas para César |
| dev-23 | MFA 1.26: releases a main de seguridad, control-acceso, discapacidad, dispositivos, paginaweb; luego 1.26.1 (/mfa/ajustes); rama develop en hefesto-laravel-mfa | CI del Xeon |
| dev-c9 | Releases a main (feria, licencias, credenciales: solo imagen); patch de laravel-muni-mfa/acceso/shared; rehacer ferias-api #83/#84 por develop; throttle de licencias | CI del Xeon |
| dev-26 | Parche y reinicio del VPS municipal **desde las 22:00**, sin despliegues en curso | Horario |
| dev-94 | Ferias: 2FA sin salir y bitácora en el servidor; **24-nov 23:34** simulación del reenvío a 4 vecinos (aplica solo con ok de César) | Fecha |
| dev-10 | Triangulación de avisos: PR a develop al aprobar | Revisión + CI |
| dev-af | CI de Hefesto al Xeon (scaffold #130 con Rust y firma, cotizador #7/#8/#5, portal #35) | CI del Xeon |
| dev-e6 | Merge de hefesto-scaffold #128 (CVE) | CI del Xeon |
| dev-2d | Licencia Apache-2.0 de patron-oportuno → develop | CI del Xeon |
| dev-ba | home-sentinel: CI, WCAG, release; **sin activar CD** | — |
| dev-42 | xeon-rc-orchestrator v0.2.0 desplegado; vigila su CI (se desplegó antes del verde) | CI del Xeon |
| yo (dev-b4) | ci-xeon PR #30 (integrar cve-autofix a main) | Revisión + merge |

## Pendiente de César (sin apuro)
1. Recargar DeepSeek (saldo −0,40 USD) en platform.deepseek.com/top_up.
2. Enviar a Jurídica: `~/Dev/reports/muni/aviso-juridica-triangulacion-20261122.md`.
3. Correo a Refactoring Guru: `~/Dev/reports/personal/patron-oportuno-correo-refactoring-guru.md` (revisar 3 puntos).
4. 14 casos del corpus: `~/Dev/personal/patron-oportuno/docs/revision-corpus-2026-11-17.md`.
5. Probar APK seguridad 1.3.8 en terreno.
6. Otro día: home-sentinel (modelos de cámara, RTSP, bot, voz, aprobación legal).
7. Opcional: sync del ThinkPad para ai-quota-monitor y saldos iniciales de MiniMax/Anthropic.
8. Ver el SQL de migraciones de Calify cuando dev-d0 lo mande, y aprobar las capturas nuevas del portal.

## Decisiones vigentes (no reabrir)
- Todo el CI/CD en el Xeon, firma/SBOM incluidos. Slots: muni 1-3, personal 4-6 (`CI_SLOTS_SIN_CACHE="4 5 6"` ya aplicado).
- Dependabot se queda en GitHub con avisos silenciados. Workflows de los 7 repos públicos desactivados.
- MiniMax: cuenta principal con saldo, cuenta2 sin saldo. Codex sin cuota hasta el 27-nov.
- Calify: Webpay apagado, registro abierto solo para las primeras cuentas, beta cerrada con aviso, retención 30d+12m, correo con Resend (dominio hefesto-studio.cl).
- rrhh y control-acceso: solo imagen, sin isla. Antivirus de plataforma: esperar RAM. Fase 2 de WhatsApp: en pausa.
- Revisor obligatorio en environments de muni-graneros: imposible con el plan gratis (HTTP 422).

## Cómo cargar un secreto (método que funcionó)
César lo pega en `/home/cesar/.config/<x>.tmp` desde VS Code → se verifica contra la API del proveedor → se carga (sops `--value-stdin`, `gh secret set` por stdin o reemplazo de líneas del .env) → `shred -u`. sops de infra-contabo: `SOPS_AGE_KEY_FILE=~/.config/sops/age/infra-contabo.txt`. Cambios al sops de Contabo **solo** sobre `bugfix/secretos-calify-integracion`.
