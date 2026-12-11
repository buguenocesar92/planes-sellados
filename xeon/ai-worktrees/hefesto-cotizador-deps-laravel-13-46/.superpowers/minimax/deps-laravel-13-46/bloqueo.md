# Bloqueo — deps-laravel-13-46, Tarea 1 (T1.a)

Regla del plan aplicada: «Si check-composer-audit.sh sigue en 1 solo por paquetes que no son laravel/framework ni
guzzlehttp/guzzle, no tocarlos: bloqueo.md con el informe».

## Hecho (sin commit, en el working tree)
- composer.json:22 → "laravel/framework": "^13.46".
- Ejecución 1 de composer update (--minimal-changes, salida 0): 0 installs, 3 updates, 0 removals
  (guzzlehttp/guzzle 8.6.2 => 8.7.0, guzzlehttp/psr7 3.6.0 => 3.6.1, laravel/framework v13.45.0 => v13.46.0).

## Verificaciones tras el update (registradas en verificacion.txt)
- T1.b composer validate: 0
- T1.c versiones: 0 (laravel 13.46.0, guzzle 8.7.0)
- T1.d hefesto intactos: 0 · T1.d-control: 0
- T1.f composer audit --locked --no-dev: 0 («No security vulnerability advisories found.») → el paso del CI quedaría verde.
- T1.g sin saltos: 0
- **T1.a check-composer-audit.sh: 1** — informe literal:
```
laravel/mcp PKSA-dy2g-9q4m-kp74 - MCP client follows redirects from the remote MCP server, enabling SSRF
laravel/mcp PKSA-88pq-9bwm-q4nh - SSRF and credential exposure in MCP client OAuth discovery
laravel/mcp PKSA-5q4v-xk3h-245g - Insecure OAuth Redirect
composer audit: 3 avisos en 1 paquetes
```
laravel/mcp v0.9.4 (en el lock) es dependencia de desarrollo (arrastrada por laravel/boost ^2.4, composer.json:37); el script audita sin --no-dev.
Ya figuraba en el rojo inicial (10 avisos en 3 paquetes), el diagnóstico del plan no lo contemplaba.

## Decisión pendiente del arquitecto
Ampliar el plan para subir laravel/mcp (y quizá laravel/boost) o aceptar T1.a en 1 por avisos solo-dev. No se hizo commit
de la Tarea 1 ni se empezó la Tarea 2.
