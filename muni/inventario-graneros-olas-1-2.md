# inventario-graneros — olas 1 y 2 (27-nov-2026)

Estado: **todo el código de las olas 1 y 2 aprobado e integrado en la rama local `integracion/ola1`**, sin push, sin
remoto GitHub, sin CI (orden de César vía dev-49/dev-1e: seguridad-graneros primero).

## Verificación (sobre `integracion/ola1`)
- Pest suite completa: **2130 passed, 43 skipped, 0 failed** (tras pwa-checklist, 198d643). Tras `mejoras-ola2`
  (78c542b): Api/Ocr/Panel/Telemetría 382 passed.
- vitest 630/630, `types:check` limpio, PHPStan nivel 8 sin errores.

## Carriles aprobados (19 + mejoras; revisor Opus — Antigravity no respondió y la cadena cayó a Opus)
Ola 1: dominio, sanitizador, idempotencia, ocr-servicio, escaner-js, telemetria-scripts, base-verde.
Ola 2: importador, correlativos, api-activos, api-telemetria-auditorias, ocr-contraste, ocr-navegador,
panel-inventario, acta-exportador, pwa-activos, pwa-checklist.
Mejoras propias: mejoras-ola2 (alta en lote con `reservarVariosPara`: el lote rompía el límite «no llamar dentro
de una transacción propia» del asignador; OCR sin recortes huérfanos y con el trait de 404 común; reglas de
tokens de telemetría en la Action, también desde el panel). mejoras-checklist (marcas retomadas sin señal salen
solas al volver la señal), aprobado. Integración final: `7590f21` (vitest terreno 606/606).
mejoras-aviso (Haiku): el refresco ya no borra el aviso «La auditoría anterior ya se cerró», aprobado.
Integración final: `697ea51` (vitest terreno 607/607); tras la revisión visual: `716beea`.

## Revisión visual (27-nov noche) y correcciones
Stack local aislado (`inventario-visual`, :8031, datos sintéticos) revisado por 5 subagentes Sonnet (Playwright + axe,
escritorio/móvil, claro/oscuro, teclado). Corregido en 5 carriles, todos aprobados (Antigravity; Opus confirmó los de
zona sensible) e integrados en `716beea`:
- `vite-pwa`: **el panel entero daba 500 en build de producción** (`pwa.js` no era entrada de Vite) + candado de rutas.
- `acceso-terreno`: **el auditor de terreno no podía iniciar sesión**; ahora entra y sale a `/terreno`, panel sigue 403.
  Un solo enlace «¿Olvidaste tu contraseña?» alcanzable por teclado.
- `panel-estilos`: foco visible en botones, contraste de placeholders y de la marca móvil, táctiles ≥24 px, 403 en
  español con tema, traducción faltante de Filament, `offline.html` con nombre y tuteo.
- `panel-recursos`: tabla de activos con 1 enlace por fila (antes ~15 paradas de Tab y `link-name` de axe), columnas
  secundarias ocultas por defecto, textos de modales, aviso del acta sin responsables, título «Tokens de telemetría».
- `terreno-ui`: navegación que cabe en 390 px con `aria-current`, código MFA que no desborda, error en «Buscar» vacío,
  aviso «sin señal» en el checklist, **el escáner ahora manda el elemento elegido** (antes siempre `elemento_id: null`).
Constructores por carril: vite-pwa Haiku; acceso-terreno Sonnet; panel-estilos Haiku; panel-recursos Sonnet;
terreno-ui Sonnet (MiniMax no se sondeó para estos carriles; la sonda posterior da saldo y se usará en los próximos).
Revisión: Antigravity (gemini-4-argon-high) en los cuatro últimos; vite-pwa lo revisó Opus (veto de Gemini aún activo).
Verificado en vivo tras integrar y suite completa: Pest 2156 passed / 43 skipped, vitest 651/651, types:check y
PHPStan 8 limpios.

## Cambio de modelo
Fable 5.2 se agotó el 27-nov 17:43 (vuelve el 4-dic 14:00). Desde ahí: constructores Sonnet, revisión
Antigravity → Opus. Errores de planes propios corregidos por enmienda (pwa-activos, api-telemetria-auditorias,
acta-exportador): los constructores los documentaron bien en `bloqueo.md`.

## Pendiente de César
1. Validar con DAF el mapeo recinto→dirección (`database/data/estructura-municipal.php`, propuesta).
2. `administrator` sin acceso al inventario; ¿encargado puede dar altas (hoy sí, incluido mobiliario)?
3. ¿El auditor ve «responsable»? ¿Se mantiene el campo «responsable» de la ronda en el teléfono (Ley 21.719)?
4. Categoría «Mobiliario» y sus seis tipos frente a la hoja `Listas`.
5. ¿La PWA debe abrir sin señal? (hoy necesita señal para abrir; la cola funciona sin señal una vez abierta).
6. OCR en navegador: ~21 MB de modelos; checklist: destino de traslado y quién cierra una auditoría.
7. Firma del `.ps1` de telemetría.
8. Importador: una fórmula real de Excel se importaría como su texto `=…` (hoy no afecta a las columnas usadas).

## Sin probar todavía
- PDF del acta (los datos sintéticos no tenían responsable) y Excel abierto en Excel.
- Tema claro de terreno: no existe (oscuro por diseño del scaffold); ¿lo exige César por WCAG «ambos modos»?
- La barra lateral móvil de Filament no atrapa el foco ni cierra con Esc (comportamiento del paquete).
- Cámara/OCR en un teléfono real; e2e `terreno-checklist` contra stack local.

## Para publicar (cuando dev-49 libere el CI)
Crear el remoto `muni-graneros/inventario-graneros` (avisar a dev-49 antes), empujar `develop` y abrir PR
`integracion/ola1 → develop`. Gitflow normal; nada a `main` sin aviso.

## Bugs del scaffold para reportar
npm 10 «edgesOut», assets construidos antes de vendor, `.gitkeep` faltante, `test-aislado --pint` sin git en el
contenedor, credenciales de Redis en test-aislado. Nuevos (27-nov): `pwa.js` fuera de las entradas de Vite del
generador (panel 500 en producción), rol solo-terreno sin puerta de login, `elemento_id: null` en el escáner, OTP que
desborda en 360 px, foco invisible en `.fi-btn`, enlace de recuperación duplicado, 403 del framework en inglés.

## Encolado (28-nov)
- Carril Laravel ≥ 13.44.1 sin cambiar PHP (aprobado por César vía dev-2e): rama aparte DESPUÉS de que #2 entre a develop; MiniMax construye, revisa Antigravity (Copilot de respaldo), carga-segura, PR a develop con verde estricto.
- PR #2 sin checks: GitHub registra 0 workflows; falta que César los habilite en Actions o un push a develop con HUMAN_OVERRIDE.
