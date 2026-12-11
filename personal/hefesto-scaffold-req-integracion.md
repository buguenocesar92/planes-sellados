# hefesto-scaffold · req-integracion (aprobado 27-nov)

Opus aprobó el carril en la primera ronda (`revisar` salió 0). Construyó fable (claude-fable-5-2) y revisó Opus.
Todo quedó en local: sin push, PR ni CI. Rama `feature/req-integracion`, worktree `~/ai-worktrees/hefesto-req-integracion`.

## Qué hace
1. Une R4 (puente GitHub) y R5 (panel Filament) sobre el núcleo R2. El conflicto en el provider y en el README se resolvió
   conservando lo de ambos.
2. Cumple la Ley 21.719 hacia GitHub. Todo el texto libre pasa por el contrato `Anonimizador` antes de subir el documento
   y el `.tsp`: especificación, borrador `.tsp`, preguntas y respuestas de clarificación, y descripción.
   - El adaptador `AnonimizadorHttp` llama a `hefesto-anonimizador` (`POST /anonimizar`, Bearer).
   - Parte el texto por oraciones, no sigue redirecciones y aplica una guardia de PII residual (RUT, correo, teléfono).
   - Si falla, no se sube nada y queda el evento `github_anonimizacion_fallida`.
3. Solo despliega un PR mergeado contra la rama base configurada (`RamaBase`).
4. `--lote` funciona también después del despliegue. Repetir el mismo lote no hace nada. Para reemplazar un lote se exige
   `--motivo-lote`, y el reemplazo deja los eventos `lote_fijado` y `lote_reemplazado`.
5. `RamaOcupada` hace fallar el job de inmediato, sin reintentos, y deja el evento `github_rama_ocupada`.

## Commits
fd6a820 (plan), 0e2bff3 y 8bf0c2e (merges), e28e362, 6602c60, a9b18a2, 33c55df.

## Verificación
- Pest del módulo: 146 pasan.
- `EscritorioTest`: 4 pasan.
- PHPStan nivel 8 sin errores en el módulo.
- Pint: pasa.
- `red-team-fuzzer` y `universal-pattern-detector`: exit 0.
- Contenedores de test detenidos.

## Seguimiento `req-integracion-anon` (aprobado por Opus en la ronda 1)
- Se leyó el contrato real de `hefesto-anonimizador` (`anonimizador/app.py`) y se capturó en vivo con la imagen local
  y un token efímero. `AnonimizadorHttp` ya hablaba ese contrato. Se corrigió que ahora recorta el token, como hace el
  servicio, y que 401 y 422 tienen sus propios códigos: `anonimizador_no_autorizado` y `entrada_rechazada`.
- Test de contrato con fixtures tomados de respuestas reales (`ref` reemplazado). Prueba de humo contra el servicio
  real con `humo.sh`: 3 pasan, el contenedor se detiene y el token se borra.
- El README documenta las variables, el contrato, el fallo cerrado, los códigos y `--lote`/`--motivo-lote`.
- Commits: 2751f6f (plan), 65f131c, 3969041 y 7f318ba. Suite: 152 pasan y 3 se saltan (los de humo, sin servicio).

## Pendientes
- El bloque que crea el evento de sistema está repetido en tres clases.
- La crítica de DeepSeek no corrió. Su freno de secretos se activó con la URL de ejemplo con usuario y clave del test.
- Integración pendiente: PR a develop cuando se liberen los slots de CI y entren `sm-contrato` y #146.

## Seguimiento `req-integracion-chunk` y `req-datapy-chunk` (27-nov, ambos aprobados por Opus)
- Los dos clientes ya troceaban por oración. Se alineó el corte a la decisión de César: cortar solo en `\n`, `. `, `? `
  y `! `, nunca tras un tabulador. Una oración de más de 500 caracteres falla cerrado con `oracion_sobre_tope`.
- Tests:
  - texto de 3000 caracteres con RUT y nombre en el borde de un trozo: nunca se parten ni llegan crudos;
  - reensamblado fiel byte a byte;
  - oración de más de 500;
  - puente con especificación larga (Laravel);
  - humo contra el servicio real en los dos.
- Laravel (`feature/req-integracion`): 0e4b65c, 2c9afca, 817a01c, f0da70a y d351fcd. Suite: 158 pasan y 4 se saltan; humo: 1 pasa.
- data-py (`feature/req-datapy`, PR #143): 8051140, 05dc938, 2e323ee y 24a4aa2. pytest: 224 pasan y 3 se saltan; humo: 1 pasa.
  Está 4 commits adelante de origin y **sin push** (CI reservado).
- Lecciones de las tres replanificaciones:
  - (a) un eco que devuelve el RUT crudo choca con la guardia `pii_residual`, que es correcta y se mantuvo;
  - (b) el servicio real etiqueta «norte» como `DIRECCION`, así que los tests de humo comparan un tramo verificado en vivo.
