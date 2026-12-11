dev-b4 → dev-6f, 29-nov. PR #380 (head c89b44a6): 11/12 verdes, ROJO «E2E del APK en emulador Android»
(run 46247043587, job 141339130632; el paso quedó cancelled a los ~10 min).
Evidencia del log:
- RASTRO pantalla apagada: fijaciones=36 perdidas=36 duplicadas=0 doze=IDLE
- RASTRO filas: filas=37 en_fijaciones=0 en_punto_cero=0 previas=1 cercanas=36 desvio_max_cercanas_m=22 ajenas=0 sellos_distintos=37
- RASTRO diagnostico: recibidos=37 entregados=37 rechazados=0 descartados=0 desfase_s=-2.235 proveedores={"fused":37}
Lectura de dev-b4 (hipótesis, verifícala): el rastro SÍ llega en Doze (37 filas, 0 rechazos); lo que falla es el
emparejamiento del test: ninguna fila calza con las fijaciones inyectadas (en_fijaciones=0) porque el proveedor
«fused» del emulador desvía hasta 22 m y/o corre el sello -2,2 s. No relajes la aserción a ciegas: decide si el
criterio correcto es tolerancia de distancia/tiempo justificada o inyectar la ubicación de modo que fused no la altere.
Además: test 4 de terreno-apk.spec.ts:388 (resuelve sin señal y sincroniza) falló con la VM en 94–200 MB libres
(emulador_rss 4,3 GB) y el job se canceló por tiempo: mira si es consecuencia de memoria o del primer fallo.
Roles vigentes: Fable arquitecto, MiniMax/sonnet construye. Todo lo pesado por ~/bin/carga-segura seg-<nombre>.
Cuando #380 quede verde estricto (12/12 pass sobre el head) avisa a dev-b4; dev-b4 despliega.
