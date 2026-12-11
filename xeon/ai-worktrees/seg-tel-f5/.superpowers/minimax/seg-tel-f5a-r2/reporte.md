# Reporte — ronda 2 (corrección de revision-1)

- Hallazgo 1: `stat -L` en `transcripcion-activa.sh`; test bats d10f (enlace simbólico). Rojo registrado (tarea 4, rojo=1) antes del arreglo.
- Hallazgo 2: `asterisk-1511` en el `depends_on` de `puente`; test bats a7. Rojo registrado (tarea 4).
- Hallazgo 3: el rojo real de pytest de la Tarea 3 NO se pudo repetir: la implementación ya está commiteada (0231bb05) y `verificar.sh` monta la ruta fija del worktree; reproducirlo exigiría revertir el código y editar el historial de verificación. Constancia: el revisor confirmó por lectura que a1–a4 discriminan (dependen de logs y topes inexistentes antes). No se tocó verificacion.txt.
- Verificación final (bats 76/76, pytest, red-team-fuzzer, universal-pattern-detector) en exit 0.
