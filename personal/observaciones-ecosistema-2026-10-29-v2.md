# Observaciones del ecosistema, v2 (2026-10-29)

Comparación del reporte final `patrones-ecosistema-2026-10-29.md` contra el anterior (`.pre-m10.OBSOLETO.md`) y contra `observaciones-ecosistema-2026-10-29.md`. Solo nombres y conteos; no se copió código ni datos de los repos. No se aplicó ningún cambio.

## 1. Totales del reporte nuevo

- Repos analizados: 133, ninguno con error.
- Con hallazgos: 111. De ellos, 110 tienen conveniente = sí y 1 solo tiene sugerencia (plataforma-graneros).
- Limpios: 22. Once de esos 22 tienen lenguaje "desconocido": su 0 indica que no hay código reconocido, no que estén verificados como limpios.
- Fallaron o con timeout: 0. El reporte anterior tenía 3 con error de ruta.
- Archivos sin analizar: el reporte no declara ninguno (no aparecen marcas de muestreo ni "sin dato").
- Hallazgos totales: 4.195, todos de severidad BAJO. La columna Alto es 0 porque semgrep no corrió, así que no hay medición de hallazgos altos.

## 2. Diferencias con el reporte anterior

- Repos: 135 pasan a 133. muni-kit-host y sistema-universal ya no aparecen; el anterior los marcaba como "la ruta no existe". No consta si cambió el manifiesto.
- Errores: 3 pasan a 0. rescate-admin-muni ahora se analiza: 158 hallazgos, conveniente = sí.
- Con hallazgos: 110 pasa a 111 (entra rescate-admin-muni). Limpios: 22 se mantienen. Conveniente = sí: 109 pasa a 110.
- Cambio en repos comunes: solo hefesto-lead-finder. Pasó de 7.753 hallazgos (muestra de 5.000) a 202, sin muestra. El método reportado pasó de 72 a 97 líneas. Los otros 131 repos comunes tienen el mismo conteo, patrón y conveniencia.
- El reporte nuevo usa el detector instalado en /usr/local/bin; el anterior usaba una copia de worktree. El cambio de lead-finder no está explicado en el reporte; no lo atribuyo al cambio de detector sin confirmarlo.

## 3. Top 10 por hallazgos (no hay altos medidos)

Como la columna Alto es 0 en todos los repos, el ranking es por total de hallazgos (todos BAJO):

1. seguridad-graneros (muni): 694
2. hefesto-portal (personal): 323
3. hefesto-lead-finder (personal): 202
4. scaffold-laravel-filament-pwa (muni): 201
5. ferias-api-graneros (muni): 164
6. rescate-admin-muni (muni): 158
7. dispositivos-graneros (muni): 156
8. recordatorios (personal): 150
9. paginaweb-graneros (personal): 145
10. web-graneros (muni): 145

Nota: los 5 ejemplos que el detalle muestra de rescate-admin-muni están todos en `prod-bundles/` (JS minificado). Puede ser ruido de código generado; hay que verificarlo antes de planear algo. Los ejemplos de los demás repos del top 10 son código fuente. El detalle muestra como máximo 5 hallazgos por repo; los totales salen de la matriz.

## 4. Observaciones previas

Siguen vigentes:
- Los 109 accionables de la nota anterior mantienen el mismo repo, patrón y conveniencia = sí.
- 108 mantienen el mismo impacto. hefesto-lead-finder tiene impacto actualizado (97 líneas, no 72).
- La sugerencia de plataforma-graneros (conveniencia = no) se mantiene.
- "Plan individual: pendiente" no se puede verificar con estos archivos; es la situación declarada en la nota original.

Ya no aplican:
- La nota "muestra 5000/7753" de hefesto-lead-finder: el reporte nuevo no muestrea.

Nuevas, sin observación previa:
- rescate-admin-muni: 157 accionables en la matriz. Antes era error de ruta. Requiere validación porque los ejemplos son bundles minificados.
