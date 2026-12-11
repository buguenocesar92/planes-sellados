Revisé el cambio contra el plan sellado `rrhh-ghcr-minusculas-r2` y está correcto en todo. No corrí nada: la evidencia es el diff, el commit `2e8b37a` y lo que `verificacion.txt` dice que se corrió, contrastado con ambos.

- **`cd.yml`:** desaparece `IMAGEN: ghcr.io/${{ github.repository }}` de los dos bloques `env:`, el del workflow y el del job `desplegar`. El paso «Nombre de la imagen en minúsculas» (con `shell: bash` y `run` exactamente como pide el plan) es el primer paso de `construir` y en `desplegar` va entre «Aislar la sesión de Docker de este job» y «Entrar al registro de GitHub». Fuera de `construir` y `desplegar` no hay usos de `env.IMAGEN` ni `${IMAGEN}`. Dentro de `desplegar` no aparece en `if:`, `env:` de job ni `with:`: solo en el `run` de «Desplegar y verificar», que corre después del paso que fija el nombre.
- **`tests/Unit/ImagenEnMinusculasTest.php`:**
  - Tiene los siete casos con las descripciones literales del plan y las formas de aserción exigidas: `array_key_exists`, `stripos` para los dos dueños escritos a mano, `toBeInt` antes de cada comparación numérica, `Process` con entorno explícito y `finally` con `unlink`.
  - Los nombres globales llevan el prefijo pedido y se agregaron las dos aserciones `stripos` de la diferencia (b).
  - Los casos 5 y 5b pasan por `imagenMinusculasEjecutarFijador`, y el caso 5 lee el `run` desde el YAML.
- **`tests/Feature/WorkflowDeDespliegueTest.php`:** solo cambia ese caso, con el comentario nuevo y las cuatro aserciones con comillas simples, sin `toContain()`.
- **`verificacion.txt`:**
  - El punto de partida (paso 0) dio exit=0, y los dos tests marcados como «candado» dieron verde sobre la base (paso 0a).
  - El rojo registrado (paso 0b) falla exactamente en los casos 1 a 5, por aserción y no por error de carga. La comprobación del JUnit (paso 0c) dio exit=0.
  - Las líneas de verificación `1` y `final` dieron exit=0: 45 tests pasan, pint pasa y actionlint solo ignora el hallazgo de la etiqueta `municipal`. Los dos escáneres de seguridad salieron sin hallazgos.
  - Todo esto cuadra con el diff y con el código de los tests.
- **Alcance y commit:** el commit es local, con mensaje en español y sin atribución a IA. Toca solo los tres archivos del plan, sin otros workflows, `vendor/` ni `.githooks`.
- **Seguridad:** no veo inyección, secretos ni SSRF. `GITHUB_REPOSITORY` lo pone el runner y va entre comillas.

Antes de fusionar falta lo que el plan deja en tus manos:
- Pasar el caso reescrito de `WorkflowDeDespliegueTest` y `AccionesDeCiClavadasTest` en el CI del PR, con `gh pr checks` en verde y `headRefOid` igual a HEAD. Esos dos tests no se corrieron en local.
- Revisar en el VPS la imagen vieja que usaría la vuelta atrás.
- Confirmar que la organización deja publicar el paquete `ghcr.io/graneros-municipalidad/rrhh-graneros`.

VEREDICTO: APROBADO
