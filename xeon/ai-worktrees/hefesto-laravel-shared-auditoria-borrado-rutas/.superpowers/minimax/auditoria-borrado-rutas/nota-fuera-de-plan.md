# Cambios fuera del plan, sin commitear

Al retomar el carril (MiniMax cortó por 429) quedaban sin commitear:
- `src/Privacidad/RutaDeEvidencia.php`: refactor `prefijo()` + canonización del prefijo declarado (enlace simbólico
  dentro del prefijo, prefijo que resuelve fuera de la raíz).
- `tests/Privacidad/RutaDeEvidenciaPrefijoTest.php` (sin seguimiento).
- `CHANGELOG.md`: entrada sobre ese endurecimiento.

El plan (Diseño, «Reglas de validar()» y «resolverEn()») solo exige forma + prefijo textual + raíz del disco; ningún
criterio de aceptación ni test del plan pide canonizar el prefijo. Está fuera de alcance, así que NO se commitea.
Es un endurecimiento razonable (un symlink dentro del prefijo apunta a otra carpeta del mismo disco): decisión del
arquitecto/orquestador si se incorpora al plan.
Nota: verificacion.txt contiene corridas finales hechas con ese working tree sin commitear; la verificación final
posterior se corrió sobre el HEAD limpio (cambios apartados con stash etiquetado).
