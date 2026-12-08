---
name: Bruma
description: Sistema de diseño de una web de teclados mecánicos, para usar con agentes de IA.
colors:
  blanco: "#ffffff"
  niebla: "#e8eded"
  menta: "#cfdfde"
  petroleo: "#1f5560"
  petroleo-oscuro: "#12343c"
  texto: "#10262b"
  texto-suave: "#486066"
  naranja: "#bf410d"
  naranja-claro: "#ff8650"
typography:
  h1: { fontFamily: Sora, fontSize: 5rem, fontWeight: 700 }
  h2: { fontFamily: Sora, fontSize: 2.25rem, fontWeight: 700 }
  h3: { fontFamily: Sora, fontSize: 1.25rem, fontWeight: 700 }
  texto: { fontFamily: Figtree, fontSize: 1rem, lineHeight: 1.5 }
rounded:
  tarjeta: 22px
  boton: 99px
spacing:
  hueco: 20px
  margen: 40px
  seccion: 80px
---

# Diseño de Bruma

## Estilo general

Web de producto al estilo de apple.com: titulares grandes, frases cortas, mucho
espacio libre y la foto del teclado como protagonista.

## Colores

- **Petróleo oscuro:** cabecera y pie.
- **Menta y niebla:** fondos de la portada y de las tarjetas.
- **Naranja:** solo para lo que se pulsa y para los iconos. Nunca como fondo grande.
- **Texto suave:** descripciones, siempre sobre blanco o niebla.

Los colores se usan con las variables de `:root`, no escritos a mano.

## Tipografía

- **Sora** para títulos y logotipo, con las letras algo juntas (`-.03em`).
- **Figtree** para todo lo demás.

## Maquetación

- Todo se coloca con **flexbox**. No usar grid ni float.
- Ancho variable entre **1000px y 2000px** con la clase `.contenedor`.
- **px** para la estructura (márgenes, huecos, alturas).
- **rem, em y %** para los elementos (textos, iconos, imágenes).

## Componentes

- **Menú:** submenús que aparecen al pasar el ratón o con el tabulador.
- **Tarjeta:** fondo niebla, esquinas de 22px, sube 6px al pasar el ratón.
- **Botón:** forma de píldora, uno relleno y otro con borde.
- **Bloque:** dos por fila, fondo oscuro, texto arriba e imagen abajo.
- **Subir:** botón redondo naranja fijo en la esquina inferior derecha.

## Normas

- Todas las imágenes llevan `alt`, y los enlaces con solo un icono, `aria-label`.
- Los iconos son de Font Awesome. No usar emojis.
- Las animaciones duran unos 0,25 s y respetan `prefers-reduced-motion`.
