# Traspaso dev-10 → dev-b4 (24-nov-2026)

Arquitecto de seguridad-graneros y de las migraciones muni-ui/cas. Todo lo de abajo es estado al momento de escribir; verificar con `gh` antes de actuar.

## 1. En producción (hecho y verificado)
- **seguridad #306** (triangulación: #292, #294, #298, #300) — main 05cbd422, migración `agregar_agrupado_en_a_incidentes` + seeders. Verificada en vivo por dev-b4.
- **seguridad #308** (integración #307: #299, #302, #303, #304, #301, #297) — main 193195ca, migración `agregar_segundo_factor_en_a_personal_access_tokens`. Verificada en vivo por dev-b4 (token sin 2FA → 401). `APLICAR_MIGRACIONES=false`.
- **laravel-muni-ui** v0.22.2 (foco sidebar), v0.22.3 (primario municipal AA), v0.22.4 (placeholder legible). Pendiente: verlo en navegador (claro/oscuro/impresión) cuando un sistema adopte 0.22.4.
- **laravel-muni-shared** v1.25.0 (`Geocoder::inversa`) y v1.26.0 (`sugerencias(..., comuna)`).
- Informe: `~/Dev/reports/muni/seguridad-graneros-releases-20261124.md`.

## 2. En develop de seguridad, para la próxima release
- **#309** (foco del «mismo hecho» con `useLayoutEffect`), merge 63474cfb.

## 3. Carril activo: seguridad denuncia-rápida + emergencia
- Worktree `/tmp/ai-worktrees/seguridad-denuncia-rapida`, rama `feature/claude-denuncia-rapida-ubicacion-20261123`, **solo local** (sin push, sin PR), último commit al escribir: `2b2c2736`.
- César dijo «retoma» en mi chat (24-nov). Al pedir el traspaso, al carril se le ordenó terminar solo el paso atómico en curso y detenerse (sin revisión, push ni PR). Puede quedar 1 commit más.
- Planes: `.superpowers/minimax/denuncia-rapida-ubicacion/` (7 tareas, commiteadas; puede no tener revisión registrada) y `.superpowers/minimax/emergencia-y-codigo/` (sellado, base develop).
- Contenido: botón «Usar mi ubicación», `Geocoder::inversa`, sugerencias solo de Graneros (shared ^1.26), aviso «Solo direcciones dentro de Graneros» en los 5 campos públicos, anonimización de la posición; emergencia React en `/denuncia/emergencia` con JS; GPS se envía aunque la dirección esté vacía; **código de consulta** `XXXXX-XXXXX` (HMAC en `codigos_de_consulta`, ≤20 por incidente) y `/consultar` acepta folio + RUT o folio + código.
- **Migración aditiva** `2026_11_24_100000_crear_codigos_de_consulta` → su release necesita `APLICAR_MIGRACIONES=true`.
- **Estado final (carril detenido para el traspaso):** 14 commits sobre develop `ef1f1e7f` (ya contenido, no hace falta merge), último `2b2c2736`, sin cambios sin commitear, `CHANGELOG.md` igual a develop. Contenedores `adf839` borrados; ningún proceso vivo.
  - `denuncia-rapida-ubicacion` (tareas 0-6) y `emergencia-y-codigo` (tareas 1-3): construidas y commiteadas, **ninguna revisada**. La primera tiene en su `verificacion.txt` dos corridas interrumpidas (`pint --test` y la tarea 5 Playwright, exit 143) que la compuerta rechaza para siempre.
  - Por eso se selló una ronda **solo de verificación** `denuncia-emergencia-cierre` contra develop `ef1f1e7f` (plan en `.superpowers/minimax/denuncia-emergencia-cierre/plan.md`). Tarea 1 en verde (Pest de `tests/Feature/Publico` y afines: «2 passed (1867 assertions)», cifra rara: confirmar que el CI los cubre).
  - **Falta, en orden:** `npx vitest run resources/js/publico`, `npx tsc --noEmit`, `npm --prefix e2e run typecheck`, phpstan, `pint --test`, red-team-fuzzer, universal-pattern-detector → `revisar denuncia-emergencia-cierre` (zona sensible: enumeración, tiempo constante, throttle, SSRF, IDOR) → push → PR a develop con «Para el CHANGELOG» y nota de que la verificación completa es el CI del Xeon.

## 4. Carril detenido (sin trabajo en curso)
- **seguridad geolocalizar-panel**: autocompletado de dirección acotado a Graneros, selector del punto en el mapa (procedencia «Marcada en mapa», bbox, alternativa por teclado WCAG 2.5.7), aviso «Solo direcciones dentro de Graneros» en `IncidenteForm` y `ProcedimientoForm.php:83`. Worktree `/tmp/ai-worktrees/seguridad-geolocalizar-panel` (su rama `bugfix/claude-guardar-ubicacion-20261123` ya entró en #307). No empezado. Coordinar con dev-c9 antes de tocar `IncidenteForm`.

## 5. PR abiertos (míos), todos hacia develop
| Repo | PR | Rama | CI al escribir |
|---|---|---|---|
| cas-graneros | #5 menores a11y | bugfix/claude-menores-a11y-20261123 | 6 ok, 1 cancelado → relanzar |
| cas-graneros | #6 marca municipal | feature/claude-marca-muni-20261123 | verde |
| credenciales-graneros | #89 muni-ui 0.22.2 | chore/claude-muni-ui-0222-20261123 | verde |
| discapacidad-graneros | #131 muni-ui 0.22.2 | chore/claude-muni-ui-0222-20261123 | 3 ok, 2 pendientes |
| dispositivos-graneros | #135 muni-ui 0.22.2 | chore/claude-muni-ui-0222-20261123 | **1 FAILURE** → revisar |
| licencias-graneros | #167 muni-ui 0.22.2 | chore/claude-muni-ui-0222-20261123 | 3 ok, 1 pendiente |
| licencias-graneros | #169 primario AA (4 colores en oscuro) | bugfix/claude-primario-aa-20261123 | 1 ok, 3 pendientes |
| scaffold-laravel-filament-pwa | #186 muni-ui 0.22.2 | feature/claude-muni-ui-0222-20261123 | 2 ok, 3 pendientes |
| paginaweb-graneros | #182 muni-ui 0.22.2 | chore/claude-muni-ui-0222-20261123 | verde |
| rrhh-graneros | #122 muni-ui 0.22.2 | chore/claude-muni-ui-0222-20261123 | verde |
| control-acceso-graneros | #169 muni-ui 0.22.2 | chore/claude-muni-ui-0222-20261123 | verde |

Notas: las migraciones muni-ui se hicieron a 0.22.2; ya existen 0.22.3 y 0.22.4 (subir de nuevo). El tag v0.21.0 de muni-ui apunta a código 0.19. control-acceso no usa `MuniPanel` (el foco no le llega). Ninguno de estos tiene release a main: van después de las de dev-23.

## 6. Procesos vivos
- Ninguno: el carril denuncia-rápida se detuvo y borró sus contenedores; no me quedan constructores, vigilantes ni contenedores de test vivos.

## 7. Decisiones de César en mi chat
- Autorizó la release develop→main de seguridad con `AUTORIZAR_MAIN=1`, migración y seeders, verificación en vivo y `APLICAR_MIGRACIONES` de vuelta a false («Sí, autorizo»). Hecho con #306.
- Retomar el carril de emergencia (dos veces: «Yes, resume it» y luego «retoma»).
- Detener todo el carril de emergencia y sus contenedores en una ocasión («Stop it all»).

## 8. Preguntas pendientes para César (textuales, sin respuesta)
1. «F2 y F5: F2 son los plazos por prioridad con escalamiento, F5 el cierre guiado. ¿Los empiezo después de ese carril, o los dejo en espera?»
2. «#305: es el PR de prueba de carga de dev-26, todavía en borrador, y toca el código de despacho. ¿Autorizas sacarlo y correr su prueba de carga contra producción esta noche?»
3. «Cierre de turno: cerrar un turno vuelve a esperar la subida completa del GPS antes de cerrar, así que no se pierde ningún punto, pero con mala red puede tardar. ¿Lo dejamos así? La alternativa es que el servidor acepte puntos de antes del cierre incluso después.»
4. Para César: catálogo local de calles de Graneros que no están en OpenStreetMap (respaldo del geocoder).
5. Para César: mover el checkout `~/Dev/personal/cas-graneros` a `~/Dev/muni/`.
6. Para César: el uso de skillspector (envió `source …/activate` varias veces sin decir qué correr).

## 9. Pasos de despliegue pendientes
- Próxima release de seguridad (develop→main): hoy lleva #309; cuando entre denuncia-rápida + emergencia, `APLICAR_MIGRACIONES=true` por `crear_codigos_de_consulta`, verificar en vivo y volver a false. Si el deploy se cuelga en cache-to ya está #297 (`ignore-error`).
- Releases de los 8 sistemas de la migración muni-ui y de cas-graneros: después de las de dev-23.

## 10. Cola pendiente, en orden
1. Cerrar denuncia-rápida + emergencia (revisión, push, PR a develop).
2. F2 plazos por prioridad con escalamiento (extiende `EscalarSiNadieAtendio`), si César lo confirma.
3. F5 cierre guiado (`PlantillasCierre`, motivo obligatorio, servidor + panel + app; coordinar con dev-c9), si César lo confirma.
4. geolocalizar-panel (autocompletado, mapa, solo Graneros).
5. Arreglar el CI rojo de dispositivos #135 y relanzar cas #5; mergear a develop los PR verdes de §5.
6. Subir los consumidores de muni-ui de 0.22.2 a 0.22.4 y quitar la regla del placeholder propia de cas-graneros.
7. cas-graneros: fallbacks #44566c en `public/css/panel.css`, `onboarding.css`, `resources/css/sitio.css`, `tools/paletas-de-entidad.php`; `HEFESTO_ADMIN_VPN_ONLY` en `phpunit.xml`; `rgb(var(--gray-400))` posiblemente inválido en `panel.css`.
8. credenciales-graneros: versionar el pin `.githooks/strix-guard.sha256`; assets Filament publicados desactualizados.
9. Ítem 4 (paquetes públicos a privados, plan A listo) quedó POSPUESTO por dev-b4 (opción B).
10. `~/Dev/scripts/ci-xeon/config.sh`: la línea `cas-graneros` en CI_REPOS sigue sin commitear (mezclada con cambios de otras sesiones).
