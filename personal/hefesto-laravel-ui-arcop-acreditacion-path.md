# hefesto-laravel-ui — S3, ruta de acreditación ARCOP (PR #21)

Fecha: 2026-12-04. Rama `bugfix/claude-arcop-acreditacion-path`. HEAD `b7265bc`, igual al `headRefOid` del PR.
Zona sensible: subida de archivos y evidencia de la Ley 21.719.

## Qué cambió

- **`e088ade`** (r3, Tarea 1), seguridad. Cuando pide el titular, la recepción descarta cualquier ruta de acreditación
  que venga en el estado del formulario y pasa `null` al módulo (`CreateSolicitud.php:89-91`). Así se cierra la
  inyección de una ruta válida y existente en la fila del titular, que una supresión posterior podía borrar.
  Incluye test y entrada en el CHANGELOG.
- **`1935fef`** (r4, Tarea 2), pruebas.
  - El corte se comprueba con un doble parcial de `Supresiones` que prohíbe `aplicar()`.
  - El avance: el maestro cuenta una sola llamada, la solicitud queda en `estaResuelta()` y el documento se borra.
  - Las cuatro columnas de `yaLaUsaOtraFila()`, con un dataset.
  - El caso `delete() === false`.
- **`b7265bc`**: merge de `develop`. El CHANGELOG conserva las entradas de los dos lados.

## Construcción

- Construyó Codex en sandbox. Un script determinista corrió los `verificar.sh` y commiteó (opción B).
- Tres paradas por errores del arquitecto, ninguna del constructor:
  - el script puso `-m` después de `--` en el commit;
  - el plan r3 pedía un doble estricto, que reventaba en `evaluar()`;
  - el conteo con `--list-tests` daba 0.
- Las dos últimas se corrigieron en el r4, que se selló después de incorporar las 5 objeciones de la crítica de Codex.
  Los `bloqueo.md` se renombraron; no se borró ninguno.
- Rojo por mutación del r4: `3 failed`, sin `but no expectations were specified`, con restauración por `trap`.
- Verdes: 9 en el filtro y 59 en el archivo. PHPStan, Pint y los escáneres salieron 0.

## Revisión

- Codex, en el r4 (base `e088ade`): devolvió CAMBIOS por una contradicción entre la compuerta y el plan (la Tarea 1
  como «no se ejecuta»). Sobre el código no tuvo objeciones. No vale como aprobación porque Codex fue también el
  constructor.
- **Claude** (`ARQUITECTO_CADENA=claude,claude-api`), sobre todo el PR (`cc62eed..1935fef`), en el slug de solo
  evidencia `arcop-acreditacion-path-evidencia`. Ese slug se selló sin crítica, con autorización de dev-8e: Codex no
  tenía cuota y agy, Copilot y DeepSeek no estaban disponibles.
  - Modelo aprobador: claude (revisor-2 del slug).
  - **APROBADO, provisional** por zona sensible.
- **Pendiente: la confirmación de otra casa.** Puede ser Gemini (agy necesita el login de César) o Copilot cuando
  responda. No sirven Brain, porque es Claude como el revisor, ni Codex, porque construyó. Sin esa confirmación, #21
  no se fusiona.
- Hallazgo menor, para el próximo carril: tres `use` sin efecto en `tests/PanelArcopTest.php:35-37` producen
  `PHP Warning` en cada corrida.

## Final remoto (estricto) sobre `b7265bc`

- `Pint + PHPStan + Pest`: pass.
- `Bancos de navegador`: pass (aparece una sola vez), run 47283019675, después de un relanzamiento único. La primera
  corrida falló por el timeout intermitente de `BotonEstadosNavegadorTest`, el que usa Livewire real. Ya se vio en #25
  y está anotado para un carril propio.
- `isCrossRepository`: false.
- Versiones según el log: filament v5.12.4, laravel v13.45.0, livewire v4.4.11.
- Capturas: 54 PNG no vacíos. Revisé a mano las del panel con datos sensibles, en claro y en oscuro: los datos son
  sintéticos y van enmascarados.

## Compuertas de merge pendientes

1. Confirmación de la aprobación por otra casa (Gemini o Copilot).
2. Que el PR de `hefesto-laravel-shared` (retención y bitácora ante una ruta contaminada) esté fusionado.
3. Que `--fail-on-incomplete` esté en los workflows de `develop`: lo trae el carril `workflow-token-sha`.
