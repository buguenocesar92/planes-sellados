# Reporte ic08-alertas-salen

Commits: 39dd986 (Tarea 1), 2fe56e6 (Tarea 2). Tarea 3 sin código nuevo ni correcciones.

## Aplicado del anexo y de critica-opus.md
- H1: patrón `linea="TIPO ` en el extractor; `AIDE_BASE_ACEPTADA` crítica. H2: `PUERTOS_BASE_ACEPTADA` crítica (y en `deben`).
- H3: test que exige `alertas_envio_criticas` fuera de defaults/ y dentro de vars/.
- H4: README dice «IC-08 mitigado en código; abierto hasta que César encienda `alertas_envio_activo`».
  `make alertas-listo` hoy responde FALTA (4 líneas + AVISO de resend_api_key), salida 1.
- H6/H7: README documenta que toda rama con tipo nuevo lo clasifica en vars/main.yml, y a Resend como encargado (Ley 21.719).
- Críticas declaradas de antemano sin emisor: RESPALDO_PURGA_RECHAZADA, RESPALDO_PURGA_SIN_VOLCADO, VOLCADO_FALLIDO
  (más AIDE_BASE_ACEPTADA/PUERTOS_BASE_ACEPTADA); resumen: VOLCADO_BORRADO. El orden de criticas es el del plan + esas cinco al final.

## No corrido en local (regla de César: nada de carga en el Xeon) → lo cubre el CI del PR
- `make shellcheck`, `yamllint -s roles/alertas_envio` (H5 aparte: usar `uvx --from yamllint yamllint`), `tests/alertas.bats`,
  `tests/monitoreo.bats`, y la verificación `final` del plan (`git diff --stat …`).
- Tarea 3 registrada solo con `shellcheck scripts/alertas-listo.sh roles/alertas_envio/files/alerta-enviar`: sale 1 por SC1091
  de `source` en alerta-enviar (preexistente; sin `-x`/`-P`). scripts/alertas-listo.sh solo: limpio. El CI usa `make shellcheck`.
- `final`: registrados red-team-fuzzer (0 hallazgos) y universal-pattern-detector (0 archivos analizados; no prueba nada).
