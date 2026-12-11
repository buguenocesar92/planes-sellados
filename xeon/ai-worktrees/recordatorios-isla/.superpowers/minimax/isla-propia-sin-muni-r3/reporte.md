# Reporte r3 — isla-propia-sin-muni-r3

Tarea 2 hecha y commiteada: `8a94c75` «test: los tests de despliegue ejecutan comandos sin pasar por el shell». La Tarea 1 (`aa37b38`) no se tocó.

- Rojo: `red-team-fuzzer --base origin/develop .` listó los dos `EXEC_VARIABLE` ALTO (`MigracionesNoSeAplicanSolasEnProduccionTest.php:98`, `DockerComposeDesarrolloTest.php:138`); `rojo=1`.
- Cambio: `Symfony\Component\Process\Process` con comando en arreglo, en ambos tests. El diff contra `aa37b38` solo contiene lo que fija el plan (2 `use` y los reemplazos de líneas 96-98 y 136-140).
- Verde (todo exit 0): pint, pest de los 2 archivos, `red-team-fuzzer` (0 ALTO, 0 MEDIO), `php -l`.
- Final (exit 0): `red-team-fuzzer`, `universal-pattern-detector --with-semgrep` (solo avisos de patrón de diseño, sin salida 1), árbol limpio y sin `vps-municipal|GH_PAT_MUNI|secretos-graneros|self-hosted, despliegue` fuera de CHANGELOG y .superpowers.

## Notas
- Los 7 casos de APP_ENV del helper salen con código 0.
- El pest de `MigracionesNoSeAplicanSolasEnProduccionTest` muestra 13 «warnings» (exit 0): vienen de `.env` ausente en el worktree (`phpdotenv` Reader, `tests/TestCase.php:11`), previstos en la enmienda r2. Los tests pasan; solo se registran como warning. Para `DockerComposeDesarrolloTest`: 3 passed.
- Nada de docker, push, red ni instalaciones. La evidencia remota (CI) es del arquitecto.
- Las clases (I)/(D)/(P) y los archivos tocados de la Tarea 1 siguen como en su propio reporte.

## Tarea 3 (r3) — BLOQUEADA, sin commit
Ver `bloqueo.md`. El rojo se cortó por el tiempo del segundo plano y dejó un `inicio` huérfano en `verificacion.txt:86`; `verificar.sh` rechaza anexar (salida 65). Solo está escrito el test nuevo de `ComposeDeIslaTest.php`, sin commitear. Pendientes: los tres cambios aceptados (DB_ROOT_PASSWORD vacío en app/worker, candado sin `public/vendor` ni `package-lock.json`, `imagen.yml` a `checkout@v7` con `persist-credentials: false`), el verde, el commit y la verificación final.
Anotado como pedía la respuesta: GHCR no ofrece etiquetas inmutables; el tag es el SHA del commit (rechazado, fuera de alcance).
