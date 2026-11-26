# Editor de vídeos de la tienda de regalos

Montado siguiendo el tutorial de @tumadreanna_ (TikTok): carpetas, skills, estilo y prompt.

## Carpetas
- `VÍDEOS PARA EDITAR/MATERIAL GRABADO/` → vídeos en bruto (entrada).
- `VÍDEOS PARA EDITAR/REFERENCIAS/` → vídeos y capturas de inspiración.
- `VÍDEOS PARA EDITAR/REFERENCIAS/MI ESTILO/` → 5 imágenes que definen el estilo (paleta, tipografía, cómo se ven las tarjetas).
- `VÍDEOS PARA EDITAR/RESULTADOS/` → vídeos terminados (copiar aquí el master final de cada vídeo).
- `edit/<id>/`, `remotion/`, `brands/` → trabajo interno del editor (IT Reelsmaker).

## Prompt del tutorial
Cuando el usuario diga algo como **"Edita estos vídeos paso a paso usando MI ESTILO como referencia"**:
1. Mira primero todas las imágenes de `REFERENCIAS/MI ESTILO/` (y lo que haya en `REFERENCIAS/`): saca de ahí la paleta, la tipografía, el tipo de tarjetas y el ritmo, y actualiza el perfil de marca `brands/tienda-regalos` (colores, fuentes, `rules.md`, `guide.md`) si hace falta.
2. Edita cada vídeo de `MATERIAL GRABADO/` con la skill **it-reelsmaker** (corte por audio, tomas repetidas, cámara virtual, subtítulos, mastering) siguiendo todos sus pasos y preguntas, sin cortar nada sin un "sí".
3. Para motion graphics que el kit de Remotion no cubra (tarjetas tipo "PASO 1", ventanas de pantalla encima de la persona, títulos animados, subtítulos detrás de la persona) usa **hyperframes** (subtítulos: `references/captions.md`) y **media-use** (iconos, música, sonidos, etalonaje).
4. Deja el vídeo final en `RESULTADOS/` con el nombre del original + `-editado.mp4`.

## Estilo de referencia (el del tutorial)
- Persona hablando a cámara en la mitad de abajo; arriba, una "ventana" clara con lo que se explica (capturas, carpetas, tarjetas).
- Rótulo grande en mayúsculas condensadas a la izquierda: "PASO 1", "PASO 2"…
- Palabras clave grandes en color coral sobre la persona (¿CÓMO…).
- Paleta coral / rosa empolvado / negro / crema; tarjetas con esquinas redondeadas.
- Transiciones con barrido/desenfoque rápido; CTA final tipo "COMENTA: EDITAR".

## Marca
Perfil provisional `brands/tienda-regalos` (tono `friendly`). Cambiar nombre, colores y logo cuando el usuario los dé.

## Python y herramientas
- Python: `C:\Users\miron\AppData\Local\Programs\Python\Python312\python.exe` (si `python` no está en el PATH de la sesión).
- ffmpeg y Node.js instalados con winget. Los vídeos y fotos no se suben a GitHub (`.gitignore`).
