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
  - [Práctica 5: CRUD de productos](#práctica-5-crud-de-productos)
- [14. Sesiones](#14-sesiones)
- [15. Autenticación de usuarios](#15-autenticación-de-usuarios)
- [16. Control de accesos](#16-control-de-accesos)
  - [Práctica 6: registro, login y panel de administración](#práctica-6-registro-login-y-panel-de-administración)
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
- Integrar código PHP en documentos HTML y separar la lógica de la presentación.
- Utilizar correctamente la sintaxis y los elementos del lenguaje: variables, tipos, constantes, operadores y comentarios.
- Emplear estructuras de control, arrays y funciones, tanto integradas como definidas por el usuario.
- Detectar, registrar y gestionar errores y excepciones, distinguiendo la configuración de desarrollo de la de producción.
- Recoger y validar información introducida por el usuario mediante formularios, incluida la subida de ficheros.
- Acceder a una base de datos MySQL de forma segura con sentencias preparadas.
- Mantener el estado entre peticiones mediante cookies y sesiones.
- Implementar la autenticación de usuarios con contraseñas cifradas y el control de accesos basado en roles.
- Aplicar buenas prácticas de seguridad frente a XSS, inyección SQL, CSRF y robo de sesión.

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

### 6.1 Etiquetas de apertura y cierre

El código PHP se escribe entre las etiquetas `<?php` y `?>`. Todo lo que está fuera de ellas se envía al navegador tal cual, sin procesar. Por eso un archivo `.php` puede ser un documento HTML con pequeñas islas de código:

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Mi primera página PHP</title>
</head>
<body>
    <h1>Hola desde HTML</h1>
    <p>Hoy es <?php echo date('d/m/Y'); ?> y son las <?php echo date('H:i'); ?>.</p>
</body>
</html>
```

Si abres el código fuente de la página en el navegador (`Ctrl+U`) verás la fecha ya escrita, sin rastro de PHP: el servidor ha sustituido cada bloque por su salida.

Cuando un archivo contiene solo código PHP, se omite la etiqueta de cierre `?>`. Así se evita que un salto de línea accidental al final del archivo se envíe al navegador, lo que podría romper el envío de cabeceras o cookies.

```php
<?php
echo "¡Hola mundo!";
```

### 6.2 La etiqueta de impresión corta `<?=`

`<?= $variable ?>` equivale a `<?php echo $variable; ?>`. Es más corta y limpia cuando solo hay que mostrar un valor:

```php
<p>Bienvenido, <?= $nombre ?>.</p>
```

### 6.3 Sintaxis alternativa de las estructuras de control

Cuando se mezclan estructuras de control con HTML, las llaves `{ }` se pierden entre las etiquetas. PHP ofrece una sintaxis alternativa: se abre con dos puntos `:` y se cierra con `endif;`, `endforeach;`, `endfor;`, `endwhile;` o `endswitch;`.

```php
<?php if ($usuario_logueado): ?>
    <p>¡Bienvenido!</p>
<?php else: ?>
    <a href="login.php">Iniciar sesión</a>
<?php endif; ?>

<ul>
    <?php for ($i = 1; $i <= 5; $i++): ?>
        <li>Elemento <?= $i ?></li>
    <?php endfor; ?>
</ul>
```

### 6.4 Escapar los datos al mostrarlos: XSS

Cualquier dato que venga de fuera (un formulario, la URL, la base de datos, una API) y se muestre en la página debe escaparse. Si no, un usuario podría introducir como nombre `<script>…</script>` y ese código se ejecutaría en el navegador de quien vea la página. Este ataque se llama XSS (*Cross-Site Scripting*).

La función `htmlspecialchars()` convierte los caracteres especiales de HTML (`<`, `>`, `&`, `"` y `'`) en entidades (`&lt;`, `&gt;`…), de modo que el navegador los muestra como texto en lugar de interpretarlos:

```php
<p>Nombre: <?= htmlspecialchars($nombre) ?></p>
```

Como lo usaremos constantemente, definiremos una función corta en un archivo común (lo veremos en el apartado 10):

```php
function e(?string $texto): string
{
    return htmlspecialchars($texto ?? '', ENT_QUOTES, 'UTF-8');
}
```

```php
<p>Nombre: <?= e($nombre) ?></p>
```

La regla es sencilla: se escapa al mostrar, no al guardar. En la base de datos se guarda el texto original; `e()` se aplica en el momento de escribirlo en el HTML.

### 6.5 Reutilizar partes de la página: `include` y `require`

Todas las páginas de un sitio comparten la cabecera, el menú y el pie. En lugar de copiarlos en cada archivo, se escriben una vez y se incluyen:

```text
/var/www/php/
├── includes/
│   ├── cabecera.php
│   └── pie.php
├── index.php
└── contacto.php
```

`includes/cabecera.php`:

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title><?= $titulo ?? 'Mi sitio' ?></title>
</head>
<body>
<nav>
    <a href="index.php">Inicio</a> |
    <a href="contacto.php">Contacto</a>
</nav>
<main>
```

`includes/pie.php`:

```php
</main>
<footer>
    <p>&copy; <?= date('Y') ?> Mi sitio</p>
</footer>
</body>
</html>
```

`index.php`:

```php
<?php
$titulo = 'Inicio';
require __DIR__ . '/includes/cabecera.php';
?>
<h1>Página de inicio</h1>
<p>Contenido propio de esta página.</p>
<?php require __DIR__ . '/includes/pie.php'; ?>
```

| Sentencia | Si el archivo no existe | Si ya se incluyó antes |
| --- | --- | --- |
| `include` | Aviso (*warning*) y continúa | Lo vuelve a incluir |
| `require` | Error fatal y se detiene | Lo vuelve a incluir |
| `include_once` | Aviso y continúa | No lo incluye otra vez |
| `require_once` | Error fatal y se detiene | No lo incluye otra vez |

Usaremos `require` para las partes imprescindibles de la página y `require_once` para archivos de funciones o de configuración, que no deben cargarse dos veces. La constante `__DIR__` contiene la carpeta del archivo actual, así la ruta funciona sea cual sea la página que incluye.

## 7. Sintaxis y elementos del lenguaje

### 7.1 Instrucciones y comentarios

Cada instrucción termina en punto y coma (`;`). La etiqueta de cierre `?>` implica un punto y coma, así que la última instrucción de un bloque puede omitirlo, aunque es mejor ponerlo siempre.

```php
<?php
echo "¡Hola ";
echo "mundo!";
```

Los comentarios no se ejecutan y sirven para explicar el código a quien lo lea (incluido tu yo del futuro):

```php
<?php
// Comentario de una línea
# También comentario de una línea (estilo de la shell)

/* Comentario de
   varias líneas */

/**
 * Comentario de documentación (DocBlock): describe una función.
 * Los editores lo muestran al pasar el ratón por encima.
 *
 * @param float $base   Precio sin IVA
 * @param float $tipo   Tipo de IVA, por ejemplo 0.21
 * @return float        Precio con IVA
 */
function precio_con_iva(float $base, float $tipo = 0.21): float
{
    return $base * (1 + $tipo);
}
```

Un buen comentario explica por qué se hace algo, no qué hace cada línea, que ya se lee en el código. Los comentarios de PHP no llegan al navegador; los de HTML (`<!-- … -->`), sí: no pongas en ellos nada que no deba ver el usuario.

### 7.2 Variables

Las variables empiezan por `$` seguido de un nombre que comienza por letra o guion bajo. Los nombres distinguen mayúsculas de minúsculas (`$edad` y `$Edad` son variables distintas). No se declaran: se crean al asignarles un valor, y su tipo depende del valor que contienen en cada momento.

```php
<?php
$nombre = "Pepe";
$edad = 30;
$edad = "treinta";   // válido: ahora es una cadena
```

### 7.3 Tipos de datos

| Tipo | Ejemplo | Descripción |
| --- | --- | --- |
| `int` | `42`, `-7`, `0x1A` | Números enteros |
| `float` | `3.14`, `1.5e3` | Números decimales (coma flotante) |
| `string` | `"Hola"`, `'Hola'` | Cadenas de texto |
| `bool` | `true`, `false` | Valores lógicos |
| `array` | `[1, 2, 3]`, `['a' => 1]` | Colecciones de valores (apartado 9) |
| `object` | `new DateTime()` | Instancias de una clase |
| `null` | `null` | Ausencia de valor |

Funciones útiles para trabajar con tipos:

```php
<?php
$precio = "19.99";
var_dump($precio);                 // string(5) "19.99"
var_dump((float) $precio);         // float(19.99)  conversión explícita (cast)
var_dump(is_numeric($precio));     // bool(true)
var_dump(intval("42 manzanas"));   // int(42)
echo gettype($precio);             // string
```

PHP convierte tipos automáticamente cuando hace falta (`"5" + 3` vale `8`). Es cómodo, pero puede dar sorpresas; por eso conviene comparar con `===` (apartado 7.6) y declarar tipos en las funciones (apartado 10).

> Los números decimales tienen errores de redondeo: `0.1 + 0.2` no es exactamente `0.3`. Para mostrar precios usa `number_format($precio, 2, ',', '.')` y, si guardas dinero en la base de datos, usa el tipo `DECIMAL(10,2)`.

### 7.4 Cadenas: comillas simples y dobles

```php
<?php
$producto = "teclado";
$precio = 25;

echo 'El $producto cuesta $precio €';      // El $producto cuesta $precio €
echo "El $producto cuesta $precio €";      // El teclado cuesta 25 €
echo "El {$producto}s cuestan más";        // llaves para delimitar la variable
echo 'Texto ' . $producto . ' concatenado'; // el punto concatena
echo "Línea 1\nLínea 2\t(tabulador)";      // secuencias de escape solo en dobles
```

- **Comillas simples:** el texto se toma literalmente. Solo se interpretan `\'` y `\\`.
- **Comillas dobles:** se sustituyen las variables por su valor y se interpretan secuencias de escape como `\n` (salto de línea), `\t` (tabulador), `\"` o `\$`.

Para textos largos existe la sintaxis heredoc, que se comporta como las comillas dobles:

```php
<?php
$html = <<<HTML
    <div class="producto">
        <h2>$producto</h2>
        <p>Precio: $precio €</p>
    </div>
    HTML;
```

### 7.5 Constantes

Una constante guarda un valor que no puede cambiar durante la ejecución. No llevan `$` y, por convención, se escriben en mayúsculas.

```php
<?php
define('IVA', 0.21);        // con la función define()
const NOMBRE_TIENDA = 'PC Componentes Ejemplo';   // con la palabra clave const

echo 100 * (1 + IVA);       // 121
```

PHP incluye muchas constantes predefinidas, como `PHP_VERSION`, `PHP_EOL` (salto de línea del sistema), `PHP_INT_MAX` y las constantes mágicas, que cambian según dónde se usan: `__FILE__` (ruta del archivo actual), `__DIR__` (su carpeta), `__LINE__` (línea actual) y `__FUNCTION__` (función actual).

### 7.6 Operadores

| Tipo | Operadores | Ejemplo |
| --- | --- | --- |
| Aritméticos | `+ - * / % **` | `7 % 3` vale `1`; `2 ** 3` vale `8` |
| Asignación | `= += -= *= /= .= ??=` | `$total += $precio;` |
| Incremento y decremento | `++ --` | `$i++;` |
| Concatenación | `.` | `"Hola " . $nombre` |
| Comparación | `== != === !== < > <= >= <=>` | `$a === $b` |
| Lógicos | `&&` (y), `or` (o), `!` (no), `xor` | `$edad >= 18 && $acepta` |
| Ternario | `? :` | `$edad >= 18 ? 'adulto' : 'menor'` |
| Fusión de null | `??` | `$_GET['pagina'] ?? 1` |

El operador lógico «o» se escribe habitualmente con dos barras verticales (`$a || $b`); `and` y `or` funcionan igual que `&&` y `||`, pero tienen menos prioridad que la asignación, lo que puede dar resultados inesperados, así que es mejor usar `&&` y `||`.

Tres de ellos merecen atención especial:

- **`==` frente a `===`:** `==` compara valores después de convertir tipos (`"1" == 1` es `true`); `===` compara valor y tipo (`"1" === 1` es `false`). Usa `===` por defecto y evitarás errores sutiles.
- **El operador nave espacial `<=>`:** devuelve `-1`, `0` o `1` según el primer operando sea menor, igual o mayor que el segundo. Se usa para ordenar.
- **El operador de fusión de null `??`:** devuelve el operando de la izquierda si existe y no es `null`, y el de la derecha en caso contrario. Es perfecto para leer datos de formularios que pueden no llegar: `$nombre = $_POST['nombre'] ?? '';`.

### 7.7 Mostrar información: `echo`, `print`, `var_dump` y `print_r`

```php
<?php
$nombre = "Pepe";
$edad = 30;
$nota = 7.5;
$lista = ["Pepe", "María", "Juan"];

echo "Nombre: $nombre<br>";   // echo es una construcción del lenguaje, no una función
print "Edad: $edad<br>";       // como echo, pero solo admite un argumento

var_dump($nota);    // float(7.5)   muestra tipo y valor: ideal para depurar
print_r($lista);    // Array ( [0] => Pepe [1] => María [2] => Juan )
```

`var_dump` y `print_r` son herramientas de depuración, no de presentación. Para ver su salida bien formateada en el navegador, envuélvela en `<pre>`:

```php
echo '<pre>';
print_r($lista);
echo '</pre>';
```

### 7.8 Ámbito de las variables

Una variable definida fuera de cualquier función es global, pero no es visible dentro de las funciones. Cada función tiene su propio ámbito local:

```php
<?php
$iva = 0.21;

function precio_final($base)
{
    // Aquí $iva no existe: daría un aviso "Undefined variable"
    return $base * (1 + $iva);
}
```

La solución correcta es pasar el dato como parámetro (`function precio_final($base, $iva)`) o usar una constante. Existe la palabra clave `global` para acceder a variables globales desde una función, pero hace el código difícil de seguir y conviene evitarla.

### 7.9 Variables superglobales

Son arrays predefinidos que están disponibles en cualquier parte del script, también dentro de las funciones. PHP los rellena en cada petición:

| Superglobal | Contenido |
| --- | --- |
| `$_GET` | Parámetros de la URL (`pagina.php?id=5`) |
| `$_POST` | Datos enviados por un formulario con `method="post"` |
| `$_REQUEST` | Mezcla de `$_GET`, `$_POST` y `$_COOKIE` (mejor no usarla) |
| `$_FILES` | Ficheros subidos con un formulario |
| `$_COOKIE` | Cookies que envía el navegador |
| `$_SESSION` | Datos de la sesión del usuario (apartado 14) |
| `$_SERVER` | Información del servidor y de la petición |
| `$_ENV` | Variables de entorno |
| `$GLOBALS` | Todas las variables globales |

Algunos valores útiles de `$_SERVER`:

| Clave | Ejemplo | Significado |
| --- | --- | --- |
| `SERVER_ADDR` | `10.0.2.15` | IP del servidor |
| `SERVER_NAME` | `localhost` | Nombre del host |
| `SERVER_SOFTWARE` | `Apache/2.4.58 (Ubuntu)` | Software del servidor |
| `REMOTE_ADDR` | `10.0.2.2` | IP del cliente |
| `HTTP_USER_AGENT` | `Mozilla/5.0 (Windows NT 10.0…)` | Navegador del cliente |
| `REQUEST_METHOD` | `GET` o `POST` | Método de la petición |
| `REQUEST_URI` | `/productos.php?id=5` | Ruta pedida |
| `SCRIPT_NAME` | `/productos.php` | Script en ejecución |

> Fíjate en que `REMOTE_ADDR` es `10.0.2.2` y no la IP de tu equipo Windows: la petición llega a la VM a través de la red NAT de VirtualBox (apartado 4.1 de la UD3).

### Práctica 1: primeros scripts

Crea una carpeta `/var/www/php/practica1` y guarda cada ejercicio en un archivo (`ejercicio1.php`, `ejercicio2.php`…). Cada página debe ser un documento HTML válido con su título.

1. Escribe un script que muestre la información de configuración de PHP del servidor con la función [phpinfo](https://www.php.net/manual/es/function.phpinfo.php).
2. Revisa la documentación de la superglobal [$_SERVER](https://www.php.net/manual/es/reserved.variables.server.php) y escribe un script que muestre, en una tabla HTML:
   - La dirección IP del servidor donde se ejecuta el script.
   - El nombre del host del servidor.
   - El software que usa el servidor para servir el script.
   - El agente de usuario (*User Agent*) del navegador que lo solicita.
   - La dirección IP del cliente que lo solicita.
3. Revisa la documentación de las [variables superglobales](https://www.php.net/manual/es/language.variables.superglobals.php) y, con ayuda de [print_r](https://www.php.net/manual/es/function.print-r.php) dentro de `<pre>`, muestra el contenido de cada una. Visita la página añadiendo parámetros a la URL (`ejercicio3.php?nombre=Ana&curso=2`) y comprueba en qué superglobal aparecen.
4. Declara variables de todos los tipos escalares (`int`, `float`, `string`, `bool`) y una constante con `const`. Muestra cada una con `var_dump` y escribe una frase que las combine usando comillas dobles y otra usando concatenación.
5. Escribe un script que compare con `==` y con `===` los pares `0` y `"0"`, `"1"` y `"01"`, `null` y `false`, `"abc"` y `0`, y muestre los resultados en una tabla. Explica en un comentario por qué conviene usar `===`.

Entrega un PDF con una captura de cada ejercicio en el navegador junto a su código fuente como texto.

## 8. Estructuras de control

### 8.1 Condicionales: `if`, `elseif` y `else`

```php
<?php
$a = 10;
$b = 5;

if ($a > $b) {
    echo "a es mayor que b";
} elseif ($a == $b) {
    echo "a es igual que b";
} else {
    echo "a es menor que b";
}
```

Se puede escribir `elseif` o `else if`; en la sintaxis alternativa (apartado 6.3) solo vale `elseif`.

### 8.2 `switch`

Compara una variable con varios valores. Cada caso termina con `break`; si se olvida, la ejecución continúa en el siguiente caso.

```php
<?php
$numero = 2;

switch ($numero) {
    case 1:
        echo "La variable es igual a 1";
        break;
    case 2:
        echo "La variable es igual a 2";
        break;
    default:
        echo "La variable es distinta de 1 y 2";
}
```

### 8.3 `match` (PHP 8)

`match` es una versión moderna de `switch` que devuelve un valor, compara con `===` y no necesita `break`. Si ningún caso coincide y no hay `default`, lanza un error, lo que evita fallos silenciosos.

```php
<?php
$dia = rand(1, 7);

$nombre = match ($dia) {
    1 => 'lunes',
    2 => 'martes',
    3 => 'miércoles',
    4 => 'jueves',
    5 => 'viernes',
    6, 7 => 'fin de semana',
};

echo "Hoy es $nombre";
```

También admite condiciones con `match (true)`:

```php
$calificacion = match (true) {
    $nota < 5 => 'Insuficiente',
    $nota < 6 => 'Suficiente',
    $nota < 7 => 'Bien',
    $nota < 9 => 'Notable',
    default   => 'Sobresaliente',
};
```

### 8.4 Bucles: `while`, `do-while` y `for`

```php
<?php
// while: comprueba la condición ANTES de cada vuelta (puede no ejecutarse nunca)
$i = 1;
while ($i <= 10) {
    echo $i, "<br>";
    $i++;
}

// do-while: comprueba la condición DESPUÉS (se ejecuta al menos una vez)
$i = 1;
do {
    echo $i, "<br>";
    $i++;
} while ($i <= 10);

// for: inicialización; condición; incremento
for ($i = 10; $i >= 1; $i--) {
    echo $i, "<br>";
}
```

| Bucle | Cuándo usarlo |
| --- | --- |
| `for` | Se conoce de antemano el número de vueltas |
| `while` | Se repite mientras se cumpla una condición, sin saber cuántas veces |
| `do-while` | Como `while`, pero el cuerpo debe ejecutarse al menos una vez |
| `foreach` | Recorrer los elementos de un array (apartado 9) |

### 8.5 `break` y `continue`

- **`break`:** sale del bucle inmediatamente.
- **`continue`:** salta al principio de la siguiente vuelta.

```php
<?php
for ($i = 1; $i <= 20; $i++) {
    if ($i % 2 !== 0) {
        continue;      // salta los impares
    }
    if ($i > 10) {
        break;         // termina al pasar de 10
    }
    echo $i, " ";      // 2 4 6 8 10
}
```

### 8.6 Generar HTML con bucles

Los bucles son la herramienta habitual para construir tablas y listas. Fíjate en cómo la sintaxis alternativa mantiene legible la estructura HTML:

```php
<?php $numero = rand(1, 10); ?>
<h2>Tabla de multiplicar del <?= $numero ?></h2>
<table border="1">
    <?php for ($i = 1; $i <= 10; $i++): ?>
        <tr>
            <td><?= $numero ?> × <?= $i ?></td>
            <td><?= $numero * $i ?></td>
        </tr>
    <?php endfor; ?>
</table>
```

## 9. Arrays

Un array almacena varios valores en una sola variable. En PHP son muy flexibles: pueden usar índices numéricos o claves de texto, mezclar tipos y crecer o encoger libremente.

### 9.1 Arrays indexados

```php
<?php
$productos = ["Disco SSD", "Memoria RAM", "Monitor"];   // sintaxis corta
$productos = array("Disco SSD", "Memoria RAM", "Monitor"); // sintaxis clásica

echo $productos[0];          // Disco SSD (los índices empiezan en 0)
$productos[] = "Teclado";    // añade al final
echo count($productos);      // 4

for ($i = 0; $i < count($productos); $i++) {
    echo $productos[$i], "<br>";
}
```

### 9.2 Arrays asociativos

Usan claves de texto en lugar de posiciones:

```php
<?php
$edades = ["Juan" => 25, "María" => 28, "Paco" => 27];
$edades["Lucía"] = 31;       // añade o modifica un elemento

echo $edades["María"];       // 28
```

### 9.3 Recorrer arrays con `foreach`

```php
<?php
foreach ($productos as $producto) {
    echo $producto, "<br>";
}

foreach ($edades as $nombre => $edad) {
    echo "$nombre tiene $edad años<br>";
}
```

### 9.4 Arrays multidimensionales

Un array puede contener otros arrays. Es la forma natural de representar tablas de datos, como las filas que devuelve una base de datos:

```php
<?php
$catalogo = [
    ['id' => 1, 'nombre' => 'Disco SSD 1 TB', 'precio' => 79.90],
    ['id' => 2, 'nombre' => 'Memoria RAM 16 GB', 'precio' => 45.50],
    ['id' => 3, 'nombre' => 'Monitor 27"', 'precio' => 229.00],
];
?>
<table>
    <tr><th>ID</th><th>Producto</th><th>Precio</th></tr>
    <?php foreach ($catalogo as $p): ?>
        <tr>
            <td><?= $p['id'] ?></td>
            <td><?= e($p['nombre']) ?></td>
            <td><?= number_format($p['precio'], 2, ',', '.') ?> €</td>
        </tr>
    <?php endforeach; ?>
</table>
```

### 9.5 Funciones de arrays más usadas

| Función | Qué hace |
| --- | --- |
| `count($a)` | Número de elementos |
| `in_array($valor, $a)` | Comprueba si un valor está en el array |
| `array_key_exists($clave, $a)` / `isset($a[$clave])` | Comprueba si existe una clave |
| `array_search($valor, $a)` | Devuelve la clave de un valor |
| `array_push($a, $v)` / `array_pop($a)` | Añade al final / saca el último |
| `array_sum($a)`, `max($a)`, `min($a)` | Suma, máximo y mínimo |
| `sort` / `rsort` | Ordena los valores de menor a mayor / de mayor a menor (reindexa) |
| `asort` / `arsort` | Ordena por valor manteniendo las claves |
| `ksort` / `krsort` | Ordena por clave |
| `usort($a, $funcion)` | Ordena con una función de comparación propia |
| `array_keys($a)`, `array_values($a)` | Devuelve las claves / los valores |
| `array_map($f, $a)` | Aplica una función a cada elemento |
| `array_filter($a, $f)` | Se queda con los elementos que cumplen una condición |
| `implode(', ', $a)` / `explode(',', $texto)` | Une un array en una cadena / divide una cadena en un array |
| `json_encode($a)` / `json_decode($json, true)` | Convierte a JSON / de JSON a array |

```php
<?php
$temperaturas = [];
for ($i = 0; $i < 10; $i++) {
    $temperaturas[] = rand(1, 30);
}

echo "Valores: " . implode(', ', $temperaturas) . "<br>";
echo "Media: " . round(array_sum($temperaturas) / count($temperaturas), 2) . "<br>";
echo "Máxima: " . max($temperaturas) . " | Mínima: " . min($temperaturas);

// Ordenar un catálogo por precio con el operador <=>
usort($catalogo, fn($a, $b) => $a['precio'] <=> $b['precio']);
```

### Práctica 2: estructuras de control, bucles y arrays

Trabaja en `/var/www/php/practica2`. Para los ejercicios con imágenes de dados usa las de Wikimedia Commons: [1](https://upload.wikimedia.org/wikipedia/commons/1/1b/Dice-1-b.svg), [2](https://upload.wikimedia.org/wikipedia/commons/5/5f/Dice-2-b.svg), [3](https://upload.wikimedia.org/wikipedia/commons/b/b1/Dice-3-b.svg), [4](https://upload.wikimedia.org/wikipedia/commons/f/fd/Dice-4-b.svg), [5](https://upload.wikimedia.org/wikipedia/commons/0/08/Dice-5-b.svg) y [6](https://upload.wikimedia.org/wikipedia/commons/2/26/Dice-6-b.svg).

**Condicionales**

1. Simula el lanzamiento de una moneda al aire y muestra una imagen con la cara o la cruz. Usa la función [rand](https://www.php.net/manual/es/function.rand.php) y la estructura `if - else`.
2. Genera un número aleatorio entre 0 y 10 que simule una nota y muestra la calificación según estos rangos: Insuficiente [0, 5), Suficiente [5, 6), Bien [6, 7), Notable [7, 9) y Sobresaliente [9, 10]. Resuélvelo primero con `if - elseif` y después con `match (true)`.
3. Genera un número aleatorio entre 1 y 7 y muestra a qué día de la semana corresponde (1 es lunes, 2 martes…). Resuélvelo con `switch` y con `match`.
4. Simula el lanzamiento de un dado y muestra la imagen del valor obtenido (de 1 a 6) usando `if - else`.
5. Resuelve el ejercicio anterior usando `switch`.
6. Resuelve el ejercicio anterior sin usar `if`, `switch` ni `match`. Pista: un array con las URL de las imágenes.
7. Simula el lanzamiento de dos dados y muestra las imágenes de ambos y la suma de sus valores.

**Bucles**

8. Muestra los números del 1 al 10 en una tabla de una fila y 10 columnas usando un bucle `for`. Repite el ejercicio con `while` y con `do-while`.
9. Muestra los números del 1 al 10 en una tabla de una columna y 10 filas usando `for`.
10. Muestra en una tabla los números pares entre 1 y 100 usando `for`.
11. Muestra la tabla de multiplicar de un número aleatorio usando `for`.
12. Muestra las tablas de multiplicar del 1 al 10 usando bucles `for` anidados.

**Arrays**

13. Inicializa un array de 10 elementos con valores aleatorios entre 1 y 30 e imprime todos sus valores.
14. Partiendo del ejercicio anterior, calcula y muestra el valor medio.
15. Partiendo del ejercicio 13, busca y muestra el valor máximo sin usar la función `max`.
16. Partiendo del ejercicio 13, busca y muestra el valor mínimo sin usar la función `min`.
17. Sobre un array de 10 temperaturas aleatorias entre 1 y 30, calcula la media, el máximo y el mínimo y muestra todos los valores calculados. Resuélvelo tres veces: con bucles `for`, con `while` y con `do-while`.
18. Ordena el array asociativo `["Antonio" => 31, "María" => 28, "Juan" => 29, "Pepe" => 27]` de forma ascendente por valor, ascendente por clave, descendente por valor y descendente por clave. Usa [asort](https://www.php.net/manual/es/function.asort.php), [ksort](https://www.php.net/manual/es/function.ksort.php), [arsort](https://www.php.net/manual/es/function.arsort.php) y [krsort](https://www.php.net/manual/es/function.krsort.php).
19. Muestra el siguiente array ordenado por clave con el patrón `La capital de ITALIA es ROME`. Usa [strtoupper](https://www.php.net/manual/es/function.strtoupper.php) para pasar a mayúsculas las claves y los valores.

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

20. Convierte el array del ejercicio anterior en JSON con [json_encode](https://www.php.net/manual/es/function.json-encode.php) y muéstralo. Prueba la opción `JSON_PRETTY_PRINT` dentro de un `<pre>`.

## 10. Funciones integradas y de usuario

Una función es un bloque de código con nombre que realiza una tarea y que se puede reutilizar. PHP trae miles de funciones integradas y permite definir las nuestras.

### 10.1 Funciones integradas

No hace falta memorizarlas: la referencia está en el [manual de PHP](https://www.php.net/manual/es/funcref.php), y basta escribir `php.net/nombre_funcion` en el navegador para llegar a su página. Estas son algunas de las más usadas:

| Grupo | Funciones |
| --- | --- |
| Cadenas | `strlen`, `mb_strlen`, `strtoupper`, `strtolower`, `ucfirst`, `trim`, `str_replace`, `str_contains`, `substr`, `str_pad`, `sprintf`, `number_format` |
| Matemáticas | `rand`, `random_int`, `round`, `floor`, `ceil`, `abs`, `max`, `min`, `sqrt`, `pow` |
| Fechas | `date`, `time`, `mktime`, `strtotime`, `checkdate`, la clase `DateTime` |
| Tipos y variables | `isset`, `empty`, `is_numeric`, `is_int`, `intval`, `floatval`, `gettype`, `var_dump` |
| Arrays | Las del apartado 9.5 |
| Seguridad | `htmlspecialchars`, `password_hash`, `password_verify`, `random_bytes`, `bin2hex`, `filter_var` |
| Ficheros | `file_exists`, `file_get_contents`, `file_put_contents`, `fopen`, `move_uploaded_file`, `unlink` |
| HTTP | `header`, `setcookie`, `http_response_code`, `session_start` |

> Las funciones `str…` cuentan bytes, no caracteres: `strlen("Señor")` devuelve 6 porque la ñ ocupa dos bytes en UTF-8. Para textos en español usa sus versiones `mb_…` (`mb_strlen`, `mb_strtoupper`, `mb_substr`), de la extensión `mbstring`.

```php
<?php
echo date('d/m/Y H:i');                       // 18/12/2026 10:30
echo sprintf('%05.2f', 3.14159);              // 03.14
echo number_format(1234.5, 2, ',', '.');      // 1.234,50
echo str_replace('mundo', 'clase', 'Hola mundo'); // Hola clase
echo mb_strtoupper('españa');                 // ESPAÑA
echo random_int(1, 6);                        // número aleatorio seguro entre 1 y 6
```

### 10.2 Funciones de usuario

```php
<?php
function saludar(string $nombre, string $saludo = 'Hola'): string
{
    return "$saludo, $nombre";
}

echo saludar('Ana');               // Hola, Ana
echo saludar('Ana', 'Buenos días'); // Buenos días, Ana
echo saludar(saludo: 'Hey', nombre: 'Luis');  // argumentos con nombre (PHP 8)
```

Elementos de una función:

- **Nombre:** describe lo que hace, con un verbo (`calcular_media`, `mostrar_tabla`). No distingue mayúsculas de minúsculas, pero escríbelo siempre igual.
- **Parámetros:** los datos de entrada. Pueden tener un tipo (`string $nombre`) y un valor por defecto (`$saludo = 'Hola'`); los que tienen valor por defecto van al final.
- **Tipo de retorno:** lo que devuelve (`: string`). Si no devuelve nada, `: void`. Un `?` delante indica que también puede devolver `null` (`: ?array`).
- **`return`:** devuelve el valor y termina la función.

Declarar tipos hace que PHP compruebe los datos y lance un error claro si llega algo inesperado. Para que no haga conversiones automáticas, se activa el modo estricto con una línea al principio de cada archivo:

```php
<?php
declare(strict_types=1);

function doble(int $n): int
{
    return $n * 2;
}

echo doble(4);     // 8
echo doble("4");   // TypeError: en modo estricto no convierte la cadena
```

### 10.3 Paso de parámetros por valor y por referencia

Por defecto, la función recibe una copia del dato: si la modifica, la variable original no cambia. Con `&` delante del parámetro, recibe la variable original:

```php
<?php
function incrementar(int &$n): void
{
    $n++;
}

$contador = 5;
incrementar($contador);
echo $contador;   // 6
```

### 10.4 Funciones anónimas y funciones flecha

Son funciones sin nombre que se guardan en una variable o se pasan como argumento a otra función, algo muy habitual con `usort`, `array_map` o `array_filter`:

```php
<?php
$precios = [10, 25, 8, 40];

$con_iva = array_map(fn($p) => $p * 1.21, $precios);   // función flecha
$caros = array_filter($precios, function ($p) {        // función anónima
    return $p > 20;
});
```

### 10.5 Organizar las funciones en archivos

Las funciones que se usan en varias páginas se agrupan en un archivo y se cargan con `require_once`:

```text
/var/www/php/practica3/
├── funciones.php
└── index.php
```

`funciones.php`:

```php
<?php
declare(strict_types=1);

/** Escapa un texto para mostrarlo en HTML de forma segura. */
function e(?string $texto): string
{
    return htmlspecialchars($texto ?? '', ENT_QUOTES, 'UTF-8');
}

/** Devuelve un array de $n enteros aleatorios entre $min y $max. */
function inicializar_array(int $n, int $min, int $max): array
{
    $resultado = [];
    for ($i = 0; $i < $n; $i++) {
        $resultado[] = random_int($min, $max);
    }
    return $resultado;
}
```

`index.php`:

```php
<?php
declare(strict_types=1);
require_once __DIR__ . '/funciones.php';

$numeros = inicializar_array(10, 1, 30);
echo e(implode(', ', $numeros));
```

### Práctica 3: funciones

Trabaja en `/var/www/php/practica3`. Todas las funciones deben declarar el tipo de sus parámetros y de su valor de retorno, llevar un comentario DocBlock y el archivo debe empezar por `declare(strict_types=1);`.

1. Escribe una función que reciba un número y muestre su tabla de multiplicar en una tabla HTML.
2. Escribe una función que reciba dos parámetros (inicio y fin) y muestre las tablas de multiplicar de todos los números entre ambos. Reutiliza la función del ejercicio anterior.
3. Escribe una función `inicializar_array` que reciba `numero_de_elementos`, `min` y `max` y devuelva un array de enteros aleatorios entre `min` y `max` con ese número de elementos.
4. Escribe una función `calcular_media` que reciba un array y devuelva la media de sus valores.
5. Escribe una función `calcular_maximo` que reciba un array y devuelva su valor máximo.
6. Escribe una función `calcular_minimo` que reciba un array y devuelva su valor mínimo.
7. Escribe una función `imprimir_array` que reciba un array y muestre su contenido en una tabla de dos columnas: la posición y el valor.
8. Crea un archivo `funciones.php` con todas las funciones anteriores y la función `e()`. Escribe un script `index.php` que lo incluya con `require_once` y use cada una de ellas.
9. Escribe una función `formatear_precio(float $precio): string` que devuelva el precio con dos decimales, coma decimal, punto de miles y el símbolo del euro (`1.234,50 €`).
10. Comprueba qué ocurre si llamas a `calcular_media` con un array vacío y modifícala para que no falle (por ejemplo, devolviendo `0.0` o lanzando una excepción, como verás en el apartado 11).

## 11. Gestión de errores

Todo programa falla alguna vez: un archivo que no existe, una base de datos caída, un dato inesperado del usuario. Gestionar los errores significa tres cosas: verlos mientras desarrollamos, registrarlos siempre y no mostrar nunca detalles técnicos al usuario en producción.

### 11.1 Tipos de errores en PHP

| Nivel | Constante | Qué significa | ¿Detiene el script? |
| --- | --- | --- | --- |
| Error de sintaxis | `E_PARSE` | El código está mal escrito (falta un `;`, una llave…) | Sí, ni siquiera empieza |
| Error fatal | `E_ERROR` | Algo imposible de continuar: llamar a una función que no existe, memoria agotada | Sí |
| Aviso | `E_WARNING` | Problema serio pero recuperable: incluir con `include` un archivo que no existe, dividir entre cero en versiones antiguas | No |
| Advertencia menor | `E_NOTICE` | Posible fallo: usar una clave de array que no existe | No |
| Obsoleto | `E_DEPRECATED` | Se usa algo que desaparecerá en futuras versiones | No |

Desde PHP 8, muchos errores que antes eran avisos se lanzan como excepciones (`TypeError`, `ValueError`, `DivisionByZeroError`), que se pueden capturar con `try`/`catch`.

### 11.2 Desarrollo y producción

La configuración de errores se controla con estas directivas de `php.ini` (o, como hicimos en el apartado 4.3, en el host virtual):

| Directiva | Desarrollo | Producción | Para qué sirve |
| --- | --- | --- | --- |
| `error_reporting` | `E_ALL` | `E_ALL` | Qué niveles de error se tienen en cuenta |
| `display_errors` | `On` | `Off` | Mostrar los errores en la página |
| `display_startup_errors` | `On` | `Off` | Mostrar errores del arranque de PHP |
| `log_errors` | `On` | `On` | Guardar los errores en un registro |
| `error_log` | (registro de Apache) | Ruta de un archivo | Dónde se guardan |

En producción `display_errors` debe estar en `Off`: un mensaje de error puede revelar rutas del servidor, nombres de tablas o incluso contraseñas de la base de datos. El usuario debe ver un mensaje genérico y el detalle debe quedar en el registro, donde solo lo lee el administrador.

Ubuntu trae `display_errors = Off` en `/etc/php/8.3/apache2/php.ini`, que es lo correcto para un servidor. Nuestro sitio de prácticas lo activa solo para sí mismo. Puedes comprobar los valores efectivos con un script:

```php
<?php
echo 'display_errors: ', ini_get('display_errors'), '<br>';
echo 'error_reporting: ', error_reporting(), '<br>';
echo 'log_errors: ', ini_get('log_errors');
```

Y ver el registro desde la terminal de la VM:

```bash
sudo tail -n 20 /var/log/apache2/php-error.log
```

### 11.3 Excepciones: `try`, `catch` y `finally`

Una excepción es un objeto que representa un error. Se lanza con `throw` y se captura con `try`/`catch`. Si nadie la captura, el script termina con un error fatal.

```php
<?php
declare(strict_types=1);

function dividir(float $a, float $b): float
{
    if ($b == 0) {
        throw new InvalidArgumentException('No se puede dividir entre cero');
    }
    return $a / $b;
}

try {
    echo dividir(10, 2), '<br>';   // 5
    echo dividir(10, 0), '<br>';   // lanza la excepción: no se ejecuta lo que sigue
    echo 'Esto no se muestra';
} catch (InvalidArgumentException $e) {
    echo 'Error: ', e($e->getMessage());
} finally {
    echo '<br>Este bloque se ejecuta siempre, haya error o no.';
}
```

- **`try`:** el código que puede fallar.
- **`catch (Tipo $e)`:** qué hacer si se lanza una excepción de ese tipo. Puede haber varios `catch` para distintos tipos.
- **`finally`:** opcional; se ejecuta siempre, por ejemplo para cerrar un archivo.

Métodos útiles del objeto excepción: `getMessage()` (mensaje), `getCode()` (código), `getFile()` y `getLine()` (dónde se produjo) y `getTraceAsString()` (pila de llamadas).

En PHP todas las excepciones y errores lanzables implementan la interfaz `Throwable`, que tiene dos ramas: `Exception` (errores de la aplicación: `PDOException`, `InvalidArgumentException`, `RuntimeException`…) y `Error` (errores internos del motor: `TypeError`, `ValueError`, `DivisionByZeroError`…).

### 11.4 Registrar errores y mostrar mensajes amables

El patrón habitual en una aplicación web es registrar el detalle y mostrar al usuario un mensaje genérico:

```php
<?php
try {
    $pdo = new PDO($dsn, $usuario, $clave);
} catch (PDOException $e) {
    error_log('Error de conexión a la BD: ' . $e->getMessage());   // al registro
    http_response_code(500);
    exit('Lo sentimos, el servicio no está disponible. Inténtalo más tarde.');
}
```

Para no repetir `try`/`catch` en todas partes, se puede definir un manejador global que atrape cualquier excepción no capturada:

```php
<?php
set_exception_handler(function (Throwable $e) {
    error_log($e::class . ': ' . $e->getMessage() . ' en ' . $e->getFile() . ':' . $e->getLine());
    http_response_code(500);
    echo '<h1>Se ha producido un error</h1><p>Inténtalo de nuevo más tarde.</p>';
});
```

### 11.5 Errores habituales y cómo resolverlos

| Mensaje | Causa probable | Solución |
| --- | --- | --- |
| Página en blanco | Error fatal con `display_errors = Off` | Revisar el registro de errores de Apache |
| `Parse error: syntax error, unexpected …` | Falta un `;`, una llave o unas comillas | Revisar la línea indicada y la anterior; `php -l archivo.php` |
| `Warning: Undefined variable $x` | Variable no inicializada o fuera de ámbito | Inicializarla o pasarla como parámetro |
| `Warning: Undefined array key "nombre"` | Se lee `$_POST['nombre']` sin que exista | Usar `$_POST['nombre'] ?? ''` |
| `Fatal error: Uncaught Error: Call to undefined function` | Función mal escrita o archivo no incluido | Revisar el nombre y el `require` |
| `Warning: Cannot modify header information - headers already sent` | Se envió HTML (o un espacio) antes de `header()`, `setcookie()` o `session_start()` | Llamarlas antes de cualquier salida; quitar espacios antes de `<?php` y el `?>` final |
| `Failed to open stream: Permission denied` | Apache (`www-data`) no puede leer o escribir el archivo | Revisar propietario y permisos |
| `SQLSTATE[HY000] [1045] Access denied` | Usuario o contraseña de MySQL incorrectos | Revisar la configuración de conexión |

## 12. Mecanismos de introducción de información: formularios

### 12.1 Cómo viajan los datos: GET y POST

Un formulario HTML envía los datos que introduce el usuario a la URL indicada en `action`, con el método indicado en `method`. PHP los recibe en las superglobales `$_GET` o `$_POST`, que son arrays asociativos cuyas claves son los atributos `name` de los campos.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant N as Navegador
    participant S as saludo.php
    U->>N: Escribe "Ana" y pulsa Enviar
    alt method="get"
        N->>S: GET /saludo.php?nombre=Ana
        Note over S: $_GET['nombre'] = "Ana"
    else method="post"
        N->>S: POST /saludo.php (cuerpo: nombre=Ana)
        Note over S: $_POST['nombre'] = "Ana"
    end
    S-->>N: HTML con "Hola, Ana"
```

| | GET | POST |
| --- | --- | --- |
| Dónde van los datos | En la URL (`?nombre=Ana&edad=20`) | En el cuerpo de la petición |
| Visibles | Sí: en la barra de direcciones, el historial y los registros del servidor | No a simple vista (pero no van cifrados sin HTTPS) |
| Tamaño | Limitado (unos pocos miles de caracteres) | Grande (lo limita `post_max_size`) |
| Se puede guardar como marcador o compartir | Sí | No |
| Uso adecuado | Consultar: búsquedas, filtros, paginación, ver un producto (`producto.php?id=5`) | Modificar: altas, ediciones, borrados, login, subida de ficheros |

La regla: GET para leer y POST para cambiar algo. Nunca envíes contraseñas por GET.

### 12.2 Un formulario que se procesa a sí mismo

Lo más habitual es que el mismo script muestre el formulario y procese los datos. El script distingue los dos casos mirando el método de la petición:

```php
<?php
declare(strict_types=1);
require_once __DIR__ . '/funciones.php';

$nombre = '';
$errores = [];

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $nombre = trim($_POST['nombre'] ?? '');

    if ($nombre === '') {
        $errores[] = 'El nombre es obligatorio.';
    } elseif (mb_strlen($nombre) > 50) {
        $errores[] = 'El nombre no puede tener más de 50 caracteres.';
    }
}
?>
<!DOCTYPE html>
<html lang="es">
<head><meta charset="UTF-8"><title>Saludo</title></head>
<body>
    <?php if ($_SERVER['REQUEST_METHOD'] === 'POST' && !$errores): ?>
        <p>¡Hola, <?= e($nombre) ?>!</p>
    <?php endif; ?>

    <?php foreach ($errores as $error): ?>
        <p style="color: red"><?= e($error) ?></p>
    <?php endforeach; ?>

    <form method="post" action="">
        <label for="nombre">Nombre:</label>
        <input type="text" id="nombre" name="nombre" value="<?= e($nombre) ?>" required>
        <button type="submit">Enviar</button>
    </form>
</body>
</html>
```

Fíjate en tres detalles:

- **`$_POST['nombre'] ?? ''`:** evita el aviso si el campo no llega.
- **`value="<?= e($nombre) ?>"`:** si hay errores, el formulario conserva lo que escribió el usuario, y escapado para que no rompa el HTML.
- **`required` en el HTML no basta:** cualquiera puede quitarlo con las herramientas del navegador o enviar la petición con `curl`. La validación que cuenta es la de PHP.

### 12.3 Otros tipos de campos

```php
<form method="post">
    <!-- Lista desplegable -->
    <select name="moneda">
        <option value="eur">Euro</option>
        <option value="usd">Dólar estadounidense</option>
    </select>

    <!-- Botones de opción: llega un único valor -->
    <label><input type="radio" name="envio" value="normal" checked> Normal</label>
    <label><input type="radio" name="envio" value="urgente"> Urgente</label>

    <!-- Casillas múltiples: los corchetes hacen que PHP reciba un array -->
    <label><input type="checkbox" name="extras[]" value="garantia"> Garantía ampliada</label>
    <label><input type="checkbox" name="extras[]" value="montaje"> Montaje</label>

    <!-- Casilla única: solo llega si está marcada -->
    <label><input type="checkbox" name="acepto" value="1"> Acepto las condiciones</label>

    <!-- Campo oculto: el usuario no lo ve, pero puede modificarlo -->
    <input type="hidden" name="id" value="42">

    <button type="submit">Enviar</button>
</form>
```

```php
<?php
$moneda = $_POST['moneda'] ?? 'eur';
$extras = $_POST['extras'] ?? [];          // array con los valores marcados
$acepto = isset($_POST['acepto']);          // true si se marcó

// Comprobar que el valor está entre los permitidos (lista blanca)
if (!in_array($moneda, ['eur', 'usd'], true)) {
    $errores[] = 'Moneda no válida.';
}
```

Nunca confíes en que el valor de un `select`, un `radio` o un campo oculto sea uno de los que pusiste en el HTML: el usuario puede enviar cualquier cosa. Compruébalo siempre con una lista de valores permitidos.

### 12.4 Validar y sanear los datos

- **Validar** es comprobar que el dato cumple las reglas (obligatorio, número entre 1 y 20, correo con formato correcto…). Si no las cumple, se rechaza y se informa al usuario.
- **Sanear** es limpiar el dato (quitar espacios con `trim`, convertir a entero…).
- **Escapar** es prepararlo para el lugar donde se va a usar: `htmlspecialchars` para HTML, sentencias preparadas para SQL (apartado 13).

La función `filter_var` y su variante `filter_input`, que lee directamente de `$_GET` o `$_POST`, resuelven las validaciones más comunes:

```php
<?php
$email = filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL);
$cantidad = filter_input(INPUT_POST, 'cantidad', FILTER_VALIDATE_INT, [
    'options' => ['min_range' => 1, 'max_range' => 20],
]);
$precio = filter_input(INPUT_POST, 'precio', FILTER_VALIDATE_FLOAT);
$web = filter_input(INPUT_POST, 'web', FILTER_VALIDATE_URL);

// Devuelven false si el dato no es válido y null si no se envió
if (!$email) {
    $errores[] = 'Introduce un correo electrónico válido.';
}
if ($cantidad === false || $cantidad === null) {
    $errores[] = 'La cantidad debe ser un número entre 1 y 20.';
}
```

### 12.5 Patrón PRG: Post/Redirect/Get

Si tras enviar un formulario por POST el usuario recarga la página, el navegador vuelve a enviar los datos: un pedido podría registrarse dos veces. Para evitarlo, después de procesar un POST con éxito se redirige a otra página con `header('Location: …')`:

```php
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST' && !$errores) {
    // ... guardar los datos ...
    header('Location: gracias.php');
    exit;   // imprescindible: header() no detiene el script
}
```

```mermaid
sequenceDiagram
    participant N as Navegador
    participant S as Servidor
    N->>S: POST /pedido.php (datos)
    S->>S: guarda el pedido
    S-->>N: 303 See Other, Location: gracias.php
    N->>S: GET /gracias.php
    S-->>N: 200 OK "Pedido recibido"
    Note over N: Recargar ahora repite el GET,<br/>no el pedido
```

Como cualquier cabecera, `header()` debe llamarse antes de enviar cualquier salida al navegador, incluido un espacio o una línea en blanco antes de `<?php`.

### 12.6 Subida de ficheros

Para enviar ficheros, el formulario necesita `method="post"` y `enctype="multipart/form-data"`:

```php
<form method="post" enctype="multipart/form-data">
    <label for="imagen">Imagen (JPG, PNG o WebP, máx. 2 MB):</label>
    <input type="file" id="imagen" name="imagen" accept="image/jpeg,image/png,image/webp">
    <button type="submit">Subir</button>
</form>
```

PHP guarda el fichero en una carpeta temporal y deja su información en `$_FILES['imagen']`:

| Clave | Contenido |
| --- | --- |
| `name` | Nombre original del archivo en el equipo del usuario |
| `type` | Tipo MIME que declara el navegador (no es de fiar) |
| `tmp_name` | Ruta temporal en el servidor |
| `error` | Código de error (`UPLOAD_ERR_OK` vale `0` si todo fue bien) |
| `size` | Tamaño en bytes |

Si el script no mueve el fichero a otra carpeta con `move_uploaded_file()`, PHP lo borra al terminar. Una subida de ficheros mal hecha es una de las vías de ataque más peligrosas: si alguien consigue subir un `.php` a una carpeta pública, puede ejecutar código en tu servidor. Por eso hay que comprobar el tipo real del contenido, limitar el tamaño y generar un nombre nuevo:

```php
<?php
declare(strict_types=1);
require_once __DIR__ . '/funciones.php';

const TAM_MAXIMO = 2 * 1024 * 1024;   // 2 MB
const TIPOS_PERMITIDOS = [
    'image/jpeg' => 'jpg',
    'image/png'  => 'png',
    'image/webp' => 'webp',
];

$mensaje = '';

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $fichero = $_FILES['imagen'] ?? null;

    if (!$fichero || $fichero['error'] !== UPLOAD_ERR_OK) {
        $mensaje = 'No se ha recibido ningún fichero o se ha producido un error al subirlo.';
    } elseif ($fichero['size'] > TAM_MAXIMO) {
        $mensaje = 'El fichero supera los 2 MB.';
    } else {
        // Tipo REAL según el contenido, no según la extensión ni lo que diga el navegador
        $tipo = (new finfo(FILEINFO_MIME_TYPE))->file($fichero['tmp_name']);

        if (!isset(TIPOS_PERMITIDOS[$tipo])) {
            $mensaje = 'Solo se permiten imágenes JPG, PNG o WebP.';
        } else {
            // Nombre aleatorio: evita sobrescribir archivos y nombres maliciosos
            $nombre = bin2hex(random_bytes(16)) . '.' . TIPOS_PERMITIDOS[$tipo];
            $destino = __DIR__ . '/subidas/' . $nombre;

            if (move_uploaded_file($fichero['tmp_name'], $destino)) {
                $mensaje = 'Imagen subida correctamente.';
            } else {
                $mensaje = 'No se pudo guardar la imagen.';
            }
        }
    }
}
?>
<p><?= e($mensaje) ?></p>
<?php if (isset($nombre) && str_starts_with($mensaje, 'Imagen subida')): ?>
    <img src="subidas/<?= e($nombre) ?>" alt="Imagen subida" width="300">
<?php endif; ?>
```

La carpeta de destino debe existir y Apache debe poder escribir en ella. Además, conviene impedir que se ejecute PHP dentro de ella por si algo se cuela:

```bash
mkdir -p /var/www/php/practica4/subidas
sudo chown www-data:www-data /var/www/php/practica4/subidas
sudo chmod 775 /var/www/php/practica4/subidas
```

`/var/www/php/practica4/subidas/.htaccess`:

```apache
# No ejecutar PHP en la carpeta de subidas
<FilesMatch "\.(php|phar|phtml)$">
    Require all denied
</FilesMatch>
php_flag engine off
```

El tamaño máximo también lo limitan `upload_max_filesize` y `post_max_size` en `php.ini` (los ampliamos en la UD2 a 100 MB). Si el fichero supera esos límites, `$_FILES` llega con un código de error o directamente vacío.

### Práctica 4: formularios y subida de ficheros

Trabaja en `/var/www/php/practica4`. En todos los ejercicios valida los datos en el servidor, conserva los valores introducidos cuando haya errores y escapa toda la salida con `e()`.

1. Escribe un script que muestre un formulario con un campo de texto y lo envíe con el método GET. El mismo script recibirá el dato y lo mostrará. Usa [$_GET](https://www.php.net/manual/es/reserved.variables.get.php) y [empty](https://www.php.net/manual/es/function.empty.php). Observa la URL tras enviar.
2. Repite el ejercicio anterior con el método POST usando [$_POST](https://www.php.net/manual/es/reserved.variables.post.php). Observa la petición en la pestaña Red de las herramientas del navegador.
3. Escribe un formulario que permita introducir un número y muestre su tabla de multiplicar. Valida que sea un entero entre 1 y 100 con `filter_input`.
4. Escribe un formulario que permita elegir el número de monedas que se desean lanzar (de 1 a 20) y el tipo de moneda (dólar estadounidense, euro, yen japonés, libra esterlina y franco suizo), y muestre el resultado con imágenes de cara o cruz, con un comportamiento similar al de [random.org/coins](https://www.random.org/coins/). Usa un `<select>` y comprueba que la moneda recibida está en la lista de permitidas.
5. Escribe un script que genere un array de temperaturas aleatorias entre 1 y 30, cuyo número de elementos se indique en un formulario, y muestre el listado ordenado de mayor a menor y de menor a mayor. Usa [sort](https://www.php.net/manual/es/function.sort.php) y [rsort](https://www.php.net/manual/es/function.rsort.php).
6. Crea un formulario de contacto con nombre, correo, asunto (`select`), mensaje y la casilla «Acepto la política de privacidad». Valida todos los campos, muestra todos los errores juntos encima del formulario y, si todo es correcto, guarda el mensaje al final de un archivo `mensajes.txt` (fuera de la carpeta pública o protegido con `.htaccess`) con `file_put_contents(…, FILE_APPEND)` y aplica el patrón PRG para mostrar una página de agradecimiento.
7. Escribe un script que mediante un formulario permita subir solo imágenes (JPG, PNG o WebP de hasta 2 MB), las guarde con un nombre aleatorio en `subidas/` y muestre una galería con todas las imágenes subidas. Consulta la documentación sobre [subida de ficheros](https://www.php.net/manual/es/features.file-upload.php). Comprueba que al intentar subir un archivo `.php` renombrado como `.jpg` el script lo rechaza.
8. Escribe un formulario que pida una ciudad y muestre la previsión meteorológica usando la [API de OpenWeatherMap](https://openweathermap.org/api) (requiere registrarse para obtener una clave gratuita). Obtén los datos con `file_get_contents` y conviértelos con [json_decode](https://www.php.net/manual/es/function.json-decode.php). Gestiona con un mensaje amable el caso de que la ciudad no exista o la API no responda.

## 13. Acceso a bases de datos

Las aplicaciones web guardan sus datos en una base de datos. PHP dispone de dos extensiones para trabajar con MySQL y MariaDB:

- **MySQLi** (*MySQL Improved*): específica de MySQL. Permite trabajar con funciones (estilo procedimental) o con objetos.
- **PDO** (*PHP Data Objects*): una interfaz común para muchos sistemas gestores (MySQL, PostgreSQL, SQLite, SQL Server…). Si algún día cambias de base de datos, casi todo el código sirve. Gestiona los errores con excepciones y admite parámetros con nombre.

Usaremos PDO, que es la opción recomendada por la mayoría de desarrolladores profesionales, y veremos también un ejemplo con MySQLi para que puedas reconocerlo.

### 13.1 Crear la base de datos y su usuario

Igual que hicimos para WordPress en la UD3, cada aplicación tiene su base de datos y su usuario, con permisos solo sobre ella:

```bash
sudo mysql
```

```sql
CREATE DATABASE ud5 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'ud5user'@'localhost' IDENTIFIED BY 'Cambia_Esta_Clave_2026!';
GRANT SELECT, INSERT, UPDATE, DELETE ON ud5.* TO 'ud5user'@'localhost';
FLUSH PRIVILEGES;

USE ud5;

CREATE TABLE productos (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    descripcion TEXT,
    precio DECIMAL(10,2) NOT NULL,
    stock INT UNSIGNED NOT NULL DEFAULT 0,
    creado TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO productos (nombre, descripcion, precio, stock) VALUES
('Disco SSD 1 TB', 'Unidad NVMe PCIe 4.0', 79.90, 15),
('Memoria RAM 16 GB', 'DDR5 a 5600 MHz', 45.50, 30),
('Monitor 27"', 'Panel IPS 2560x1440', 229.00, 8),
('Teclado mecánico', 'Interruptores rojos, distribución española', 59.99, 20);
EXIT;
```

Observa que el usuario solo tiene permisos para leer y modificar datos (`SELECT`, `INSERT`, `UPDATE`, `DELETE`), no para borrar tablas ni cambiar la estructura: es el principio de mínimo privilegio. Si alguien consiguiera ejecutar SQL a través de la aplicación, el daño sería menor.

### 13.2 Separar la configuración

Los datos de conexión no se escriben en cada página: van en un único archivo de configuración. Mejor aún si ese archivo está fuera de la carpeta pública, para que nunca pueda descargarse aunque Apache dejara de interpretar PHP por un error de configuración:

```bash
sudo mkdir -p /var/www/config
sudo chown usuario:www-data /var/www/config
sudo chmod 2750 /var/www/config
```

Como en la carpeta del sitio, el bit `2` hace que los archivos que crees dentro pertenezcan al grupo `www-data`, de modo que Apache pueda leerlos. Tras crear el archivo de configuración, quita el permiso de lectura al resto de usuarios del sistema con `chmod 640 /var/www/config/ud5.php`.

`/var/www/config/ud5.php`:

```php
<?php
return [
    'db_host' => 'localhost',
    'db_name' => 'ud5',
    'db_user' => 'ud5user',
    'db_pass' => 'Cambia_Esta_Clave_2026!',
];
```

Este archivo no debe subirse nunca a un repositorio público como GitHub. Si usas Git, añádelo a `.gitignore` y comparte en su lugar una copia de ejemplo sin contraseñas.

### 13.3 Conectar con PDO

Creamos una función que abre la conexión una sola vez y la reutiliza. La guardamos en `/var/www/php/practica5/bd.php`:

```php
<?php
declare(strict_types=1);

function conectar(): PDO
{
    static $pdo = null;          // se conserva entre llamadas: una sola conexión
    if ($pdo !== null) {
        return $pdo;
    }

    $config = require '/var/www/config/ud5.php';
    $dsn = "mysql:host={$config['db_host']};dbname={$config['db_name']};charset=utf8mb4";

    try {
        $pdo = new PDO($dsn, $config['db_user'], $config['db_pass'], [
            PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,  // errores como excepciones
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,        // filas como arrays asociativos
            PDO::ATTR_EMULATE_PREPARES   => false,                   // sentencias preparadas reales
        ]);
    } catch (PDOException $e) {
        error_log('Error de conexión: ' . $e->getMessage());
        http_response_code(500);
        exit('Error de conexión con la base de datos.');
    }

    return $pdo;
}
```

El DSN (*Data Source Name*) indica el tipo de base de datos, el servidor, el nombre de la base de datos y la codificación. Usa siempre `utf8mb4`, que admite todos los caracteres, incluidos los emojis.

### 13.4 La inyección SQL

Imagina que buscas productos concatenando lo que escribe el usuario dentro de la consulta:

```php
// ¡NUNCA HAGAS ESTO!
$sql = "SELECT * FROM productos WHERE nombre = '" . $_GET['nombre'] . "'";
```

Si el usuario escribe `' OR '1'='1`, la consulta queda así:

```sql
SELECT * FROM productos WHERE nombre = '' OR '1'='1'
```

La condición siempre es verdadera y la consulta devuelve todos los productos. Con un formulario de login, el mismo truco permitiría entrar sin contraseña; con otras variantes se pueden leer tablas enteras o borrar datos. Es la inyección SQL, uno de los ataques más antiguos y todavía de los más frecuentes (puedes ver la famosa tira cómica en [bobby-tables.com](https://bobby-tables.com/)).

La solución son las sentencias preparadas: la consulta se envía a la base de datos con marcadores (`?` o `:nombre`) y los datos se envían aparte. La base de datos nunca confunde los datos con el código SQL, escriba lo que escriba el usuario.

### 13.5 Consultas con PDO

**Consultar varias filas.** Si la consulta no lleva datos externos, basta con `query()`:

```php
<?php
require_once __DIR__ . '/bd.php';

$productos = conectar()->query('SELECT id, nombre, precio FROM productos ORDER BY nombre')->fetchAll();

foreach ($productos as $p) {
    echo e($p['nombre']), ': ', $p['precio'], ' €<br>';
}
```

**Consultar con parámetros.** Siempre con `prepare()` y `execute()`:

```php
<?php
$id = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);

$stmt = conectar()->prepare('SELECT * FROM productos WHERE id = :id');
$stmt->execute(['id' => $id]);
$producto = $stmt->fetch();      // una fila o false si no existe

if (!$producto) {
    http_response_code(404);
    exit('Producto no encontrado.');
}
```

**Buscar con `LIKE`.** Los comodines `%` van en el dato, no en la consulta:

```php
<?php
$texto = trim($_GET['q'] ?? '');
$stmt = conectar()->prepare('SELECT * FROM productos WHERE nombre LIKE :texto');
$stmt->execute(['texto' => "%$texto%"]);
$resultados = $stmt->fetchAll();
```

**Insertar, modificar y borrar:**

```php
<?php
$pdo = conectar();

// Insertar
$stmt = $pdo->prepare('INSERT INTO productos (nombre, descripcion, precio, stock)
                       VALUES (:nombre, :descripcion, :precio, :stock)');
$stmt->execute([
    'nombre'      => $nombre,
    'descripcion' => $descripcion,
    'precio'      => $precio,
    'stock'       => $stock,
]);
$nuevo_id = $pdo->lastInsertId();

// Modificar
$stmt = $pdo->prepare('UPDATE productos SET precio = :precio WHERE id = :id');
$stmt->execute(['precio' => $precio, 'id' => $id]);
echo $stmt->rowCount(), ' fila(s) modificada(s)';

// Borrar
$stmt = $pdo->prepare('DELETE FROM productos WHERE id = :id');
$stmt->execute(['id' => $id]);
```

| Método | Para qué sirve |
| --- | --- |
| `$pdo->query($sql)` | Ejecutar una consulta sin datos externos |
| `$pdo->prepare($sql)` | Preparar una consulta con marcadores |
| `$stmt->execute($datos)` | Ejecutarla con los valores de los marcadores |
| `$stmt->fetch()` | Obtener la siguiente fila (o `false`) |
| `$stmt->fetchAll()` | Obtener todas las filas en un array |
| `$stmt->fetchColumn()` | Obtener el valor de la primera columna (útil con `COUNT(*)`) |
| `$stmt->rowCount()` | Filas afectadas por un `INSERT`, `UPDATE` o `DELETE` |
| `$pdo->lastInsertId()` | ID generado por el último `INSERT` |
| `$pdo->beginTransaction()`, `commit()`, `rollBack()` | Transacciones: varias operaciones que se hacen todas o ninguna |

> MySQL devuelve las columnas `DECIMAL` como cadenas (`"79.90"`) para no perder precisión. Las operaciones aritméticas funcionan igual, pero si pasas el valor a una función que declara un parámetro `float` en un archivo con `declare(strict_types=1)`, PHP lanzará un `TypeError`. Conviértelo antes: `formatear_precio((float) $p['precio'])`.

### 13.6 Transacciones

Cuando varias operaciones deben hacerse juntas, como registrar un pedido y sus líneas y descontar el stock, se agrupan en una transacción. Si algo falla, `rollBack()` deshace todo lo hecho desde `beginTransaction()`:

```php
<?php
$pdo = conectar();
try {
    $pdo->beginTransaction();
    $pdo->prepare('INSERT INTO pedidos (usuario_id, total) VALUES (?, ?)')
        ->execute([$usuario_id, $total]);
    $pedido_id = $pdo->lastInsertId();
    // ... insertar las líneas del pedido y actualizar el stock ...
    $pdo->commit();
} catch (Throwable $e) {
    $pdo->rollBack();
    error_log($e->getMessage());
    exit('No se pudo completar el pedido.');
}
```

Las tablas deben usar el motor InnoDB, que es el predeterminado en MySQL 8.

### 13.7 El mismo ejemplo con MySQLi

Para que reconozcas este estilo, que encontrarás en muchos tutoriales y aplicaciones antiguas:

```php
<?php
$conexion = new mysqli('localhost', 'ud5user', 'Cambia_Esta_Clave_2026!', 'ud5');
$conexion->set_charset('utf8mb4');

$stmt = $conexion->prepare('SELECT nombre, precio FROM productos WHERE id = ?');
$stmt->bind_param('i', $id);     // "i": entero; "s": cadena; "d": decimal
$stmt->execute();
$resultado = $stmt->get_result();

while ($fila = $resultado->fetch_assoc()) {
    echo e($fila['nombre']), ': ', $fila['precio'], ' €<br>';
}
$conexion->close();
```

### Práctica 5: CRUD de productos

Un CRUD (*Create, Read, Update, Delete*) es la aplicación básica que permite crear, consultar, modificar y borrar los registros de una tabla. Desarrolla en `/var/www/php/practica5` un CRUD sobre la tabla `productos` de la base de datos `ud5`:

```text
practica5/
├── bd.php            conexión (apartado 13.3)
├── funciones.php     e(), formatear_precio()…
├── includes/
│   ├── cabecera.php
│   └── pie.php
├── index.php         listado de productos (Read)
├── ver.php           ficha de un producto: ver.php?id=3
├── nuevo.php         formulario de alta (Create)
├── editar.php        formulario de edición: editar.php?id=3 (Update)
└── borrar.php        borrado (Delete), recibe el id por POST
```

1. **Consulta:** `index.php` muestra todos los productos en una tabla, con enlaces a Ver, Editar y Borrar en cada fila. Añade un buscador por nombre (formulario GET) y la posibilidad de ordenar por nombre o por precio haciendo clic en la cabecera de la columna. Valida el campo de ordenación contra una lista blanca: los nombres de columna no se pueden pasar como parámetro de una sentencia preparada.
2. **Ficha:** `ver.php?id=…` muestra todos los datos de un producto. Si el `id` no es un entero o no existe, responde con un código 404 y un mensaje.
3. **Inserción:** `nuevo.php` muestra un formulario con validación (nombre obligatorio y de hasta 100 caracteres, precio decimal mayor que 0, stock entero mayor o igual que 0). Al guardar, redirige al listado con el patrón PRG.
4. **Edición:** `editar.php?id=…` muestra el formulario relleno con los datos actuales y los actualiza al enviarlo.
5. **Borrado:** cada fila del listado tiene un pequeño formulario POST con un botón Borrar que envía el `id` a `borrar.php` y pide confirmación con `onclick="return confirm('¿Seguro?')"`. Nunca borres mediante un enlace GET (`borrar.php?id=3`): los navegadores, los buscadores o las herramientas de previsualización pueden seguir los enlaces sin que nadie haga clic.
6. **Imagen:** añade a la tabla la columna `imagen VARCHAR(255)` y permite subir una imagen al crear o editar un producto, reutilizando el código seguro del apartado 12.6. El listado mostrará una miniatura.
7. **Prueba de seguridad:** intenta una inyección SQL en el buscador (`' OR '1'='1`) y un XSS creando un producto llamado `<script>alert('XSS')</script>`. Documenta con capturas que ninguno de los dos ataques funciona y explica por qué.

Como referencia, puedes consultar los ejemplos de José Juan Sánchez: [CRUD en PHP y MySQL](https://github.com/josejuansanchez/iaw-practica-lamp-docker) y [CRUD con sistema de login](https://github.com/josejuansanchez/iaw-practica-lamp-login-docker).

## 14. Sesiones

### 14.1 HTTP no tiene memoria

HTTP es un protocolo sin estado: cada petición es independiente y el servidor no sabe si dos peticiones vienen de la misma persona. Sin embargo, una tienda necesita recordar qué hay en el carrito y una intranet, quién ha iniciado sesión. Para mantener ese estado entre peticiones se usan las cookies y las sesiones.

### 14.2 Cookies

Una cookie es un pequeño dato que el servidor pide al navegador que guarde y que el navegador devuelve en cada petición posterior a ese sitio. Se crea con `setcookie()`, siempre antes de enviar cualquier salida, y se lee en `$_COOKIE`:

```php
<?php
// Guardar la preferencia de tema durante 30 días
if (isset($_GET['tema']) && in_array($_GET['tema'], ['claro', 'oscuro'], true)) {
    setcookie('tema', $_GET['tema'], [
        'expires'  => time() + 30 * 24 * 60 * 60,
        'path'     => '/',
        'httponly' => true,      // JavaScript no puede leerla
        'samesite' => 'Lax',     // no se envía en peticiones POST desde otros sitios
    ]);
    header('Location: ' . $_SERVER['SCRIPT_NAME']);
    exit;
}

$tema = $_COOKIE['tema'] ?? 'claro';
?>
<body class="<?= e($tema) ?>">
    <a href="?tema=claro">Tema claro</a> | <a href="?tema=oscuro">Tema oscuro</a>
</body>
```

Para borrar una cookie se vuelve a enviar con una fecha de caducidad pasada: `setcookie('tema', '', time() - 3600, '/');`.

Las cookies se guardan en el equipo del usuario, que puede verlas y modificarlas (pestaña Aplicación o Almacenamiento de las herramientas del navegador). Sirven para preferencias sin importancia, nunca para guardar datos de los que dependa la seguridad, como el rol del usuario o el precio de un producto.

### 14.3 Cómo funcionan las sesiones

Una sesión guarda los datos en el servidor. Al navegador solo se le entrega un identificador aleatorio, el ID de sesión, en una cookie llamada `PHPSESSID`. En cada petición, PHP usa ese identificador para recuperar los datos de ese usuario.

```mermaid
sequenceDiagram
    participant N as Navegador
    participant P as PHP
    participant F as Almacén de sesiones<br/>(/var/lib/php/sessions)
    N->>P: GET /index.php (sin cookie)
    P->>F: crea sess_a1b2c3… vacío
    P-->>N: Set-Cookie: PHPSESSID=a1b2c3…
    N->>P: GET /carrito.php<br/>Cookie: PHPSESSID=a1b2c3…
    P->>F: lee sess_a1b2c3…
    F-->>P: $_SESSION = ['carrito' => …]
    P-->>N: HTML con el carrito
```

| | Cookies | Sesiones |
| --- | --- | --- |
| Dónde se guardan los datos | En el navegador | En el servidor |
| Quién puede modificarlos | El usuario | Solo el código PHP |
| Tamaño | Unos 4 KB por cookie | Sin límite práctico |
| Duración | La que se indique en `expires` | Hasta cerrar el navegador o caducar por inactividad |
| Uso típico | Preferencias, recordar el idioma | Usuario conectado, carrito, mensajes entre páginas |

Puedes ver los ficheros de sesión en la VM con `sudo ls -l /var/lib/php/sessions/`. Ubuntu los borra periódicamente con una tarea programada.

### 14.4 Trabajar con sesiones

```php
<?php
session_start();                     // siempre al principio, antes de cualquier salida

$_SESSION['visitas'] = ($_SESSION['visitas'] ?? 0) + 1;    // escribir
echo "Has visitado esta página {$_SESSION['visitas']} veces";  // leer

unset($_SESSION['visitas']);         // borrar un dato concreto
```

| Función | Para qué sirve |
| --- | --- |
| `session_start()` | Inicia la sesión o recupera la existente. Debe llamarse en cada página que use `$_SESSION` |
| `session_regenerate_id(true)` | Cambia el ID de sesión y borra el anterior. Se usa al iniciar sesión |
| `session_destroy()` | Destruye los datos de la sesión en el servidor |
| `session_set_cookie_params([...])` | Configura la cookie de sesión (antes de `session_start`) |
| `session_status()` | Indica si la sesión ya está iniciada (`PHP_SESSION_ACTIVE`) |

### 14.5 Ejemplo: carrito de la compra

```php
<?php
// carrito.php
declare(strict_types=1);
session_start();
require_once __DIR__ . '/bd.php';
require_once __DIR__ . '/funciones.php';

$_SESSION['carrito'] ??= [];        // [id_producto => cantidad]

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $id = filter_input(INPUT_POST, 'id', FILTER_VALIDATE_INT);
    $accion = $_POST['accion'] ?? '';

    if ($id && $accion === 'añadir') {
        $_SESSION['carrito'][$id] = ($_SESSION['carrito'][$id] ?? 0) + 1;
    } elseif ($id && $accion === 'quitar') {
        unset($_SESSION['carrito'][$id]);
    } elseif ($accion === 'vaciar') {
        $_SESSION['carrito'] = [];
    }
    header('Location: carrito.php');
    exit;
}

// Los precios se leen SIEMPRE de la base de datos, nunca de la sesión ni del formulario
$lineas = [];
$total = 0;
if ($_SESSION['carrito']) {
    $ids = array_keys($_SESSION['carrito']);
    $marcadores = implode(',', array_fill(0, count($ids), '?'));
    $stmt = conectar()->prepare("SELECT id, nombre, precio FROM productos WHERE id IN ($marcadores)");
    $stmt->execute($ids);
    foreach ($stmt as $p) {
        $cantidad = $_SESSION['carrito'][$p['id']];
        $subtotal = $p['precio'] * $cantidad;
        $total += $subtotal;
        $lineas[] = $p + ['cantidad' => $cantidad, 'subtotal' => $subtotal];
    }
}
```

En el carrito solo se guardan identificadores y cantidades. El precio se consulta en la base de datos en el momento de mostrarlo o de confirmar el pedido: si se guardara en un campo oculto del formulario, cualquiera podría comprar un monitor por un céntimo.

### 14.6 Mensajes flash

Un mensaje flash es un aviso que se guarda en la sesión para mostrarlo una sola vez en la siguiente página, algo muy útil junto con el patrón PRG («Producto guardado correctamente»):

```php
<?php
function flash(string $mensaje): void
{
    $_SESSION['flash'][] = $mensaje;
}

function mostrar_flash(): void
{
    foreach ($_SESSION['flash'] ?? [] as $mensaje) {
        echo '<p class="aviso">' . e($mensaje) . '</p>';
    }
    unset($_SESSION['flash']);
}
```

### 14.7 Seguridad de las sesiones

Quien conozca el ID de sesión de otra persona puede hacerse pasar por ella: basta con poner esa cookie en su navegador. Este ataque se llama secuestro de sesión (*session hijacking*). Para dificultarlo:

- **Usar HTTPS** en todo el sitio y marcar la cookie como `secure`, para que no viaje en claro.
- **Marcar la cookie como `httponly`**, para que un posible XSS no pueda leerla con JavaScript.
- **Usar `samesite=Lax`** (o `Strict`), para que no se envíe en peticiones POST iniciadas desde otros sitios.
- **Regenerar el ID al iniciar sesión** con `session_regenerate_id(true)`. Así se evita la fijación de sesión (*session fixation*): que un atacante consiga que la víctima use un ID que él ya conoce.
- **Activar el modo estricto** (`session.use_strict_mode`), para que PHP rechace IDs de sesión que no haya creado él.
- **Caducar las sesiones inactivas** al cabo de un tiempo razonable.

Agrupamos todo en una función que usaremos en lugar de llamar directamente a `session_start()`:

```php
<?php
function iniciar_sesion(): void
{
    if (session_status() === PHP_SESSION_ACTIVE) {
        return;
    }
    ini_set('session.use_strict_mode', '1');
    session_set_cookie_params([
        'lifetime' => 0,                                  // hasta cerrar el navegador
        'path'     => '/',
        'secure'   => !empty($_SERVER['HTTPS']),          // solo por HTTPS si lo hay
        'httponly' => true,
        'samesite' => 'Lax',
    ]);
    session_start();

    // Cerrar la sesión tras 30 minutos de inactividad
    $limite = 30 * 60;
    if (isset($_SESSION['ultimo_acceso']) && time() - $_SESSION['ultimo_acceso'] > $limite) {
        $_SESSION = [];
        session_regenerate_id(true);
    }
    $_SESSION['ultimo_acceso'] = time();
}
```

## 15. Autenticación de usuarios

Autenticar es comprobar que alguien es quien dice ser. En una aplicación web lo habitual es pedir un identificador (nombre de usuario o correo) y una contraseña, compararlos con los guardados en la base de datos y, si coinciden, recordar en la sesión quién es.

```mermaid
flowchart TD
    A[Formulario de login<br/>correo + contraseña] -->|POST| B{¿Existe un usuario<br/>con ese correo?}
    B -->|No| X[Mensaje genérico:<br/>«Correo o contraseña incorrectos»]
    B -->|Sí| C{password_verify<br/>¿coincide la contraseña?}
    C -->|No| X
    C -->|Sí| D[session_regenerate_id]
    D --> E["$_SESSION['usuario'] = id, nombre, rol"]
    E --> F[Redirigir a la página privada]
    X --> A
```

### 15.1 Guardar contraseñas de forma segura

Las contraseñas nunca se guardan en texto plano. Si alguien roba la base de datos (y ocurre con frecuencia, incluso a grandes empresas), tendría las contraseñas de todos los usuarios, que además suelen reutilizarlas en otros servicios.

Tampoco basta con cifrarlas con funciones como `md5` o `sha1`: son tan rápidas que un ordenador corriente prueba miles de millones de contraseñas por segundo. Se usa un hash lento y con sal (un valor aleatorio distinto para cada usuario). PHP lo resuelve con dos funciones:

```php
<?php
// Al registrar: generar el hash
$hash = password_hash('MiClave_Segura_2026', PASSWORD_DEFAULT);
echo $hash;   // $2y$10$Q9w...  (60 caracteres o más, distinto cada vez)

// Al iniciar sesión: comprobar la contraseña escrita con el hash guardado
if (password_verify($clave_escrita, $hash_guardado)) {
    echo 'Contraseña correcta';
}
```

- **`password_hash()`** genera la sal automáticamente y la guarda dentro del propio hash, junto con el algoritmo y su coste. Por eso dos usuarios con la misma contraseña tienen hashes distintos.
- **`password_verify()`** extrae esos datos del hash y comprueba la contraseña.
- **`PASSWORD_DEFAULT`** usa el algoritmo recomendado en cada versión de PHP (hoy bcrypt). Como puede cambiar, la columna debe ser `VARCHAR(255)`.
- **`password_needs_rehash()`** indica si un hash se creó con un algoritmo o coste antiguo, para regenerarlo cuando el usuario inicie sesión.

### 15.2 La tabla de usuarios

```sql
USE ud5;

CREATE TABLE usuarios (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    rol ENUM('cliente', 'admin') NOT NULL DEFAULT 'cliente',
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    creado TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

El primer administrador se crea a mano. Genera el hash desde la terminal de la VM:

```bash
php -r 'echo password_hash("Admin_Clave_2026!", PASSWORD_DEFAULT), PHP_EOL;'
```

E insértalo con `sudo mysql` (pega el hash obtenido entre las comillas simples):

```sql
INSERT INTO ud5.usuarios (nombre, email, password, rol)
VALUES ('Administración', 'admin@ejemplo.com', '$2y$10$...hash...', 'admin');
```

### 15.3 Funciones de autenticación

Reunimos en `includes/auth.php` todo lo relacionado con la sesión, la autenticación y el control de accesos. Las funciones `requiere_login()` y `requiere_rol()` se explican en el apartado 16, y las de CSRF en el 16.4.

```php
<?php
declare(strict_types=1);
require_once __DIR__ . '/../bd.php';
require_once __DIR__ . '/../funciones.php';   // e(), flash()…

// ... aquí va la función iniciar_sesion() del apartado 14.7 ...

/** Devuelve el usuario conectado o null. */
function usuario_actual(): ?array
{
    return $_SESSION['usuario'] ?? null;
}

/** Comprueba las credenciales e inicia la sesión. Devuelve true si son correctas. */
function login(string $email, string $clave): bool
{
    $stmt = conectar()->prepare('SELECT id, nombre, password, rol FROM usuarios
                                 WHERE email = :email AND activo = TRUE');
    $stmt->execute(['email' => $email]);
    $usuario = $stmt->fetch();

    if (!$usuario || !password_verify($clave, $usuario['password'])) {
        return false;
    }

    if (password_needs_rehash($usuario['password'], PASSWORD_DEFAULT)) {
        conectar()->prepare('UPDATE usuarios SET password = ? WHERE id = ?')
            ->execute([password_hash($clave, PASSWORD_DEFAULT), $usuario['id']]);
    }

    session_regenerate_id(true);       // evita la fijación de sesión
    $_SESSION['usuario'] = [
        'id'     => $usuario['id'],
        'nombre' => $usuario['nombre'],
        'rol'    => $usuario['rol'],
    ];
    return true;
}

/** Cierra la sesión por completo. */
function logout(): void
{
    $_SESSION = [];
    $p = session_get_cookie_params();
    setcookie(session_name(), '', time() - 3600, $p['path'], $p['domain'], $p['secure'], $p['httponly']);
    session_destroy();
}
```

En la sesión se guardan el id, el nombre y el rol, nunca la contraseña ni su hash.

### 15.4 Página de login

`login.php`:

```php
<?php
declare(strict_types=1);
require_once __DIR__ . '/includes/auth.php';
require_once __DIR__ . '/funciones.php';
iniciar_sesion();

$email = '';
$error = '';

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    comprobar_csrf();
    $email = trim($_POST['email'] ?? '');
    $clave = $_POST['clave'] ?? '';

    if (login($email, $clave)) {
        header('Location: ' . (usuario_actual()['rol'] === 'admin' ? 'admin/index.php' : 'index.php'));
        exit;
    }
    $error = 'Correo o contraseña incorrectos.';
}

$titulo = 'Iniciar sesión';
require __DIR__ . '/includes/cabecera.php';
?>
<h1>Iniciar sesión</h1>
<?php if ($error): ?><p class="error"><?= e($error) ?></p><?php endif; ?>
<form method="post">
    <input type="hidden" name="csrf" value="<?= e(csrf_token()) ?>">
    <label for="email">Correo electrónico</label>
    <input type="email" id="email" name="email" value="<?= e($email) ?>" required autocomplete="username">
    <label for="clave">Contraseña</label>
    <input type="password" id="clave" name="clave" required autocomplete="current-password">
    <button type="submit">Entrar</button>
</form>
<p>¿No tienes cuenta? <a href="registro.php">Regístrate</a></p>
<?php require __DIR__ . '/includes/pie.php'; ?>
```

El mensaje de error es el mismo tanto si el correo no existe como si la contraseña es incorrecta. Si dijéramos «Ese correo no está registrado», un atacante podría averiguar qué correos tienen cuenta (enumeración de usuarios). Por la misma razón, la contraseña nunca se vuelve a escribir en el formulario.

### 15.5 Registro y cierre de sesión

El registro valida los datos, comprueba que el correo no esté en uso y guarda el hash:

```php
<?php
// Fragmento del procesamiento de registro.php
if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
    $errores[] = 'El correo no es válido.';
}
if (mb_strlen($clave) < 8) {
    $errores[] = 'La contraseña debe tener al menos 8 caracteres.';
}
if ($clave !== $clave2) {
    $errores[] = 'Las contraseñas no coinciden.';
}

if (!$errores) {
    try {
        conectar()->prepare('INSERT INTO usuarios (nombre, email, password) VALUES (?, ?, ?)')
            ->execute([$nombre, $email, password_hash($clave, PASSWORD_DEFAULT)]);
        flash('Cuenta creada. Ya puedes iniciar sesión.');
        header('Location: login.php');
        exit;
    } catch (PDOException $e) {
        if ($e->errorInfo[1] === 1062) {          // clave duplicada: el correo ya existe
            $errores[] = 'No se ha podido completar el registro con ese correo.';
        } else {
            throw $e;
        }
    }
}
```

El registro nunca permite elegir el rol: todas las cuentas nuevas son de cliente (el valor por defecto de la tabla). Si el formulario tuviera un campo `rol`, aunque fuera oculto, cualquiera podría registrarse como administrador.

Para cerrar la sesión se usa un formulario POST con token CSRF, no un simple enlace, por la misma razón que el borrado (apartado 13, práctica 5):

```php
<!-- En la cabecera, si hay usuario conectado -->
<form method="post" action="logout.php">
    <input type="hidden" name="csrf" value="<?= e(csrf_token()) ?>">
    <button type="submit">Cerrar sesión</button>
</form>
```

```php
<?php
// logout.php
require_once __DIR__ . '/includes/auth.php';
iniciar_sesion();
comprobar_csrf();
logout();
header('Location: index.php');
exit;
```

### 15.6 Protección frente a ataques de fuerza bruta

Un atacante puede probar miles de contraseñas automáticamente. Algunas medidas:

- **Exigir contraseñas robustas** (longitud mínima de 8 a 12 caracteres) y permitir contraseñas largas o frases.
- **Limitar los intentos:** guardar en una tabla los intentos fallidos por correo y por IP y bloquear temporalmente tras, por ejemplo, 5 fallos en 15 minutos. Un contador guardado en la sesión no sirve, porque el atacante simplemente no envía la cookie.
- **Bloquear a nivel de servidor** con herramientas como Fail2ban, que lee los registros y bloquea las IP abusivas en el cortafuegos.
- **Añadir un segundo factor** (código por aplicación o correo) en las cuentas de administración, como hicimos en WordPress con WP 2FA.

### 15.7 Alternativa: autenticación HTTP de Apache

Para proteger rápidamente una carpeta completa, como una zona de pruebas o un phpMyAdmin, sin escribir código, Apache ofrece la autenticación HTTP básica. El navegador muestra su propia ventana de usuario y contraseña:

```bash
sudo apt install -y apache2-utils
sudo htpasswd -c /etc/apache2/.htpasswd profesor     # -c solo la primera vez: crea el archivo
```

En el host virtual o en un `.htaccess` de la carpeta:

```apache
<Directory /var/www/php/privado>
    AuthType Basic
    AuthName "Zona restringida"
    AuthUserFile /etc/apache2/.htpasswd
    Require valid-user
</Directory>
```

En PHP, el usuario autenticado aparece en `$_SERVER['PHP_AUTH_USER']` o `$_SERVER['REMOTE_USER']`. Es cómoda, pero las credenciales viajan en cada petición solo codificadas en Base64 (sin HTTPS se leen fácilmente), no hay forma sencilla de cerrar sesión y los usuarios no se gestionan desde la aplicación. Para una aplicación web real se usa la autenticación con formulario y sesiones.

## 16. Control de accesos

### 16.1 Autenticación y autorización

- **Autenticación:** ¿quién eres? Se resuelve con el login.
- **Autorización o control de accesos:** ¿qué puedes hacer? Se resuelve comprobando, en cada página y en cada acción, si el usuario conectado tiene permiso.

Un cliente autenticado puede ver su carrito, pero no debe poder entrar al panel de administración, ni ver los pedidos de otro cliente. Los permisos se organizan normalmente por roles, como vimos en WordPress (administrador, editor, autor…).

| Recurso | Visitante | Cliente | Administrador |
| --- | --- | --- | --- |
| Catálogo y fichas de producto | Sí | Sí | Sí |
| Carrito | Sí | Sí | Sí |
| Confirmar un pedido | No (debe iniciar sesión) | Sí | Sí |
| Ver sus propios pedidos | No | Sí | Sí |
| Panel de administración | No | No | Sí |
| Crear, editar y borrar productos | No | No | Sí |
| Ver todos los pedidos | No | No | Sí |

### 16.2 Proteger las páginas

Se añaden a `includes/auth.php` dos funciones que se llaman al principio de cada página protegida, antes de cualquier otra cosa:

```php
<?php
/** Si no hay usuario conectado, lo envía al login. */
function requiere_login(): array
{
    iniciar_sesion();
    $usuario = usuario_actual();
    if (!$usuario) {
        flash('Debes iniciar sesión para acceder a esa página.');
        header('Location: /practica6/login.php');
        exit;
    }
    return $usuario;
}

/** Si el usuario no tiene el rol indicado, responde 403 Prohibido. */
function requiere_rol(string $rol): array
{
    $usuario = requiere_login();
    if ($usuario['rol'] !== $rol) {
        http_response_code(403);
        exit('<h1>403 - Acceso denegado</h1><p>No tienes permiso para ver esta página.</p>');
    }
    return $usuario;
}
```

`admin/index.php`:

```php
<?php
declare(strict_types=1);
require_once __DIR__ . '/../includes/auth.php';
$usuario = requiere_rol('admin');     // primera línea útil de cada página del panel

// ... a partir de aquí, solo llega un administrador ...
```

El `exit` tras `header()` es imprescindible. Sin él, el navegador obedece la redirección, pero PHP sigue ejecutando el resto de la página y enviando su contenido: un atacante que ignore la redirección (por ejemplo, con `curl`) vería el panel completo.

| Código | Significado | Cuándo usarlo |
| --- | --- | --- |
| `302` + `Location` | Redirección | El visitante no ha iniciado sesión: se le envía al login |
| `401 Unauthorized` | No autenticado | Lo usa la autenticación HTTP de Apache |
| `403 Forbidden` | Autenticado, pero sin permiso | Un cliente intenta entrar al panel |
| `404 Not Found` | No existe | También se usa para no revelar que existe un recurso ajeno |

### 16.3 Comprobar la propiedad de los datos

Proteger las páginas no basta: también hay que comprobar a quién pertenece cada dato. Si un cliente ve su pedido en `mi-pedido.php?id=15`, nada le impide cambiar la URL a `?id=16`. Si el código solo busca por `id`, verá el pedido de otra persona. Este fallo, llamado IDOR (*Insecure Direct Object Reference*), es muy común. La solución es filtrar siempre también por el usuario:

```php
<?php
$usuario = requiere_login();
$id = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);

$stmt = conectar()->prepare('SELECT * FROM pedidos WHERE id = :id AND usuario_id = :usuario');
$stmt->execute(['id' => $id, 'usuario' => $usuario['id']]);
$pedido = $stmt->fetch();

if (!$pedido) {
    http_response_code(404);
    exit('Pedido no encontrado.');
}
```

Del mismo modo, ocultar el botón Borrar a los clientes no es control de accesos: es solo presentación. La página que procesa el borrado debe comprobar el rol por sí misma, porque cualquiera puede enviar la petición directamente.

### 16.4 Falsificación de peticiones: CSRF

Imagina que un administrador con la sesión abierta visita otra web que contiene, oculto, un formulario que se envía solo a `http://localhost:8082/practica6/admin/borrar.php` con `id=3`. El navegador adjunta la cookie de sesión y el producto se borra sin que el administrador lo sepa. Es un ataque CSRF (*Cross-Site Request Forgery*).

`samesite=Lax` en la cookie de sesión ya bloquea la mayoría de estos casos, pero la defensa clásica, y la que debes aplicar siempre, es un token CSRF: un valor aleatorio guardado en la sesión que se incluye como campo oculto en cada formulario POST y se comprueba al recibirlo. Una web ajena no puede conocerlo.

```php
<?php
// En includes/auth.php

/** Devuelve el token CSRF de la sesión, creándolo si no existe. */
function csrf_token(): string
{
    $_SESSION['csrf'] ??= bin2hex(random_bytes(32));
    return $_SESSION['csrf'];
}

/** Detiene la ejecución si el token recibido no coincide. */
function comprobar_csrf(): void
{
    $token = $_POST['csrf'] ?? '';
    if (!is_string($token) || !hash_equals(csrf_token(), $token)) {
        http_response_code(403);
        exit('Petición no válida. Recarga la página e inténtalo de nuevo.');
    }
}
```

En cada formulario POST:

```php
<input type="hidden" name="csrf" value="<?= e(csrf_token()) ?>">
```

Y al principio del procesamiento de cada POST: `comprobar_csrf();`. La función `hash_equals()` compara las cadenas en un tiempo constante, para no dar pistas a un atacante que mida cuánto tarda la comparación.

### 16.5 Control de accesos en Apache

Además del control en PHP, conviene que Apache impida acceder a los archivos que no son páginas, como las funciones, los includes o las plantillas. Si alguien pide `includes/auth.php` directamente, PHP lo ejecutaría, y aunque no mostrara nada, no hay motivo para permitirlo. En un `.htaccess` dentro de `includes/`:

```apache
Require all denied
```

La solución más limpia es la que aplicamos con la configuración: dejar en la carpeta pública solo las páginas a las que se accede desde el navegador y colocar el resto fuera del `DocumentRoot`. Así lo hacen los frameworks como Laravel o Symfony, cuya carpeta pública solo contiene `index.php` y los recursos estáticos.

### Práctica 6: registro, login y panel de administración

Amplía la práctica 5 en una nueva carpeta `/var/www/php/practica6` para convertirla en una aplicación con usuarios:

```text
practica6/
├── bd.php
├── funciones.php            e(), formatear_precio(), flash(), mostrar_flash()
├── includes/
│   ├── .htaccess            Require all denied
│   ├── auth.php             iniciar_sesion(), login(), logout(), requiere_login(), requiere_rol(), CSRF
│   ├── cabecera.php         menú distinto según haya o no usuario conectado y su rol
│   └── pie.php
├── index.php                catálogo público
├── producto.php             ficha pública
├── registro.php
├── login.php
├── logout.php
├── perfil.php               solo usuarios conectados
└── admin/
    ├── index.php            listado de productos con acciones (solo admin)
    ├── nuevo.php
    ├── editar.php
    ├── borrar.php
    └── usuarios.php         listado de usuarios y cambio de rol (solo admin)
```

1. **Tabla de usuarios:** crea la tabla `usuarios` del apartado 15.2 y un administrador inicial con su contraseña cifrada.
2. **Registro:** formulario con nombre, correo, contraseña y repetición de la contraseña. Valida los datos, impide correos duplicados y guarda la contraseña con `password_hash`. Los usuarios nuevos son siempre clientes.
3. **Login y logout:** inicio de sesión con mensaje de error genérico, regeneración del ID de sesión y redirección según el rol. Cierre de sesión mediante formulario POST.
4. **Cabecera dinámica:** si no hay sesión, muestra Iniciar sesión y Registrarse; si la hay, muestra Hola, nombre, Mi perfil y Cerrar sesión; si el usuario es administrador, añade un enlace al panel.
5. **Perfil:** `perfil.php` solo es accesible con sesión iniciada y permite cambiar la contraseña, pidiendo antes la actual.
6. **Panel de administración:** mueve el CRUD de la práctica 5 a `admin/`, protegido con `requiere_rol('admin')`. Todos los formularios POST deben llevar token CSRF.
7. **Gestión de usuarios:** `admin/usuarios.php` lista los usuarios y permite a un administrador cambiar el rol de otro usuario o desactivarlo. Un administrador no puede quitarse a sí mismo el rol.
8. **Caducidad:** la sesión se cierra tras 30 minutos sin actividad.
9. **Pruebas de seguridad:** documenta con capturas que:
   - Un visitante que escribe `admin/index.php` en la URL es enviado al login.
   - Un cliente que escribe esa URL recibe un error 403.
   - Con `curl -i http://localhost:8082/practica6/admin/index.php`, la respuesta es una redirección sin el contenido del panel.
   - Las contraseñas aparecen cifradas en la tabla `usuarios`.
   - La cookie `PHPSESSID` tiene los atributos `HttpOnly` y `SameSite=Lax` (herramientas del navegador, pestaña Aplicación).
   - El ID de sesión cambia después de iniciar sesión.
   - Un formulario enviado sin token CSRF, o con uno incorrecto, es rechazado.

## 17. Resumen de seguridad

La seguridad no es un apartado final que se añade al terminar: se aplica en cada línea. Esta tabla resume las amenazas vistas en la unidad y cómo se defiende cada una:

| Amenaza | Qué ocurre | Defensa |
| --- | --- | --- |
| XSS | Se inyecta HTML o JavaScript que se ejecuta en el navegador de otros | Escapar toda salida con `htmlspecialchars()` (nuestra `e()`) |
| Inyección SQL | Se modifica la consulta SQL con datos manipulados | Sentencias preparadas; listas blancas para nombres de columnas |
| CSRF | Otra web envía peticiones en nombre del usuario conectado | Token CSRF en cada formulario POST; cookies `SameSite` |
| Secuestro y fijación de sesión | Alguien usa el ID de sesión de otro | HTTPS, cookies `HttpOnly` y `Secure`, `session_regenerate_id()` al iniciar sesión |
| Robo de contraseñas | Se filtra la base de datos | `password_hash()` y `password_verify()`; nunca texto plano ni `md5` |
| Fuerza bruta | Se prueban miles de contraseñas | Contraseñas robustas, límite de intentos, Fail2ban, doble factor |
| Enumeración de usuarios | Se averigua qué cuentas existen | Mensajes de error genéricos |
| Control de accesos roto e IDOR | Se accede a páginas o datos ajenos cambiando la URL | Comprobar sesión, rol y propiedad en el servidor, en cada página y acción |
| Subida de ficheros maliciosos | Se sube y ejecuta un script en el servidor | Comprobar el tipo real, limitar tamaño, renombrar, desactivar PHP en la carpeta |
| Manipulación de datos del cliente | Se cambian precios, roles o ids en formularios y cookies | No confiar en nada que venga del cliente; leer los datos importantes de la base de datos |
| Fuga de información | Los errores muestran rutas, consultas o contraseñas | `display_errors = Off` en producción; registrar con `error_log` |
| Credenciales expuestas | La contraseña de la base de datos acaba en un repositorio o es descargable | Configuración fuera de la carpeta pública y fuera del control de versiones |

Para profundizar, la fundación OWASP publica periódicamente el [OWASP Top 10](https://owasp.org/Top10/es/), la lista de los riesgos de seguridad más importantes en aplicaciones web, y las [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/), guías prácticas para cada uno.

## 18. Proyecto final: tienda de componentes informáticos

### Descripción

Una empresa de componentes informáticos te contrata para que desarrolles su tienda online. La aplicación debe permitir a los clientes comprar a través de la web los productos que oferta la empresa.

El sitio tendrá dos secciones bien diferenciadas: la sección de usuario, pública, y la sección de administración, privada. Desarrollarás la aplicación en PHP, sin frameworks, sobre la pila LAMP de tu máquina virtual, en un nuevo host virtual de Apache y con su propia base de datos.

#### Sección de usuario

- Al entrar en el sitio se accede por defecto a la sección de usuario.
- La página principal muestra un listado de los productos ofertados. De cada uno se muestra una imagen, el nombre, una breve descripción y el precio.
- Al seleccionar un producto se accede a una página con su ficha completa.
- Desde la página principal se pueden buscar productos.
- Los usuarios pueden ir añadiendo productos al carrito de la compra y, finalmente, decidir si realizan el pedido o lo cancelan.

#### Sección de administración

- Para acceder al panel de administración hay que autenticarse, y solo los administradores tienen acceso.
- Desde el panel se pueden crear, editar y borrar productos de la base de datos.
- Desde el panel se puede consultar el listado de los pedidos recibidos a través de la web.

#### Prototipos

Los siguientes prototipos son una primera aproximación y pueden estar incompletos: indican qué elementos podrían existir en cada página, no cómo deben quedar exactamente.

Página principal de la sección de usuario:

```text
┌──────────────────────────────────────────────────────────────────┐
│  LOGO  Componentes PC     [ Buscar productos…    ] (Buscar)      │
│        Inicio · Categorías ▾ · Mi cuenta · 🛒 Carrito (3)        │
├──────────────────────────────────────────────────────────────────┤
│  ┌────────────┐   ┌────────────┐   ┌────────────┐                │
│  │  [imagen]  │   │  [imagen]  │   │  [imagen]  │                │
│  │ Disco SSD  │   │ RAM 16 GB  │   │ Monitor 27"│                │
│  │ NVMe 1 TB  │   │ DDR5       │   │ IPS QHD    │                │
│  │  79,90 €   │   │  45,50 €   │   │ 229,00 €   │                │
│  │ (Añadir)   │   │ (Añadir)   │   │ (Añadir)   │                │
│  └────────────┘   └────────────┘   └────────────┘                │
│                    « 1  2  3 »                                   │
├──────────────────────────────────────────────────────────────────┤
│  Aviso legal · Privacidad · Contacto                © 2026       │
└──────────────────────────────────────────────────────────────────┘
```

Página del carrito y realización de la compra:

```text
┌──────────────────────────────────────────────────────────────────┐
│  Tu carrito                                                      │
│  Producto            Precio     Cantidad    Subtotal             │
│  Disco SSD 1 TB      79,90 €    [ 2 ]       159,80 €   (Quitar)  │
│  Monitor 27"        229,00 €    [ 1 ]       229,00 €   (Quitar)  │
│                                     Total:  388,80 €             │
│                                                                  │
│  (Seguir comprando)   (Vaciar carrito)   (Realizar pedido)       │
└──────────────────────────────────────────────────────────────────┘
```

Página de acceso al panel de administración:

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
│ · Productos   │  ID  Imagen  Nombre          Precio  Stock       │
│ · Pedidos     │  1   [img]   Disco SSD 1 TB   79,90    15  ✎  🗑  │
│ · Usuarios    │  2   [img]   RAM 16 GB        45,50    30  ✎  🗑  │
│ · Ver tienda  │  3   [img]   Monitor 27"     229,00     8  ✎  🗑  │
│ · Salir       │                                                  │
└───────────────┴──────────────────────────────────────────────────┘
```

### Requisitos técnicos

#### Parte obligatoria

1. **Entorno:** un host virtual de Apache propio (por ejemplo, en el puerto `8083`, con su regla de reenvío en VirtualBox), con `display_errors` desactivado y un registro de errores propio. El código de configuración y las funciones quedan fuera de la carpeta pública o protegidos con `Require all denied`.
2. **Base de datos:** una base de datos `tienda` con un usuario exclusivo con los permisos mínimos necesarios. Como mínimo, las tablas del esquema propuesto más abajo, con claves primarias, claves ajenas y datos de ejemplo (al menos 12 productos en 3 categorías).
3. **Catálogo:** página principal con el listado de productos (imagen, nombre, descripción breve y precio), paginación de 6 o 9 productos por página y filtro por categoría.
4. **Búsqueda:** buscador por nombre y descripción, por GET, con sentencias preparadas.
5. **Ficha de producto:** página con todos los datos del producto y botón para añadir al carrito. Si el producto no existe, responde con un error 404.
6. **Carrito:** guardado en la sesión. Permite añadir, cambiar cantidades, quitar productos y vaciarlo. Los precios y el total se calculan siempre con los datos de la base de datos.
7. **Pedido:** para confirmar el pedido el cliente debe haber iniciado sesión. El pedido y sus líneas se guardan en una transacción que además descuenta el stock; si no hay stock suficiente, se cancela y se informa al cliente. Tras confirmarlo, se vacía el carrito y se muestra un resumen (patrón PRG).
8. **Usuarios:** registro de clientes, inicio y cierre de sesión con contraseñas cifradas con `password_hash`, mensaje de error genérico, regeneración del ID de sesión y caducidad por inactividad.
9. **Mis pedidos:** cada cliente puede ver el listado y el detalle de sus propios pedidos, y solo los suyos.
10. **Panel de administración:** accesible solo para el rol `admin`. Permite crear, editar y borrar productos, incluida la subida segura de su imagen, y consultar el listado de pedidos con su detalle (cliente, fecha, líneas y total).
11. **Seguridad:** escapado de toda la salida, sentencias preparadas en todas las consultas con datos externos, token CSRF en todos los formularios POST, comprobación de rol y de propiedad en el servidor y validación de todos los datos de entrada.
12. **Presentación:** plantilla común (cabecera, menú y pie incluidos con `require`), diseño adaptado al móvil (puedes usar una hoja de estilos propia o un framework CSS como Bootstrap o Pico CSS) y mensajes flash tras cada acción.

#### Apartados opcionales

- **A. Estados de los pedidos:** el administrador cambia el estado de un pedido (pendiente, enviado, entregado, cancelado) y el cliente lo ve en Mis pedidos.
- **B. Gestión de categorías y usuarios:** CRUD de categorías y gestión de usuarios (cambio de rol y desactivación) desde el panel.
- **C. HTTPS:** el host virtual de la tienda funciona por HTTPS con un certificado autofirmado, como en la UD3, y la cookie de sesión se marca como `Secure`.
- **D. Limitación de intentos de login:** bloqueo temporal tras varios intentos fallidos, registrando los intentos en una tabla.
- **E. Informe de ventas:** en el panel, total vendido por mes y los cinco productos más vendidos, calculados con consultas SQL de agregación.
- **F. Despliegue con Docker:** un `docker-compose.yml` que levante la tienda completa (Apache con PHP, MySQL y phpMyAdmin) con los datos de ejemplo.

### Esquema de base de datos propuesto

```mermaid
erDiagram
    USUARIOS ||--o{ PEDIDOS : realiza
    PEDIDOS ||--|{ LINEAS_PEDIDO : contiene
    PRODUCTOS ||--o{ LINEAS_PEDIDO : aparece_en
    CATEGORIAS ||--o{ PRODUCTOS : agrupa
    USUARIOS {
        int id PK
        varchar nombre
        varchar email UK
        varchar password
        enum rol
    }
    CATEGORIAS {
        int id PK
        varchar nombre
    }
    PRODUCTOS {
        int id PK
        int categoria_id FK
        varchar nombre
        text descripcion
        decimal precio
        int stock
        varchar imagen
    }
    PEDIDOS {
        int id PK
        int usuario_id FK
        datetime fecha
        decimal total
        enum estado
    }
    LINEAS_PEDIDO {
        int id PK
        int pedido_id FK
        int producto_id FK
        int cantidad
        decimal precio_unitario
    }
```

```sql
CREATE DATABASE tienda DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE tienda;

CREATE TABLE usuarios (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    rol ENUM('cliente', 'admin') NOT NULL DEFAULT 'cliente',
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    creado TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE categorias (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE productos (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    categoria_id INT UNSIGNED NOT NULL,
    nombre VARCHAR(150) NOT NULL,
    descripcion TEXT,
    precio DECIMAL(10,2) NOT NULL,
    stock INT UNSIGNED NOT NULL DEFAULT 0,
    imagen VARCHAR(255),
    creado TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (categoria_id) REFERENCES categorias(id)
);

CREATE TABLE pedidos (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    usuario_id INT UNSIGNED NOT NULL,
    fecha DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    total DECIMAL(10,2) NOT NULL,
    estado ENUM('pendiente', 'enviado', 'entregado', 'cancelado') NOT NULL DEFAULT 'pendiente',
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);

CREATE TABLE lineas_pedido (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    pedido_id INT UNSIGNED NOT NULL,
    producto_id INT UNSIGNED NOT NULL,
    cantidad INT UNSIGNED NOT NULL,
    precio_unitario DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (pedido_id) REFERENCES pedidos(id) ON DELETE CASCADE,
    FOREIGN KEY (producto_id) REFERENCES productos(id)
);
```

La columna `precio_unitario` guarda el precio en el momento de la compra: si mañana cambia el precio del producto, los pedidos antiguos deben seguir mostrando lo que se pagó.

Piensa qué ocurre si el administrador intenta borrar un producto que ya aparece en algún pedido: la clave ajena lo impedirá. Decide y justifica en el manual cómo lo resuelves (mostrar un mensaje, añadir un campo `activo` para retirarlo del catálogo sin borrarlo…).

### Estructura de carpetas recomendada

```text
/var/www/tienda/
├── config/
│   └── config.php           credenciales (fuera de la carpeta pública)
├── src/
│   ├── bd.php               conexión PDO
│   ├── auth.php             sesiones, login, roles, CSRF
│   ├── funciones.php        e(), formatear_precio(), flash()…
│   └── plantillas/
│       ├── cabecera.php
│       └── pie.php
└── public/                  ← DocumentRoot del host virtual
    ├── index.php            catálogo y búsqueda
    ├── producto.php
    ├── carrito.php
    ├── pedido.php           confirmar el pedido
    ├── mis-pedidos.php
    ├── registro.php
    ├── login.php
    ├── logout.php
    ├── css/
    ├── img/productos/       imágenes subidas (sin ejecución de PHP)
    └── admin/
        ├── index.php        listado de productos
        ├── producto-form.php  alta y edición
        ├── producto-borrar.php
        ├── pedidos.php
        └── pedido.php
```

Con esta estructura, el `DocumentRoot` apunta a `/var/www/tienda/public` y nada de `config/` ni de `src/` es accesible desde el navegador. Las páginas incluyen esos archivos con rutas como `require_once __DIR__ . '/../src/auth.php';`.

### Entregables

Entrega en la tarea de Moodle un manual técnico en PDF y el código de la aplicación. El manual tendrá la siguiente estructura:

1. **Portada:** título del proyecto, nombre, curso, módulo y fecha.
2. **Índice** paginado.
3. **Introducción:** objetivo del proyecto y resumen de las funcionalidades implementadas, indicando los apartados opcionales realizados.
4. **Instalación y configuración del entorno:** host virtual, reenvío de puertos, base de datos y usuario, permisos de carpetas y configuración de PHP. Incluye los comandos y archivos de configuración como texto.
5. **Diseño de la aplicación:** esquema de la base de datos, estructura de carpetas y mapa de navegación entre páginas (puede ser un diagrama).
6. **Manual de usuario:** recorrido por la tienda como visitante, como cliente y como administrador, con capturas numeradas y con pie de figura.
7. **Explicación del código:** los fragmentos más importantes (conexión, login, control de accesos, carrito, transacción del pedido, subida de imágenes) con una explicación de cómo funcionan y por qué se han hecho así.
8. **Pruebas de seguridad:** evidencias de que la aplicación resiste los ataques del apartado 17 (al menos XSS, inyección SQL, acceso al panel sin permiso, IDOR en Mis pedidos, CSRF y subida de un archivo PHP).
9. **Problemas y soluciones:** errores encontrados durante el desarrollo y cómo se resolvieron.
10. **Conclusiones** y valoración personal.
11. **Anexos:** usuarios de prueba con su rol (con contraseñas de prueba, no reales) y fuentes consultadas.

Formato:

- Un PDF con el nombre `Apellidos_Nombre_UD5_Proyecto.pdf`, con títulos numerados, capturas legibles y páginas numeradas.
- El código, como texto y nunca como imagen, para que se pueda copiar.
- Se valorarán la redacción, la ortografía y la claridad tanto como el contenido técnico.

Junto al PDF, entrega un `.zip` con todo el código de la aplicación y la exportación de la base de datos (`mysqldump --no-tablespaces -u … -p tienda > tienda.sql`). En el archivo `config.php` del `.zip`, sustituye la contraseña real por un texto de ejemplo.

### Rúbrica orientativa

| Apartado | Qué se valora |
| --- | --- |
| Entorno y despliegue | Host virtual correcto, configuración de producción, archivos sensibles protegidos, permisos adecuados. |
| Base de datos | Esquema normalizado con claves ajenas, usuario con mínimos privilegios, datos de ejemplo coherentes. |
| Sección de usuario | Catálogo, paginación, filtro, búsqueda y ficha de producto funcionando correctamente. |
| Carrito y pedidos | Carrito en sesión, cálculo de precios en el servidor, pedido en transacción con control de stock, Mis pedidos. |
| Autenticación | Registro, login y logout correctos; contraseñas cifradas; gestión segura de la sesión. |
| Control de accesos | Panel restringido por rol, comprobación de propiedad de los datos, respuestas 403 y 404 adecuadas. |
| Panel de administración | CRUD de productos con subida segura de imágenes y consulta de pedidos. |
| Seguridad | Escapado, sentencias preparadas, CSRF y validación en todas las páginas; pruebas documentadas. |
| Calidad del código | Organización en archivos, funciones reutilizables, tipos declarados, nombres claros, comentarios útiles y gestión de errores. |
| Presentación | Plantilla común, diseño adaptado al móvil, mensajes de confirmación y de error claros. |
| Manual en PDF | Estructura completa, explicaciones claras, capturas con pie de figura, código como texto, redacción y ortografía. |
| Opcionales | Apartados A a F realizados, con evidencias y explicación. |

### Criterios de finalización

La parte obligatoria estará completa cuando la tienda sea accesible desde el navegador del host en su propio puerto; un visitante pueda ver el catálogo, buscar, filtrar, ver las fichas y llenar el carrito; un cliente pueda registrarse, iniciar sesión, confirmar un pedido que descuente el stock y consultar solo sus propios pedidos; un administrador pueda gestionar los productos con sus imágenes y consultar todos los pedidos; un usuario sin el rol adecuado no pueda acceder al panel; y las pruebas de seguridad estén documentadas en el manual. Se entregarán el PDF, el código y la exportación de la base de datos. Los apartados opcionales se valoran de forma adicional.

## 19. Fuentes y documentación

- [Manual oficial de PHP en español](https://www.php.net/manual/es/)
- [Referencia de funciones de PHP](https://www.php.net/manual/es/funcref.php)
- [PHP: tipos de datos](https://www.php.net/manual/es/language.types.php), [variables](https://www.php.net/manual/es/language.variables.php), [ámbito](https://www.php.net/manual/es/language.variables.scope.php) y [constantes](https://www.php.net/manual/es/language.constants.php)
- [PHP: sintaxis alternativa de estructuras de control](https://www.php.net/manual/es/control-structures.alternative-syntax.php)
- [PHP: excepciones](https://www.php.net/manual/es/language.exceptions.php) y [configuración de errores](https://www.php.net/manual/es/errorfunc.configuration.php)
- [PHP: subida de ficheros](https://www.php.net/manual/es/features.file-upload.php)
- [PHP: PDO](https://www.php.net/manual/es/book.pdo.php) y [MySQLi](https://www.php.net/manual/es/book.mysqli.php)
- [PHP: sesiones](https://www.php.net/manual/es/book.session.php) y [seguridad de las sesiones](https://www.php.net/manual/es/session.security.php)
- [PHP: hash de contraseñas](https://www.php.net/manual/es/faq.passwords.php)
- [José Juan Sánchez Hernández: Introducción a PHP](https://josejuansanchez.org/iaw/practica-php/index.html) y [Proyecto final en PHP](https://josejuansanchez.org/iaw/proyecto-php/index.html), curso de Implantación de Aplicaciones Web, licencia CC BY-NC-SA 4.0
- [José Juan Sánchez Hernández: entorno LAMP con Docker](https://github.com/josejuansanchez/lamp-docker), [CRUD en PHP y MySQL](https://github.com/josejuansanchez/iaw-practica-lamp-docker) y [CRUD con login](https://github.com/josejuansanchez/iaw-practica-lamp-login-docker)
- [Alfredo Moreno: Introducción a PHP](https://iescelia.org/docs/dwes/_site/php/) y [Arquitectura MVC](https://iescelia.org/docs/dwes/_site/mvc/), apuntes del módulo DWES
- [Programación web en PHP (mclibre)](https://www.mclibre.org/consultar/php/)
- [PHP: The Right Way](https://phptherightway.com/)
- [PER Coding Style](https://www.php-fig.org/per/coding-style/)
- [OWASP Top 10](https://owasp.org/Top10/es/) y [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [Bobby Tables: guía para evitar la inyección SQL](https://bobby-tables.com/)
- [MDN: formularios HTML](https://developer.mozilla.org/es/docs/Learn/Forms) y [cookies HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Cookies)
- [Visual Studio Code: desarrollo remoto por SSH](https://code.visualstudio.com/docs/remote/ssh)
- [W3Techs: uso de lenguajes de servidor](https://w3techs.com/technologies/overview/programming_language)
