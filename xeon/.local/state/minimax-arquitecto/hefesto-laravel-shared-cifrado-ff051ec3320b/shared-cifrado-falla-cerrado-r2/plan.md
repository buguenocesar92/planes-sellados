# shared-cifrado-falla-cerrado-r2 — evidencia desde cero y revisión de otra casa para el PR #16 (solo evidencia)

Repo `hefesto-laravel-shared` (Hefesto-spa), rama `feature/cifrado-falla-cerrado`, PR #16 a `develop`.
**Base: `c7da4a3`. Cabeza revisada: `8be3557`.** Es zona sensible: el cifrado de datos personales.

## Por qué existe este slug

El slug `shared-cifrado-falla-cerrado` (dev-8c, 2-dic) construyó #16 con **sonnet** y lo aprobó **claude-opus**. Por
ser zona sensible, el merge necesita la revisión de otra casa (dev-8e). El 4-dic, `revisar` con Codex (Copilot estaba
en enfriamiento) dio dos resultados:

- ronda 2: sin objeciones al código, los tests ni la seguridad, pero faltaba la evidencia remota del plan;
- ronda 3, después de anexarla: la compuerta mecánica rechazó porque `verificacion.txt` no coincide con el espejo. El
  carril empezó antes de que existiera el espejo, y la primera llamada a `verificar.sh` del 4-dic creó uno con una
  sola entrada. La compuerta pide rehacer «con un slug r2 y evidencia desde cero».

Este slug **no construye nada ni cambia ningún archivo**: registra desde cero la evidencia sobre `8be3557` y somete el
diff completo `c7da4a3..8be3557` a la revisión de **Codex** (que no construyó). No rebate a ningún revisor: el plan
original sigue tal cual. Para sellar con base `c7da4a3`, el arquitecto desprende el worktree en `c7da4a3` (árbol
limpio) y vuelve a la rama justo después.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Datos de cliente: no

Los tests usan textos ficticios y claves generadas en el momento.

## Diagnóstico (lo que el revisor tiene que juzgar)

#16 es la minor 0.3.0 y **no rompe nada**. Los cambios:

1. **`src/Casts/EncryptedSeguro.php`.** Ante una `DecryptException`:
   - deja `Log::warning` con modelo, atributo y clave, sin el valor;
   - emite `Casts\CifradoIlegible`;
   - devuelve el valor crudo, salvo con `hefesto-shared.cifrado.estricto` en verdadero, donde lanza
     `CifradoIlegibleException` sin el valor y sin la excepción original encadenada.
2. **Configuración.** `config/hefesto-shared.php` (`HEFESTO_CIFRADO_ESTRICTO`, por omisión `false`) y su
   `mergeConfigFrom`, con el tag de publicación.
3. **`hefesto:cifrado:auditar --modelo=…`.** Es de solo lectura: query builder en tandas de 500, sin hidratar modelos,
   sin imprimir valores, y sale 1 si encuentra ilegibles.
4. **Documentación:** README y CHANGELOG.

Fallar cerrado por omisión va en la 0.4.0 (`shared-cifrado-mayor`, que se sella después del merge de #16).

## Patrones de diseño (Refactoring Guru)

No aplica: este slug no agrega código.

## Tarea 1 — Tests del cast y del comando sobre la cabeza `8be3557`

`bash $S/verificar.sh shared-cifrado-falla-cerrado-r2 1 '~/bin/carga-segura cifr2-pest -- vendor/bin/pest tests/Casts/EncryptedSeguroTest.php tests/Casts/EncryptedSeguroEstrictoTest.php tests/Console/AuditarCifradoCommandTest.php --fail-on-incomplete --fail-on-skipped'`
→ todo verde, sin `(0 assertions)`.

## Verificación final

- `bash $S/verificar.sh shared-cifrado-falla-cerrado-r2 final '~/bin/carga-segura cifr2-stan -- vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → `[OK] No errors`.
- `bash $S/verificar.sh shared-cifrado-falla-cerrado-r2 final '~/bin/carga-segura cifr2-pint -- vendor/bin/pint --test'` → 0.
- `bash $S/verificar.sh shared-cifrado-falla-cerrado-r2 final 'red-team-fuzzer .'` → 0.
- `bash $S/verificar.sh shared-cifrado-falla-cerrado-r2 final 'universal-pattern-detector --with-semgrep .'` → 0.
- `bash $S/verificar.sh shared-cifrado-falla-cerrado-r2 final 'git diff --quiet HEAD && test "$(git rev-parse --short=7 HEAD)" = 8be3557'` → 0.
- `bash $S/verificar.sh shared-cifrado-falla-cerrado-r2 final 'bash /home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/evidencia-estricta.sh Hefesto-spa/hefesto-laravel-shared 16 "Pint + PHPStan + Pest" "Pest sobre MariaDB" "Pest sobre PostgreSQL"'`
  → `EVIDENCIA ESTRICTA OK`. Comprueba:
  - que `headRefOid` sea igual a HEAD;
  - que el PR no venga de un fork;
  - que cada uno de los tres jobs aparezca **exactamente una vez y en `pass`** (`skipping`, ausente o duplicado es un
    fallo);
  - que ningún otro check esté en fallo ni pendiente.

## Objeciones de la crítica de Codex (4-dic) y cómo quedan

1. **La compuerta remota aceptaba `skipping` y no exigía cada job.** Se incorporó: `evidencia-estricta.sh` exige los
   tres jobs por nombre, una sola vez cada uno y en `pass`.
2. **El Pest remoto corre sin `--fail-on-incomplete` ni `--fail-on-skipped`** (`ci.yml:28,70,132`). Es una excepción
   declarada por nombre: un slug de solo evidencia no cambia `.github/`. Va en un carril propio de CI de shared, igual
   que `workflow-token-sha` en el kit, y queda anotado en la cola.
3. **Faltan rojos.** Ya están registrados por el constructor en
   `shared-cifrado-falla-cerrado/verificacion.txt`, tarea por tarea:
   - Tarea 1: `:1-94`, salida 1;
   - Tarea 2: `:114-210`, salida 1;
   - Tarea 3: `:240-403`, salida 2.

   Un slug que no construye no puede volver a producir un rojo sin mutar el código, y esa mutación no le corresponde.
4. y 5. **No se prueba que el comando sea solo lectura ni que no hidrate modelos.** Son huecos reales de cobertura en
   #16. Los cierra la 0.4.0: la Tarea 2 de `shared-cifrado-mayor` ya trae `it('es de solo lectura: no ejecuta ninguna
   sentencia que no sea un select')` (`plan.md:898`). Se agrega a ese plan un test de no hidratación (un fixture cuyo
   `newFromBuilder()` falla) antes de sellarlo. #16 no se fusiona a `main` ni se publica como 0.3.0 sin esos tests:
   el tag espera la 0.4.0 en `develop`, o una decisión de dev-8e.
6. **No se prueba la publicación de la config por tag.** No aplica más allá de la 0.3.0: la 0.4.0 elimina
   `config/hefesto-shared.php` y el tag `hefesto-shared-config` (Decisión 4 de `shared-cifrado-mayor`).

Sellado con la excepción de Brain del 4-dic: agy sin sesión, Copilot en enfriamiento y DeepSeek con 402. La crítica
de Codex queda registrada con el veredicto anexado; se incorporó la objeción 1 y las otras 2 a 6 quedan declaradas
arriba. `ARQ_CRITICA_PLAN=0`.

## Criterios de aceptación

- `revisar` con Codex (`ARQUITECTO_CADENA=copilot,codex`; ninguno de los dos construyó): APROBADO.
- Verdes y final en 0; ningún `(0 assertions)`.
- **Constructor y revisor son de casas distintas:** sonnet (Anthropic) construyó; revisa Codex o Copilot (GPT).

## Fuera de alcance

- Cualquier cambio de código.
- La 0.4.0 (`shared-cifrado-mayor`).
- Tags: la 0.3.0 se publica solo después de un merge a `main` verificado.

## Veredicto literal de la crítica de Codex (agy sin sesión, 4-dic)

Copia de `critica-codex.txt`. Las objeciones se responden en «Respuesta a la crítica de Codex (4-dic)».

```text
# Crítica de Codex (manual, codex_lectura aislado)
fecha: 2026-12-04T07:11:48-03:00
slug: shared-cifrado-falla-cerrado-r2
plan: /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.superpowers/minimax/shared-cifrado-falla-cerrado-r2/plan.md
sha256 del plan criticado: 62d3c2d9221a98b3f65146b68ef12ab9bd2e54a2f77470751eb626f079b5a962
HEAD del repo: 8be3557810c565c29157c585ef1c8267ba7a71cd
rc de codex_lectura: 0
----
1. **La compuerta remota permite `skipping` y no exige que existan los jobs bancarios.**  
   Referencias: [plan.md:61-64](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.superpowers/minimax/shared-cifrado-falla-cerrado-r2/plan.md:61), [evidencia-pr.sh:8-11](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.superpowers/minimax/shared-cifrado-falla-cerrado/evidencia-pr.sh:8).  
   Corrección: exigir exactamente una coincidencia para cada job requerido y que todos estén en `pass`; `skipping`, ausencia o duplicados deben fallar.

2. **Los jobs remotos ejecutan Pest sin `--fail-on-incomplete` ni `--fail-on-skipped`.**  
   Referencias: [.github/workflows/ci.yml:28](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.github/workflows/ci.yml:28), [:70](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.github/workflows/ci.yml:70), [:132](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.github/workflows/ci.yml:132).  
   Corrección: añadir ambas banderas a los tres comandos, o declarar explícitamente los skips permitidos y hacer que la evidencia remota los valide.

3. **No hay comandos ni evidencia de pruebas rojas.**  
   Referencia: [plan.md:49-52](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.superpowers/minimax/shared-cifrado-falla-cerrado-r2/plan.md:49).  
   Corrección: incluir para cada contrato un comando rojo literal, su fallo esperado y la razón exacta; actualmente solo se afirma el verde posterior.

4. **Los tests no demuestran que el comando sea realmente solo lectura.**  
   Referencias: [AuditarCifradoCommandTest.php:28-58](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/tests/Console/AuditarCifradoCommandTest.php:28), [:71-85](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/tests/Console/AuditarCifradoCommandTest.php:71).  
   Corrección: tomar una instantánea de las filas antes y después, y registrar consultas para rechazar cualquier `INSERT`, `UPDATE`, `DELETE` o DDL.

5. **“Sin hidratar modelos” tampoco queda probado por los tests.**  
   Referencia: [AuditarCifradoCommandTest.php:55-57](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/tests/Console/AuditarCifradoCommandTest.php:55).  
   Corrección: añadir un fixture cuyo `newFromBuilder()` falle o marque una bandera; el comando debe completar sin invocarlo.

6. **La publicación de configuración por tag no tiene prueba de aceptación.**  
   Referencias: [plan.md:37-38](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.superpowers/minimax/shared-cifrado-falla-cerrado-r2/plan.md:37), [HefestoSharedServiceProvider.php:111-113](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/src/HefestoSharedServiceProvider.php:111).  
   Corrección: añadir una prueba que ejecute `vendor:publish --tag=hefesto-shared-config` en un destino aislado y compruebe que se publica el archivo correcto.

La suite local indicada no pudo aportar evidencia verde porque el entorno bloquea las escrituras de caché/log; el árbol quedó limpio.

CRITICA: OBJECIONES
1. **La compuerta remota permite `skipping` y no exige que existan los jobs bancarios.**  
   Referencias: [plan.md:61-64](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.superpowers/minimax/shared-cifrado-falla-cerrado-r2/plan.md:61), [evidencia-pr.sh:8-11](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.superpowers/minimax/shared-cifrado-falla-cerrado/evidencia-pr.sh:8).  
   Corrección: exigir exactamente una coincidencia para cada job requerido y que todos estén en `pass`; `skipping`, ausencia o duplicados deben fallar.

2. **Los jobs remotos ejecutan Pest sin `--fail-on-incomplete` ni `--fail-on-skipped`.**  
   Referencias: [.github/workflows/ci.yml:28](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.github/workflows/ci.yml:28), [:70](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.github/workflows/ci.yml:70), [:132](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.github/workflows/ci.yml:132).  
   Corrección: añadir ambas banderas a los tres comandos, o declarar explícitamente los skips permitidos y hacer que la evidencia remota los valide.

3. **No hay comandos ni evidencia de pruebas rojas.**  
   Referencia: [plan.md:49-52](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.superpowers/minimax/shared-cifrado-falla-cerrado-r2/plan.md:49).  
   Corrección: incluir para cada contrato un comando rojo literal, su fallo esperado y la razón exacta; actualmente solo se afirma el verde posterior.

4. **Los tests no demuestran que el comando sea realmente solo lectura.**  
   Referencias: [AuditarCifradoCommandTest.php:28-58](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/tests/Console/AuditarCifradoCommandTest.php:28), [:71-85](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/tests/Console/AuditarCifradoCommandTest.php:71).  
   Corrección: tomar una instantánea de las filas antes y después, y registrar consultas para rechazar cualquier `INSERT`, `UPDATE`, `DELETE` o DDL.

5. **“Sin hidratar modelos” tampoco queda probado por los tests.**  
   Referencia: [AuditarCifradoCommandTest.php:55-57](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/tests/Console/AuditarCifradoCommandTest.php:55).  
   Corrección: añadir un fixture cuyo `newFromBuilder()` falle o marque una bandera; el comando debe completar sin invocarlo.

6. **La publicación de configuración por tag no tiene prueba de aceptación.**  
   Referencias: [plan.md:37-38](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.superpowers/minimax/shared-cifrado-falla-cerrado-r2/plan.md:37), [HefestoSharedServiceProvider.php:111-113](/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/src/HefestoSharedServiceProvider.php:111).  
   Corrección: añadir una prueba que ejecute `vendor:publish --tag=hefesto-shared-config` en un destino aislado y compruebe que se publica el archivo correcto.

La suite local indicada no pudo aportar evidencia verde porque el entorno bloquea las escrituras de caché/log; el árbol quedó limpio.

CRITICA: OBJECIONES
```

PLAN_LISTO
