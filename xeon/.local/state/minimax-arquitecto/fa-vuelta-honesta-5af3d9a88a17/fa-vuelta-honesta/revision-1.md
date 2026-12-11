La revisión sale sin observaciones: el cambio coincide con el plan sellado.

- **Alcance:** el commit `05be0bf` toca solo `.github/workflows/desplegar.yml` (11 líneas añadidas y 2 quitadas, como pedía el control 3(c)) y crea `tests/Unit/VueltaAtrasHonestaTest.php`. La sangría de las líneas añadidas es de 14 y 18 espacios. El `up` del despliegue normal, los `exec` y el comentario de `--pull missing` quedan intactos.
- **Objetivo 1, `up` fallido:** en `desplegar.yml:383-387` el `up` de la vuelta atrás guarda su código en `up_rc`. Si no es 0, emite `::error::La vuelta atrás a ${SHA_ANTERIOR} FALLÓ: …` y termina con `exit "$rc"` antes de los `exec` y de la salud. La trampa ya estaba desarmada al entrar en la función, así que ese `exit` no la vuelve a disparar.
- **Objetivo 1, salud fallida:** el mensaje nuevo (`:390`) dice «FALLÓ» y conserva «TAMPOCO responde», que exige `DespliegueVuelveAtrasTest.php:176`.
- **Objetivo 2:** solo el `up` de la vuelta atrás lleva `--no-build`, al final de la línea. Así sigue cumpliendo el texto que busca `VueltaAtrasPullMissingTest`. El 5.º test comprueba que después de la trampa no aparece `--no-build`.
- **Tests:** el archivo nuevo es idéntico al del plan. Los tests revisan lo que de verdad se ejecutó, en la bitácora del `docker` falso:
  - el 1.º exige código 1 (no 7) y que no haya ningún ` exec ` ni `curl`;
  - el 4.º y el 5.º miran la línea concreta del `up`.

  Es la misma evidencia de mutación que se midió al sellar el plan.
- **`verificacion.txt`:** concuerda con lo que el plan esperaba, todo con salida 0 salvo el rojo:
  - punto de partida en la base correcta;
  - rojo con 3 fallidos y 2 aprobados (14 aserciones), los tres fallos donde el plan los preveía;
  - verde con 5 aprobados (23 aserciones);
  - no regresión 92 y total 97 (70 warnings más 27 aprobados);
  - `pint --test` aprobado;
  - controles posteriores al commit, alcance contra la base y nombres globales sin duplicar;
  - `red-team-fuzzer`: 0 ALTO y 0 MEDIO;
  - `universal-pattern-detector`: 0 hallazgos.

  Los dos tests de «plantilla … no puede» quedan excluidos a propósito y se corren en el CI.
- **Seguridad:** no aparecen secretos, inyección, IDOR ni SSRF. Los datos del test son ficticios (`ejemplo`, SHA `aaaa…`/`bbbb…`). `--no-build` además impide construir imágenes en el servidor de producción.
- **`reporte.md`:** trae las salidas y las cinco frases literales que exigía el plan, incluido el prerrequisito pendiente antes del merge a `main`. Hay que comprobar en el servidor que `docker compose up --help` lista `--no-build` y `--pull` (Compose v2). Con un Compose más viejo, la vuelta atrás falla con «unknown flag» y ahora lo dice con `::error::`.

VEREDICTO: APROBADO
