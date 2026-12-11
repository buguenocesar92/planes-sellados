Revisé el ítem 1 de la ronda anterior contra el diff incremental y quedó corregido.

- **`--build`:** el paso 4 de `infra/asterisk/CUTOVER_GTD.md` usa ahora `up -d --build --force-recreate`. Una frase explica que `--build` es obligatorio porque las plantillas van dentro de la imagen.
- **Comprobación:** `pjsip show transport transport-udp` y la llamada de prueba con audio en ambos sentidos pasaron al final del paso 4, después de recrear.
- **Requisito previo:** agregué una línea de requisito previo (Asterisk ≥ 20.20.1) que remite a «Versiones y avisos» del `README.md`. Era una observación que no bloqueaba.
- **Verificaciones:** `verificacion.txt` trae un bloque nuevo de la tarea 2, con un `grep` de `--build --force-recreate`, y sale con 0. Después se repitieron bats (44/44), el humo, `red-team-fuzzer` y `universal-pattern-detector`, todos con «fin» y salida 0, y 0 ALTO / 0 MEDIO en los escáneres.

Siguen sin contrastar con la fuente los CVE/GHSA del README y la afirmación sobre Alpine 3.22. El texto ya declara que no se consultó asterisk.org, y la casa que confirme debe verificarlos antes de publicar. La guarda débil de `cap_add` en `infra.bats` tampoco afecta hoy, porque no hay `cap_add`.

VEREDICTO: APROBADO
