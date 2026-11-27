# Ruta con Python (si no hay Node)

Necesitas: Python 3.10+, `numpy`, `pillow`, `opencv-python` y ffmpeg. (Suelen venir instalados en lugares como el modo de tareas de la app de Gemini o el entorno de código de claude.ai.)

## Arquitectura
- **No reescribas el código en cada video.** Escribe `motor.py` una sola vez y, para cada video, cambia solo `escena.json` (tarjetas, etiquetas, hilos, círculos, ruta, claves de cámara, palabras disparadoras). El modelo llena los datos y no toca el motor; así hay menos errores.
- Mundo: un lienzo grande de numpy (por ejemplo, 6000×4000). En cada cuadro se recorta una vista de 1920×1080 con la matriz de la cámara (`cv2.warpAffine`, centro + zoom + ángulo).
- Las tarjetas se dibujan una sola vez con Pillow en RGBA (papel, sombra, foto, texto a máquina); la caja en píxeles de cada línea se guarda como `meta`. En cada cuadro se colocan con matriz de cámara × matriz de tarjeta.
- Las marcas (círculo, hilo, subrayado, ruta, etiqueta) se dibujan en cada cuadro en coordenadas de pantalla: punto del mundo → `aPantalla(punto, camara)`.
- Grano: se agregan por turnos 6–8 capas de ruido generadas de antemano; la viñeta es una máscara fija.
- Los cuadros se escriben a una tubería `ffmpeg -f rawvideo -pix_fmt bgr24 -s 1920x1080 -r 30 -i -`. Divide el trabajo en tantas partes como núcleos de CPU tengas, renderiza en paralelo y luego une con `concat`.

## Audio
- La capa base y los efectos se sintetizan con numpy (drone: varias senoides graves + una onda lenta de amplitud; golpe: senoide de frecuencia que cae rápido + un ruido corto; máquina de escribir: ráfaga de ruido de 30 ms; whoosh: ruido filtrado con envolvente). `tiempos_efectos.json` → `capa_base.wav`.
- Mezcla: `ffmpeg … sidechaincompress=threshold=0.05:ratio=6 … amix … loudnorm=I=-14:TP=-1.5`, H.264 + AAC 192k, `-movflags +faststart`.

## Control
Escribe un modo como `motor.py cuadros 3.2,8.5,14.0`: que genere un cuadro en cada segundo indicado y arme la tabla. Revisa esa tabla antes del render completo (`references/control.md`).
