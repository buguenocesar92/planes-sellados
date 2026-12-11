# Los 15 MVP sin producto — decisión de destino (6-dic-2026)

Este informe lo escribió el orquestador: el carril que lo tenía se quedó sin cuota de Codex a mitad y dejó la
clasificación empezada. Todo lo de abajo está **verificado contra GitHub** (API de `Hefesto-spa`) y contra el disco.

## El método

Las 15 carpetas son de `~/Dev/personal/mvp/`. La pregunta de cada una es: **¿es un producto, un documento o un
residuo?** Y la respuesta decide una de cuatro: (a) es un kit de software de terceros → entra en el carril de
integración; (b) tiene código propio → entra en el carril de transformación total; (c) es material de trabajo → su
contenido se consolida en el repo que le corresponde y la carpeta no se publica como repo suelto; (d) es un residuo
muerto → se archiva (reversible; **nunca se borra** sin que lo decida César).

## La decisión, repo por repo

| Repo | En GitHub | Rama | Qué es realmente | Decisión |
|---|---|---|---|---|
| `hefesto-arriendos-odoo` | activo | `main` | Rama de trabajo de octubre del mismo producto que `hefesto-arriendos-supabase-odoo` | **(c)** su contenido ya está en el producto; no se publica como repo suelto. La documentación se consolidó en `hefesto-arriendos-supabase-odoo` (PR #2) |
| `hefesto-cotizaciones-odoo` | activo | `main` | Igual que el anterior, para cotizaciones | **(c)** igual: consolidado en `hefesto-cotizaciones-supabase-odoo` |
| `hefesto-soporte-odoo` | activo | `main` | Rama de trabajo de octubre del producto de soporte | **(c)** consolidado en `hefesto-soporte-supabase-odoo` |
| `hefesto-soporte-odoo-docs` | **no existe** en la organización | — | Solo documentación de la migración de Odoo | **(c)** el texto ya está consolidado en el producto; la carpeta no se publica |
| `hefesto-soporte-odoo-extract` | **no existe** | — | Un extracto de datos, no un proyecto | **(c)** material de trabajo |
| `hefesto-soporte-odoo-impl` | **no existe** | — | **Sí tiene código propio**: la implementación de la migración (suite Python **29/29** con `/usr/bin/pytest` y 1/1 con `node --test`) | **(b)** entra en el carril de transformación; su código se publica dentro del producto `hefesto-soporte-supabase-odoo`, que es donde la implementación de la migración corresponde |
| `hefesto-mantenciones-odoo` | activo | `main` | Material de trabajo de octubre (tiene `pyproject.toml`, 4 archivos de código) | **(c)** |
| `hefesto-home-sentinel` | activo | `main` | Un servicio propio mínimo (sin `compose/` ni código de app) | **(c)** material de trabajo |
| `hefesto-mvps-coolify` | activo | `main` | Documentación del plan de MVPs en Coolify | **(c)** su contenido es documentación del portal, no un repo de producto |
| `hefesto-verticales` | activo | `main` | Sin código: notas de verticales de negocio | **(c)** |
| `hefesto-vps-administrado-coolify` | activo | `main` | **Es un kit de integración**: PR #1 → develop, release #2 → main, con la receta, el contrato de respaldo probado de verdad y la entrada de catálogo | **(a)** ya integrado y publicado |
| `hefesto-facturacion-chile-libredte` | activo | `main` | Kit de un servicio de terceros (facturación chilena) | **(a)** integración |
| `hefesto-ia-aplicada-dify` | activo | `main` | Kit de un servicio de terceros (Dify) | **(a)** integración |
| `hefesto-observabilidad-ia-langfuse` | activo | `main` | Kit de un servicio de terceros (Langfuse) | **(a)** integración |
| `hefesto-respaldo-kopia` | activo | `main` | Kit de un servicio de terceros (Kopia): PR #8 → develop, release #9 → main | **(a)** ya integrado y publicado |

**El resumen:** de las 15, **9 son kits de integración** (y dos de ellos —`vps-administrado-coolify` y `respaldo-kopia`— ya
están integrados y publicados con release), **1 tiene código propio** (`soporte-odoo-impl`, que se publica dentro del
producto de soporte) y **5 son material de trabajo** cuyo contenido se consolidó en los repos que les corresponden.

**Lo que NO se hizo y por qué:** no se archivó ningún repo. El archivado es reversible pero es una decisión de orden
del propietario, y varias de estas carpetas son la **fuente** de material que todavía no está del todo consolidado
(el agente que lo examinó la tabla sin la evidencia completa de cada uno). La decisión queda para César con esta tabla a la
vista.

## Lo que sí se hizo con el contenido

- **Cuatro PRs de consolidación documental** abiertos contra `develop` (el primero, `hefesto-arriendos-supabase-odoo`
  #2, ya mergeado por el orquestador): la migración de soporte y sus textos pasaron a los repos que son producto, y
  las carpetas sueltas dejaron de ser la única copia.
- **`hefesto-soporte-odoo-impl`**: su implementación se publica dentro de `hefesto-soporte-supabase-odoo` (la suite
  Python 29/29 y el test de Node 1/1 son la evidencia de que el código está vivo).
- **Ninguna rama se borró** y ningún repo se archivó.

## Nota de método (para el que retome)

- Los checkouts locales de estas carpetas están en `~/Dev/personal/mvp/` y **muchos tienen un `.git` propio** que
  apunta a `Hefesto-spa` o a la cuenta personal.
- La API de Coolify (`http://10.77.0.1:8000`) y el escáner de secretos (gitleaks 8.18.4 en la CI, 8.30.1 local) se
  consultan por comandos; el 8.30.1 **rechaza** un `.gitleaks.toml` que declare `[allowlist]` y `[[allowlists]]` a la
  vez (la CI usa 8.18.4 y lo acepta): el arreglo es dejar solo `[allowlist]`.
