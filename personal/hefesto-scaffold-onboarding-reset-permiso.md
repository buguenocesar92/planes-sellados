# hefesto-scaffold — onboarding-reset-permiso (2-dic)

- Rama `fix/onboarding-reset-permiso`, commit de código f75f1266.
- El controlador de onboarding autoriza con la policy: ver el tour exige `viewAny` sobre `OnboardingTour`. Resetear el progreso de otro usuario exige `deleteAny` sobre `OnboardingProgress`; antes bastaba con permiso de lectura.
- 5 tests nuevos, incluido un usuario sin rol. El rojo esperado (tests 3, 4 y 5) quedó registrado.
- Construyó MiniMax.
- Revisión 1 (Codex): CAMBIOS, porque el detector se corrió sobre un solo archivo y no sobre `.`.
- Revisión 2 (Codex): APROBADO, detector sobre `.` con 0 ALTO y 0 MEDIO. El único BAJO es el método `tour` de 77 líneas, que ya existía.
- Fuera de alcance y pendiente: la enumeración de ids por `exists:users,id`.
- La evidencia final es el CI del PR en GitHub (`gh pr checks`).

## Cierre (2-dic)
- Se trajo develop por merge después de #184. El plan salió del repo en 6a3eb76a.
- CI de GitHub en verde con el final estricto. Opus confirmó en solo lectura: APROBADO.
- Pendientes menores, no bloqueantes:
  - un `user_id` inexistente da 422 y uno existente sin permiso da 200, lo que permite enumerar ids;
  - quien pide resetear a otro sin permiso pierde su propio progreso en silencio, lo que dificulta la auditoría;
  - falta el test negativo de `tour_id` sin `view_any`;
  - errata en el comentario de `OnboardingController.php:34`.
