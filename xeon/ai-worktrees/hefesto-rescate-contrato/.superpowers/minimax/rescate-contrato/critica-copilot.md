La revisión de seguridad delegada no reportó vulnerabilidades. Sí hay objeciones de compilación, cobertura de pruebas y alcance operativo; no edité nada.

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| — | — | — | — | No se reportaron vulnerabilidades en la revisión delegada. | — |

1. **Firma del método incompleta.** El plan solo dice que `stateMachinePath()` devuelve una ruta (`.architect-state/plan-a-criticar.md:878`), pero el trait exige `protected static function stateMachinePath(): string` (`packages/hefesto-php/src/StateMachine/HasDeclarativeStateMachine.php:23`). Añade esa firma exacta al plan; implementarla como método de instancia o con otra visibilidad no satisface el contrato del trait.

2. **La prueba de enums no verifica la lista ni el orden.** El test comprueba cantidades y algunos miembros (`.architect-state/plan-a-criticar.md:550-560`); luego el test PHP compara enums con los mismos schemas (`:982`). Ambos pueden compartir una omisión o un orden incorrecto y pasar. Compara cada enum completo con una lista esperada independiente y ordenada según la spec.

3. **La máquina se valida contra sí misma.** El test compara el JSON con `DefinicionDeLaMaquina::json()` y solo exige 113 transiciones (`.architect-state/plan-a-criticar.md:1314-1327, 1711-1713`). Un cambio erróneo en una transición puede conservar el conteo y pasar. Compara las 113 transiciones —nombre, origen, destino, guarda y evento— con una referencia independiente de la tabla del plan.

4. **La prueba de “sin espera” no prueba ese caso.** Pide `espera=25` después de insertar tres eventos, por lo que la consulta retorna enseguida y `assertNeverSlept()` pasa aunque no se maneje correctamente `espera=0` (`.architect-state/plan-a-criticar.md:1936-1940`). Prueba sin eventos con `espera=0`; añade por separado un caso en que aparece un evento durante la espera.

5. **Los timestamps solo validan el formato, no una fecha real.** El patrón de `instante` (`.architect-state/plan-a-criticar.md:238`) y la regla PHP (`:1996`) aceptan valores como `2026-99-99T99:99:99Z`. Añade validación de calendario estricta en PHP y pruebas de fechas imposibles, para devolver 422 en vez de dejar que un valor inválido llegue al guardado.

6. **El paquete nuevo queda fuera de CI en este plan.** Se prohíbe editar `.github/workflows/*` (`.architect-state/plan-a-criticar.md:2445`) y la integración se difiere al plan B (`:2503-2504`); el CI actual solo corre Pest/PHPStan para `packages/hefesto-php` (`.github/workflows/ci.yml:196-209`). Indica explícitamente que este plan no es mergeable hasta integrar y ejecutar el CI del paquete, o incorpora esa integración ahora.

7. **Los escáneres finales abarcan todo el repositorio.** `red-team-fuzzer .` y `universal-pattern-detector ... .` (`.architect-state/plan-a-criticar.md:2409-2410`) podrían recorrer archivos ajenos al cambio, incluidos archivos sensibles. Limítalos a las rutas nuevas/modificadas y excluye explícitamente archivos de credenciales; no ejecutes esos comandos con el alcance actual.

CRITICA: OBJECIONES
