# OCR: auditoría de torch, torchvision y ONNX Runtime omitidos

Fecha: 2026-10-27. Solo metadatos/JSON y código fuente públicos; no se descargaron ruedas ni se construyeron imágenes, no se cambió el repositorio ni se contactó producción.

## Resultado verificable

**Hay un CVE confirmado de torchvision que el inventario anterior no cubría.** El Dockerfile de OCR instala `torchvision==0.28.0+cpu`; el registro CNA de **CVE-2026-65918** marca afectadas las versiones hasta 0.28.0, por un acceso fuera de límites en el lector GIF que puede provocar caída del proceso o divulgación de memoria. El sufijo CPU no se considera una corrección del decoder. [Registro CVE primario](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/65xxx/CVE-2026-65918.json), [commit de corrección del mantenedor](https://github.com/pytorch/vision/commit/4e05dc22f5f050a9528cc0ea09ceca6cdaf8f4ed).

El registro fue publicado el 23-jul y actualizado el 17-sep de 2026; CVSS 3.1/4.0 registrado 7.1. El archivo crudo se guardó como `ocr-torchvision-CVE-2026-65918.json`. La auditoría previa `cve/plataforma-graneros_ocr-python.json` ni siquiera contenía torch, torchvision u onnxruntime, porque se auditó requirements.txt sin resolver dependencias y el Dockerfile los instala por separado (`ocr/Dockerfile:14,43`).

## Contraste de agregadores

| Paquete instalado en fuente | PyPI JSON por versión pública | OSV querybatch exacto | Conclusión |
|---|---|---|---|
| torch 2.13.0+cpu | `torch/2.13.0`: vulnerabilities vacío | 2.13.0 y 2.13.0+cpu: sin resultados | Sin aviso directo devuelto por esas consultas, no prueba ausencia de fallos/transitivas |
| torchvision 0.28.0+cpu | `torchvision/0.28.0`: vacío | 0.28.0 y 0.28.0+cpu: sin resultados | **Falso limpio de cobertura** frente al CNA que sí declara afectado el paquete PyPI torchvision |
| onnxruntime 1.27.0 | `onnxruntime/1.27.0`: vacío | 1.27.0: sin resultados | Sin advisory directo devuelto; no subirlo por rutina ni declararlo auditado en toda su imagen |

Fuentes primarias consultadas: [PyPI torch](https://pypi.org/pypi/torch/2.13.0/json), [PyPI torchvision](https://pypi.org/pypi/torchvision/0.28.0/json), [PyPI onnxruntime](https://pypi.org/pypi/onnxruntime/1.27.0/json), [API OSV](https://api.osv.dev/v1/querybatch), además del CNA enlazado arriba. Los JSON recortados de PyPI y la petición/respuesta OSV completos están en esta carpeta con prefijo `ocr-`. No se usa el contador cero del agregador para negar el aviso primario.

## Release candidata comprobada, sin instalar

Existe una solución publicable sin compilar Torch: **torch 2.14.1+cpu + torchvision 0.29.1+cpu**, disponibles en el índice CPU oficial para **CPython 3.14, Linux x86_64, manylinux_2_28**. Los METADATA de esas ruedas se leyeron por PEP 658, sin descargar las ruedas. TorchVision exige torch >=2.14.0, Python >=3.10 y excluye Python 3.14.1; por tanto la pareja propuesta satisface el requisito declarado y debe probarse en la imagen final. [Índice CPU torch](https://download.pytorch.org/whl/cpu/torch/), [índice CPU torchvision](https://download.pytorch.org/whl/cpu/torchvision/).

| Artefacto candidato | SHA-256 anunciado en el índice oficial |
|---|---|
| torch-2.14.1+cpu-cp314-cp314-manylinux_2_28_x86_64.whl | 35103e180214793207f95d7e12e100ecba3ace6f5fb37e1fcefbb07e096ed180 |
| torchvision-0.29.1+cpu-cp314-cp314-manylinux_2_28_x86_64.whl | 265b7c27a54bd17fad35494e478ddcf9028187898a8b1c73df515b8be83bc44f |

Se verificó por la API de comparación GitHub que el tag v0.29.1 contiene el commit corrector: `status=ahead`, `behind_by=0`, merge-base igual a `4e05dc22f5f050a9528cc0ea09ceca6cdaf8f4ed`. No se inventó una versión ni se infirió corrección solo por el número. [Comparación primaria](https://api.github.com/repos/pytorch/vision/compare/4e05dc22f5f050a9528cc0ea09ceca6cdaf8f4ed...v0.29.1).

Los candidatos públicos también devuelven cero advisories en PyPI; esa observación se registra con el mismo límite de cobertura. Los metadatos/índices y la prueba de ascendencia se guardaron en `ocr-candidato-*.json`. No se comprobó wheel para otra arquitectura/versión Python: si la plataforma real difiere de cp314/Linux x86_64 o es Python 3.14.1, el build debe parar en lugar de compilar desde fuente.

## Alcance del decoder en esta aplicación

En la fuente `plataforma-graneros@origin/develop:36f32d8`, `ocr/app.py:419-425` convierte las entradas con Pillow (PDF mediante pdf2image); `:712-713` obtiene un ndarray y `:746-748` lo entrega a EasyOCR. No hay llamada directa a torchvision.io.decode_gif/decode_image/read_image en esa aplicación. Esto **no demuestra explotabilidad** del CVE por el endpoint actual ni elimina el componente vulnerable instalado.

La corrección debe añadir: una prueba de trazado del endpoint con GIF válido que confirme que el flujo fuente sigue pasando por Pillow/ndarray; una regresión acotada del decoder nativo en proceso hijo **solo tras comprobar que se instaló la versión candidata**; importación/operador NMS de torch/vision y una lectura real de EasyOCR con pesos precargados y red apagada. La versión nueva solo se declara compatible después de esas ejecuciones, no por su METADATA. El plan implementable vive en `ocr-torchvision-cve-plan.md`.

Estado: CVE confirmado y solución candidata verificada por metadatos/ascendencia; **implementación, pruebas de imagen y despliegue pendientes**. ONNX Runtime no tiene un advisory directo confirmado por las consultas realizadas y permanece en 1.27.0 en esta propuesta; sus dependencias y el freeze final deben entrar a la auditoría completa.
