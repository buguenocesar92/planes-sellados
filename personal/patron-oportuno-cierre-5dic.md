# patron-oportuno: cierre de PRs en borrador, 6-dic-2026

Repo: Hefesto-spa/patron-oportuno
- **#12 «PROPUESTA: umbrales de Extract Method propios para Python» → (d), queda en borrador.**
  - CI en verde (`tests` ×2), `MERGEABLE`.
  - El cuerpo dice «**Borrador para que César decida**». Es una propuesta de calibración, y el propio PR advierte que hay solo 6 casos de EM por partición y que la regla de adopción (sube F1, sobreingeniería ≤ 0.10, ningún repo empeora) se formuló **después** de ver la calibración.
  - **Pregunta exacta para César**: ¿adopta los umbrales 6/1/4 con X2 para Python (EM en prueba: F1 de 0.55 a 0.73, sobreingeniería de 2/20 a 0/20), sabiendo que la muestra es de 6 casos por partición y que la regla se fijó a posteriori?
