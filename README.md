# Proyecto: Multiverso Rick and Morty (Fase 1)

Este proyecto consiste en la creación de un sitio web estático utilizando únicamente HTML puro (sin CSS ni JavaScript), tal y como se especifica en la Fase 1 de la asignatura. Los datos han sido extraídos de la API pública de Rick and Morty y guardados localmente.

## Estructura del proyecto
*   `index.html`: Portada con 3 personajes destacados.
*   `catalogo.html`: Catálogo completo con 12 personajes agrupados por especie.
*   `fichas/`: Carpeta con las páginas de detalle individuales (Rick, Morty y Summer).
*   `comparativa.html`: Tabla comparativa de 8 personajes.
*   `sobre-los-datos.html`: Explicación del origen de los datos.
*   `propuesta.html`: Formulario de contacto/propuesta.
*   `datos/`: Carpeta que contiene el archivo `personajes.json` con la respuesta original de la API.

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

## Enlaces de interés
* [Documentación oficial de la API](https://rickandmortyapi.com/documentation)