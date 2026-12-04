# Interacción: motor de corriente continua

Modelo 3D interactivo de un motor de corriente continua, hecho para entender cómo gira.

**Ver en vivo:** https://juale86.github.io/Motor-induccion-cc/

## Qué se puede hacer

- Elegir de 1 a 6 bobinas en el rotor y de 1 a 3 espiras por bobina.
- Cambiar la tensión y ver cómo varían el empuje y la velocidad.
- Frenar el motor en el punto muerto: con 1 bobina queda trabado, y con 2 o más arranca solo.
- Invertir la batería para cambiar el sentido de giro.
- Ver la corriente recorriendo la bobina y las delgas, que tienen los ganchos de soldadura.

## Tecnología

Un solo archivo `index.html`, con HTML, CSS y Canvas 2D. No usa librerías ni build; solo carga las tipografías de Google Fonts.

Para verlo localmente, abrí `index.html` en el navegador.

## Nota

Es un modelo simplificado: cada bobina tiene su propio par de delgas. En un motor real las bobinas van conectadas en cadena, con una delga por bobina.
