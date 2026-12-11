> **ARCHIVADO (6-dic-2026):** César canceló el piloto CAS→Hefesto y el compilador. No se construye. Solo queda una API fina de pagos sobre los SP TES_* (carril aparte).

# CAS → Hefesto, piloto Convenios: planificación (6-dic-2026)

Estado: **solo planificación**. Es zona sensible: la construye Codex desde el 10-dic y la revisa Opus. Fuentes:
- `~/Dev/proyectos/arquitectura_y_especificaci_n_compilador_cas_a_hefesto.md`;
- el prompt «prueba_end_to_end_pagos_cas» (Drive);
- `API_REST_PAGOS_CAS.md` (Drive).

## Compuertas previas (bloquean la construcción)

| # | Compuerta | Quién | Bloquea |
|---|---|---|---|
| G1 | **Revisión del contrato con CAS Chile.** Hay que confirmar que el contrato y la Ley 17.336 (en especial el art. 71 Ñ sobre ingeniería inversa para interoperabilidad) permiten leer los cuerpos de los SP (`sp_helptext`), minar los ejecutables VB6 (Motor B) y usar trazas `.xel` (Motor C). | César / Jurídica | Fase 1 de la E2E, el compilador entero y la extracción de reglas. |
| G2 | **El clon `caschile-test` está anonimizado de verdad.** Conteo de RUT con dígito verificador válido = 0 en las tablas de personas. `Comun.dbo.Usuario.Usuar_Clave` vacío o rotado. Nada que apunte a `192.168.1.43` en connection strings, servidores vinculados ni `sys.servers`. | Codex (solo lectura) y evidencia | Todo uso del clon. |
| G3 | **winmcp / CAS Desktop.** Solo si el `.exe.config` y el registro (`HKLM\SOFTWARE\WOW6432Node\CASCHILE\Conexion_*`) ya apuntan al clon. Nunca se edita la configuración de un cliente que apunte a producción. Si no se cumple, se omite la Fase 4.2 del prompt y todo se valida por SQL. | César | Fase 4.2. |

Hallazgo que César debería conocer: según el documento de arquitectura, CAS guarda la clave de `sa` recuperable en el registro y las claves de usuario con un desplazamiento César +6. Si el clon se hizo copiando producción sin limpiar `Comun.dbo.Usuario`, el Xeon guarda credenciales reales de funcionarios fácilmente reversibles. Esto se verifica en G2 antes de cualquier otra cosa.

## Carril 1: E2E de pagos contra el clon (después de G1 y G2)
Sigue el prompt del Drive, con estos ajustes:
1. **Antes de empezar:**
   - respaldo `BACKUP DATABASE … TO DISK='/var/opt/mssql/backup/pre_test_pagos.bak'` y comprobación con `RESTORE VERIFYONLY`;
   - verificación automática de que el host es el contenedor local, con el test G2 en rojo si aparece `192.168.1.43`.
2. **Fase 1:** solo se leen columnas de códigos (`Codigo_Area`, `Item_Pago`, `Departamento`, `NumeroCaja`, `Establecimiento`, `Forma_PagoNueva`). Las columnas de personas (RUT, nombre, dirección) nunca se consultan, ni siquiera en el clon.
3. **Fases 2 y 3:** igual que el prompt (dentro de `BEGIN TRAN…ROLLBACK`, y después persistente con `TEST-SBX-LIVE-001`). La idempotencia se prueba con la misma clave: no se consume un segundo correlativo.
4. **Fase 5:** el informe va a `~/Dev/reports/muni/cas-e2e-pagos.md`, no a `~/Dev/proyectos`, y no incluye valores de personas.
5. **Después:** se restaura `pre_test_pagos.bak` y se verifica con un conteo de filas igual al de antes.

## Carril 2: spec del piloto Convenios (`CNV_*`), patrón strangler
- **Lectura, no portabilidad.** La isla de Convenios lee CAS (vistas o SP de lectura, con un usuario SQL de solo lectura y mínimo privilegio, nunca `sa`) y escribe en su propia base. No se copia ni se traduce código de CAS. Las reglas (IPC, multa, cuotas) se especifican desde el comportamiento observado en la paridad, no desde el código descompilado, mientras G1 no diga lo contrario.
- **Motor en el scaffold**, con soporte de decoradores en `hefesto-scaffold`. Lo coordina dev-8e; la isla se genera con `entidad: muni`.
  - `@sequence(scope=[...])`: folio atómico por ámbito, con su test de concurrencia (N procesos sin huecos ni duplicados).
  - `@audited(immutable=true)`: historial append-only; el UPDATE y el DELETE del historial fallan en la base.
  - `@retention(...)`: plazo por modelo más un comando de purga con dry-run y bitácora (sin RUN).
  - `@tenantScope("codigo_area")`: global scope obligatorio; un test de IDOR entre áreas.
- **Paridad (shadow mode):** `golden_convenios.json` con casos sintéticos, nunca reales. Ejecución dual clon ↔ isla, montos en CLP al peso. El reemplazo en producción no ocurre sin el 100 % de paridad más la aprobación de César.

## Fuera de alcance hoy
- El compilador `cas-to-hefesto` (Motores B y C), por G1.
- Cualquier conexión a `192.168.1.43` y cualquier escritura en CAS de producción.
- La doble escritura hacia los SP de Tesorería en producción (strangler, fase 2): requiere su propio plan y la decisión de César.

## Próximo paso (10-dic, Codex)
1. Si G1 está resuelto, plan sellado `cas-g2-clon-anonimizado`: solo lectura, entrega conteos.
2. Plan sellado `cas-e2e-pagos`, solo si G2 está en verde.
3. Plan sellado `scaffold-decoradores-convenios` en hefesto-scaffold (coordinar con dev-8e).
