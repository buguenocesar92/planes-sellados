# Reporte — puesto extra y sesión vigente

## Hecho

- `adminAgregarPuestoExtra` ahora llama a `exigirSesionVigente(perfil, request, ErrorPuestoExtra)` dentro de la transacción, justo después de leer la ficha.
- Se incorporó la callable a la guardia unitaria de sesiones.
- Se amplió la prueba de integración para cubrir rechazo con sesión revocada, la instantánea de `puestos_extra` y `avisos_admin`, y el alta exitosa de `molino_21` con sesión vigente.

## Verificaciones

- Rojo obligatorio: falló únicamente por la guardia ausente en `puestos/agregarPuestoExtra.js`.
- Verde de la guardia: 32 pruebas pasaron.
- Suite unitaria: 37 archivos y 529 pruebas pasaron.
- Sintaxis del test de integración: correcta.
- `red-team-fuzzer`: 0 hallazgos altos/medios.
- `universal-pattern-detector --with-semgrep`: 0 hallazgos altos/medios; 1 bajo por método extenso en el archivo existente.

## Commit

```text
f46cef0d fix(puestos-extra): el alta de puesto extra rechaza una sesión revocada
```

## `git log --oneline 703225cb..HEAD`

```text
f46cef0d fix(puestos-extra): el alta de puesto extra rechaza una sesión revocada
```
