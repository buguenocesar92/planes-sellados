El plan no se puede ejecutar tal como está: el constructor se detendría en el primer paso. Lo contrasté con `README.md`, `tests/ReadmeTest.php`, `CHANGELOG.md` y el estado git del worktree. No pude correr comandos git; leí los refs directamente.

1. **El constructor se bloquea en el primer paso (bloqueante).** El worktree no está sobre la rama: el `HEAD` es un SHA suelto (`49e50291…` en `.git/worktrees/hefesto-laravel-acceso-readme-tenancy/HEAD`). La rama `docs/acceso-readme-tenancy` existe y apunta a `0c1f196`. El plan dice «si `git symbolic-ref -q HEAD` falla, escribe `bloqueo.md` y PARA» (`plan.md:18`), pero no dice cómo pasarse a la rama. Además, en el working tree actual falta todo lo que el plan pide reemplazar: `README.md:214-222` no tiene `**Alcance: tenancy.**`, `tests/ReadmeTest.php` termina en la línea 31 sin el test de tenancy, y `CHANGELOG.md:8-26` no tiene el ítem «Documentación».
   **Corrección:** añadir un paso 0:
   - `git switch docs/acceso-readme-tenancy`. Si falla porque la rama está activa en otro worktree, escribir `bloqueo.md` y parar.
   - Comprobar `test "$(git rev-parse HEAD)" = 0c1f196626f247ca0a1dacb1fccfc44d97ec28d6` y `grep -qF '**Alcance: tenancy.**' README.md`. Si algo falla, escribir `bloqueo.md` y parar.
   - Recién después correr la verificación de `symbolic-ref`.

2. **Falta decir quién hace el push y el PR.** La «Verificación final» (`plan.md:90-92`) supone un PR número P y que su `headRefOid` coincide con `git rev-parse HEAD` local. Al constructor se le prohíben push y PR (`plan.md:101`), y ningún paso se los asigna a otro. Si nadie cambia el worktree de rama, ese `HEAD` local sigue siendo `49e5029`, y la comparación falla aunque todo esté bien.
   **Corrección:** añadir un paso del arquitecto, en el worktree ya pasado a `docs/acceso-readme-tenancy`: `git push -u origin docs/acceso-readme-tenancy` y `gh pr create -R buguenocesar92/hefesto-laravel-acceso --base develop` (o `main`, lo que corresponda; decirlo explícitamente). Luego `P=$(gh pr view --json number -q .number)` y recién entonces el `verificar.sh … final`.

3. **El reemplazo del párrafo es ambiguo.** «Reemplazar TODO el párrafo que empieza con `**Alcance: tenancy.**` y termina en «no hay problema.»» (`plan.md:58`) depende del texto de `00289bd`/`0c1f196`, que el plan no cita. Si ese texto no termina en «no hay problema.» o tiene una línea en blanco en medio, el constructor no sabe dónde cortar.
   **Corrección:**
   - Definir el tramo sin ambigüedad: desde `**Alcance: tenancy.**` hasta la línea en blanco inmediatamente anterior a `## Sistemas con TOTP`.
   - Exigir que el bloque nuevo quede entre el párrafo que termina en «cuenta como no verificada.» (`README.md:220`) y `## Sistemas con TOTP`.
   - Pegar en el diagnóstico el texto actual del bloque en la rama.

4. **El test pasa aunque quede un duplicado.** `strpos` solo encuentra la primera aparición:
   - Si el aviso viejo con «hasta 0.3.0» queda en otra sección y el nuevo se inserta donde corresponde, el test pasa igual.
   - En el CHANGELOG, el ítem viejo de «Documentación» puede quedar junto al nuevo sin que el test lo note, siempre que no contenga «0.3.0».

   **Corrección:** añadir al test:
   ```php
   expect(substr_count($r, '**Alcance: tenancy.**'))->toBe(1)
       ->and(str_contains($r, 'hasta 0.3.0'))->toBeFalse();
   expect(substr_count($item, '- Documentación:'))->toBe(1);
   ```

5. **El test no comprueba que el ítem esté bajo `### Seguridad`.** El plan exige ponerlo ahí (`plan.md:74`), pero el test acepta cualquier lugar dentro de `## [Sin publicar]`.
   **Corrección:** calcular `$seg = strpos($c, '### Seguridad', $sinPublicar)` y comprobar `$seg < strpos($c, '- Documentación:', $sinPublicar) < $anterior`.

6. **La base del sellado no coincide con el punto de partida.** El plan dice «Base del sellado: 49e50291» (`plan.md:12`), pero el trabajo parte de `0c1f196`. Si `revisar` calcula el diff contra la base, el revisor verá también los dos commits anteriores. Puede ser lo que se busca, pero el plan no lo dice.
   **Corrección:** declararlo («el diff revisado incluye 00289bd y 0c1f196») o sellar con base `0c1f196`.

7. **Paso ambiguo menor.** «Registrar el verde con el mismo comando sin `--rojo` y la tarea 1» (`plan.md:84`) no se entiende.
   **Corrección:** dejarlo como «Registrar el verde de la tarea 1 con:» seguido del comando.

**Lo que está bien:**
- Cada frase que busca el test queda en una sola línea del bloque nuevo, tanto en el README (líneas 63, 66, 68 y 70 del bloque) como en el CHANGELOG (77-81).
- El rojo es real: «hasta que el paquete implemente…» no está en el texto viejo.
- `SessionGuard::getName()` arma de verdad la clave como `'login_'.$this->name.'_'.sha1(static::class)`.
- No veo riesgos de seguridad en el cambio, que es solo documentación.

CRITICA: OBJECIONES
