# venta-puestos / ferias-api — pendientes para César (23-nov, madrugada)

## Estado al 06:17
- **PR #144 EN PRODUCCIÓN** (release #146, main 515cb450, despliegue 45130475755 en verde). «No pudimos renovar tu sesión» está servido en ferias.municipalidadgraneros.cl y en ferias-graneros.web.app. main ya volvió a develop.
- **dep-pisos** (rama `feature/claude-dependencias-pisos-20261123`): el test `app/tests/unit/dependencias.test.js` exigía astro exacto 7.4.11 y por eso el PR #138 de Dependabot (astro 7.4.13) quedaba en rojo. Ahora exige piso de seguridad, versión fija sin rango y la misma major. PR #145 FUSIONADO en develop (04:40). Solo cambia un test, así que sale en el próximo release sin urgencia. Ya se pidió «@dependabot rebase» en #138.

## Pendiente que necesita a César
- Probar en vivo la exportación con contacto con el segundo factor vencido (app autenticadora y SMS): el diálogo nuevo pide contraseña + factor y reintenta una vez.
- **24-nov después de las 23:34:** correr «Ver antes» de invitar-rechazadas en seco y pasar los conteos; aplicar SOLO con tu ok.

## Hecho
- CI de venta-puestos y ferias-api-graneros: 100 % en el Xeon (`xeon-ci`). Solo los jobs propios de Dependabot quedan en GitHub (decisión tuya).
- PR #93 de Dependabot en ferias-api: fusionado.

## Notas
- Los planes de esta noche se sellaron sin crítica previa: Antigravity sin cuota, y muni-graneros no tiene Copilot.

## Incidente 03:15
- La cuota de la API de GitHub de muni-graneros (5000/h, compartida por el despachador del Xeon y todas las sesiones) llegó a 0. Mis vigilantes de #144 y #145 salieron sin fusionar nada. Los relancé a las 03:20 con sondeo cada 5 min, que tolera errores de la API. Si se repite, revisar qué sesión consume la cuota.
