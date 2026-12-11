## Revisión: scaffold-tema-kit-linea-r2, ronda 1

Hay que hacer un cambio: falta el `reporte.md` que pide el plan. El código y los tests no tienen problemas.

**Plan contra diff (`43214143..HEAD`)**
- **T1:** `Tema` y `ScriptDelTema` cumplen el plan. El código del script coincide carácter por carácter con lo especificado. `hashCsp()` es correcto, y los tests unitarios son copia literal del plan.
- **T2:**
  - El `<html>` del layout del sitio queda sin atributo. El script del tema va justo después de `<meta charset>`, sin espacios dentro de la etiqueta.
  - `PoliticaDelSitio` añade el hash a `script-src`. Lo comprobé en el código instalado (`vendor/spatie/laravel-csp/src/Policy.php:132-161`): spatie envuelve los valores `sha256-…` en comillas simples, así que la cabecera queda con la forma que esperan los tests.
  - `encryptCookies(except: [Tema::COOKIE])` está en su sitio y la línea de `cache.headers` no se tocó. Los docblocks y `PortadaTest` cambian como pide el plan, y `TemaEnLaPortadaTest` es literal.
- **T3:**
  - La ruta POST `/tema` lleva `throttle:30,1` y nombre `tema.guardar`.
  - El controlador valida con la lista blanca y responde 422 sin repetir el valor recibido. Escribe la cookie con los atributos del contrato y solo vuelve al `Referer` si es del propio sitio. Para `https://malo.example/x` y `app.url.malo.example` redirige a la portada.
  - La cáscara privada escribe el atributo solo con valores del mapeo.
  - `TemaGuardadoTest` difiere del texto del plan en un solo punto: `PreventRequestForgery` y `Route` están importados con `use` en vez de escritos con el nombre completo. Es el formato que impone Pint y no cambia lo que se prueba, así que lo acepto.
- **T4:** la sección «Tema» de `.ai/rules/sitio-publico.md` cubre todo lo que pide el plan.

**Seguridad:** no encontré inyección, redirección abierta, IDOR, SSRF ni secretos en el código. El script nunca escribe en la página el valor de la cookie, solo los literales del mapeo, y `script-src` no tiene `'unsafe-inline'`. Tampoco hay cambios fuera de alcance: Filament, `composer.*` y la línea de `cache.headers` siguen intactos.

**Verificaciones (`verificacion.txt`)**
- T1, T2, T3, T4 y los pasos 1 a 4 de la verificación final están todos con `exit=0`, con los comandos del plan corregido (`grep -qi throttle` y el grep de `CARGA_MAX` que ya no se cuenta a sí mismo).
- No hay bloques sin cerrar.
- Los tests unitarios dan 38 pasados, lo que cuadra con los datasets.
- Los tests de `tests/Feature` y el paso final 5 los corre el arquitecto en el CI del PR; no le tocaban al constructor.

## CAMBIOS

1. Falta el `reporte.md` en `.superpowers/minimax/scaffold-tema-kit-linea-r2/`. El plan (r2) lo pide en la sección «Verificación final» («Deja `reporte.md` en esta carpeta (qué se hizo por tarea, commits)»). Solo existe el de la carpeta vieja, `.superpowers/minimax/scaffold-tema-kit-linea/reporte.md`. Hay que crear `.superpowers/minimax/scaffold-tema-kit-linea-r2/reporte.md` con:
   - un resumen corto de cada tarea y su commit: T1 `72ddadd7`, T2 `c69089b9`, T3 `693bc444`, T4 `99f86d50`;
   - la nota de que en r2 solo cambiaron los dos comandos de verificación;
   - la nota de que `TemaGuardadoTest.php` importa `PreventRequestForgery` y `Route` con `use` por el formato de Pint, sin cambio de comportamiento.

   Va en un commit propio con `git commit --only -- .superpowers/minimax/scaffold-tema-kit-linea-r2/reporte.md`.

VEREDICTO: CAMBIOS
