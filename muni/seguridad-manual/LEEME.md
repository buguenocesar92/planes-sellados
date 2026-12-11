# Manual de usuario — Seguridad Graneros (5 de diciembre de 2026)

Qué hay en esta carpeta y cómo se regenera.

## Archivos

| Archivo | Qué es |
|---|---|
| `manual-seguridad-graneros.md` | El borrador del 1-dic (base sobre la que se trabajó). **No es el entregable**: tiene los marcadores `[CAPTURA: …]` y textos viejos. |
| `manual-v2-texto.md` | Texto actualizado (62 bloques), con los marcadores intactos. |
| `manual-v3-texto.md` | **Texto final**: 36 correcciones más, todas verificadas contra el código (`verificacion-manual-5dic.md`). 118 marcadores intactos. |
| `manual-seguridad-graneros-v4.md` | El texto final con las imágenes puestas: `![…](img/captura-N.webp)`. Es el `.md` que se imprimió. |
| `manual-seguridad-graneros-v1.2.pdf` | **El entregable**: 123 páginas, con el escudo y la maquetación de la Municipalidad. |
| `img/captura-N.webp` | Las capturas. |
| `img/variantes/` | Variantes (tema oscuro, teléfono, etc.) que no entran en el PDF. |
| `guia-capturas.md` | Cómo se levantó el entorno de demo y cómo se toman las capturas. |
| `arrancar-demo-local.sh` | Levanta el entorno de demo (app en `:8099`, MariaDB en contenedor). |

## De dónde sale cada cosa

| Informe | Qué aporta |
|---|---|
| `novedades-5dic.md` | Qué está en producción y qué no; el texto final de «3.6 Novedades por versión». |
| `por-confirmar-resueltos.md` | Los 15 `[POR CONFIRMAR]`: 11 resueltos, 2 parciales, 1 depende del municipio. |
| `textos-ley-5dic.md` | Los textos legales (la Ley 21.719 entra el 15-10-2027; hoy rige la 19.628). |
| `catalogo-revision-5dic.md` | El catálogo funcional contra el código: qué CAS están obsoletos y cuáles faltan. |
| `capturas-estado-5dic.md` | Las 120 filas con su ruta, rol, estado, viewport y modo. |
| `capturas-1-75.md`, `capturas-76-120.md`, `capturas-terreno-correo.md`, `capturas-retomadas.md` | Qué se tomó y cómo. |
| `verificacion-manual-5dic.md` | El manual contra el código: ~250 citas textuales, los 22 plazos, los roles, los códigos. |
| `manual-v3-cambios.md` | Las 36 correcciones del texto final, con su origen. |

## Capturas que NO se pudieron tomar (y por qué)

| N.º | Qué son | Por qué |
|---|---|---|
| 1 a 5 | Instalar la app de terreno (código de inscripción, instalador de Android, permiso) | Son del sistema `dispositivos-graneros`, no de seguridad-graneros: el código de inscripción es de un solo uso y vence a 24 h. |
| 66 a 71, 75 | Telefonía 1511: franja «Sonando», columna de llamadas, «Registrar desde esta llamada», modo laboratorio | La release 3 de telefonía **no está publicada**: sus ramas no son ancestro de `develop`. |
| 72 a 74 | Transcripción en vivo (F5b) | Misma release; además el manual la omite a propósito porque la función está apagada. |

## Cómo se regenera el PDF

```bash
cd ~/Dev/reports/muni/seguridad-manual
python3 /tmp/seg-watch/merge-manual.py        # texto final + imágenes → manual-seguridad-graneros-v4.md
~/.local/bin/informe-graneros manual-seguridad-graneros-v4.md \
  -o manual-seguridad-graneros-v1.2.pdf \
  --subtitulo "Manual de usuario: instalación, ingreso, roles y flujos" \
  --linea "Dirección de Seguridad Pública · Manual de usuario" \
  --clasificacion "Uso interno" --version "1.2" --fecha "2026-12-05"
```

La versión sube 0.1 sola cada vez que cambia el `.md` de origen.

## Lo que queda pendiente de decisión del municipio

1. Si este manual (13 capítulos) reemplaza a los nueve manuales por rol del repo (`docs/manual/roles/`) o conviven.
2. Si se retira `docs/manual/MANUAL_USUARIO.pdf` (plantilla heredada de otro sistema, versionada).
3. Si el pie puede nombrar la Ley 19.628 como la vigente hoy.
4. El nombre de la persona encargada de Gestión de riesgo (el rol existe; la pantalla no).
