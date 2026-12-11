# Manual v4 — informe de cambios (app de terreno 1.3.13, 5 de diciembre de 2026)

**Origen:** `manual-v3-texto.md` (1.186 líneas, 13 capítulos + 5 anexos, 118 marcadores `[CAPTURA: …]`).
**Salida:** el mismo archivo, editado en el lugar.
**Copia del anterior:** `manual-v3-texto.antes-de-1.3.13.md` (idéntico byte a byte al `manual-v3-texto.md` previo a la edición; md5 `7f01a39f646d87d17ecb70f01b84503f`).
**Hechos de origen:** release `v1.3.13` publicada el 5 de diciembre de 2026 y ya sincronizada al servidor (que sirve `version_code` 10313); paquete `laravel-muni-shared` 1.26.0 → 1.27.3; comando nuevo `privacidad:comprobar-evidencia-cedula`.

Se aplicaron **6 cambios de texto** más **1 bloque nuevo** (§3.6). **No se cambió** ningún encabezado, ningún pie de imagen, ningún marcador `[CAPTURA: …]` ni ningún otro texto ya verificado.

---

## 1. Cambios aplicados

| Línea | Sección | Antes | Después |
|---|---|---|---|
| 142 | 2.2 (nota) | «La app de terreno vigente es la **1.3.12** (4 de diciembre de 2026).» | «La app de terreno vigente es la **1.3.13** (5 de diciembre de 2026).» |
| 200 | 2.4 (nota) | «La guía de «Inicio automático» viene con la app 1.3.12.» | «La guía de «Inicio automático» viene con la app 1.3.12 y con las posteriores.» |
| 253 | 3.1 (nota) | «La versión publicada es la **1.3.12** (4 de diciembre de 2026). El servidor que entrega la app todavía sirve la **1.3.11** porque la sincronización no se ha lanzado: por eso un teléfono puede estar en 1.3.11 y ver el aviso «Hay una versión nueva de la app».» | «La versión publicada es la **1.3.13** (5 de diciembre de 2026) y ya está sincronizada al servidor que entrega la app, que sirve esa misma versión. Por eso un teléfono que quedó en una versión anterior (1.3.11 o 1.3.12) ve el aviso «Hay una versión nueva de la app» hasta que la instala.» |
| 304 | 3.5 (paso 5) | «…se publica como una versión numerada (la última al 4 de diciembre de 2026 es la **1.3.12**) y cada teléfono la baja por su cuenta…» | «…se publica como una versión numerada (la última al 5 de diciembre de 2026 es la **1.3.13**) y cada teléfono la baja por su cuenta…» |
| 312 | 3.6 (intro) | «La app del terreno lleva su propio número de versión: la última es la **1.3.12**, del 4 de diciembre de 2026.» | «La app del terreno lleva su propio número de versión: la última es la **1.3.13**, del 5 de diciembre de 2026.» |
| 317 | 3.6 (tabla, fila nueva) | — (no existía) | «\| 5 de diciembre de 2026 (app de terreno 1.3.13) \| La evidencia de la acreditación presencial deja de guardar el RUN, ni siquiera como hash reversible; el tipo de documento se valida contra una lista cerrada en el servidor; el texto legal del pie del sitio y del formulario de denuncia pasa a la Ley 19.628, la que rige hoy; el paquete `laravel-muni-shared` sube a 1.27.3 y ya no acepta un RUN en la bitácora de evidencia; el comando `privacidad:comprobar-evidencia-cedula` para el municipio; la app de terreno 1.3.13. \|» |
| 327-346 | 3.6 (entrada nueva) | — (no existía) | Bloque **«5 de diciembre de 2026 (app de terreno 1.3.13)»** con el mismo formato de la entrada del 4-dic: «Qué se agregó» (6 ítems), «Quién lo usa» (5 destinatarios) y «Qué cambia para él» (4 efectos). Va entre la entrada «5 de diciembre de 2026» y la del «4 de diciembre de 2026 (app de terreno 1.3.12)»; el orden de la tabla y de las entradas queda descendente. |

La fila y la entrada nuevas van después de la del 5-dic y antes de la del 4-dic, para no mover texto ya verificado: el bloque del 4-dic queda al final y el orden descendente por fecha se mantiene.

---

## 2. Lo que ya estaba correcto y no se tocó

| Sección | Qué dice | Por qué no se cambió |
|---|---|---|
| 5.1 (líneas 432-433) | El pie del sitio y el marco de la denuncia ya están transcritos con la redacción nueva: «se tratan conforme a la Ley 19.628… El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.» | Ya refleja el cambio de texto legal del 5-dic. Solo se lo menciona como novedad en §3.6. |
| 4.3 (línea 424) | «Entrar con la huella en la app de terreno (app 1.3.10 o posterior…)» | No dice cuál es la versión vigente; «1.3.10 o posterior» sigue siendo exacto con la 1.3.13. |
| 8 (app de terreno) | Sin ninguna mención de número de versión. | Nada que actualizar: la sección describe el flujo del patrullero, no la versión del APK. |
| 10 (jefatura) | Sin ninguna mención de número de versión. | Nada que actualizar. |
| 1.4 (línea 95) | «Al 5 de diciembre de 2026, en producción: la app del vecino está apagada…» | Sigue siendo cierto; el 5-dic no cambió esos interruptores. |
| 9.7 (línea 957) | «El sistema no guarda el número de la cédula: comprueba que coincide con el documento registrado y guarda solo quién acreditó y que coincidió.» | Coherente con la 1.3.13 (la evidencia conserva solo `coincide_con_documento_registrado` y `funcionario_id`). No se tocó para no duplicar el texto nuevo de §3.6. |

---

## 3. Verificación

**Marcadores `[CAPTURA: …]` intactos.** 118 al inicio de línea (119 en total, el de más está en la advertencia de la línea 7, dentro de la frase que explica la convención). El `diff` de los marcadores extraídos entre la copia anterior y el archivo editado sale vacío: ni una coma ni un pie de imagen cambió.

```
diff <(grep -o "\[CAPTURA:[^]]*\]" manual-v3-texto.antes-de-1.3.13.md) \
     <(grep -o "\[CAPTURA:[^]]*\]" manual-v3-texto.md)   →  sin diferencias
```

**No queda «1.3.11» ni «1.3.12» como app vigente.**

```
grep -n "vigente.*1\.3\.1[12]\|1\.3\.1[12].*vigente" manual-v3-texto.md   →  (vacío)
```

Las únicas apariciones que quedan de esas dos versiones son históricas o deliberadas:

| Línea | Mención | Por qué se queda |
|---|---|---|
| 200 | «viene con la app 1.3.12 y con las posteriores» | Dice cuándo llegó la guía de «Inicio automático». |
| 253 | «un teléfono que quedó en una versión anterior (1.3.11 o 1.3.12)» | Es el caso del teléfono desactualizado, que es el que ve el aviso «Hay una versión nueva de la app». |
| 318, 348-362 | Entrada histórica del 4 de diciembre de 2026 (app de terreno 1.3.12) | Ya verificada; no se toca. |
| 424 | «app 1.3.10 o posterior» | Requisito de la huella, no versión vigente. |

**Las menciones de «Ley 21.719» llevan la coletilla.** Eran 6 líneas y las 6 ya la traían; con la entrada nueva de §3.6 son 7 y las 7 la traen:

```
grep -n "Ley 21\.719" manual-v3-texto.md | grep -v "entra en vigencia el 15 de octubre de 2027"   →  (vacío)
```

| Línea | Mención |
|---|---|
| 33 | «Marco legal en una línea». |
| 332 | Nueva: §3.6, entrada del 5-dic (app de terreno 1.3.13). |
| 454, 455 | §5.1: pie del sitio y pie del formulario de denuncia. |
| 964 | §9.7: marco legal de las solicitudes ARCOP. |
| 1085 | §12.5: borrado y anonimización por plazo. |
| 1128 | §13.3: marco legal. |

---

## 4. Comprobación de los datos nuevos contra el código

Verificado en `/home/cesar/Dev/muni/seguridad-graneros`, `origin/main` (`f88b40ba`, merge de PR #415):

| Afirmación del manual | Comprobación |
|---|---|
| «el paquete `laravel-muni-shared` sube a 1.26.0 a 1.27.3» | `composer.json:31` → `"muni-graneros/laravel-muni-shared": "^1.27.3"`. |
| «la evidencia … ya no guarda el RUN, ni siquiera como un hash reversible» | `app/Privacidad/MinimizadorDeEvidenciaDeCedula.php`: la evidencia queda en `['coincide_con_documento_registrado' => …, 'funcionario_id' => …]`, sin `run_hash`. |
| «el tipo de documento … se valida contra una lista cerrada en el servidor («Cédula de identidad», «Pasaporte», «Certificado de nacimiento», «Otro documento oficial»)» | `app/Privacidad/TipoDeDocumentoDeAcreditacion.php`: enum con esas cuatro etiquetas. |
| «el comando `privacidad:comprobar-evidencia-cedula` … con las fases `previa`, `posterior`, `limpiar` e `historicas`» | `app/Console/Commands/ComprobarEvidenciaDeCedula.php`: `$signature = 'privacidad:comprobar-evidencia-cedula {fase : previa|posterior|limpiar|historicas} …'`. |

---

## 5. Pendiente (no se hizo, no estaba en el encargo)

1. **No se regeneró el PDF.** `manual-seguridad-graneros-v4.md` (el `.md` con las imágenes) y `manual-seguridad-graneros-v1.2.pdf` siguen con el texto anterior. Hay que volver a correr `merge-manual.py` + `informe-graneros` para que el PDF incluya la 1.3.13.
2. **Las capturas 13, 14, 15, 78 y 90 ya son de la 1.3.13** (según `capturas-version-unificada.md`), así que las imágenes no necesitan rehacerse; solo hay que volver a compilar el PDF.
3. **`manual-seguridad-graneros-v4.md`** es un archivo aparte que también contiene el texto viejo (con las imágenes): queda desincronizado respecto de `manual-v3-texto.md` hasta que se regenere.
