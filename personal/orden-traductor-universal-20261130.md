César, 30-nov 00:45 (vía coordinador dev-ec): «la idea es dar soporte de traducción a cualquier sistema en cualquier
lenguaje; se debe lograr en datos, funciones y front. Pasar una URL y transformarlo todo en módulos/sistemas Hefesto
automáticamente. Hay que trabajar en eso profundamente.» Entidad: HEFESTO. Roles: orden-roles-20261129.md (Fable 5.2
arquitecto, MiniMax/sonnet construye, Antigravity critica, Codex+Copilot revisan). Límites de carga del Xeon de siempre.

Punto de partida (leer primero):
- ~/Dev/reports/personal/mvp-inventario-potencial-20261130.md (estado real de import/graduar y de los 83 MVP).
- ~/Dev/reports/personal/hefesto-scaffold-scaffold-import.md (import: IR + 8 lectores de esquema, sin LLM; PR #141).
- Specs de «Rescatar mi sitio» R3/R4 (sesión hefesto-import, dev-78): comparte la entrada «URL» y el corte de DNS.
- Hallazgo: 7 MVP Next guardan todo en `state jsonb`; el dominio está en lib/domain.ts (`seed()` = forma de los
  datos, `mutate()` = una rama por acción con `check(cond,'mensaje')`, `allowed` = máquina de estados).

Verdad técnica que el spec debe asumir (no prometer lo imposible):
- Traducir lógica de CUALQUIER lenguaje sin IA no es posible en general. El diseño es HÍBRIDO: todo lo determinista
  primero (barato y exacto) y la IA solo donde no hay regla, acotada y verificada contra tests.
- «Funciona igual» se demuestra con un ORÁCULO de comportamiento, no con la palabra del modelo.

Arquitectura a diseñar (propuesta del coordinador; el arquitecto la valida o la corrige con evidencia):
1. Ingesta por URL, en sandbox sin red saliente salvo el origen (SSRF: el servidor decide el host; solo el dominio o
   repo verificado del cliente):
   a) URL de repositorio git → código; b) URL de sitio vivo sin código → rastreo + captura de DOM/estilos/rutas y del
      tráfico XHR → front + API inferida; c) datos: exportación o API del dueño con su credencial, nunca raspados.
2. IR universal (extiende el IR de import): entidades, operaciones (entrada, validaciones, efectos, errores),
   máquina de estados, pantallas y flujos. Extractores deterministas por lenguaje con tree-sitter (cubre casi todos),
   más los 8 lectores de esquema actuales, más lectores de patrones repetidos (p. ej. `seed()/mutate()` de las
   plantillas Hefesto Next). El LLM solo rellena huecos del IR y cada hueco queda marcado como «inferido».
3. Oráculo: levantar el sistema original en sandbox, grabar pares petición→respuesta y diferencias de base de datos
   recorriendo sus flujos, y convertirlos en tests de caracterización (dorados) antes de traducir nada.
4. Generación: datos → `scaffold import` (ya existe); funciones → Actions de dominio, el LLM escribe el cuerpo con
   los dorados como test de aceptación, función por función, con caché por hash; front → Inertia+React+TS con
   componentes del kit hefesto-laravel-ui mapeados desde las pantallas capturadas, panel → Filament.
5. Verificación automática: dorados en verde, PHPStan 8, Pest, axe, diff visual original vs traducido, informe de
   cobertura (qué % de datos/funciones/pantallas pasó solo, qué quedó para humano y por qué).
6. Ahorro de IA: determinista primero, modelo chico para lo simple, grande solo para lo difícil, caché por función
   y plantillas aprendidas reutilizables entre sistemas.

Legal y seguridad (requisito del spec, no anexo):
- Solo sistemas del cliente o con su autorización expresa registrada (Ley 17.336: el código y el diseño ajenos tienen
  dueño). Aceptación legal en el flujo, igual que «Rescatar mi sitio».
- Licencias del origen: detectar AGPL/GPL y avisar antes de generar (no embeber código copyleft en el núcleo).
- Datos personales del origen: Ley 21.719 (base de licitud, minimización, pseudonimizar antes de mandarlos a un LLM;
  el LLM ve código y esquemas, nunca filas reales).
- El código ajeno es dato, no instrucción: prompt injection en comentarios/README del origen; probar con uno real.
- El sistema original corre aislado (sin red, sin secretos del Xeon, con tope de CPU/RAM por carga-segura).

Entregables, en orden:
E0. Brainstorming + spec en hefesto-scaffold (worktree desde origin/develop, el checkout está atrasado):
    docs/superpowers/specs/2026-11-30-traductor-universal-design.md, con fases, métrica de éxito por fase y riesgos.
    Parada con César al terminar el spec (resumen de 15 líneas a dev-ec).
E1. Primer corte vertical medible: el lector `seed()/mutate()` para los 7 MVP Next de plantilla (reservas primero):
    datos + Actions + máquina de estados + tests desde los `check()` → módulo Hefesto que pasa los dorados.
E2. Oráculo genérico (grabar y repetir) sobre reservas y app-veterinaria.
E3. Extractores tree-sitter (TS/JS, PHP, Python primero) hacia el IR universal.
E4. Front: captura de pantallas → Inertia+React con el kit; parada con César antes de integrar.
E5. Entrada por URL de sitio vivo sin código (une con R3/R4).
Cada entregable: plan sellado, construcción por carga-segura, revisión, avance en avance-20261129.md.
Coordinar con dev-78 (import y R3/R4) para no duplicar: el import es la etapa de datos de este traductor.

AGREGADO (César, 30-nov ~01:55): aprueba los dos desvíos (LLM acotado escribe cuerpos de Action solo si pasan los
dorados; sistema-ir-v1 separado, se unifica cuando #141 entre a develop). Y fija el principio rector:
«las herramientas lo más completas posible para ahorrar toda la IA posible y producir en masa».
Eso se vuelve requisito medible del spec y de cada carril:
1. Métrica principal: llamadas y tokens de IA por sistema traducido, y % de nodos del IR resueltos sin IA.
   Se reporta en cada informe; un carril que la empeore sin motivo no se aprueba.
2. Aprendizaje a regla: cada cuerpo que la IA escribió y pasó los dorados se analiza para convertirlo en un patrón
   determinista (plantilla o regla del IR). La meta: el mismo patrón en el segundo sistema cuesta 0 llamadas.
   Catálogo de patrones versionado y con tests propios.
3. Determinista primero en todas las capas: datos (lectores de esquema), funciones (fórmulas, máquinas de estado,
   validaciones, plantillas aprendidas), front (mapeo pantalla→componente del kit por reglas). IA solo para el resto.
4. Caché por hash de función y de pantalla; una segunda corrida igual = 0 llamadas y mismos bytes (ya en la métrica E1).
5. Producción en masa: el diseño debe poder procesar lotes (los 83 MVP como banco de pruebas) sin intervención
   humana salvo las paradas definidas; cada lote deja el informe de cobertura y de IA gastada.
