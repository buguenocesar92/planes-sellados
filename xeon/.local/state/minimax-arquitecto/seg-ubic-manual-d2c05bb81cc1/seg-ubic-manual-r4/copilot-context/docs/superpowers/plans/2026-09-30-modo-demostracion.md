# Plan — Modo demostración (MVP)

Spec: `docs/superpowers/specs/2026-09-30-modo-demostracion-design.md`. Rama `feat/modo-demostracion`
(worktree `/home/cesar/Dev/seguridad-graneros-demo`). TDD estricto por tarea: test rojo →
implementación mínima → verde → commit. PHP con `tools/dev/test-aislado.sh demo <filtro>`; JS con
`npx vitest run resources/js/consola`.

## T1 — Interruptor y guarda de entorno

- `config/features.php`: `'modo-demostracion' => false` con comentario (nace apagado, sólo
  local/testing/demo).
- `app/Support/Demo/EntornoDeDemo.php`: `ENTORNOS = ['local', 'testing', 'demo']`;
  `permite(): bool` = entorno permitido && `Feature::active('modo-demostracion')`.
- Test `tests/Feature/Demo/EntornoDeDemoTest.php`: apagado → false; encendido en testing → true;
  encendido en production/staging → false. (`InterruptoresDeFeaturesTest` exige que alguien lo lea:
  lo lee `EntornoDeDemo`.)

## T2 — Extraer `DatosDeDemo` de `demo:turno`

- `app/Support/Demo/DatosDeDemo.php` con `MARCA`, `DOMINIO`, `CORREO_CENTRAL`, `usuario()`,
  `usuarios()`, `incidentes()`, `abrirTurno(int $n, float $lat, float $lng): Turno` y
  `limpiar(): ResultadoDeLimpieza` (`borrado: bool`, `errores: list<string>`, conteos).
- `SimuladorDeTurno` delega (constantes como alias para no romper referencias). Sin cambio de
  comportamiento: `SimuladorDeTurnoTest` entero en verde es el test de esta tarea, más
  `DatosDeDemoTest` (limpiar devuelve los conteos y se niega con un aviso real colgado).

## T3 — Recorrido por calles

- `app/Support/Demo/Polilinea.php::decodificar(string): list<array{0: float, 1: float}>` (Google,
  precisión 5). Test con el ejemplo canónico `_p~iF~ps|U_ulLnnqC_mqNvxq`@` →
  (38.5,-120.2),(40.7,-120.95),(43.252,-126.453).
- `app/Support/Demo/RecorridoPorCalles.php::puntos(desde, hasta, máximo = 12)`: `OsrmRuta` →
  decodifica → muestrea (siempre incluye el destino). Si `OsrmRuta` lanza: interpolación recta.
  Tests con `Http::fake` (ruta OK y 500).

## T4 — Ejecutor y guion (a)

- `PasoDeDemo`, `ContextoDeDemo`, `Guion`, `CatalogoDeGuiones`, `DirectorDeDemo`
  (`estado()`, `iniciar(clave, User)`, `avanzar(User)`, `detener(User)`), excepciones
  `DemoOcupada` (409) y `DemoNoIniciada`.
- `Guiones\DenunciaDePuntaAPunta` (9 pasos del spec §4).
- Test `DirectorDeDemoTest`: iniciar + avanzar hasta `terminado` → incidente `[DEMO]` Resuelto,
  desenlace Resuelto, nota `[DEMO]`, asignado a DEMO-1 (la cercana), ≥ 3 posiciones nuevas de
  DEMO-1, eventos `IncidenteCreado`/`IncidenteAsignado`/`IncidenteCambioEstado` emitidos; otro
  usuario → `DemoOcupada`; `detener` limpia todo; no asigna a una patrulla real más cercana.

## T5 — Endpoints, Data classes y tipos

- `app/Data/Consola/Demostracion/{GuionDeDemoData, PasoDeDemostracionData, EstadoDeDemostracionData}`.
- `App\Http\Controllers\Consola\DemostracionController` (`estado`, `iniciar`, `avanzar`,
  `detener`): 404 si `! EntornoDeDemo::permite()`, 403 sin rol administrador/supervisor, 409 en
  palabras (`mensaje`) para `DemoOcupada`, 422 para guion desconocido.
- `routes/consola/demostracion.php` + `require` en `routes/consola.php`; nombres
  `consola.sala.demostracion`, `.iniciar`, `.avanzar`, `.detener` en `config/ziggy.php`.
- Regenerar `resources/js/consola/types/generated.d.ts` con `typescript:transform` en contenedor.
- Test `DemostracionEndpointsTest`: apagado 404; producción 404; operador 403; supervisor recorre
  el guion (a) entero por HTTP; 409 con otro supervisor; 422 con clave inventada; detener limpia.

## T6 — Guion (b) Pánico de patrulla

- `Guiones\PanicoDePatrulla` (7 pasos del spec §4), registrado en el catálogo.
- Test: al terminar, pánico `[DEMO]` Resuelto, DEMO-2 figuró como apoyo, posiciones de DEMO-2.

## T7 — `Reproductor` (TS, sin React)

- `resources/js/consola/sala/demostracion.ts`: tipos de respuesta desde `generated.d.ts`, funciones
  `pedirEstado/iniciar/avanzar/detener` sobre `pedir()` de `sala/api.ts`, y
  `class Reproductor` (`reproducir()`, `pausar()`, `siguiente()`, `detener()`, `alCambiar`):
  tras cada tick espera `pausa_ms` si está reproduciendo; al terminar se detiene; un error pausa y
  expone el mensaje.
- `demostracion.test.ts` con `vi.useFakeTimers()`.

## T8 — Componente y montaje en la sala

- `resources/js/consola/components/sala/ModoDemostracion.tsx` (spec §3.4) + montaje en `Sala.tsx`.
- `ModoDemostracion.test.tsx`: 404 → no dibuja; con guiones, «Reproducir» muestra
  «Paso 1/9 · …» en la región viva; «Pausar» cambia a «Reanudar»; `Esc` pliega y devuelve el foco.

## T9 — Cierre

Pint, PHPStan, `tsc --noEmit`, `npm run build`, suite de la consola. Verificación en navegador
(4 capturas, teclado, axe) queda anotada si no se puede correr aquí.

## Pendientes conocidos

- Si T6 no entra: guion (b) queda como esta tarea pendiente.
- Botón en Filament y permiso Shield propio (spec §8).
