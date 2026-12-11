# patron-oportuno — po-hook-modos (21-nov)

- Modos `avisar`/`sombra` (`--modo` > `PATRON_OPORTUNO_MODO` > avisar; inválido → avisar + `modo_invalido`). Sombra calcula y guarda pero no muestra.
- Eventos `medido`, `aviso_sombra`, `resuelto` (proxy de aceptación, no aceptación medida), `silenciado`, `resuelto_silenciado`, `silencio_corrupto`.
- Silencio por (archivo, regla) con candado propio por dir_fd y O_NOFOLLOW; fail-open; CLI `silenciar [--quitar]`.
- `diagnostico --por-modo`: mostrados/totales por 100 ediciones y tasa de resueltos tras aviso (silenciados fuera del denominador).
- Construyó Codex; aprobó Antigravity (Flash). 488 tests; humo manual en sombra y avisar OK.
