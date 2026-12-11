Contrasté el plan (ronda 16) con lo que pude abrir. El subagente no tenía shell, así que no calculé el sha256 de la política ni ejecuté los `git show` de candados. Leí sus archivos en disco: `Makefile`, `phpunit.xml`, `composer.json` y los dos hooks, en la rama que apunta a `9cff533a`. Coinciden con lo que el plan supone (`test: ## …`, `<testsuite name="candados">`, scripts `test`/`stan`). La lógica de la guarda, los datasets y los cálculos de los tests resisten la revisión. Las objeciones están en cómo se ejecuta el flujo y en una verificación que falta.

1. **El plan no dice cómo construye sonnet, y el comando estándar lanza MiniMax.**
   - `minimax-construye.sh:101` siempre invoca `claude-switch minimax`.
   - Ese script no tiene ninguna variable para elegir constructor; no menciona `sonnet` ni `CONSTRUCTOR`.
   - El plan (líneas 12 y 32) declara «construye sonnet» pero no da el comando. Quien siga el flujo único al pie de la letra correrá `minimax-construye.sh`, y en zona sensible construirá MiniMax, justo lo que la ronda 16 dice prohibir.
   - **Corrección:** agregar una sección `## Construcción` con el comando literal para lanzar a sonnet, por ejemplo el subagente `implementador-tdd` con `model: sonnet`, una invocación por tarea, o el comando que haya fijado dev-8e. Añadir: «no usar `minimax-construye.sh`».

2. **En el cierre, el paso 1 (`revisar`) lo aprobaría Opus.**
   - En una sesión Claude, la cadena por defecto es `claude,claude-api,codex,minimax,copilot` (`comun.sh:20`). Se lee en `proveedores.sh:755`.
   - Sin `ARQUITECTO_CADENA`, aprueba `claude` con el modelo `opus` (`proveedores.sh:40-45`). Eso contradice la línea 1016: «Opus no aprueba `revisar` aquí».
   - `revisar` no excluye la casa del constructor (no hay ninguna comparación en `claude-arquitecto.sh`/`proveedores.sh`), así que el script no lo impide.
   - **Corrección:** escribir el comando literal:
     `ARQUITECTO_CADENA=copilot,gemini COPILOT_ARQUITECTO_MODEL=auto bash $S/claude-arquitecto.sh revisar correo-fase-a`
   - Añadir: «si ambos salen sin cuota (salida 3/5), no se cambia la cadena por `claude`: se reporta bloqueo». El hook de inicio ya avisa que `copilot-auto` está sin cuota.
   - Gemini se salta si no existe `~/.gemini` (`proveedores.sh:890`). Hay que comprobarlo antes.

3. **No está comprobado que `GH_CONFIG_DIR=~/.config/gh-student2` elija la «cuenta 2» de Copilot.**
   - No aparece en las partes de la skill que se leyeron.
   - `ci-github.sh:97-114` usa `gh auth token --user` y `GH_TOKEN`.
   - `COPILOT_ARQUITECTO_MODEL` se pasa a `copilot-worker`, que está fuera de la skill y no se leyó.
   - **Corrección:** citar el archivo:línea de `copilot-worker` que lee `GH_CONFIG_DIR`, o quitar la mención y dejar «Copilot (cuenta por defecto del worker)». No hay que inventar el mecanismo.

4. **Ninguna verificación local comprueba el sha256 que fija el CI.**
   - `ci.yml:267` exige `dd77136e…` con `sha256sum -c`.
   - Las verificaciones verdes de la Tarea 1 solo hacen `cmp` de la copia contra `7ea85a90`. Si ese hash estuviera mal transcrito, el primer aviso llegaría en GitHub, después del push.
   - **Corrección:** agregar a la tercera verificación verde de la Tarea 1 y a la final:
     `grep -oE "[0-9a-f]{64}  tools/security/check-workflow-policy.sh" .github/workflows/ci.yml | sha256sum -c -`
     Así se valida el hash que el workflow trae de verdad, no uno copiado en el comando.

5. **El paso de `confirmar` no fija su cadena.**
   - En una sesión Claude, `confirmar` usa `ARQ_CONFIRMAR_CADENA` o, si no existe, `claude,claude-api` (`claude-arquitecto.sh:1384`). Además fuerza `opus` (`:1191-1192`).
   - Solo funciona si `revisar` dejó algo en cola (`:1372-1374`). Si la aprobación de Copilot o Gemini no quedara provisional, `confirmar` falla.
   - **Corrección:** escribir `ARQ_CONFIRMAR_CADENA=claude,claude-api bash $S/claude-arquitecto.sh confirmar correo-fase-a`. Añadir: «si sale "nada en cola", revisar la salida de `revisar` antes de seguir».

6. **El `if` «literal» de `saludar` puede chocar con Pint.**
   - La línea 644 exige el `if (...) { return null; }` en una línea, literal. El preset que traiga `pint.json` de candados puede repartir el cuerpo en varias líneas, y `pint --test` exige ese formato.
   - Las comprobaciones por grep de la línea 822 y el orden de la línea 823 buscan solo la condición, así que toleran el cambio. Pero el constructor puede quedar dudando entre «literal» y Pint.
   - **Corrección:** cambiar «es, literal,» por «empieza con la condición literal `if (filter_var($ip, FILTER_VALIDATE_IP) === false)` y retorna `null`; el formato de llaves lo decide `./vendor/bin/pint`».

7. **`Precio` con `INF` no tiene test.**
   - El contrato (línea 835) rechaza `! is_finite`, pero el dataset `rechaza precios inválidos` solo prueba `NAN`. Una implementación con `is_nan` pasaría.
   - **Corrección:** agregar al dataset `'infinito' => [fn () => new Precio(Destino::ZohoMail, INF, 'https://x.example.com', null)]`.

8. **Faltan dos casos en el test de `Cuestionario`.**
   - `rechaza un cuestionario sin casillas` solo prueba `0`. Un `=== 0` pasaría.
   - **Corrección:** convertirlo en dataset con `0` y `-1`.

CRITICA: OBJECIONES
