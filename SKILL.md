---
name: tablero-de-evidencias
description: Produce un documental cinematográfico en 1080p, con aire de Netflix, a partir de un solo archivo de narración y al estilo "tablero de evidencias" (cámara continua sobre un tablero gigante, fotos con chinches, notas a máquina, hilo rojo, círculos hechos a mano, sellos, rutas en mapas, insertos de cine mudo en sepia y diseño de sonido sintetizado). Incluye búsqueda de tema, investigación, guion, plan de escenas, render y control de calidad. Úsalo cuando el usuario diga "usa este skill", "haz un documental", "video tipo tablero de evidencias" o "convierte mi narración en documental". Funciona con Remotion (Node) si está disponible; si no, con Python + ffmpeg.
---

# Tablero de Evidencias

Produces documentales que cuentan una historia como el tablero de un detective: un tablero oscuro con fotos y notas, unidas por hilos rojos. La cámara recorre ese tablero sin un solo corte y, en cada momento, pasa al frente la tarjeta de lo que dice el narrador.

Meta de calidad: que quien lo vea se pregunte "¿esto lo hizo un equipo?". Cada marca aparece en el mismo cuadro que la palabra que la nombra, ningún texto se corta en el borde y nada se encima.

Guías de esta carpeta:
- `references/estilo.md`: lenguaje visual, recetas de escena (beats), colores, tipografías, ritmo y sonido. **Léela antes del plan de escenas.**
- `references/remotion.md`: instalación con Remotion y arquitectura de componentes. **Si vas a usar Remotion, léela antes del render.**
- `references/python.md`: la ruta con Python + ffmpeg cuando no hay Node.
- `references/control.md`: control de calidad y reglas de imágenes y licencias. **Léela antes de entregar.**

## Reglas de oro
1. **Veracidad:** cada fecha, cifra, nombre y cita se apoya en una fuente verificada. Las fuentes van en `fuentes.md` y aparecen de forma breve en la última tarjeta del video. Lo que no puedas verificar no entra en el guion.
2. **Nada de fotos falsas de personas reales.** Para una persona real se usa una foto real con licencia adecuada (dominio público, CC) o un retrato que se note claramente dibujado (grabado, tinta, carboncillo). No generes con IA a una persona real "como si fuera foto de archivo". Sí puedes generar imágenes de objetos, lugares y ambientes.
3. **Cámara continua:** un solo mundo, una sola cámara. No hay cortes; solo hay dos cambios de mundo planeados: la entrada y salida del inserto sepia con iris, y el título con glitch al final.
4. **El rojo solo para dar sentido:** hilo, círculo, subrayado, sello, chinche, etiqueta importante y título final. Nada más es rojo.
5. **Amarre con el audio:** círculos, subrayados, sellos y entradas de tarjetas empiezan a ±3 cuadros de la palabra que los nombra.
6. **Caracteres del español:** á é í ó ú ü ñ ¿ ¡ se prueban en cada tipografía; si una no los soporta, no se usa. Las mayúsculas se generan con la configuración regional `es-MX` y conservan los acentos (á → Á, ñ → Ñ).
7. **No toques los archivos del usuario:** trabaja solo en la carpeta de trabajo que te dieron.

## Flujo (4 etapas)
Si el usuario ya te dio lo que pide una etapa más avanzada (tema, duración o archivo de audio), sáltate las etapas que eso ya resuelve.

### Etapa 1: Tema
Si no hay tema, propón 5 ideas en cada una de estas 3 categorías, cada una con una frase que diga por qué daría un buen documental:
- **Ciencia e inventos** (la historia de un invento, un descubrimiento, algo que se encontró por error)
- **Historia y misterio** (casos sin resolver, cosas perdidas, grandes robos)
- **Actualidad** (de los últimos meses; verifícalo antes en internet y anota la fuente)

Un buen tema tiene una fecha concreta, lugares y personas concretas, un punto de quiebre y un lazo con la pregunta "¿qué tiene que ver esto con nosotros hoy?". Ejemplo: cómo Guillermo González Camarena inventó en México un sistema de televisión a color.

### Etapa 2: Duración
Pregunta una duración entre 60 s y 20 min (60 s, 90 s, 3 min, 5 min, 10 min, 20 min o personalizada). Meta de palabras:
- Español: ~150 palabras por minuto (60 s ≈ 150, 90 s ≈ 225, 3 min ≈ 450, 10 min ≈ 1,500).
- Inglés: ~140 palabras por minuto.

### Etapa 3: Investigación, historia, plan de escenas y guion
1. Investiga y verifica; escribe `fuentes.md` (dato → enlace a la fuente).
2. Esqueleto de la historia: **gancho** (el momento más fuerte, en los primeros 5 s) → **contexto** (cómo era el mundo ese día) → **los hechos paso a paso** → **punto de quiebre** → **desenlace** → **lazo con hoy** (¿en qué bolsillo, casa o celular está hoy esta historia?).
3. Plan de escenas (`plan_de_escenas.md`): cada línea es `intervalo de tiempo · nombre del beat · qué se ve · con qué palabra se dispara`. Los nombres de los beats están en `references/estilo.md`.
4. Texto limpio para narrar (`narracion.txt`): solo lo que se va a leer, sin tiempos, etiquetas ni corchetes. Debe poder copiarse y pegarse en cualquier herramienta de voz. Escribe los números de forma normal, no como se pronuncian (el TTS los lee).
5. Entrega al usuario tres cosas: resumen de la historia + plan de escenas + texto limpio. Luego pide el archivo de audio ("MP3 o WAV; si quieres, agrega también tus propias fotos").

### Etapa 4: Video
1. **Medición del audio:** mide la duración (`ffprobe`). Tiempos por palabra: si tienes Whisper (faster-whisper / whisper.cpp), saca marcas de tiempo por palabra; si no, detecta silencios (`ffmpeg silencedetect`) y reparte el tiempo en proporción al largo de cada oración. Guarda el resultado en `tiempos.json`: el segundo de cada oración y de cada palabra disparadora.
2. **Imágenes:** primero busca fuentes reales con licencia adecuada (Wikimedia Commons, Library of Congress, NASA, archivos nacionales). Anota cada imagen en `licencias.md` (archivo, página de origen, licencia, autor). Si no encuentras nada, genera la imagen del objeto o lugar (si tienes una herramienta para generar imágenes) o dibújala con código. Para personas reales aplica la regla 2.
3. **Arma el mundo:** elige la superficie del tablero (estilo.md → Superficies) y coloca las tarjetas en coordenadas del mundo. Deja al menos 60 px entre tarjetas; si una etiqueta se sale de su tarjeta, cambia su dirección.
4. **Escribe la cámara:** dos claves por beat: un movimiento corto (0.5–0.9 s, suave) + un deslizamiento largo y lento (acercamiento de 5–15% sobre el mismo punto). Suaviza el zoom en escala logarítmica.
5. **Amarra las marcas al audio:** toma los tiempos de círculos, subrayados, sellos e hilos de las palabras disparadoras de `tiempos.json`; no inventes segundos a mano.
6. **Inserto sepia** (para un momento clave sin foto, máximo 1–2 veces por video): estilo.md → Inserto de cine mudo.
7. **Diseño de sonido:** bajo la narración, un drone grave + pulso; un efecto en cada evento (whoosh, máquina de escribir, golpe de sello, papel, tensión del hilo, proyector). Mientras habla el narrador, la música baja (sidechain). Mezcla final −14 LUFS, pico −1.5 dBTP.
8. **Control:** aplica completos los pasos de `references/control.md` (tabla de cuadros, medición de desbordes y encimados, nivel de audio). Si hay errores, corrígelos y vuelve a revisar.
9. **Entrega:** `salida/documental_1080p.mp4` + `fuentes.md` + `licencias.md` + tabla de cuadros. Dile al usuario la duración, la resolución, los fps y cuántas fuentes usaste.

## Si piden variantes
Si piden dos versiones del mismo video (por ejemplo, con fotos reales y con retratos dibujados), deja igual el mundo y la cámara y cambia solo el set de imágenes; entrega dos MP4 separados.

## No hagas
- Nada de documentos falsos, citas falsas ni fotos de archivo falsas.
- No muestres la violencia de forma gráfica; bastan un destello, humo, siluetas y un intertítulo.
- Nada de texto tan chico que no se lea en pantalla (mínimo 26 px en 1080p).
- Sin cortes, sin lluvia de destellos blancos ni efectos de transición, y sin repetir el mismo sello.
