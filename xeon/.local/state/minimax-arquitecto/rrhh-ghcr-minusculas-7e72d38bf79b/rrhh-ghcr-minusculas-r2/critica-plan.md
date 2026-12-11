No tengo objeciones que bloqueen el plan. Lo contrasté con el código real y todo lo que afirma coincide.

**Lo que confirmé**
- **El SHA del paso 0 es correcto.** `11594e73fa2b607be46efe936106f133712441ae` es la punta de `bugfix/ghcr-minusculas`.
- **Los dos `IMAGEN` existen donde dice el plan.** Están en `.github/workflows/cd.yml:49` (`env:` del workflow) y `cd.yml:314` (`env:` de `desplegar`). Ningún otro job los usa: `vigencia` (`:63-124`) no los toca.
- **El orden de pasos de `desplegar` es el que el plan supone.** «Aislar la sesión de Docker de este job» está en `:335` y le sigue directo «Entrar al registro de GitHub» en `:340`. «Desplegar y verificar» (`:382`) lee `$IMAGEN` del entorno, así que basta con fijarla en `GITHUB_ENV`.
- **En `construir`, todos los usos están después del checkout.** Están en `:202-203`, `:213`, `:226` y `:256-257`. Un fijador en el índice 0 los cubre todos, porque `env.IMAGEN` toma lo escrito en `GITHUB_ENV` en los pasos siguientes.
- **Las referencias del archivo heredado son exactas.** Las líneas `:20`, `:25`, `:33`, `:47` y `:61` y el caso 1 (`:80-101`) de `tests/Unit/ImagenEnMinusculasTest.php` coinciden con el plan. A ese caso le faltan justo las dos líneas `stripos` que pide el punto (b).
- **El caso reescrito de `tests/Feature/WorkflowDeDespliegueTest.php:113-133` cumple lo pedido.** Tiene las cuatro aserciones, todas con strings entre comillas simples y sin `toContain()` con mensaje.
- **Ningún test existente que corre en local se rompe con el cambio.**
  - `CdEsperaAlCiYVuelveAtrasTest.php:119` sigue encontrando `${{ env.IMAGEN }}:${{ env.SHA }}`.
  - `:323` y `:442` leen `IGNORADAS` del `env:` de `desplegar`, que se conserva.
  - `:253` usa su propia constante `IMAGEN`.
  - `WorkflowRunRamaRealTest` solo evalúa expresiones `${{ }}`, y el paso nuevo no tiene ninguna.
  - `CiSinTokenEnDiscoTest` y `AccionesDeCiClavadasTest` no se ven afectados: el paso nuevo no tiene `uses:` ni llama a composer.
- **El rojo esperado se sostiene.** Sobre la base, los casos 1 a 5 fallan por aserción (en el 5, `expect(null)->toBeString(...)` falla antes de ejecutar nada). Los candados 2b y 5b pasan.
- **Los comandos están bien armados.**
  - `tests/Pest.php:19-21` solo extiende TestCase en `Feature`, así que los tests de `tests/Unit/` corren sin `vendor/` completo.
  - `phpstan.neon:6-7` solo analiza `app`, así que el `tempnam()` sin comprobar `false` del test no rompe PHPStan nivel 8.
  - Las comillas de los comandos 0c y de «Verificación» se resuelven bien tras el `bash -c` de `verificar.sh`.
- **No hay riesgos de seguridad.** `GITHUB_REPOSITORY` lo pone el runner y no lo controla quien dispara el workflow, y el valor escrito en `GITHUB_ENV` no lleva saltos de línea. No hay secretos, SSRF ni IDOR en juego.

**Observaciones menores (no bloquean)**
1. **El paso 0c depende del formato de nombres del JUnit.** Asume que Pest escribe `it <descripción>`, pero el intento r1 dejó `rojo-junit.xml` vacío, así que en este carril no hay evidencia guardada de ese formato. Si el formato fuera otro, la regla «se corrige el test» choca con las descripciones literales que fija el plan (`:79-82`), y el constructor no tendría salida válida. Corrección sugerida: añadir tras `:162` «si la única diferencia es el formato del nombre (prefijo o codificación), escribir `bloqueo.md` y detenerse; no cambiar las descripciones».
2. **La red de vuelta atrás depende de una comprobación manual.** `cd.yml:571` vuelve a `ghcr.io/muni-graneros/...` con el token del repo transferido. El plan ya deja esa comprobación y el reetiquetado en el VPS a cargo del arquitecto antes del despliegue (`:218-231`). Hay que hacerlo antes del primer despliegue.

CRITICA: SIN_OBJECIONES
