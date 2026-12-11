# Traspaso de dev-e6 a dev-b4: Hefesto (24-nov)

Cuenta: `GH_TOKEN="$(gh auth token --user buguenocesar92)"`.

## hefesto-scaffold #134 (`main` → `develop`, devuelve a develop el hotfix #128 de CVE-2026-126714)

- **Estado:** OPEN. El último chequeo da 12 cancelados, 1 fallido, 6 en verde y 5 omitidos.
  - Los cancelados son de cuando el despachador personal estuvo detenido (préstamo de slots a la muni).
  - El fallido es «Firma Cosign keyless», que corre de `main` en un runner de GitHub y no arranca por facturación.
    dev-b4 decidió que ese check **no aplica**: en `develop` ya está en el Xeon desde el #130.
- **Qué falta:**
  1. Relanzar los jobs cancelados: `gh run rerun <id> --failed`, o un push vacío. Lo de siempre, en el slot personal y sin
     quitarle a calify.
  2. Con el resto en verde, mergear a `develop` **sin `--delete-branch`**, porque el origen es `main`.
- La mezcla local (`git merge-tree`) quedó limpia y deja la versión del Xeon en `supply-chain.yml`. La vista de mezcla
  de GitHub (`refs/pull/134/merge`) era vieja, de antes del #130.

## Release `develop` → `main` de hefesto-scaffold

- Después del #134, abrir el PR `release/*` → `main` y **se lo mergea dev-b4**.
- Al hacer push a `main`, vigilar «Firma Cosign keyless», que ahora corre en el Xeon.
  - La firma keyless usa el OIDC de GitHub (`id-token: write`), que también le llega a un runner self-hosted.
  - En el Xeon todavía no se ha probado: el `if` de `cosign` exige push a `main`, y no se tocó por decisión de dev-b4.
  - Si falla, hay que abrir un carril de arreglo.

## Otros

- **hefesto-scaffold #132:** cerrado por otra sesión a favor del #130, que ya está en develop.
- **Pendientes de César:**
  - recordatorios es público, así que el Xeon no lo toma; el PR #33 quedó en borrador;
  - hefesto-cotizador ya tiene remoto, y su CI al Xeon lo llevan otras sesiones (PR #7, #10 y #11).
- **Detalle del CVE en Hefesto:** `~/Dev/reports/personal/cve-2026-126714-pendiente-hefesto.md`.
