# Hallazgos ALTO de semgrep en el ecosistema — 2026-10-29

Fuentes: `patrones-ecosistema-2026-10-29-semgrep.md` (con semgrep) y `patrones-ecosistema-2026-10-29.md` (sin semgrep).

## 1. Totales

- **Repos analizados:** 132 con semgrep. El reporte sin semgrep trae 133: falta `sav-recuperacion-20261020` en el de semgrep.
- **Repos con error:** 0 (según el encabezado del reporte).
- **Timeouts:** 103 archivos en 18 repos. Además hay 37 archivos con PartialParsing y 1 con Syntax (`rescate-admin-muni`).
- **Repos con archivos sin analizar:** 20 (141 archivos en total).
- **Hallazgos ALTO:** 29 en 14 repos. El reporte sin semgrep marca 0 porque no ejecuta semgrep.

## 2. Repos con hallazgos ALTO (de mayor a menor)

El reporte no nombra la regla de semgrep: en cada hallazgo el campo aparece como `?`. Lo que sí dice es que son hallazgos de seguridad, no olores de diseño.

| Repo | Entidad | ALTO | Regla / tipo | Archivos sin analizar |
| --- | --- | --- | --- | --- |
| plataforma-graneros | muni | 5 | no indicada (hallazgo de seguridad) | 6 |
| feria-graneros | muni | 4 | no indicada (hallazgo de seguridad) | 8 |
| seguridad-graneros | muni | 4 | no indicada (hallazgo de seguridad) | 9 |
| licencias-graneros | muni | 3 | no indicada (hallazgo de seguridad) | 8 |
| discapacidad-graneros | muni | 2 | no indicada (hallazgo de seguridad) | 7 |
| scaffold-laravel-filament-pwa | muni | 2 | no indicada (hallazgo de seguridad) | 8 |
| hefesto-scaffold | personal | 2 | no indicada (hallazgo de seguridad) | 8 |
| web-graneros | muni | 1 | no indicada (hallazgo de seguridad) | 7 |
| rrhh-graneros | muni | 1 | no indicada (hallazgo de seguridad) | 7 |
| atencionvecino | muni | 1 | no indicada (hallazgo de seguridad) | 0 |
| dispositivos-graneros | muni | 1 | no indicada (hallazgo de seguridad) | 8 |
| ferias-api-graneros | muni | 1 | no indicada (hallazgo de seguridad) | 8 |
| paginaweb-graneros | personal | 1 | no indicada (hallazgo de seguridad) | 8 |
| recordatorios | personal | 1 | no indicada (hallazgo de seguridad) | 8 |

Top 5: plataforma-graneros (5), feria-graneros (4), seguridad-graneros (4), licencias-graneros (3), y empate en 2 entre discapacidad-graneros, scaffold-laravel-filament-pwa y hefesto-scaffold.

Observación de entidad: `paginaweb-graneros` aparece clasificado como `personal` en el reporte. Por el nombre parece de la Municipalidad de Graneros; conviene verificar la entidad antes de tratarlo como personal.

## 3. Repos con timeout o error de semgrep (resultado no confiable)

- **Con timeout (18):** web-graneros, licencias-graneros, feria-graneros, discapacidad-graneros, control-acceso-graneros, seguridad-graneros, rrhh-graneros, credenciales-graneros, plataforma-graneros, rescate-admin-muni, scaffold-laravel-filament-pwa, dispositivos-graneros, ferias-api-graneros, hefesto-portal, hefesto-scaffold, hefesto-studio-docker, paginaweb-graneros, recordatorios.
- **Solo PartialParsing (2):** SIGDOM, hefesto-lead-finder.
- **Syntax (1):** rescate-admin-muni (además de sus timeouts).

Consecuencia: 13 de los 14 repos con ALTO tienen archivos sin analizar (todos menos atencionvecino). Los conteos ALTO son un mínimo, no un total.

## 4. Conclusión

Sí hay hallazgos ALTO (29 en 14 repos), así que no es cero. Ninguno está confirmado por una regla nombrada y varios repos tienen archivos sin analizar, así que hace falta reejecutar semgrep sobre los archivos con timeout antes de dar la lista por completa.
