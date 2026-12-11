# Textos legales del pack minimarket

Este pack **no duplica** los borradores legales: los referencia. Viven fuera de este repo, en
`~/Dev/prompts-contabo/serie/diseno-06-datos/`, y son **borradores que necesitan revisión de abogado** antes
de usarse con un cliente. Ninguno es asesoría legal.

| Documento | Para qué | Archivo |
|---|---|---|
| Contrato de encargo de tratamiento | Entre Hefesto (encargado) y cada cliente (responsable) | `contrato-encargado.md` |
| Lista de subencargados (Anexo A) | Autorización específica de subcontratación | `subencargados.md` |
| Registro de actividades de tratamiento | Plantilla por tenant, la llena el cliente | `rat-plantilla.md` |
| Procedimiento de derechos ARCOP | Cómo atender solicitudes de los titulares | `arcop-procedimiento.md` |
| Procedimiento ante brechas | Aviso y registro de vulneraciones | `procedimiento-brechas.md` |
| Política de privacidad de Hefesto | Del portal de Hefesto, no del sitio del cliente | `politica-privacidad.md` |
| Términos de servicio | Plataforma y Estudio | `terminos-servicio.md` |
| Pendientes para el abogado | Preguntas abiertas, vigencia de la Ley 21.719 | `pendientes-legales.md` |

## Lo que sí lleva el pack

Las páginas **Privacidad** y **Cookies** del sitio WordPress (`../wordpress/paginas/`) son un esqueleto base
con los datos del negocio como placeholders. Nacen en estado `borrador` y **no se publican** hasta que un
abogado las revise: el cliente es el responsable de los datos de su sitio y debe aprobar el texto.

## Reglas que respeta el pack

- Ningún dato personal real (RUT, teléfono, correo) ni credencial en los archivos; lo valida `scripts/validar-pack.sh`.
- Odoo se usa solo para contabilidad: el bundle no emite documentos tributarios electrónicos. Las facturas y
  boletas se emiten en el sistema gratuito del SII y los textos del pack lo dicen.
- Las plantillas de WhatsApp son de utilidad y no llevan contenido promocional.
