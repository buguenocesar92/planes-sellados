**Revisión ronda 3: inv-fase0-despliegue (diff completo desde `26d35e5`)**

Las tareas 1 a 9 coinciden con el plan y con lo que se aprobó en las rondas anteriores. En `verificacion.txt` el rojo y el verde quedaron registrados en orden y sin marcas intercaladas, y esos registros concuerdan con el diff:

- **Tarea 10:** el rojo da 4 fallos (exit 1) y el verde 93 tests pasados (exit 0).
- **Tarea 11:** el rojo da 3 fallos y el verde 60 pasados más 1 saltado.
- **Verificación final:** suite completa con 2309 pasados y 0 fallidos, PHPStan sin errores, bats 1..9 en `ok`, pint limpio y los dos escáneres sin hallazgos.

En código y tests cumple el contrato:

- `problemasDeLosProxies()` está bien hecho: no imprime el valor y fuera de producción no exige nada.
- Los datasets de `ArranqueDeProduccionTest` están completos.
- `environment: produccion` está después del `if:`.
- El candado del runner y los tests de los dos archivos están escritos tal cual dice el plan.
- El bloque `log` de Caddy queda idéntico al del plan, tanto en la plantilla como en el README.

No hay secretos en el código, ni inyección, ni cambios fuera de alcance. Lo que sigue son dos problemas en la guía que agregó la tarea 10. Ninguno lo detecta un test, porque el test solo busca las cadenas.

1. **`README-despliegue.md`, sección «### Proxies de confianza», bloque `docker network inspect inventario-graneros_inventario-graneros_network`.** El nombre de la red no existe en el servidor.
   - **Por qué falla:** `docker-compose.yml` no declara un `name:` de proyecto. Por eso Compose usa como prefijo el nombre de la carpeta del checkout, y la propia guía lo clona en `/srv/app-inventario/repo`. La red real se llama `repo_inventario-graneros_network`, así que el comando falla con «network not found» justo en el paso que la guía presenta como la forma de obtener el dato «sin adivinar».
   - **Corrección:** no escribir el prefijo del proyecto a mano. Por ejemplo:
     `docker network inspect "$(docker network ls -q --filter name=inventario-graneros_network)" --format '{{range .IPAM.Config}}{{.Gateway}}{{end}}'`
     Hay que conservar el texto `docker network inspect`, que es lo que comprueba el test. Se puede añadir una línea que explique que el prefijo de la red es el nombre del proyecto de Compose, o sea, la carpeta del checkout.

2. **`README-despliegue.md`, misma sección, frase «Y se confirma con la dirección de origen que registra el contenedor de la app ante una petición hecha por Caddy (la que aparece en el registro del Caddy)».** Se aparta del contrato del plan (tarea 10: «confirmarla con la dirección de origen que registra el contenedor de la app ante una petición a `/up` hecha por Caddy») y lleva a una configuración insegura.
   - **Por qué es inseguro:** el registro de Caddy muestra la IP pública del cliente, no la dirección desde la que Caddy llega al contenedor. Quien siga la guía puede cargar en `TRUSTED_PROXIES` la IP pública de su propio equipo. Con eso:
     - la guarda del arranque pasa;
     - las peticiones reales de Caddy siguen sin ser de confianza, así que todo internet vuelve a compartir un solo tope;
     - esa IP pública puede falsificar `X-Forwarded-For`.
   - **Corrección:** sacar el paréntesis «(la que aparece en el registro del Caddy)» y escribir lo que pide el plan: la dirección que se confirma es la de origen que registra el contenedor de la app cuando Caddy hace una petición a `/up`, y no la del registro de Caddy, que muestra la IP pública del cliente.

Detalle menor, no bloquea: `.github/workflows/desplegar.yml`, comentario del paso «Cerrar la sesión del registro», dice «se cierra siempre,-deploye bien o mal»; debería decir «se cierra siempre, despliegue bien o mal».

VEREDICTO: CAMBIOS
