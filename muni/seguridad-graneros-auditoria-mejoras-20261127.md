# Auditoría defensiva seguridad-graneros (27-nov-2026, Fable, solo lectura sobre origin/develop b5fd833b)

0 críticas, 0 altas, 2 medias, 4 bajas. Tests propuestos sin correr.

| # | Sev | Hallazgo | Dónde | Destino |
|---|---|---|---|---|
| M-1 | Media | Con un RUT conocido se recorren folios en /consultar y /vecino/vincular y se confirma que esa persona denunció (sin tope por RUT) | AppServiceProvider.php:656-667, BuscadorDeAviso.php:46-66 | Decisión César (el tope por RUT permite bloquear consultas de un RUT ajeno; salida de fondo: código de consulta en toda denuncia) |
| M-2 | Media | Tope de denuncia por RUT del cliente: 10 POST/h inválidos bloquean a un vecino concreto | AppServiceProvider.php:759-774 | Carril seg-tope-denuncia |
| B-1 | Baja | CSV histórico con dirección y coordenadas exactas, lo baja el operador | ExportarHistorico.php:50-68 | Decisión César (minimización Ley 21.719) |
| B-2 | Baja | AudioDeTerrenoPolicy no consulta AlcanceDeIncidentes (latente) | AudioDeTerrenoPolicy.php:61-68 | Carril seg-terreno-autorizar |
| B-3 | Baja | Oráculos de existencia de ids en API de terreno (validar antes de autorizar, binding implícito, exists:) | PatrulleroController.php:497-540, AudioController.php:45-80, ProcedimientoController.php:73 | Carril seg-terreno-autorizar |
| B-4 | Baja | Escrituras en activity_log sin autenticar o sin tope (cámaras token malo, login fallido, audio/descartado) | CamaraController.php:243-249, AppServiceProvider.php:669,844-850, AudioController.php:209-241 | Carril seg-bitacora-ruido |

Sin revisar: Filament recurso por recurso, paquetes compartidos (mfa, shared/Geocoder, muni-ui), PWA del vecino, TokenTerreno/huella/atestación, público (ubicación, emergencia, fotos de denuncia), consola (datos de ficha/buscador), proxies de confianza en producción, retención tabla por tabla.
Detalle completo (vectores y tests): transcripción del agente del 27-nov.
