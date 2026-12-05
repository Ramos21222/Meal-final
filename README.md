# Planificador de recetas y lista de compra (HTML y CSS)

Versión estática de la aplicación, pensada para publicarse en GitHub Pages. Todo el código está en `index.html` (HTML, con el JavaScript incluido en una etiqueta `<script>`) y `css/estilos.css`.

- Funciona sin servidor ni base de datos. Los datos de ejemplo se guardan en el `localStorage` del navegador.
- Para restablecer los datos de ejemplo, usa el botón de la barra superior.

## Publicar en GitHub Pages

1. Sube esta carpeta a un repositorio de GitHub.
2. Ve a **Settings → Pages**.
3. En **Build and deployment**, elige la rama y la carpeta raíz (`/ (root)`).

## Estructura

```
index.html        página completa, con el JavaScript incluido
css/estilos.css   estilos
fonts/            tipografías (Atkinson Hyperlegible Next y Young Serif, licencia OFL)
favicon.svg       icono
.nojekyll         evita que GitHub Pages procese la carpeta con Jekyll
LICENSE           licencia MIT
```

## Probar en local

Abre `index.html` en el navegador, o sirve la carpeta con cualquier servidor estático, por ejemplo `python3 -m http.server 8000`.
