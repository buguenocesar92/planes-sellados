# Módulo «Cumplimiento» (Hefesto): auditoría de fuentes de diseño

2026-11-29. Solo lectura, sobre `origin/main` de cada repo (los checkouts locales están en ramas `plan/*` atrasadas).

## Alertas previas

1. **`buguenocesar92/spaudit-corregido` es PÚBLICO y contiene datos del cliente Saint Patrick**: nombre, dominio, mapa de red interna y texto del manual. Sin licencia. Pasarlo a privado hoy (riesgo contractual y de Ley 21.719).
2. **Mezcla de entidades**: la raíz de los dos repos ARCOP trae el paquete municipal `muni-graneros/laravel-arcop-panel` (`composer.json`, `src/`, `tests/`, `resources/`, `routes/`, `config/`; namespace `Muni\Arcop`, propietario).
3. El clon temporal de `hefesto-auditoria-saint-patrick` quedó en `/tmp/claude-1000/-home-cesar-Dev/e8ad77c9-2765-4144-b224-84efc68539cb/scratchpad/clon/sp`: el `rm` fue denegado. Borrarlo a mano.

## 1. ARCOP Open + Gen-Auditor

**¿Duplicados? No.** Historias distintas. `origin/main`: hefesto `5a592b7` (árbol `5aed8f7`, 117 archivos); sistema-completo `96734e2` (árbol `67ebd6e`, 128 archivos); 97 archivos idénticos. `sistema-completo` es el superconjunto: agrega activos y remediación (`sql/004`), puente ARCOP↔Gen-Auditor (`bridge.js`, `sql/006a/b`) y consentimientos (`arcop-open/sql/002`). Usar ese y archivar el otro.

### Diseño

- **Bitácora sellada** (`packages/arcop-open/sql/schema.sql`; `apps/gen-auditor/sql/001`).
  - Encadena: `SHA-256(hash_anterior + "\n" + payload_canónico)`, génesis de 64 ceros. ARCOP: una cadena por solicitud; Gen-Auditor: una por tenant (`audit_heads`).
  - Sella: versión, id, tenant, secuencia, actor, acción, instante UTC y metadatos (máx. 4 KB) que llevan solo hashes de evidencia, motivo y base legal, nunca PII.
  - Protege: triggers contra UPDATE/DELETE/TRUNCATE; escritura solo por función `SECURITY DEFINER`.
  - Verifica: `verify_chain()` recalcula cada hash, compara el canónico con las columnas y exige que el final coincida con la cabeza.
  - Límites: falta ancla externa de la cabeza; el canónico depende de `jsonb::text` (en Laravel, serialización canónica propia).
- **Plazos.** ARCOP Open tiene `due_at` pero nada lo calcula: el plazo legal no está implementado. Gen-Auditor (`server/domain.js`, `sql/004`): SLA interno de hallazgos 48 h / 7 d / 15 d / 30 d, declarado «no es plazo legal»; plazos de incidentes (3 h, 72 h o 24 h, 7 d, 15 d) marcados `review_required`. Validar con abogado.
- **Hallazgos.** Huella `SHA-256(activo|regla|ubicación)` con índice único parcial: el re-escaneo actualiza, no duplica. La criticidad del activo solo sube la severidad. Estados open → triaged → in_progress → awaiting_verification → closed / accepted / false_positive / reopened, solo por funciones de base. Un control queda «verified» solo con revisor distinto del creador.
- **Verificación DNS** (`server/scanner.js`, `app.js`). Token aleatorio de 24 bytes, se guarda solo su hash; TXT en `_gen-auditor.<dominio>`; el reto vence a 7 días y la verificación habilita escaneos 24 h. Débil: un solo resolvedor, sin DNSSEC ni reemisión del reto.
- **PDF firmado Ed25519** (`server/report.js`, `scripts/verify-report.mjs`). Se firma un manifiesto JSON (id, código, cliente, tenant, SHA-256 del PDF, fecha, id de clave). **La clave privada es un PEM en disco, ruta en `REPORT_PRIVATE_KEY_PATH`, cargado en memoria del proceso web** (`server/index.js`). El verificador exige una clave pública de confianza entregada aparte. Rehacer con la clave fuera del proceso web (job o KMS), rotación por `key_id` y sello de tiempo.
- **Escaneo autorizado.**
  - Pasivo: dominio verificado hace menos de 24 h; un HEAD a 443 sin seguir redirecciones; 1 por minuto por dominio.
  - Activo: apagado por omisión. Autorización con hash del documento firmado, hasta 4 IPs aprobadas, vigencia máxima 7 días, revocable; worker aparte con rol de base propio; `nmap` con argumentos fijos, sin shell, puertos 80/443; revalida antes de cada IP.
  - Anti-SSRF: rechaza IP literales y TLD internos; toda dirección resuelta debe ser unicast pública; la conexión se fija a la IP validada (anti DNS rebinding).
  - Huecos: quien autoriza es quien escanea (sin doble control); el TXT prueba control del dominio, no de la IP (CDN u hosting compartido son terceros).

### Licencia, calidad, riesgos

- Código MIT. Dependencias MIT/ISC/BSD/Apache; MPL-2.0 solo en `lightningcss` (desarrollo). **Sin AGPL/GPL.** `nmap` es binario externo (NPSL).
- Tests: 41 en Gen-Auditor y 12 en ARCOP Open, no ejecutados aquí. El CI solo corre el paquete PHP: el código Node no tiene CI.
- `gitleaks` sobre todo el historial: 21 commits, sin fugas, en ambos.
- Reaprovechar: cadena con cabeza y verificación, huella de hallazgos, severidad efectiva, máquina de estados ARCOP con segregación de funciones, autorización de escaneo con fijación de IP, manifiesto firmado, cifrado de PII con AAD por tenant y referencia HMAC del titular.

### ¿Publicable?

- Historial: sin secretos ni datos de clientes, pero con el paquete municipal. **Sala limpia sin historia**, solo `packages/arcop-open` y `apps/gen-auditor`.
- Licencias: nada limita MIT ni Apache-2.0.
- Hostnames e IPs: solo marcadores. Marca «Hefesto» en paquetes y LICENSE. Rutas e infraestructura locales en `CLAUDE.md`, `VALIDACION.md`, `ESTADO-Y-PENDIENTES.md`, `docs/superpowers/` y `.githooks/pre-push`: excluir.
- Firma y bitácora: publicables; la seguridad depende de las claves, no del diseño. Nunca publicar el PEM ni las claves de PII y HMAC.

## 2. spaudit-corregido y hefesto-auditoria-saint-patrick

Mismo proyecto (Python sin dependencias). `saint-patrick` (privado, 3 commits) agrega `auditoria_externa.py`, `politica_contrasenas.py` y los informes generados; `spaudit-corregido` (público, 2 commits) agrega 31 tests sin commitear.

### Diseño

- **Modelo de control** (`spaudit/controles_comunes.py`): `id`, `proc`, `pagina`, `categoria`, `riesgo`, `tipo`, `enunciado`, `brecha`, `ref`, `fix`, `verificacion`, `evidencia[]`, `check {tipo, params}`, `automatizable`. 147 controles, 32 automatizables.
- **Derivación desde el manual: no hay LLM en el código.** Los controles están escritos a mano (probablemente con ayuda de un LLM fuera del repo). No hay canal de inyección ni defensa. El módulo nuevo debe diseñarla: manual delimitado como dato, salida con esquema estricto, `check.tipo` de lista cerrada, revisión humana antes de activar.
- **Motor** (`spaudit/motor.py`): sin evidencia o sin verificador el resultado es NO VERIFICADO, nunca CUMPLE. Verificadores por tipo en `spaudit/checks.py`.
- **Verificador Windows** (`powershell/recolectar-evidencia.ps1`).
  - Ejecuta, en solo lectura: `net accounts`, `auditpol`, `Get-ADUser`, grupos privilegiados, SMB, Defender, parches, registro, BitLocker, servicios, puertos y Graph/M365.
  - Privilegios: los de la sesión del operador; sin administrador degrada.
  - Reporta: CSV/TXT locales copiados a mano a `evidencia/`. Sin firma, hash, envío ni identidad de equipo.
  - Riesgos: vuelca datos personales del directorio; evidencia manipulable.
  - Como agente: binario firmado, privilegio mínimo, catálogo de comprobaciones firmado y declarativo (sin comandos arbitrarios), minimización de PII en origen, evidencia firmada y encadenada a la bitácora.
- **Sondas de red** (`spaudit/red.py`, `auditoria_externa.py`): objetivo e IPs fijos en código, sin validación; la «autorización» es solo la bandera `--autorizado`.

### Datos del cliente por archivo (sin copiarlos)

Sin RUT en ninguno.

- `README.md`, `PARTE.txt`, `evidencia/LEEME.txt`: nombre; `PARTE.txt` además dominio.
- `auditar.py`, `herramientas/sonda_web.py`, `spaudit/motor.py`, `spaudit/reporte.py`: nombre y dominio.
- `spaudit/__init__.py`, `spaudit/red.py`: nombre.
- `spaudit/controles_p1_p12.py`: nombre, dominio, un correo, texto del manual.
- `spaudit/controles_p13_p22.py`: nombre, dominio, una IP interna, texto del manual.
- `spaudit/controles_p23_legal.py`: dominio, 17 líneas con IPs internas y nombres de equipos, texto del manual.
- `spaudit/politica_contrasenas.py` (solo privado): palabras del contexto del cliente.
- `salida/informe-auditoria.{html,json,md}` (solo privado): resultados reales con dominio e IPs.

### Licencia, calidad, riesgos

- Sin licencia en ninguno. Herramientas externas opcionales: `nmap` (NPSL), `nuclei` (MIT), ZAP (Apache-2.0) y **WPScan, cuya licencia restringe el uso comercial**: no integrarla.
- Tests: 31 en `spaudit-corregido`, sin commitear y no ejecutados aquí; cero en `saint-patrick`.
- `gitleaks`: sin fugas (2 y 3 commits).

### ¿Publicable?

**No, bajo ninguna forma.** El historial trae datos del cliente desde el primer commit. Solo se reaprovecha el diseño, reescrito en sala limpia con un catálogo genérico (CIS/ISO): esquema de control, regla «sin evidencia no hay cumplimiento», registro de verificadores y lista de comprobaciones del recolector.
