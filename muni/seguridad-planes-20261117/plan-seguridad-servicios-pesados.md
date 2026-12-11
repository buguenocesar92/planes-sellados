# Plan

Ajustar la configuración de los servicios pesados (transcriptor, visión, OSRM) según el análisis de rendimiento del 19-nov: hilos sin sobresuscripción, onnxruntime acotado y la imagen de OSRM fijada por digest. Sin reescrituras.

## Diagnóstico

Análisis de solo lectura del 19-nov más mediciones en producción:

1. **Transcriptor, hilos sobresuscritos.** Usa faster-whisper 1.2.1 (CTranslate2, `transcriptor/requirements.txt:5`) con dos modelos cargados una vez (`motor.py:87-89`, `main.py:36-42`) en `int8` (`motor.py:61-68`). En producción el modo urgente usa 8 hilos y el normal 4 (`docker-compose.prod.yml:219-220`), el contenedor tiene `cpus: 4` (`docker-compose.yml:261`; medido en producción: `NanoCpus=4000000000`) y el Dockerfile fija `OMP_NUM_THREADS=8` (`transcriptor/Dockerfile:40`). Con los dos modos a la vez son 12 hilos para 4 CPU.
   Memoria medida en producción hoy (cgroup del contenedor): `anon` 3,45 GB, `file` 70 MB: el uso es memoria real de los modelos, no caché de archivos.
2. **Visión, hilos de onnxruntime sin tope.** `cv2.setNumThreads(2)` no limita a onnxruntime, que por defecto usa un hilo por núcleo físico; las sesiones se crean en `vision/` (`patente.py:80-87`, `caras.py:33-40`) sin `intra_op_num_threads`. El servicio atiende dos peticiones a la vez con semáforo (`main.py`).
3. **OSRM sin versión fija.** `docker-compose.yml:243` usa `ghcr.io/project-osrm/osrm-backend:latest`. La imagen que corre en producción es `ghcr.io/project-osrm/osrm-backend@sha256:3ac496ff8fd7e1af53846179d73d06a97f719c8ad2217d008ed868942398665c` (creada 2026-08-01), medido hoy con `docker image inspect`.

Confirma rutas y líneas leyendo el código antes de tocar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son valores de configuración y una referencia de imagen.

## Tarea 1

Transcriptor: la suma de hilos de los dos modos no supera las CPU del contenedor.

- En `docker-compose.prod.yml`, los hilos del modo urgente y del normal suman como máximo 4 (propuesta: urgente 2, normal 2; si el código permite un solo modo activo a la vez, explícalo y elige el reparto que lo aproveche), y `OMP_NUM_THREADS` del Dockerfile o del compose queda igual a esa suma o menor. Comentario con el porqué y la medición.
- Si `transcriptor/` tiene tests de configuración (pytest), agrega uno que lea la configuración efectiva por variables de entorno y afirme la suma.
- Test Pest (en el test que ya lea `docker-compose.prod.yml`, por ejemplo los de despliegue o `ConfiguracionDeProduccionTest`; si no hay uno adecuado, crea `tests/Feature/HilosDeServiciosPesadosTest.php`): parsea `docker-compose.prod.yml` y `docker-compose.yml` con `Symfony\Component\Yaml\Yaml::parseFile(..., Yaml::PARSE_CUSTOM_TAGS)` y afirma que la suma de las variables de hilos del transcriptor no supera el valor de `cpus` del servicio.

Verificación:

```bash
bash "$S/verificar.sh" servicios-pesados 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="ilosDeServiciosPesados|nfiguracionDeProduccion" tests/Feature'
bash "$S/verificar.sh" servicios-pesados 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="ilosDeServiciosPesados|nfiguracionDeProduccion|espliegue" tests/Feature'
```

Commit: `perf(transcriptor): los hilos de los dos modos no superan las CPU del contenedor`.

## Tarea 2

Visión: onnxruntime con tope de hilos; OSRM fijado por digest.

- Las sesiones de onnxruntime de `vision/` se crean con `SessionOptions` cuyo `intra_op_num_threads` sale de una variable de entorno (por omisión 2) e `inter_op_num_threads` 1; documenta el valor en el compose. Test pytest en `vision/` (con el patrón de sus tests existentes, sin cargar modelos reales si los tests actuales no lo hacen) que afirme que las opciones de sesión llevan esos valores.
- `docker-compose.yml`: OSRM pasa a `ghcr.io/project-osrm/osrm-backend@sha256:3ac496ff8fd7e1af53846179d73d06a97f719c8ad2217d008ed868942398665c` con un comentario de la versión/fecha. Si el repo tiene un test que exige imágenes fijadas por digest para otros servicios, extiéndelo a OSRM; si no, agrega el caso al test de la Tarea 1.

Verificación:

```bash
bash "$S/verificar.sh" servicios-pesados 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="ilosDeServiciosPesados|igest|magen" tests/Feature'
bash "$S/verificar.sh" servicios-pesados 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="ilosDeServiciosPesados|igest|magen" tests/Feature'
bash "$S/verificar.sh" servicios-pesados 2 'cd vision && python3 -m pytest -q'
```

Si `python3 -m pytest` no corre en el host por dependencias, usa el mismo comando que el CI usa para los tests de visión (`.github/workflows/ci.yml`, trabajo «Vision (ruff, pytest)») y dilo en `reporte.md`.

Commit: `perf(vision): onnxruntime con tope de hilos y OSRM fijado por digest`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" servicios-pesados final '<comando>'`:

```bash
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Una línea al CHANGELOG por tarea.

## Fuera de alcance

- Guardar los modelos del transcriptor ya convertidos a int8 en la imagen (medir primero).
- Enviar las fotos de la app de terreno como archivo en vez de base64 (plan aparte: toca la cola sin señal y la API).
- Cualquier reescritura en otro lenguaje.

PLAN_LISTO
