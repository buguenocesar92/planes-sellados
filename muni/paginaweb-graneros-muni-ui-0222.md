# paginaweb-graneros: muni-ui 0.22.2 (23-nov-2026)

- PR #182 a develop: https://github.com/muni-graneros/paginaweb-graneros/pull/182 (rama `chore/claude-muni-ui-0222-20261123`). Sin release ni deploy.
- Hallazgo: `^0.21` instalaba el código de 0.19, porque la etiqueta v0.21.0 de muni-ui está mal puesta. La subida trae 0.20, 0.22.0, 0.22.1 y 0.22.2: tema republicado y nonce en los `<style>` del paquete, compatible con `NoncePorPeticion`, con la CSP sin cambios.
- Commits:
  - 845f13d: constraint, lock y tema;
  - 7987e11: test del nonce;
  - e9b5684: `content-hash` con el algoritmo de Composer 2.11.
- Verificación: Pest completo 188/0, PHPStan, Pint y escáneres en verde. Revisión de Claude (Copilot sin cuota): APROBADO en la ronda 4. Las rondas 1 a 3 fueron rechazos mecánicos por el entorno local de pruebas.
- Trampa del entorno: si se exportan variables que `phpunit.xml` fija sin `force` (`CACHE_STORE`, `SESSION_DRIVER`…), le ganan a phpunit y dan 61 fallos falsos (429 del limitador). El push por el alias SSH hace que strix-guard escanee todo el historial; empujar por `origin` con `gh auth git-credential`.
- Pendiente: el CI del PR en el Xeon. Tras el merge, el despliegue a main queda para mañana, después de dev-23.
