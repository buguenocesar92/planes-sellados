# Prueba de carga reproducible

Esta herramienta mide la aplicación en un entorno efímero y aislado. El guion
tools/carga/correr.sh crea una red Docker interna, MariaDB en tmpfs, Redis,
Octane con FrankenPHP, Reverb y un worker de cola; siembra credenciales
ficticias, ejecuta k6 por escalones y deja un informe con percentiles y
recursos. Todo se elimina al terminar, incluso si la corrida falla.

## Antes de correr

Es una medición manual: se corre una sola corrida a la vez en una máquina de
desarrollo. El worktree no debe tener .env. Debe tener vendor/autoload.php y
public/build/manifest.json; si falta el último, ejecuta composer install y
npm ci && npm run build. Se requieren al menos 8 GB de memoria disponible,
salvo que CARGA_MIN_GB se ajuste explícitamente. La herramienta se niega si
CI está definido.

Ejemplo de humo:

    tools/carga/correr.sh --escalones 5:10:2 --duracion 30

La escalera por omisión es 5:10:2, 10:20:4, 20:40:8 y 40:80:16. Cada escalón
se expresa como vecinos:patrullas:operadores. Las opciones de ritmo son
ritmo-posiciones (15 segundos), ritmo-sondeo (10 segundos) y
puntos-por-lote (5). La salida va a storage/logs/carga/fecha-hora/; se puede
usar CARGA_SALIDA para elegir una carpeta de resultados.

## Escenarios

- Vecinos: cada usuario abre el formulario sin JavaScript, espera el testigo
  de tres segundos y envía una denuncia con datos ficticios.
- Patrullas: cada usuario manda un lote de posiciones a la API con su token de
  terreno, cinco puntos por omisión y un lote cada 15 segundos.
- Operadores: cada usuario abre una sesión web ya pasada por MFA, firma la
  suscripción privada de Reverb y sondea el estado de la sala cada 10 segundos.

Los resultados de cada escenario quedan en escalon-k-escenario.json. El
resumen calcula p50, p95, p99, peticiones y fallas por formulario, denuncia,
lote, sondeo y suscripción. Marca el primer escalón degradado por superar los
umbrales de resumen.mjs o por superar 1 % de fallas. Lee informe.md para el
detalle y recursos-escalon-k.txt para CPU y memoria de app, base, Reverb,
worker y Redis.

## Guarda de seguridad

No existe una opción para escoger una URL. La red es Docker internal, no
publica puertos y k6 corre dentro de ella. Además, tools/carga/lib/guarda.js
acepta únicamente http o ws hacia carga-app, carga-reverb, 127.0.0.1 o
localhost. Rechaza https, dominios, IPs privadas y trucos de URL antes de la
primera petición.

Todos los RUT, teléfonos, IPs y coordenadas son generados: los RUT empiezan
en 40.000.000, las IP usan 198.18.0.0/15 reservado por RFC 2544 y los puntos
caen dentro del bbox de Graneros. No se leen datos reales ni secretos de un
archivo de entorno.

## Límites

Esta herramienta no mide el VPS real, sus seis islas, sus vecinos, Caddy ni
la red de los teléfonos. Tampoco mide fotos en la denuncia, pánico,
procedimientos, la PWA del vecino ni la latencia fina de entrega de Reverb.
Para esa última medición se conserva carga:reverb, documentada en
tools/carga-reverb/README.md. Los umbrales son un punto de partida y se
revisan con datos reales; no cambian los limitadores, workers ni topes del
sistema.

La medición del VPS real (producción, por el túnel, con sus islas) es otra herramienta, con sus propios candados:
tools/carga/tiempo-real/README.md.
