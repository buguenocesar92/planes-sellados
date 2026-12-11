# Cierre Hefesto — cotizador-stealth (6-dic-2026)

```
Repo: cotizador-stealth (Hefesto-spa/cotizador-stealth, privado)
Estado inicial: repo recien creado, `main` y `develop` publicados, sin CI (ningun workflow en
  .github/workflows). Rama local `develop` con 2 commits ya publicados
  (18d166a "Publica el cotizador como codigo fuente", 41be977 "Neutraliza las celdas del CSV que
  una planilla ejecutaria como formula"). Working tree limpio. El codigo corria en local (hay un
  .venv de Windows en el arbol, ignorado por .gitignore) pero ninguna comprobacion lo respaldaba.
Que hice: agregue CI con dos jobs (pytest + ruff, y gitleaks), mas pytest.ini y ruff.toml para que
  el lint y los tests sean deterministas; corrijo el unico hallazgo de ruff (F541) y publique.
  PR #1 a develop -> CI verde -> merge --merge. Release PR #2 develop -> main -> CI verde ->
  merge con AUTORIZAR_MAIN=1.
PR: #1 https://github.com/Hefesto-spa/cotizador-stealth/pull/1   Merge develop: 0a2fd9e9718df067248cbfdf736198ed94ad43b2   Release main: 0ca934b52d3c0f0c6b50a0b9f1db6860e0baa5a3
CI: verde en los cuatro runs.
  - PR #1, run 47602215840: "Pruebas y lint (pytest y ruff)" -> success; "Escaneo de secretos
    (gitleaks)" -> success.
  - Release PR #2 (develop -> main): checks SUCCESS.
  - Push a main, run 47603099590: completed/success (0ca934b).
  Evidencia local: `python3 -m pytest -q` -> "5 passed"; `ruff check .` -> "All checks passed!";
  `gitleaks dir .` y `gitleaks git .` (v8.30.1, sha256 verificado) -> "no leaks found";
  workflow validado con yamllint y actionlint.
Produccion: no despliega. El repo no tiene workflow de despliegue ni secretos
  (`gh secret list` vacio); el cotizador se corre a mano porque el scraping necesita navegador y red.
Que quedo a medias:
  - El scraping no se prueba en CI: httpx, camoufox, playwright y scrapling no se instalan a
    proposito (necesitan red y navegador). El unico modulo probado es csv_seguro.py, que no
    importa nada de eso.
  - connectors.py y cotizador.py siguen sin pruebas propias: solo se cubre csv_seguro.py.
  - No se creo etiqueta: el repo no usa tags (`gh api repos/.../tags` -> 0).
```

## Que se publico

| Archivo | Que hace |
|---|---|
| `.github/workflows/ci.yml` | Job `pruebas` (Python 3.12, `pytest` y `ruff`) y job `secretos` (`gitleaks` sobre arbol e historial). |
| `pytest.ini` | `pythonpath = .` y `testpaths = tests`. |
| `ruff.toml` | Juego de reglas explicito (`E4`, `E7`, `E9`, `F`) y `line-length = 100`. |
| `cotizador.py` | Se quita la `f` de una cadena sin marcadores (`F541`). |

Commits: `2ccfdf8` (Agrega CI que corre pytest y ruff sobre el CSV seguro) sobre
`feature/ci-python-pytest-ruff`, desde `origin/develop`.

## Por que el workflow no instala `requirements.txt`

`requirements.txt` trae `camoufox`, `playwright`, `scrapling` y `httpx`: el scraping necesita un
navegador real y acceso a AliExpress y MercadoLibre, y en el runner eso no existe (ni se puede
permitir, por lo que-sale). `csv_seguro.py` esta escrito justamente para no depender de nada
(`from __future__ import annotations`, import de `models` solo bajo `TYPE_CHECKING`), asi que el
test del CSV corre con pytest y nada mas. La suite queda independiente de esas dependencias.

## Decisiones que hubo que tomar

- **El lint tiene que ser verde sin reescribir el codigo del autor.** Con la configuracion por
  defecto de ruff 0.17.6 el repo daba 33 hallazgos (reglas `UP*` y lineas largas). Se declaro el
  juego de reglas por defecto de ruff (`E4`, `E7`, `E9`, `F`) en `ruff.toml`: es exactamente lo
  que ruff activa por defecto segun su documentacion, pero queda escrito, asi que el resultado no
  depende de la version instalada ni de una configuracion global del sistema. Con eso queda un
  solo hallazgo real (`F541`), corregido.
- **`pytest.ini` con `pythonpath = .`**: pytest mete en `sys.path` el directorio del archivo de
  prueba (`tests/`), no la raiz del repo, y `tests/test_csv_seguro.py` hace `from csv_seguro
  import ...`. Sin esto el import falla; con `python -m pytest` pasaba por casualidad, y en CI la
  invocacion debe ser explicita.
- **gitleaks con el binario oficial y el sha256 verificado**: la action de gitleaks pide licencia
  para organizaciones y falla sin ella. Version 8.30.1, el mismo pin que usa `hefesto-portal` y
  `hefesto-bundle`.

## Patron de la organizacion seguido

`Hefesto-spa/hefesto-bundle` y `Hefesto-spa/hefesto-app-veterinaria`: `permissions: contents: read`,
acciones clavadas al commit (no al tag), gitleaks como job aparte con descarga verificada,
`concurrency` para cancelar runs viejos de PR. Node 22 no aplica aqui (no hay JavaScript).
