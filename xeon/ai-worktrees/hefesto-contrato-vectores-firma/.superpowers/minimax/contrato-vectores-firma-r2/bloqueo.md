# Bloqueo (constructor, 2-dic)

verificacion.txt línea 138: `### VERIFICAR inicio tarea=3 rojo=0 cmd=~/bin/carga-segura cvf-pest-app -- ... FirmaVectoresTest.php CiDelNucleoTest.php PresetsDelNucleoPoliglotaTest.php` quedó SIN su `fin`:
la invocación (envuelta en `timeout 590`) terminó con código 143 antes de que verificar.sh cerrara el bloque. Por el anexo, no se toca y se para.

Hecho antes de parar (sin commit aún, cambio en el árbol): `.github/workflows/core-rs.yml` — el paso «Vectores canónicos al día» del commit 33c36a55 se había
insertado en mitad del paso `nucleo` (partía su `run` y dejaba el bloque interop colgando del unittest). Se movió después del bloque completo del paso.
Eso corrige el fallo de `CiDelNucleoTest.php:450` visto en el primer verde de la Tarea 3 (`fin tarea=3 rojo=0 exit=1`).

Pendiente (en serie, en una sesión nueva con bloque limpio): Pest app de 3 archivos, 3 rojos con mutar-vector.sh, Pint, commit de la corrección del workflow.
Omitidos por el anexo (carga): Pest completo del paquete, PHPStan raíz y paquete, final.
