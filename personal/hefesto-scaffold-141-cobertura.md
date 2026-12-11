# #141 (feature/scaffold-import → develop): cobertura por carril (4-dic)

Compilado por un subagente de solo lectura a partir de `~/.local/state/minimax-arquitecto/hefesto-import*/<slug>/`, de las copias en los
worktrees, de `~/ai-worktrees/_logs/` y de los informes. Cuando un dato no está en disco, dice «no consta».
Head del PR: 911a9b80. Casas: Anthropic (claude/opus/sonnet/haiku/fable), OpenAI (codex), Google (gemini) y MiniMax.

| Carril (slug) | Commits | Constructor | Revisores (veredicto, casa) | ¿APROBADO de otra casa? |
|---|---|---|---|---|
| import-ir-contrato (carril 1) | fce315e4 f5d1b2f7 e1b504e6 e2f6b112 d607b18c 59f657fa | T1-3 no consta (el log se perdió con un reinicio; `anexo-coordinador.md:3`). T4 y la ronda 3, sonnet | Opus CAMBIOS ×2, luego APROBADO (Anthropic) | **No** |
| import-parsers-py (2) | ff53da04 70ca3698 98c66163 9fa53192 6b3b49be 1427d216 | sonnet | Opus APROBADO | **No** |
| import-semantica-py (3) | 624c1abf acf73076 288eb544 44a5f1ed ce90c105 | sonnet | Opus APROBADO | **No** |
| import-emisores-datos (4) | 3c4385ca 35c9f10a ab4288ac 844780a5 af8de191 a57778b8 00f7e6d4 | sonnet | Opus CAMBIOS ×2, luego APROBADO | **No** |
| import-emisores-ui (5) | ba53703f 9bbf7fad 28bf4086 9d3822db 4a69bc4a 4cbb0371 7bedf60f | sonnet | Opus APROBADO | **No** |
| import-fix-tests-emisores | e68a2d54 | sonnet | Opus APROBADO r2 | **No** |
| import-cli-e2e (6a) | 8115c025 c28d3ef8 9b036748 96b8a0f8 63a04aca | sonnet | Opus APROBADO | **No** |
| import-e2e-modulo (6b) | 44fd879d 5c5bb250 524ed1d6 30cea960 2226a452 | sonnet | Opus CAMBIOS, luego APROBADO r3 | **No** |
| import-cierre | 47ff91f5 260d5e12 | sonnet | Opus APROBADO | **No** |
| import-endurecimiento (mejora A) | 420fe7d8 7a55fcd8 048dbc4d 307183af 0a69b58c | Fable 5.2 | Fable APROBADO r2 | **No** |
| import-modulo-tsp (mejora B) | 9535f85a 24599bb8 f830226c 3011dff6 | Fable 5.2 | Fable APROBADO | **No** |
| import-openapi (mejora C) | 4fa18fa1 4d106dd8 418fe915 fe948c1b 78d233af | Fable 5.2 | Fable APROBADO | **No** |
| import-ci-uv | 2e86b169 | MiniMax-M3 | Gemini APROBADO (Google) + Opus APROBADO | Sí |
| import-fixture-veterinaria-r2 | 6f06e2bb 7c3f08b8 (cherry-pick de sonnet y MiniMax del carril original, que se invalidó) | MiniMax-M3 / sonnet | Codex APROBADO (OpenAI) + Opus como confirmación | Sí (el código viene del carril invalidado) |
| import-141-develop (r5; r2 INVALIDADA) | merge 44fbf864 | MiniMax-M3 (r1) y verificación determinista | Codex APROBADO + Opus APROBADO | Sí |
| import-141-extras-test | 99f58f9b | Codex (opción B) | Codex APROBADO + Opus APROBADO | Sí |
| import-141-develop2 | merge 158b36e0, 911a9b80 (saca `.superpowers`) | script determinista | Codex APROBADO + Opus APROBADO | Sí |

Fixes D (PR #148) y E (PR #149): no tienen commits propios en #141; entraron a develop por sus propios PR.

## Huecos

1. **Hay 12 carriles, unos 59 commits y el grueso del importador, que solo vio Anthropic.** Los construyó sonnet o Fable
   y los aprobó Opus o Fable. La crítica de DeepSeek falló en todos (`consultas.log`), así que ninguna otra casa vio
   ni el plan ni el código. Eso ocurrió en la etapa «Opus arquitecto y revisor» del 26 y 27 de noviembre.
2. **No consta quién construyó las tareas 1 a 3 de ir-contrato.**
3. **El código de veterinaria-r2 es un cherry-pick del carril original, que se invalidó por haberse editado su
   evidencia.** r2 rehízo la verificación y la revisión. La crítica posterior de Gemini, con 9 objeciones, no se anexó.
4. **La evidencia de import-141-develop r1 y r2 no vale** (MiniMax no se detuvo ante el bloqueo). Lo que sostiene el
   merge es r5.
5. **En ci-uv y veterinaria-r2, MiniMax-M3 figura como `unrecognized_model`.** No se comprobó contra qué endpoint
   corrió.

Para cerrar el hueco 1 antes del merge, la opción es una revisión de otra casa (Codex, o Gemini cuando haya sesión)
del diff de esos 12 carriles, carril por carril. Codex tiene cuota hoy.

## Carril de bajos (posterior a #141), aprobado por dev-8e el 4-dic

- `source.file` sin patrón de ruta relativa: es metadato, no se lee ningún archivo con él.
- Test de migraciones sin FK ni RLS.
- Entidad `User`: el test emitido importa a la vez `App\Models\User` y el modelo del módulo (`TestModuloEmitter.php:100` y `:122`), y la tabla `users` choca con la de la app.
- Password heredado en md5 o sha1: no se re-hashea como texto plano (el usuario no podría entrar). Se verifica con el algoritmo heredado y se re-hashea al iniciar sesión.
- `validate_resumen()` acepta NaN/Infinity (`summary.py:138`), y el test de límite de archivos del scanner OpenAPI no prueba el orden (`test_importer_scanner_openapi.py:147`).
- Marca explícita de «autenticable» en el IR: un password de login fuera de `users`/`usuarios` (`funcionarios`, `cuentas`) queda con `encrypted` y no con `hashed` (riesgo residual declarado en i141-fix-credenciales-r2).
