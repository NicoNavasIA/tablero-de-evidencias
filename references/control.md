# Control de calidad (antes de entregar, completo)

## 1. Tabla de cuadros
Saca un cuadro del inicio y otro de la mitad de cada beat, acomódalos en una tabla de 4 columnas y revísala tú mismo en tamaño grande. Si aparece alguno de estos problemas, corrígelo y vuelve a generar la tabla:
- Un texto se corta en el borde de la pantalla o queda fuera del área segura de 64 px.
- Se enciman dos etiquetas, una etiqueta y una cara, o un sello y otra tarjeta.
- Un círculo o subrayado se desvía más de unos cuantos píxeles de su línea.
- Un hilo pasa encima de una cara o de un texto que hay que leer (los hilos se sujetan al borde de la tarjeta o a la chinche).
- Texto demasiado chico para leerse (< 26 px) o con poco contraste.
- Un carácter del español (á é í ó ú ü ñ ¿ ¡) aparece como cuadro o signo de interrogación.
- Cuadros vacíos o totalmente negros (salvo los momentos de iris planeados).

## 2. Medición automática (con código)
- En cada cuadro, calcula que las cajas de las etiquetas estén dentro de la pantalla y no se crucen entre sí; lista los cuadros que fallen.
- Búsqueda de cuadros negros o congelados: `ffmpeg -vf blackdetect`, `freezedetect`.
- Audio: con `ffmpeg -af ebur128`, −14 LUFS ±1 y pico ≤ −1.5 dBTP.
- Duración: el video no debe diferir del audio en más de 0.2 s.

## 3. Reglas de imágenes y licencias
- Persona real: foto real con licencia adecuada o un dibujo que se note como tal. NADA de personas reales en falsas "fotos de archivo" generadas.
- Cada imagen va en `licencias.md`: nombre del archivo → página de origen → licencia → autor.
- No uses imágenes con licencia dudosa.
- Las imágenes generadas de objetos o lugares no se presentan como prueba de un hecho real (nada de texto falso encima que las haga pasar por "documento").

## 4. Datos
- Cada fecha, cifra y nombre en pantalla está ligado a una fuente en `fuentes.md`.
- Cada dato del guion aparece escrito igual en pantalla (si la voz dice "1947", la tarjeta dice "1947").

## 5. Nota de entrega
Para el usuario: duración, resolución, fps, nivel de audio, cuántas imágenes usaste (reales / generadas / dibujadas) y cualquier defecto conocido.
