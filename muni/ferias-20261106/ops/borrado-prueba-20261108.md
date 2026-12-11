# Borrado feria PRUEBA-2-NOV — 2026-11-08: APLICADO

Autorización: César (chat, 8-nov), tras la detención inicial por datos de un funcionario en los compradores.

- Feria: `ferias/oUDExFzjY4gzn7fjFfy6`, nombre `PRUEBA-2-NOV`, activa=false (verificado por el script antes de borrar).
- Simulación y aplicación: 11 documentos reales, 0 fantasmas —
  ferias 1 · compradores 2 · cupos_diarios 1 · inscripciones 1 · inscripciones/{id}/privado 1 · personas 1 ·
  puestos 2 (ventas de prueba) · tarifas 1 · inscripciones_publicas 1.
- Sin referencias en `historial`/`codigos_autorizacion` por id de feria. No existe colección de ventas aparte.
- Respaldo (age, modo 600, descifrado comprobado: 11 documentos):
  `respaldos/feria-oUDExFzjY4gzn7fjFfy6-20261108-040525.json.age`
  (`age -d -i ~/.config/sops/age/keys.txt <archivo> > respaldo.json`). Contiene datos personales: no copiar.
- Borrado: 1 lote de 11 con precondición `exists`. Verificación del script: «NADA queda».
- Verificación posterior: GET `ferias/oUDExFzjY4gzn7fjFfy6` → 404; GET `inscripciones_publicas/oUDExFzjY4gzn7fjFfy6` → 404;
  quedan **24 ferias**.
