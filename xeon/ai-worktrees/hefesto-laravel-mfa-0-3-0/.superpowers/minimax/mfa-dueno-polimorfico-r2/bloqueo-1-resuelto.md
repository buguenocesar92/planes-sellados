# Bloqueo: Tarea 5, paso 5 (plan contradictorio)

El paso 4 (`plan.md`, «exactamente estas secciones y líneas literales») exige en «Versiones antes» líneas que contienen `<`:

```
9:- web-auth/webauthn-lib: >=5.3.14,<5.3.18
10:- spomky-labs/pki-framework: <1.6.4
11:- spomky-labs/cbor-php: >=3.4.0,<3.4.3
12:- laravel/framework: <12.76.0 o >=13.0.0,<13.46.0
13:- nesbot/carbon: <=3.15.1
```

El paso 5 termina en `! grep -q "<" $f`, que exige que la nota no contenga ningún `<`. Las dos cosas no pueden cumplirse a la vez.
Resultado en verificacion.txt: `### VERIFICAR fin tarea=5 rojo=0 exit=1` (el resto de los grep del paso 5 pasan; solo falla el último).

No modifiqué el texto literal del plan para no rodear la comprobación. Pasos hechos: 1 (vendor.sha256, 3 líneas), 2 (composer show, exit 0:
webauthn-lib 5.3.18, pki-framework 1.6.4, cbor-php 3.5.0, laravel-passkeys 1.8.2, framework 13.46.0, carbon 3.15.2), 3 (stat, exit 0, b056e88…),
4 (nota-vendor.md escrita). Pasos 6 a 9 sin correr.

Arreglo propuesto para el arquitecto: que el hueco se compruebe con `! grep -qE "<[a-zA-Z]" $f` (los huecos son `<versión…>`, `<el comando…>`),
o que «Versiones antes» use «menor que» en lugar de `<`.
