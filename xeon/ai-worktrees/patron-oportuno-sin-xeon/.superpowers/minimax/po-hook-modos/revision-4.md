Revisión de la implementación de MiniMax para el plan `po-hook-modos` (Ronda 4 de 4), contrastando el plan sellado contra el diff (`diff.patch`), el historial de commits (`log.txt`), la lista de archivos (`archivos.txt`) y la evidencia en [verificacion.txt](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/.superpowers/minimax/po-hook-modos/verificacion.txt).

---

### 1. Cumplimiento de criterios de aceptación y corrección

- **Tarea 1 — Modos `avisar`/`sombra`, `modo_invalido` y evento `medido`:**
  - En [estado.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/src/patron_oportuno/estado.py#L23): Se declaran `MODOS = ("avisar", "sombra")` y se incorporan los 7 nuevos eventos a `EVENTOS`. `registrar()` valida que `modo in MODOS` (si no es `None`, lanza `ValueError`) y serializa `"modo"` únicamente al final del objeto JSON, preservando la compatibilidad exacta con los tests heredados cuando `modo=None`.
  - En [hook.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/src/patron_oportuno/hook.py#L368-L384): `resolver_modo()` respeta la precedencia (`--modo` explícito > `PATRON_OPORTUNO_MODO` > `"avisar"`), normaliza con `strip().lower()` y captura cualquier excepción devolviendo `("avisar", False)`. Si el modo no es válido, se anota `modo_invalido` antes del bloque principal.
  - Al salir del bloqueo y guardar el estado se anota `medido`. En modo `sombra`, se emite `aviso_sombra`, se guardan los datos en el almacén de estado y el hook devuelve `""` en lugar del JSON de contexto.
  - En [cli.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/src/patron_oportuno/cli.py#L22): Subcomando `hook` añade `--modo` con `choices=list(MODOS)` y lo delega a `main_hook(args.modo)`.
  - En [tests/test_hook.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/tests/test_hook.py): Se actualizaron exclusivamente las 6 aserciones indicadas en el plan para contemplar el evento `medido`.
  - [tests/test_hook_modos.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/tests/test_hook_modos.py): Cubre de forma exhaustiva la resolución de modo, persistencia, llamadas consecutivas, recorte y flags.

- **Tarea 2 — Detección de `resuelto` en el flanco y punto único de inyección:**
  - En [flanco.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/src/patron_oportuno/flanco.py#L267-L274): Se define `@dataclass(frozen=True) class Resultado(avisos, evento, resueltos=())`. La función `aplicar()` detecta transiciones de regla (`p["arriba"] and not arriba and p["avisadas"]`) registrándolas en `resueltos` antes de actualizar `p["arriba"] = arriba`.
  - `aplicar_flanco()` se mantiene como envoltorio de compatibilidad devolviendo `(r.avisos, r.evento)` sin romper tests heredados.
  - En [hook.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/src/patron_oportuno/hook.py#L256-L260): Se sustituyó la importación y llamada a `aplicar_flanco` por `aplicar` como único punto global de inyección. La revalidación de `st_ino`, `st_mtime_ns` y SHA ocurre después de `aplicar` y antes de `guardar`.
  - En [tests/test_fusion_final.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/tests/test_fusion_final.py): Se actualizaron únicamente las 5 referencias a `hook.aplicar` en los tests de concurrencia.
  - Comprobación en rojo de la carrera: registrada y verificada en [verificacion.txt](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/.superpowers/minimax/po-hook-modos/verificacion.txt#L47-L126) con fallo efectivo bajo mutación y pase tras restauración.
  - [tests/test_resuelto.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/tests/test_resuelto.py): Verifica que la resolución ocurra una sola vez, descarte símbolos no confiables/desaparecidos y funcione en modo sombra.

- **Tarea 3 — Silencio por `(archivo, regla)`:**
  - Nuevo módulo [silencio.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/src/patron_oportuno/silencio.py):
    - Manejo seguro de archivos y directorios componente a componente mediante descriptores `dir_fd` con banderas `O_DIRECTORY | O_NOFOLLOW | O_CLOEXEC`.
    - Detección estricta de enlaces simbólicos mediante `os.stat(follow_symlinks=False)` y `stat.S_ISLNK`, evitando seguir symlinks en `silencio`, `v1`, el JSON o el `.lock`.
    - Permisos explícitos `0o700` para directorios y `0o600` para archivos y locks.
    - Escrituras atómicas con archivos temporales `.tmp` (`O_EXCL`), `os.fsync()` y `os.replace(src_dir_fd=..., dst_dir_fd=...)`.
    - Validación rigurosa de rutas relativas con `ruta_valida()`, rechazando caracteres de control, secuencias ANSI, caracteres bidi (U+202E, U+2066) y saltos de línea.
    - Concurrencia controlada mediante `fcntl.flock(LOCK_EX | LOCK_NB)` con reintentos y descarte de corrupción sin lanzar excepciones.
  - En [hook.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/src/patron_oportuno/hook.py#L282-L307): Carga a prueba de fallos (*fail-open*). Si el almacén de silencio está corrupto o enlazado, se registra `silencio_corrupto` y no se suprimen avisos. Si es válido, se filtran avisos y resueltos, registrando `silenciado` y `resuelto_silenciado` con sus cantidades exactas.
  - En [cli.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/src/patron_oportuno/cli.py#L58-L93): Subcomando `silenciar` valida pertenencia a `--raiz` con `commonpath`, rechaza componentes enlazados (`islink`), sanea las rutas emitidas en consola con `sanear_ruta` y devuelve los códigos de salida exactos (`0` en éxito, `1` en error de E/S o candado, `2` en validación/argumentos).
  - [tests/test_silencio.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/tests/test_silencio.py): Cobertura completa de ataques de enlaces simbólicos, archivos anidados, entradas ilegibles, límites de tamaño y concurrencia.

- **Tarea 4 — Diagnóstico por modo:**
  - En [diagnostico.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/src/patron_oportuno/diagnostico.py#L67-L75): `leer_eventos()` extrae `modo` (validado contra `MODOS`) y `n` (asegurando `type(n) is int and n >= 0`).
  - `por_modo()` agrega las métricas por cada modo existente en orden (`medidos`, `avisos_mostrados`, `recortados`, `avisos_totales`, `silenciados`, `resueltos_silenciados`, `resueltos_tras_aviso`, `mostrados_por_100`, `totales_por_100`, `tasa_resueltos_tras_aviso`), manejando divisiones por cero con `None`.
  - `informe_modos()` genera tanto JSON como texto tabulado e incluye `NOTA_PROXY`.
  - [cli.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/src/patron_oportuno/cli.py#L32): Incorpora `--por-modo` en `diagnostico`.
  - [tests/test_diagnostico_modos.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/tests/test_diagnostico_modos.py): Pruebas completas sobre agregación, eventos hostiles, divisiones por cero y salidas de CLI.

---

### 2. Seguridad y límites de alcance

- **Seguridad:**
  - **Inyección y ejecución:** No se introdujeron llamadas inseguras a `shell=True` ni comandos concatenados; las llamadas en tests utilizan listas de argumentos fijas.
  - **Path traversal y symlinks:** Se aplican `O_NOFOLLOW` y comprobaciones con `follow_symlinks=False` en todo el almacén de silencio, previniendo escrituras arbitrarias o lecturas fuera del directorio de datos.
  - **Sanitización:** Las rutas mostradas en CLI pasan por `sanear_ruta()`, evitando inyección de secuencias de terminal o caracteres invisibles.
  - **Secretos:** Sin credenciales, tokens ni variables sensibles en código ni pruebas.
- **Alcance:**
  - Los archivos congelados ([tests/test_flanco.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/tests/test_flanco.py), [tests/test_diagnostico.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/tests/test_diagnostico.py), [tests/test_estado.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/tests/test_estado.py) y [plugin/hooks/hooks.json](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/plugin/hooks/hooks.json)) no fueron modificados (`git diff` vacío).
  - En [tests/test_fusion_final.py](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/tests/test_fusion_final.py) únicamente se adaptaron las 5 líneas requeridas por la firma de `hook.aplicar`.

---

### 3. Verificaciones de compuertas mecánicas

- Las fallas de compuertas mecánicas reportadas en revisiones anteriores (código de salida 2 en `universal-pattern-detector` debido al sistema de archivos de solo lectura en `~/.semgrep`) fueron corregidas en la ronda 4 y registradas en [verificacion.txt](file:///home/cesar/.local/share/ai-worktrees/po-hook-modos/.superpowers/minimax/po-hook-modos/verificacion.txt#L963-L1282):
  - `.venv/bin/pytest -q`: 488 tests pasando sin fallos.
  - `.venv/bin/ruff check`: Todos los archivos verificados sin observaciones.
  - `red-team-fuzzer --base 3d92d22 .`: 0 ALTO, 0 MEDIO.
  - `universal-pattern-detector --with-semgrep --base 3d92d22 .`: 0 ALTO, 0 MEDIO (exit 0).
  - Árbol de trabajo limpio y commits ordenados en `feature/po-hook-modos`.

VEREDICTO: APROBADO
