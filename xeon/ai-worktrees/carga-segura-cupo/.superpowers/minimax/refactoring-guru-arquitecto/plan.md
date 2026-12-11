# Plan: Integración de Refactoring Guru vía reverse-api-engineer y Detección de Patrones en la Skill de Arquitecto

## Diagnóstico
- `/usr/local/bin/universal-pattern-detector:41`: El detector de patrones contiene un diccionario hardcodeado `CATALOGO_PATRONES` con solo 8 patrones y descripciones estáticas, sin conexión al catálogo vivo de `https://refactoring.guru/`.
- `/usr/local/bin/pattern-detector.py:16`: El script secundario duplica una versión reducida de 7 patrones, sin soporte dinámico ni reglas de conveniencia contextualizadas.
- `/usr/local/bin/api-reverse:1` y `/home/cesar/Dev/scripts/api-reverse:36`: Wrapper no adaptado específicamente para catalogar y extraer estructuras semánticas de `https://refactoring.guru/`, y actualmente desactivado en `/usr/local/bin` por falta de pinning y validación de seguridad.
- `/home/cesar/.config-claude/skills/minimax-con-arquitecto-claude/SKILL.md:63`: El flujo de planificación del arquitecto Claude/MiniMax no incluye la fase de consulta del catálogo de patrones ni reglas explícitas de conveniencia ("cuándo sí y cuándo no usar un patrón", evitando *patternitis* o sobreingeniería).
- `/home/cesar/.config-claude/CLAUDE.md:70`: La regla de verificación obliga a ejecutar `universal-pattern-detector --with-semgrep .`, pero sus sugerencias son genéricas y no enlazan explicaciones completas de aplicabilidad, pros/contras ni ejemplos en PHP, Python o TypeScript.

---

## Tarea 1: Extractor y Normalizador de Refactoring Guru con reverse-api-engineer
**Archivos:**
- `/home/cesar/Dev/scripts/extract-refactoring-guru.py`
- `/home/cesar/Dev/api-exports/refactoring-guru/catalog.json`
- `~/.config/universal-pattern-detector/refactoring_guru_catalog.json`

**Descripción y Contratos:**
Implementar un extractor automatizado que utilice `uvx reverse-api-engineer` (en modo `collector` o `agent` headless) con fallback de parsing estructurado (BeautifulSoup/httpx) hacia `https://refactoring.guru/es` (o `/en`). Debe extraer:
1. Los 22 patrones GoF (Creacionales, Estructurales, Comportamiento).
2. El catálogo completo de Code Smells (Bloaters, Object-Orientation Abusers, Change Preventers, Dispensables, Couplers).
3. Matriz de aplicabilidad / conveniencia: Cuándo conviene usar el patrón, problema que resuelve, consecuencias, pros y contras.
4. Mapeo a los tres lenguajes principales del ecosistema de César: PHP, TypeScript, Python.
5. El resultado debe exportarse a `~/Dev/api-exports/refactoring-guru/catalog.json` y copiarse a `~/.config/universal-pattern-detector/refactoring_guru_catalog.json`.

**Test de Aceptación:**
```python
# test_extract_refactoring_guru.py
import json
from pathlib import Path

def test_catalog_structure():
    catalog_path = Path("/home/cesar/Dev/api-exports/refactoring-guru/catalog.json")
    assert catalog_path.exists(), "El archivo de catálogo no fue generado"
    data = json.loads(catalog_path.read_text(encoding="utf-8"))
    
    assert "patrones" in data and len(data["patrones"]) >= 20, "Faltan patrones en el catálogo"
    assert "smells" in data and len(data["smells"]) >= 15, "Faltan code smells en el catálogo"
    
    # Validar campos esenciales de un patrón
    ejemplo = data["patrones"].get("strategy") or data["patrones"].get("factory-method")
    assert ejemplo is not None
    assert "nombre" in ejemplo
    assert "intencion" in ejemplo
    assert "conveniencia" in ejemplo
    assert "url" in ejemplo
```

**Comando de Verificación:**
```bash
python3 /home/cesar/Dev/scripts/extract-refactoring-guru.py --dry-run-check 2>&1 | tee -a .superpowers/minimax/refactoring-guru-arquitecto/verificacion.txt
```
**Criterios de Aceptación:**
- El archivo JSON resultante contiene los patrones GoF estructurados con sus reglas de aplicabilidad.
- La ejecución es determinista, con timeout y modo offline/caché para no bloquear pipelines CI ni fallar por caídas de red.

---

## Tarea 2: Enriquecimiento de universal-pattern-detector con Reglas de Conveniencia
**Archivos:**
- `/usr/local/bin/universal-pattern-detector`
- `/usr/local/bin/pattern-detector.py`
- `/home/cesar/Dev/scripts/pattern-detector.py`

**Descripción y Contratos:**
Modificar el motor de detección para:
1. Cargar dinámicamente el catálogo `refactoring_guru_catalog.json` desde `~/.config/universal-pattern-detector/` (con fallback a catálogo embebido de respaldo).
2. Incorporar umbrales cuantitativos objetivos de **conveniencia**:
   - `STRATEGY` / `STATE`: Conveniente cuando switch/match evalúa tipos/estados con ≥ 3 ramas o lógica de negocio que cambia frecuentemente por requerimiento legal/muni.
   - `FACTORY METHOD` / `ABSTRACT FACTORY`: Conveniente cuando hay instanciación directa (`new`) de servicios externos, conectores bancarios, o servicios de correo dentro de controladores o jobs.
   - `ADAPTER` / `GATEWAY`: Conveniente cuando se detectan llamadas directas a APIs externas (Guzzle, `Http::`, `curl`, `fetch`, `requests`) en controladores sin clase intermediaria.
   - `DTO` / `BUILDER` / `PARAMETER OBJECT`: Conveniente cuando métodos o constructores superan 5 argumentos o arrays asociativos no tipados.
   - `FACADE`: Conveniente cuando una clase inyecta o referencia ≥ 6 dependencias distintas de dominio.
   - `DECORATOR` / `PIPELINE`: Conveniente cuando se mezclan logs, métricas o transacciones dispersas en el flujo de controladores.
3. Añadir el flag `--conveniencia` o reporte enriquecido en la salida JSON y CLI, explicando el *por qué* es conveniente en ese contexto y cómo aplicarlo sin caer en sobreingeniería.

**Test de Aceptación:**
```python
# test_detector_rules.py
import subprocess
import json

def test_detector_detects_convenience():
    # Ejecutar detector sobre un fixture representativo
    res = subprocess.run([
        "/usr/local/bin/universal-pattern-detector",
        "--json",
        "--todo",
        "tests/fixtures/smells_sample.php"
    ], capture_output=True, text=True)
    assert res.returncode in (0, 1)
    data = json.loads(res.stdout)
    assert any("conveniencia" in item for item in data.get("items", []))
```

**Comando de Verificación:**
```bash
/usr/local/bin/universal-pattern-detector --json --todo /home/cesar/Dev/ai-core/crm.py 2>&1 | tee -a .superpowers/minimax/refactoring-guru-arquitecto/verificacion.txt
```
**Criterios de Aceptación:**
- El detector retorna hallazgos con severidad, URL oficial de Refactoring Guru y justificación de conveniencia.
- No genera falsos positivos en migraciones de base de datos ni tests unitarios (`tests/fixtures`, `database/migrations`).

---

## Tarea 3: Auditoría Multi-Repo de Patrones en el Ecosistema
**Archivos:**
- `/home/cesar/Dev/scripts/audit-ecosistema-patrones.py`

**Descripción y Contratos:**
Crear un auditor multi-repo que:
1. Lea los repositorios declarados en `/home/cesar/Dev/mani.yaml` y explore los directorios activos de `/home/cesar/Dev/muni` y `/home/cesar/Dev/personal`.
2. Ejecute el detector de patrones sobre cada repositorio sin alterar el working tree ni los índices git.
3. Genere una matriz consolidada:
   - Repositorio | Lenguaje Principal | Total Smells | Patrón más Urgente | Conveniencia / Impacto.
4. Permita exportar el reporte a Markdown en `/home/cesar/Dev/reports/patrones-ecosistema-<FECHA>.md`.

**Test de Aceptación:**
```bash
python3 /home/cesar/Dev/scripts/audit-ecosistema-patrones.py --dry-run --limit 3
```
**Comando de Verificación:**
```bash
python3 /home/cesar/Dev/scripts/audit-ecosistema-patrones.py --limit 2 2>&1 | tee -a .superpowers/minimax/refactoring-guru-arquitecto/verificacion.txt
```
**Criterios de Aceptación:**
- El script lee `mani.yaml`, analiza al menos 2 repositorios en modo de prueba y emite la tabla formateada sin errores ni excepciones no capturadas.

---

## Tarea 4: Actualización de la Skill de Arquitecto (minimax-con-arquitecto-claude)
**Archivos:**
- `/home/cesar/.config-claude/skills/minimax-con-arquitecto-claude/SKILL.md`
- `/home/cesar/.config-claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh`

**Descripción y Contratos:**
1. Añadir el subcomando `patron` a `claude-arquitecto.sh`:
   `bash $S/claude-arquitecto.sh patron <nombre_patron_o_smell>`
   Debe consultar el catálogo local de Refactoring Guru y mostrar la ficha técnica (problema, solución, cuándo usarlo y enlace) en milisegundos sin consumir llamadas a modelos ni navegación web.
2. Actualizar `SKILL.md`:
   - Incorporar en la sección de **Planificación** (Dirección A y B): "Antes de sellar el plan, el arquitecto evalúa si la solución amerita la introducción de un patrón de diseño documentado en Refactoring Guru. Si se propone un patrón, se debe citar la regla de conveniencia y el enlace oficial".
   - Incorporar la regla estricta: "Prohibido introducir patrones por capricho o anticipación prematura (evitar *Patternitis*); solo proponer cuando existan al menos 3 casos concretos o un acoplamiento probado en el diagnóstico".
   - Integrar la verificación del detector en el checklist de cierre.

**Test de Aceptación:**
```bash
bash /home/cesar/.config-claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh patron strategy
```
Debe responder con la descripción, regla de conveniencia y URL oficial de Refactoring Guru sin errores.

**Comando de Verificación:**
```bash
bash /home/cesar/.config-claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh patron strategy 2>&1 | tee -a .superpowers/minimax/refactoring-guru-arquitecto/verificacion.txt
```
**Criterios de Aceptación:**
- `claude-arquitecto.sh patron <slug>` retorna código 0 y muestra los datos del patrón.
- `SKILL.md` queda actualizado reflejando la regla de arquitectura y el nuevo subcomando.

---

## Fuera de alcance
- No aplicar refactorizaciones masivas automáticas sobre repositorios sin previa autorización humana y plan individual sellado por tarea.
- No descargar reglas de semgrep desde servidores externos no autorizados ni transmitir código o métricas fuera de la máquina local.
- No hardcodear tokens ni credenciales en ningún script generado.

PLAN_LISTO
