# import-ir-contrato — revisión Codex (otra casa), 2026-12-04 07:21

codex
Resultado: encontré un hallazgo medio vigente y uno bajo.

- [generador/Importador/VerificadorDeModulo.php:162](/home/cesar/ai-worktrees/hefesto-import-r2/generador/Importador/VerificadorDeModulo.php:162) — `manifest.json` valida `arcop` solo como objeto superficial; acepta valores inválidos, propiedades extra y estructuras que no cumplen el esquema.  
  Escenario: se cambia `arcop` a `{"Paciente":{"rut":{"exportable":"no","erasable":"invalido","extra":1}}}` manteniendo los hashes. `module verify --json` sigue devolviendo `ok: true`. Esto permite falsificar metadatos ARCOP relevantes para Ley 21.719. Severidad: media.  
  Corrección: validar recursivamente nombres, tipos, campos requeridos, enum y `additionalProperties: false`; distinguir objetos JSON de arreglos vacíos. Agregar pruebas de manifiestos ARCOP inválidos.

- [schemas/ir/modulo-ir-v1.schema.json:240](/home/cesar/ai-worktrees/hefesto-import-r2/schemas/ir/modulo-ir-v1.schema.json:240) — `source.file` acepta rutas absolutas o con `..`, aunque el diseño exige procedencia relativa al origen.  
  Escenario: un IR suministrado con `/srv/clientes/privado/.env` se acepta y puede quedar expuesto en salidas JSON. Severidad: baja.  
  Corrección: imponer un patrón de ruta relativa segura y probar rutas absolutas/traversal.

Los defectos de NUL en expresiones, saltos de línea en patrones, salida de terminal e infinitos numéricos fueron corregidos por commits posteriores y no siguen vigentes en HEAD. No encontré SSRF, IDOR, deserialización peligrosa ni ejecución de expresiones.

REVISION: CAMBIOS
