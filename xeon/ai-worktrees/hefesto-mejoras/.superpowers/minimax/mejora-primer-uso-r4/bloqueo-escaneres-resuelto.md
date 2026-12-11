# Bloqueo — mejora-primer-uso-r4, Tarea final (comando de escáneres)

`plan.md:281` (segundo comando `final`) copia los archivos cambiados a un temporal de `~/.cache` y corre
`red-team-fuzzer "$T"` y `universal-pattern-detector --with-semgrep "$T"` sin `--todo`. Sobre un directorio que no
es repositorio git, las dos herramientas se niegan. Salida literal (registrada en `verificacion.txt`, exit=1):

```
red-team-fuzzer: error: /home/cesar/.cache/r4-escaneo.W1MFuo no es un repositorio git: el modo por defecto compara contra una base; usa --todo
universal-pattern-detector: error: /home/cesar/.cache/r4-escaneo.W1MFuo no es un repositorio git: el modo por defecto compara contra una base; usa --todo
```

El comando sellado no se puede cumplir tal cual; no lo modifiqué ni registré otro con `verificar.sh`.
Como información (fuera de `verificar.sh`), el mismo comando con `--todo` en las dos herramientas:
`red-team-fuzzer --todo` → exit 0, 6 archivos, 0 ALTO / 0 MEDIO; `universal-pattern-detector --with-semgrep --todo` →
exit 0, 0 archivos analizados (solo `tests/` y `.md`, esperado según el plan).

Arreglo propuesto para el arquitecto: agregar `--todo` a las dos invocaciones del comando `final` (re-plan), y repetirlo.
