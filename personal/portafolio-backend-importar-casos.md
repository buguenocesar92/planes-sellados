# portafolio-backend: importar-casos — aprobado (30-nov-2026)

**Estado:** aprobado en la ronda 2 (revisión 4). Rama `feature/importar-casos` (2 commits sobre `47088dd`, último
`5144738`), **solo en local** y sin integrar a `develop`.

## Qué quedó

- Comando `php artisan contenido:importar-casos <directorio>`: lee los `.md` de casos del sitio y los crea en el
  backend **siempre en borrador**. Completa el segundo idioma de un borrador; nunca publica ni sobrescribe texto.
- Lector propio de la cabecera (ocho claves fijas), sin dependencias nuevas.
- Un archivo mal formado, no UTF-8 o con campos demasiado largos se rechaza sin detener el lote, y la salida nunca
  muestra el cuerpo ni la ruta completa.

## Evidencia (corrida por el arquitecto sobre `5144738`)

- Suite completa: 943 pasan, 26 omitidos, 1 riesgoso, ninguno falla. PHPStan nivel 8 sin errores. Pint sin diferencias.
- Escáneres estáticos con `--base develop`: sin hallazgos altos. `composer.json` y `composer.lock` sin cambios.
- Prueba real: los dos casos actuales del sitio se importaron contra la base de pruebas (`creado` ×2) y la segunda
  pasada dio `omitido` ×2.

## Quién hizo qué

- Construyó Claude (sonnet). Revisó Claude: Fable la ronda 1 (encontró dos defectos reales: un archivo no UTF-8
  abortaba el lote y un error de base de datos imprimía el cuerpo), sonnet la ronda 2 (aprobó). Copilot sin cuota.
- Plan sellado sin crítica externa (DeepSeek sin saldo).

## Pendiente

- Importar de verdad los dos casos a la base de trabajo: lo hace el operador cuando el panel esté en uso. Ambos son
  borradores de relleno en el sitio.
- Observación del revisor: un borrador con resumen pero sin título ni cuerpo en un idioma vería su resumen reemplazado
  al completarse ese idioma.
- Subida bloqueada: igual que en `portafolio-backend-integracion-fase1.md`.
