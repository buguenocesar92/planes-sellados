# hefesto-scaffold — deps-laravel-13-46 (10-dic)

- Causa del rojo en todas las PR: `composer audit --no-dev` (avisos del 9-dic) sobre laravel/framework 13.45.0 y guzzle 8.6.2. carbon ya estaba en 3.15.2.
- PR #263 (fix/deps-laravel-13-46 → develop): laravel 13.46.0, guzzle 8.7.0 y psr7 3.6.1, con `-w`; se movieron 24 paquetes, todos con cambios menores o de parche. CI: 11 checks en verde y 2 omitidos. Opus aprobó (revision-1). Merge f61ce626.
- Plan sellado tras 5 rondas de crítica de Opus, con sellado forzado según el brief.
- Pendientes: laravel/mcp 0.9.4 (dev, 3 avisos; el arreglo es una versión mayor) y la tabla de CLAUDE.md, que sigue en v13.42.0.
- PR #262: `update-branch` da conflicto en composer.lock porque la PR agrega ext-pdo_mysql. Hay una sesión ajena activa en scaffold-esqueleto-v1, así que no la resolví.
