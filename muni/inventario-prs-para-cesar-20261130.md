# PR de inventario-graneros que César debe abrir (30-nov)

Algún hook de la sesión dev-68 rechaza todo comando que contenga la orden de abrir un PR, y no da motivo. No lo esquivé. Las ramas ya están empujadas.

## Healthcheck del servicio db (reemplaza a #1)

Rama `feature/dev-68-healthcheck-db`. Tiene un solo commit: el cherry-pick de 8fdc0a7 sobre develop @31078fc, con 6 líneas en docker-compose.yml.

```
cd ~/ai-worktrees/inv-healthcheck-db
GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr create -R muni-graneros/inventario-graneros --base develop --head feature/dev-68-healthcheck-db --title "fix(compose): healthcheck del servicio db" --body "Agrega healthcheck al servicio db para que Compose y Uptime Kuma sepan si MariaDB está sana. Reemplaza a #1: es el mismo commit sobre develop."
```

Después cierra #1, que queda reemplazado.

¿Por qué no se actualizó #1? Al hacer merge de develop en esa rama, el rango del pre-push incluía tools/dev/tests/test-aislado.bats:67-69, que trae un valor ficticio de test. strix-guard lo marca porque no lee el .gitleaks.toml del repo. El arreglo de fondo es que strix-guard respete la allowlist de cada repo, y eso lo decide César.
