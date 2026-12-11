# dev-26 — pendientes al 27-nov

## Listo para publicar (esperando que dev-49 libere el CI)

| Repo | Rama local | Commits | Estado |
|---|---|---|---|
| dispositivos-graneros | `bugfix/claude-token-composer-sin-disco-20261127` (`~/ai-worktrees/dispositivos-graneros-token`) | fc9930b, 16762a8, 8c8a3e8 | APROBADO, árbol limpio, sin push |
| ferias-api-graneros | `bugfix/claude-token-composer-sin-disco-20261127` (`~/ai-worktrees/ferias-api-graneros-token`) | 7705211, 9d8ca79, 10be610 | APROBADO, árbol limpio, sin push |

Al liberarse el CI: push, PR a develop y merge con verde estricto. A main solo con César y dev-49.

### Endurecimiento del CI de Composer (carril `ci-composer-auth`, 27-nov)

Rama `bugfix/claude-ci-composer-auth-20261127` en `~/ai-worktrees/<repo>-ci-composer`. Cada repo tiene 2 commits
(test `tests/Unit/CiSinTokenEnDiscoTest.php` y `fix(ci)` en los workflows) y quedó APROBADO; no hay push.

| Repo | Revisión |
|---|---|
| control-acceso-graneros, credenciales-graneros, discapacidad-graneros, feria-graneros, licencias-graneros, rrhh-graneros | APROBADO (ronda 1) |
| paginaweb-graneros | APROBADO (ronda 2: la ronda 1 la frenó una compuerta mecánica, por 3 enlaces simbólicos versionados que había que quitar para sellar) |

Qué cambia: el token llega a Composer solo por `COMPOSER_AUTH` en el `env` de cada paso que instala (el mismo valor
`format(...)` del scaffold #183), setup-php recibe `GITHUB_TOKEN: ''`, y desaparecen `composer config --global` y el
`${{ secrets.COMPOSER_GH_TOKEN }}` que se interpolaba en los scripts. Los archivos que se preparan para `secret-files`
de BuildKit siguen igual.

Modelos: construyó sonnet (Fable agotado). Revisó Opus, porque Antigravity está vetado por diseño en los repos
municipales: entra con una cuenta personal de Google (`_gemini_permitido`).

Segunda tanda: los tres repos que faltaban quedaron APROBADOS. Antigravity aprobó en provisional y Opus confirmó.
Desde aquí revisa Antigravity en muni (`ARQ_GEMINI_MUNI=1`, autorizado por César).
- **atencionvecino:** el test se portó a PHPUnit. Este repo no tiene PHPStan instalado, así que esa verificación quedó
  fuera de alcance.
- **laravel-muni-mfa:** el vendor se rehízo con un `composer install` real, copiando los paquetes hermanos. **El push de
  este repo lo hace César** (lo dice su `CLAUDE.md`).
- **plataforma-graneros:** el test vive en `personas-graneros/tests/Unit` y lee los workflows de la raíz; para eso el
  contenedor monta la raíz con `PHP85_MONTAJE`. PHPStan corre con el PHP 8.4 del host, igual que el CI: con 8.5 daba 2
  errores previos que no son de esta rama. El job `servicios`, que solo baja paquetes públicos, recibe solo
  `github.token` y nunca el secreto; lo detectó el revisor de seguridad del constructor. Hicieron falta 2 bloqueos
  archivados antes de rehacer todo desde cero.
- **laravel-muni-ui:** no se toca. Es público y su CI está deshabilitado, así que el cambio no tendría efecto.

## Publicación (27-nov noche)

- **PR abiertos a develop, esperando CI, sin fusionar:**
  - dispositivos #141, ferias-api #130;
  - control-acceso #182, credenciales #91, discapacidad #142;
  - laravel-muni-mfa #29: el push lo hizo dev-1e con autorización de César.
- **El CI está pausado para Graneros hasta ~05:30, por orden de César:** el despachador solo atiende a seguridad (R7/R8).
  Al aviso de dev-49, relanzar los vigilantes `esperar-ci2.sh` y fusionar con `fusionar-develop.sh`.
- **Siguen sin push:** feria, licencias, paginaweb, rrhh, atencionvecino y plataforma (`publicar-ci.sh`, en tandas de 3).
- **Push:**
  - `origin` es https y da 404 con la cuenta personal. Se empuja con un `url.git@github-graneros:.insteadOf` de un
    solo uso, para que el pre-push escanee solo los commits nuevos.
  - credenciales no tiene versionado `.githooks/strix-guard.sha256`. Se empujó con `STRIX_GUARD_PIN` apuntando al
    pin vigente (`da34f9…`).
- **Release develop→main de dispositivos y ferias-api, pedido por dev-1e para rotar el token:**
  - Espera la firma `AUTORIZAR_MAIN=1` de César en esta sesión.
  - Prerrequisitos revisados: sin migraciones, `APLICAR_MIGRACIONES=false`, `RUTA_DESPLIEGUE` definida, y las dos
    islas dan DECRYPT_OK.
  - Tras cada despliegue, avisar a dev-1e para que cargue el token nuevo y purgue las cachés.

## Carril ci-composer-audit (28-nov)

- Rama `bugfix/claude-ci-composer-audit-20261128`, solo `composer.lock`, en `~/ai-worktrees/<repo>-audit`. Repos:
  feria, licencias, rrhh, atencionvecino y credenciales. Construye MiniMax (tenía cuota); revisa Antigravity → Opus.
- paginaweb y discapacidad ya daban 0 avisos: no llevan carril.
- Los fallos Unit locales de feria (26) y atencionvecino (10) son de entorno; en el CI de develop las suites pasan.
- Al entrar cada bump a develop:
  - traer develop por merge a los PR en rojo (feria #152, licencias #174, credenciales #91);
  - publicar rrhh y atencionvecino;
  - cerrar los PR `bugfix/cve-auto-symfony-*` de cve-autofix con el comentario «superado por #N», sin borrar su
    rama (pedido de dev-1e). Mientras tanto, no relanzarlos.
- ferias-api #130 espera el #132 de dev-17. plataforma espera el #129 de dev-17.

## Esperando decisión de César

- Rotar `COMPOSER_GH_TOKEN` y purgar las cachés de Actions de dispositivos, ferias-api y scaffold
  (`exposicion-token-composer-cache-gha-20261127.md`). No hice ninguna de las dos cosas.
- Release del scaffold a main: main todavía tiene la fuga del token.
- Carril aparte, no iniciado: endurecer el CI de los ~13 repos que siguen usando `composer config --global` con
  `${{ secrets.COMPOSER_GH_TOKEN }}` metido en el script (control-acceso, entre otros). El riesgo es bajo, porque las VMs
  del Xeon son de un solo uso. Se aplicaría el mismo patrón del scaffold (`COMPOSER_AUTH` por paso y `GITHUB_TOKEN: ''`).
- Los tests `MfaVersion1262Test` fijan exactamente `v1.26.2` en control-acceso, discapacidad y paginaweb, así que el
  próximo bump de laravel-muni-mfa los va a romper. No los toqué.

## Constructor por carril

- ci-composer-auth (10 repos) y token (dispositivos, ferias-api): construyó Claude sonnet. Ninguno usó MiniMax; las dos ramas del token se construyeron con Fable antes de que se agotara.
- Regla desde 27-nov ~22:50 (César vía dev-1e): MiniMax si tiene cuota (se sondea antes de cada carril); si no, haiku
  o sonnet. Revisa Antigravity y, si no responde, Opus. No hay carriles nuevos desde ese cambio.

## Cambio de modelo (27-nov 17:43)

Fable 5.2 se agotó y vuelve el 4-dic. Desde ahora: arquitecto Opus 5.5; construyen sonnet o haiku, el más barato que
alcance (`construir.sh` ya no intenta Fable); revisa Antigravity y, si no responde, Opus. A esa hora no había carriles
corriendo; los dos ya aprobados se construyeron con Fable.
