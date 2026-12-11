# seg-ubic-manual — el pin que movió el propio vecino también se redondea al anonimizar

Worktree `/home/cesar/ai-worktrees/seg-ubic-manual`, rama `bugfix/anonimizar-ubicacion-manual` desde `origin/develop` @ `4186de02`. Sin push. Zona sensible: datos personales (Ley 21.719). Encontrado al escribir el spec «Pedir ubicación por enlace» (pregunta P7). César lo encoló como carril de privacidad inmediato.

## Diagnóstico

- `Incidente::redondearPosicionDelAfectado()` (`app/Models/Incidente.php:812-850`) es la **única** definición de «qué posición es la de una persona». Redondea a 3 decimales solo cuando `origen_ubicacion = afectado` y el origen no es cámara.
  - La usan `AnonimizarDenunciantes` (`app/Console/Commands/AnonimizarDenunciantes.php:61`, al vencer el plazo) y `Persona::anonimizar()` (`app/Models/Persona.php:272`, por supresión).
- **El vecino también deja su posición como `Manual`.** Cuando **el propio vecino** mueve el pin en el mapa, la procedencia queda en `Manual`:
  - en la denuncia ciudadana, `RegistroDeDenunciaCiudadana.php:272-274` (`pin_movido`);
  - en la página del enlace de ubicación, `GestorEnlacesUbicacion.php:166`.

  Ese punto lo eligió la persona, a partir de su GPS: casi siempre es su casa o dónde estaba. **No se redondea** al anonimizar. Es una brecha de minimización.
- **El operador también usa `Manual`:** el formulario de Filament (`IncidenteForm.php:60,87,97`) lo pone cuando el operador ajusta coordenadas. Esa posición es del hecho, no de una persona. La procedencia no distingue quién movió el pin.
- **Decisión del arquitecto** (conservadora, sin migración de datos ni enum nuevo): al anonimizar, una posición `Manual` se trata como de persona cuando el incidente es de origen **ciudadano** o tiene un **enlace de ubicación usado** (`enlaces_ubicacion.usado_en` no nulo). Así se cubren las filas ya guardadas sin poder distinguirlas.
  - Redondear de más un punto viejo marcado por un operador en un incidente ciudadano cerrado y vencido no daña nada: queda el sector para la estadística.
  - Cámara sigue excluida.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se amplía la condición de una consulta que ya existe.

## Tarea 1 — Reproducir y ampliar la definición

1. **Tests primero (rojo)**, en `tests/Feature/AnonimizarDenunciantesTest.php` y `tests/Feature/PersonaTitularDeDatosTest.php`, siguiendo el armado de sus tests existentes sobre `afectado`:
   - **(u1)** Incidente de origen ciudadano con `origen_ubicacion = manual` y coordenadas con 7 decimales, cerrado antes del corte. Al correr `AnonimizarDenunciantes`, `latitud` y `longitud` quedan redondeadas a 3 decimales.
   - **(u2)** Incidente de origen **no** ciudadano (por ejemplo `llamada`) con `manual`, que tiene un `EnlaceUbicacion` con `usado_en` no nulo. También se redondea.
   - **(u3)** Incidente de origen `llamada` con `manual` **sin** enlace usado (el operador marcó el punto) **no** se redondea.
   - **(u4)** `camara` con `manual` o `afectado` **no** se redondea, como hoy.
   - **(u5)** Lo mismo que u1 por `Persona::anonimizar()` (supresión): los incidentes de la persona con `manual` y origen ciudadano quedan redondeados.
   - **(u6)** Idempotencia: una segunda corrida no reescribe filas ya redondeadas, porque el conteo de filas afectadas es 0.

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ubic-manual 1 --rojo '~/bin/carga-segura seg-ubicman-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ubic-manual tests/Feature/AnonimizarDenunciantesTest.php tests/Feature/PersonaTitularDeDatosTest.php'`. Deben fallar u1, u2 y u5.

2. **Implementación** en `redondearPosicionDelAfectado()`. La condición pasa a:

   `(origen_ubicacion = afectado) OR (origen_ubicacion = manual AND (origen = ciudadano OR EXISTS enlace de ubicación usado del incidente))`

   y se mantienen `origen <> camara` y el filtro de «todavía sin redondear».
   - Escribirla con el query builder: `where(fn …)` con `whereIn` y `whereExists` sobre `enlaces_ubicacion` (`incidente_id = incidentes.id` y `usado_en IS NOT NULL`). **Sin** SQL crudo interpolado: el docblock lo exige.
   - Actualizar el docblock con el porqué: el pin que movió el propio vecino es su posición, y la procedencia `manual` no distingue quién la movió.
   - Actualizar el comentario de `AnonimizarDenunciantes.php:31-32`.
   - **No** cambiar `ProcedenciaUbicacion`, los flujos que asignan `Manual` ni la tabla.

Verificación (verde), en un solo comando: el Pest de arriba más `tests/Feature/Privacidad`, sin `--rojo`.

Commit: `fix(privacidad): la posición que el propio vecino marcó a mano también se redondea al anonimizar`.

## Tarea 2 — Registro de cambios y doc

- `CHANGELOG.md`, «Sin publicar → Seguridad»: una línea sobre la brecha (pin movido por el vecino sin redondear al anonimizar) y su arreglo. **Al desplegar:** nada. La próxima corrida de `AnonimizarDenunciantes` redondea las filas vencidas que quedaron así.
- Si `docs/` describe qué posiciones se redondean (`grep -rn "redondea" docs`), ajustar esa línea.

Verificación: `verificar.sh seg-ubic-manual 2 '~/bin/carga-segura seg-ubicman-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ubic-manual tests/Feature/DocumentacionAlDiaTest.php'`

Commit: `docs(privacidad): qué posiciones se redondean al anonimizar`.

## Verificación final

- `verificar.sh seg-ubic-manual final '<el Pest de la Tarea 1 con tests/Feature/Privacidad>'`
- `verificar.sh seg-ubic-manual final '~/bin/carga-segura seg-ubicman-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-ubic-manual final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

Sin vendor: `~/bin/carga-segura seg-ubicman-composer -- composer install --no-interaction --prefer-dist`. No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**.

## Fuera de alcance

Distinguir en el enum quién movió el pin (posible fase 2), el flujo «Pedir ubicación» de la sala, la UI, push, PR y merge.

## Crítica del plan

Brecha de privacidad acotada, con decisión del arquitecto documentada; se sella con ARQ_CRITICA_PLAN=0 y la revisión pasa por dos casas.

PLAN_LISTO
