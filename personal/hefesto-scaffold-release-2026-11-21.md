# hefesto-scaffold — release 2026-11-21 (arranque de proyectos generados)

Origen: el primer push de cas-graneros (generado con el scaffold) cayó con 23 tests rojos y un arranque dev roto. Se corrigió aguas arriba.

| PR | Plan | Qué | Revisión |
|---|---|---|---|
| #114 | — | pins del Dockerfile verificados contra el registry | — |
| #115 | candados-heredados | candados del núcleo no viajan; tests del hook se saltan sin bash; regex sin byte 0x08 | aprobado |
| #116 | gitkeep | .gitkeep de storage no ignorados | aprobado |
| #120 | arranque-dev-generado | hefesto/* por dist (sin no-api); README auth JSON + COMPOSER_AUTH_FILE | Codex, confirmado Claude (rev 11) |
| #121 | auth-postgeneracion | el generador no levanta Docker sin auth.json utilizable; pasa COMPOSER_AUTH_FILE | aprobado rev 2 |
| #122 | env-headless | EnvExampleCompletoTest ve $leerEntorno; 6 claves documentadas; astro-react no duplica la clave | Gemini, confirmado Claude (rev 9) |
| #123 | release | develop → main (ed37003), develop devuelto por fast-forward | — |

## Notas
- CI hosted no arranca (facturación de Actions de buguenocesar92). Toda la verificación es local: suite Generador en verde tras traer develop a cada rama.
- Los warnings de Pest en worktrees son dotenv sin `.env`: inofensivos.
- env-headless: se limpió verificacion.txt (bloques intercalados por corridas en paralelo; respaldo verificacion.antes-de-limpiar-r4.txt) y se consolidó el historial a 1 commit por tarea, quitando 009393e (fuera de alcance; develop ya corregía la regex).
- Observaciones menores de Claude sin tocar: comentario «NINCE lecturas» en EnvExampleCompletoTest (~:174) y `\s*` en la regex del aplicador astro-react que puede cruzar saltos de línea (preferible `[ \t]*`).

## Pendiente
- Propagar env-headless a hefesto-cotizador (su EnvExampleCompletoTest sigue rojo).
- Decidir el CI de Hefesto: pagar Actions o runner propio.
