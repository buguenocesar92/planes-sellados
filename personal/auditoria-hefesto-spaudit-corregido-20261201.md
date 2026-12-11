# Auditoría spaudit-corregido (1-dic-2026)
Rama y commit auditados: `origin/main` (no hay `origin/develop`) · `05e60330e381e31b12157340db8802acbccaa547` (19-oct-2026), worktree `~/ai-worktrees/auditoria-20261201/spaudit-corregido` · Stack: Python 3.8+ sin dependencias (CLI) + un script PowerShell de recolección · Qué hace: herramienta local de auditoría de cumplimiento y ciberseguridad para un cliente concreto (un colegio): compara lo que declara su manual de procedimientos (27 procedimientos, extraídos a `spaudit/controles_*.py`) con evidencia recogida por `powershell/recolectar-evidencia.ps1` (AD, parches, Defender, BitLocker, firewall, recursos compartidos) y con sondas en vivo contra el dominio del cliente (SPF, TLS, cabeceras, WordPress/XML-RPC), y escribe un informe HTML/JSON/MD en `salida/` · Toca: auth no / cobro no / datos personales sí (cuentas de AD del cliente en la evidencia y nombres en el informe)

Alcance leído: árbol completo listado (30 archivos), `README.md`, `.gitignore`, `PARTE.txt` (cabecera), `auditar.py` (argumentos), `spaudit/reporte.py` (plantillas y escape), `spaudit/evidencia.py` (lectura), `spaudit/red.py` (búsqueda de llamadas de red y TLS), `spaudit/checks.py` (búsqueda de datos de usuarios en el detalle), `powershell/recolectar-evidencia.ps1` (qué exporta), `.superpowers/minimax/bug-pagos/plan.md`; búsqueda de `subprocess`/`eval`/`exec`/`pickle`/`yaml.load`/TLS sin verificar en todo el código Python (sin coincidencias peligrosas); historial con patrones de secretos (sin coincidencias).
No se leyó: `spaudit/controles_*.py` (catálogo de controles) ni `herramientas/*` en detalle, `motor.py`, el cuerpo de `red.py` (contexto TLS exacto).

**Superficie de ataque:** mínima. Es una CLI que corre en la máquina del auditor; no expone puertos, no tiene autenticación, no ejecuta comandos (no hay `subprocess`/`os.system`), no deserializa formatos peligrosos y solo lee archivos de un directorio fijo `evidencia/`. El HTML del informe escapa todo valor con `html.escape` (`reporte.py:140-141`, aplicado en `:190-201` y `:373`), así que un nombre de equipo, recurso compartido o cabecera HTTP malicioso no inyecta script en el informe. El riesgo real no es técnico sino **de confidencialidad del cliente y de datos personales**.

## Hallazgos

### [MEDIA] SP-1 El repo identifica al cliente y reproduce su manual interno, aunque el `.gitignore` dice que eso es confidencial
- Categoría: seguridad (confidencialidad del cliente; Ley 21.719 si hay datos de personas)
- Dónde: `.gitignore:1` («Evidencia del cliente: nombre del colegio, manuales internos»), pero el nombre del colegio está en `README.md:3`, `PARTE.txt:3`, y su dominio es el valor por omisión en `auditar.py:35` y `:79`; el contenido de los 27 procedimientos del manual (con página) vive en `spaudit/controles_p1_p12.py`, `controles_p13_p22.py`, `controles_p23_legal.py`.
- Vector: cualquiera con acceso al repo (si es público, cualquiera) sabe qué colegio se auditó, qué controles declara su manual y, por las «contradicciones internas» y «lagunas legales» que el README dice detectar, dónde están sus debilidades. Es un mapa de ataque de un tercero.
- Test que lo reproduce (pytest):
```python
import subprocess
def test_el_arbol_no_nombra_al_cliente():
    salida = subprocess.run(["git", "grep", "-il", "saint patrick\\|saintpatrick"], capture_output=True, text=True).stdout
    assert salida == ""   # hoy lista README.md, PARTE.txt, auditar.py…
```
- Arreglo sugerido: mover nombre, dominio y catálogo del manual a `evidencia/cliente.json` (ignorado) y dejar en el repo solo el motor y un catálogo de ejemplo; si el repo es público, hacerlo privado y reescribir historia o rotar a uno nuevo. Confirmar con el cliente que el acuerdo de confidencialidad lo permite.

### [BAJA] SP-2 El informe lista nombres de cuentas concretas y la evidencia exporta todo el directorio de usuarios
- Categoría: seguridad (Ley 21.719: minimización)
- Dónde: `powershell/recolectar-evidencia.ps1:244-261` exporta `SamAccountName`, `DisplayName` (nombre completo), `Department`, `Enabled`, `PasswordLastSet`… de **todos** los usuarios de AD a `usuarios_ad.csv`; `spaudit/checks.py:216-221` escribe hasta 8 nombres de usuario/equipo incumplidores en el detalle del informe HTML/MD, que es el documento que circula.
- Vector: el informe se envía por correo a dirección/sostenedor; lleva nombres de funcionarios (o alumnos, si están en el AD) asociados a «sin MFA/sin cifrado». La evidencia cruda (`evidencia/`, `salida/`) queda en el equipo del auditor sin cifrar ni plazo de borrado.
- Test que lo reproduce (pytest):
```python
def test_el_informe_no_trae_nombres_de_cuentas(tmp_path):
    escribir_csv(tmp_path / "evidencia" / "mfa.csv", [{"User": "jperez", "MFA": "False"}])
    main(["--evidencia", str(tmp_path / "evidencia"), "--salida", str(tmp_path / "salida"), "--sin-vivo"])
    assert "jperez" not in (tmp_path / "salida" / "informe-auditoria.html").read_text(encoding="utf-8")
```
- Arreglo sugerido: en el informe, contar y dar los nombres solo en un anexo aparte (o seudonimizados); en el PowerShell, exportar solo las columnas que usa algún control (sin `DisplayName`/`Department` si no hacen falta) y documentar borrado de `evidencia/` al cerrar.

### [BAJA] SP-3 Plan ajeno al repo versionado
- Categoría: seguridad (higiene)
- Dónde: `.superpowers/minimax/bug-pagos/plan.md` (commit `05e6033`): diagnóstico de un «500 en el servicio de pagos» que el propio plan dice que no existe en este repo.
- Vector: ruido que confunde a quien audite o a un agente que lea el repo; podría arrastrar contexto de otro proyecto.
- Test que lo reproduce: no aplica.
- Arreglo sugerido: borrar el archivo y agregar `.superpowers/` al `.gitignore`.

## Por confirmar
- Visibilidad del repo en GitHub (`buguenocesar92/spaudit-corregido`): no se consultó (sin red). Si es público, SP-1 sube a ALTA.
- `red.py` (sondas TLS y HTTP): no se leyó el contexto TLS; si usa `ssl._create_unverified_context` para poder leer certificados vencidos, solo afecta la fidelidad del resultado (es una CLI del auditor), no a un servidor.
- A qué entidad pertenece este trabajo (Hefesto u otra) y si el contrato con el cliente cubre guardar su manual en un repo de GitHub.

## Lo que está bien (breve)
- Escape HTML consistente en el informe; sin ejecución de comandos ni deserialización insegura; `evidencia/`, `salida/`, `*.csv` y `.env*` ignorados; el PowerShell es de solo lectura y no escribe archivos vacíos que simulen evidencia. Sin secretos en el árbol ni en el historial.
