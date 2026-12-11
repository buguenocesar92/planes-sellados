# hefesto-scaffold: integración 2026-11-21 y base CVE-2026-126714

- PR #118 (borrador) `feature/claude-integracion-20261121` → develop, HEAD 5d8798b: #113 (incluye #112), #115, #108, #109–#111,
  `fix/arranque-dev-proyecto-generado`, plan `integracion-20261121` (2 candados; Codex APROBADO) y el commit de la base de #117.
- PR #117 (borrador) `fix/claude-base-cve-2026-126714` → develop: base y Dockerfile raíz con PHP 8.5.13 y go-jose parchado.
  Codex APROBADO provisional (zona Docker), confirmado por Gemini argon. El commit del Dockerfile raíz (703c1f0) deja un
  proyecto generado en rojo: `hefesto/laravel-candados` v0.1.0 (`ImagenDeProduccion.php:62`) rechaza la etiqueta `-builder-`.
- Verificación en 5d8798b: Generador 0 fallos, PHPStan OK, escáneres 0, proyecto generado 840 passed / 0 failed.
  Evidencia: `~/Dev/reports/personal/evidencia-hefesto-scaffold-integracion-20261121/`.
- Pendiente: release de hefesto-laravel-candados que acepte `-(?:builder-)?php` + bump del lock; publicar la base en GHCR;
  `fix/env-headless-leer-entorno` (otra sesión). La sesión que hace `hotfix/cve-2026-126714` desde main sustituye la
  base por la imagen oficial y quitaría el parche de go-jose en develop si se devuelve tal cual.
