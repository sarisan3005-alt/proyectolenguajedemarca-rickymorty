# Proyecto: Multiverso Rick and Morty (Entrega Final)

Este proyecto consiste en la creación de un sitio web estático completo, pasando por dos fases de desarrollo: primero la estructura semántica pura (HTML) y luego el diseño visual (CSS). Los datos han sido extraídos de la API pública de Rick and Morty y guardados localmente para su maquetación.

## Estructura del proyecto final
*   `index.html`: Portada con 3 personajes destacados.
*   `catalogo.html`: Catálogo completo con 12 personajes agrupados por especie.
*   `fichas/`: Carpeta con las páginas de detalle individuales (Rick, Morty y Summer).
*   `comparativa.html`: Tabla comparativa de 8 personajes.
*   `sobre-los-datos.html`: Explicación del origen de los datos y tabla de campos.
*   `propuesta.html`: Formulario de contacto/propuesta.
*   `datos/personajes.json`: Archivo original descargado de la API.
*   `styles.css`: Hoja de estilos con modo oscuro automático y diseño responsive.
*   `feed.xml`: Canal de sindicación RSS con los datos del catálogo.

## Tabla de campos de la API

A continuación se detalla el significado de los campos del JSON utilizados para construir la web:

| Campo (JSON) | Tipo de dato | Significado para el lector |
| :--- | :--- | :--- |
| `id` | Número | Identificador único del personaje en la base de datos. |
| `name` | Texto (String) | El nombre completo del personaje. |
| `status` | Texto (String) | Indica si el personaje está Vivo, Muerto o es Desconocido. |
| `species` | Texto (String) | La raza o especie a la que pertenece (ej. Humano, Alien). |
| `gender` | Texto (String) | El género del personaje (Masculino, Femenino, Desconocido). |
| `origin.name` | Texto (String) | El lugar de nacimiento o dimensión de origen del personaje. |
| `image` | URL (String) | Dirección web de la imagen en formato JPG del personaje. |
| `episode` | Array (Lista) | Lista con las URL de los episodios en los que aparece el personaje. |

## Características técnicas destacadas
*   **HTML Semántico:** Uso de etiquetas como `<header>`, `<nav>`, `<main>`, `<article>`, `<section>` y `<footer>`.
*   **CSS3:** Uso de variables (`:root`), Flexbox, Grid (en tablas), Media Queries (Responsive) y `@media (prefers-color-scheme: dark)` para el modo oscuro automático.
*   **Sindicación:** Enlace al archivo RSS (`feed.xml`) desde las etiquetas `<head>`.

## Enlaces de interés
* [Documentación oficial de la API](https://rickandmortyapi.com/documentation)