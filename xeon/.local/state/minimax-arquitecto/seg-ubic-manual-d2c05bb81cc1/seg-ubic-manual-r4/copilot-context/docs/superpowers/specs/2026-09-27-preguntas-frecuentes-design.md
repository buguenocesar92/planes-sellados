# Preguntas frecuentes públicas — a quién llamar

- **Fecha:** 2026-09-27
- **Origen:** backlog `docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md:147`
  («Preguntas frecuentes: qué atiende Seguridad Municipal y qué va a Carabineros o la PDI,
  para derivar bien»).
- **Estado:** BORRADOR de contenido, pendiente de revisión por la Dirección de Seguridad
  Pública. El código y los tests están completos y verificados.

## Qué

Una página pública nueva, `/preguntas-frecuentes`, dentro del grupo `sitio` (Blade, sin
JavaScript, sin sesión, cacheable con las mismas cabeceras que la portada). Explica en
lenguaje simple y con tuteo a quién llamar: Seguridad Municipal (este sistema), Carabineros
(133), la PDI (134), Bomberos (132) o la ambulancia/SAMU (131). Usa `<details>`/`<summary>`
nativos para las preguntas, sin JavaScript.

## Por qué

El vecino que llega a la portada con apuro ve los teléfonos de emergencia, pero no siempre
sabe si lo que le pasa corresponde a Seguridad Municipal o a otro servicio. Confundirlo
cuesta tiempo de respuesta real. Esta página no reemplaza los números de emergencia: los
refuerza y aclara el límite de competencia de cada uno.

## Datos

Ninguno nuevo. La página no consulta la base ni la sesión — mismo patrón que
`PortadaController`. Los cuatro teléfonos que ya publica el sitio (133/132/131/1402) se
reutilizan tal cual; se agrega 134 (PDI), un número público ya conocido, sin inventar
ninguno nuevo. Todo lo que no está confirmado por la Dirección (alcance exacto de qué
atiende Seguridad Municipal, si hay un teléfono directo distinto del 1402, el detalle de
cuándo conviene la PDI en vez de Carabineros) queda marcado `[POR CONFIRMAR]` en el propio
texto, visible para quien lo lea.

## Permisos y privacidad

Página pública, sin autenticación, sin captar ningún dato del visitante (no hay formulario).
No aplica Ley 21.719 más allá de lo que ya cubre el sitio (sin cookies, sin tracking). No
requiere permiso de Filament/Shield: no es parte del panel.

## Accesibilidad

- `<details>`/`<summary>` nativos: sin JavaScript, con foco visible por la regla global
  `:focus-visible` del sitio y abre/cierra con Enter/Espacio de forma nativa.
- Contraste medido en navegador real (Playwright) en modo claro y oscuro, 390 px y 1440 px:
  igual que el resto de la superficie pública (`publico-accesibilidad.spec.ts`).
- Recorrido por teclado verificado en vivo: se encontró y corrigió un hallazgo real durante
  la verificación — enlaces `tel:`/`href` puestos DENTRO del texto de un `<details>` cerrado
  quedaban enfocables en Chromium (el contenido colapsado usa `content-visibility: hidden`,
  no `display: none`, así que conserva su caja) sin ninguna señal visual de foco mientras el
  acordeón está cerrado. Se resolvió sacando esos enlaces duplicados de dentro del contenido
  colapsado: los números ya son accionables en la grilla siempre visible de arriba, y el
  enlace a «Denunciar» ya está en la barra de navegación, siempre visible.
- Áreas táctiles ≥ 24×24 verificadas en el mismo spec.

## Qué toca

Ruta nueva en `routes/sitio.php` (grupo `sitio`, mismas cabeceras de caché y CSP que la
portada), controlador y vista nuevos, entrada en `config('sitio.rutas_indexables')` y en
`App\Support\Sitio\Sitemap::reiniciar()`, un enlace desde la portada y uno desde el pie.
