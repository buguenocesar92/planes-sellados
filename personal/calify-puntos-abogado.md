# Calify: puntos `[REVISAR CÉSAR]` para cerrar con el abogado (6-dic-2026)

Fuente: `calify-fit-api` develop (27818583), `resources/legal/borradores/`. Se revisan junto con los 3 puntos del portal
(Ley 19.496 para pymes, limitación de responsabilidad y transferencias internacionales).

Calify no se abre a usuarios hasta cerrar estos puntos y tener respaldos con restauración real en Contabo.

## A. Para el abogado

| # | Documento:línea | Punto |
|---|---|---|
| A1 | terminos-servicio.md:59 | Ley 19.496: derecho a retracto en la contratación a distancia, información precontractual, cláusulas abusivas, renovación automática y limitación de responsabilidad. |
| A2 | politica-privacidad.md:24 | Datos de salud como datos sensibles. Los borradores citan el art. 2 de la Ley 19.628 marcado «NO VERIFICADO», y el consentimiento expreso va aparte, con un texto versionado. |
| A3 | politica-privacidad.md:58 | Medidas de seguridad (art. 14 quinquies) y aviso de vulneraciones (art. 14 sexies), ambos marcados «NO VERIFICADO». |
| A4 | politica-privacidad.md:33 | Edad mínima para usar Calify (datos de salud de menores). |
| A5 | terminos-servicio.md:15 | Si el descargo sobre el alcance de Calify frente a la atención de salud (acceptedDisclaimer) se incorpora a los términos. |
| A6 | politica-privacidad.md:34 (B5 nuevo, 6-dic) | Calorías por foto con IA: la foto de una comida es dato de salud (sensible). Base de licitud: consentimiento explícito, separado y revocable; validar su texto, que el retiro detenga el envío y qué pasa con lo ya enviado. Rol del proveedor de IA (encargado) y contrato de tratamiento: sin entrenamiento, plazo de retención del proveedor, borrado. |
| A7 | politica-privacidad.md:34 y :48 | Transferencia internacional al proveedor de IA (Ley 21.719, arts. 27-28, «NO VERIFICADO»): país, mecanismo (cláusulas tipo, adecuación o consentimiento) y si basta con declararlo en la política. El borrador no se publica hasta elegir y verificar el proveedor. |
| A8 | spec calorías por foto §12.1 | Transferencia internacional al proveedor de IA (amplía A7): qué garantía exige la ley si el país (EE. UU. u otro) no tiene nivel adecuado. Ningún proveedor procesa en Chile. |
| A9 | spec calorías por foto §12.2 | Si el proveedor de IA es encargado de tratamiento y qué contrato se exige (amplía A6). El módulo de privacidad trae `privacidad_encargados` sin usar. |
| A10 | spec calorías por foto §12.3 y politica-privacidad.md:34 | Si estimar calorías por IA es «decisión automatizada» o perfilamiento. La política dice hoy «sin decisiones automatizadas». |
| A11 | spec calorías por foto §12.4 | Si basta un consentimiento separado para que un tercero trate la foto, o se requiere otra base. |
| A12 | spec calorías por foto §12.5 | Si la retención del proveedor para detectar abusos (30 días en Anthropic y OpenAI si no hay ZDR) debe informarse como parte del deber de información. |
| A13 | spec calorías por foto §12.6 | Fotos en que aparecen terceros (caras): obligaciones respecto de esas personas. |
| A14 | spec Health Connect §10.1 | Si importar datos desde una fuente nueva (Health Connect / Salud) dentro de la misma categoría exige finalidad o consentimiento nuevos, o basta con publicar un texto nuevo de `calify-salud`. |
| A15 | spec Health Connect §10.2 | Si la lectura de los 30 días anteriores al permiso queda cubierta por un consentimiento dado después. |
| A16 | spec Health Connect §10.3 | Deber de información al escribir comidas hacia Health Connect (etapa 1b): otras apps autorizadas por la persona pueden leerlas. |
| A17 | terminos-servicio.md y politica-privacidad.md:33 (decisión de César, 9-dic) | Edad mínima: Calify exige declarar 18 años o más al registrarse (casilla obligatoria en los términos, sin verificación documental) y lo vuelve a pedir al activar la foto con IA. Validar si basta una declaración (sin verificar) para excluir a menores de un tratamiento de datos de salud, qué texto exige y qué hacer si se descubre una cuenta de un menor. Amplía A4. |

Specs (6-dic): `calify-fit-api` `docs/superpowers/specs/2026-12-06-calorias-por-foto-ia-design.md` y `calify-fit`
`docs/superpowers/specs/2026-12-06-health-connect-healthkit-design.md`.

## B. Decisiones de negocio (César)

| # | Documento:línea | Decisión |
|---|---|---|
| B1 | politica-privacidad.md:9 y terminos-servicio.md:10 | Qué persona jurídica es el responsable y presta Calify (razón social), y cuál es el correo de privacidad. |
| B2 | politica-privacidad.md:11 | El dominio público: hoy conviven calify.cesarbugueno.dev y calify.hefesto-studio.cl. |
| B3 | terminos-servicio.md:23 | Días de prueba (la configuración dice 14) y si se pide un medio de pago al inicio. |
| B4 | terminos-servicio.md:31 | Plazos de borrado y borrado de los respaldos. Ojo: César fijó 30 días de retención de respaldos para Hefesto (crypto-shredding, 6-dic). |
| B5 | politica-privacidad.md:34 | Si se activa el análisis de comidas con IA. Si se activa, hay que declarar el proveedor y la base de licitud. |

## C. Inconsistencias de producto (las corrige el equipo, no el abogado)

| # | Documento:línea | Inconsistencia | Dueño |
|---|---|---|---|
| C1 | politica-privacidad.md:30 | Qué cuentas quedan en cada modo: la app (privacyCopy.ts, LIVE_NOTICE) y la API dicen cosas distintas. | dev-2b |
| C2 | politica-privacidad.md:31 | La app dice que la foto de la comida viaja legible, pero la API rechaza la foto (MealController.php:25-41). | dev-2b |
| C3 | politica-privacidad.md:53 | La API permite exportar y eliminar la cuenta (/api/v1/me/export y DELETE /api/v1/me), pero la app no muestra esas opciones. Derechos del titular (Ley 21.719). | dev-2b |
| C4 | politica-privacidad.md:58 | No publicar la lista de medidas sin verificar que cada una esté activa en el servidor. | dev-71 y dev-2b |
