# hefesto-scaffold — mejora-primer-uso-r5 y r6 (PR #208), 10-dic

- r5: merge de develop ba97066e (3 conflictos: CHANGELOG, imports de AppServiceProvider, marca del panel). La marca usa el
  nombre corto del perfil y, sin perfil o sin tenant, `__('panel.marca')` en vez del literal. Tests: MarcaDelPanelTest
  (sin base, en/pt_BR/es_CL) y 6 casos en PieDelSitioTest. Revisión Opus: APROBADO.
- Merge de develop 7abafb54 (#274): solo CHANGELOG (unión).
- r6: 7 rojos del CI tras integrar develop (esquema users, withLocale inexistente, html lang con salto, travel en los
  tests del token, exclusión PHPStan de requerimientos, RutValido ausente en el proyecto generado, pie y página del perfil
  de la institución traducidos a es/en/pt_BR). Revisión Opus: APROBADO. CI dc7dfc80: 14/14.
