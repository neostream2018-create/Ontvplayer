# ONTV Player para Google Sites

Este reproductor permite ver el canal ONTV con soporte para:

- Reproducción M3U8
- Botón Picture-in-Picture
- Botón Pantalla completa (Fullscreen) compatible con Google Sites

## Cómo usarlo

1. **Subir a GitHub Pages**
   - Crea un repositorio público en [GitHub](https://github.com).
   - Sube el archivo `ontv.html` a la raíz del repositorio.
   - Activa GitHub Pages en **Settings → Pages** (Branch `main`, carpeta `/ (root)`).
   - Obtén la URL pública, por ejemplo:
     ```
     https://tuusuario.github.io/ontv-player/ontv.html
     ```

2. **Insertar en Google Sites**
   - Ve a tu página en Google Sites.
   - Selecciona **Insertar → Incorporar → Código**.
   - Pega el siguiente código, cambiando la URL por la tuya:
     ```html
     <iframe src="https://tuusuario.github.io/ontv-player/ontv.html"
             width="640" height="360"
             frameborder="0"
             allowfullscreen allow="fullscreen"></iframe>
     ```

3. **Publicar y probar**

## Notas
- Si el botón de pantalla completa no funciona, revisa que el iframe tenga `allowfullscreen`.
- Picture-in-Picture solo funciona en navegadores compatibles (Chrome, Edge, Opera, etc.).
