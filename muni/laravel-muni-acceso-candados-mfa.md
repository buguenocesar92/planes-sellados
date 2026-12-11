# laravel-muni-acceso — candados-mfa: la subida temporal de Livewire conserva su tope, «auth» y «mfa» (2026-11-21)

- **Rama:** `bugfix/claude-topes-seguros-20261121`, 6 commits adelante de `origin/develop`. Worktree
  `/tmp/ai-worktrees/laravel-muni-acceso-claude-topes-seguros`. **Sin push ni merge**: el plan sellado
  `candados-mfa` no incluye publicación, y el cierre de rama queda para César.
- **Qué se hizo (las dos tareas del plan):**
  - Tarea 1 (`49cf008`): regresión sobre la ruta real `livewire.upload-file`. La prueba exige la lista
    efectiva `web`, `throttle:60,1,subida-livewire`, `auth`, `mfa`. Antes el tope y el segundo factor se
    comprobaban solo sobre `config`, no sobre la ruta que atiende la petición.
  - Tarea 2 (`34807ff`): normalización explícita de la configuración de la subida
    (`src/MuniAccesoServiceProvider.php:105-124`): `null` o lista vacía → `throttle:60,1`; string suelto →
    lista; solo un `throttle:N,M` sin prefijo recibe el sufijo `subida-livewire`; `auth` y `mfa` quedan
    siempre, una sola vez; limitador con nombre o con prefijo no se toca. Sin patrón de diseño.
- **El rojo del plan, y cómo se obtuvo:** el plan daba por hecho que la prueba nueva fallaría antes del
  arreglo, pero el arreglo ya estaba en `a471c33` (mismo branch). La prueba se comprobó en rojo contra el
  código previo a ese commit (`a471c33^`): la ruta quedaba con `web`, `auth`, `mfa` y **sin tope alguno**,
  que es exactamente el defecto que `a471c33` corrigió. Queda registrado en `verificacion.txt`
  (tarea 1, `rojo=1 exit=1`).
- **Verificación** (`.superpowers/minimax/candados-mfa/verificacion.txt`, con el código de salida real):
  suite SQLite 152 passed (439 assertions); suite MariaDB 152 passed (441 assertions) y las dos
  migraciones del paquete registradas en `prueba.migrations`; PHPStan nivel 8 sin errores; Pint en verde;
  `red-team-fuzzer` 0 alto / 0 medio; `universal-pattern-detector --with-semgrep` 0 alto / 0 medio.
- **Los 5 hallazgos BAJO del detector:** tres están en `src/Filament/Ingresar.php` y
  `src/Livewire/VerificarMfa.php`, que este trabajo no toca. Los dos de este trabajo son consecuencia
  directa del bloque que el plan prescribió: `protegerLivewire` quedó en 51 líneas (umbral 50) y el
  `match` de 3 ramas que el propio plan pidió. Ninguno se corrigió porque hacerlo exige salir del alcance
  sellado (mover código fuera de `105-114` o recortar el porqué en comentarios) o introducir un patrón que
  el arquitecto descartó explícitamente.
- **Revisión:** Codex, ronda 1 — `VEREDICTO: APROBADO`, sin incumplimientos. El diff no toca zonas
  sensibles, así que la aprobación es final y no hace falta `confirmar`.
- **Pendiente (César):** push de la rama, merge a `develop`, mover `[Sin publicar]` del CHANGELOG a una
  versión real y taguear.
- **Ojo con el CLAUDE.md del repo:** dice que «este repo no tiene remoto `origin` ni tags», y ya no es
  cierto — existe `git@github-graneros:muni-graneros/laravel-muni-acceso.git` y el tag `v0.1.0`. El texto
  quedó desactualizado (no se tocó: está fuera del alcance del plan).
