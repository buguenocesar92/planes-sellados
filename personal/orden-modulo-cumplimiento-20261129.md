César, 29-nov noche (vía dev-ec): CONVERTIR la auditoría ARCOP / Ley 21.719 / Ley 21.663 en MÓDULO de Hefesto y
FUSIONAR los repos dispersos. Entidad: HEFESTO. Arquitecto Fable 5.2; flujo brainstorming → spec → plan sellado →
construcción → revisión (Codex + Copilot). Sesión: hefesto-md-crud (ya lleva la spec de evidencia 21.719 de graduar).

Fuentes a fusionar (leer antes de diseñar; nada se copia sin revisar licencia y calidad):
- ~/Dev/personal/hefesto-laravel-arcop-panel (ARCOP Laravel, el más maduro: base del módulo).
- ~/Dev/personal/hefesto-arcop-open-gen-auditor (= arcop-open-gen-auditor-sistema-completo, duplicado): ARCOP Open y
  Gen-Auditor en Node/React/Supabase. Solo como REFERENCIA de diseño (bitácora sellada SHA-256, plazos, hallazgos,
  verificación DNS, PDF firmado Ed25519, escaneo autorizado); se rehace en Laravel.
- ~/Dev/personal/spaudit-corregido y buguenocesar92/hefesto-auditoria-saint-patrick: auditoría automática manual →
  controles → verificación. Generalizar a cualquier manual/política; el verificador Windows queda como AGENTE que corre
  el cliente. Quitar todo dato del cliente Saint Patrick (no puede entrar al módulo).
- ~/Dev/personal/mvp/hefesto-probanza: eje de evidencia (consentimientos ARCOP + anonimizador).

Diseño pedido: paquete/módulo del núcleo (p. ej. hefesto-laravel-cumplimiento, generado/consumido por hefesto-scaffold)
con: ARCOP; evidencia automática (strix/gitleaks, Trivy/CVE, respaldos y restauración, WCAG, solicitudes ARCOP) en
bitácora sellada; auditoría de controles desde manuales; registro de incidentes Ley 21.663 con plazos; informe mensual
firmado (R10). Dashboard del CLIENTE en Inertia+React sin VPN; operación en Filament tras VPN; mismas Actions (ver
DECISIÓN en orden-hefesto-top-20261129.md). El módulo junta evidencia: NO certifica cumplimiento.
Debe poder generarse con `entidad: muni` desde el scaffold (sin marca ni datos de Hefesto), para que la Municipalidad
corra SU propia instancia en su infraestructura.
Fusión de repos (último paso, con el módulo ya integrado y verde): archivar en GitHub los duplicados
(arcop-open-gen-auditor-sistema-completo, hefesto-arcop-open-gen-auditor, spaudit-corregido, hefesto-probanza) con un
README que apunte al módulo. Archivar es reversible; no borrar nada. hefesto-auditoria-saint-patrick queda aparte
(entregable de ese cliente).
Avance en ~/Dev/reports/personal/avance-20261129.md; aviso a dev-ec al tener spec y al terminar.

AGREGADO (César, 29-nov): el módulo se publica como OPEN SOURCE (open-core): el núcleo del módulo (ARCOP, bitácora
sellada, auditoría de controles, registro de incidentes) en repo público con licencia, README en inglés y español,
SECURITY.md y CONTRIBUTING; lo diferencial del negocio (hosting gestionado, informe mensual firmado, integraciones de
pago) queda en Hefesto privado. Diséñalo desde el inicio así: sin datos, hostnames, IPs ni marcas de clientes en el
repo público, configuración por .env.example y tests que corran sin servicios privados. La licencia final la decide
César con el informe ~/Dev/reports/personal/open-source-candidatos-20261129.md (en curso).
