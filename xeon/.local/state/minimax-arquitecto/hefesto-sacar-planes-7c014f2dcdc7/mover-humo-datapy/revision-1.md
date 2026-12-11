Revisé el cambio contra el plan `mover-humo-datapy`, Tarea 1. No encontré nada que corregir.

- **Movimiento del script:** el script pasó de `.superpowers/minimax/req-datapy-chunk/humo.sh` a `data-py/scripts/humo-anonimizador.sh` como un rename real, con similitud del 90 %.
- **Ruta de la raíz del repo:** en `data-py/scripts/humo-anonimizador.sh:8`, `W` sube ahora dos niveles, lo correcto desde `data-py/scripts/`. Así, la línea 38 entra a `$W/data-py` como antes.
- **Ruta absoluta:** se borró la línea que fijaba `UV_PROJECT_ENVIRONMENT` y no queda ninguna ruta `/home/` en el script.
- **Línea `# Uso:`:** quedó actualizada (línea 6).
- **Lo que no debía cambiar:** el token efímero, el contenedor endurecido y el puerto `127.0.0.1:18090` siguen igual.
- **Cita en el test:** `data-py/tests/test_requerimientos_trozos.py:131` apunta a la ruta nueva. Solo cambió el `reason`; la lógica del test no se tocó.
- **Commit:** hay uno solo (`9a0f64ce`), en español, sin atribución a IA y con solo los 2 archivos. El plan no entró en el commit.
- **Alcance:** no hay cambios fuera de lo pedido; los otros `humo.sh` de la cadena (PR #197) quedan intactos.
- **Seguridad:** no aparece ningún secreto en el código. El token se sigue generando en cada corrida y nunca se imprime.
- **verificacion.txt:** están todos los comandos del plan, cada bloque con su inicio y su fin. El rojo salió con 1 y los verdes con 0. Los resultados cuadran con el diff:
  - el script ya no contiene `/home/` ni `UV_PROJECT_ENVIRONMENT`;
  - la cita nueva está en el test;
  - el rename deja `.superpowers/` sin archivos versionados.
- **Escáner de patrones:** `universal-pattern-detector` dice «0 archivos analizados». Es esperable, porque ese escáner no lee `.sh` y excluye la carpeta `tests/`, así que no dice nada sobre estos dos archivos. No lo cuento como cambio pendiente: el plan no exigía otra cosa.
- **Permisos del script:** queda con modo `100644`, sin permiso de ejecución. El plan lo acepta (`-o -f`) y el uso documentado es `bash …`.

VEREDICTO: APROBADO
