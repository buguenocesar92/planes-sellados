# Reporte ci-generado-en-pr

Commits: 986d891 (T1 test), b982a57 (T2 workflow), bbccb94 (T3 CHANGELOG).

Desviaciones y notas:
- T1: el rojo quedó en los casos 2 y 4. Los casos 1 y 3 ya pasaban contra el workflow sin cambios: la matriz ya era la lista literal y el único `secrets.` sin gatear vivía en pasos con `if: github.event_name != 'pull_request'`. El caso 3 se pone en rojo si la expresión gateada del paso de install se pierde cuando su `if` cambia.
- T4 (caso 4): el paso de copias usa `for n in shared ui candados` (como pide la Tarea 2). El test expande ese bucle para buscar el `cp -R` literal de cada nombre.
- El worktree no tenía `vendor/`. Se copió de `../hefesto-onboarding-reset/vendor`, que tiene un composer.lock idéntico, y se corrió `composer dump-autoload --no-scripts`. `vendor/` está ignorado por git.
- Los warnings de Pest son el `.env` ausente en el worktree (phpdotenv), no fallos.
- actionlint (con shellcheck) pasó sin hallazgos.
- CLAUDE.md no describe el job «Proyecto generado»: no se tocó.

Ronda 1 (compuertas mecánicas: faltaba la verificación en verde de la Tarea 1 y los dos escáneres):
- Se corrieron y se anexaron con `verificar.sh`: la Tarea 1 en verde (el mismo comando del rojo, ya con el workflow cambiado), `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`, ambos con `--base 9b36f3fc` (la base del slug) y salida 0.
- `universal-pattern-detector` analiza 0 archivos: el detector salta `tests/` por diseño (su catálogo es de código de producción, no de tests). Es su comportamiento documentado, no un hueco de cobertura.

Ronda 2 (Codex: faltaba la evidencia final del PR real):
- El PR #271 (`ci(generador): el proyecto generado se prueba también en los PR`) salió con `head_sha` 9b36f3fc, se fusionó a develop el 10-dic y su CI está verde: `ci-github.sh` reporta 13 checks, 13 verdes, 0 no verdes.
- La corrida «Generador» del PR (run 48647503999, evento `pull_request`) deja el paso a paso de cada job: en «Proyecto generado (postgres, stan + test)» los cinco pasos funcionales (install, entorno, PHPStan, migraciones, Pest) salen `success`, y «Copias locales de hefesto/* desde vendor del scaffold» también `success`; en «Proyecto generado (mariadb, stan + test)» los cinco funcionales salen `skipped` y la generación y la estructura salen `success`. Es exactamente lo que pide la «Evidencia final» del plan, y quedó anexado en `verificacion.txt` con la salida paso a paso y la aserción que falla si deja de ser así.
- Los pasos que solo son de push («Instalar dependencias (push/manual confiable)» y «En push el proyecto no usa repositorios path») salen `skipped` en el PR: a un PR no le llega ningún secreto.

T4 (commit 4bd2d82) — hueco real del contrato:
- El detector de secretos del workflow solo contaba `secrets.`. Un job con `secrets: inherit` (o con un mapa de secretos) queda en verde, y en un PR eso entrega los secretos del repositorio al job: justo lo que este lane existe para impedir.
- Rojo: el fixture con `secrets: inherit` daba 0 en vez de 1. Con el fix da 1; y al inyectar `secrets: inherit` de verdad en el job `generado`, el caso 3 pasa a rojo (se comprobó y el workflow se restauró byte a byte).
- El cambio cuenta las dos formas (`secrets.` y `secrets:`) y el caso 3 comprueba además que ningún job del workflow declare `secrets:`.
