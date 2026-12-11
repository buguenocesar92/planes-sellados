# ferias: la isla app-ferias toma su .env de secretos-graneros con sops (9-nov-2026)

PR secretos-graneros#30 (merge `73b2857`, 18:57Z) y PR ferias-api-graneros#58 (merge `c2be429`, 20:27Z = 17:27 Chile). Rama de ambos: `feature/claude-ferias-sops-20261109`. Revisión de arquitecto (Codex): APROBADO. Borrador de diseño: `/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/sops-ferias-borrador.md`. Ningún valor de secreto aparece aquí.

## Qué se pidió
Ferias era la única isla sin secretos cifrados: su servidor usaba un `.env` suelto. Llevarla al mismo esquema que seguridad-graneros (repo cifrado `secretos-graneros` + sops + age).

## Diagnóstico
- Hallazgo previo: `.env` y `.env.host` del servidor divergían; el vigente era `.env`. Se cifró ese.
- El flujo de despliegue de ferias no materializaba ningún secreto desde el repositorio.

## Qué se cambió
- secretos-graneros#30: regla `ferias/` en `.sops.yaml` con la llave age pública de `app-ferias` (`age1pry5dejna6w3gguftz4xsay68jleep3yyj58k6vwmw6w3c5xg34qr50he8`) y `ferias/produccion.enc.env` (el `.env` vigente cifrado por pipe ssh a sops, sin mostrar valores). 3 archivos, +255.
- ferias-api-graneros#58: paso «Materializar los secretos de producción» en `desplegar.yml` antes de «Desplegar y verificar», como en seguridad-graneros. Tolerante: si falta el clon o el archivo avisa y sigue con el `.env` del servidor. README-despliegue: dónde viven clon, llave y deploy key; cómo cambiar un secreto (checkout con escritura, sops, PR); editar el `.env` del servidor se pierde en el próximo despliegue. 3 archivos, +66 -3.
- Preparación de la isla (fuera de los PR): deploy key de solo lectura (id 169306931), llave age de `app-ferias`, clon en `/srv/app-ferias/secretos-graneros`.

## Verificación
- La isla descifra con su propia llave: `DECRYPT_OK`.
- El descifrado coincide con el `.env` vivo variable por variable: **92/92**, misma huella.
- CI y Secretos de la PR #58 en success (runs 42690421003 y 42690420124); Secretos de `main` tras el merge (42693092662) success.

## Estado en producción (a las 17:35 Chile)
**Sigue en curso, sin resultado.** El run de CI de `main` tras el merge (42693092874) estaba `in_progress`; `desplegar.yml` (workflow «Despliegue», disparado por `workflow_run`) aún no se había iniciado: el último run listado es el 42676594645 (18:43Z, del hotfix antiabuso). El resultado del paso «Materializar los secretos» no se puede reportar todavía.

## Pendientes
- Cuando corra el Despliegue de `main`: `gh run view <id> --log | grep -i materializ` y confirmar que no cae en el camino «tolerante» (clon o archivo ausente).
- El primer despliegue con sops cambia de dónde sale el `.env`: confirmar salud 200 después.
- Rotación futura de la llave age de la isla y de la deploy key (no definida).
