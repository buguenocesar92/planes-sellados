# Reporte seg-asterisk-lab-r4
- Punto 3 del plan (README.md:199, punto final): no aplicable. `infra/asterisk/README.md` tiene 52 líneas; la única línea de «transporte» (:48) ya termina en punto. No se cambió nada.
- Con la configuración actual no hay módulos cdr_/cel_ cargados ni backends CDR: no hizo falta tocar `modules.conf.tpl`.
- Rojo registrado: el grep de «red tailscale» en CUTOVER_GTD.md. Las aserciones nuevas de c2 en humo.sh pasan desde el primer intento (no hay defecto real que las ponga en rojo).
