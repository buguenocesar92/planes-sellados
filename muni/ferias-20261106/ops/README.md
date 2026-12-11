# Operación ferias-graneros (proyecto Firebase ferias-graneros)

Requisito: token vigente. Si falla por vencido: `npx -y firebase-tools@15.34.0 projects:list`.
Respaldos en `respaldos/` (cifrados con age; clave pública derivada de `~/.config/sops/age/keys.txt`, o `AGE_RECIPIENT`; sin age, gpg simétrico).

## Día del despliegue
cd /home/cesar/Dev/reports/muni/ferias-20261106/ops

1. Simulacro de borrado: `python3 borrar-feria-prueba.py --dry-run`
2. Borrado real (respalda, borra, verifica): `python3 borrar-feria-prueba.py --aplicar`
   Descifrar respaldo: `age -d -i ~/.config/sops/age/keys.txt respaldos/<archivo>.age > respaldo.json`
3. Simulacro de permisos: `python3 permisos-admins.py --dry-run`
4. Asignar (solo admins sin permisos): `python3 permisos-admins.py --aplicar --permisos=gestion_ferias,gestion_puestos,ventas,historial,sobrescribir_ventas,eliminar_ventas,agregar_puestos,eliminar_puestos`
   (omitir --permisos usa los de permisos.js). Deja `registro-permisos-*.json`.
