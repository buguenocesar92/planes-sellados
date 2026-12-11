# seguridad-graneros: integración 10

Rama `release/claude-integracion-10-20261124` hacia `develop`. Estado de verificación, veredictos y PR: ver el final.

## Incluidos
#331 (ya en develop), #305, #317, #322, #325, #330, #311, #310, #314, #318, #319, #323, #321, #324, #326, #329, #315 y el arreglo del test intermitente de ModoDemostracion.

Todos con APROBADO definitivo sobre el HEAD unido, salvo commits posteriores revisados a mano: #331 y #305 sólo recibieron merges limpios de develop; #310 y #311 sólo quitaron su línea del CHANGELOG; #324 se aprobó con un defecto que se corrige aquí.

## Excluidos
- #327: brecha de autorización en la búsqueda por patente; la corrige otro carril. Su migración, su comando y `INDICE_RUT_CLAVE` no van en esta release.
- #316: texto pendiente de Jurídica. #328: lo termina otro carril. #332 y #334: entran después. #312, #313, #295: fuera por instrucción.

## Correcciones hechas al integrar
- Folio: #324 leía `calles` antes del candado del contador y las creaciones simultáneas fallaban con 1020. La calle de un incidente nuevo se reconoce después del folio.
- Rastro: la evidencia del teléfono de reserva (#326) usa el candado del móvil de #325; tope de consultas por posición respetado.
- `laravel-muni-mfa` 1.26.3 (entra con #323): 1.26.2 no admite muni-ui 0.23. Diff `ccd1cd3..492e831`: CHANGELOG, restricción de composer y su test. No cambia autenticación.
- `laravel-muni-shared` 1.26.0 y `laravel-muni-ui` 0.23.0.
- `calle_id` se limpia al anonimizar por plazo y a pedido.
- Calles pasa al grupo de menú Configuración; isla de emergencia a `resources/js/emergencia.tsx`.
- La migración de códigos de consulta se renombró de 100000 a 180000 (fecha repetida; nunca se desplegó).

## Migraciones, en orden (todas aditivas; requieren APLICAR_MIGRACIONES=true)
1. `2026_11_24_100000_add_origen_a_calles`
2. `2026_11_24_110000_add_calle_id_a_incidentes`
3. `2026_11_24_120000_crear_avisos_de_proximidad`
4. `2026_11_24_150000_agregar_fuera_de_comuna_a_incidentes`
5. `2026_11_24_170000_agregar_estado_de_zona_a_turnos`
6. `2026_11_24_170100_agregar_precision_a_posiciones_vehiculo`
7. `2026_11_24_180000_crear_codigos_de_consulta`

## Variables
- `REPORTE_DIARIO_DESTINATARIOS`: vacía, el reporte no se envía.
- Con valor por defecto, opcionales: `DESPACHO_PROXIMIDAD_*`, `DESPACHO_ATRASADO_HORAS`, `DESPACHO_DOTACION_*`, `DESPACHO_BBOX_TERRENO_*`, `DESPACHO_GEOCERCA_*`, `GEOCODIFICACION_PUBLICA_POR_MINUTO`.

## Después del despliegue
- **PROHIBIDO correr `incidentes:reconocer-calles` en producción**, también con `--dry-run` como paso previo a correrlo. Brecha: devuelve la calle a incidentes de personas anonimizadas a pedido que siguen dentro del plazo, porque no queda marca que los distinga. Se habilita sólo tras el PR propio que excluya todo incidente cerrado sin contacto.
- `RolesSeeder` agrega permisos (Resumen de hoy, catálogo de calles): comprobar que el despliegue lo re-siembra.
- Horizon gana el supervisor `proximidad`: comprobar que el worker lo levanta y su memoria.
- Programados nuevos: `avisos:fuera-de-comuna` (cada 5 min) y `reportes:diario-jefatura` (07:00).
- No correr `carga:tiempo-real` en producción sin autorización explícita.
- Interruptores que nacen apagados: `aviso-por-proximidad`, `geocerca-de-terreno`, `dotacion-en-el-mapa`. Proximidad y geocerca, sólo con la APK nueva en la flota; geocerca, además, con las migraciones 5 y 6 aplicadas (`docs/DESPLIEGUE.md`).
- La release cambia código Android: requiere APK nueva.

## Pendientes
- Legal, no bloqueante de esta release: la anonimización no borra `direccion`, de la que se deduce la calle. Ya ocurría antes de #324. Decide César.
- PR propio: excluir del relleno los incidentes cerrados sin contacto, antes de habilitar el comando.
- `CLAUDE.md` dice 18 entradas de Vite y son 19.

## Unido después (25-nov tarde)
- #341 (`905a43e9` y luego `9ca8a9e3`, sólo tests en el segundo), develop `f7ae812d`, `f5a2886b` (#327 búsqueda global, #338 ingreso con huella) y `298c0a8b` (#343, #344). Por decisión del coordinador #327 entra por develop.
- Tests de reloj corregidos: `BarraDeFiltros` (cruzaba el minuto, #321) y `Emergencia.enter` (500 ms reales, preexistente). Eran el rojo de Vitest sin causa.
- Geocerca y proximidad exigen la app 1.3.10 / 10310 publicada para encenderse (guarda de versión); huella sigue en 1.3.9. La APK de esta release se etiqueta v1.3.10 o posterior.
- Guarda `NoConviveCon`: no se encienden a la vez `geocerca-de-terreno` e `ingreso-con-huella` (el ingreso con huella no revisa la geocerca). No cierra la carrera de dos encendidos simultáneos ni cubre `Feature::activate` directo. Arreglo de fondo especificado en `seguridad-huella-geocerca-spec.md` (PR propio).
- `tools/carga/tiempo-real/k6/vehiculos.js` reenvía el `channel_data` (Reverb rechazaba con 4009).
- Runbook en `docs/DESPLIEGUE.md`, «Paso puntual: release de integración 10»: 10 migraciones, permisos, `INDICE_RUT_CLAVE`, `incidentes:reconocer-calles` PROHIBIDO, filas de `features`, SQL que no se aplican a mano, dos ALTER que se miden antes.

## Verificación y veredictos
- Suite final sobre `179d0a1f`, todo exit 0: Pest Unit, Feature [A-I] (3946), [J-Z] (3521), concurrencia (36); Pint; PHPStan; tsc; Vitest 382 archivos; composer audit; red-team-fuzzer; universal-pattern-detector (0 ALTO). Después sólo cambiaron tests, README y docs: pruebas afectadas, DocumentacionAlDiaTest y concurrencia en 0.
- Veredictos: Claude opus, `revisar` ronda 1, APROBADO (se centró en la última tarea). Claude opus, revisión aparte de las conciliaciones desde `ccc9d303`, APROBADO, con dos notas del runbook ya incorporadas (`f38ae597`). Antigravity: PENDIENTE (sin cuota hasta ~2-dic); misma casa que Claude de todos modos.
- Límite declarado: el constructor marcó a mano como `RETIRADO` dos bloques rojos de un filtro mal escrito en `verificacion.txt` (exit originales intactos).
- Banco p95 (develop `dfb7be74`, #325 `78db97e9`, #341 `905a43e9`): 27 comparaciones del p95 sin regresión de más de 10 %; ningún 429 ni 500.


## Ronda 26-nov (Tareas 10 a 13, HEAD `a7e573a5`)
- El CI de `f38ae597` cortó el fragmento 1/2 tras el paso de accesibilidad: el paso «resto» del fragmento 1 nunca había corrido. En local dio 6 rojos, y 3 ya fallaban en `f38ae597`.
- Tarea 10: el foco de la barra lateral usa el velo translúcido y no el gris de Filament (el anillo lima medía 1,34:1). La consulta de folio se recorre en su orden real (folio, RUT, código, botón), con el RUT y con el código.
- Tarea 11: las pestañas Abiertos, Hoy y Sin ubicación muestran Patrulla, Confianza y Recibido. Abiertos es la pestaña por defecto y abría sin «Patrulla». Hay test Pest por pestaña.
- Tarea 12: los botones de ubicación de la denuncia usan `aria-disabled` y ya no pierden el foco mientras buscan (WCAG 2.4.3, viene de #329).
- Tarea 13: la barra declara `background-color` bajo su degradado (capturas idénticas). Las specs que buscan un folio limpian la búsqueda guardada en la sesión que comparten las pruebas.
- Local, todo en 0 sobre `a7e573a5`: los dos fragmentos de Playwright completos, Pest (por pestaña, AccesibilidadDelPanel, DocumentacionAlDia), Vitest, Pint, PHPStan, tsc, red-team-fuzzer y universal-pattern-detector.
- Veredicto: Claude opus, ronda 2, APROBADO. Copilot no revisó (sin cuota, 402). La segunda opinión de Codex queda pendiente; tiene cuota desde el 27-nov.
- CI de `a7e573a5`: pasan los dos Playwright y el resto. Pint + Pest falla en `composer audit` por los avisos de Symfony del 25-nov, que corrige otro carril. Pest no llegó a correr.
- 26-nov: develop `c5bb7450` (#350, symfony 8.1.12, solo `composer.lock`) unido con el merge `d88101e9`. En local en 0: composer validate, composer audit (sin avisos), DocumentacionAlDia, Unit, el subconjunto de correo/HTTP/serializador y PHPStan. Claude opus aprobó el merge. Push único hecho; el CI de `d88101e9` queda para el coordinador (encadenado de R2).
