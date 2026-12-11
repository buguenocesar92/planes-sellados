# Reporte r6 (ronda 2)

- `RegistrarIncidenteEnSalaTest.php:441`: se eligió la comprobación robusta sin tildes ni mayúsculas (`Str::ascii(mb_strtolower(...))`); no se borró.
- Revisión 1: tarjeta oculta solo se enfoca; se descuenta el desplazamiento aplicado (recortado a topes); test de `preventScroll`.
