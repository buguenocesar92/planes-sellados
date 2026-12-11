# CERRADO — signudoc-citas-ley

- Fecha: 2026-12-10
- Rama: feature/signudoc-cliente (Hefesto-spa/hefesto-portal)
- Motivo: SUPERADO. El único commit no integrado (47f4289, citas "Ley 19.628 y, desde el 15-10-2027, Ley 21.719")
  quedó reemplazado en `origin/develop` (9004482) por e9bbc2d «docs(firma): los comentarios de minimización citan
  la Ley 19.628 junto a la 21.719» (plan textos-sin-fecha-21719). Los tres archivos (Firmante.php,
  SolicitudDeFirma.php, migración solicitudes_de_firma) ya citan «Ley 19.628 y 21.719» sin fecha en develop.
- La feature SignuDoc entró por PR #37 (MERGED). Lo que queda en la rama es ruido: no se publica.
- Verificado: `git cherry -v origin/develop HEAD` (+47f4289) y `git show origin/develop:<archivo> | grep 19.628`.
