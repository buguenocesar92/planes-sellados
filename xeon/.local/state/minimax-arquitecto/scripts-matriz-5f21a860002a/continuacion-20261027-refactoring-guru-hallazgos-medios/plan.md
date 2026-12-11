# Plan v2: contención del manifiesto sobre la ruta resuelta (corrige la Tarea 3 / M3)

Reglas generales para quien implemente:
- Haz exactamente lo que dice este plan. Si una salida no coincide con la esperada, **detente y reporta** sin improvisar.
- No uses `--force`, `reset --hard`, `stash`, `checkout --`, `restore` ni `commit --amend`. No hagas `push` ni `merge`.
- Directorio: `/home/cesar/Dev/worktrees/scripts-refactoring-guru`. Rama: `feature/minimax-refactoring-guru-arquitecto`.
- Haz un commit por tarea. Pasa a `git add` **solo** los archivos que nombra cada tarea.
- La suite completa ejecuta el extractor, y eso reescribe `api-exports/refactoring-guru/catalog.json`. **No lo pases a stage ni lo reviertas.** Solo menciónalo en el reporte.
- Registro: `V=.superpowers/minimax/continuacion-20261027-refactoring-guru-hallazgos-medios/verificacion.txt` (ya existe). Añade cada salida con `| tee -a "$V"`. No borres lo que ya tiene.
- **Corrección del plan v1:** el comando `python3 -m unittest discover -s tests -t . -p 'test_*.py'` falla con `ImportError: Start directory is not importable`, porque `tests/` no tiene `__init__.py` (consta en `verificacion.txt:147-151`). En este plan la suite completa se ejecuta **siempre** así: `python3 -m unittest discover -s tests -p 'test_*.py'`.
- Si al editar el hook `security-guidance` vuelve a marcar `audit-ecosistema-patrones.py`, detente y copia su mensaje literal en el reporte.

Antes de empezar:
```bash
git log --oneline -1
git status --short > /tmp/m3v2-status-antes.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3
```
Lo esperado:
- El hash de HEAD empieza por `0bfa3b4`.
- La suite da `Ran 109 tests` y `OK` (o `OK (skipped=N)`, con el mismo N que reporte la línea base).
- Si algo no coincide, detente.

## Diagnóstico

**Qué hay hoy (la Tarea 3 v1 ya está en HEAD):**
- `audit-ecosistema-patrones.py:302-311`, `_dentro_de(raiz_lexica, relativo)`:
  - Hace `os.path.normpath(os.path.join(raiz_lexica, relativo))` y lo compara con `startswith`.
  - Es contención **léxica**: no sigue symlinks. El docstring (`:305-306`) lo justifica así: "un repo del manifiesto que sea un symlink dentro de la raíz (aunque apunte fuera) es legítimo".
- `construir_repos` (`:314-355`):
  - `:320` hace `raiz = base.resolve()` y `:321` hace `raiz_lexica = os.path.normpath(os.path.abspath(base))`.
  - `:324-329` comprueba la contención léxica y avisa.
  - `:330` hace `ruta = (base / relativo).resolve()`. Ese paso **sigue el symlink sin volver a comprobar la contención**.
  - La `ruta` resuelta es la que llega al detector (`ejecutar_detector`, `:414`, `cmd.append(str(repo.ruta))`) y la que se inventaría.

**Por qué es un problema:**
- Basta un `path: enlace` en el manifiesto, donde `enlace` es un symlink dentro de `~/Dev` que apunta a `/etc` o a `~/.ssh`. Pasa el filtro léxico y el auditor reporta el inventario de ese destino. Es el **[MEDIUM] Path Traversal / Symlink Containment Bypass** que marca el hook.
- El test actual consagra ese bypass:
  - `tests/test_audit_ecosistema.py:926-927` crea `enlace` → `fuera/enlazado` con el comentario "caso legítimo, se sigue auditando".
  - `:946` exige 2 invocaciones.
  - `:949` exige la fila `repo-enlace`.
  - El criterio de aceptación 2 de la Tarea 3 v1 dice lo mismo.

**Un fallo colateral del mismo punto:**
- Un `path:` con byte nulo (YAML `"repo\0ok"`) pasa el filtro léxico. Después `(base / relativo).resolve()` (`:330`) lanza `ValueError: embedded null byte` sin capturar, y el auditor entero termina con Traceback y exit 1.
- Un bucle de symlinks lanza `RuntimeError` en el mismo `.resolve()` (Python 3.12, el del entorno según `verificacion.txt:65`).

**Qué no cambia y por qué:**
- Un repo rechazado no debe ir a `fila_error` (`:538-541`). `fila_error` llama a `resolver_lenguaje`, que llama a `_contar_extensiones_en_disco` (`:212-231`), y eso haría `os.walk` sobre el destino. Por eso se descarta con AVISO y sin fila, igual que en v1.
- `escanear_repos` (`:263-287`) resuelve symlinks en `:280` por diseño y sigue fuera de alcance. Un repo enlazado dentro de `muni/` o `personal/` se sigue descubriendo.
- Las rutas que no existen pero quedan dentro de la raíz (`path: no-existe`, en `TestRobustez` `:387-431` y `TestResumenConveniencia` `:833-842`) deben seguir generando su fila de error. `Path.resolve()` no estricto no falla con rutas inexistentes, así que se conserva.
- El directorio sin permisos (`test_repo_inaccesible_se_avisa_y_se_sigue`, `:744-768`) debe seguir generando su fila. En 3.12, `resolve()` no estricto ignora `PermissionError`. La ruta queda dentro y se conserva.
- `test_el_auditor_no_invoca_git` (`:683-686`) prohíbe las cadenas `"git"` y `'git'` en el auditor. No las introduzcas.
- El AVISO no debe revelar el destino resuelto del symlink, solo el `path:` tal como está en el manifiesto. Se imprime con `!r` para que un byte nulo o un salto de línea no lleguen crudos a stderr. Los avisos los imprime `Avisos.agregar` (`:121-123`) como `AVISO: {mensaje}`.

## Tarea 1: contención sobre la ruta RESUELTA (sustituye la Tarea 3 v1)

**Archivos:**
- Modificar `tests/test_audit_ecosistema.py`: **sustituir entera** la clase `TestConfinamientoManifiesto` (líneas 913-951). No toques nada más del archivo.
- Modificar `audit-ecosistema-patrones.py`: **solo** `_dentro_de` (302-311) y el bloque de `construir_repos` de las líneas 320-330.

### 1a. Test (escríbelo primero, completo)
Borra las líneas 913-951 (desde `class TestConfinamientoManifiesto(BaseAuditor):` hasta la última línea de `test_rutas_fuera_de_la_raiz_no_se_auditan_y_se_avisa`, incluido el `assertIn` del bucle final). Pon en su lugar exactamente esto, dejando dos líneas en blanco antes de `if __name__ == "__main__":`:

```python
class TestConfinamientoManifiesto(BaseAuditor):
    """M3: solo se audita una entrada del manifiesto cuya ruta RESUELTA (symlinks seguidos) quede
    dentro de la raíz resuelta del ecosistema.

    Un `path:` absoluto, un `..` que sale o un symlink DENTRO de la raíz que apunta FUERA se
    rechazan: AVISO, ninguna invocación del detector y ninguna fila. Un symlink dentro de la raíz
    que apunta dentro se audita con su ruta resuelta.
    """

    PREFIJO_AVISO = "la ruta del manifiesto sale de la raíz del ecosistema o no se puede resolver"

    def test_rutas_que_salen_de_la_raiz_al_resolver_no_se_auditan_y_se_avisa(self):
        fuera_tmp = tempfile.TemporaryDirectory(prefix="audit-fuera-")
        self.addCleanup(fuera_tmp.cleanup)
        fuera = Path(fuera_tmp.name)
        for nombre in ("secreto", "enlazado"):
            ruta = fuera / nombre
            ruta.mkdir()
            (ruta / "app.py").write_text("def hola():\n    return 1\n", encoding="utf-8")
            subprocess.run(["git", "init", "-q", str(ruta)], check=True, capture_output=True)
        self.crear_repo("repo-ok")
        self.crear_repo("interno")
        # Symlink DENTRO de la raíz que apunta FUERA: se rechaza (la contención es sobre la ruta resuelta).
        os.symlink(fuera / "enlazado", self.base / "enlace")
        # Symlink DENTRO de la raíz que apunta DENTRO: se audita con la ruta resuelta.
        os.symlink(self.base / "interno", self.base / "atajo")
        self.crear_manifiesto(
            {
                "fuera-absoluto": {"path": str(fuera / "secreto"), "tags": ["muni", "python"]},
                "fuera-relativo": {"path": os.path.relpath(fuera / "secreto", self.base), "tags": ["muni", "python"]},
                "repo-ok": {"path": "x/../repo-ok", "tags": ["muni", "laravel"]},
                "repo-enlace": {"path": "enlace", "tags": ["muni", "laravel"]},
                "repo-atajo": {"path": "atajo", "tags": ["muni", "laravel"]},
            }
        )
        registro = self.base / "invocaciones.log"

        proc = self.correr(
            "--dry-run", "--sin-escaneo",
            env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(_payload()), "AUDIT_STUB_LOG": str(registro)},
        )

        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        self.assertNotIn("Traceback", proc.stderr)
        invocaciones = registro.read_text(encoding="utf-8").strip().splitlines()
        self.assertEqual(len(invocaciones), 2, invocaciones)
        for linea in invocaciones:
            self.assertNotIn("audit-fuera-", linea, "se invocó al detector sobre una ruta fuera de la raíz")
        self.assertEqual(
            {linea.split(" ")[-1] for linea in invocaciones},
            {str((self.base / "repo-ok").resolve()), str((self.base / "interno").resolve())},
        )
        self.assertEqual({f[0] for f in _filas(proc.stdout)}, {"repo-ok", "repo-atajo"})
        for nombre in ("fuera-absoluto", "fuera-relativo", "repo-enlace"):
            self.assertIn(f"AVISO: {nombre}: {self.PREFIJO_AVISO} (", proc.stderr)
        for nombre in ("repo-ok", "repo-atajo"):
            self.assertNotIn(f"AVISO: {nombre}:", proc.stderr)
        aviso_enlace = [l for l in proc.stderr.splitlines() if l.startswith("AVISO: repo-enlace:")]
        self.assertEqual(
            aviso_enlace,
            [f"AVISO: repo-enlace: {self.PREFIJO_AVISO} ('enlace'); no se audita"],
            "el aviso no debe revelar el destino resuelto del symlink",
        )

    def test_ruta_irresoluble_se_rechaza_con_aviso_y_sin_traceback(self):
        self.crear_repo("repo-ok")
        self.crear_manifiesto(
            {
                "repo-nulo": {"path": "repo\x00ok", "tags": ["muni", "laravel"]},
                "repo-ok": {"path": "repo-ok", "tags": ["muni", "laravel"]},
            }
        )

        proc = self.correr(
            "--dry-run", "--sin-escaneo",
            env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(_payload())},
        )

        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        self.assertNotIn("Traceback", proc.stderr)
        self.assertEqual([f[0] for f in _filas(proc.stdout)], ["repo-ok"])
        self.assertIn(f"AVISO: repo-nulo: {self.PREFIJO_AVISO} ('repo\\x00ok'); no se audita", proc.stderr)
        self.assertNotIn("\x00", proc.stderr)
```

**Fase roja (antes de tocar el auditor):**
```bash
{ echo '=== T3v2 ROJO ==='; python3 -m unittest tests.test_audit_ecosistema.TestConfinamientoManifiesto -v 2>&1 | tail -30; } | tee -a "$V"
```
Lo esperado es `Ran 2 tests` y `FAILED (failures=2)`:
- `test_rutas_que_salen_de_la_raiz_al_resolver_no_se_auditan_y_se_avisa` falla con `AssertionError: 3 != 2`. Hoy se invoca al detector sobre `repo-ok`, sobre `.../audit-fuera-.../enlazado` y sobre `.../interno`.
- `test_ruta_irresoluble_se_rechaza_con_aviso_y_sin_traceback` falla con `AssertionError: 1 != 0`, y en el stderr aparece `ValueError: embedded null byte`.
- Si da otra cosa (por ejemplo un ERROR al escribir el YAML), detente y reporta.

### 1b. Fix en `audit-ecosistema-patrones.py`

1. **Sustituye entera** la función de las líneas 302-311 (`def _dentro_de(raiz_lexica: str, relativo: str) -> str | None:` y su cuerpo) por:
   ```python
   def _dentro_de(raiz: Path, candidato: Path) -> Path | None:
       """Ruta RESUELTA del candidato si queda dentro de la raíz; None si sale o no se puede resolver.

       `raiz` ya viene resuelta. La comparación se hace DESPUÉS de seguir los symlinks: un `path:`
       absoluto, un `..` que sale o un symlink dentro de la raíz que apunta fuera se rechazan.
       Se devuelve la misma ruta que se audita: no se vuelve a resolver después.
       """
       try:
           resuelto = candidato.resolve()
       except (OSError, RuntimeError, ValueError):  # bucle de symlinks, byte nulo, etc.
           return None
       if resuelto.is_relative_to(raiz):
           return resuelto
       return None
   ```
   `Path.is_relative_to` compara por componentes (`/tmp/ab` no es relativo a `/tmp/a`) y devuelve `True` cuando las rutas son iguales. No uses `startswith` sobre cadenas.

2. En `construir_repos`, sustituye **exactamente** este bloque (líneas 320-330):
   ```python
       raiz = base.resolve()
       raiz_lexica = os.path.normpath(os.path.abspath(base))
       for nombre, cfg in manifiesto.items():
           relativo = str(cfg.get("path") or nombre)
           if _dentro_de(raiz_lexica, relativo) is None:
               if avisos is not None:
                   avisos.agregar(
                       f"{nombre}: la ruta del manifiesto sale de la raíz del ecosistema ({relativo}); no se audita"
                   )
               continue
           ruta = (base / relativo).resolve()
   ```
   por:
   ```python
       raiz = base.resolve()
       for nombre, cfg in manifiesto.items():
           relativo = str(cfg.get("path") or nombre)
           ruta = _dentro_de(raiz, base / relativo)
           if ruta is None:
               if avisos is not None:
                   avisos.agregar(
                       f"{nombre}: la ruta del manifiesto sale de la raíz del ecosistema"
                       f" o no se puede resolver ({relativo!r}); no se audita"
                   )
               continue
   ```
   - La línea siguiente (`tags = [str(t) for t in (cfg.get("tags") or [])]`) y el resto de la función quedan **igual**.
   - Ya no existe `raiz_lexica` ni el `.resolve()` posterior. La `ruta` que se añade a `declarados` y a `Repo(...)` es la que devuelve `_dentro_de`.

3. No cambies la firma de `construir_repos`, `main` (la llamada de `:853` ya pasa `avisos=avisos`), `escanear_repos`, `_ruta_relativa`, `ejecutar_detector`, ni nada de M2 (`_md`, `_codigo`, `_celda`, `_ESCAPES_MD`, `_sin_control`).

**Fase verde:**
```bash
{ echo '=== T3v2 VERDE ==='
  python3 -m unittest tests.test_audit_ecosistema.TestConfinamientoManifiesto -v 2>&1 | tail -6
  python3 -m unittest tests.test_audit_ecosistema 2>&1 | tail -3
  echo '--- greps ---'
  grep -n "raiz_lexica" audit-ecosistema-patrones.py; echo "raiz_lexica exit=$?"
  grep -nE "\"git\"|'git'" audit-ecosistema-patrones.py; echo "git exit=$?"
  grep -c "_dentro_de(" audit-ecosistema-patrones.py; } | tee -a "$V"
```
Lo esperado:
- `Ran 2 tests` y `OK`.
- `Ran 33 tests` y `OK` (`OK (skipped=1)` si corres como root).
- `raiz_lexica exit=1` sin líneas antes.
- `git exit=1` sin líneas antes.
- `2` (la definición y la única llamada).

**Commit:**
```bash
git add audit-ecosistema-patrones.py tests/test_audit_ecosistema.py
git commit -m "fix(audit): contención del manifiesto sobre la ruta resuelta, no léxica (M3, symlink bypass)"
```

**Criterios de aceptación:**
1. Una entrada del manifiesto que caiga en cualquiera de estos casos no invoca al detector, no genera fila y deja `AVISO: <nombre>: la ruta del manifiesto sale de la raíz del ecosistema o no se puede resolver ('<path tal cual>'); no se audita`:
   - un `path:` absoluto fuera de la raíz;
   - un `path:` con `..` que sale;
   - un symlink **dentro** de la raíz que apunta **fuera**.
2. **(Reescrito respecto al v1)** Se siguen auditando los dos casos que quedan dentro de la raíz una vez resueltos los symlinks. El detector recibe la ruta resuelta:
   - `x/../repo-ok`, un `..` que no sale;
   - `atajo`, un symlink dentro de la raíz que apunta dentro.
3. El symlink `enlace`, dentro de la raíz pero apuntando fuera, **se rechaza** con AVISO, y el AVISO no contiene la ruta destino.
4. Un `path:` irresoluble (byte nulo, bucle de symlinks) produce AVISO, sin Traceback y con exit 0. El byte nulo aparece escapado (`\x00`) en stderr, nunca crudo.
5. Los 31 tests previos del auditor siguen verdes. En particular, `no-existe` y `cerrado/repo-x` siguen generando su fila de error.
6. `git diff HEAD~1 -- audit-ecosistema-patrones.py` solo toca `_dentro_de` y el bloque 320-330 de `construir_repos`.

## Tarea 2: suite completa, reproducción y verificación de cierre

**Archivos:** solo se añade contenido a `$V`.

Suite completa:
```bash
{ echo '=== T3v2 suite completa ==='; python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3; } | tee -a "$V"
```
Lo esperado es `Ran 110 tests` (109 + 1 test nuevo) y `OK`, con los mismos skipped que la línea base. Si no cuadra, reporta la diferencia sin ajustar nada.

Reproducción manual del bypass, ya cerrado (todo en directorios temporales, sin tocar `/etc` ni `~/.ssh`):
```bash
R=$(mktemp -d); F=$(mktemp -d); mkdir "$F/destino"; ln -s "$F/destino" "$R/enlace"
printf 'projects:\n  repo-enlace:\n    path: enlace\n    tags: [muni, python]\n' > "$R/mani.yaml"
{ echo '=== T3v2 repro symlink fuera ==='
  python3 audit-ecosistema-patrones.py --manifest "$R/mani.yaml" --dry-run --sin-escaneo 2>&1; echo "exit=$?"; } | tee -a "$V"
rm -rf "$R" "$F"
```
Lo esperado son exactamente estas líneas (las de stderr y stdout pueden salir en distinto orden):
- `AVISO: repo-enlace: la ruta del manifiesto sale de la raíz del ecosistema o no se puede resolver ('enlace'); no se audita`
- `Repo | Entidad | Lenguaje | Smells | Alto | Patrón más urgente | Conveniente | Impacto`
- `--- | --- | --- | --- | --- | --- | --- | ---`
- `exit=0`

Ninguna fila `repo-enlace`. Si sale un AVISO de detector no encontrado, regístralo y sigue: no afecta al resultado.

Verificación de cierre:
```bash
{ echo '$ ./universal-pattern-detector --with-semgrep --base 0bfa3b4 .'
  ./universal-pattern-detector --with-semgrep --base 0bfa3b4 . 2>&1; echo "exit=$?"; } | tee -a "$V"
```
Cómo interpretar la salida:
- Lo esperado es `0 ALTO, 0 MEDIO` y `exit=0`. Pueden salir BAJO preexistentes en `audit-ecosistema-patrones.py` (`LARGE_CLASS` en `:1` y `LONG_METHOD` en `construir_parser` y `main`), que ya figuran en `verificacion.txt:216-241`. No los "arregles".
- Si aparece cualquier ALTO o MEDIO en `audit-ecosistema-patrones.py` o en `tests/test_audit_ecosistema.py`, **detente y reporta**.
- `exit=2` (semgrep o reglas ausentes): regístralo y repórtalo. No descargues reglas remotas.
- Si aparece algo con aspecto de secreto, sustitúyelo en `$V` por `<REDACTADO:NOMBRE_VARIABLE>` y repórtalo.

Cierre:
```bash
git status --short
git add .superpowers/minimax/continuacion-20261027-refactoring-guru-hallazgos-medios/verificacion.txt
git commit -m "docs(verificacion): M3 v2, contención sobre la ruta resuelta"
```
En `git status` solo puede quedar lo que ya estaba en `/tmp/m3v2-status-antes.txt`, más `api-exports/refactoring-guru/catalog.json` modificado por los tests del extractor (sin stage; menciónalo).

**Criterios de aceptación:**
1. 110 tests en verde.
2. `$V` contiene, cada uno con su `exit=` donde corresponda:
   - las secciones `T3v2 ROJO`, `T3v2 VERDE` y `T3v2 suite completa`;
   - la reproducción del symlink;
   - la verificación de cierre.
3. Hay 2 commits locales nuevos sobre `0bfa3b4`, sin push ni merge.

## Fuera de alcance
- **M1 y M2, ya implementados y aprobados:** `universal-pattern-detector`, `pattern-detector.py`, `tests/test_detectores_entrada_hostil.py`, y las funciones de escape `_md`, `_codigo`, `_celda`, `_ESCAPES_MD` y `_sin_control`, junto con la clase `TestEscapeMarkdown`.
- **`escanear_repos` y su permeabilidad por symlink:** el auto-descubrimiento sigue resolviendo symlinks por diseño. Tampoco se tocan `_ruta_relativa` ni `_es_repo_git`.
- **TOCTOU residual:** que alguien sustituya un componente de la ruta por un symlink entre la comprobación y la ejecución del detector. No se aborda aquí.
- **Escapes de salida:** no se escapa la salida `--json` del auditor (`salida_json`, `fila_dict`) ni el JSON del detector. Tampoco el resto de avisos ni las cabeceras `Manifiesto`/`Detector` del reporte.
- **Otros archivos:** `extract-refactoring-guru.py`, `--reverse-api`, unificar CLIs o JSON de los detectores, y `api-exports/refactoring-guru/catalog.json` (ni stage ni revertir).
- **Documentos de sesiones anteriores:** no se editan el `plan.md` v1 ni el `bloqueo.md` de `.superpowers/minimax/continuacion-20261027-refactoring-guru-hallazgos-medios/`.
- **Entorno y repos auditados:** no se edita `~/Dev/mani.yaml`, no se instala en `/usr/local/bin`, no se tocan `~/.config-claude` ni los hooks, y no se refactorizan los repos auditados.
- **`strix-guard/`:** sus bats y sus pruebas (incluidos los 8 `SECRETO_AWS_KEY` preexistentes).

PLAN_LISTO
