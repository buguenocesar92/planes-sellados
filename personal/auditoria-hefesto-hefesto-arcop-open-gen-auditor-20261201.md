# Auditoría hefesto-arcop-open-gen-auditor (1-dic-2026)
Rama y commit auditados: `origin/develop` = `origin/main` · `5a592b70ba1a61bce2feda3b211ad9b960ccc8bb` (4-nov-2026), worktree `~/ai-worktrees/auditoria-20261201/hefesto-arcop-open-gen-auditor` · Stack: el mismo que `arcop-open-gen-auditor-sistema-completo` (Express 5 + React 19 + PostgreSQL/Supabase con RLS; servicio `arcop-open`; copia PHP del panel ARCOP) · Qué hace: versión anterior y reducida de la misma plataforma Gen-Auditor + ARCOP Open · Toca: auth sí / cobro no / datos personales sí

**Es una copia, y no la vigente.** Nació el 17-oct-2026 de otro zip (`ac3b348`, sin historia común con `162c79c` de `-sistema-completo`). Tiene 117 archivos; `-sistema-completo` tiene esos mismos más 11 (puente firmado, ciclo de remediación, consentimientos de ARCOP). Son idénticos `scanner.js`, `active-worker.js`, `db.js`, `index.js`, `report.js` y `arcop-open/src/{workflow,crypto,server}.js`. Lo único propio de esta copia es un arreglo de PHPStan en `src/Http/Controllers/AccionesController.php` (`55b9604`, 3+/5−). La auditoría de fondo está en `auditoria-hefesto-arcop-open-gen-auditor-sistema-completo-20261201.md`; aquí solo lo que difiere.

Alcance leído: comparación archivo por archivo con `-sistema-completo` (`diff -rq`, `git ls-files`), historial de ambos, `apps/gen-auditor/server/app.js` en sus diferencias (endpoint `PATCH /findings/:id`, consentimientos), `sql/002_runtime_role.sql` (permisos de `UPDATE` sobre `vulnerabilities`), `web/main.jsx` y `web/style.css` por búsqueda dirigida, historial con patrones de secretos (sin coincidencias).
No se leyó: el resto, por ser igual al repo vigente o una versión anterior del mismo código.

## Hallazgos

### [MEDIA] HA-1 Cualquier `owner`/`security` cierra un hallazgo como «resuelto» con un clic, sin re-escaneo ni segunda persona
- Categoría: seguridad (integridad de la evidencia de auditoría)
- Dónde: `apps/gen-auditor/server/app.js:85` (`PATCH /api/v1/findings/:id` → `UPDATE gen_auditor.vulnerabilities SET status=$2, resolved_at=…` con `status` en `in_progress|resolved|accepted`); `sql/002_runtime_role.sql:8` concede `UPDATE` sobre `vulnerabilities` al rol de la API. El repo vigente documenta este hueco como «el de mayor riesgo» y lo eliminó (`REVOKE UPDATE`, cierre solo por `close_finding()` con verificación de otra persona).
- Vector: el mismo usuario que tiene un hallazgo crítico vencido lo marca `resolved` o `accepted` con 10 caracteres de motivo; el reporte firmado deja de listarlo («hallazgos abiertos»). La firma Ed25519 del PDF certifica un estado que nadie verificó.
- Test que lo reproduce (node:test):
```js
test('no se puede marcar resuelto un hallazgo sin verificación', async () => {
  const res = await api.patch(`/api/v1/findings/${findingId}`).set(auth(security)).set('x-tenant-id', T)
    .send({ status: 'resolved', reason: 'ya lo arreglamos' });
  assert.equal(res.status, 404); // hoy: 200 y status='resolved'
});
```
- Arreglo sugerido: no corregir aquí: archivar este repo y usar `-sistema-completo`, que ya lo resuelve.

### [MEDIA] HA-2 Consentimiento con IP y user-agent del operador como evidencia del titular
- Categoría: seguridad (Ley 21.719)
- Dónde: `apps/gen-auditor/server/app.js:87-88` (`encrypt(req.ip…)`), igual que CA-2 del repo vigente.
- Vector, test y arreglo: ver CA-2 en el informe de `-sistema-completo`.

### [BAJA] HA-3 Dos repos con el mismo producto, divergidos y ambos con CI/ramas activas
- Categoría: seguridad (mantenimiento)
- Dónde: los dos repos tienen `develop`, `main`, ramas `bugfix/*` y dependabot; los arreglos de dependencias se aplican dos veces (`ec1ee28`/`504ff98`).
- Vector: un parche de seguridad aplicado en uno no llega al otro; quien despliegue desde este repo publica una versión con HA-1.
- Test que lo reproduce: no aplica.
- Arreglo sugerido: portar el arreglo de `AccionesController.php` (`55b9604`) a `-sistema-completo` si aún aplica, y archivar este repo en GitHub.

### Heredados sin cambios (ver informe de `-sistema-completo`)
- CA-6 (referencia del titular sin normalizar: `arcop-open/src/crypto.js` idéntico; `domain.js:65` igual).
- CA-7 (diálogos sin trampa de foco ni Esc: 0 `onKeyDown` en `web/main.jsx`) y CA-8 (`outline:3px solid #4fd1c580`).
- No aplica CA-1 (no hay puente), CA-3, CA-4 ni CA-5 (no hay ciclo de remediación).

## Por confirmar
- Si este repo está desplegado en algún entorno. Nada en el árbol lo indica (sin `compose.prod`); si lo está, HA-1 sube de importancia.

## Lo que está bien (breve)
- Comparte con el repo vigente el aislamiento por tenant en la base, el escáner sin shell ni SSRF, JWT/MFA por omisión y la PII cifrada. Sin secretos en el árbol ni en el historial.
