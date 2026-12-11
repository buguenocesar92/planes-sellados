# hefesto-scaffold — traductor E1, carril 4c: acciones por operación (traductor-acciones, r2)

Fecha: 2-3 de diciembre de 2026. Rama `feature/traductor-e1`, PR #182 (borrador, hacia develop).
Veredicto: APROBADO por Codex (revisión 2; fuera de zona sensible es final).

## Qué quedó
- Runtime de acciones: una clase por operación y por consulta sobre las tablas, con catálogo (Command) y reloj/ids
  intercambiables (Strategy); el ejecutor acepta un generador de ids.
- Candado real (rechaza ArrayStore/NullStore fuera de pruebas, `lockForUpdate` sobre la raíz), actor desde el usuario
  autenticado, step-up MFA también para super_admin, rollback con trigger.
- Puertos nulos de boleta y cobro; tests de dorados emitidos con el módulo.
- Medición POS (variante A, lector integrado): 170/170 operaciones y 20/20 consultas; 190 dorados coinciden
  (piso 26 y 10).
- Commits: 7b7793b5, e4de3f3a, f8edcfa1, 4d360deb, 388b5955, 1c06c277, 3799064c.

## Proceso
r1 construyó todo; tres comandos del plan no podían dar 0 (PHPStan con `tests/` fuera de `phpstan.neon` y un aviso de
patrón ignorado en análisis parcial; árbol del POS con tres cambios ajenos; skill sin git). El r2 los corrigió
(`phpstan-carril.neon`) y rehízo la evidencia (33/33).

## Atención
- Cambiaron las constantes SHA-256 de dos fixtures (`sistema`, `informe-observar`) porque observar se regeneró con
  los programas del lector; `modulo` no cambió.
- Sin verificar: el `DoradosTest.php` emitido dentro de un proyecto generado, MariaDB/PostgreSQL y el CI del PR #182
  (Actions de la cuenta personal sin facturación; final remoto pendiente con el comando nuevo).
