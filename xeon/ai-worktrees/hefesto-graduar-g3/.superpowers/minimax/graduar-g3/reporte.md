# Reporte graduar-g3

Commits locales (rama `feature/graduar-g3`, sin push):

- `5afcdb1` Tarea 1: `Ejecutor`, `ResultadoDeEjecucion`, `EjecutorDeProcesos` (lista blanca, sin HOME).
- `aceb2b6` Tarea 2: `ReporteDePlaywright`, `UrlLocal` y su fixture.
- `1b8f0e6` Tarea 3: `EscrituraSegura::directorio/borrar/borrarArbol` e id de E2E validado en `OrigenMvp`.
- `333e6f5` Tareas 4, 5 y 6: `PasoCompuerta` (+ `CorridaDeCompuerta` y `RechazoDeCompuerta` internas) y `PasoCompuertaTest`.

Verificación final (`verificacion.txt`): Pest `tests/Generador` + PHPStan + `pint --test` exit 0; `red-team-fuzzer .`
0 ALTO / 0 MEDIO; `universal-pattern-detector --with-semgrep generador/Graduar` exit 0 (solo BAJO).

## Desviaciones y decisiones

1. **Sección «Decisiones del arquitecto sobre las dudas de la revisión 3» aplicada sobre el contrato anterior**
   (la leí como posterior y vinculante):
   - Pest recibe `DB_URL = GRADUAR_WCAG_DB_URL` (nunca la de verificación).
   - La orden 14 es `artisan migrate:fresh --force --seed` (la clave y el motivo siguen siendo `migrate` /
     `no se pudo migrar la base de WCAG (código N)`).
   - Las órdenes PHP del worktree (registro, pest, phpstan, key, migrate, cp, npm, playwright) llevan
     `CACHE_STORE=array`, `SESSION_DRIVER=file`, `QUEUE_CONNECTION=sync`, `DB_CONNECTION=pgsql`. `composer`
     y `dump` conservan solo el entorno base. Por eso los entornos de la Tarea 5 difieren del literal de esa tarea.
   - Registro 21.719: solo se exige código 0 de `--estricto` y la existencia segura del archivo de `--salida`.
     **No se lee `faltantes`** (decisión 6), así que no existen los motivos `…no cumple el contrato (faltantes[])` ni
     `…con N faltantes` ni sus tests de la Tarea 5.
2. **Tareas 4–6 en un solo commit**: comparten una clase y un archivo de test; no se pueden separar sin código a medias.
   El rojo de 5 y 6 es el mismo archivo con `PasoCompuerta`/`CorridaDeCompuerta`/`RechazoDeCompuerta` apartados
   temporalmente (113 fallos); la implementación se escribió completa antes que los tests de 5 y 6 (no hubo rojo
   incremental por tarea).
3. `UrlLocal` compara el sufijo de la base en minúsculas (`Taller_test` es válido, como pide el test de huella).
4. Tests: el candado «no se menciona `EjecutorDeProcesos`» usa el nombre partido para no contarse a sí mismo.
5. Las suites muestran WARN `file_get_contents(...)` (dotenv del worktree), ya conocido; no son del cambio.

## Deuda / dudas para el arquitecto

- **Seguridad (hook security-guidance, ALTO):** `composer install` recibe `COMPOSER_AUTH` y corre los *plugins* de
  Composer del commit del cliente (código no confiable) aun con `--no-scripts`. Una orden con `--no-plugins` lo
  evitaría, pero la tabla de órdenes del plan fija la orden exacta y está testeada, así que NO la cambié. Recomendado:
  agregar `--no-plugins` a la orden 5 (y su test) en una revisión del plan.
- `CorridaDeCompuerta.php` mide 499 líneas / 21 métodos y `e2eAprobados` 53 líneas: el escáner lo marca BAJO
  (Extract Class). El plan decidió que no amerita patrón; la extracción de `AuditoriaWcag`/`ArbolDeCompuerta` queda opcional.
- No se probó la corrida real de las 20 órdenes (fuera de alcance del plan; todo con `EjecutorFalso`).

## Ronda de corrección 1

- Ítem 1: el bloque `universal-pattern-detector --with-semgrep <10 archivos>` (exit 2) era un uso inválido del
  detector (acepta una sola `ruta`; «unrecognized arguments»), no una verificación del plan. Se marcó
  `VERIFICAR-RETIRADO` (salida y exit intactos) y se corrió el comando literal del plan,
  `universal-pattern-detector --with-semgrep .`, con `verificar.sh graduar-g3 final`: exit 0. Sin cambios de código.
