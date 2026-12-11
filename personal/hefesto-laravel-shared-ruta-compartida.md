# hefesto-laravel-shared — ruta-compartida (4-dic) [e595f7]

- PR: Hefesto-spa/hefesto-laravel-shared#18 → develop. Commit: b52596e, sobre la base c7da4a3.
- Qué cambia: si otra fila usa la misma ruta (de otro titular, sin titular, o de otro tipo con el mismo id), se lanza
  `RutaDeEvidenciaInvalida::COMPARTIDA_CON_OTRA_FILA` y no se borra nada. La retención salta al titular y lo cuenta
  en `rutas_invalidas`. La supresión queda en trámite. El log no lleva la ruta.
- Crítica de Codex: 9 objeciones. Se incorporaron 7 y se declararon 2: la colación es un superconjunto de la
  comparación exacta, y la carrera entre comprobar y borrar se cierra al escribir.
- Construcción: Codex (opción B). Una parada por el formato del test, que fue error del plan; se corrigió con Pint
  sin tocar ninguna aserción.
- Verificación:
  - suite SQLite: 673 pasados y 1 risky ajeno al cambio;
  - PHPStan sin errores; escáneres en 0;
  - CI de GitHub 3/3, con la evidencia estricta OK.
- Revisión: Opus APROBADO (revision-1.md). Es zona sensible y rige la excepción de César del 4-dic (Copilot 402,
  Gemini sin cuota): queda pendiente la confirmación de Gemini.
- Pendiente:
  - merge a develop (lo hace dev-8e);
  - después, #21 del kit vuelve a correr su final con shared actualizado;
  - el rechazo al escribir y el candado por ruta van en un carril siguiente si dev-8e lo pide.
