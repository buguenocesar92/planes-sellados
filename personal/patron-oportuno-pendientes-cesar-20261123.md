# patron-oportuno — pendientes para César (23-nov)

Estado: main desplegado automáticamente por el timer de CD (último: f65adde, licencia Apache-2.0). Hook en sombra, MCP conectado.

## Para decidir

1. **PR #12 (borrador): umbrales de Extract Method propios para Python** — https://github.com/buguenocesar92/patron-oportuno/pull/12
   - En prueba (repos abiertos), EM pasa de F1 0.55 a 0.73, la sobreingeniería de 2/20 a 0/20 y la exactitud total de 0.65 a 0.78.
   - PHP no cambia y TypeScript no se toca.
   - Cuidado: hay solo 6 casos de EM por partición, y la regla de adopción se fijó después de ver los datos.
   - Opciones: (a) aprobar y fusionar; con el CI verde, el CD lo despliega solo. (b) Esperar más días de sombra. Recomendación: (b), salvo que los 12 avisos de Python del informe de sombra sean falsos positivos; en ese caso, (a).
2. **Pasar de sombra a avisar.** Ver `patron-oportuno-semana-sombra-20261123.md`: hay 24 h de datos, 1,8 avisos por 100 ediciones, 0 errores y un máximo de 4,44 s frente al tope de 5 s. El informe sugiere 5 a 7 días hábiles más en sombra y empezar a avisar solo en Hefesto/personal.

## Para hacer tú

3. Enviar el correo a Refactoring Guru: `patron-oportuno-correo-refactoring-guru.md`, con las dos cosas a revisar indicadas en el archivo.
4. Etiquetar los 14 casos en disputa: `~/Dev/personal/patron-oportuno/docs/revision-corpus-2026-11-17.md`.

## Hecho esta noche (sin depender de ti)

- #11: el CI del Xeon instala solo desde un lock con hashes (919 tests, `pip check` limpio).
- #13: el hook registra la regla y el lenguaje de cada aviso, deja rastro si muere (`sin_cierre`) y corta a los 3,5 s antes del tope de 5 s.
- Release #14 en main (dda0de9), desplegada sola por el timer de CD a las 04:18. Comprobado: `diagnostico --por-modo` ya desglosa por regla y lenguaje (las líneas anteriores salen como `desconocida`) y el MCP está conectado.
- Sombra al cierre: 864 ediciones medidas y 20 avisos (2,3 por 100).
