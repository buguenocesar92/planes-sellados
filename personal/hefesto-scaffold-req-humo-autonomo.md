# hefesto-scaffold: req-humo-autonomo (#197), 4-dic

- **Defecto:** los scripts humo-anonimizador*.sh llamaban a `.superpowers/minimax/req-integracion-*/pest.sh` y escribían el token en un archivo de ahí. Como no están versionados, en ningún clon corrían. Lo encontró la revisión cruzada de #197.
- **Arreglo:**
  - un solo script parametrizado, con la ruta del test validada (sin symlink, canónica, nombre AnonimizadorHumo*Test.php) y el puerto validado;
  - las restricciones del contenedor se conservan;
  - el token va solo en el temporal y en el entorno de un subshell, nunca en argumentos;
  - `--fail-on-skipped`, porque un salto ya no cuenta como verde;
  - trap en EXIT, INT y TERM;
  - trozos queda como envoltorio de una línea;
  - test nuevo con docker, curl y php falsos.
- **Plan:** Codex lo criticó en 1 ronda, incorporada. Quedan declarados: dos corridas a la vez en el mismo puerto chocan, y ante SIGKILL no corre el trap.
- **Construcción y revisión:** Codex construyó 243878a9 y 8ce8bc19. Opus pidió CAMBIOS en la revisión 1 (4 puntos) y dio APROBADO en la revisión 2. Aplica la excepción de César: si construyó Codex, basta Opus.
- **Humo real:** el arquitecto lo corrió en verde con hefesto-anonimizador:local bajo carga-segura y MariaDB efímera. AnonimizadorHumoTest: 3 tests y 14 aserciones. AnonimizadorHumoTrozosTest: 1 test y 4 aserciones.
- Fusionado a feature/req-portal.
