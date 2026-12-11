# portafolio-backend: ci-pr-token-mismo-repo

- **PR:** Hefesto-spa/portafolio-backend#15 → develop, cabeza b034990.
- **Constructor:** Codex. Revisó Gemini (aprobado provisional en la ronda 2) y confirmó Claude Opus (aprobado).
- **Problema:** todo PR fallaba con 404 en `composer install`, porque los paquetes privados hefesto/laravel-* no recibían token en los PR.
- **Arreglo:** un solo paso de instalación. El token entra si el evento no es un PR o si el PR viene del mismo repositorio; nunca a un fork. Viaja por `COMPOSER_AUTH`, sin escribirse en disco.
  - Prueba nueva: `CiTokenDeComposerSoloMismoRepoTest`.
  - `probar-auth-composer.sh` actualizado.
- **Local:** Pest 875 passed, sin fallos; PHPStan sin errores; Pint aprobado; red-team-fuzzer y universal-pattern-detector sin hallazgos.
- **Remoto:** run 47302711568. `Pint + Pest › Instalar dependencias` = success y `Playwright E2E › Instalar dependencias PHP` = success.
- **Rojos ajenos que siguen:**
  - «Política de workflows»: defecto del scaffold, lo arregla dev-9c.
  - Trivy: CVE-2026-142610 en laravel/framework, lo cierra el #14.

## Para César (actualizado con la respuesta de Brain)

- **Token:** `COMPOSER_GH_TOKEN` ya es un token de grano fino, de solo lectura sobre los 9 `hefesto-laravel-*`. No se acota a 3.
- **Baja prioridad:** revisar qué apps tienen escritura en el repositorio, porque el riesgo frente a actores sin permiso `workflows` subió y se aceptó.
- **Dependabot:**
  - La organización ya tiene el secreto de Dependabot `COMPOSER_GH_TOKEN`. `ci.yml` no excluye a Dependabot ni lee otro nombre de secreto, así que con el #15 sus PR, que son del mismo repositorio, reciben el token y deberían instalar.
  - Lo ya publicado no se ajusta a esto:
    - el comentario de `ci.yml` que dice que los PR de Dependabot «fallan con el `::error::`» es incorrecto y se corrige en el carril de integración;
    - la descripción del #15 dice lo mismo.
  - Si un PR viejo de Dependabot falla, se recrea comentando `@dependabot recreate`.
