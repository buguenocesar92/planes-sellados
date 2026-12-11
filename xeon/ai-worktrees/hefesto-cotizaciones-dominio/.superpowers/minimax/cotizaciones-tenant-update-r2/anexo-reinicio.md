# Anexo de reinicio

La revisión 1 pidió rehacer el carril con un slug nuevo (`r2`) porque la
evidencia anterior de `verificacion.txt` no coincidía con el registro de
`verificar.sh`.

Se conserva el test ya comprometido en
`tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php`; el núcleo ya
incluye `TenantInmutable` y la prueba cubre las cinco filas y el aislamiento de
los tres modelos hijos. La evidencia nueva se registra exclusivamente con
`verificar.sh` bajo el slug `cotizaciones-tenant-update-r2`.
