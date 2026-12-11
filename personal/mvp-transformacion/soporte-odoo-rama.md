# hefesto-soporte-odoo: rama feature/soporte-odoo-integracion-20261206 (810c66e)

Revisión de solo lectura, 2026-12-06.

## Hallazgo principal: la rama YA está publicada y mergeada
- PR #1 (`feature/soporte-odoo-integracion-20261206` -> `develop`) MERGED el 2026-12-06 16:23 UTC. 810c66e es ancestro de `origin/develop` (cabeza 6fe59c1).
- `origin/main` sigue en 1298b4a: `develop` va 25 commits por delante (24 de la rama + merge). No hay PR develop -> main.
- Lo que falta es solo la release `develop` -> `main`. No hay que publicar la rama.

## 1. Qué hace (24 commits, 27 archivos, +1563 líneas)
- Docs: README, docs/INSTALACION.md, docs/MAPPING.md.
- Compose: Odoo 19 + Postgres 16 con healthcheck, odoo.conf con dbfilter `hefesto_soporte`, `.env.example` (placeholders `__SET_ME__`; el compose exige las claves con `:?`).
- Seed: `tools/extract_seed.mjs` extrae el estado desde el domain Next.js a `seed/soporte.state.json`.
- Importación: `mappings/import_to_odoo.py` (XML-RPC a Odoo; dry-run; idempotente con xid; dedup de mail.message por firma). Cubre company, customers/agents -> res.partner, contratos -> analytic.account, tickets -> project.task, time entries -> analytic.line, artículos -> procedure.
- Addon `odoo/hefesto_soporte`: manifest y modelos (project_task con SLA y x_*, analytic_account/line, procedure KB, res_partner x_active). No tiene views, security ni data (solo .gitkeep; falta `ir.model.access.csv`, y sin eso el modelo `procedure` queda sin permisos para usuarios no admin).
- Tests: `tests/test_seed.test.mjs` (invariantes del seed) y `mappings/test_import.py` (324 líneas).
- CI: no hay `.github/` en la rama ni en develop.

## 2. Ramas wt/*
`git log 810c66e..wt/impl`, `..wt/docs` y `..wt/extract-seed` salen vacíos. No quedó nada fuera. wt/impl (ed0de76), wt/docs (25ecb5a) y wt/extract-seed (6284556) están contenidas.

## 3. Base y conflictos
Ramas remotas: develop, main, la feature, wt/docs, wt/extract-seed, wt/impl. Base correcta: develop (ya usada). `git merge-tree --write-tree origin/develop 810c66e` limpio (rc 0), porque ya está dentro. Para la release, develop -> main no tiene conflictos esperables (main es ancestro).

## 4. Riesgos
- Datos reales: no se ven. `seed/soporte.state.json` usa correos `@example.com` (líneas 33, 41, 49), teléfonos `+56 9 5555 06xx` (34, 42, 50, ficticios), nombres de clientes y agentes inventados (31-93) y sin RUT ni URLs. Los nombres de personas (81, 87, 93) parecen ficticios, pero conviene que César confirme que no son personal real. Tests usan example.com y "secret" como valor de prueba.
- Secretos: ninguno versionado; solo placeholders y `os.environ`. `.env` no está en el árbol.
- CI: sin workflows, así que no hay acciones sin SHA ni `permissions`. Al agregar CI, fijar SHAs y `permissions: contents: read`.
- Otra entidad: sin menciones a muni/Graneros. Observación: HANDOFF.md:111 clona de `github.com/buguenocesar52/hefesto-soporte-odoo` (cuenta distinta de buguenocesar92 y de la org Hefesto-spa; probable errata) y HANDOFF.md:31-32 cita `--user buguenocesar92`. Dominio `soporte.hefesto.cl` (propio de Hefesto).
- HANDOFF.md es un documento operativo con pasos de deploy; sin valores secretos.

## 5. Verificación ligera
- `git diff --check origin/main...810c66e`: limpio (rc 0).
- Sintaxis de los 9 .py: OK (se usó `ast.parse` en vez de `py_compile`, para no escribir `__pycache__`; en worktree detached temporal, ya eliminado).
- No se ejecutaron tests ni suites.

## 6. Tests y comando de CI
- Python: `python3 -m pip install -r requirements-dev.txt && python3 -m pytest mappings/test_import.py` (dependencias: pytest y defusedxml).
- Node: `node --test tests/test_seed.test.mjs` (por la extensión .mjs; no hay package.json, así que no hay script npm).
- No hay test del addon Odoo (modelos, vistas ni XML).

## 7. Recomendación
- No republicar ni partir: ya está en develop vía PR #1.
- Antes de la release a main: añadir `security/ir.model.access.csv` y views (el manifest y las dependencias ya están), y un workflow mínimo con los dos comandos de arriba y acciones fijadas por SHA con `permissions: contents: read`. Corregir la errata `buguenocesar52` en HANDOFF.md. Confirmar con César que los nombres del seed son ficticios.
- Zona sensible: roza datos personales (el import carga clientes y agentes con correo y teléfono, y la password XML-RPC) y permisos (modelos sin ACL). Sin código de auth ni cifrado propio. El seed actual es ficticio, así que la sensibilidad aparece al importar datos reales (Ley 21.719: base de licitud y minimización). Pasar por revisión de zona sensible antes de importar datos reales, no por el merge.

## Deuda de seguridad detectada el 6-dic (previa; no la toca el PR #2)
- **CRÍTICA:** `compose/odoo.conf:2` tiene `admin_passwd = __SET_VIA_ENV__`. Odoo no sustituye variables de entorno en el .conf, así que la contraseña maestra es ese texto literal, que es público en el repo. Quien llegue al 8069 controla el gestor de bases de datos (`/web/database/*`): backup, drop y restore.
  - Corrección: generar el .conf al arrancar desde el secreto (entrypoint), o montarlo desde un secreto con el hash; agregar `list_db = False` y bloquear `/web/database/*` en el proxy.
- **MEDIA:** `compose/docker-compose.yaml:35` publica `"8069:8069"` en todas las interfaces, con `proxy_mode = True` (`odoo.conf:13`) y sin proxy. Eso permite falsificar `X-Forwarded-*`.
  - Corrección: publicar en `127.0.0.1:8069:8069` detrás del proxy, o poner `proxy_mode = False`.
- Va en un plan sensible aparte, antes de cualquier despliegue. Debe revisarse si alguna instancia está expuesta hoy.
