---
title: Simulacro de examen UD3. Gestores de Contenidos CMS (WordPress)
description: "<strong>Profesor:</strong> Matías Montávez Sánchez <br> <strong>Módulo:</strong> Implantación de Aplicaciones web"
---

[⌂ Volver al inicio](index.md)

## Instrucciones

- Duración: 2 horas. Primero, 10 preguntas cortas en papel (10 minutos); después, la parte práctica (1 hora y 40 minutos aproximadamente).
- La parte práctica se hace en tu máquina virtual, sobre el WordPress vacío que ya tienes instalado, accediendo desde el navegador de Windows. Puedes consultar los apuntes de la unidad.
- Al terminar, sube a la tarea de Moodle un documento PDF con capturas que demuestren cada requisito, ordenadas y con un título que indique a qué requisito corresponde cada una. No apagues la máquina virtual hasta que el profesor lo indique.

---

## Ejercicio. Clínica Dental Sonrisa

La Clínica Dental Sonrisa quiere una web sencilla para presentar sus tratamientos, publicar noticias y consejos, y que los pacientes puedan pedir cita. Móntala para que quede como en las imágenes. No hace falta que sea idéntica (textos, colores y orden del menú pueden variar), pero debe tener los mismos elementos.

![Portada de la Clínica Dental Sonrisa: cabecera con el nombre del sitio y el menú; título «Cuidamos de tu sonrisa», un texto, el botón «Ver tratamientos» y dos columnas con Ortodoncia e Implantes](./assets/img/examen-ud3/01-portada.png)

![El menú con el submenú de Tratamientos desplegado, que contiene Implantes y Ortodoncia](./assets/img/examen-ud3/02-submenu-tratamientos.png)

![Página Pide cita con un formulario de nombre, apellidos, correo electrónico y mensaje, y un botón Enviar](./assets/img/examen-ud3/03-pide-cita.png)

![Página de noticias con las últimas publicaciones del blog](./assets/img/examen-ud3/04-noticias.png)

### Requisitos

#### Contenido

1. El sitio se llama *Clínica Dental Sonrisa* y su lema es *Tu clínica dental de confianza*.
2. El sitio tiene las páginas *Inicio*, *Tratamientos*, *Ortodoncia*, *Implantes*, *Pide cita* y *Noticias*. *Ortodoncia* e *Implantes* dependen de *Tratamientos*.
3. La página *Inicio* presenta la clínica con un título, un texto, un botón que lleva a *Tratamientos* y los dos tratamientos uno al lado del otro.
4. Al entrar en la web se muestra la página *Inicio*, y las publicaciones del blog aparecen en la página *Noticias*.
5. El blog tiene tres publicaciones clasificadas en dos temas: *Noticias* y *Consejos*. Al menos una se muestra con una imagen que la represente (puedes usar cualquier imagen, incluso una captura de pantalla).

#### Diseño

6. El sitio usa un tema hijo de Twenty Twenty-Five llamado *Sonrisa Hijo*, creado sin escribir código.
7. El aspecto del sitio es distinto del que trae el tema por defecto (colores y tipografía), y esos cambios forman parte de los archivos del tema hijo, no solo de la base de datos. Si al hacerlo la tipografía se ve distinta de la elegida, no se penaliza.
8. La cabecera muestra el nombre del sitio y un menú en el que *Ortodoncia* e *Implantes* aparecen dentro de *Tratamientos*.

#### Plugins

9. Los pacientes pueden enviar una solicitud de cita desde la página *Pide cita*, indicando al menos su nombre, su correo electrónico y un mensaje.
10. En el sitio no queda instalado ningún plugin que no se use.

Se valorará que la web se vea como en las imágenes, la organización del contenido, el uso de un tema hijo con los estilos guardados en él y que el formulario funcione.
