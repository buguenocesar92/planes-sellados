# Guion del video corto (2 a 3 minutos)

Formato demo-engine: un guion ESM con `escenas` y `pasos` (`actor`, `narrar`, `hacer(page)`), cerrado con `exigirEnPantalla` de un mensaje real. Actores del proyecto: `vecina`, `operador`, `patrullero`. Superficies: sitio público (móvil), sala (escritorio), app de terreno. Se usa pantalla dividida (`dividir`) en el traspaso vecina-sala. Voz cálida en segunda persona; subtítulos siempre. Datos de la demo únicamente.
Capítulo propuesto: `c99-demo-corta.mjs`, escena de sembrado `inicio`. Lo marcado [R3] o [F5b] se graba solo si ya están desplegados.

```js
export const escena = 'inicio';
export default {
  id: 'c99-demo-corta',
  titulo: 'Seguridad Pública en tres minutos',
  escenas: [
    { id: 'apertura', titulo: 'Bienvenida', pasos: [
      { actor: 'operador', marco: false,
        narrar: 'Te damos la bienvenida a Seguridad Pública de Graneros: el vecino avisa, la central despacha y la patrulla resuelve. Todo queda registrado.',
        hacer: async (page, { config }) => { await portada(page, { titulo: 'Seguridad Pública de Graneros', subtitulo: 'Así funciona, en tres minutos', marca: config.marca }); } },
    ]},
    { id: 'elenco', titulo: 'El elenco', pasos: [
      { actor: 'operador',
        narrar: 'Conoce a Marta, vecina; Camila, operadora; y Pedro, patrullero. Son personajes ficticios.',
        hacer: async (page) => { await elenco(page, { cast: ['marta-soto', 'camila-fuentes', 'pedro-morales'] }); } },
    ]},
    { id: 'denuncia', titulo: 'Marta avisa', pasos: [
      { actor: 'vecina',
        narrar: 'Marta ve algo sospechoso y abre la portada. Toca «Denunciar un hecho», cuenta lo que ve y pone el pin en el mapa.',
        hacer: async (page) => { await ir(page, '/denuncia'); await pulsar(page, 'role=button[name="Enviar aviso"]'); } },
      { actor: 'vecina',
        narrar: 'Recibe su folio y su código de seguimiento: con eso sigue su aviso sin crear cuenta.',
        hacer: async (page) => { await exigirEnPantalla(page, 'Aviso recibido'); } },
    ]},
    { id: 'sala', titulo: 'La sala despacha', pasos: [
      { actor: 'operador', dividir: ['vecina', 'operador'],
        narrar: 'Y la sala lo ve entrar al instante. Camila lo confirma y elige la patrulla más cercana.',
        hacer: async (page) => { await ir(page, '/consola/sala'); await pulsar(page, 'role=button[name="Confirmar"]'); } },
      { actor: 'operador', dividir: null,
        narrar: 'Asigna la patrulla P-01, sugerida por ruta real.',
        hacer: async (page) => { await pulsar(page, 'role=button[name="Asignar"]'); await exigirEnPantalla(page, 'Entregado al teléfono'); } },
    ]},
    { id: 'llamada', titulo: 'El 1511 [R3]', pasos: [
      { actor: 'operador',
        narrar: 'Si en cambio suena el 1511, una franja avisa «Sonando». Con un toque, «Registrar desde esta llamada».',
        hacer: async (page) => { await exigirEnPantalla(page, 'Sonando'); await pulsar(page, 'role=button[name="Registrar desde esta llamada"]'); } },
      { actor: 'operador',
        narrar: 'Y si la transcripción está activa [F5b], el texto de lo que dice la persona aparece en vivo.',
        hacer: async (page) => { await exigirEnPantalla(page, 'Transcripción automática: puede tener errores.'); } },
    ]},
    { id: 'calle', titulo: 'Pedro resuelve', pasos: [
      { actor: 'patrullero',
        narrar: 'En el teléfono de Pedro suena el aviso. Acepta, llega al lugar y resuelve con una foto.',
        hacer: async (page) => { await pulsar(page, 'role=button[name="Aceptar incidente"]'); await pulsar(page, 'role=button[name="Llegué al lugar"]'); } },
      { actor: 'vecina',
        narrar: 'Marta, sin ver nunca dónde está la patrulla, lee el estado.',
        hacer: async (page) => { await exigirEnPantalla(page, 'Una patrulla está en el lugar.'); } },
    ]},
    { id: 'cierre', titulo: 'Cierre', pasos: [
      { actor: 'operador', marco: false,
        narrar: 'Todo queda registrado y auditado. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.',
        hacer: async (page, { config }) => { await cierre(page, { mensaje: 'Seguridad Pública de Graneros', marca: config.marca }); } },
    ]},
  ],
};
```

Tiempos aproximados: apertura 10 s, elenco 10 s, denuncia 35 s, sala 35 s, llamada 25 s, calle 30 s, cierre 10 s: unos 2 min 35 s.
Pendiente: confirmar los selectores reales al grabar (los de arriba salen de los nombres de botón del catálogo, no de pruebas en vivo).
