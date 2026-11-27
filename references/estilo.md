# Guía de estilo: Tablero de Evidencias

## 1. Lenguaje (en todos los videos)
- **Un solo mundo, una sola cámara.** Una superficie gigante (por ejemplo, 6000×4000 unidades). La cámara se acerca, se aleja, se desliza y se inclina apenas ±2°; nunca corta.
- **Profundidad:** 3 capas. Fondo: textura de la superficie y mapa. Medio: tarjetas. Frente: a veces pasa delante de la cámara el borde borroso de un papel o polvo. Cuando la cámara se desliza, cada capa se mueve a distinta velocidad (paralaje de 3–8%). Las tarjetas fuera de foco se ven un poco borrosas (2–4 px).
- **Tarjetas:** inclinadas ±2–7°, sombra suave (12–18 px hacia abajo, desenfoque de 20–30 px), borde de papel crema. Las fotos llevan un marco blanco delgado. Al llegar, la tarjeta se "asienta" con un ligero rebote (overshoot de 4%).
- **Tipografía:** dos familias.
  - Máquina de escribir (mono): etiquetas, notas, texto de documentos. Recomendadas: *Courier Prime*, *IBM Plex Mono*, *JetBrains Mono* (todas traen acentos, ñ y signos de apertura).
  - Serif gruesa: años, títulos, intertítulos y la frase de tesis. Recomendadas: *Playfair Display*, *Libre Caslon*, *Source Serif* (traen todos los caracteres del español).
  - Antes de usar una tipografía descargada, escribe "ÁÉÍÓÚÜÑ áéíóúüñ ¿¡" en un cuadro y revísalo.
- **Textura:** grano (ruido que cambia en cada cuadro, σ 5–8), viñeta (35–45%) y un parpadeo de luz muy leve (±2%).
- **Color:** un solo color de acento, rojo `#C8322B`. Papel `#EAE2D0`, tinta `#2B2620`, fondo según la superficie (ver abajo).

## 2. Recetas de beat (usa estos nombres en el plan de escenas)
| Beat | Qué pasa | Duración |
|---|---|---|
| `TARJETA_FECHA` | El tablero se oscurece, brilla una luz cálida; arriba, día y mes en pequeño; al centro, el año en serif grande. Los dígitos giran como contador hasta quedar en el año correcto; a los lados, una línea delgada | 2–3 s |
| `ENTRA_FOTO` | La tarjeta con la foto sube desde abajo y se asienta; la cámara se le acerca despacio | 0.5 s de entrada + pausa |
| `ETIQUETA_NOMBRE` | Sobre una banda negra se escribe a máquina una etiqueta, letra por letra (~20 letras por segundo, con un `_` que parpadea al final), y una línea roja delgada la une a la chinche de la tarjeta | 1–2 s |
| `ENFOQUE_DOCUMENTO` | La cámara se desliza rápido (whip) hacia una nota o documento y se dibuja un círculo rojo tembloroso alrededor de la línea clave | 0.6 s de desliz + 0.4 s de trazo |
| `SUBRAYADO` | Bajo la línea clave se traza un brochazo rojo de izquierda a derecha | 8–15 cuadros |
| `CONECTAR` | Un hilo rojo se tensa de la chinche A a la B, con una leve curva; chinches en ambos extremos | 0.6–0.9 s |
| `SELLO` | Un sello como "APROBADO / RECHAZADO / CONFIDENCIAL / PATENTE" cae de golpe, de grande a chico; la cámara tiembla 0.3 s, con 2 cuadros de desfase RGB | 0.3 s, máximo 2 veces por video |
| `RUTA_MAPA` | Sobre el mapa se dibuja una ruta roja punteada, los puntos de las ciudades se encienden uno tras otro y el destino queda dentro de un círculo | 1–2 s |
| `CONTADOR` | Un número grande cuenta desde cero hasta la cifra (por ejemplo, "17,468 tubos"), con la unidad en pequeño al lado | 1–1.5 s |
| `INTERTITULO` | Tarjeta negra, doble marco delgado, puntos rojos en las esquinas y una frase en serif al centro ("Tres días después.") | 2–3 s |
| `INSERTO_SEPIA` | Inserto de cine mudo (sección 4) | 4–10 s |
| `TESIS` | El tablero se oscurece; a máquina se escribe la "idea vieja", se tacha en rojo y debajo aparece en serif grande la "nueva verdad", con un punto rojo al final | 3–5 s |
| `VISTA_TOTAL` | La cámara se aleja y muestra el tablero completo; regresan todas las etiquetas que se habían apagado | 2–3 s |
| `TITULO_GLITCH` | Título en serif rojo + fecha y lugar debajo; cortes de glitch de 4–6 cuadros y luego fundido a negro | 2–3 s |

**Ritmo:** al principio, 4–6 s por beat; hacia el clímax, 2–3 s. Cada etiqueta se apaga ~7 s después de aparecer (para que el tablero no se sature); en `VISTA_TOTAL` vuelven todas.

## 3. Superficies (elige una según el tema)
| Superficie | Cómo se ve | Tema ideal |
|---|---|---|
| Tablero de Mapas | Verde petróleo oscuro (`#14302E`), con un mapa tenue encima y una cuadrícula fina | Hechos que ocurren entre varios lugares |
| Cuaderno de Laboratorio | Papel sepia gastado: centro sepia cálido (`#CDB892`) que se oscurece hacia los bordes (`#6B5236`); cuadrícula tenue, manchas amarillentas, aro de café, dibujos en tinta azul negra | Ciencia e inventos |
| Mesa de Periódicos | Madera oscura, recortes de periódico, marcatextos | Política, noticias |
| Expediente | Gris carbón, polaroids, cinta masking | Biografías |
| Pizarrón | Verde negro, notas en gis, cinta blanca | Misterio, crimen |

**El fondo se ve vintage en todas las superficies:** NADA de fondo crema liso, blanco o papel limpio. Incluso en una superficie clara como el Cuaderno de Laboratorio, el fondo es papel sepia amarillento, la viñeta es de al menos 40% y hay grano de película y una ligera textura de papel en cada cuadro. Las tarjetas quedan un tono más claras que el fondo para que se lean.

## 4. Inserto de cine mudo (INSERTO_SEPIA)
Para un momento dramático sin foto (la primera vez que funciona un aparato, un laboratorio de noche, el momento de una decisión).
- **Color:** papel sepia `#E2D0AC`, tinta `#34261A`; el rojo solo en la ruta, el círculo del destino o la etiqueta del protagonista.
- **Dibujo:** siluetas planas con contorno grueso y tembloroso. "Línea hirviente": cada 2 cuadros los contornos se mueven al azar 1–2 px (sensación de 12 fps). Solo en el momento de énfasis (chispa, destello) sube a 30 fps.
- **Tratamiento de película:** grano σ≈12, parpadeo ±7%, 0–2 rayas verticales, manchas de polvo, vaivén del cuadro (gate weave, 1–2 px), viñeta fuerte.
- **Estructura:** apertura en iris → dibujo esquemático o mapa → iris → escena de perfil (personajes en silueta) → INTERTITULO → cierre en iris → regreso al tablero.
- **Sonido:** traqueteo de proyector (24 por segundo) y siseo; los efectos del tablero bajan a la mitad.

## 5. Diseño de sonido
- Capa base: un drone que ondula despacio entre 50 y 130 Hz, con un pulso suave cada 1.2 s; en los momentos de tensión sube 50%.
- Efectos: deslizamiento de cámara = whoosh; etiqueta = golpe de máquina de escribir (uno por letra); sello = golpe grave; círculo = roce de lápiz sobre papel; hilo = sonido corto de tensión; tarjeta de fecha = golpe grave.
- Genéralos por síntesis (numpy / Web Audio / sox) o usa efectos con licencia adecuada; anota en `licencias.md` la licencia de cada efecto que descargues.
- Mientras hay voz, la capa base y la música bajan a −12 dB (sidechain / ducking). Mezcla final: −14 LUFS.

## 6. Cierre
Últimos 6–8 s: `TESIS` → `VISTA_TOTAL` → `TITULO_GLITCH`. Después, una tarjeta sencilla de fuentes de 2–3 s (texto a máquina en pequeño, "Fuentes: …" y las licencias de las imágenes).
