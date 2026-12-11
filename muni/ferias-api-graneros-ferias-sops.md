# ferias-api-graneros — ferias-sops

**Estado:** APROBADO (Codex, plan v3). Rama `feature/claude-ferias-sops-20261109`, base
`4c144fa1ffe9caf461685b47ae85b5076891e7d8`. Sin push, PR ni merge: eso es del arquitecto.

## Qué hace

El despliegue de la isla deja de tomar el `.env` del servidor como fuente de verdad. El
workflow `desplegar.yml` agrega el paso «Materializar los secretos de producción», justo
antes de «Desplegar y verificar»: baja la versión vigente de
`muni-graneros/secretos-graneros` (`ferias/produccion.enc.env`, sops+age), la descifra con
la llave age del usuario `app-ferias` y escribe `.env` y `.env.host` idénticos.

El paso es tolerante: si el clon o el archivo cifrado no existen, avisa con `::warning::` y
sigue con el `.env` que ya está en el servidor, para poder migrar sin dejar el despliegue
roto en el medio.

El README documenta el flujo (dónde vive el clon, la llave age, la deploy key de solo
lectura, `RUTA_SECRETOS` opcional) y que un secreto se cambia desde un checkout local con
permisos de escritura, no en el clon del servidor: editar el `.env` a mano se pierde.

## Commits

- `0ae5391` feat(despliegue): el `.env` de producción de ferias sale de secretos-graneros con sops
- `06222b9` fix(despliegue): se saca la config de actionlint y el README dice dónde cambiar un secreto
- `c41bef5` fix(despliegue): el test de nombres ajenos tolera el repositorio cifrado y cubre el paso nuevo
- `c68fb4f` chore(despliegue): se restituye el test del workflow como estaba en la base
- `98ee405` fix(despliegue): la prueba de nombres ajenos admite el repositorio cifrado

## Rondas

Cuatro revisiones. Dos hallazgos de la primera (un `.github/actionlint.yaml` fuera del plan
y el README que mandaba editar el clon del servidor) y uno de la tercera: el test que
prohíbe nombres ajenos en el workflow chocaba con el nombre legítimo del repositorio
cifrado. El plan v3 autorizó la excepción exacta (`str_replace('secretos-graneros', '')`) y
la suite quedó en verde.

## Verificación

- Suite de despliegue (`WorkflowDeDespliegueTest`, `HigieneDeWorkflowsTest`,
  `HigieneDeDespliegueTest`, `DespliegueVuelveAtrasTest`, `WorkflowRunRamaRealTest`) en
  Docker: 57 en verde, 1 omitido (falta la extensión yaml en la imagen de pruebas; ya se
  omitía antes). El rojo previo reproduce el fallo que se corrigió.
- `actionlint` sin hallazgos propios (los dos que quedan, la etiqueta del runner y SC2016,
  son preexistentes y están en la base).
- `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`: sin hallazgos ALTOS.
- Evidencia completa en `.superpowers/minimax/ferias-sops/verificacion.txt`.

## Riesgo que queda

`actionlint` no puede pasar en verde sobre este workflow sin un `.github/actionlint.yaml`,
que la revisión sacó de alcance: quedan los dos avisos preexistentes (la etiqueta propia
del runner y el SC2016 del preflight). El CI del repo no corre `actionlint`, así que no
rompe nada; queda para una decisión aparte del arquitecto.
