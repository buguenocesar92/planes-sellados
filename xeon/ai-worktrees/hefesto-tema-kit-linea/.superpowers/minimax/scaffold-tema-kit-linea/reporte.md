# Reporte — scaffold-tema-kit-linea

Commits (rama feature/tema-kit-linea):
- T1 `72ddadd7` — `Tema` (lista blanca) y `ScriptDelTema` (código + hash CSP); tests Unit en rojo→verde (38 passed).
- T2 `c69089b9` — script con nonce en `layout.blade.php` antes del CSS, hash en `script-src` de `PoliticaDelSitio`,
  `encryptCookies(except: [Tema::COOKIE])`, docblocks, `PortadaTest` ajustado y `TemaEnLaPortadaTest` nuevo.
- T3 `693bc44` — `GuardarTemaController` + `POST /tema` (`tema.guardar`, `throttle:30,1`), atributo en `layouts/app.blade.php`,
  `TemaGuardadoTest`.
- T4 `99f86d50` — sección «Tema» en `.ai/rules/sitio-publico.md` y bullets «Sin JavaScript propio» / «ETag sin nonce» actualizados.

Desviaciones:
- T3: el comando del plan hace `grep -q throttle` sobre `route:list --json`, pero el middleware aparece como
  `ThrottleRequests:30,1` (mayúscula) y salió 1 (marca `exit=1` en verificacion.txt). Se repitió con `grep -qi`: exit 0.
- Los tests Feature (T2, T3) NO se corrieron localmente por el anexo (necesitan MariaDB): los verifica el CI del PR.
- Pint se aplicó a los archivos tocados; en `PortadaTest.php` y `TemaGuardadoTest.php` reordenó imports/FQCN.

Final: pest Unit 38 passed; red-team-fuzzer 0 ALTO/0 MEDIO; universal-pattern-detector 0 hallazgos; sin `CARGA_MAX`.
