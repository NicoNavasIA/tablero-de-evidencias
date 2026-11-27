# Ruta con Remotion

Usa esta ruta si tienes Node 18 o superior. Instalación: en una carpeta vacía, `npx create-video@latest --blank` (o a mano: `remotion`, `@remotion/cli`, `react`, `react-dom`), 1920×1080, 30 fps.

## Estructura de archivos
```
src/
  Root.tsx              composición (duración = duración del audio × 30)
  Documental.tsx        componente principal: Mundo + Camara + CapasSuperiores + Sonido
  datos/escena.ts       ÚNICO ARCHIVO DE DATOS: tarjetas, etiquetas, hilos, círculos, ruta, claves de cámara
  datos/tiempos.json    tiempos de oraciones y palabras, salidos de la medición del audio
  piezas/Tarjeta.tsx    tarjeta de foto o de nota (papel, sombra, inclinación, animación de entrada)
  piezas/Nota.tsx       nota a máquina; mide la caja de cada línea y la expone
  piezas/Etiqueta.tsx   etiqueta a máquina sobre banda negra + línea a la chinche
  piezas/Hilo.tsx       hilo rojo (path SVG, curva de caída, animación de trazo)
  piezas/Circulo.tsx    círculo tembloroso hecho a mano (path SVG, se dibuja con strokeDashoffset)
  piezas/Sello.tsx      sello (con máscara de textura, golpe + sacudida)
  piezas/Mapa.tsx       mapa + ruta punteada + puntos de ciudades
  piezas/Intertitulo.tsx, TarjetaFecha.tsx, Tesis.tsx, TituloGlitch.tsx, Contador.tsx
  piezas/InsertoSepia.tsx  inserto de cine mudo (iris, línea hirviente, tratamiento de película)
  piezas/Textura.tsx    grano (SVG feTurbulence o canvas con semilla distinta en cada cuadro), viñeta, parpadeo
public/
  audio/narracion.mp3, audio/capa_base.wav, img/…, tipografias/…
```

## Cámara
- El mundo es un solo `div` (por ejemplo, 6000×4000 px). La cámara se aplica con `transform: translate(-cx, -cy) scale(z) rotate(r)`, con el centro en el medio de la pantalla.
- En `datos/escena.ts`: `camara: [{t, x, y, z, r}]`. Interpolación: `interpolate` + `Easing.inOut(Easing.cubic)`; suaviza el zoom con `Math.exp(lerp(log z1, log z2))`.
- Paralaje: la capa de fondo se mueve con `x*0.95` y la de frente con `x*1.06`, es decir, con multiplicadores distintos.
- Sacudida: en el golpe del sello, una senoide amortiguada de 9 cuadros (±8 px / z).

## Marcado preciso (NADA de coordenadas a ojo)
- El centro, el tamaño y el ángulo de cada tarjeta están en los datos. Escribe una sola función que convierta un punto de la tarjeta a coordenadas del mundo: `puntoDeTarjeta(tarjeta, u, v)` → `u, v ∈ [-0.5, 0.5]`; aplica la rotación con el ángulo de la tarjeta. Con ella se calculan los extremos de los hilos y las chinches.
- Mide durante el render la caja de cada línea de una nota (`measureText`, o con fuente mono de ancho fijo: número de caracteres × ancho) y exponla como `cajaDeLinea(nota, i)`. Círculos y subrayados se calculan a partir de esa caja, con el mismo ángulo que la tarjeta.
- Ciudades del mapa: primero dibuja sobre el mapa una cuadrícula numerada, saca un cuadro y lee la posición en la cuadrícula, no a ojo; anótala en `mapa.ciudades`.
- Posición de las etiquetas: calcula la caja de la etiqueta en pantalla a partir de la cámara; si queda a menos de 64 px del borde o se cruza con otra etiqueta o con una cara, cambia su dirección (derecha ↔ izquierda, arriba ↔ abajo). Haz esta revisión en código, no a mano.

## Tiempos
- Cada beat se define con `disparador: "palabra"`; al ejecutarse, se convierte a segundos con `tiempos.json`. Si la palabra no aparece, lanza un error de compilación (no la recorras en silencio).
- La entrada de una tarjeta empieza 3 cuadros antes del disparador (que el ojo la vea primero); círculos y subrayados empiezan en el mismo cuadro del disparador.

## Render
- Primero los cuadros sueltos: con `npx remotion still` saca 1 cuadro de la mitad de cada beat → `control/cuadro_XX.png`, luego acomódalos todos en una tabla (`control/tabla_de_cuadros.png`) y revísala tú mismo.
- Después el render completo: `npx remotion render Documental salida/documental_1080p.mp4 --codec h264 --crf 18`.
- Haz la mezcla de audio dentro de Remotion (capas `<Audio>` con ducking mediante una función en `volume`) o después con ffmpeg (`sidechaincompress` + `loudnorm=I=-14:TP=-1.5`).
