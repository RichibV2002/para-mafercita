# Para Mafercita

Web para Mafercita con seis fotos, carta, música y contador desde 26/11/2024.

Editar textos en index.html, diseño en styles.css y comportamiento en script.js. Los archivos de las fotos están junto a index.html.

## Música de fondo

La página busca primero un archivo llamado **`musica.mp3`** en la **carpeta raíz** (junto a `index.html`). Mientras no exista `musica.mp3`, se usa `melodia.wav` como respaldo automático.

1. Renombra tu archivo de audio a `musica.mp3`.
2. Súbelo en GitHub en la raíz del repositorio (**Add file → Upload files → Commit changes**).
3. Render actualizará el sitio automáticamente en 1–2 minutos (`autoDeployTrigger: commit`).
4. Si más adelante reemplazas `musica.mp3` por otro archivo, cambia `musica.mp3?v=2` a `?v=3` en `index.html` para evitar caché del navegador.

Render: Static Site, build command echo "Sitio listo", publish directory .
