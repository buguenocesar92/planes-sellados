# Bloqueo (6-dic ~17:10): ensayo de la Tarea 2 en cola de carga-segura

- `/home/cesar/bin/carga-segura` no deja arrancar `ensayo-hefesto-eventos-pretix-supabase` desde las ~16:05: el log
  (`~/.local/state/carga-segura.log`) repite `espera: ram=10-11G ... trabajos=0`; el umbral CARGA_MIN_RAM_GB es 16.
  No es cupo de trabajos sino RAM libre del host; subir/bajar umbrales está prohibido por el plan.
- Una primera corrida (slug `integ-eventos-pretix-supabase`) imprimió `seeded_rows=1` y quedó colgada al parar `app`/`periodic`
  (host cargado, carga ~20) hasta el tope de 10 min; dejó un bloque abierto en su verificacion.txt. El arnés exige rehacer
  con slug r2: la evidencia vigente está en `.superpowers/minimax/integ-eventos-pretix-supabase-r2/verificacion.txt`.
- Pendiente hasta que carga-segura arranque el ensayo: cierre de Tarea 2, Tarea 3 (catálogo con las líneas reales),
  VALIDACION.txt, verificación final y los dos escáneres.
