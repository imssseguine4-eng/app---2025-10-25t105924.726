# El Rincón de las Ofertas - Blog Estático (Edición Retro/Vintage)

Este proyecto es un blog estático en HTML y CSS creado para CatalogueThisWeek.com. Está diseñado para ser ligero, rápido, optimizado para SEO y totalmente responsivo, sin usar JavaScript ni frameworks externos. Esta versión presenta un cálido y amigable tema "Retro / Vintage".

## Resumen del Proyecto

El blog sirve como una plataforma de marketing de contenidos para proporcionar valor a los usuarios a través de consejos y estrategias amigables e informativas para ahorrar en varios supermercados de todo el mundo. Con un enfoque en un diseño nostálgico y un tono de voz cercano, su objetivo es dirigir tráfico al sitio principal `cataloguethisweek.com`. Todo el contenido está en español.

### Características

- **Puro HTML & CSS:** Sin JavaScript, asegurando el máximo rendimiento y compatibilidad.
- **Tema Retro/Vintage:** Un diseño profesional y encantador que utiliza una paleta de colores cálidos, tipografías decorativas y con serifa, y un diseño que evoca una sensación clásica y nostálgica.
- **Diseño Responsivo:** Un diseño "mobile-first" construido con CSS Grid y Flexbox, que proporciona una experiencia fluida en todos los dispositivos.
- **Optimizado para SEO:** Estructura HTML limpia y semántica con etiquetas meta únicas (título, descripción, palabras clave) para cada página.
- **UI Consistente:** Un diseño unificado, amigable y fácil de navegar en todas las páginas.

## Estructura de Archivos

El proyecto sigue una estructura de archivos simple e intuitiva:

```
/
|-- index.html                         # Página de inicio principal
|-- offers.html                        # Subpágina de ofertas por país
|-- about.html                         # Subpágina "Sobre Nosotros"
|-- contact.html                       # Subpágina de contacto
|-- styles.css                         # Hoja de estilo única para todas las páginas
|-- articulo-es-us-shoprite.html       # Ejemplo de página de artículo
|-- articulo-es-uk-asda.html           # Ejemplo de página de artículo
|-- articulo-es-ca-sobeys.html         # Ejemplo de página de artículo
|-- articulo-es-au-iga.html            # Ejemplo de página de artículo
|-- articulo-es-za-spar.html           # Ejemplo de página de artículo
|-- articulo-es-de-penny.html          # Ejemplo de página de artículo
|-- README.md                          # Este archivo de documentación
```

## Cómo Añadir un Nuevo Artículo

1. **Duplica un Archivo de Artículo Existente:** Copia y pega un archivo HTML de artículo existente (ej., `articulo-es-us-shoprite.html`).
2. **Renombra el Nuevo Archivo:** Usa un nombre amigable para la URL y descriptivo (ej., `articulo-es-fr-carrefour.html`).
3. **Actualiza el Contenido (en español):**
    - Cambia el `<title>`, `<meta name="description">`, y `<meta name="keywords">` en la sección `<head>`.
    - Actualiza el título `<h1>` en la sección `.article-header`.
    - Modifica la fecha de publicación y el enlace de la categoría en el párrafo `.article-meta`.
    - Reemplaza el cuerpo del artículo con tu nuevo texto, usando etiquetas semánticas como `<h2>`, `<h3>`, `<p>`, `<ul>`, etc.
    - Actualiza los enlaces en el widget "Artículos Relacionados" en la barra lateral (`<aside>`).
4. **Enlaza al Nuevo Artículo:** En la página de inicio (`index.html`), añade una nueva tarjeta de artículo que enlace a tu nuevo archivo.

## Personalización

### Colores y Tipografías

Los colores primarios, las tipografías y otros elementos de diseño están definidos como variables CSS en el selector `:root` al principio de `styles.css`. Puedes cambiar fácilmente la apariencia del sitio modificando estas variables.

```css
:root {
    --background-color: #fdf6e3; /* Crema */
    --text-color: #586e75;
    --heading-color: #cb4b16; /* Naranja pagado */
    --accent-color: #2aa198; /* Verde azulado pagado */
    --font-family-heading: 'Lobster', cursive;
    --font-family-body: 'Roboto Slab', serif;
    /* ... etc. */
}
```

### Contenido

Todo el contenido está codificado directamente en los archivos HTML. Para cambiar el texto de cualquier página, simplemente abre el archivo `.html` correspondiente y edítalo directamente.
