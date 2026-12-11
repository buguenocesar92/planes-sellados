# hefesto-alertas-ntfy-supabase · integ-alertas-ntfy-supabase-r4 (10-dic-2026)

- Rama `feature/integracion-ensayo-6dic` → PR #5 a `develop` (abierta, SIN merge: zona sensible).
- Commits: 0cfcbc8 (merge de develop/n8n), 0c50968 (restore_files exige el sha256 de files.tar.gz).
- Verificación local: orden 0→1→2→4→3→final; bats 45/45; rojo contra ceef66c con controles verdes; ensayo ENSAYO OK
  sobre el HEAD final (rutas_home=0); gitleaks y escáneres sin ALTO/MEDIO. CI de GitHub verde (pruebas + secrets).
- Anomalía de proceso: el plan NO quedó sellado en el arnés (su última crítica seguía en OBJECIONES pese al texto
  «Sellado forzado»), así que `revisar` no pudo correr. Revisión Claude Opus directa, solo lectura, APROBADO
  (`revision-directa-opus.md` en el slug); los tres puntos que no pudo ver (mensajes sin atribución, ci.yml fusionado,
  rama al día) los comprobé a mano.
- Pendiente: confirmación de otra casa; observaciones no bloqueantes (docker falso con código 99 no discrimina,
  restore_files abre el tar tres veces, el hash no protege contra quien edite el manifiesto).
