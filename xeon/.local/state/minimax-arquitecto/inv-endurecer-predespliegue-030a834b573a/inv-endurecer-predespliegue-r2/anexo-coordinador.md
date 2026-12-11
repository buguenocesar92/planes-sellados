# Anexo del arquitecto (3-dic): ronda 6, revisión 4 de Codex

Lee `revision-4.md`. El punto 1 (la verificación final con `gh pr checks`) la corre el arquitecto cuando el CI esté
verde: **no es tuya**. Corrige:

2. **`age` se comprueba siempre** (`.github/workflows/desplegar.yml:643-647`). Mueve `command -v age` (con su error)
   antes de la salida temprana de «no hay base ni respaldos heredados». Agrega a
   `tests/Feature/DespliegueVuelveAtrasTest.php` el caso «sin base, sin heredados y sin age»: termina con un código
   distinto de 0 y un mensaje que nombra `age`.
3. **README fiel** (`README-despliegue.md:380-383`). Que diga que un destinatario inválido detiene el despliegue antes
   de `git fetch` y de desplegar, pero que antes **borra los respaldos heredados en claro** (ningún `.sql` sobrevive).
   Si `ReadmeDeDespliegueDeLaIslaTest` vigila ese texto, actualízalo sin debilitarlo.

Reglas de siempre. Un commit por punto, sin push, sin `skip`.

```bash
bash $S/verificar.sh inv-endurecer-predespliegue-r2 7 '~/bin/carga-segura inv-end-r6 -- /home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php'
```
