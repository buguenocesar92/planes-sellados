# dev-8c sub-carril propagacion (2-dic)

- Slug viejo `propagacion`: la ronda 6 (sonnet) dejó los commits 77866934, d537d991, cb20863f y d9caf0f8, que
  resuelven la revisión 5. Pero `verificacion.txt:8453-8454` quedó con dos inicios sin fin (prop-rojo3/4), así que se
  rehace como `propagacion-r2`.
- Plan r2 en `.superpowers/minimax/propagacion-r2/plan.md` (sin sellar): Tareas 1–4 citan lo ya hecho, con
  verificaciones livianas; la Tarea 5 es nueva, con código. Base de revisión 4a8e377c (la del slug viejo).
- Crítica (Opus de solo lectura, porque Copilot está sin créditos): rondas 1, 2 y 3 con OBJECIONES (9, 12 y 13), todas
  incorporadas. Hallazgos de seguridad reales sobre el código ya commiteado, que pasan a la Tarea 5:
  - el envoltorio de `tests/Pest.php` maquillaba cualquier bare como github.com, así que ningún test probaba el
    rechazo de un origin local;
  - el push leía `http.<url>.proxy` y `sslVerify` del `.git/config` del proyecto (un proxy podía leer el token);
  - heredaba `GIT_CONFIG_*`, `GIT_TRACE_CURL` y proxies; `gh pr create` corría en el repo ajeno con `GH_REPO`
    heredado;
  - la validación del origin era solo por prefijo; varios pushurl.
- Ronda 4 de la crítica: en curso.

## 2-dic: propagacion-r2
- Críticas 4–6 (Opus solo lectura): OBJECIONES 13/9/10, todas incorporadas. Sellado con ARQ_CRITICA_PLAN=0 en la base
  4a8e377c tras la ronda 6 (tope del coordinador), motivos por objeción en el plan.
- Plan commiteado en 2234dc7e (con el auxiliar junit.php).
- Verificaciones T1–T4 registradas en verde (junit: 15, 8, >0, >0 tests; spec intacto).
- Tarea 5 (endurecimiento PublicadorGh/Git/envoltorio de tests) en construcción con sonnet (sonnet-prop2.sh).
- Pendiente: control manual, verificación final local, merge de origin/develop con #184 (aviso del coordinador),
  push, PR a develop, evidencia remota, revisar.
- 04:40 Constructor sonnet: commits 7953ebe4 (tests) y 43f75858 (producción). Rojo válido (3 casos), carpeta en verde,
  marcas grep y PHPStan acotado en verde.
- Error mío en el plan: `total>0` sin comillas en T3/T4/T5 → la shell lo redirigió a un archivo `0` y junit.php no
  comprobó «al menos un test». Registré verificaciones complementarias con comillas: T3 27, T4 53, T5 80 tests, todo
  verde. Borré el archivo `0`.
- Final local en verde: pint, cmp de adjuntos, red-team-fuzzer y universal-pattern-detector por archivo (0 hallazgos).
- Controles manuales vacíos (17 inicios/17 fines); grep de patrones sin coincidencias.
- revisar lanzado con ARQUITECTO_CADENA=gemini,claude (orden del coordinador).
- revisar ronda 1 (gemini-4-neon-high): CAMBIOS — tests que fijan entorno solo con putenv() no llegan al subproceso tras el cambio de Git::entorno() (GIT_ALLOW_PROTOCOL, HOME, GH_TOKEN, GH_HOST). Ronda 1 con sonnet lanzada (anexo-r2-ronda1.md).
- Ronda 1 sonnet: c2c4a96f (solo tests, putenv+$_SERVER+$_ENV). Complementarias T4 53 / T5 80 y pint en verde; controles 26/26. revisar ronda 2 lanzado.
- revisar ronda 2 (gemini-4-neon-high): APROBADO, salida 0, HEAD revisado c2c4a96f. #178 y #184 MERGED. Merge de origin/develop → a1246114 (sin conflictos), push de feature/propagacion, PR #201 a develop. Evidencia remota en curso (CI del PR).
- CI del PR #201 todo pass; evidencia remota final registrada (rc=0, headRefOid = HEAD a1246114). revisar ronda 3 sobre el HEAD con merge: APROBADO por claude-opus (los dos modelos de Gemini en enfriamiento), revisado-head a1246114. Controles 28/28. Carril cerrado: sin merge a develop (lo hace dev-86).
