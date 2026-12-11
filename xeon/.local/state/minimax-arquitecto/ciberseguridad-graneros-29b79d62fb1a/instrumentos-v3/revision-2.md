Revisé el diff completo, el plan sellado, `verificacion.txt` y las secciones afectadas de Riesgos, Política e Incidentes. Encontré un solo problema.

**Lo que está bien:**
- **Revisión anterior:** el único ítem («Tarea 3 sin verificación en verde») está corregido. `verificacion.txt` trae `tarea=3 … exit=0`, y las verificaciones finales del test, `red-team-fuzzer` y `universal-pattern-detector` cerraron con salida 0.
- **Tarea 1:** `cmp` dio salida 0, así que el script quedó idéntico a `aceptacion.sh`. El rojo previo falla por los criterios correctos: falta la vigencia, falta la Ley N° 21.855, queda «plazo [verificar]» y faltan las frases del art. 14 sexies.
- **Tarea 2:**
  - Los seis instrumentos citan «15 de octubre de 2027» y «Ley N° 21.855».
  - Los «[verificar]» de plazo y vigencia se reemplazaron por «sin dilaciones indebidas (art. 14 sexies, desde el 15 de octubre de 2027)».
  - Los «[verificar]» ajenos al tema se conservaron, por ejemplo el registro de actividades, la conservación y el delegado de protección de datos.
  - Política 7.3 e Incidentes §9 incluyen todo lo pedido por el art. 14 sexies:
    - el reporte a la Agencia de Protección de Datos Personales;
    - «sin dilaciones indebidas» y «riesgo razonable»;
    - los tres casos en que se avisa a los titulares, incluida la frase «menores de catorce años»;
    - el registro de las comunicaciones.
  - Incidentes además aclara que el deber no es exigible hasta el 15 de octubre de 2027 y que la Municipalidad igual evalúa y registra cada brecha.
  - La decisión pendiente 11 de Riesgos usa la frase literal del plan. La celda «Pendiente» de H-1 (14.4) no menciona la vigencia, así que no requería ajuste.
- **Tarea 3:** cuadré los conteos de «[verificar]» de `ESTADO.md` contra el diff y coinciden en los seis documentos (39→37, 27→24, 18→16, 15→13, 21→18, 34→32). La entrada en «Verificado» está agregada.
- **Seguridad y secretos:** no hay nada que objetar; son solo cambios de texto.

1. **`instrumentos/5-gestion-riesgos/documento.md:43`**: un cambio fuera de alcance quitó contenido legal pendiente. Para no pasar de 5.300 palabras, el constructor recortó la sección 1.4. Al hacerlo, la verificación pendiente «La Municipalidad debe confirmar con la ANCI si existen exigencias adicionales de gestión de riesgos para los servicios esenciales, en particular un delegado o encargado…» quedó reducida a «Confirmar con la ANCI si exige un delegado o encargado de ciberseguridad inscrito en su plataforma [verificar].» Con eso se pierde la consulta sobre exigencias adicionales de gestión de riesgos, que no tiene que ver con la Ley N° 21.719. El plan solo autoriza cambiar la vigencia y el plazo de esa ley, y dice que los demás «[verificar]» se mantienen.
   - **Corrección:** reemplazar esa oración por «Confirmar con la ANCI si exige más gestión de riesgos a servicios esenciales, en particular un delegado o encargado de ciberseguridad inscrito en su plataforma [verificar].» Son unas 8 palabras más, y hoy quedan 9 de margen.
   - **Si el test marca más de 5.300 palabras:** compensar quitando, en la misma línea 43, la oración «Se aplican sus principios desde ya.» El plan permite abreviar la frase de vigencia mientras conserve «15 de octubre de 2027» y «Ley N° 21.855».
   - **Después:** regenerar `5-gestion-riesgos.pdf` con `--version 0.2`, «Reservado / confidencial», `--linea "Departamento de Informática · Ciberseguridad" --fecha 2026-12-06`. Actualizar en `instrumentos/ESTADO.md:17` el número de palabras de Riesgos y volver a correr `bash $S/verificar.sh instrumentos-v3 2 'bash scripts/verificar-instrumentos.sh'`, que debe dar `RESULTADO: OK (6 instrumentos)`.

VEREDICTO: CAMBIOS
