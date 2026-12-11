# Anexo del coordinador
- Hay un `astro preview` de otra corrida en el puerto 4399: no lo uses ni lo mates; usa otro puerto para tus verificaciones de navegador.
- vitest con un solo worker si la memoria aprieta. Commits con `git commit --only`, sin Co-Authored-By.
- No toques .superpowers/ salvo verificacion.txt, bloqueo.md y reporte.md.
- Instalar devDependencies (@playwright/test, @axe-core/playwright, lighthouse) está autorizado; el navegador chromium de Playwright puede ya estar en ~/.cache/ms-playwright.
- Playwright con workers=1.
