# Verificación de accesibilidad: formulario público de inscripción (hotfix)

Worktree: `/home/cesar/Dev/muni/.worktrees/vp-hotfix-formulario-20261106/app` (HEAD f1f6937). Fecha: 2026-11-06.
Método: Playwright (playwright-core 1.64.1, Chromium) contra build local con `PUBLIC_USAR_EMULADORES=true` servido desde un directorio temporal, emulador Firestore en 127.0.0.1:8661 bajo `flock`, config temporal fuera del repo. axe-core 4.14.0. Capturas en `capturas-hotfix/` (84 archivos). No se tocó el repo (git status limpio), ni `ferias-demo-firebase`, ni el puerto 8380. Todo apagado al terminar (puertos 8661/9661/4661/4671/5681 libres).

Espejos sembrados: `form-basico`, `form-dinamico`, `form-futuro` (abreEn como string ISO, ver hallazgo M2) y `form-futuro-ts` (abreEn como Timestamp, extra).

## Resultado global
Sin hallazgos bloqueantes. El hotfix cumple lo pedido en contraste, teclado, foco, errores asociados, aviso de Graneros, preguntas obligatorias, fecha es-CL y reduced-motion. Hay 3 hallazgos mayores/menores de manejo de errores y compatibilidad.

## Hallazgos

| # | Hallazgo | Criterio WCAG 2.2 | archivo:línea | Severidad |
|---|---|---|---|---|
| M1 | Un 422 `{codigo:"comuna_no_permitida"}` sin `errores` cae en el aviso genérico "No pudimos enviar tu inscripción". Sin `mensaje` dice "Intenta de nuevo en unos minutos." (engañoso: reintentar no sirve) y agrega "Si el problema sigue…". No enlaza ni marca el campo comuna. Verificado ejecutando `clasificarRespuesta` en Node (la rama API no es alcanzable con emuladores, ver "No verificado"). | 3.3.1 Identificación de errores; 3.3.3 Sugerencias ante errores | `app/src/lib/respuestaInscripcion.js:84-89` (el 422 solo se trata como campos si trae `errores`, línea 43) | Mayor |
| M2 | `abreEn`/`cierraEn` solo se aceptan como string ISO; un Timestamp (lo que describía el encargo) hace `leerConfigFormulario` devolver null y el vecino ve "Las inscripciones para esta feria no están abiertas." sin fecha (observado con `form-futuro-ts`). Falla cerrada correcta, pero el mensaje no explica y depende de qué escriba el espejo. Confirmar el formato real del escritor del espejo (no está en este repo). | 3.3.1 / 3.3.3 (información útil al usuario) | `app/src/lib/configFormulario.js:140-146` | Mayor (por riesgo de formato) |
| m1 | Al elegir Graneros aparece el error del campo y, además, el resumen `role="alert"` "Revisa estos datos" se inserta ARRIBA del formulario sin quitar el foco del combobox: anuncia bien, pero empuja el formulario hacia abajo mientras la persona escribe (salto de layout). El `<p>` de error del campo no es región viva (el anuncio depende del resumen). | 4.1.3 Mensajes de estado (cumple por el alert); 3.2.2 (cambio inesperado, menor) | `app/src/components/FormularioInscripcion.jsx:456-465` (cambiarComuna) y `:718-725` (avisoVisible) | Menor |
| m2 | "Aviso de privacidad" (`<summary>`) mide 20 px de alto; los enlaces de reCAPTCHA 24 px (en línea, exentos). Cumple 2.5.8 AA por espaciado, pero no llega a 44 px de terreno. En escritorio la fila del consentimiento mide 40 px de alto. | 2.5.8 Tamaño del objetivo (mínimo): cumple; 44 px es criterio interno | `FormularioInscripcion.jsx:969` | Menor |
| m3 | Modo oscuro: borde de campos `#64748b` sobre `#1e293b` = 3.07:1 (pasa 3:1 por 0,07; sin margen). | 1.4.11 Contraste no textual | `FormularioInscripcion.jsx:75` (`dark:border-slate-500`) | Menor |
| m4 | Preguntas obligatorias solo con texto "(obligatorio)" y `required` en texto/select; los radios sí/no obligatorios no llevan `required`/`aria-required` (el grupo lo comunica solo el texto de la leyenda). Suficiente para WCAG, mejorable para lectores de pantalla. | 3.3.2 Etiquetas o instrucciones (cumple), 1.3.1 | `FormularioInscripcion.jsx:172-205` | Menor |
| m5 | Botón en oscuro: el estado hover es idéntico al reposo (`dark:hover:bg-primario-claro` = fondo base). No es falla WCAG, pero el hover no da retroalimentación. | (buena práctica) | `FormularioInscripcion.jsx:1043` | Menor |
| m6 | Las capturas `fullPage` salen cortadas a 800 px con blanco debajo por `html/body {height:100%}` + `overflow-x:hidden` globales; el contenido sí se ve al desplazar (capturas por foco lo confirman). No afecta a usuarios, pero impide capturas de página completa y vale revisar si el embebido en iframe recorta. | (técnico) | `app/src/layouts/Layout.astro:72-86` | Menor |

## Lo que sí cumple (con evidencia)
- axe-core (wcag2a/2aa/21a/21aa/22aa + best-practice): 0 violaciones y 0 incompletas en las 12 combinaciones (3 formularios x 2 tamaños x 2 esquemas), 42 reglas aprobadas en form-dinamico.
- Sin scroll horizontal en 1280, 390 ni 320 px (reflow 1.4.10); con texto a 200 %, sin desborde. Sin elementos fixed/sticky (foco nunca tapado: `tapado=false` en cada parada).
- `lang="es"`, `<title>`, un `<h1>`, un `<main>`.

## Contraste medido (valores reales)
Texto, calculado sobre todos los nodos visibles (compuesto con alfa): 0 fallos en las 12 combinaciones. Mínimos: claro 6.70:1, oscuro 5.71:1 (form-futuro: 14.63 / 13.35).
Medición por píxel sobre captura de elemento (texto/fondo):
- Claro: etiqueta/valor 17.85; ayuda `#475569`/blanco 7.58; error `#b91c1c`/blanco 6.47; resumen de error `#000`/`#fef2f2` 19.2; placeholder `#64748b`/blanco 4.76; botón blanco/`#1d4ed8` 6.70 (hover 5.30); enlace summary 6.70.
- Oscuro: ayuda `#94a3b8`/`#1e293b` 5.71; error `#fca5a5`/`#1e293b` 7.71; resumen `#fee2e2`/`#450a0a` 13.22; botón `#0f172a`/`#60a5fa` 7.02; summary `#60a5fa` 5.75.
- Combobox abierto: opción normal claro 17.85 / oscuro 13.35; opción activa/hover claro 16.30 / oscuro 9.45; borde de lista 2px `#64748b` (4.76 claro, 3.07 oscuro). La opción activa además va en negrita y subrayada (no solo color).
- Anillo de foco: claro `#2563eb` vs blanco 5.17; oscuro `#60a5fa` vs `#1e293b` 5.75; botón con offset blanco + anillo 4px.
- Bordes de campos: claro 4.76; oscuro 3.07 (ver m3). Ningún borde de control < 3:1 en el cálculo por estilos.

## Recorrido por teclado (form-dinamico escritorio claro/oscuro y móvil oscuro; form-basico móvil claro)
Tab recorre en orden lógico, 16 paradas en dinámico (nombre, RUT, celular, correo, género, giro, comuna, producto, metros, radio sí/no [una parada], turno, consentimiento, resumen privacidad, 2 enlaces reCAPTCHA, enviar) y 13 en básico (con edad); el 17.º Tab sale del documento (sin trampa). El honeypot (`tabIndex=-1`, aria-hidden) no recibe foco. Cada parada: `:focus-visible` verdadero, indicador distinto del reposo, nombre accesible real del árbol AX (p. ej. "Comuna donde vives (obligatorio)", descripción con la ayuda), no tapado. Campos con anillo `ring-2` (claro `#2563eb`, oscuro `#60a5fa`); summary y enlaces con el contorno nativo del navegador.
Combobox de comunas: al escribir "Ran" `aria-expanded=true`, 8 resultados anunciados por `role=status` ("8 comunas encontradas."); ArrowDown x2 activa `comunaOrigen-opcion-16206` vía `aria-activedescendant`; Esc con lista abierta cierra y conserva el texto; Esc con lista cerrada vacía el campo (patrón APG); Enter elige "Rancagua" y cierra; tipo "Graneros" + Enter o escrito a mano muestra el aviso "La inscripción es solo para personas que no viven en Graneros." antes de enviar, con `aria-invalid=true` y `aria-describedby="comunaOrigen-error comunaOrigen-ayuda"`; elegir Rancagua lo limpia. Mismo comportamiento en las 6 variantes probadas.
Envío vacío: el foco pasa al resumen `role=alert` ("Revisa estos datos") con 9 enlaces; Enter en un enlace lleva el foco al campo (nombre) o al primer radio (¿Traes toldo?). Cada campo inválido tiene `aria-invalid` y `aria-describedby` a un `<p id=…-error>` existente con texto; 0 errores sin asociar. Corregir un campo limpia su error. Metros=99: "Ingresa un número entre 0 y 12.".

## Cuatro estados interactivos (botón, input, select, checkbox, summary, enlace; claro y oscuro)
Capturas `estado-<control>-<reposo|hover|foco|activo>-<claro|oscuro>.png`. Reposo/hover/foco/activo medidos: contraste sobre el píxel >= 4.5:1 en texto de todos los estados (botón claro 6.70 / 5.30 hover; oscuro 7.02). Foco del botón: doble anillo (offset blanco + `#2563eb` / `#60a5fa`). Deshabilitado: opacidad 0.7 (texto blanco/`#1d4ed8` sobre blanco mezclado, no medido por píxel).

## Otros criterios pedidos
- Preguntas obligatorias: "¿Qué vas a vender? (obligatorio)", "¿Traes toldo? (obligatorio)" (fieldset+legend); opcionales (metros, turno) sin marca. `edad` ausente y `género` presente según `camposOpcionales`; el aviso de privacidad "Datos tratados" refleja lo configurado.
- "Aún no abre": `form-futuro` muestra "Abren el 9 de noviembre de 2026 a las 18:41." == `Intl es-CL America/Santiago` de `2026-11-09T21:41:56Z`. Contraste 14.63:1.
- `prefers-reduced-motion: reduce`: transiciones de 0.2 s en campos/botón pasan a 0.00001 s en todos los elementos (regla global `global.css:103-112`); sin animaciones CSS; `scroll-behavior:auto`.
- Área táctil: ningún objetivo < 24x24 salvo `summary` en alto (20 px, exento por espaciado). Radios/checkbox de 24x24 con fila de 44 px (radios) o 40 px (consentimiento en escritorio).
- Error de comuna: z-20 sobre la lista z-10; `elementFromPoint` confirma que no queda tapado.

## No verificado (lagunas)
- Rama de la API (`PUBLIC_API_FERIAS_URL`, 201 y 422 `comuna_no_permitida`): con `PUBLIC_USAR_EMULADORES=true` y sin token de App Check el envío va directo a Firestore, así que no se puede interceptar. Solo análisis estático y ejecución del clasificador en Node (M1).
- Pantalla de éxito: el envío válido en el emulador fue rechazado por reglas (`ferias/{id}/inscripciones`) y mostró el aviso general "entorno local" con foco en el alert; no se vio ni midió la pantalla de éxito.
- Capturas de página completa truncadas a 800 px (m6); la parte baja del formulario está cubierta por las capturas de foco del recorrido (viewport) y por los clips de estado, solo en `form-dinamico` escritorio claro para el recorrido con fotos.
- Lector de pantalla real: no se probó; solo árbol de accesibilidad (CDP) y atributos ARIA.
- Embebido en iframe de la web municipal (`?tema=municipal&modo=…`): no probado.
- Contraste del botón deshabilitado, del placeholder en oscuro por píxel y de hover en táctil: no medidos por píxel.
- Observación fuera de alcance: `firestore.rules` (líneas 1077-1080) limita las claves del espejo a una lista que no incluye `camposOpcionales`, `preguntas`, `abreEn`, `sinFeria` ni `comunasExcluidas`; la escritura desde el panel con esas claves sería rechazada (la siembra con REST admin la salta). Confirmar quién escribe el espejo.

## Archivos
Capturas: `/home/cesar/Dev/reports/muni/ferias-20261106/capturas-hotfix/` (`form-<id>-<escritorio|movil>-<claro|oscuro>.png` x12, `combobox-abierto-*`, `graneros-aviso-*`, `errores-*`, `estado-*`, `teclado-*/`, `form-futuro-ts-*`, `form-dinamico-320x568-claro.png`, `envio-valido-*`).
Datos crudos y scripts (temporales, fuera del repo): `/tmp/claude-1000/-home-cesar-Dev/bd58fdb8-ea63-44b7-96c5-5141008d42a9/scratchpad/w/`.
