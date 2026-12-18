---
title: UD 5. Programación web (PHP)
description: "<strong>Profesor:</strong> Matías Montávez Sánchez <br> <strong>Módulo:</strong> Implantación de Aplicaciones web"
---
[⌂ Volver al inicio](index.md)

## Índice

- [1. Introducción](#1-introducción)
- [2. Objetivos de la unidad](#2-objetivos-de-la-unidad)
- [3. Lenguajes de guiones de servidor](#3-lenguajes-de-guiones-de-servidor)
- [4. Preparar el entorno de trabajo](#4-preparar-el-entorno-de-trabajo)
- [5. Herramientas de edición de código](#5-herramientas-de-edición-de-código)
- [6. Integración con los lenguajes de marcas](#6-integración-con-los-lenguajes-de-marcas)
- [7. Sintaxis y elementos del lenguaje](#7-sintaxis-y-elementos-del-lenguaje)
  - [Práctica 1: primeros scripts](#práctica-1-primeros-scripts)
- [8. Estructuras de control](#8-estructuras-de-control)
- [9. Arrays](#9-arrays)
  - [Práctica 2: estructuras de control, bucles y arrays](#práctica-2-estructuras-de-control-bucles-y-arrays)
- [10. Funciones integradas y de usuario](#10-funciones-integradas-y-de-usuario)
  - [Práctica 3: funciones](#práctica-3-funciones)
- [11. Gestión de errores](#11-gestión-de-errores)
- [12. Mecanismos de introducción de información: formularios](#12-mecanismos-de-introducción-de-información-formularios)
  - [Práctica 4: formularios y subida de ficheros](#práctica-4-formularios-y-subida-de-ficheros)
- [13. Acceso a bases de datos](#13-acceso-a-bases-de-datos)
  - [Práctica 5: gestión de productos](#práctica-5-gestión-de-productos)
- [14. Sesiones](#14-sesiones)
- [15. Autenticación de usuarios](#15-autenticación-de-usuarios)
- [16. Control de accesos](#16-control-de-accesos)
  - [Práctica 6: usuarios y panel de administración](#práctica-6-usuarios-y-panel-de-administración)
- [17. Resumen de seguridad](#17-resumen-de-seguridad)
- [18. Proyecto final: tienda de componentes informáticos](#18-proyecto-final-tienda-de-componentes-informáticos)
- [19. Fuentes y documentación](#19-fuentes-y-documentación)

---

## 1. Introducción

<img src="https://commons.wikimedia.org/wiki/Special:FilePath/PHP-logo.svg?width=160" alt="Logotipo de PHP" width="160">

*Logotipo de PHP. Fuente: Wikimedia Commons.*

En las unidades anteriores implantamos aplicaciones web ya hechas: Moodle y WordPress. Las instalamos, las configuramos y las mantuvimos, pero no escribimos su código. Las dos tienen algo en común: están escritas en PHP. En esta unidad cambiamos de papel y pasamos a programar nuestras propias aplicaciones web con ese mismo lenguaje.

PHP es un lenguaje de programación de uso general, especialmente pensado para el desarrollo web. Se ejecuta en el servidor: el navegador nunca ve el código PHP, solo el HTML que ese código genera. Gracias a ello, una misma página puede mostrar contenido distinto a cada usuario, guardar datos en una base de datos, recibir formularios o recordar quién ha iniciado sesión.

A lo largo de la unidad aprenderemos el lenguaje desde cero y lo usaremos para resolver los problemas típicos de cualquier aplicación web:

```mermaid
flowchart LR
    A[Sintaxis y<br/>elementos del lenguaje] --> B[Estructuras de control<br/>y funciones]
    B --> C[Formularios:<br/>recibir datos]
    C --> D[Base de datos:<br/>guardar datos]
    D --> E[Sesiones:<br/>recordar al usuario]
    E --> F[Autenticación y<br/>control de accesos]
    F --> G[Proyecto:<br/>tienda online]
```

Todo el trabajo se hará sobre la misma máquina virtual con Ubuntu Server 24.04 y la pila LAMP que usamos en las unidades 2 y 3, editando el código desde Windows con Visual Studio Code.

## 2. Objetivos de la unidad

- Clasificar los lenguajes de guiones de servidor y situar PHP entre ellos.
- Preparar un entorno de desarrollo PHP sobre Apache y configurar las herramientas de edición de código.
- Integrar código PHP en documentos HTML.
- Utilizar correctamente la sintaxis y los elementos del lenguaje: variables, tipos, constantes, operadores y comentarios.
- Emplear estructuras de control, arrays y funciones, tanto integradas como definidas por el usuario.
- Detectar y gestionar errores, distinguiendo la configuración de desarrollo de la de producción.
- Recoger y validar información introducida por el usuario mediante formularios, incluida la subida de ficheros.
- Consultar y modificar una base de datos MySQL con sentencias preparadas.
- Mantener el estado entre peticiones mediante cookies y sesiones.
- Implementar la autenticación de usuarios con contraseñas cifradas y el control de accesos basado en roles.
- Aplicar las medidas básicas de seguridad frente a XSS e inyección SQL.

## 3. Lenguajes de guiones de servidor

### 3.1 Páginas estáticas y páginas dinámicas

Una página estática es un archivo HTML que el servidor entrega tal cual: todos los usuarios ven lo mismo hasta que alguien edita el archivo. Una página dinámica se genera en el momento de la petición: el servidor ejecuta un programa que construye el HTML a partir de datos (una base de datos, un formulario, la hora, el usuario conectado…).

Ese programa se escribe en un lenguaje de guiones (*scripting*): un lenguaje normalmente interpretado, de tipado flexible y pensado para escribir rápidamente pequeños programas (guiones o *scripts*) que se ejecutan cada vez que se piden.

```mermaid
sequenceDiagram
    participant N as Navegador
    participant A as Apache
    participant P as Intérprete PHP
    participant B as MySQL
    N->>A: GET /productos.php
    A->>P: ejecuta productos.php
    P->>B: SELECT * FROM productos
    B-->>P: filas
    P-->>A: HTML generado
    A-->>N: 200 OK + HTML
    Note over N: El navegador solo recibe HTML,<br/>nunca el código PHP
```

### 3.2 Lenguajes de cliente y lenguajes de servidor

| | Lenguajes de cliente | Lenguajes de servidor |
| --- | --- | --- |
| Dónde se ejecutan | En el navegador del usuario | En el servidor web |
| Ejemplos | JavaScript (y TypeScript o WebAssembly compilados) | PHP, Python, JavaScript con Node.js, Java, C#, Ruby |
| Quién ve el código | El usuario puede verlo y modificarlo | El usuario no lo ve, solo recibe el resultado |
| Acceso a datos | Solo a lo que el servidor le envía | Base de datos, ficheros, otros servicios |
| Uso típico | Interactividad, validación rápida, animaciones | Lógica de negocio, seguridad, persistencia |
| Fiabilidad | No es de fiar: el usuario lo controla | Es la única capa en la que se puede confiar |

Esa última fila es la idea más importante de la unidad: todo lo que llega del cliente puede estar manipulado. La validación en JavaScript mejora la experiencia de usuario, pero la validación de verdad se hace siempre en el servidor.

### 3.3 Clasificación de los lenguajes de servidor

Los lenguajes de servidor se pueden clasificar según varios criterios:

- **Según cómo se ejecutan:** interpretados (PHP, Python, Ruby, Perl), que leen el código fuente en cada ejecución, aunque usen cachés de código intermedio como OPcache; y compilados a código intermedio que ejecuta una máquina virtual (Java en la JVM, C# en .NET).
- **Según cómo se relacionan con el HTML:** embebidos en el HTML, donde el código se mezcla con las etiquetas (PHP, JSP, ASP clásico, ERB de Ruby); y separados, donde el código genera el HTML a partir de plantillas independientes (Python con Django o Flask, Node.js con Express). Hoy, incluso en PHP, los frameworks tienden a separar el código de las plantillas.
- **Según cómo se integran con el servidor web:** CGI, el método original, en el que el servidor lanza un proceso nuevo por cada petición; módulo del servidor (como `mod_php` en Apache), en el que el intérprete vive dentro del propio servidor; FastCGI o gestor de procesos (como PHP-FPM), en el que un conjunto de procesos del intérprete atiende las peticiones que le pasa el servidor; y servidor de aplicaciones propio, en el que el lenguaje incluye su servidor (Node.js, Tomcat para Java, Gunicorn para Python) y suele ponerse detrás de un *proxy* inverso como Apache o Nginx.
- **Según su licencia:** libres (PHP, Python, Ruby, Node.js, Java OpenJDK) o propietarios (ASP.NET en sus orígenes, ColdFusion).

| Lenguaje | Tipo | Integración habitual | Frameworks y aplicaciones conocidas |
| --- | --- | --- | --- |
| PHP | Interpretado, embebido | `mod_php` o PHP-FPM | Laravel, Symfony; WordPress, Moodle, Drupal, PrestaShop |
| Python | Interpretado | WSGI/ASGI (Gunicorn, uWSGI) | Django, Flask, FastAPI |
| JavaScript (Node.js) | Interpretado (compilación JIT) | Servidor propio detrás de un *proxy* | Express, NestJS, Next.js |
| Java | Compilado a *bytecode* | Servidor de aplicaciones (Tomcat, WildFly) | Spring, Jakarta EE (JSP, servlets) |
| C# | Compilado a código intermedio | Kestrel, IIS | ASP.NET Core |
| Ruby | Interpretado | Servidor propio (Puma) | Ruby on Rails |
| Perl | Interpretado | CGI, `mod_perl` | Fue el lenguaje dominante en los primeros años de la web |

### 3.4 ¿Qué es PHP?

PHP (acrónimo recursivo de *PHP: Hypertext Preprocessor*) nació en 1994, cuando Rasmus Lerdorf escribió unos guiones para su página personal (*Personal Home Page Tools*). Hoy es un lenguaje maduro, libre y mantenido por una gran comunidad. Según W3Techs, se usa en el servidor de más del 70 % de los sitios web cuyo lenguaje se conoce.

```mermaid
timeline
    title Evolución de PHP
    1995 : PHP/FI : guiones para páginas personales
    1998 : PHP 3 : primer lenguaje completo
    2000 : PHP 4 : motor Zend
    2004 : PHP 5 : orientación a objetos y PDO
    2015 : PHP 7 : el doble de rápido, tipos escalares
    2020 : PHP 8 : compilador JIT, match, argumentos con nombre
    2024 : PHP 8.4 : propiedades con hooks
```

El código PHP puede ejecutarse de dos formas:

- **Desde un servidor web**, que es su uso principal: Apache recibe la petición, el intérprete ejecuta el script y la salida se envía al navegador.
- **Desde la línea de comandos (CLI)**, con el comando `php`: útil para tareas programadas, scripts de mantenimiento o para probar código rápidamente.

**¿Quién usa PHP?** Las aplicaciones que ya conoces (WordPress, Moodle), además de Drupal, Joomla, PrestaShop, Magento, MediaWiki (Wikipedia) o phpMyAdmin. Facebook nació en PHP y hoy usa Hack, un lenguaje derivado de PHP que se ejecuta en la máquina virtual HHVM.

**Frameworks.** Un framework es una estructura de software que sirve de base para organizar y desarrollar aplicaciones: aporta bibliotecas para las tareas comunes (rutas, acceso a datos, plantillas, seguridad) y obliga a seguir una arquitectura, normalmente MVC (modelo, vista, controlador). Los más usados en PHP son Laravel, Symfony, CodeIgniter, Yii, Slim y CakePHP. En esta unidad no usaremos ninguno: aprenderemos primero el lenguaje, que es lo que todos ellos tienen debajo.

## 4. Preparar el entorno de trabajo

Usaremos la máquina virtual de la UD3, que ya tiene Apache, PHP 8.3 y MySQL 8 funcionando. Crearemos un sitio nuevo, independiente de WordPress y Moodle, que escuchará en el puerto `8082` y servirá los archivos de `/var/www/php`.

| Puerto del host | Sitio |
| --- | --- |
| `8080` y `8443` | WordPress (UD3) |
| `8081` | Sitio de pruebas de WordPress (UD3) |
| `8082` | Prácticas de PHP (esta unidad) |

> Si trabajas con una máquina virtual nueva, instala primero la pila LAMP siguiendo el apartado [7.1 de la UD2](ud2.md#71-comprobar-actualizar-e-instalar-los-servicios-necesarios) y configura la red NAT y el acceso por SSH como en los apartados [4.1](ud3.md#41-la-red-nat-y-el-reenvío-de-puertos) y [4.3](ud3.md#43-conectarse-por-ssh-desde-windows) de la UD3.

### 4.1 Reenviar el puerto 8082 y conectarse con PuTTY

#### Añadir la regla en VirtualBox

**1. Abrir la configuración de red.** Con la VM apagada, selecciónala en VirtualBox y abre Configuración > Red > Adaptador 1. Comprueba que está habilitado y conectado a NAT.

**2. Abrir el reenvío de puertos.** Despliega Avanzadas y pulsa el botón Reenvío de puertos. Aparecerán las reglas que creaste en la UD3.

**3. Añadir la regla.** Pulsa el botón + de la derecha y rellena la nueva fila haciendo doble clic en cada celda:

| Nombre | Protocolo | IP anfitrión | Puerto anfitrión | IP invitado | Puerto invitado |
| --- | --- | --- | --- | --- | --- |
| `php` | TCP | `127.0.0.1` | `8082` | *(vacío)* | `8082` |

**4. Guardar.** Pulsa Aceptar en la ventana de reglas y otra vez Aceptar en la configuración de la VM.

La ventana de reglas debe quedar así:

![Ventana Reglas de reenvío de puertos de VirtualBox con las reglas ssh, http, https, pruebas y la nueva regla php del puerto 8082](assets/img/ud5/virtualbox-reenvio-puertos.svg)

*Figura: reglas de reenvío de puertos del adaptador NAT. Las cuatro primeras se crearon en la UD3; la regla `php` es la nueva.*

> También puedes añadir la regla desde PowerShell, con la VM apagada (cambia `UbuntuWP` por el nombre de tu VM): `& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" modifyvm "UbuntuWP" --natpf1 "php,tcp,127.0.0.1,8082,,8082"`.

#### Conectarse a la VM con PuTTY

Para trabajar en la terminal de la VM usaremos PuTTY, un cliente SSH gratuito para Windows. Es más cómodo que la consola de VirtualBox porque permite copiar y pegar comandos.

**1. Instalar PuTTY.** Descarga el instalador de 64 bits (`putty-64bit-…-installer.msi`) desde la [página oficial de descargas](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) e instálalo con las opciones por defecto. Descárgalo solo de esa página: circulan copias modificadas con software malicioso en otros sitios.

**2. Configurar la conexión.** Arranca la VM y abre PuTTY. En la categoría Session:

- **Host Name (or IP address):** `localhost`.
- **Port:** `2222`, el puerto del host que VirtualBox reenvía al 22 de la VM (regla `ssh`).
- **Connection type:** SSH.

**3. Guardar la sesión.** Escribe `ubuntu-iaw` en Saved Sessions y pulsa Save. La próxima vez bastará con hacer doble clic sobre ese nombre en la lista.

![Ventana PuTTY Configuration con Host Name localhost, Port 2222, tipo de conexión SSH y la sesión guardada ubuntu-iaw](assets/img/ud5/putty-configuracion.svg)

*Figura: configuración de PuTTY para conectarse a la VM a través del puerto reenviado.*

**4. Conectar.** Pulsa Open. La primera vez aparece una alerta de seguridad (PuTTY Security Alert) con la huella de la clave del servidor: pulsa Accept para guardarla. Si más adelante vuelve a aparecer sin que hayas reinstalado la VM, desconfía.

**5. Iniciar sesión.** Escribe tu usuario de Ubuntu en `login as:` y después tu contraseña. Mientras escribes la contraseña no aparece nada en pantalla, ni siquiera asteriscos: es normal.

Algunos trucos de PuTTY:

- **Copiar:** basta con seleccionar el texto con el ratón.
- **Pegar:** clic derecho dentro de la ventana.
- **Evitar desconexiones por inactividad:** en Connection, pon `30` en Seconds between keepalives y vuelve a guardar la sesión.
- **Copiar archivos entre Windows y la VM:** usa WinSCP (protocolo SFTP, servidor `localhost`, puerto `2222`) o el comando `pscp` que se instala con PuTTY, por ejemplo `pscp -P 2222 archivo.php usuario@localhost:/var/www/php/`.

Ya dentro de la VM, si usas el cortafuegos, abre el nuevo puerto:

```bash
sudo ufw allow 8082/tcp
```

### 4.2 Comprobar PHP y sus extensiones

```bash
php -v
php -m | grep -E -i 'pdo_mysql|mysqli|mbstring|fileinfo|json|session|intl'
```

Necesitamos `pdo_mysql` y `mysqli` para la base de datos, `mbstring` para cadenas con tildes y eñes, `fileinfo` para comprobar el tipo de los ficheros subidos e `intl` para fechas y formatos en español. Si falta alguna, instálala y reinicia Apache:

```bash
sudo apt install -y php-mysql php-mbstring php-intl
sudo systemctl restart apache2
```

### 4.3 Crear el sitio en Apache

**1. Crear la carpeta del sitio** y dar permisos a tu usuario para que pueda editar los archivos sin `sudo` (cambia `usuario` por tu usuario de Ubuntu):

```bash
sudo mkdir -p /var/www/php
sudo chown -R usuario:www-data /var/www/php
sudo chmod -R 2775 /var/www/php
```

El propietario eres tú, el grupo es el de Apache (`www-data`) y el bit `2` (*setgid*) hace que los archivos nuevos hereden el grupo. Apache puede leerlos y tú puedes editarlos desde VS Code.

**2. Hacer que Apache escuche en el 8082.** Añade la línea a `/etc/apache2/ports.conf`:

```bash
echo "Listen 8082" | sudo tee -a /etc/apache2/ports.conf
```

**3. Crear el host virtual** `/etc/apache2/sites-available/php.conf`:

```bash
sudo nano /etc/apache2/sites-available/php.conf
```

```apache
<VirtualHost *:8082>
    ServerName localhost
    DocumentRoot /var/www/php

    <Directory /var/www/php>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    # Configuración de DESARROLLO: mostrar todos los errores en pantalla.
    # Solo afecta a este sitio, no a WordPress ni a Moodle.
    php_flag display_errors On
    php_flag display_startup_errors On
    php_value error_reporting -1

    ErrorLog ${APACHE_LOG_DIR}/php-error.log
    CustomLog ${APACHE_LOG_DIR}/php-access.log combined
</VirtualHost>
```

Las directivas `php_flag` y `php_value` cambian la configuración de PHP solo para este host virtual. Así podemos ver los errores mientras aprendemos sin que WordPress o Moodle los muestren a sus visitantes. El valor `-1` de `error_reporting` activa todos los niveles de error.

**4. Activar el sitio y comprobar la configuración:**

```bash
sudo a2ensite php
sudo apache2ctl configtest
sudo systemctl reload apache2
```

**5. Primer script.** Crea el archivo `/var/www/php/index.php` con nano (sin `sudo`: la carpeta es tuya desde el punto 1):

```bash
nano /var/www/php/index.php
```

Escribe este contenido, guarda con `Ctrl+O` e `Intro` y sal con `Ctrl+X`:

```php
<?php
phpinfo();
```

Comprueba que el archivo se ha creado y que no tiene errores de sintaxis:

```bash
ls -l /var/www/php/
php -l /var/www/php/index.php
```

La última orden debe responder `No syntax errors detected in /var/www/php/index.php`.

Abre `http://localhost:8082` en el navegador de Windows. Debe aparecer una página con toda la configuración de PHP: versión, extensiones cargadas, valores de `php.ini`… Busca en ella `display_errors`: la columna Local value debe mostrar `On` (el valor de nuestro sitio) y Master value, el valor global.

> `phpinfo()` revela mucha información sobre el servidor. Es útil en desarrollo, pero nunca debe quedar accesible en un servidor de producción. Bórralo o renómbralo cuando termines de consultarlo.

### 4.4 Ejecutar PHP desde la línea de comandos

Para probar fragmentos de código no hace falta pasar por el navegador:

```bash
php -r 'echo 2 ** 10, PHP_EOL;'      # ejecuta una línea de código
php prueba.php                        # ejecuta un archivo
php -l prueba.php                     # comprueba la sintaxis sin ejecutarlo
php -a                                # consola interactiva
```

PHP también trae un pequeño servidor web para desarrollo. Desde la carpeta de un proyecto, `php -S 0.0.0.0:8082` lo sirve en ese puerto sin necesidad de Apache (detén antes Apache en ese puerto o usa otro). Solo sirve para desarrollar: no está pensado para producción.

## 5. Herramientas de edición de código

Para programar en PHP basta un editor de texto, pero un buen entorno ahorra mucho tiempo: colorea la sintaxis, autocompleta funciones, avisa de errores antes de ejecutar y permite depurar.

| Herramienta | Tipo | Comentario |
| --- | --- | --- |
| Visual Studio Code | Editor con extensiones | Gratuito y el más extendido. Es el que usaremos. |
| PhpStorm | IDE completo | Muy potente para proyectos grandes; de pago, con licencia gratuita para estudiantes. |
| NetBeans y Eclipse PDT | IDE | Gratuitos, con soporte de PHP. |
| Sublime Text, Zed | Editores ligeros | Rápidos, con complementos para PHP. |
| nano y vim | Editores de terminal | Útiles para cambios rápidos en el servidor. |

### 5.1 Visual Studio Code con Remote - SSH

La extensión Remote - SSH permite abrir en VS Code, desde Windows, una carpeta que está dentro de la VM. Editamos con todas las comodidades del editor y los archivos se guardan directamente en el servidor, sin copiarlos.

**1. Instalar las extensiones** desde la vista de extensiones (`Ctrl+Mayús+X`):

- **Remote - SSH** (Microsoft): editar archivos en máquinas remotas.
- **PHP Intelephense:** autocompletado, documentación de funciones al pasar el ratón y detección de errores.
- **PHP Debug** (Xdebug), opcional: depuración paso a paso.

**2. Configurar la conexión.** Abre la paleta de comandos con `Ctrl+Mayús+P` (o con el menú Ver > Paleta de comandos), escribe Remote-SSH: Open SSH Configuration File y elige el archivo de tu usuario (`C:\Users\tu_usuario\.ssh\config`). Añade:

```text
Host ubuntu-iaw
    HostName localhost
    Port 2222
    User usuario
```

**3. Conectar.** Abre otra vez la paleta de comandos (`Ctrl+Mayús+P`), escribe Remote-SSH: Connect to Host… y elige `ubuntu-iaw`. También puedes pulsar el botón azul `><` de la esquina inferior izquierda de VS Code y elegir Connect to Host…. Si te pregunta el sistema operativo del servidor, elige Linux. Escribe tu contraseña de Ubuntu. La primera vez, VS Code instala un pequeño servidor en la VM (tarda un minuto).

**4. Abrir la carpeta del sitio.** Archivo > Abrir carpeta > `/var/www/php`. En la esquina inferior izquierda aparece `SSH: ubuntu-iaw`: todo lo que hagas en esa ventana ocurre dentro de la VM, incluida la terminal integrada (`Ctrl+ñ`).

**5. Instalar Intelephense también en el remoto.** Las extensiones de lenguaje se ejecutan donde está el código: en la vista de extensiones, pulsa Install in SSH: ubuntu-iaw en PHP Intelephense.

> Para no escribir la contraseña en cada conexión, genera un par de claves en Windows con `ssh-keygen -t ed25519` y copia la clave pública a la VM con `type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh -p 2222 usuario@localhost "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"`.

**6. Probar con un «Hola mundo».** En el explorador de archivos de VS Code (panel izquierdo), pulsa el icono Nuevo archivo junto a la carpeta `PHP [SSH: UBUNTU-IAW]`, llámalo `hola.php` y escribe:

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Hola mundo</title>
</head>
<body>
    <h1><?= "¡Hola mundo desde PHP!" ?></h1>
    <p>Hoy es <?= date('d/m/Y') ?> y son las <?= date('H:i:s') ?>.</p>
    <p>Versión de PHP: <?= PHP_VERSION ?></p>
</body>
</html>
```

Guarda con `Ctrl+S` y abre `http://localhost:8082/hola.php` en el navegador de Windows. Si ves el saludo, la fecha, la hora y la versión de PHP, todo funciona: el archivo se ha guardado en la VM desde VS Code y Apache lo ha ejecutado. Recarga la página con `F5`: la hora cambia, porque el servidor genera la página en cada petición.

Comprueba también que el archivo está en la VM desde la terminal integrada de VS Code (`Ctrl+ñ`):

```bash
ls -l /var/www/php/hola.php
```

> Si al guardar aparece un error de permisos (`EACCES: permission denied`), la carpeta no pertenece a tu usuario: repite el punto 1 del apartado 4.3. Si el navegador descarga el archivo o muestra el código en lugar de ejecutarlo, PHP no está activo en Apache: comprueba `php -v` y `sudo a2enmod php8.3` y reinicia Apache.

### 5.2 Ayudas para encontrar errores

- **Linter de PHP:** `php -l archivo.php` comprueba la sintaxis. Intelephense hace lo mismo mientras escribes y subraya en rojo los errores.
- **Registro de errores:** en una terminal aparte, `sudo tail -f /var/log/apache2/php-error.log` muestra en tiempo real los errores del sitio.
- **Herramientas de desarrollo del navegador (`F12`):** la pestaña Red muestra cada petición, su método (GET o POST), los datos enviados, las cookies y el código de respuesta.
- **Xdebug:** extensión de PHP (`sudo apt install php-xdebug`) que, junto a PHP Debug, permite poner puntos de ruptura y ejecutar el código línea a línea. No la instales en un servidor de producción: ralentiza mucho la ejecución.

### 5.3 Estilo del código

La comunidad PHP sigue el estándar de estilo PER (sucesor de PSR-12): sangría de 4 espacios, llaves de clases y funciones en línea nueva, llaves de estructuras de control en la misma línea, nombres de variables y funciones descriptivos. Usaremos nombres en español y en minúsculas con guiones bajos (`$precio_total`, `calcular_media()`), coherentes en todo el proyecto, y guardaremos todos los archivos en UTF-8.

## 6. Integración con los lenguajes de marcas

> [Recordatorio HTML](html.md): si necesitas repasar las etiquetas básicas, las tablas o los formularios, consulta este resumen antes de seguir.

### 6.1 Etiquetas de apertura y cierre

El código PHP se escribe entre las etiquetas `<?php` y `?>`. Todo lo que está fuera de ellas se envía al navegador tal cual. Por eso un archivo `.php` puede ser un documento HTML con pequeños trozos de código:

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Mi primera página PHP</title>
</head>
<body>
    <h1>Hola desde HTML</h1>
    <p>Hoy es <?php echo date('d/m/Y'); ?></p>
</body>
</html>
```

Si abres el código fuente de la página en el navegador (`Ctrl+U`) verás la fecha ya escrita, sin rastro de PHP: el servidor ha sustituido el bloque PHP por su resultado.

Cuando un archivo contiene solo código PHP, se puede omitir la etiqueta de cierre `?>`:

```php
<?php
echo "¡Hola mundo!";
```

### 6.2 La etiqueta corta `<?=`

`<?= $variable ?>` es una forma abreviada de escribir `<?php echo $variable; ?>`. Es cómoda para mostrar un valor dentro del HTML:

```php
<p>Bienvenido, <?= $nombre ?></p>
```

### 6.3 Mostrar datos del usuario de forma segura

Si mostramos en la página un dato que ha escrito el usuario, debemos pasarlo antes por la función `htmlspecialchars()`. Si no, alguien podría escribir como nombre `<script>alert('hola')</script>` y ese código se ejecutaría en el navegador. Este ataque se llama XSS (*Cross-Site Scripting*).

`htmlspecialchars()` convierte los caracteres especiales de HTML (como `<` y `>`) en texto normal, de modo que el navegador los muestra en lugar de ejecutarlos:

```php
<p>Nombre: <?= htmlspecialchars($nombre) ?></p>
```

### 6.4 Reutilizar partes de la página: `include` y `require`

Todas las páginas de un sitio suelen compartir la cabecera, el menú y el pie. En lugar de copiarlos en cada archivo, se escriben una vez y se incluyen:

`cabecera.php`:

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Mi sitio</title>
</head>
<body>
<nav>
    <a href="index.php">Inicio</a> |
    <a href="contacto.php">Contacto</a>
</nav>
```

`pie.php`:

```php
<footer>
    <p>Mi sitio - <?= date('Y') ?></p>
</footer>
</body>
</html>
```

`index.php`:

```php
<?php include 'cabecera.php'; ?>

<h1>Página de inicio</h1>
<p>Contenido propio de esta página.</p>

<?php include 'pie.php'; ?>
```

La diferencia entre las dos sentencias está en qué ocurre si el archivo no existe:

- **`include`:** muestra un aviso y la página continúa.
- **`require`:** muestra un error y la página se detiene. Se usa para archivos imprescindibles, como el de conexión a la base de datos.

También existen `include_once` y `require_once`, que no vuelven a incluir un archivo si ya se incluyó antes.

## 7. Sintaxis y elementos del lenguaje

### 7.1 Instrucciones y comentarios

Cada instrucción termina en punto y coma (`;`). Si se olvida, PHP muestra un error de sintaxis.

```php
<?php
echo "¡Hola ";
echo "mundo!";
```

Los comentarios sirven para explicar el código y PHP no los ejecuta:

```php
<?php
// Comentario de una línea
# También es un comentario de una línea

/* Comentario de
   varias líneas */
```

Los comentarios de PHP no llegan al navegador; los de HTML (`<!-- … -->`), sí.

### 7.2 Variables

Las variables empiezan por `$` seguido del nombre. No hace falta declararlas: se crean al darles un valor. Los nombres distinguen mayúsculas de minúsculas (`$edad` y `$Edad` son variables distintas).

```php
<?php
$nombre = "Pepe";
$edad = 30;
$nota = 7.5;
$aprobado = true;
```

### 7.3 Tipos de datos

| Tipo | Ejemplo | Descripción |
| --- | --- | --- |
| Entero (`int`) | `42` | Números sin decimales |
| Decimal (`float`) | `3.14` | Números con decimales (se usa el punto) |
| Cadena (`string`) | `"Hola"` | Texto, entre comillas |
| Booleano (`bool`) | `true`, `false` | Verdadero o falso |
| Array | `[1, 2, 3]` | Lista de valores (apartado 9) |
| Nulo (`null`) | `null` | Sin valor |

PHP decide el tipo según el valor que se asigna, y una misma variable puede cambiar de tipo.

### 7.4 Cadenas de texto

```php
<?php
$producto = "teclado";
$precio = 25;

echo "El $producto cuesta $precio euros";          // El teclado cuesta 25 euros
echo 'El $producto cuesta $precio euros';          // El $producto cuesta $precio euros
echo "El " . $producto . " cuesta " . $precio;     // el punto une cadenas
```

- **Comillas dobles:** sustituyen las variables por su valor.
- **Comillas simples:** muestran el texto tal cual.
- **El punto (`.`):** une (concatena) cadenas.

### 7.5 Constantes

Una constante guarda un valor que no cambia durante la ejecución. Se crea con `define()`, no lleva `$` y, por costumbre, se escribe en mayúsculas:

```php
<?php
define("IVA", 0.21);
define("NOMBRE_TIENDA", "Componentes PC");

echo 100 * (1 + IVA);    // 121
```

### 7.6 Operadores

| Tipo | Operadores | Ejemplo |
| --- | --- | --- |
| Aritméticos | `+ - * / %` | `7 % 3` vale `1` (resto de la división) |
| Asignación | `= += -= .=` | `$total += $precio;` |
| Incremento y decremento | `++ --` | `$i++;` |
| Concatenación | `.` | `"Hola " . $nombre` |
| Comparación | `== != < > <= >=` | `$edad >= 18` |
| Lógicos | `&&` (y), `!` (no) | `$edad >= 18 && $socio` |

El operador lógico «o» se escribe con dos barras verticales: `$a || $b`.

Fíjate en la diferencia entre `=` y `==`: un igual asigna un valor (`$a = 5`) y dos iguales comparan (`$a == 5`). PHP también tiene `===`, que además de comparar el valor comprueba que el tipo sea el mismo (`"5" == 5` es verdadero, pero `"5" === 5` es falso).

### 7.7 Mostrar información: `echo`, `var_dump` y `print_r`

- **`echo`:** muestra texto y el valor de las variables. Es lo que usaremos para generar la página.
- **`var_dump`:** muestra el tipo y el valor de una variable. Es muy útil para buscar errores.
- **`print_r`:** muestra el contenido de un array de forma legible.

```php
<?php
$nombre = "Pepe";
$lista = ["Pepe", "María", "Juan"];

echo "Nombre: $nombre";   // Nombre: Pepe
var_dump($nombre);        // string(4) "Pepe"

echo "<pre>";             // <pre> respeta los saltos de línea
print_r($lista);
echo "</pre>";
// Array
// (
//     [0] => Pepe
//     [1] => María
//     [2] => Juan
// )
```

### 7.8 Variables superglobales

PHP crea automáticamente unas variables especiales, llamadas superglobales, con información de la petición. Son arrays y se pueden usar en cualquier parte del código:

| Superglobal | Contenido |
| --- | --- |
| `$_GET` | Datos que llegan en la URL (`pagina.php?id=5`) |
| `$_POST` | Datos enviados por un formulario con `method="post"` |
| `$_FILES` | Ficheros subidos con un formulario |
| `$_COOKIE` | Cookies que envía el navegador |
| `$_SESSION` | Datos de la sesión del usuario (apartado 14) |
| `$_SERVER` | Información del servidor y de la petición |

Algunos valores de `$_SERVER`:

| Clave | Significado |
| --- | --- |
| `$_SERVER['SERVER_ADDR']` | IP del servidor |
| `$_SERVER['SERVER_NAME']` | Nombre del servidor |
| `$_SERVER['SERVER_SOFTWARE']` | Software del servidor (Apache…) |
| `$_SERVER['REMOTE_ADDR']` | IP del cliente |
| `$_SERVER['HTTP_USER_AGENT']` | Navegador del cliente |
| `$_SERVER['REQUEST_METHOD']` | Método de la petición: `GET` o `POST` |

### Práctica 1: primeros scripts

Crea una carpeta `/var/www/php/practica1` y guarda cada ejercicio en un archivo (`ejercicio1.php`, `ejercicio2.php`…).

1. Escribe un script que muestre la información de configuración de PHP del servidor con la función [phpinfo](https://www.php.net/manual/es/function.phpinfo.php).
2. Revisa la documentación de [$_SERVER](https://www.php.net/manual/es/reserved.variables.server.php) y escribe un script que muestre:
   - La dirección IP del servidor donde se ejecuta el script.
   - El nombre del host del servidor.
   - El software que usa el servidor.
   - El agente de usuario (*User Agent*) del navegador.
   - La dirección IP del cliente.
3. Revisa la documentación de las [variables superglobales](https://www.php.net/manual/es/language.variables.superglobals.php) y muestra el contenido de cada una con [print_r](https://www.php.net/manual/es/function.print-r.php). Prueba a añadir parámetros a la URL (`ejercicio3.php?nombre=Ana&curso=2`) y observa en qué superglobal aparecen.
4. Crea variables con tu nombre, tu edad, tu nota media y si eres mayor de edad, y una constante con el nombre del instituto. Muéstralas en una frase usando comillas dobles y en otra usando concatenación. Muestra también cada variable con `var_dump`.

Entrega un PDF con una captura de cada ejercicio en el navegador junto a su código.

## 8. Estructuras de control

### 8.1 `if`, `elseif` y `else`

Ejecutan un bloque de código u otro según se cumpla una condición:

```php
<?php
$nota = 7;

if ($nota >= 9) {
    echo "Sobresaliente";
} elseif ($nota >= 7) {
    echo "Notable";
} elseif ($nota >= 5) {
    echo "Aprobado";
} else {
    echo "Suspenso";
}
```

### 8.2 `switch`

Compara una variable con varios valores. Cada caso termina con `break`; `default` se ejecuta si no coincide ninguno.

```php
<?php
$dia = 2;

switch ($dia) {
    case 1:
        echo "Lunes";
        break;
    case 2:
        echo "Martes";
        break;
    default:
        echo "Otro día";
}
```

### 8.3 Bucles: `for`, `while` y `do-while`

Un bucle repite un bloque de código varias veces.

```php
<?php
// for: cuando sabemos cuántas veces se repite
for ($i = 1; $i <= 10; $i++) {
    echo $i . "<br>";
}

// while: se repite mientras se cumpla la condición
$i = 1;
while ($i <= 10) {
    echo $i . "<br>";
    $i++;
}

// do-while: como while, pero se ejecuta al menos una vez
$i = 1;
do {
    echo $i . "<br>";
    $i++;
} while ($i <= 10);
```

En `for ($i = 1; $i <= 10; $i++)` hay tres partes: el valor inicial, la condición para seguir y lo que cambia en cada vuelta.

### 8.4 Generar HTML con bucles

Los bucles se usan mucho para construir tablas y listas. Por ejemplo, la tabla de multiplicar de un número aleatorio:

```php
<?php
$numero = rand(1, 10);

echo "<h2>Tabla del $numero</h2>";
echo "<table border='1'>";
for ($i = 1; $i <= 10; $i++) {
    echo "<tr>";
    echo "<td>$numero x $i</td>";
    echo "<td>" . ($numero * $i) . "</td>";
    echo "</tr>";
}
echo "</table>";
```

## 9. Arrays

Un array guarda varios valores en una sola variable.

### 9.1 Arrays indexados

Cada valor ocupa una posición numerada que empieza en 0:

```php
<?php
$productos = ["Disco SSD", "Memoria RAM", "Monitor"];

echo $productos[0];          // Disco SSD
$productos[] = "Teclado";    // añade un elemento al final
echo count($productos);      // 4 (número de elementos)

for ($i = 0; $i < count($productos); $i++) {
    echo $productos[$i] . "<br>";
}
```

### 9.2 Arrays asociativos

En lugar de posiciones usan claves de texto:

```php
<?php
$edades = ["Juan" => 25, "María" => 28, "Paco" => 27];

echo $edades["María"];       // 28
$edades["Lucía"] = 31;       // añade un elemento
```

### 9.3 Recorrer arrays con `foreach`

`foreach` recorre todos los elementos de un array sin necesidad de contar:

```php
<?php
foreach ($productos as $producto) {
    echo $producto . "<br>";
}

foreach ($edades as $nombre => $edad) {
    echo "$nombre tiene $edad años<br>";
}
```

### 9.4 Funciones útiles de arrays

| Función | Qué hace |
| --- | --- |
| `count($a)` | Número de elementos |
| `in_array($valor, $a)` | Comprueba si un valor está en el array |
| `array_sum($a)` | Suma de los valores |
| `max($a)` y `min($a)` | Valor máximo y mínimo |
| `sort($a)` y `rsort($a)` | Ordena de menor a mayor y de mayor a menor |
| `asort($a)` y `arsort($a)` | Ordena por valor sin perder las claves |
| `ksort($a)` y `krsort($a)` | Ordena por clave |
| `implode(", ", $a)` | Une los elementos en una cadena |

```php
<?php
$temperaturas = [];
for ($i = 0; $i < 10; $i++) {
    $temperaturas[] = rand(1, 30);
}

echo "Valores: " . implode(", ", $temperaturas) . "<br>";
echo "Media: " . array_sum($temperaturas) / count($temperaturas) . "<br>";
echo "Máxima: " . max($temperaturas) . "<br>";
echo "Mínima: " . min($temperaturas);
```

### Práctica 2: estructuras de control, bucles y arrays

Trabaja en `/var/www/php/practica2`. Para los dados usa las imágenes de Wikimedia Commons: [1](https://upload.wikimedia.org/wikipedia/commons/1/1b/Dice-1-b.svg), [2](https://upload.wikimedia.org/wikipedia/commons/5/5f/Dice-2-b.svg), [3](https://upload.wikimedia.org/wikipedia/commons/b/b1/Dice-3-b.svg), [4](https://upload.wikimedia.org/wikipedia/commons/f/fd/Dice-4-b.svg), [5](https://upload.wikimedia.org/wikipedia/commons/0/08/Dice-5-b.svg) y [6](https://upload.wikimedia.org/wikipedia/commons/2/26/Dice-6-b.svg).

**Condicionales**

1. Simula el lanzamiento de una moneda al aire y muestra una imagen con la cara o la cruz. Usa la función [rand](https://www.php.net/manual/es/function.rand.php) y la estructura `if - else`.
2. Genera un número aleatorio entre 0 y 10 que simule una nota y muestra la calificación: Insuficiente [0, 5), Suficiente [5, 6), Bien [6, 7), Notable [7, 9) y Sobresaliente [9, 10].
3. Genera un número aleatorio entre 1 y 7 y muestra a qué día de la semana corresponde (1 es lunes, 2 martes…). Usa `switch`.
4. Simula el lanzamiento de un dado y muestra la imagen del valor obtenido usando `if - else`.
5. Resuelve el ejercicio anterior usando `switch`.
6. Resuelve el ejercicio anterior sin usar `if` ni `switch`. Pista: guarda las direcciones de las imágenes en un array.
7. Simula el lanzamiento de dos dados y muestra las dos imágenes y la suma de los valores.

**Bucles**

8. Muestra los números del 1 al 10 en una tabla de una fila y 10 columnas usando un bucle `for`. Repite el ejercicio con `while` y con `do-while`.
9. Muestra los números del 1 al 10 en una tabla de una columna y 10 filas usando `for`.
10. Muestra en una tabla los números pares entre 1 y 100.
11. Muestra la tabla de multiplicar de un número aleatorio.
12. Muestra las tablas de multiplicar del 1 al 10.

**Arrays**

13. Crea un array de 10 elementos con valores aleatorios entre 1 y 30 y muestra todos sus valores.
14. Partiendo del ejercicio anterior, calcula y muestra el valor medio.
15. Partiendo del ejercicio 13, busca y muestra el valor máximo recorriendo el array con un bucle, sin usar la función `max`.
16. Partiendo del ejercicio 13, busca y muestra el valor mínimo sin usar la función `min`.
17. Ordena el array `["Antonio" => 31, "María" => 28, "Juan" => 29, "Pepe" => 27]` de forma ascendente por valor, ascendente por clave, descendente por valor y descendente por clave. Usa `asort`, `ksort`, `arsort` y `krsort`.
18. Muestra el siguiente array ordenado por clave con el patrón `La capital de ITALY es ROME`. Usa [strtoupper](https://www.php.net/manual/es/function.strtoupper.php) para pasar el texto a mayúsculas.

    ```php
    $capitales = ["Italy" => "Rome", "Luxembourg" => "Luxembourg", "Belgium" => "Brussels",
        "Denmark" => "Copenhagen", "Finland" => "Helsinki", "France" => "Paris",
        "Slovakia" => "Bratislava", "Slovenia" => "Ljubljana", "Germany" => "Berlin",
        "Greece" => "Athens", "Ireland" => "Dublin", "Netherlands" => "Amsterdam",
        "Portugal" => "Lisbon", "Spain" => "Madrid", "Sweden" => "Stockholm",
        "United Kingdom" => "London", "Cyprus" => "Nicosia", "Lithuania" => "Vilnius",
        "Czech Republic" => "Prague", "Estonia" => "Tallin", "Hungary" => "Budapest",
        "Latvia" => "Riga", "Malta" => "Valetta", "Austria" => "Vienna", "Poland" => "Warsaw"];
    ```

## 10. Funciones integradas y de usuario

Una función es un bloque de código con nombre que realiza una tarea y que se puede usar tantas veces como se quiera.

### 10.1 Funciones integradas

PHP trae miles de funciones ya hechas. No hace falta memorizarlas: están explicadas en el [manual de PHP](https://www.php.net/manual/es/funcref.php), y basta escribir `php.net/nombre_funcion` en el navegador para llegar a su página. Algunas de las más usadas:

| Función | Qué hace | Ejemplo | Resultado |
| --- | --- | --- | --- |
| `strlen` | Longitud de una cadena | `strlen("Hola")` | `4` |
| `strtoupper` | Pasa a mayúsculas | `strtoupper("hola")` | `HOLA` |
| `strtolower` | Pasa a minúsculas | `strtolower("HOLA")` | `hola` |
| `trim` | Quita los espacios del principio y del final | `trim("  hola ")` | `hola` |
| `str_replace` | Reemplaza un texto | `str_replace("a", "o", "casa")` | `coso` |
| `rand` | Número aleatorio | `rand(1, 6)` | Entre 1 y 6 |
| `round` | Redondea | `round(3.567, 2)` | `3.57` |
| `number_format` | Formatea un número | `number_format(1234.5, 2, ',', '.')` | `1.234,50` |
| `date` | Fecha y hora actuales | `date("d/m/Y H:i")` | `18/12/2026 10:30` |
| `isset` | Comprueba si una variable existe | `isset($_POST['nombre'])` | `true` o `false` |
| `empty` | Comprueba si una variable está vacía | `empty($nombre)` | `true` o `false` |
| `is_numeric` | Comprueba si es un número | `is_numeric("12")` | `true` |

### 10.2 Funciones de usuario

También podemos crear nuestras propias funciones con la palabra `function`:

```php
<?php
function saludar($nombre)
{
    echo "Hola, $nombre<br>";
}

saludar("Ana");     // Hola, Ana
saludar("Luis");    // Hola, Luis
```

Una función puede recibir varios datos (parámetros), tener valores por defecto y devolver un resultado con `return`:

```php
<?php
function precio_con_iva($precio, $iva = 0.21)
{
    return $precio * (1 + $iva);
}

echo precio_con_iva(100);         // 121 (usa el IVA por defecto)
echo precio_con_iva(100, 0.10);   // 110
```

Las variables creadas dentro de una función solo existen dentro de ella, y la función no ve las variables de fuera. Por eso los datos que necesita se le pasan como parámetros.

### 10.3 Guardar las funciones en un archivo

Las funciones que se usan en varias páginas se guardan en un archivo, por ejemplo `funciones.php`, y se incluyen con `require_once`:

`funciones.php`:

```php
<?php
function precio_con_iva($precio, $iva = 0.21)
{
    return $precio * (1 + $iva);
}

function formatear_precio($precio)
{
    return number_format($precio, 2, ',', '.') . " €";
}
```

`index.php`:

```php
<?php
require_once 'funciones.php';

echo formatear_precio(precio_con_iva(100));   // 121,00 €
```

### Práctica 3: funciones

Trabaja en `/var/www/php/practica3`.

1. Escribe una función que reciba un número y muestre su tabla de multiplicar.
2. Escribe una función que reciba dos números (inicio y fin) y muestre las tablas de multiplicar de todos los números entre ambos. Usa la función del ejercicio anterior.
3. Escribe una función `inicializar_array` que reciba tres parámetros (`numero_de_elementos`, `min` y `max`) y devuelva un array de números aleatorios entre `min` y `max` con ese número de elementos.
4. Escribe una función `calcular_media` que reciba un array y devuelva la media de sus valores.
5. Escribe una función `calcular_maximo` que reciba un array y devuelva el valor máximo.
6. Escribe una función `calcular_minimo` que reciba un array y devuelva el valor mínimo.
7. Escribe una función `imprimir_array` que reciba un array y muestre su contenido en una tabla de dos columnas: la posición y el valor.
8. Guarda todas las funciones anteriores en un archivo `funciones.php`. Escribe un script `index.php` que lo incluya con [require_once](https://www.php.net/manual/es/function.require-once.php) y use cada una de ellas.

## 11. Gestión de errores

### 11.1 Tipos de errores

| Tipo | Ejemplo | ¿Qué pasa? |
| --- | --- | --- |
| Error de sintaxis (*Parse error*) | Falta un `;` o una llave | El script no llega a ejecutarse |
| Error fatal (*Fatal error*) | Llamar a una función que no existe | El script se detiene en ese punto |
| Aviso (*Warning*) | Usar una variable que no existe o incluir un archivo que no existe | El script continúa, pero algo va mal |
| Obsoleto (*Deprecated*) | Usar algo que desaparecerá en futuras versiones | El script continúa |

El mensaje de error indica siempre el archivo y la línea. Si es un error de sintaxis, el fallo suele estar en esa línea o en la anterior.

### 11.2 Ver los errores: desarrollo y producción

- **En desarrollo** queremos ver los errores en la página para corregirlos. Por eso, en el apartado 4.3 activamos `display_errors` en nuestro sitio de prácticas.
- **En producción**, en un servidor real, los errores no se muestran en la página (`display_errors = Off`), porque pueden revelar información del servidor a cualquier visitante. Se guardan en un registro que solo ve el administrador.

Si una página sale en blanco, consulta el registro de errores desde la terminal de la VM:

```bash
sudo tail -n 20 /var/log/apache2/php-error.log
```

### 11.3 Comprobar antes de usar

Muchos errores se evitan comprobando las cosas antes de usarlas:

```php
<?php
// Comprobar que llega un dato antes de usarlo
if (isset($_GET['nombre'])) {
    echo "Hola, " . htmlspecialchars($_GET['nombre']);
} else {
    echo "No se ha indicado ningún nombre";
}

// Comprobar que un archivo existe antes de incluirlo
if (file_exists('menu.php')) {
    include 'menu.php';
}
```

### 11.4 Excepciones: `try` y `catch`

Algunas operaciones, como conectarse a una base de datos, lanzan una excepción cuando fallan. Una excepción se puede capturar con `try` y `catch` para mostrar un mensaje en lugar de que la página se rompa:

```php
<?php
try {
    // Código que puede fallar
    $conexion = new PDO("mysql:host=localhost;dbname=ud5", "usuario", "clave");
    echo "Conexión correcta";
} catch (Exception $e) {
    // Qué hacer si falla
    echo "No se ha podido conectar con la base de datos.";
    error_log($e->getMessage());   // guarda el detalle en el registro de errores
}
```

También podemos lanzar nuestras propias excepciones con `throw`:

```php
<?php
function dividir($a, $b)
{
    if ($b == 0) {
        throw new Exception("No se puede dividir entre cero");
    }
    return $a / $b;
}

try {
    echo dividir(10, 2);    // 5
    echo dividir(10, 0);    // lanza la excepción
} catch (Exception $e) {
    echo "Error: " . $e->getMessage();
}
```

### 11.5 Errores habituales

| Mensaje | Causa | Solución |
| --- | --- | --- |
| Página en blanco | Error con los errores ocultos | Mirar el registro de errores |
| `Parse error: syntax error` | Falta un `;`, una llave o unas comillas | Revisar la línea indicada y la anterior |
| `Warning: Undefined variable $x` | La variable no tiene valor | Darle un valor antes de usarla |
| `Warning: Undefined array key "nombre"` | Se lee `$_POST['nombre']` y no ha llegado | Comprobarlo antes con `isset` |
| `Fatal error: Call to undefined function` | Nombre mal escrito o archivo no incluido | Revisar el nombre y el `require` |
| `Cannot modify header information - headers already sent` | Se ha escrito algo antes de `header()` o `session_start()` | Ponerlos al principio del archivo, antes de cualquier HTML |
| `Permission denied` | Apache no puede leer o escribir el archivo | Revisar los permisos |

## 12. Mecanismos de introducción de información: formularios

### 12.1 GET y POST

Un formulario HTML envía los datos al archivo indicado en `action`, con el método indicado en `method`. PHP los recibe en `$_GET` o en `$_POST`, usando como clave el atributo `name` de cada campo.

| | GET | POST |
| --- | --- | --- |
| Dónde van los datos | En la URL: `saludo.php?nombre=Ana` | Dentro de la petición, no se ven en la URL |
| Cantidad de datos | Poca | Mucha, incluidos ficheros |
| Se usa para | Buscar, filtrar, ver una página (`producto.php?id=5`) | Enviar datos: registros, login, altas, pedidos |

Nunca envíes contraseñas por GET: quedarían a la vista en la barra de direcciones y en el historial.

### 12.2 Un formulario y su script

`formulario.html`:

```html
<form action="saludo.php" method="post">
    <label for="nombre">Nombre:</label>
    <input type="text" id="nombre" name="nombre">
    <button type="submit">Enviar</button>
</form>
```

`saludo.php`:

```php
<?php
$nombre = $_POST['nombre'];
echo "Hola, " . htmlspecialchars($nombre);
```

### 12.3 Un formulario que se procesa a sí mismo

Es habitual que el mismo archivo muestre el formulario y procese los datos. Para saber si se ha enviado, se comprueba con `isset`:

```php
<!DOCTYPE html>
<html lang="es">
<head><meta charset="UTF-8"><title>Saludo</title></head>
<body>
<?php
if (isset($_POST['nombre'])) {
    $nombre = trim($_POST['nombre']);

    if (empty($nombre)) {
        echo "<p style='color: red'>El nombre es obligatorio.</p>";
    } else {
        echo "<p>Hola, " . htmlspecialchars($nombre) . "</p>";
    }
}
?>
    <form method="post">
        <label for="nombre">Nombre:</label>
        <input type="text" id="nombre" name="nombre">
        <button type="submit">Enviar</button>
    </form>
</body>
</html>
```

- **`isset($_POST['nombre'])`:** comprueba si el formulario se ha enviado.
- **`trim()`:** quita los espacios sobrantes.
- **`empty()`:** comprueba si el campo está vacío.
- **`htmlspecialchars()`:** muestra el dato de forma segura (apartado 6.3).

### 12.4 Validar los datos

Los datos que llegan de un formulario hay que comprobarlos siempre en PHP. Los atributos de HTML como `required` ayudan, pero el usuario puede saltárselos fácilmente.

```php
<?php
$errores = [];

if (isset($_POST['enviar'])) {
    $nombre = trim($_POST['nombre']);
    $edad = $_POST['edad'];
    $email = trim($_POST['email']);

    if (empty($nombre)) {
        $errores[] = "El nombre es obligatorio.";
    }
    if (!is_numeric($edad) || $edad < 0 || $edad > 120) {
        $errores[] = "La edad debe ser un número entre 0 y 120.";
    }
    if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
        $errores[] = "El correo electrónico no es válido.";
    }

    if (empty($errores)) {
        echo "<p>Datos correctos.</p>";
    } else {
        foreach ($errores as $error) {
            echo "<p style='color: red'>$error</p>";
        }
    }
}
```

La función `filter_var` con `FILTER_VALIDATE_EMAIL` comprueba que el texto tenga formato de correo electrónico.

### 12.5 Otros tipos de campos

```html
<form method="post">
    <!-- Lista desplegable: llega el value de la opción elegida -->
    <select name="moneda">
        <option value="euro">Euro</option>
        <option value="dolar">Dólar</option>
    </select>

    <!-- Botones de opción: llega un único valor -->
    <input type="radio" name="envio" value="normal" checked> Normal
    <input type="radio" name="envio" value="urgente"> Urgente

    <!-- Casilla: solo llega si está marcada -->
    <input type="checkbox" name="acepto"> Acepto las condiciones

    <button type="submit" name="enviar">Enviar</button>
</form>
```

```php
<?php
if (isset($_POST['enviar'])) {
    $moneda = $_POST['moneda'];
    $envio = $_POST['envio'];

    if (isset($_POST['acepto'])) {
        echo "Has aceptado las condiciones";
    } else {
        echo "Debes aceptar las condiciones";
    }
}
```

### 12.6 Redirigir a otra página

La función `header("Location: …")` envía al navegador a otra página. Se usa, por ejemplo, después de guardar unos datos o cuando un usuario no tiene permiso para ver una página. Debe llamarse antes de escribir cualquier HTML, y conviene poner `exit` justo después para que el resto del script no se ejecute:

```php
<?php
header("Location: gracias.php");
exit;
```

### 12.7 Subida de ficheros

Para subir ficheros, el formulario necesita `method="post"` y `enctype="multipart/form-data"`:

```html
<form method="post" enctype="multipart/form-data">
    <input type="file" name="imagen">
    <button type="submit" name="subir">Subir</button>
</form>
```

PHP guarda el fichero en una carpeta temporal y deja su información en `$_FILES['imagen']`:

| Clave | Contenido |
| --- | --- |
| `name` | Nombre original del archivo |
| `tmp_name` | Ruta temporal en el servidor |
| `size` | Tamaño en bytes |
| `error` | `0` si se ha subido bien |

Con `move_uploaded_file()` se mueve a su carpeta definitiva. Antes hay que comprobar que es del tipo permitido, porque si alguien consiguiera subir un archivo `.php` podría ejecutar código en el servidor:

```php
<?php
if (isset($_POST['subir'])) {
    $nombre = $_FILES['imagen']['name'];
    $temporal = $_FILES['imagen']['tmp_name'];
    $tamano = $_FILES['imagen']['size'];

    // Extensión del archivo en minúsculas
    $extension = strtolower(pathinfo($nombre, PATHINFO_EXTENSION));
    $permitidas = ["jpg", "jpeg", "png", "gif"];

    if ($_FILES['imagen']['error'] != 0) {
        echo "Error al subir el archivo.";
    } elseif (!in_array($extension, $permitidas)) {
        echo "Solo se permiten imágenes JPG, PNG o GIF.";
    } elseif ($tamano > 2 * 1024 * 1024) {
        echo "La imagen no puede superar los 2 MB.";
    } else {
        // Nombre único para no sobrescribir otras imágenes
        $nuevo_nombre = uniqid() . "." . $extension;
        move_uploaded_file($temporal, "subidas/" . $nuevo_nombre);
        echo "Imagen subida:<br><img src='subidas/$nuevo_nombre' width='300'>";
    }
}
```

La carpeta `subidas` debe existir y Apache debe poder escribir en ella:

```bash
mkdir /var/www/php/practica4/subidas
sudo chown www-data:www-data /var/www/php/practica4/subidas
```

### Práctica 4: formularios y subida de ficheros

Trabaja en `/var/www/php/practica4`. En todos los ejercicios comprueba los datos en PHP y muestra los textos del usuario con `htmlspecialchars`.

1. Escribe un script que muestre un formulario con un campo de texto y lo envíe con el método GET. El mismo script recibirá el dato y lo mostrará. Observa la URL al enviar.
2. Repite el ejercicio anterior con el método POST y comprueba que el dato ya no aparece en la URL.
3. Escribe un formulario que pida un número y muestre su tabla de multiplicar. Comprueba que se ha escrito un número.
4. Escribe un formulario que permita elegir el número de monedas que se desean lanzar (de 1 a 20) y el tipo de moneda (dólar estadounidense, euro, yen japonés, libra esterlina y franco suizo), y muestre el resultado con imágenes de cara o cruz, de forma parecida a [random.org/coins](https://www.random.org/coins/).
5. Escribe un formulario que pida cuántas temperaturas generar, cree un array con ese número de valores aleatorios entre 1 y 30 y los muestre ordenados de mayor a menor y de menor a mayor.
6. Crea un formulario de registro con nombre, correo, edad y la casilla «Acepto las condiciones». Muestra todos los errores encima del formulario y, si todo es correcto, un resumen de los datos introducidos.
7. Escribe un script que mediante un formulario permita subir solo imágenes y las muestre después de subirlas. Consulta la documentación sobre [subida de ficheros](https://www.php.net/manual/es/features.file-upload.php).

## 13. Acceso a bases de datos

Para guardar datos de forma permanente (productos, usuarios, pedidos…) las aplicaciones usan una base de datos. Desde PHP nos conectaremos a MySQL con PDO (*PHP Data Objects*), una extensión que viene incluida en PHP.

### 13.1 Crear la base de datos

Igual que hicimos para WordPress en la UD3, creamos una base de datos y un usuario solo para nuestra aplicación:

```bash
sudo mysql
```

```sql
CREATE DATABASE ud5 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'ud5user'@'localhost' IDENTIFIED BY 'Cambia_Esta_Clave_2026!';
GRANT ALL PRIVILEGES ON ud5.* TO 'ud5user'@'localhost';
FLUSH PRIVILEGES;

USE ud5;

CREATE TABLE productos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    descripcion TEXT,
    precio DECIMAL(10,2) NOT NULL,
    stock INT NOT NULL DEFAULT 0
);

INSERT INTO productos (nombre, descripcion, precio, stock) VALUES
('Disco SSD 1 TB', 'Unidad NVMe muy rápida', 79.90, 15),
('Memoria RAM 16 GB', 'DDR5 a 5600 MHz', 45.50, 30),
('Monitor 27"', 'Panel IPS 2560x1440', 229.00, 8),
('Teclado mecánico', 'Distribución española', 59.99, 20);
EXIT;
```

### 13.2 Conectar con la base de datos

Escribimos la conexión en un archivo, `conexion.php`, y lo incluimos en todas las páginas que la necesiten:

```php
<?php
try {
    $conexion = new PDO(
        "mysql:host=localhost;dbname=ud5;charset=utf8mb4",
        "ud5user",
        "Cambia_Esta_Clave_2026!"
    );
    $conexion->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch (PDOException $e) {
    error_log($e->getMessage());
    die("Error de conexión con la base de datos.");
}
```

- **`new PDO(…)`:** abre la conexión. Recibe el servidor, la base de datos, el usuario y la contraseña.
- **`setAttribute(…)`:** hace que los errores de la base de datos se lancen como excepciones (apartado 11.4).
- **`die()`:** muestra un mensaje y detiene el script.

> Este archivo contiene la contraseña de la base de datos. Nunca lo compartas ni lo subas a un repositorio público. En un servidor real se guarda fuera de la carpeta pública de la web.

### 13.3 Consultar datos

Para una consulta sin datos del usuario basta con `query()`. `fetchAll()` devuelve todas las filas en un array, y cada fila es un array asociativo con los nombres de las columnas:

```php
<?php
require 'conexion.php';

$consulta = $conexion->query("SELECT * FROM productos");
$productos = $consulta->fetchAll(PDO::FETCH_ASSOC);

echo "<table border='1'>";
echo "<tr><th>Nombre</th><th>Precio</th></tr>";
foreach ($productos as $producto) {
    echo "<tr>";
    echo "<td>" . htmlspecialchars($producto['nombre']) . "</td>";
    echo "<td>" . $producto['precio'] . " €</td>";
    echo "</tr>";
}
echo "</table>";
```

### 13.4 Consultas con datos del usuario: sentencias preparadas

Cuando la consulta lleva datos que escribe el usuario, nunca se deben pegar directamente en el SQL:

```php
// ¡NUNCA HAGAS ESTO!
$sql = "SELECT * FROM usuarios WHERE email = '" . $_POST['email'] . "'";
```

Un usuario malintencionado podría escribir un texto con código SQL y cambiar la consulta, por ejemplo para entrar sin contraseña o borrar datos. Este ataque se llama inyección SQL.

La solución son las sentencias preparadas: en la consulta se pone una interrogación `?` en el lugar de cada dato, y los datos se pasan aparte con `execute()`. Así la base de datos nunca los confunde con código SQL:

```php
<?php
require 'conexion.php';

$id = $_GET['id'];

$consulta = $conexion->prepare("SELECT * FROM productos WHERE id = ?");
$consulta->execute([$id]);
$producto = $consulta->fetch(PDO::FETCH_ASSOC);   // una sola fila

if ($producto) {
    echo "<h1>" . htmlspecialchars($producto['nombre']) . "</h1>";
    echo "<p>" . htmlspecialchars($producto['descripcion']) . "</p>";
    echo "<p>Precio: " . $producto['precio'] . " €</p>";
} else {
    echo "Producto no encontrado.";
}
```

Para buscar textos que contengan una palabra se usa `LIKE` con `%`:

```php
<?php
$consulta = $conexion->prepare("SELECT * FROM productos WHERE nombre LIKE ?");
$consulta->execute(["%" . $_GET['buscar'] . "%"]);
$resultados = $consulta->fetchAll(PDO::FETCH_ASSOC);
```

### 13.5 Insertar, modificar y borrar

Se hace igual, con `prepare()` y `execute()`:

```php
<?php
require 'conexion.php';

// Insertar
$consulta = $conexion->prepare("INSERT INTO productos (nombre, precio, stock) VALUES (?, ?, ?)");
$consulta->execute([$nombre, $precio, $stock]);

// Modificar
$consulta = $conexion->prepare("UPDATE productos SET precio = ? WHERE id = ?");
$consulta->execute([$precio, $id]);

// Borrar
$consulta = $conexion->prepare("DELETE FROM productos WHERE id = ?");
$consulta->execute([$id]);
```

| Método | Para qué sirve |
| --- | --- |
| `query($sql)` | Ejecutar una consulta sin datos del usuario |
| `prepare($sql)` | Preparar una consulta con `?` |
| `execute([...])` | Ejecutarla con los datos |
| `fetch(PDO::FETCH_ASSOC)` | Obtener una fila |
| `fetchAll(PDO::FETCH_ASSOC)` | Obtener todas las filas |
| `lastInsertId()` | Obtener el `id` del último registro insertado |

### Práctica 5: gestión de productos

Desarrolla en `/var/www/php/practica5` una pequeña aplicación para gestionar la tabla `productos`:

1. **`conexion.php`:** la conexión a la base de datos del apartado 13.2.
2. **`index.php`:** muestra todos los productos en una tabla, con un enlace a su ficha.
3. **`producto.php?id=…`:** muestra todos los datos de un producto. Si no existe, muestra un mensaje.
4. **Buscador:** añade en `index.php` un formulario GET para buscar productos por nombre.
5. **`nuevo.php`:** formulario para añadir un producto. Comprueba que el nombre no esté vacío y que el precio y el stock sean números. Después de guardarlo, redirige a `index.php`.
6. **Borrar:** añade en cada fila del listado un botón que borre el producto. Usa un pequeño formulario con `method="post"` que envíe el `id` a `borrar.php`.
7. **Opcional:** `editar.php?id=…`, un formulario relleno con los datos del producto que permita modificarlos.

Como referencia, puedes consultar el [ejemplo de CRUD en PHP y MySQL](https://github.com/josejuansanchez/iaw-practica-lamp-docker) de José Juan Sánchez.

## 14. Sesiones

### 14.1 ¿Para qué sirven?

HTTP no tiene memoria: cada vez que el navegador pide una página, el servidor no sabe si es la misma persona que pidió la anterior. Sin embargo, una tienda necesita recordar qué hay en el carrito, y una intranet, quién ha iniciado sesión. Para eso se usan las sesiones.

Una sesión guarda datos en el servidor asociados a cada visitante. El navegador solo guarda un identificador en una cookie (`PHPSESSID`), que envía en cada petición para que PHP sepa qué datos son los suyos.

```mermaid
sequenceDiagram
    participant N as Navegador
    participant S as Servidor PHP
    N->>S: Primera visita
    S-->>N: Página + cookie PHPSESSID=a1b2c3
    N->>S: Siguiente página (envía PHPSESSID=a1b2c3)
    Note over S: Recupera los datos de la sesión a1b2c3
    S-->>N: Página con los datos del usuario
```

### 14.2 Usar sesiones

- **`session_start()`:** inicia la sesión. Hay que llamarla al principio de cada página que use sesiones, antes de cualquier HTML.
- **`$_SESSION`:** array donde se guardan y se leen los datos de la sesión.
- **`session_destroy()`:** borra la sesión, por ejemplo al cerrar sesión.

Ejemplo: un contador de visitas.

```php
<?php
session_start();

if (isset($_SESSION['visitas'])) {
    $_SESSION['visitas']++;
} else {
    $_SESSION['visitas'] = 1;
}

echo "Has visitado esta página " . $_SESSION['visitas'] . " veces.";
```

Recarga la página varias veces y verás cómo sube el contador. Si abres la página en otro navegador, el contador empieza de nuevo, porque es otra sesión.

### 14.3 Ejemplo: guardar el nombre del usuario

`inicio.php`:

```php
<?php
session_start();

if (isset($_POST['nombre'])) {
    $_SESSION['nombre'] = $_POST['nombre'];
}
?>
<form method="post">
    Nombre: <input type="text" name="nombre">
    <button type="submit">Guardar</button>
</form>
<a href="otra.php">Ir a otra página</a>
```

`otra.php`:

```php
<?php
session_start();

if (isset($_SESSION['nombre'])) {
    echo "Hola de nuevo, " . htmlspecialchars($_SESSION['nombre']);
} else {
    echo "No sé quién eres.";
}
```

### 14.4 Cookies

Una cookie es un dato que se guarda en el navegador del usuario. Se crea con `setcookie()` y se lee con `$_COOKIE`:

```php
<?php
// Guardar el idioma preferido durante 30 días
setcookie("idioma", "es", time() + 30 * 24 * 60 * 60);

if (isset($_COOKIE['idioma'])) {
    echo "Tu idioma es: " . htmlspecialchars($_COOKIE['idioma']);
}
```

| | Cookies | Sesiones |
| --- | --- | --- |
| Dónde se guardan los datos | En el navegador | En el servidor |
| ¿Puede el usuario modificarlos? | Sí | No |
| Uso típico | Preferencias: idioma, tema | Usuario conectado, carrito de la compra |

Como el usuario puede modificar las cookies, nunca se guarda en ellas nada importante, como si el usuario es administrador.

## 15. Autenticación de usuarios

Autenticar es comprobar que alguien es quien dice ser. Lo habitual es pedir un correo (o nombre de usuario) y una contraseña, compararlos con los guardados en la base de datos y, si coinciden, guardar en la sesión quién es.

### 15.1 Guardar las contraseñas cifradas

Las contraseñas nunca se guardan tal cual en la base de datos. Si alguien la robara, tendría las contraseñas de todos los usuarios. PHP tiene dos funciones para guardarlas de forma segura:

- **`password_hash($clave, PASSWORD_DEFAULT)`:** convierte la contraseña en un código cifrado (hash) que no se puede descifrar. Se usa al registrar al usuario.
- **`password_verify($clave, $hash)`:** comprueba si una contraseña corresponde a un hash. Se usa al iniciar sesión.

```php
<?php
$hash = password_hash("MiClave123", PASSWORD_DEFAULT);
echo $hash;   // $2y$10$Q9w...  (cambia cada vez)

if (password_verify("MiClave123", $hash)) {
    echo "Contraseña correcta";
}
```

### 15.2 La tabla de usuarios

```sql
USE ud5;

CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    rol VARCHAR(20) NOT NULL DEFAULT 'cliente'
);
```

La columna `rol` indica qué puede hacer cada usuario: `cliente` o `admin`.

### 15.3 Registro

`registro.php`:

```php
<?php
require 'conexion.php';

if (isset($_POST['registrar'])) {
    $nombre = trim($_POST['nombre']);
    $email = trim($_POST['email']);
    $clave = $_POST['clave'];

    if (empty($nombre) || empty($email) || strlen($clave) < 8) {
        echo "<p>Rellena todos los campos. La contraseña debe tener al menos 8 caracteres.</p>";
    } else {
        $hash = password_hash($clave, PASSWORD_DEFAULT);
        try {
            $consulta = $conexion->prepare("INSERT INTO usuarios (nombre, email, password) VALUES (?, ?, ?)");
            $consulta->execute([$nombre, $email, $hash]);
            echo "<p>Usuario registrado. Ya puedes <a href='login.php'>iniciar sesión</a>.</p>";
        } catch (PDOException $e) {
            echo "<p>No se ha podido registrar. Puede que ese correo ya esté en uso.</p>";
        }
    }
}
?>
<h1>Registro</h1>
<form method="post">
    <p>Nombre: <input type="text" name="nombre"></p>
    <p>Correo: <input type="email" name="email"></p>
    <p>Contraseña: <input type="password" name="clave"></p>
    <button type="submit" name="registrar">Registrarse</button>
</form>
```

Los usuarios que se registran son siempre clientes: el rol no se pide en el formulario. Para crear el primer administrador, regístrate normalmente y cambia tu rol desde MySQL:

```sql
UPDATE ud5.usuarios SET rol = 'admin' WHERE email = 'tu_correo@ejemplo.com';
```

### 15.4 Inicio de sesión

`login.php`:

```php
<?php
session_start();
require 'conexion.php';

$error = "";

if (isset($_POST['entrar'])) {
    $email = trim($_POST['email']);
    $clave = $_POST['clave'];

    // Buscar el usuario por su correo
    $consulta = $conexion->prepare("SELECT * FROM usuarios WHERE email = ?");
    $consulta->execute([$email]);
    $usuario = $consulta->fetch(PDO::FETCH_ASSOC);

    // Comprobar que existe y que la contraseña es correcta
    if ($usuario && password_verify($clave, $usuario['password'])) {
        session_regenerate_id(true);    // nuevo identificador de sesión, por seguridad
        $_SESSION['id'] = $usuario['id'];
        $_SESSION['nombre'] = $usuario['nombre'];
        $_SESSION['rol'] = $usuario['rol'];
        header("Location: privada.php");
        exit;
    } else {
        $error = "Correo o contraseña incorrectos.";
    }
}
?>
<h1>Iniciar sesión</h1>
<p style="color: red"><?= $error ?></p>
<form method="post">
    <p>Correo: <input type="email" name="email"></p>
    <p>Contraseña: <input type="password" name="clave"></p>
    <button type="submit" name="entrar">Entrar</button>
</form>
```

Fíjate en tres detalles:

- **Mismo mensaje de error:** se muestra igual si el correo no existe y si la contraseña es incorrecta. Así nadie puede averiguar qué correos están registrados.
- **Datos de la sesión:** se guardan el id, el nombre y el rol, nunca la contraseña.
- **`session_regenerate_id(true)`:** cambia el identificador de sesión al iniciar sesión, lo que dificulta que otra persona pueda usar la sesión del usuario.

### 15.5 Cerrar sesión

`logout.php`:

```php
<?php
session_start();
session_destroy();
header("Location: login.php");
exit;
```

## 16. Control de accesos

### 16.1 Autenticación y autorización

- **Autenticación:** comprobar quién es el usuario (el login).
- **Autorización o control de accesos:** comprobar qué puede hacer. Por ejemplo, un cliente puede ver sus datos, pero no puede entrar en el panel de administración.

### 16.2 Proteger una página

Al principio de cada página privada se comprueba si hay un usuario en la sesión. Si no lo hay, se le envía al login:

`privada.php`:

```php
<?php
session_start();

if (!isset($_SESSION['id'])) {
    header("Location: login.php");
    exit;
}
?>
<h1>Zona privada</h1>
<p>Hola, <?= htmlspecialchars($_SESSION['nombre']) ?>.</p>
<a href="logout.php">Cerrar sesión</a>
```

El `exit` después de `header()` es imprescindible. Sin él, PHP seguiría ejecutando el resto de la página y enviando su contenido, aunque el navegador se vaya al login.

### 16.3 Control de accesos por roles

Para las páginas de administración, además de comprobar que hay sesión, se comprueba el rol:

`admin.php`:

```php
<?php
session_start();

if (!isset($_SESSION['id'])) {
    header("Location: login.php");
    exit;
}

if ($_SESSION['rol'] != 'admin') {
    echo "<h1>Acceso denegado</h1>";
    echo "<p>No tienes permiso para ver esta página.</p>";
    exit;
}
?>
<h1>Panel de administración</h1>
<p>Bienvenido, <?= htmlspecialchars($_SESSION['nombre']) ?>.</p>
```

Para no repetir estas comprobaciones en cada página, se pueden guardar en un archivo, por ejemplo `solo_admin.php`, e incluirlo en la primera línea de cada página del panel con `require 'solo_admin.php';`.

> Ocultar un enlace no protege una página: aunque el menú no muestre el enlace al panel, cualquiera puede escribir la dirección en el navegador. La comprobación tiene que estar en la propia página.

### Práctica 6: usuarios y panel de administración

Amplía la práctica 5 en una nueva carpeta `/var/www/php/practica6`:

1. **Tabla de usuarios:** crea la tabla `usuarios` del apartado 15.2.
2. **Registro:** `registro.php` permite registrarse con nombre, correo y contraseña, guardada con `password_hash`.
3. **Login y logout:** `login.php` y `logout.php`, como en los apartados 15.4 y 15.5.
4. **Menú:** si no hay sesión, muestra los enlaces Iniciar sesión y Registrarse; si la hay, muestra Hola, nombre y Cerrar sesión; si el usuario es administrador, añade un enlace al panel.
5. **Panel de administración:** mueve a una carpeta `admin/` las páginas para añadir y borrar productos de la práctica 5 y protégelas para que solo pueda entrar un administrador.
6. **Comprobaciones:** documenta con capturas que:
   - Un visitante sin sesión que escribe la dirección del panel es enviado al login.
   - Un cliente que escribe la dirección del panel ve el mensaje de acceso denegado.
   - Las contraseñas aparecen cifradas en la tabla `usuarios` (consúltalo con `SELECT * FROM usuarios;`).

## 17. Resumen de seguridad

| Riesgo | Cómo evitarlo |
| --- | --- |
| Que un usuario inyecte código HTML o JavaScript en la página (XSS) | Mostrar los datos del usuario con `htmlspecialchars()` |
| Que un usuario cambie las consultas a la base de datos (inyección SQL) | Usar sentencias preparadas con `prepare()` y `execute()` |
| Que se roben las contraseñas | Guardarlas con `password_hash()` y comprobarlas con `password_verify()` |
| Que alguien entre en páginas privadas escribiendo la dirección | Comprobar la sesión y el rol al principio de cada página, con `exit` tras `header()` |
| Que se suban archivos peligrosos | Comprobar la extensión y el tamaño, y cambiar el nombre del archivo |
| Que los errores muestren información del servidor | Desactivar `display_errors` en producción |
| Que se manipulen datos enviados desde el navegador | Comprobar siempre en PHP todo lo que llega de formularios, URL y cookies |

## 18. Proyecto final: tienda de componentes informáticos

### Descripción

Una empresa de componentes informáticos te contrata para que desarrolles una aplicación web que permita a sus clientes comprar los productos que oferta a través de la web.

El sitio tendrá dos secciones bien diferenciadas: la sección de usuario y la sección de administración.

#### Sección de usuario

- Al entrar en el sitio se accede por defecto a la sección de usuario.
- La página principal muestra un listado de los productos ofertados. De cada producto se muestra una imagen y una breve descripción.
- Al seleccionar un producto se accede a una página con su ficha completa.
- Desde la página principal se pueden buscar productos.
- Los usuarios pueden ir añadiendo productos al carrito de la compra y, finalmente, decidir si realizan el pedido o lo cancelan.

#### Sección de administración

- Para acceder al panel de administración hay que autenticarse, y solo los administradores tienen acceso.
- Desde el panel se pueden crear, editar y borrar productos.
- Desde el panel se puede consultar el listado de los pedidos recibidos a través de la web.

#### Prototipos

Los siguientes prototipos son una primera aproximación: indican qué elementos podrían aparecer en cada página, no cómo deben quedar exactamente.

Página principal:

```text
┌──────────────────────────────────────────────────────────────────┐
│  LOGO  Componentes PC     [ Buscar productos…    ] (Buscar)      │
│        Inicio · Iniciar sesión · Carrito (3)                     │
├──────────────────────────────────────────────────────────────────┤
│  ┌────────────┐   ┌────────────┐   ┌────────────┐                │
│  │  [imagen]  │   │  [imagen]  │   │  [imagen]  │                │
│  │ Disco SSD  │   │ RAM 16 GB  │   │ Monitor 27"│                │
│  │ NVMe 1 TB  │   │ DDR5       │   │ IPS QHD    │                │
│  │  79,90 €   │   │  45,50 €   │   │ 229,00 €   │                │
│  │ (Añadir)   │   │ (Añadir)   │   │ (Añadir)   │                │
│  └────────────┘   └────────────┘   └────────────┘                │
└──────────────────────────────────────────────────────────────────┘
```

Carrito:

```text
┌──────────────────────────────────────────────────────────────────┐
│  Tu carrito                                                      │
│  Producto            Precio     Cantidad    Subtotal             │
│  Disco SSD 1 TB      79,90 €       2        159,80 €   (Quitar)  │
│  Monitor 27"        229,00 €       1        229,00 €   (Quitar)  │
│                                     Total:  388,80 €             │
│                                                                  │
│  (Seguir comprando)   (Cancelar pedido)   (Realizar pedido)      │
└──────────────────────────────────────────────────────────────────┘
```

Acceso al panel de administración:

```text
┌──────────────────────────────┐
│   Panel de administración    │
│   Correo:     [            ] │
│   Contraseña: [            ] │
│               (Entrar)       │
└──────────────────────────────┘
```

Panel de control:

```text
┌───────────────┬──────────────────────────────────────────────────┐
│ Panel         │  Productos                     (+ Nuevo producto)│
│ · Productos   │  ID  Imagen  Nombre          Precio  Acciones    │
│ · Pedidos     │  1   [img]   Disco SSD 1 TB   79,90  Editar Borrar│
│ · Ver tienda  │  2   [img]   RAM 16 GB        45,50  Editar Borrar│
│ · Salir       │  3   [img]   Monitor 27"     229,00  Editar Borrar│
└───────────────┴──────────────────────────────────────────────────┘
```

### Base de datos propuesta

```sql
CREATE DATABASE tienda DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE tienda;

CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    rol VARCHAR(20) NOT NULL DEFAULT 'cliente'
);

CREATE TABLE productos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(150) NOT NULL,
    descripcion TEXT,
    precio DECIMAL(10,2) NOT NULL,
    imagen VARCHAR(255)
);

CREATE TABLE pedidos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    usuario_id INT NOT NULL,
    fecha DATETIME DEFAULT CURRENT_TIMESTAMP,
    total DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);

CREATE TABLE lineas_pedido (
    id INT AUTO_INCREMENT PRIMARY KEY,
    pedido_id INT NOT NULL,
    producto_id INT NOT NULL,
    cantidad INT NOT NULL,
    precio DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (pedido_id) REFERENCES pedidos(id),
    FOREIGN KEY (producto_id) REFERENCES productos(id)
);
```

Cada pedido tiene una o varias líneas, una por producto comprado. En la línea se guarda el precio del momento de la compra, para que el pedido no cambie si más adelante cambia el precio del producto.

### El carrito en la sesión

El carrito se guarda en la sesión como un array cuyas claves son los `id` de los productos y cuyos valores son las cantidades:

```php
<?php
session_start();

// Añadir un producto (llega su id por POST)
$id = $_POST['id'];
if (isset($_SESSION['carrito'][$id])) {
    $_SESSION['carrito'][$id]++;
} else {
    $_SESSION['carrito'][$id] = 1;
}

// Quitar un producto
unset($_SESSION['carrito'][$id]);

// Vaciar el carrito (cancelar el pedido)
unset($_SESSION['carrito']);
```

Para mostrar el carrito, se recorre con `foreach ($_SESSION['carrito'] as $id => $cantidad)` y se consultan en la base de datos el nombre y el precio de cada producto. Los precios se leen siempre de la base de datos, no del formulario, para que nadie pueda cambiarlos.

### Requisitos

#### Parte obligatoria

1. **Entorno:** la tienda está en su propia carpeta (por ejemplo, `/var/www/php/tienda`) y usa su propia base de datos `tienda`.
2. **Catálogo:** la página principal muestra los productos con su imagen, nombre, descripción breve y precio.
3. **Búsqueda:** buscador de productos por nombre.
4. **Ficha de producto:** página con todos los datos del producto y un botón para añadirlo al carrito.
5. **Carrito:** guardado en la sesión. Permite añadir y quitar productos, ver el total y cancelar el pedido (vaciar el carrito).
6. **Pedido:** para realizar el pedido, el cliente debe iniciar sesión. El pedido se guarda en las tablas `pedidos` y `lineas_pedido` y, después, se vacía el carrito.
7. **Usuarios:** registro de clientes e inicio y cierre de sesión, con contraseñas cifradas.
8. **Panel de administración:** solo accesible para administradores. Permite crear, editar y borrar productos (con su imagen) y ver el listado de pedidos.
9. **Seguridad:** `htmlspecialchars` al mostrar datos, sentencias preparadas en las consultas con datos del usuario y comprobación de la sesión y el rol en las páginas privadas.
10. **Presentación:** cabecera y pie comunes incluidos con `include` y una hoja de estilos sencilla.

#### Apartados opcionales

- **A. Mis pedidos:** cada cliente puede ver la lista de sus pedidos.
- **B. Categorías:** los productos se organizan en categorías y se pueden filtrar por categoría.
- **C. Stock:** los productos tienen stock, que se descuenta al hacer un pedido. No se puede comprar un producto agotado.
- **D. Cantidades:** en el carrito se puede cambiar la cantidad de cada producto.

### Entregables

Entrega en la tarea de Moodle:

- **Un documento PDF** con el nombre `Apellidos_Nombre_UD5_Proyecto.pdf` que incluya:
  1. Portada e índice.
  2. Instalación: creación de la base de datos y de la carpeta del proyecto.
  3. Manual de uso con capturas: recorrido por la tienda como visitante, como cliente y como administrador.
  4. Explicación del código más importante: conexión, login, protección del panel, carrito y guardado del pedido.
  5. Comprobaciones de seguridad: un cliente no puede entrar en el panel y las contraseñas están cifradas.
  6. Problemas encontrados y cómo se resolvieron.
  7. Conclusiones.
- **Un archivo `.zip`** con todo el código y la exportación de la base de datos (`sudo mysqldump tienda > tienda.sql`).

### Rúbrica orientativa

| Apartado | Qué se valora |
| --- | --- |
| Base de datos | Tablas correctas y con datos de ejemplo. |
| Sección de usuario | Catálogo, búsqueda y ficha de producto funcionando. |
| Carrito y pedidos | El carrito funciona con la sesión y los pedidos se guardan correctamente. |
| Usuarios | Registro, login y logout funcionando, con contraseñas cifradas. |
| Panel de administración | Solo accesible para administradores; gestión de productos e imágenes; listado de pedidos. |
| Seguridad | Uso de `htmlspecialchars`, sentencias preparadas y control de accesos. |
| Código | Organizado, con archivos comunes (`conexion.php`, cabecera, pie) y comentarios útiles. |
| Documento PDF | Completo, claro, con capturas y bien redactado. |
| Opcionales | Apartados A a D realizados y explicados. |

## 19. Fuentes y documentación

- [Manual oficial de PHP en español](https://www.php.net/manual/es/)
- [Referencia de funciones de PHP](https://www.php.net/manual/es/funcref.php)
- [PHP: formularios](https://www.php.net/manual/es/tutorial.forms.php) y [subida de ficheros](https://www.php.net/manual/es/features.file-upload.php)
- [PHP: PDO](https://www.php.net/manual/es/book.pdo.php)
- [PHP: sesiones](https://www.php.net/manual/es/book.session.php)
- [PHP: hash de contraseñas](https://www.php.net/manual/es/faq.passwords.php)
- [José Juan Sánchez Hernández: Introducción a PHP](https://josejuansanchez.org/iaw/practica-php/index.html) y [Proyecto final en PHP](https://josejuansanchez.org/iaw/proyecto-php/index.html), curso de Implantación de Aplicaciones Web, licencia CC BY-NC-SA 4.0
- [José Juan Sánchez Hernández: CRUD en PHP y MySQL](https://github.com/josejuansanchez/iaw-practica-lamp-docker)
- [Programación web en PHP (mclibre)](https://www.mclibre.org/consultar/php/)
- [W3Schools: PHP Tutorial](https://www.w3schools.com/php/)
- [Bobby Tables: guía para evitar la inyección SQL](https://bobby-tables.com/)
- [Visual Studio Code: desarrollo remoto por SSH](https://code.visualstudio.com/docs/remote/ssh)
