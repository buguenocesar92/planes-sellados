# Rediseño del sitio público: lo que Hefesto ya construye

Fecha: 2026-11-29 · Rama: `feature/rediseno-sitio` (desde `origin/develop`) · Orden:
`~/Dev/reports/personal/orden-portal-hefesto-20261129.md`

## 1. Qué se pidió y qué se encontró

César pidió corregir cinco defectos visibles en una captura del sitio y mostrar lo que Hefesto ya
construye: productos reales con estado honesto, el camino de la idea a producción y ARCOP / Ley 21.719
como oferta destacada.

Dos hallazgos cambian el alcance. Los dos están medidos, no supuestos.

**1.1 La captura no es de este repositorio.** El sitio publicado en `hefesto-studio.cl` sale de
`hefesto-studio-docker` (Astro, Cloudflare Pages): carga `unified.css`, `kraftdo-feature.css`,
`ecosystem.css` y tiene secciones que este portal no tiene (`plantillas`, `ecosistema`, `cotizador`).
`hefesto-portal` es la versión Laravel que lo va a reemplazar y hoy no está publicada en ningún dominio
que yo haya podido encontrar. La orden nombra este repositorio, su archivo de textos y su test, así que
el trabajo se hace acá; lo que César ve hoy en producción no cambia hasta que el portal reemplace al
sitio estático o se decida llevar estos cambios allá (pregunta 7.1).

**1.2 De los cinco defectos, cuatro son de la captura y uno es real.** Medido con Playwright a 1440 y
390 px, en claro y oscuro, recorriendo la página entera antes de medir:

| Defecto de la orden | Sitio publicado | Este portal | Veredicto |
|---|---|---|---|
| Bloque «IA aplicada al desarrollo» duplicado | 1 bloque en el DOM | 1 bloque | De la captura (costura de la página completa) |
| «Buenas preguntas. Respuestas claras.» cortado y superpuesto | título de 206 px para 2 líneas, sin solape | igual | De la captura |
| Tarjetas 05–08 de herramientas atenuadas y pisadas | opacidad 1, sin solape | opacidad 1, sin solape, sin desborde | Atenuadas: **real** (ver abajo). Pisadas: de la captura |
| Fila superior de «conectar» cortada | 6 tarjetas completas | 6 tarjetas completas | De la captura |
| Texto gris pequeño con poco contraste | sin medir (otro repo) | 0 textos bajo 4,5:1 (3:1 en texto grande) en los cuatro casos | No se reproduce acá |

Lo real: sin recorrer la página, **31 de 31** elementos `.reveal` están atenuados. La entrada por scroll
(`animation-timeline: view()`, `resources/css/sitio/studio.css:1462-1469`) parte de `opacity: 0.2`
(`studio.css:1501-1504`), así que todo lo que aún no entró al visor se ve apagado. Eso es lo que
retrata una captura de página completa, lo que sale al imprimir y lo que ve quien salta con un ancla.
Además, mientras un bloque entra, su texto pasa por contrastes menores a 4,5:1.

## 2. Objetivos

1. Que nada del sitio se vea atenuado por estar fuera del visor.
2. Sección **Productos**: los ocho sistemas del núcleo, cada uno con su estado dicho en texto.
3. Sección **De la idea a producción**: tres etapas y lo que ya existe para sostenerlas.
4. **ARCOP / Ley 21.719** como oferta destacada.
5. Dejar las capturas de la rama y parar para que César revise.

No son objetivos: fusionar a `main`, tocar `hefesto-studio-docker`, cambiar la mención de KraftDo,
cambiar planes o precios, agregar páginas o URLs nuevas, agregar JavaScript.

Lo que haría fracasar el trabajo aunque «funcione»: un estado inflado («en producción» sin despliegue
verificado), una cifra o promesa que no se pueda sostener, o cualquier frase que sugiera que contratar
a Hefesto deja a alguien en cumplimiento de la ley.

## 3. Restricciones (ya decididas en el repo)

- Landing en Blade, completa sin JavaScript, sin sesión, sin formularios ni `<dialog>`, cacheable e
  igual para todos (`.ai/rules/sitio-publico.md`).
- Textos en `lang/es/sitio.php` y `lang/en/sitio.php` con las mismas claves (`SitioStudioTest`).
- Colores solo desde `--hs-*`; ningún hex en vistas ni utilidades. Un solo `<h1>`.
- WCAG 2.2 AA: contraste 4,5:1 texto y 3:1 UI en claro y oscuro, el color nunca como único portador,
  movimiento solo con `prefers-reduced-motion: no-preference`.
- Las llamadas a la acción usan `<x-sitio.consulta>`, que respeta el candado legal L19.

## 4. Enfoques considerados

**A. Secciones nuevas en la portada, con textos en `lang` y estados en `config` (elegido).** Sigue el
patrón de las diez secciones actuales (un parcial por sección), no agrega rutas ni cambia el caché, y
el estado de cada producto queda en una línea de configuración que César puede corregir sin tocar
vistas ni traducciones.

**B. Página propia `/productos`.** Daría una URL indexable por producto, pero la orden pide que el
sitio *muestre* lo que se construye, y la portada es lo que se ve. Agrega ruta, sitemap, `hreflang` y
caché para un contenido que hoy cabe en una sección. Se puede hacer después, cuando haya fichas con
capturas reales.

**C. Productos desde la base de datos, editables en el panel Filament.** Evita un despliegue para
cambiar un estado, pero convierte la portada en dependiente de la base (hoy solo depende del registro
para los planes) y agrega modelo, migración, recurso y permisos por ocho filas que cambian pocas veces
al año. Descartado por desproporcionado.

## 5. Diseño

### 5.1 Entradas por scroll sin atenuar

`@keyframes hs-aparecer` deja de animar `opacity`: solo desplaza (`translateY(32px)` → `0`). El efecto
a la vista se conserva y nada queda apagado fuera del visor. Se actualizan el comentario de
`e2e/tests/sitio.spec.ts` y la línea de `.ai/rules/sitio-publico.md` que describen la opacidad parcial.

### 5.2 Productos (`#productos`, después de Plataforma)

Ocho tarjetas en una lista. Cada una: nombre, para qué sirve en una frase, a quién le sirve y el
estado. El estado se escribe («Estado: Piloto») y lleva además un signo distinto por estado, así no
depende del color.

Los textos van en `sitio.productos` (ambos idiomas). El estado de cada producto va en
`config('sitio.productos')`, un mapa `clave => estado` con tres valores: `produccion`, `piloto`,
`desarrollo`. El orden del mapa es el orden en pantalla.

**Estados propuestos.** Las fichas de la bóveda traen un campo `estado` derivado que no es confiable
(marca «producción» a Recordatorios, cuyo README dice que está detenido antes del despliegue). Usé los
README de cada repo y **no marqué ninguno «En producción», porque no pude verificar un despliegue
público de ninguno**. César sube los que correspondan (pregunta 7.2).

| Clave | Nombre | Qué es (fuente: README del repo) | Estado propuesto |
|---|---|---|---|
| `calify` | Calify | Aplicación instalable de hábitos y bienestar: registros, álbum cifrado, respiración y audios. No es un sistema clínico | En desarrollo (demo local) |
| `ordenia` | Ordenia | Notas, tareas, eventos y compras en un panel; también se anotan por WhatsApp | Piloto |
| `recordatorios` | Recordatorios | Avisa con anticipación cuándo vence una obligación periódica (contribuciones, permiso de circulación, SOAP, patente). No es un servicio del Estado | En desarrollo (detenido antes del despliegue) |
| `signudoc` | Signudoc | Firma electrónica de documentos con certificado de auditoría. Basado en SignuDoc, de código abierto | Piloto |
| `arcop` | Panel ARCOP | Recibir y resolver con fundamento las solicitudes de derechos de la Ley 21.719 | Piloto |
| `pos` | POS | Punto de venta para almacenes, sincronizado con Odoo | Piloto (botillería) |
| `cotizador` | Cotizador | Cotizaciones con alcance y precio antes de empezar un proyecto. **Descripción inferida del nombre**: el README del repo es el de la plantilla y no dice qué hace; César la corrige | En desarrollo |
| `leadfinder` | Public Lead Finder | Encuentra negocios y reúne sus datos comerciales publicados, cada dato con su fuente | Piloto |

### 5.3 ARCOP / Ley 21.719 (`#arcop`, después de Productos)

Una banda destacada: qué resuelve el panel (recibir la solicitud, verificar a quien la hace, responder
con fundamento dentro de plazo, dejar trazabilidad), la fecha («La Ley N° 21.719 rige desde el 1 de
diciembre de 2026»), el enlace a la política de privacidad y la llamada a la acción del Estudio.

Cierra con una nota fija: es una herramienta técnica; el cumplimiento depende también de decisiones
legales y organizativas de cada empresa, y Hefesto no certifica ni garantiza cumplimiento.

### 5.4 De la idea a producción (`#camino`, después de Proceso)

Tres etapas numeradas: **Requerimientos** (se escribe qué se va a construir y se valida antes de
programar), **MVP** (una primera versión con lo esencial, en un entorno de prueba) y **Graduación a
producción** (pasa a operar con respaldo, monitoreo y dominio propio).

Debajo, «Lo que ya existe», siete piezas, cada una en una frase y sin cifras: plantilla de sistemas
(scaffold), Studio para armar el MVP, CI/CD propio, revisiones de seguridad automáticas en cada cambio,
accesibilidad con referencia WCAG 2.2 AA, respaldos cifrados y monitoreo.

### 5.5 Orden y navegación

Portada: inicio, plataforma, **productos**, **arcop**, proyectos, estudio, proceso, **camino**,
experiencia, integraciones, novedades, planes, preguntas, contacto. Las etiquetas numeradas de sección
se renumeran en orden y sin repetir (hoy hay «04», «04.1» y «04.2» escritas a mano). La cabecera suma
el enlace «Productos» a `/#productos`.

## 6. Lo que queda a quien construye

Estilos de las tarjetas y bandas nuevas (con las clases y tokens existentes: `.stack-card`,
`.plans-heading`, `.section-label`), la traducción al inglés de los textos y los signos de estado.
Sin dependencias nuevas.

## 6.1 Modelo freemium y Lead Finder (decisiones del 29-nov tarde)

César decidió después de este diseño que «Rescatar mi sitio» entra con un nivel gratis y que Lead Finder pasa a ser el
embudo de Hefesto (R11). Ninguna de las dos cosas cambia lo que construye esta rama:

- Esta rama no muestra precios ni anuncia el nivel gratis: su página pública (`/rescatar-mi-sitio`) pertenece al spec
  `2026-11-29-rescatar-mi-sitio-portal-design.md` y se anuncia cuando exista, no antes.
- La tarjeta «Public Lead Finder» se mantiene porque la orden original la pide, pero con R11 deja de ser un producto
  que se ofrece a clientes y pasa a ser una herramienta interna. Sacarla es borrar una línea de
  `config('sitio.productos')` y su texto (pregunta 7.4).

## 7. Preguntas para César

1. **¿Dónde quieres ver esto publicado?** El dominio muestra `hefesto-studio-docker`, no este portal.
   Opciones: esperar a que el portal lo reemplace, o llevar estas tres secciones también al sitio
   estático. No toqué ese repo.
2. **Estados de los productos.** No marqué ninguno «En producción». Dime cuáles lo están de verdad.
3. **KraftDo como «primer cliente».** Está en el sitio publicado (`hefesto-studio-docker`): «Conoce
   KraftDo, nuestro primer cliente y proyecto a medida», «HEFESTO × KraftDo». En este portal no
   aparece como cliente, pero sí como razón social: `config/asistente/faq.yml:18` («Hefesto es el
   servicio de KraftDo SpA»), `resources/asistente/sistema.md:2` y los borradores legales. No cambié
   nada: ¿qué nombre y qué razón social van?
4. **Signudoc y Public Lead Finder en un sitio público.** Signudoc es un derivado de un proyecto de
   código abierto de terceros y lo digo en la tarjeta. Lead Finder reúne datos de contacto de negocios
   y puede enviar correo: mostrarlo como producto invita preguntas sobre la Ley 21.719 y el correo no
   solicitado. ¿Va como producto o se queda como herramienta interna?
