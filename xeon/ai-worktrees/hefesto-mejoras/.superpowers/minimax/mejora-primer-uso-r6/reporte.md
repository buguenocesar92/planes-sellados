## Tarea 3 — paso 0
$ grep -rnF -e "Hecho con Hefesto" -e "pie.blade.php" generador presets tools --include="*.php" --include="*.json"
(exit=1)
$ grep -rn "Hecho con Hefesto" tests e2e
tests/Feature/Sitio/PieDelSitioTest.php:129:        ->toContain('Hecho con Hefesto');
(exit=0)

## Tarea 4 — rojo
Corrida roja: Tests: 42 failed, 1 warning (44 assertions) — 43 tests (escáner + 3 navegación + 39 catálogo), no «No tests found».
Hallazgos del escáner (antes del cambio), 39:
```
  +    0 => 'PerfilDeInstitucion.php:46: Perfil de la institución',
  +    1 => 'PerfilDeInstitucion.php:48: Perfil de la institución',
  +    2 => 'PerfilDeInstitucion.php:83: Identidad',
  +    3 => 'PerfilDeInstitucion.php:84: Es el nombre con el que la institución aparece en la landing y en los correos.',
  +    4 => 'PerfilDeInstitucion.php:88: Nombre oficial',
  +    5 => 'PerfilDeInstitucion.php:94: Nombre corto',
  +    6 => 'PerfilDeInstitucion.php:97: El nombre breve que aparece arriba a la izquierda en el panel.',
  +    7 => 'PerfilDeInstitucion.php:100: Tipo de organización',
  +    8 => 'PerfilDeInstitucion.php:103: Gobierno',
  +    9 => 'PerfilDeInstitucion.php:104: Empresa',
  +    10 => 'PerfilDeInstitucion.php:105: Otra',
  +    11 => 'PerfilDeInstitucion.php:110: País de alojamiento',
  +    12 => 'PerfilDeInstitucion.php:116: Contacto',
  +    13 => 'PerfilDeInstitucion.php:117: A quién se escribe cuando alguien pregunta por esta institución.',
  +    14 => 'PerfilDeInstitucion.php:121: Correo de contacto',
  +    15 => 'PerfilDeInstitucion.php:126: Teléfono de contacto',
  +    16 => 'PerfilDeInstitucion.php:131: Dirección',
  +    17 => 'PerfilDeInstitucion.php:136: Dominio público',
  +    18 => 'PerfilDeInstitucion.php:138: Sin esquema ni ruta: ejemplo, valleclaro.example.',
  +    19 => 'PerfilDeInstitucion.php:142: Datos legales y derechos',
  +    20 => 'PerfilDeInstitucion.php:143: Dónde se publica el aviso de privacidad y a quién se escriben las solicitudes de derechos.',
  +    21 => 'PerfilDeInstitucion.php:147: Aviso de privacidad (URL)',
  +    22 => 'PerfilDeInstitucion.php:152: Canal de derechos',
  +    23 => 'PerfilDeInstitucion.php:154: Dónde se reciben las solicitudes de acceso y supresión de datos.',
  +    24 => 'PerfilDeInstitucion.php:157: Zona horaria',
  +    25 => 'PerfilDeInstitucion.php:163: Color de la institución',
  +    26 => 'PerfilDeInstitucion.php:164: El color con el que se distingue a esta institución. Se exige contraste AA con texto blanco.',
  +    27 => 'PerfilDeInstitucion.php:167: Color primario',
  +    28 => 'PerfilDeInstitucion.php:216: Perfil guardado',
  +    29 => 'PerfilDeInstitucion.php:260: Chile',
  +    30 => 'PerfilDeInstitucion.php:261: Estados Unidos',
  +    31 => 'PerfilDeInstitucion.php:262: Brasil',
  +    32 => 'PerfilDeInstitucion.php:263: Alemania',
  +    33 => 'PerfilDeInstitucion.php:264: Francia',
  +    34 => 'PerfilDeInstitucion.php:265: España',
  +    35 => 'perfil-de-institucion.blade.php: atributo «Variante para el tema oscuro»',
  +    36 => 'perfil-de-institucion.blade.php: «Guardar perfil»',
  +    37 => 'perfil-de-institucion.blade.php: «Los cambios se aplican al guardar.»',
  +    38 => 'perfil-de-institucion.blade.php: «Con texto blanco encima, este color cumple el contraste AA:»',
```
universal-pattern-detector — olores de código (heurísticas) + semgrep local opcional
Objetivo: /home/cesar/ai-worktrees/hefesto-mejoras
Alcance:  diff contra 97c5ad7891c6 · 9 archivos analizados · semgrep: /home/cesar/.config/universal-pattern-detector/semgrep-rules.yml
Hallazgos: 0 ALTO, 0 MEDIO, 2 BAJO

[1] [BAJO] app/Filament/Pages/PerfilDeInstitucion.php:84
    olor:     Método Extenso (Long Method / Bloater)
    detalle:  Método 'form' contiene 95 líneas (umbral: 50).
    patrón:   Extract Method / Command Pattern (https://refactoring.guru/smells/long-method)
    ajuste:   SÍ conviene → Command
    umbral:   más de 50 líneas (medido: 95)
    motivo:   El método tiene 95 líneas: conviene extraer y encapsular la operación (Extract Method / Command).
    ref:      https://refactoring.guru/es/design-patterns/command

[2] [BAJO] app/Filament/Pages/PerfilDeInstitucion.php:265
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'opcionesDePaises' evalúa 6 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 6)
    motivo:   El condicional evalúa 6 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy


## Tarea final — escáneres
- red-team-fuzzer: 15 archivos, 0 ALTO, 0 MEDIO.
- universal-pattern-detector: analizó 9 archivos (> 0, cuenta como evidencia); 0 ALTO, 0 MEDIO, 2 BAJO, ambos de la estructura
  previa de `PerfilDeInstitucion.php` (`form()` largo y el `match` de países, que el plan conserva a propósito). El plan
  decide «¿Amerita un patrón? No»: se anotan y no se siguen.
- Tareas 2 y 3: sin rojo/verde local con base, según el plan; su verde lo da `ci-github.sh` (arquitecto, tras el push).
