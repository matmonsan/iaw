---
title: Recordatorio HTML
description: "<strong>Profesor:</strong> Matías Montávez Sánchez <br> <strong>Módulo:</strong> Implantación de Aplicaciones web"
---
[⌂ Volver al inicio](index.md) · [← Volver a la UD5](ud5.md#6-integración-con-los-lenguajes-de-marcas)

## Índice

- [1. Qué es HTML](#1-qué-es-html)
- [2. Estructura de un documento](#2-estructura-de-un-documento)
- [3. Etiquetas y atributos](#3-etiquetas-y-atributos)
- [4. Texto: títulos, párrafos y listas](#4-texto-títulos-párrafos-y-listas)
- [5. Enlaces e imágenes](#5-enlaces-e-imágenes)
- [6. Tablas](#6-tablas)
- [7. Formularios](#7-formularios)
- [8. Estructura de la página](#8-estructura-de-la-página)
- [9. Dar estilo con CSS](#9-dar-estilo-con-css)
- [10. Actividad: web de una tienda de informática](#10-actividad-web-de-una-tienda-de-informática)
- [11. Fuentes y documentación](#11-fuentes-y-documentación)

---

## 1. Qué es HTML

HTML (*HyperText Markup Language*) es el lenguaje de marcas con el que se escriben las páginas web. No es un lenguaje de programación: no hace cálculos ni toma decisiones, solo describe el contenido de la página (qué es un título, qué es un párrafo, dónde va una imagen…).

En esta unidad, PHP se encargará de generar HTML: el navegador recibe siempre HTML, aunque la página la haya construido PHP. Por eso conviene recordar lo básico.

## 2. Estructura de un documento

Todo documento HTML tiene esta estructura mínima:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Título de la pestaña</title>
</head>
<body>
    <h1>Hola mundo</h1>
    <p>Este es el contenido de la página.</p>
</body>
</html>
```

- **`<!DOCTYPE html>`:** indica que es un documento HTML5.
- **`<html lang="es">`:** contiene todo el documento; `lang` indica el idioma.
- **`<head>`:** información sobre la página que no se ve en ella: codificación, título de la pestaña, estilos…
- **`<meta charset="UTF-8">`:** permite mostrar bien las tildes y la ñ.
- **`<body>`:** el contenido que se ve en el navegador.

## 3. Etiquetas y atributos

Una etiqueta se abre con `<nombre>` y se cierra con `</nombre>`. Lo que queda entre ambas es su contenido. Algunas etiquetas no tienen contenido y no se cierran, como `<br>` (salto de línea) o `<img>`.

Los atributos dan información adicional y se escriben en la etiqueta de apertura con el formato `nombre="valor"`:

```html
<a href="contacto.html" title="Ir a contacto">Contacto</a>
```

Atributos que se pueden usar en casi cualquier etiqueta:

- **`id`:** identificador único del elemento en la página.
- **`class`:** una o varias clases, para aplicarle estilos.
- **`style`:** estilos CSS directamente en el elemento.

## 4. Texto: títulos, párrafos y listas

```html
<h1>Título principal</h1>
<h2>Subtítulo</h2>
<p>Un párrafo con <strong>texto importante</strong> y <em>texto destacado</em>.<br>
Esta frase va en otra línea.</p>

<!-- Lista sin numerar -->
<ul>
    <li>Disco SSD</li>
    <li>Memoria RAM</li>
</ul>

<!-- Lista numerada -->
<ol>
    <li>Elegir el producto</li>
    <li>Añadirlo al carrito</li>
</ol>
```

| Etiqueta | Para qué sirve |
| --- | --- |
| `<h1>` a `<h6>` | Títulos, de mayor a menor importancia |
| `<p>` | Párrafo |
| `<br>` | Salto de línea |
| `<strong>` y `<em>` | Texto importante (negrita) y destacado (cursiva) |
| `<ul>`, `<ol>` y `<li>` | Lista sin numerar, lista numerada y cada elemento |
| `<!-- … -->` | Comentario: no se muestra en la página |

## 5. Enlaces e imágenes

```html
<!-- Enlace a otra página del sitio -->
<a href="productos.html">Ver productos</a>

<!-- Enlace a otra web, en una pestaña nueva -->
<a href="https://www.php.net" target="_blank">Manual de PHP</a>

<!-- Imagen -->
<img src="img/logo.png" alt="Logotipo de la tienda" width="200">
```

- **`href`:** dirección a la que lleva el enlace.
- **`src`:** ruta de la imagen.
- **`alt`:** texto alternativo, que se muestra si la imagen no carga y que leen los lectores de pantalla.

Las rutas pueden ser relativas a la página actual (`img/logo.png`) o absolutas (`https://…`).

## 6. Tablas

```html
<table border="1">
    <tr>
        <th>Producto</th>
        <th>Precio</th>
    </tr>
    <tr>
        <td>Disco SSD 1 TB</td>
        <td>79,90 €</td>
    </tr>
    <tr>
        <td>Memoria RAM 16 GB</td>
        <td>45,50 €</td>
    </tr>
</table>
```

| Etiqueta | Para qué sirve |
| --- | --- |
| `<table>` | La tabla completa |
| `<tr>` | Una fila |
| `<th>` | Celda de cabecera (en negrita y centrada) |
| `<td>` | Celda normal |

En PHP crearemos tablas como esta con bucles, escribiendo una fila `<tr>` en cada vuelta.

## 7. Formularios

Los formularios son la forma de enviar datos al servidor, y los usaremos mucho con PHP:

```html
<form action="registro.php" method="post">
    <label for="nombre">Nombre:</label>
    <input type="text" id="nombre" name="nombre" required>

    <label for="email">Correo:</label>
    <input type="email" id="email" name="email">

    <label for="clave">Contraseña:</label>
    <input type="password" id="clave" name="clave">

    <label for="edad">Edad:</label>
    <input type="number" id="edad" name="edad" min="0" max="120">

    <label for="ciclo">Ciclo:</label>
    <select id="ciclo" name="ciclo">
        <option value="asir">ASIR</option>
        <option value="daw">DAW</option>
    </select>

    <input type="radio" name="turno" value="manana" checked> Mañana
    <input type="radio" name="turno" value="tarde"> Tarde

    <input type="checkbox" name="acepto"> Acepto las condiciones

    <label for="comentario">Comentario:</label>
    <textarea id="comentario" name="comentario" rows="4"></textarea>

    <button type="submit">Enviar</button>
</form>
```

- **`action`:** archivo que recibirá los datos (si se deja vacío, la misma página).
- **`method`:** cómo se envían: `get` (en la URL) o `post` (dentro de la petición).
- **`name`:** nombre con el que llegará cada dato a PHP. Sin `name`, el campo no se envía.
- **`label` con `for`:** texto del campo; al pulsarlo se activa el campo con ese `id`.
- **`required`, `min`, `max`:** comprobaciones que hace el navegador antes de enviar.

| Tipo de campo | Uso |
| --- | --- |
| `<input type="text">` | Texto corto |
| `<input type="email">` | Correo electrónico |
| `<input type="password">` | Contraseña (no se ve lo que se escribe) |
| `<input type="number">` | Número |
| `<input type="date">` | Fecha |
| `<input type="radio">` | Elegir una opción entre varias (mismo `name`) |
| `<input type="checkbox">` | Casilla que se marca o desmarca |
| `<input type="file">` | Subir un fichero |
| `<input type="hidden">` | Dato oculto que se envía con el formulario |
| `<select>` y `<option>` | Lista desplegable |
| `<textarea>` | Texto largo |
| `<button type="submit">` | Botón de enviar |

## 8. Estructura de la página

HTML5 tiene etiquetas para organizar las partes de la página. No cambian su aspecto, pero hacen el código más claro:

```html
<body>
    <header>
        <h1>Componentes PC</h1>
        <nav>
            <a href="index.php">Inicio</a> |
            <a href="carrito.php">Carrito</a>
        </nav>
    </header>

    <main>
        <section>
            <h2>Productos destacados</h2>
            <div class="producto">…</div>
        </section>
    </main>

    <footer>
        <p>Componentes PC - 2026</p>
    </footer>
</body>
```

| Etiqueta | Para qué sirve |
| --- | --- |
| `<header>` | Cabecera de la página |
| `<nav>` | Menú de navegación |
| `<main>` | Contenido principal |
| `<section>` | Sección de contenido |
| `<footer>` | Pie de página |
| `<div>` | Contenedor genérico, normalmente para darle estilo con una clase |
| `<span>` | Contenedor genérico dentro de una línea de texto |

## 9. Dar estilo con CSS

El aspecto de la página (colores, tipos de letra, márgenes…) se define con CSS. Lo más ordenado es escribirlo en un archivo aparte, por ejemplo `estilos.css`, y enlazarlo en el `<head>`:

```html
<head>
    <meta charset="UTF-8">
    <title>Mi tienda</title>
    <link rel="stylesheet" href="estilos.css">
</head>
```

`estilos.css`:

```css
body {
    font-family: Arial, sans-serif;
    margin: 20px;
}

h1 {
    color: #1d5fa8;
}

table {
    border-collapse: collapse;
}

td, th {
    border: 1px solid #ccc;
    padding: 5px 10px;
}

.error {
    color: red;
}
```

Cada regla tiene un selector (a qué elementos se aplica: `h1`, `table`, `.error` para la clase `error`) y unas propiedades entre llaves. Para aplicar la clase en el HTML: `<p class="error">El nombre es obligatorio.</p>`.

## 10. Actividad: web de una tienda de informática

Duración aproximada: una hora.

Crea una pequeña web de tres páginas para la tienda Componentes PC. Trabaja en la carpeta `/var/www/php/html` de la máquina virtual (con VS Code o con `nano`) con estos archivos:

```text
/var/www/php/html/
├── index.html       página de inicio
├── productos.html   tabla de productos
├── contacto.html    formulario de contacto
├── estilos.css      estilos comunes
└── img/
    └── placa.jpg    una imagen de un componente
```

La web se verá en `http://localhost:8082/html/`.

1. **Las tres páginas** tienen la estructura completa de un documento, enlazan la hoja `estilos.css` y comparten la misma cabecera: un `<h1>` con el nombre de la página y un menú (`<nav>`) con enlaces a Inicio, Productos y Contacto. Todas terminan con un pie (`<footer>`) con el año.
2. **`index.html`:** título Componentes PC, un párrafo de presentación de la tienda y una imagen de un componente con su texto alternativo.
3. **`productos.html`:** una tabla con tres productos y dos columnas, Producto y Precio, con la primera fila de cabecera.
4. **`contacto.html`:** un formulario que envíe los datos por POST a `contacto.php`, con nombre (obligatorio), correo, una lista desplegable con el motivo (Información, Pedido u Otro), un mensaje y el botón Enviar. Cada campo debe tener su `name`.
5. **`estilos.css`:** tipo de letra para la página, color para los títulos y los enlaces del menú y bordes para la tabla.

El resultado debería parecerse a este (los textos, la imagen y los colores pueden variar):

![Página de inicio: título Componentes PC, menú Inicio, Productos y Contacto, párrafo de presentación y foto de una placa base](assets/img/html/actividad-index.png)

*Figura 1: `index.html`. Imagen de la placa base: Wikimedia Commons.*

![Página de productos: título Productos, menú y tabla con tres productos y sus precios, con la cabecera en gris](assets/img/html/actividad-productos.png)

*Figura 2: `productos.html`.*

![Página de contacto: título Contacto, menú y formulario con nombre, correo, motivo, mensaje y botón Enviar](assets/img/html/actividad-contacto.png)

*Figura 3: `contacto.html`.*

Comprueba que puedes pasar de una página a otra con el menú y que el formulario no se envía con el nombre vacío. Al enviarlo relleno saldrá un error 404, porque `contacto.php` aún no existe: lo programarás en la UD5.

Entrega una captura de cada página en el navegador y el código de los cuatro archivos como texto.

## 11. Fuentes y documentación

- [MDN Web Docs: HTML](https://developer.mozilla.org/es/docs/Web/HTML)
- [MDN Web Docs: formularios HTML](https://developer.mozilla.org/es/docs/Learn/Forms)
- [MDN Web Docs: CSS](https://developer.mozilla.org/es/docs/Web/CSS)
- [W3Schools: HTML Tutorial](https://www.w3schools.com/html/)
- [Validador de HTML del W3C](https://validator.w3.org/)

[← Volver a la UD5](ud5.md#6-integración-con-los-lenguajes-de-marcas)
