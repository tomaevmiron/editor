# Cómo editar los vídeos de la tienda de regalos con Claude

Montado siguiendo el tutorial de @tumadreanna_ (TikTok).

## Paso 1 — Carpetas (hecho)
- `MATERIAL GRABADO/` → aquí van los vídeos en bruto que grabes con el móvil.
- `REFERENCIAS/` → vídeos o capturas que te inspiran.
  - `REFERENCIAS/MI ESTILO/` → **5 imágenes** de referencia de tu estilo (capturas de vídeos que te gustan, la paleta de colores de la tienda, el logo…).
- `RESULTADOS/` → aquí Claude deja los vídeos ya editados.

## Paso 2 — Skills (instaladas)
- **IT Reelsmaker** — corta pausas y repeticiones, cámara virtual, subtítulos, gráficos y audio a −14 LUFS.
- **Embedded Captions** — subtítulos integrados (también detrás de la persona).
- **Remotion** — animaciones y gráficos en movimiento.
- **Hyperframes** — motion graphics con HTML.
- **Media Use** — iconos, logos, música, voces y etalonaje.

## Paso 3 — Tu estilo y el prompt
1. Mete 5 imágenes en `REFERENCIAS/MI ESTILO/` (y si tienes, el logo de la tienda).
2. Mete tus vídeos en `MATERIAL GRABADO/`.
3. Abre Claude en la carpeta `editor` y escribe:

> Edita estos vídeos paso a paso usando MI ESTILO como referencia

Claude te preguntará el estilo de subtítulos, qué inserts quieres, te enseñará el plan de corte y no cortará nada hasta que digas "sí". El vídeo final aparece en `RESULTADOS/`.

> Los vídeos e imágenes de estas carpetas NO se suben a GitHub (están en `.gitignore`).
