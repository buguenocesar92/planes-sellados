Revisé el plan contra el código real. El kit que describe ya está construido en la rama y coincide con el plan. Por eso, ejecutado al pie de la letra, el plan falla en la Tarea 1 y en la Tarea 4, y la Tarea 2 corre el riesgo de duplicar la CI.

**Estado real del repo**
- `n8n/kit.json:1-17` es idéntico al literal de la Tarea 1.
- `n8n/test/workflows.test.mjs` (442 líneas) coincide con el literal del plan; comparé el tramo `:270-441` línea a línea.
- `n8n/workflows/docuseal-eventos.json` ya sigue la «Cadena de nodos».
- `n8n/README.md` ya tiene todas las filas y secciones.
- `.github/workflows/ci.yml:16-25` ya tiene el bloque de checkout, `setup-node` y el test.
- El commit `690efa5` ya sacó el plan del índice.

## Objeciones

1. **El rojo de la Tarea 1 no puede salir rojo** (`plan.md:631-635`). El plan dice «rojo: aún no hay `n8n/workflows/`», pero la carpeta existe. Con `--rojo`, `verificar.sh:181-184` devuelve 1 si el test pasa, y el test pasa. El párrafo general de `plan.md:45-48` («si nada falla en el rojo… anexa el comando igual y continúa») contradice esa línea, y el constructor no sabrá cuál de las dos manda.
   **Corrección:** reemplazar la verificación de la Tarea 1 por: «El kit ya está en `25bd4c4`/`784bc1b`: no se crea ni se edita ningún archivo. Se registra con `verificar.sh n8n-docuseal-r6 1 'node --test n8n/test/workflows.test.mjs'` (sin `--rojo`), y el rojo queda cubierto por las mutaciones del ensayo del arquitecto (`plan.md:818-822`).» Si el plan exige un rojo, que lo defina con una mutación concreta en una copia temporal, por ejemplo `data.id` en `Extraer rechazo` copiado a un `mktemp -d`, sin tocar el árbol.

2. **La Tarea 2 manda reemplazar `ci.yml:16-19`, pero ese reemplazo ya se hizo** (`plan.md:681-698`). Hoy esas líneas son el checkout ya reordenado (`ci.yml:16-19`). Reemplazarlas de nuevo por el bloque literal duplica `setup-node` y `node --test` en `ci.yml:21-25`. El test no lo detecta: `findIndex` toma la primera aparición (`workflows.test.mjs:421-426`) y `conTest.length` sigue siendo 1. Es justo un caso en que el test pasa aunque el archivo esté mal.
   **Corrección:** «`ci.yml` ya contiene el bloque (`ci.yml:16-25`); no se edita.» Agregar una verificación que falle si hay duplicado: `verificar.sh n8n-docuseal-r6 2 'test "$(grep -c "node --test n8n/test/workflows.test.mjs" .github/workflows/ci.yml)" = 1 && test "$(grep -c "actions/setup-node@v4" .github/workflows/ci.yml)" = 1'`.

3. **Las Tareas 1 a 3 exigen un commit por tarea, pero no habrá nada que commitear** (`plan.md:156-157` y el flujo TDD). `git commit --only -- <rutas>` sobre archivos sin cambios termina con error («nothing to commit» o «no changes added»), y el constructor puede «arreglarlo» tocando archivos.
   **Corrección:** «Si `git status --porcelain -- n8n .github` sale vacío al terminar la tarea, no se commitea y se anota en `verificacion.txt` con `verificar.sh … 'test -z "$(git status --porcelain -- n8n .github)"'`.»

4. **La primera parte de la Tarea 4 ya está hecha y sus comandos fallan** (`plan.md:786-796`). `plan.md:795` afirma que `git ls-files .superpowers` «hoy imprime solo `.superpowers/minimax/n8n-docuseal/plan.md`», pero `690efa5` («chore: saca el plan del arquitecto del repo») ya lo sacó, así que hoy no imprime nada. Lo que sigue falla:
   - `git rm --cached -q -- <cada ruta…>` queda sin rutas: o es un error, o el constructor inventa una.
   - El `commit` sin cambios en el índice sale con 1.
   - Y en ese caso el plan ordena `bloqueo.md` y PARAR.

   **Corrección:** «Si `git ls-files .superpowers` sale vacío (ya lo hizo `690efa5`), se omiten los cuatro comandos y se pasa a las verificaciones finales.» Hay que cambiar también la frase de la línea 795.

5. **La comprobación de autoría deja fuera commits de la rama** (`plan.md:805`). Filtra con `-- n8n .github`, así que no mira `690efa5` (toca `.superpowers`) ni `8d27d73`, que son commits de la misma rama y entran en la PR. El objetivo, «sin atribución a IA en commits», queda verificado solo en parte.
   **Corrección:** `bash -c "! git log df88a15..HEAD --format=%B%an%ae | grep -iE \"co-authored-by|generated with|🤖|noreply@anthropic\""`, sin pathspec.

6. **Datos de estado que ya no valen** (`plan.md:5` y `plan.md:859`): «rama desde `origin/main` `df88a15`» y «`git rev-list --left-right --count origin/develop...HEAD` → `0 3`». Hoy HEAD tiene al menos 5 commits sobre `df88a15` (`8d27d73`…`690efa5`). Si el constructor usa esa cifra como control, la va a ver fallar.
   **Corrección:** quitar la cifra, o expresarla como condición: «el primer número (commits de `origin/develop` que faltan en HEAD) debe ser 0».

7. **La verificación de JSON de la Tarea 2 depende del locale** (`plan.md:752`). `open(f)` sin `encoding` lee con el locale del sistema, y el workflow tiene «é», «—» y «ó» (`docuseal-eventos.json:2,218`). Con un locale no UTF-8 que no sea C/POSIX, la verificación falla por algo que no es del JSON.
   **Corrección:** usar `json.load(open(f, encoding=\"utf-8\"))`.

8. **El riesgo de seguridad pendiente se acepta sin un test que lo acote** (`plan.md:846-850`). El id que sale del payload (`body.data.id` / `body.data.submission_id`) entra sin validar al asunto, al cuerpo y a `enlace_panel`. El test (`workflows.test.mjs:281-286`) acepta cualquier valor: alguien con la cabecera secreta puede meter texto arbitrario en un correo que sale de la casilla corporativa, por ejemplo un enlace de phishing en el asunto. El host del enlace sigue fijo en `url_base`, así que el impacto es bajo, pero el plan lo llama «menor» sin medirlo.
   **Corrección:** déjalo como decisión explícita de César en `## Fuera de alcance`, o mételo ya en r6: un `Filter` antes del correo con `{{ /^\d+$/.test(String($json.submission_id)) }}` (el tipo `filter` ya está en la lista blanca) y un test que exija `submission_id` numérico.

CRITICA: OBJECIONES
