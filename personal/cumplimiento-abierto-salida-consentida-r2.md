# cumplimiento-abierto — salida-consentida-r2 (10-dic-2026)

- Rama `feature/salida-consentida-r2`, HEAD `2bd84d4`, 6 commits firmados (DCO). PR #5 a develop, abierta y SIN merge (zona sensible: datos personales y SSRF).
- Constructor Sonnet headless. Revisión Claude Opus (revision-1): APROBADO provisional; falta la confirmación de otra casa.
- Local: 557 passed / 10 skipped (motor), PHPStan 8, pint, guardia, DCO, sala limpia 0 bloques, escáneres sin ALTO.
- GitHub (`ci-github.sh`, corrida de la PR): 5/5 en verde (calidad, dco, mariadb, pgsql, secretos).
- Avisos:
  - La corrida de *push* de `calidad` sale roja por `composer audit` (carbon/guzzle): la rama va 1 commit detrás de develop (`22ac925`, la subida por CVE). Antes de fusionar hay que traer develop.
  - Se borró el estado sellado en ~/.local/state y se restauró desde la copia de trabajo idéntica (ver estado-restaurado-20261210.md).
  - Plan con error menor: PHPStan sí avisa `constructor.unusedParameter` en la Tarea 3. Quedó resuelto en la Tarea 4.
