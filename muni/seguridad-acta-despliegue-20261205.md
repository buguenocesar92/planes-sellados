# Acta de despliegue — Seguridad Graneros v1.3.13

**Fecha:** 5 de diciembre de 2026 · **Sistemas:** `seguridad-graneros` (municipio, isla `app-seguridad`) y
`discapacidad-graneros` (isla `app-inclusion`).

## 1. Qué se desplegó

| Sistema | Commit | Imagen | Migración | APK |
|---|---|---|---|---|
| `seguridad-graneros` | `f88b40ba` (código) y `4181147d` (documentación) | `ghcr.io/graneros-municipalidad/seguridad-graneros:4181147d…` | `2026_11_30_120000_minimizar_evidencia_de_cedula_presencial` → **Ran** | `v1.3.13` (10313), publicado y sincronizado al VPS |
| `discapacidad-graneros` | `f620588a` | `…/discapacidad-graneros:sha-f620588a` | `2026_12_05_090000_minimizar_evidencia_de_cedula_presencial` → **Ran** | — |

## 2. Comprobaciones (medidas, no supuestas)

| Comprobación | `seguridad-graneros` | `discapacidad-graneros` |
|---|---|---|
| Contenedores | 9/9 `healthy` | 3/3 `healthy` |
| `.ultimo-sha-desplegado` | `4181147d86759f6c2bafe60d29a1bc78635332b3` | `sha-f620588a` |
| Migraciones pendientes | 0 | 0 |
| Fase `previa` (evidencia de cédula) | 0 filas con hash | — |
| Fase `posterior` | `total=0 con_run_hash=0 no_descifran=0 columna_run_hash=no malformadas=0` | `total=0 con_run_hash=0 no_descifran=0 malformadas=0` |
| Residuo histórico (`historicas`) | 0 | — |
| `privacidad:reparar-anonimizaciones` (simulación) | 0 en las cuatro cuentas | 0 en las cuatro cuentas |
| `privacidad:diagnostico` | 2 pendientes (RAT sin declarar, delegado sin designar) | — |
| Respaldo previo a la migración | sí (lo hace el deploy) | sí |
| Corte del despliegue | 18 s (mayor tramo 17 s) | — |
| `APLICAR_MIGRACIONES` | encendida durante el despliegue, **apagada después** | idem |

## 3. Lo que cambió para quien usa el sistema

1. **La acreditación presencial ya no guarda el RUN ni un hash reversible de él.** Antes se guardaba
   `sha256(RUN)`, reversible por fuerza bruta; ahora la evidencia dice «coincide con el documento registrado» y qué
   funcionario lo acreditó. Las solicitudes ya registradas se limpiaron con una migración irreversible a propósito.
2. **El texto legal del sitio público cambió**: antes decía «se tratan según la Ley 21.719»; ahora «se tratan
   conforme a la Ley 19.628 […] El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre
   de 2027» (Ley 21.855, D.O. 23-nov-2026). **Hoy rige la Ley 19.628.**
3. **El tipo de documento con que se acredita la edad** se valida contra una lista cerrada en el servidor; antes era un
   campo de texto libre y lo tecleado quedaba en un registro que no se puede corregir.
4. **El paquete compartido pasó de 1.26.0 a 1.27.3** y después a **1.27.4**: la bitácora rechaza un RUN, la
   anonimización ya no permite correlacionar a la persona con su grupo de filas, y el comando de reparación no pisa
   marcas que la anonimización no tocó.
5. **La app de terreno** es la 1.3.13 (10313), ya servida por el servidor.

## 4. Lo que NO se cambió (y por qué)

- **La RAT y el delegado**: el mecanismo quedó listo y **cerrado** (`PRIVACIDAD_RAT_APROBADO=1` es lo único que
  declara una finalidad; `PRIVACIDAD_DELEGADO` sigue vacía porque designarlo es un acto del municipio). Declarar
  una RAT sin la aprobación del municipio habría sido firmar en su nombre.
- **`TERRENO_VERSION_MINIMA` sigue en 0**: el servidor no rechaza ningún APK viejo. Subirlo es una decisión con
  ventana de despliegue (runbook: `~/Dev/reports/muni/seguridad-terreno-version-minima-5dic.md`).
- **Las alertas técnicas no tienen destinatario**: falta `HEALTH_TO_ADDRESS` (7.498 de 7.498 corridas lo avisan).
- **El residuo histórico del número de cédula en la bitácora** de `atencionvecino` (entre el 24-ago y el 4-dic): la
  bitácora es append-only con trigger anti-`UPDATE`; quitarlo es un acto con Jurídica, no un despliegue.
- **La release 3 de telefonía 1511**: no es ancestro de `develop`; no entró.

## 5. Firmas

| Rol | Nombre | Fecha | Firma |
|---|---|---|---|
| Dirección de Seguridad Pública | | | |
| Informática | | | |
