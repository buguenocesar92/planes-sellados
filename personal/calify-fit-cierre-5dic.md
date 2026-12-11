# calify-fit: cierre de PRs en borrador, 6-dic-2026

Repo: Hefesto-spa/calify-fit
- **#10 «Integración 21-nov: a11y, CSP, comida JSON, pagos y contrato nuevo de cuenta» → (d), queda en borrador.**
  - Estado: `MERGEABLE`, checks en verde (`build`, `lcp`, `CI listo`). Ya existe el requisito del comentario del 2-dic, la compuerta de Lighthouse con LCP en la CI. El contrato que necesita la PWA (`calify-fit-api` b671729) ya está en `main` de la API: `compare main...b671729` da `behind`, ahead 0.
  - Por qué no se fusiona: el cuerpo dice «**Borrador: no fusionar todavía**» y «**Pantallas nuevas (César debe verlas antes de fusionar)**»: acceso y registro del build demo, acceso de producción sin demo y «Contraseña de la cuenta». Es una aprobación visual de producto que no puedo dar por él. Además va directo a `main`, que publica en Cloudflare Pages (calify.hefesto-studio.cl), es decir, producción inmediata.
  - **Pregunta exacta para César**: ¿aprueba las pantallas nuevas (capturas en `calify-pwa-capturas/` en el Xeon) para publicar #10 en calify.hefesto-studio.cl?
