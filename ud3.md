---
title: UD 3. Gestores de Contenidos CMS (WordPress)
description: "<strong>Profesor:</strong> Matías Montávez Sánchez <br> <strong>Módulo:</strong> Implantación de Aplicaciones web"
---
[⌂ Volver al inicio](index.md)

## Índice

- [1. Introducción](#1-introducción)
- [2. Objetivos de la unidad](#2-objetivos-de-la-unidad)
- [3. WordPress: conceptos básicos](#3-wordpress-conceptos-básicos)
- [4. Instalación de WordPress en Ubuntu Server 24.04](#4-instalación-de-wordpress-en-ubuntu-server-2404)
  - [Práctica 1: instalación de WordPress en Ubuntu Server 24.04](#práctica-1-instalación-de-wordpress-en-ubuntu-server-2404)
- [5. El panel de administración](#5-el-panel-de-administración)
- [6. Creación de contenidos](#6-creación-de-contenidos)
- [7. Temas y plantillas](#7-temas-y-plantillas)
  - [Práctica 2: diseño del sitio con plantillas y tema hijo](#práctica-2-diseño-del-sitio-con-plantillas-y-tema-hijo)
- [8. Plugins](#8-plugins)
- [9. Usuarios y roles](#9-usuarios-y-roles)
  - [Práctica 3: usuarios, roles y plugins](#práctica-3-usuarios-roles-y-plugins)
- [10. Sindicación de contenidos](#10-sindicación-de-contenidos)
- [11. Importar y exportar contenidos](#11-importar-y-exportar-contenidos)
- [12. Copias de seguridad](#12-copias-de-seguridad)
- [13. Actualizaciones](#13-actualizaciones)
- [14. Informes de acceso y estadísticas](#14-informes-de-acceso-y-estadísticas)
  - [Práctica 4: mantenimiento del sitio](#práctica-4-mantenimiento-del-sitio)
- [15. Seguridad básica](#15-seguridad-básica)
- [16. Proyecto práctico final](#16-proyecto-práctico-final)
- [17. Fuentes y documentación](#17-fuentes-y-documentación)

---

## 1. Introducción

<img src="https://commons.wikimedia.org/wiki/Special:FilePath/Wordpress-Logo.svg?width=160" alt="Logotipo de WordPress" width="160">

*Logotipo de WordPress. Fuente: Wikimedia Commons.*

En la unidad anterior implantamos un gestor de aprendizaje (Moodle). En esta unidad trabajaremos con WordPress, el gestor de contenidos (CMS) más utilizado del mundo: según W3Techs, impulsa en torno a cuatro de cada diez sitios web. Nació en 2003 como una herramienta para crear blogs y hoy se usa para webs corporativas, periódicos digitales, portafolios, tiendas en línea o intranets.

Su éxito se explica por cuatro razones:

- **Es software libre** (licencia GPL): se puede usar, estudiar, modificar y redistribuir.
- **Es fácil de usar**: quien publica no necesita saber programar.
- **Es extensible**: miles de temas cambian su aspecto y miles de plugins le añaden funciones.
- **Tiene una comunidad enorme**: documentación, foros, traducciones y eventos en todo el mundo.

En esta unidad no solo aprenderemos a *usar* WordPress, sino a implantarlo y administrarlo como lo haría un técnico: lo instalaremos en una máquina virtual con Ubuntu Server 24.04, Apache, MySQL y PHP, lo visualizaremos desde el equipo anfitrión con Windows, lo configuraremos, gestionaremos su diseño, sus usuarios y sus módulos, y nos ocuparemos de las tareas de mantenimiento que mantienen vivo un sitio real: copias de seguridad, actualizaciones, exportaciones y estadísticas de acceso.

```mermaid
flowchart LR
    A[Instalar<br/>en Ubuntu Server] --> B[Configurar]
    B --> C[Diseñar<br/>temas y plantillas]
    C --> D[Ampliar<br/>plugins]
    D --> E[Gestionar<br/>usuarios]
    E --> F[Mantener<br/>copias, actualizaciones,<br/>informes]
    F -.-> B
```

## 2. Objetivos de la unidad

- Comprender qué es WordPress, cómo está construido y qué diferencia WordPress.org de WordPress.com.
- Instalar WordPress en una máquina virtual con Ubuntu Server 24.04, Apache, PHP y MySQL, acceder a él desde el host mediante NAT y reenvío de puertos, y protegerlo con HTTPS.
- Configurar el sitio desde el panel de administración y crear contenidos con el editor de bloques.
- Gestionar temas y plantillas, y personalizar el diseño sin perder los cambios al actualizar.
- Seleccionar, instalar y configurar plugins según las necesidades del sitio, y crear un plugin sencillo.
- Crear usuarios con distintos roles y adaptar sus permisos.
- Ofrecer y consumir contenidos mediante sindicación (RSS/Atom).
- Importar y exportar contenidos en distintos formatos.
- Realizar copias de seguridad, restaurarlas y actualizar el sitio de forma segura.
- Obtener e interpretar informes de acceso y de actividad.

## 3. WordPress: conceptos básicos

### 3.1 ¿Qué es WordPress?

WordPress es un sistema de gestión de contenidos (CMS, *Content Management System*) de código abierto, escrito en PHP y que guarda la información en una base de datos MySQL o MariaDB. Permite crear, organizar y publicar contenido web desde el navegador, a través de un panel de administración, sin tener que programar cada página.

La idea central de cualquier CMS, y de WordPress en particular, es separar tres cosas:

- **El contenido:** los textos, imágenes, documentos y datos que escriben los usuarios. Se guarda en la base de datos.
- **La presentación:** el diseño, es decir, cómo se ve ese contenido. Lo decide el tema activo.
- **La funcionalidad:** lo que el sitio sabe hacer, como formularios, tienda, copias de seguridad o estadísticas. La aportan el núcleo y los plugins.

Gracias a esa separación, una persona sin conocimientos técnicos puede publicar una noticia mientras otra cambia el diseño del sitio sin tocar ni una línea del contenido.

```mermaid
flowchart LR
    U[Personas que publican] -->|escriben en el panel| C[(Contenido<br/>base de datos)]
    C --> N[Núcleo de WordPress]
    T[Tema<br/>presentación] --> N
    P[Plugins<br/>funcionalidad] --> N
    N -->|página HTML| V[Visitantes]
```

**Un poco de historia.** WordPress nació en 2003, cuando Matt Mullenweg y Mike Little partieron del código de un programa de blogs abandonado (b2/cafelog) para crear uno nuevo. Desde entonces lo desarrolla una comunidad abierta de miles de personas voluntarias y de empresas. Cada versión principal lleva el nombre de un músico de jazz.

```mermaid
timeline
    title Evolución de WordPress
    2003 : Primera versión (0.7) : herramienta de blogs
    2004 : Versión 1.2 : llegan los plugins
    2005 : Versión 1.5 : temas y páginas
    2010 : Versión 3.0 : tipos de contenido personalizados y multisitio
    2016 : Versión 4.7 : API REST de contenidos
    2018 : Versión 5.0 : editor de bloques
    2022 : Versión 5.9 : edición completa del sitio con bloques
```

Esa evolución explica cómo ha pasado de ser una herramienta para blogs a un CMS de uso general: primero se pudo ampliar (plugins), luego cambiar el diseño (temas), después crear cualquier tipo de contenido (productos, cursos, eventos) y, por último, diseñar el sitio entero con bloques.

**Vocabulario básico.** Estos términos aparecerán a lo largo de toda la unidad:

| Término | Qué es |
| --- | --- |
| Núcleo (*core*) | El código base de WordPress, común a todas las instalaciones |
| Escritorio (*dashboard*) | El panel de administración, en `/wp-admin` |
| Entrada (*post*) | Contenido fechado: noticias, artículos de blog |
| Página (*page*) | Contenido estable: Inicio, Contacto, Aviso legal |
| Medios | Imágenes, vídeos, PDF y otros archivos subidos |
| Categorías y etiquetas | Formas de clasificar las entradas |
| Bloque | Cada elemento del contenido en el editor: párrafo, imagen, tabla, botón… |
| Tema | Paquete que define el diseño del sitio |
| Plantilla | Diseño de un tipo de vista concreto (una entrada, una página, un archivo…) |
| Plugin | Complemento que añade funciones |
| Shortcode | Código entre corchetes, como `[gallery]`, que un plugin sustituye por contenido |
| Rol | Conjunto de permisos de un usuario: administrador, editor, autor… |
| Feed | Archivo RSS o Atom con las últimas publicaciones, para la sindicación |

**Ventajas e inconvenientes**

| Ventajas | Inconvenientes |
| --- | --- |
| Gratuito y libre, sin dependencia de un proveedor | Hay que mantenerlo: actualizaciones, copias y seguridad |
| Fácil de usar para quien publica | Es el objetivo principal de los ataques automatizados, precisamente por ser el más usado |
| Miles de temas y plugins | Abusar de plugins lo vuelve lento, inestable e inseguro |
| Comunidad enorme, documentación y traducción al español | La calidad de temas y plugins de terceros es muy desigual |
| Funciona en casi cualquier servidor con PHP y MySQL | Para aplicaciones web muy específicas puede quedarse corto o complicarse |
| Exporta sus contenidos en formatos estándar | Algunos plugins comerciales encarecen el proyecto con licencias anuales |

### 3.2 ¿Para qué se usa?

Aunque nació para blogs, hoy WordPress sirve para casi cualquier tipo de sitio web. Según W3Techs, lo usan en torno a cuatro de cada diez sitios de Internet, desde blogs personales hasta webs de grandes organizaciones. El escaparate oficial, [wordpress.org/showcase](https://wordpress.org/showcase/), recoge ejemplos como la web de la Casa Blanca, el centro de noticias de Microsoft o TechCrunch.

| Tipo de sitio | Cómo lo resuelve WordPress | Ejemplo de uso |
| --- | --- | --- |
| Blog | Entradas, categorías, comentarios y feeds de serie | Blog personal, blog de un departamento |
| Web corporativa o institucional | Páginas, menús, formularios de contacto | Web de una empresa, un ayuntamiento o un instituto |
| Periódico o revista digital | Entradas por secciones, varios autores y roles, flujo editorial | Diario local, revista de tecnología |
| Tienda en línea | Plugin WooCommerce: productos, carrito, pagos y envíos | Comercio local que vende por Internet |
| Portafolio | Galerías, proyectos y diseño visual | Fotógrafo, estudio de diseño |
| Plataforma de formación | Plugins LMS (Tutor LMS, LearnDash, Sensei) | Academia que vende cursos en línea |
| Comunidad o foro | Plugins bbPress y BuddyPress | Asociación, club de usuarios |
| Intranet | Sitio privado con acceso por roles | Documentación interna de una empresa |
| Sitio multilingüe | Plugins Polylang o TranslatePress | Web turística en varios idiomas |
| CMS desacoplado (*headless*) | WordPress gestiona el contenido y lo entrega por la API REST a otra aplicación | App móvil o web hecha con React que lee las noticias de WordPress |

**Cuándo no es la mejor opción.** WordPress no siempre es la respuesta:

- Para una plataforma de aprendizaje con matriculaciones, calificaciones y seguimiento académico, un LMS como Moodle (UD2) está mejor preparado.
- Para una aplicación web a medida (gestión de citas compleja, un ERP, una red social), suele ser mejor un *framework* de programación como Laravel o Django.
- Para una página sencilla que casi nunca cambia, un sitio estático es más rápido, barato y seguro.
- Para quien no puede o no quiere mantener un servidor, un servicio alojado (WordPress.com, Wix, Squarespace) evita ese trabajo, a cambio de menos control.

**Comparación con otros CMS**

| CMS | Puntos fuertes | Puntos débiles |
| --- | --- | --- |
| WordPress | Facilidad de uso, ecosistema enorme, comunidad | Mantenimiento y seguridad de plugins |
| Joomla | Gestión de usuarios y multilingüe integrados | Comunidad y ecosistema menores |
| Drupal | Muy potente y flexible para sitios grandes y complejos | Curva de aprendizaje alta |
| Wix, Squarespace | Sin servidor ni mantenimiento, editor visual | Propietarios, menos control, difícil migrar |

### 3.3 WordPress.org y WordPress.com

Es una de las confusiones más habituales. Los dos nombres se refieren al mismo software, pero a dos formas muy distintas de usarlo:

- **WordPress.org:** es la web del proyecto libre. Desde ella se descarga WordPress para instalarlo en un servidor propio o contratado (de ahí que se llame "autoalojado", *self-hosted*). También alberga la documentación, los foros de soporte y los directorios oficiales de temas y plugins. El software pertenece a la comunidad y su marca la protege la Fundación WordPress.
- **WordPress.com:** es un servicio comercial de la empresa Automattic, fundada por Matt Mullenweg, uno de los creadores de WordPress. Ofrece WordPress ya instalado y mantenido: creas una cuenta y empiezas a publicar, sin servidor. Tiene un plan gratuito, con publicidad, subdominio del tipo `misitio.wordpress.com` y funciones limitadas, y planes de pago que añaden dominio propio, plugins y temas.

| | **WordPress.org** (autoalojado) | **WordPress.com** (servicio) |
| --- | --- | --- |
| Qué es | El software libre que descargas e instalas | Una plataforma comercial que aloja WordPress por ti |
| Servidor | Lo pones tú: hosting, VPS, nube o, como en esta unidad, una máquina virtual | Lo pone Automattic |
| Dominio | El que contrates | Subdominio `.wordpress.com` gratis; dominio propio en planes de pago |
| Temas y plugins | Cualquiera, incluidos los tuyos | Limitados en los planes básicos; libres en los superiores |
| Acceso al código y a la base de datos | Total | Muy limitado o nulo, según el plan |
| Publicidad | Solo la que tú pongas | El plan gratuito muestra anuncios de la plataforma |
| Mantenimiento | Tu responsabilidad: copias, actualizaciones y seguridad | Lo hace el proveedor |
| Coste | Software gratuito; pagas el servidor y el dominio | Plan gratuito limitado y planes de pago |
| En esta unidad | **Sí: es lo que vamos a implantar** | No |

Entre ambos extremos hay una tercera vía muy común: los proveedores de *hosting* que ofrecen WordPress instalado con un clic o "WordPress gestionado". Es WordPress.org, con control total, pero el proveedor se encarga de parte del mantenimiento.

```mermaid
flowchart TD
    A{¿Necesitas plugins propios, control<br/>del servidor o acceso a la base de datos?} -->|Sí| B{¿Puedes encargarte<br/>del mantenimiento?}
    A -->|No| C[WordPress.com<br/>u otro servicio alojado]
    B -->|Sí| D[WordPress.org en servidor propio<br/>VPS, nube o máquina virtual]
    B -->|No| E[WordPress.org en<br/>hosting gestionado]
```

Como técnicos de implantación, nos interesa WordPress.org: es el que instalaremos, configuraremos y mantendremos en nuestro propio servidor.

> **Probar WordPress sin instalar nada.** [WordPress Playground](https://playground.wordpress.net/) ejecuta un WordPress completo dentro del navegador, sin servidor. Es útil para curiosear el panel o probar un plugin antes de instalarlo, pero todo se borra al cerrar la pestaña.

### 3.4 Licencia

WordPress se distribuye bajo la licencia GNU GPL versión 2 o posterior. Los temas y plugins que se publican en el directorio oficial también deben ser compatibles con la GPL. Sin embargo, muchos temas y plugins comerciales (*premium*) tienen condiciones adicionales para el soporte o las actualizaciones, y las imágenes, fuentes o textos que los acompañan pueden tener licencias diferentes. Comprueba siempre la licencia de cada elemento antes de usarlo y respeta los derechos de autor de los contenidos que publiques.

### 3.5 Arquitectura y requisitos

WordPress es una aplicación web escrita en PHP que guarda la información en una base de datos MySQL o MariaDB. Cuando un visitante pide una página, el proceso es:

```mermaid
sequenceDiagram
    participant N as Navegador
    participant A as Apache
    participant W as WordPress (PHP)
    participant B as MySQL
    N->>A: GET /mi-primera-entrada/
    A->>W: Ejecuta index.php
    W->>B: SELECT de la entrada, menús, ajustes…
    B-->>W: Datos
    W->>W: Elige la plantilla del tema y aplica los plugins
    W-->>A: HTML generado
    A-->>N: Respuesta 200 OK con la página
```

Es decir, las páginas no existen como archivos HTML: se generan en cada petición combinando los datos de la base de datos con las plantillas del tema. Por eso un mismo contenido puede cambiar de aspecto con solo cambiar de tema.

Requisitos recomendados (consulta siempre la [página oficial de requisitos](https://wordpress.org/about/requirements/), porque cambian con cada versión):

| Componente | Recomendación |
| --- | --- |
| PHP | 8.3 o superior, con las extensiones `mysqli`, `curl`, `gd` o `imagick`, `mbstring`, `xml`, `zip` e `intl` |
| Base de datos | MySQL 8.0 o superior, o MariaDB 10.6 o superior |
| Servidor web | Apache con `mod_rewrite` o Nginx |
| Conexión | HTTPS (certificado TLS) |

### 3.6 Estructura de archivos y de la base de datos

![Estructura de archivos y tablas de WordPress](assets/img/ud3/estructura-wordpress.svg)

*Figura: carpetas principales de WordPress y tablas de su base de datos.*

Ideas clave:

- **`wp-admin` y `wp-includes` forman el núcleo**. Se reemplazan en cada actualización: cualquier cambio que hagas en ellos se perderá.
- **`wp-content` es "tuyo"**: temas, plugins y archivos subidos. Junto con la base de datos, es lo que hay que copiar en una copia de seguridad.
- **`wp-config.php` es el archivo más sensible**: contiene el usuario y la contraseña de la base de datos y las claves secretas. Nunca debe publicarse ni compartirse.
- En la base de datos, el contenido (entradas, páginas, menús, plantillas editadas…) vive en `wp_posts`, y los ajustes generales en `wp_options`.

## 4. Instalación de WordPress en Ubuntu Server 24.04

Instalaremos WordPress en una máquina virtual (VM) de VirtualBox con Ubuntu Server 24.04 LTS, sobre la pila que ya conoces: Linux, Apache, MySQL y PHP (LAMP). La VM usará la red NAT de VirtualBox y visualizaremos el sitio desde el navegador del equipo anfitrión con Windows (el *host*) mediante reenvío de puertos.

![Arquitectura de WordPress en VirtualBox con NAT](assets/img/ud3/arquitectura-virtualbox.svg)

*Figura: el navegador del host pide `localhost:8080`; VirtualBox reenvía la petición a la VM a través de la red NAT; dentro, Apache ejecuta WordPress, que consulta MySQL.*

### 4.1 La red NAT y el reenvío de puertos

Con el adaptador de red en modo NAT, VirtualBox actúa como un pequeño *router* para la VM:

- La VM recibe una dirección privada, normalmente `10.0.2.15`, y sale a Internet a través del host (puede descargar paquetes y actualizaciones).
- Para la VM, el host aparece con la dirección `10.0.2.2` (la puerta de enlace de la red NAT).
- Pero el host no puede llegar directamente a `10.0.2.15`: esa red solo existe dentro de VirtualBox.

Para que el navegador de Windows vea el servidor web de la VM, hay que reenviar puertos: le decimos a VirtualBox que lo que llegue a un puerto del host se entregue a un puerto de la VM.

| Nombre | Protocolo | IP anfitrión | Puerto anfitrión | IP invitado | Puerto invitado | Uso |
| --- | --- | --- | --- | --- | --- | --- |
| `ssh` | TCP | `127.0.0.1` | `2222` | *(vacío)* | `22` | Administrar la VM por SSH desde Windows |
| `http` | TCP | `127.0.0.1` | `8080` | *(vacío)* | `8080` | WordPress por HTTP |
| `https` | TCP | `127.0.0.1` | `8443` | *(vacío)* | `8443` | WordPress por HTTPS |
| `pruebas` | TCP | `127.0.0.1` | `8081` | *(vacío)* | `8081` | Sitio de pruebas (apartado 4.11) |

Dos decisiones importantes de esta tabla:

- **IP anfitrión `127.0.0.1`**: los puertos solo se abren para el propio equipo Windows; nadie más de la red del aula o de casa puede conectarse a tu VM.
- **El mismo número de puerto dentro y fuera (8080 → 8080)**: WordPress guarda su dirección (`http://localhost:8080`) en la base de datos y a veces se hace peticiones a sí mismo (tareas programadas, comprobaciones de *Salud del sitio*, la API REST). Si Apache, dentro de la VM, escucha también en el 8080, esa dirección funciona igual desde el host que desde la propia VM. Si reenviáramos 8080 → 80, dentro de la VM `localhost:8080` no respondería y esas funciones fallarían.

**Configurarlo desde la interfaz de VirtualBox:**

1. Selecciona la VM y abre Configuración > Red > Adaptador 1.
2. Comprueba que está habilitado y conectado a NAT.
3. Despliega Avanzadas y pulsa Reenvío de puertos.
4. Añade con el botón + las reglas de la tabla y acepta.

**O desde PowerShell en Windows**, con la VM apagada (sustituye `UbuntuWP` por el nombre de tu VM):

```powershell
cd "C:\Program Files\Oracle\VirtualBox"
.\VBoxManage.exe modifyvm "UbuntuWP" --natpf1 "ssh,tcp,127.0.0.1,2222,,22"
.\VBoxManage.exe modifyvm "UbuntuWP" --natpf1 "http,tcp,127.0.0.1,8080,,8080"
.\VBoxManage.exe modifyvm "UbuntuWP" --natpf1 "https,tcp,127.0.0.1,8443,,8443"
.\VBoxManage.exe modifyvm "UbuntuWP" --natpf1 "pruebas,tcp,127.0.0.1,8081,,8081"
.\VBoxManage.exe showvminfo "UbuntuWP" | Select-String "NIC 1 Rule"
```

Con la VM encendida, el comando equivalente es `.\VBoxManage.exe controlvm "UbuntuWP" natpf1 "http,tcp,127.0.0.1,8080,,8080"`.

> Usaremos la máquina virtual de la UD2, en la que ya está Moodle. Si en la UD2 configuraste el adaptador en modo puente, cámbialo ahora a NAT (con la VM apagada). Moodle seguirá instalado, pero su dirección (`wwwroot`) apunta a la IP del modo puente: si vuelves a necesitarlo, restablece el modo puente. Recursos recomendados para la VM: 2 CPU, 2 GB de RAM como mínimo y al menos 10 GB de disco libre.

### 4.2 Preparar el sistema

Inicia sesión en la VM, actualiza el sistema y ajusta la zona horaria (la usarán los registros, las copias y las publicaciones programadas):

```bash
sudo apt update && sudo apt upgrade -y
sudo timedatectl set-timezone Europe/Madrid
ip -br address
```

El último comando muestra la IP de la VM (`10.0.2.15` en la interfaz `enp0s3`). Comprueba también que la VM tiene salida a Internet con `ping -c 3 wordpress.org`.

Si tienes activado el cortafuegos de Ubuntu (`sudo ufw status`), permite los puertos que vamos a usar:

```bash
sudo ufw allow 22/tcp
sudo ufw allow 8080/tcp
sudo ufw allow 8443/tcp
sudo ufw allow 8081/tcp
```

### 4.3 Conectarse por SSH desde Windows

Trabajar desde una terminal de Windows es más cómodo que desde la consola de VirtualBox: puedes copiar y pegar comandos. Si no instalaste el servidor SSH al instalar Ubuntu, hazlo ahora en la VM:

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

Desde PowerShell en Windows, conéctate al puerto reenviado (cambia `usuario` por tu usuario de Ubuntu):

```powershell
ssh -p 2222 usuario@localhost
```

La primera vez te pedirá confirmar la huella del servidor: escribe `yes`. Para copiar archivos entre la VM y Windows usaremos `scp` con el mismo puerto (en mayúscula: `-P 2222`).

### 4.4 Comprobar Apache, MySQL y PHP

Usaremos la misma máquina virtual de la UD2: Apache, PHP 8.3 y MySQL 8.4 ya se instalaron y configuraron para Moodle en el apartado [7.1 Comprobar, actualizar e instalar los servicios necesarios](ud2.md#71-comprobar-actualizar-e-instalar-los-servicios-necesarios) de la UD2. No hay que reinstalarlos: basta con comprobar que siguen funcionando y añadir lo poco que WordPress necesita y Moodle no.

> Si trabajas con una máquina virtual nueva, sigue primero el apartado 7.1 de la UD2 para instalar los servicios. WordPress funciona tanto con el MySQL 8.0 de los repositorios de Ubuntu como con el MySQL 8.4 instalado en la UD2, así que la actualización de MySQL no es imprescindible para esta unidad.

**Paso 1. Comprobar que los servicios están activos y sus versiones:**

```bash
sudo apt update && sudo apt upgrade -y
sudo systemctl is-active apache2 mysql
sudo apache2ctl configtest
apache2 -v
php -v
sudo mysql -NBe 'SELECT VERSION();'
```

Apache y MySQL deben aparecer como `active`, la prueba de Apache debe indicar `Syntax OK`, PHP debe ser la versión 8.3 o superior y MySQL, la 8.0 o superior. Si algún servicio está inactivo, arráncalo con `sudo systemctl enable --now apache2 mysql`.

**Paso 2. Comprobar las extensiones de PHP.** WordPress utiliza las mismas que Moodle (`mysqli`, `curl`, `gd`, `intl`, `mbstring`, `xml`, `zip`), y además aprovecha `imagick` (mejor tratamiento de imágenes) y `bcmath`:

```bash
php -m | grep -E -i 'mysqli|curl|gd|intl|mbstring|xml|zip|imagick|bcmath'
dpkg -s php-imagick php-bcmath unzip 2>/dev/null | grep -E '^(Package|Status)'
```

Instala solo lo que falte (`apt` mantiene lo que ya está instalado) y reinicia Apache para que cargue las nuevas extensiones:

```bash
sudo apt install -y php-imagick php-bcmath unzip
sudo systemctl restart apache2
```

**Paso 3. Revisar la configuración de PHP.** En la UD2 ya se ampliaron en `/etc/php/8.3/apache2/php.ini` los límites de subida de archivos (`upload_max_filesize = 100M` y `post_max_size = 110M`), que también le sirven a WordPress para subir imágenes, temas y archivos de importación. Compruébalo junto con la memoria y el tiempo de ejecución:

```bash
grep -E '^[[:space:]]*(upload_max_filesize|post_max_size|memory_limit|max_execution_time)[[:space:]]*=' /etc/php/8.3/apache2/php.ini
```

Si `memory_limit` es inferior a `256M` o `max_execution_time` inferior a `120`, ajústalos (por ejemplo, para importaciones grandes o al instalar plugins pesados) con el mismo método que en la UD2 y reinicia Apache:

```bash
sudo sed -i -E 's/^[[:space:]]*;?[[:space:]]*memory_limit[[:space:]]*=.*/memory_limit = 256M/' /etc/php/8.3/apache2/php.ini
sudo sed -i -E 's/^[[:space:]]*;?[[:space:]]*max_execution_time[[:space:]]*=.*/max_execution_time = 120/' /etc/php/8.3/apache2/php.ini
sudo systemctl restart apache2
```

Estos cambios afectan a todo el PHP de Apache, por lo que también se aplican a Moodle. Son valores compatibles con ambas aplicaciones.

### 4.5 Crear la base de datos

En Ubuntu, el usuario `root` de MySQL se autentica con el sistema, así que puedes entrar con `sudo mysql`. Crea una base de datos y un usuario exclusivo para WordPress, con permisos solo sobre ella. No reutilices la base de datos ni el usuario de Moodle: cada aplicación debe tener los suyos, de modo que un fallo de seguridad en una no comprometa los datos de la otra.

```bash
sudo mysql
```

```sql
CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'Cambia_Esta_Clave_2026!';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Comprueba que el nuevo usuario puede conectarse:

```bash
mysql -u wpuser -p -e "SHOW DATABASES;"
```

> El usuario se crea como `'wpuser'@'localhost'`: solo puede conectarse desde la propia VM. MySQL no debe ser accesible desde fuera, por eso no reenviamos el puerto 3306.

### 4.6 Descargar WordPress

Descarga la última versión en español desde el sitio oficial, descomprímela y colócala en `/var/www/wordpress`:

```bash
cd /tmp
wget https://es.wordpress.org/latest-es_ES.tar.gz
tar -xzf latest-es_ES.tar.gz
sudo mv wordpress /var/www/wordpress
```

Asigna los archivos al usuario de Apache (`www-data`) y unos permisos razonables: directorios `755` y archivos `644`.

```bash
sudo chown -R www-data:www-data /var/www/wordpress
sudo find /var/www/wordpress -type d -exec chmod 755 {} \;
sudo find /var/www/wordpress -type f -exec chmod 644 {} \;
```

Que los archivos pertenezcan a `www-data` permite que WordPress instale plugins, temas y actualizaciones desde el panel sin pedir credenciales FTP.

### 4.7 Configurar Apache

**Paso 1. Hacer que Apache escuche en el puerto 8080.** Edita `/etc/apache2/ports.conf`:

```bash
sudo nano /etc/apache2/ports.conf
```

Debajo de `Listen 80`, añade:

```apache
Listen 8080
```

**Paso 2. Crear el sitio virtual de WordPress:**

```bash
sudo nano /etc/apache2/sites-available/wordpress.conf
```

```apache
<VirtualHost *:8080>
    ServerName localhost
    DocumentRoot /var/www/wordpress

    <Directory /var/www/wordpress>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/wordpress_error.log
    CustomLog ${APACHE_LOG_DIR}/wordpress_access.log combined
</VirtualHost>
```

- `AllowOverride All` permite que WordPress use su archivo `.htaccess` para los enlaces permanentes.
- Los registros propios (`wordpress_access.log`) nos servirán en el apartado 14 para obtener informes de acceso.

**Paso 3. Activar el sitio y el módulo `rewrite`, y recargar Apache:**

```bash
sudo a2ensite wordpress
sudo a2enmod rewrite
sudo apache2ctl configtest
sudo systemctl restart apache2
```

`configtest` debe responder `Syntax OK`. El sitio de Moodle de la UD2 sigue en el puerto 80 y WordPress está en el 8080: son sitios virtuales distintos y no interfieren entre sí.

**Paso 4. Comprobar que Apache responde**, primero dentro de la VM y después desde Windows:

```bash
sudo ss -tlnp | grep apache2
curl -I http://localhost:8080
```

```powershell
Test-NetConnection localhost -Port 8080
```

El primer comando debe mostrar Apache escuchando en los puertos 80 y 8080; `curl` debe devolver una respuesta HTTP (`302 Found` hacia el instalador); y en Windows debe aparecer `TcpTestSucceeded : True`. Si da `False`, revisa las reglas de reenvío de puertos de VirtualBox y el cortafuegos de Ubuntu.

### 4.8 El instalador web

En el navegador de Windows, abre `http://localhost:8080`. WordPress detecta que no existe `wp-config.php` y lanza el asistente:

1. **Idioma**: español.
2. **Datos de la base de datos**:

| Campo | Valor |
| --- | --- |
| Nombre de la base de datos | `wordpress` |
| Nombre de usuario | `wpuser` |
| Contraseña | la que definiste |
| Servidor de la base de datos | `localhost` |
| Prefijo de tabla | `wp_` (puedes cambiarlo, p. ej. `iaw_`) |

3. WordPress crea `wp-config.php` con esos datos y con unas claves secretas aleatorias. Pulsa Ejecutar la instalación.
4. **Datos del sitio**: título, nombre de usuario administrador (no uses `admin`), contraseña robusta y correo electrónico. Como es un sitio de laboratorio, marca Pedir a los motores de búsqueda que no indexen este sitio.
5. Inicia sesión en `http://localhost:8080/wp-admin`.

WordPress ha guardado `http://localhost:8080` como dirección del sitio: accede siempre con esa URL. Si entraras con otra (por ejemplo, `http://127.0.0.1:8080`), WordPress te redirigiría a la guardada.

Por último, protege el archivo de configuración para que solo lo lean su propietario y el grupo:

```bash
sudo chmod 640 /var/www/wordpress/wp-config.php
```

### 4.9 Administrar desde la terminal: WP-CLI

WP-CLI es la herramienta oficial de línea de comandos de WordPress. Permite hacer desde la terminal casi todo lo que se hace en el panel, y es imprescindible para automatizar copias y actualizaciones.

```bash
curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
php wp-cli.phar --info
chmod +x wp-cli.phar
sudo mv wp-cli.phar /usr/local/bin/wp
```

Ejecútala siempre como el usuario de Apache e indicando la ruta del sitio:

```bash
sudo -u www-data wp --path=/var/www/wordpress core version
sudo -u www-data wp --path=/var/www/wordpress option get siteurl
sudo -u www-data wp --path=/var/www/wordpress plugin list
```

Para escribir menos, puedes crear un alias en tu `~/.bashrc`:

```bash
echo "alias wp='sudo -u www-data /usr/local/bin/wp --path=/var/www/wordpress'" >> ~/.bashrc
source ~/.bashrc
wp core version
```

En el resto de la unidad usaremos ese alias.

### 4.10 HTTPS con un certificado autofirmado

Un sitio real debe usar HTTPS. En producción, el certificado lo emite una autoridad de certificación como Let's Encrypt para un nombre de dominio público. Nuestro sitio solo es accesible en `localhost`, así que crearemos un certificado autofirmado: cifra la conexión igual, pero el navegador avisará de que no lo firma ninguna autoridad de confianza.

**Paso 1. Generar el certificado y su clave privada** (válidos un año, para `localhost`):

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/wordpress.key \
  -out /etc/ssl/certs/wordpress.crt \
  -subj "/C=ES/ST=Andalucia/O=IAW/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

**Paso 2. Escuchar en el puerto 8443.** En `/etc/apache2/ports.conf`, añade debajo de `Listen 8080`:

```apache
Listen 8443
```

**Paso 3. Crear el sitio HTTPS y redirigir el HTTP.** Edita `wordpress.conf` para que quede así:

```apache
<VirtualHost *:8080>
    ServerName localhost
    # Todo lo que llegue por HTTP se redirige a HTTPS
    Redirect permanent / https://localhost:8443/
</VirtualHost>

<VirtualHost *:8443>
    ServerName localhost
    DocumentRoot /var/www/wordpress

    SSLEngine on
    SSLCertificateFile    /etc/ssl/certs/wordpress.crt
    SSLCertificateKeyFile /etc/ssl/private/wordpress.key

    <Directory /var/www/wordpress>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/wordpress_error.log
    CustomLog ${APACHE_LOG_DIR}/wordpress_access.log combined
</VirtualHost>
```

```bash
sudo a2enmod ssl
sudo apache2ctl configtest
sudo systemctl restart apache2
```

**Paso 4. Indicar a WordPress su nueva dirección** y actualizar los enlaces ya guardados en el contenido:

```bash
wp option update home 'https://localhost:8443'
wp option update siteurl 'https://localhost:8443'
wp search-replace 'http://localhost:8080' 'https://localhost:8443' --all-tables --dry-run
wp search-replace 'http://localhost:8080' 'https://localhost:8443' --all-tables
```

`search-replace` cambia las direcciones también dentro de los datos serializados; `--dry-run` muestra antes cuántos cambios haría sin aplicarlos.

**Paso 5. Comprobar.** Abre `https://localhost:8443` en Windows. El navegador mostrará un aviso (*"La conexión no es privada"*): es lo esperado con un certificado autofirmado. Pulsa Configuración avanzada > Continuar a localhost. Comprueba también que `http://localhost:8080` te lleva a la versión HTTPS.

> **Opcional: evitar el aviso en Edge y Chrome.** Copia el certificado (¡solo el `.crt`, nunca la clave!) a Windows y añádelo a las entidades de confianza de tu usuario. Desde PowerShell:
>
> ```powershell
> scp -P 2222 usuario@localhost:/etc/ssl/certs/wordpress.crt .
> Import-Certificate -FilePath .\wordpress.crt -CertStoreLocation Cert:\CurrentUser\Root
> ```
>
> Firefox usa su propio almacén de certificados: allí se importa desde *Ajustes > Privacidad y seguridad > Ver certificados > Autoridades*.

### 4.11 Un segundo sitio de pruebas

Más adelante necesitaremos un sitio de pruebas (*staging*) para comprobar importaciones y actualizaciones sin arriesgar el sitio principal. Con WP-CLI se monta en un par de minutos en la misma VM, en el puerto 8081.

```bash
# 1. Base de datos (el mismo usuario wpuser tendrá permisos también sobre ella)
sudo mysql -e "CREATE DATABASE wp_pruebas DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL PRIVILEGES ON wp_pruebas.* TO 'wpuser'@'localhost'; FLUSH PRIVILEGES;"

# 2. Descargar, configurar e instalar WordPress con WP-CLI
sudo mkdir -p /var/www/pruebas
sudo chown www-data:www-data /var/www/pruebas
WPP="sudo -u www-data /usr/local/bin/wp --path=/var/www/pruebas"
$WPP core download --locale=es_ES
$WPP config create --dbname=wp_pruebas --dbuser=wpuser --prompt=dbpass
$WPP core install --url=http://localhost:8081 --title="Sitio de pruebas" \
  --admin_user=profe --admin_email=profe@ejemplo.com --prompt=admin_password
```

`--prompt` hace que WP-CLI pida la contraseña por teclado en lugar de escribirla en el comando (y, por tanto, en el historial).

Después añade `Listen 8081` en `ports.conf` y crea el sitio `/etc/apache2/sites-available/pruebas.conf`:

```apache
<VirtualHost *:8081>
    ServerName localhost
    DocumentRoot /var/www/pruebas
    <Directory /var/www/pruebas>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

```bash
sudo a2ensite pruebas
sudo systemctl restart apache2
```

El sitio de pruebas estará en `http://localhost:8081` desde Windows.

### 4.12 Apagar la VM e instantáneas

- Apaga la VM correctamente con `sudo poweroff` (o *Máquina > Apagado ACPI*). Cerrarla "a lo bruto" puede dañar la base de datos.
- Una instantánea de VirtualBox (Máquina > Instantáneas > Tomar) guarda el estado completo de la VM en ese momento. Haz una al terminar la instalación: si algo se estropea en las prácticas, podrás volver a ella con Restaurar.
- Para entregar o trasladar la VM completa, usa Archivo > Exportar servicio virtualizado (genera un archivo `.ova`).

### **Práctica 1:** instalación de WordPress en Ubuntu Server 24.04

**Enunciado**

Instala WordPress en una máquina virtual de VirtualBox con Ubuntu Server 24.04 siguiendo el apartado 4, y deja el sitio accesible desde el navegador del equipo anfitrión con Windows mediante la red NAT y el reenvío de puertos.

**Debes realizar:**

1. Configurar la red NAT de la VM con las reglas de reenvío de puertos necesarias (SSH, HTTP y HTTPS), limitadas a `127.0.0.1`.
2. Conectarte a la VM por SSH desde PowerShell.
3. Comprobar que Apache, PHP y MySQL instalados en la UD2 funcionan, añadir las extensiones de PHP que falten y crear la base de datos y el usuario exclusivo de WordPress.
4. Instalar WordPress en español y completar el asistente con un usuario administrador que no se llame `admin`.
5. Instalar WP-CLI y obtener con él la versión de WordPress, la URL del sitio y la lista de plugins.
6. Configurar HTTPS con un certificado autofirmado y la redirección de HTTP a HTTPS.
7. Ir a Herramientas > Salud del sitio y resolver o justificar los avisos que aparezcan.
8. Tomar una instantánea de la VM con la instalación terminada.

**Entrega:** un documento con capturas de cada paso (VirtualBox, terminal y navegador), una explicación breve de cómo funciona la red NAT y por qué es necesario el reenvío de puertos, y una tabla con los problemas encontrados y su solución. No incluyas contraseñas: tápalas en las capturas.

**Comprobación final:** desde Windows, `https://localhost:8443` carga el sitio, `http://localhost:8080` redirige a la versión HTTPS y puedes iniciar sesión en el panel.

## 5. El panel de administración

Todo WordPress se administra desde el panel, en `https://localhost:8443/wp-admin`. Si no has iniciado sesión, WordPress te lleva primero a la pantalla de acceso (`wp-login.php`), donde también está el enlace para recuperar la contraseña.

Todas las pantallas del panel tienen la misma estructura:

- **Barra de herramientas:** la franja negra superior. De izquierda a derecha contiene el logotipo de WordPress (enlaces a la documentación y a WordPress.org), el nombre del sitio (lleva a la web pública), el icono de actualizaciones pendientes, el buscador de comandos (Ctrl+K), los comentarios pendientes, el botón + Añadir (entrada, medio, página o usuario) y, a la derecha, el saludo con tu nombre, que despliega tu perfil y Cerrar sesión. También aparece encima de la web pública mientras tienes la sesión iniciada.
- **Buscador de comandos (Ctrl+K):** abre un cuadro en el que puedes escribir lo que quieres hacer o adónde quieres ir («añadir entrada», «plugins», «enlaces permanentes») y saltar directamente a esa pantalla.
- **Menú lateral:** las secciones del panel. La sección activa se resalta y muestra su submenú. Al final, Cerrar menú lo pliega para dejar más espacio de trabajo.
- **Avisos:** debajo de la barra aparecen los mensajes importantes, como que hay una versión nueva de WordPress disponible.
- **Área de trabajo:** el contenido de la sección elegida. Arriba a la derecha suelen aparecer dos pestañas: Opciones de pantalla, para elegir qué columnas o cajas se muestran y cuántos elementos por página, y Ayuda, con una explicación de la pantalla actual.

El menú que ve cada usuario depende de su rol: un autor solo verá Escritorio, Entradas, Medios, Comentarios, Perfil y Herramientas, mientras que el administrador lo ve todo. Además, muchos plugins añaden sus propios menús (por ejemplo, *Contacto*, *SEO* o *UpdraftPlus*).

| Menú | Para qué sirve | Se estudia en |
| --- | --- | --- |
| Escritorio | Resumen del sitio y actualizaciones | 5.1 y 13 |
| Entradas | Noticias y artículos fechados, con categorías y etiquetas | 5.2 y 6 |
| Medios | Biblioteca de imágenes, vídeos, PDF y otros archivos | 5.3 y 6.4 |
| Páginas | Contenido estable: inicio, contacto, aviso legal… | 5.4 y 6 |
| Comentarios | Moderación de los comentarios de los visitantes | 5.5 |
| Apariencia | Temas, editor del sitio y fuentes | 5.6 y 7 |
| Plugins | Instalar, activar, actualizar y eliminar complementos | 5.7 y 8 |
| Usuarios | Cuentas, roles y perfiles | 5.8 y 9 |
| Herramientas | Importar, exportar, Salud del sitio, datos personales y editores de archivos | 5.9, 11 y 14 |
| Ajustes | Configuración general del sitio | 5.10 |

> Las capturas de este apartado están hechas sobre una instalación recién terminada de WordPress 7.1, por eso las listas solo muestran el contenido de ejemplo que crea WordPress al instalarse: la entrada «¡Hola, mundo!», la «Página de ejemplo», un comentario y los plugins Akismet y Hello Dolly. A medida que añadas contenido, las pantallas se irán llenando.

### 5.1 Escritorio

Es la primera pantalla que aparece al entrar en el panel.

![Escritorio de WordPress](assets/img/ud3/captura-escritorio.png)

*Figura: el Escritorio de WordPress 7.1.*

El área de trabajo está formada por cajas que se pueden arrastrar para cambiarlas de sitio, plegar con sus flechas o, desde Opciones de pantalla, ocultar:

- **Estado de salud del sitio:** resumen del estado técnico, con enlace al informe completo (5.9). Justo después de instalar aparece vacío hasta que se ejecutan las primeras comprobaciones.
- **De un vistazo:** número de entradas, páginas y comentarios, versión de WordPress y tema activo, con un botón para actualizar si hay una versión nueva. Si marcaste en la instalación que los buscadores no indexen el sitio, aquí aparece el aviso *Motores de búsqueda disuadidos*.
- **Actividad:** publicaciones recientes, entradas programadas y comentarios recientes, con acciones rápidas de moderación.
- **Borrador rápido:** escribir el título y el texto de una idea y guardarla como borrador sin abrir el editor.
- **Eventos y noticias de WordPress:** próximos encuentros de la comunidad cerca de ti (WordCamps y Meetups) y noticias oficiales.
- **Te damos la bienvenida:** en el primer acceso aparece además un panel con accesos directos para empezar a configurar el sitio. Se puede cerrar y recuperar desde Opciones de pantalla.

Submenús:

- **Inicio:** el propio escritorio.
- **Actualizaciones:** lista de todo lo que se puede actualizar (WordPress, plugins, temas y traducciones) y permite hacerlo desde ahí. El número junto al menú indica cuántas actualizaciones hay pendientes. Lo estudiaremos en el apartado 13.

### 5.2 Entradas

En Entradas se gestionan las noticias y artículos del sitio.

![Pantalla Entradas de WordPress](assets/img/ud3/captura-entradas.png)

*Figura: la pantalla Todas las entradas.*

- **Botón Añadir entrada:** junto al título de la pantalla, abre el editor de bloques con una entrada nueva.
- **Filtros por estado:** encima de la tabla, muestran todas las entradas o solo las de un estado. En una instalación nueva solo aparecen *Todo* y *Publicado*; según vayas creando contenido aparecerán *Borrador*, *Programada*, *Pendiente*, *Privada* y *Papelera*, con el número de entradas de cada uno.
- **Buscador:** a la derecha, encuentra entradas por palabras del título o del contenido.
- **Acciones en lote y filtros:** marca varias entradas con las casillas y aplícales a la vez una acción (*Editar* o *Mover a la papelera*). Los desplegables filtran la lista por mes o por categoría.
- **Tabla de entradas:** cada fila muestra el título, el autor, las categorías, las etiquetas, el número de comentarios (el bocadillo) y la fecha con su estado. Las columnas con flechas se pueden ordenar pulsando en su encabezado.
- **Acciones de la fila:** aparecen bajo el título al pasar el ratón por encima.
  - *Editar* abre el editor.
  - *Edición rápida* permite cambiar sin salir de la lista el título, el *slug* (la parte final de la URL), la fecha, el autor, las categorías, las etiquetas, el estado y si admite comentarios.
  - *Papelera* la envía a la papelera, donde se conserva 30 días antes de borrarse definitivamente. Desde el filtro *Papelera* se puede restaurar.
  - *Ver* la abre en la web pública (o *Vista previa*, si aún no está publicada).

Submenús:

- **Todas las entradas:** la lista de la captura.
- **Añadir entrada:** abre el editor de bloques con una entrada nueva (apartado 6).
- **Categorías:** crear, editar y borrar categorías. Cada una tiene nombre, *slug*, categoría superior (para crear jerarquías como *Noticias > Eventos*) y descripción. La categoría por defecto (*Sin categoría*) no se puede borrar, pero sí cambiarle el nombre.
- **Etiquetas:** lo mismo para las etiquetas, que no tienen jerarquía.

### 5.3 Medios

Medios es la biblioteca de todos los archivos subidos al sitio: imágenes, documentos, audio y vídeo.

![Pantalla Biblioteca de medios de WordPress](assets/img/ud3/captura-medios.png)

*Figura: la Biblioteca de medios, todavía vacía.*

- **Botón Añadir medios:** abre la zona para subir archivos. Basta con arrastrarlos desde el explorador de Windows o pulsar *Seleccionar archivos*. El tamaño máximo lo fija `upload_max_filesize` de PHP (apartado 4.4).
- **Tipo de vista:** los dos iconos de la izquierda cambian entre la vista de lista (tabla con nombre, autor, entrada a la que está adjunto y fecha) y la de cuadrícula (miniaturas).
- **Filtros:** por tipo de archivo (imágenes, audio, vídeo, documentos, hojas de cálculo, archivos sin adjuntar) o por mes.
- **Selección en lotes:** permite marcar varios archivos para borrarlos a la vez.
- **Buscar medios:** encuentra archivos por su nombre o título.
- **Detalles del adjunto:** al pulsar sobre una miniatura se abre una ventana con el nombre, la fecha, el peso y las dimensiones del archivo, y sus campos editables:
  - *Texto alternativo:* descripción de la imagen para lectores de pantalla y buscadores. Es el campo más importante.
  - *Título*, *Leyenda* (texto que puede mostrarse bajo la imagen) y *Descripción*.
  - *URL del archivo* y el botón *Copiar URL*, para enlazarlo desde cualquier sitio.
  - *Editar imagen:* recortar, girar, voltear y escalar la imagen sin programas externos.
  - *Eliminar permanentemente:* borra el archivo del servidor. Los medios no pasan por la papelera, así que esta acción no se puede deshacer.

Submenús:

- **Biblioteca:** la pantalla de la captura.
- **Añadir medios:** la página para subir archivos.

Los archivos también se suben directamente desde el editor, al insertar un bloque de Imagen, Galería o Archivo; en ese caso aparecen igualmente en la biblioteca.

### 5.4 Páginas

Páginas funciona como Entradas, pero para el contenido estable del sitio.

![Pantalla Páginas de WordPress](assets/img/ud3/captura-paginas.png)

*Figura: la pantalla Todas las páginas con las dos páginas que crea la instalación.*

- **Botón Añadir página, filtros, buscador y acciones en lote:** funcionan igual que en Entradas. Las páginas no tienen categorías ni etiquetas, así que no aparecen esas columnas ni ese filtro.
- **Estados especiales:** WordPress indica junto al título las páginas que cumplen una función. En la captura, *Política de privacidad* aparece como *Borrador, Página de política de privacidad*: WordPress la crea al instalarse, pero sin publicar, para que la completes. Otros estados especiales son *Portada* (la página de inicio) y *Página de entradas* (donde se listan las noticias); se asignan en Ajustes > Lectura y Ajustes > Privacidad.
- **Jerarquía:** una página puede tener una página superior. Las páginas hijas aparecen en la lista con un guion delante, y su URL incluye la de la página superior: si *Desarrollo web* es hija de *Cursos*, su dirección será `/cursos/desarrollo-web/`.
- **Acciones de la fila:** las mismas que en Entradas. La *Edición rápida* de una página permite, además, cambiar la página superior, el orden y la plantilla que usa.

Submenús:

- **Todas las páginas:** la lista de la captura.
- **Añadir página:** abre el editor de bloques con una página nueva.

### 5.5 Comentarios

Desde aquí se moderan los comentarios que dejan los visitantes en las entradas.

![Pantalla Comentarios de WordPress](assets/img/ud3/captura-comentarios.png)

*Figura: la pantalla Comentarios con el comentario de ejemplo de la instalación.*

- **Filtros:** *Todos*, *Míos*, *Pendientes*, *Aprobado*, *Spam* y *Papelera*. Cuando hay comentarios pendientes, el menú lateral y la barra de herramientas muestran un número junto al icono de comentarios.
- **Columnas:** el autor (con su avatar, web y correo), el texto del comentario, la entrada en la que se escribió (*En respuesta a*) y la fecha de envío.
- **Comentarios pendientes:** se distinguen por su fondo amarillo y una barra a la izquierda. No son visibles en la web hasta que se aprueban.
- **Acciones de moderación:** aparecen bajo el texto al pasar el ratón.
  - *Aprobar* o *No aprobar*: lo publica o lo devuelve a pendiente.
  - *Responder*: escribe una respuesta sin salir de la lista.
  - *Edición rápida* y *Editar*: corrigen el texto o los datos del autor.
  - *Spam*: lo marca como correo basura (los plugins antispam, como Akismet, aprenden de esta marca).
  - *Papelera*: lo elimina.

Cómo se comportan los comentarios (si se permiten, si requieren aprobación, si se cierran en entradas antiguas) se decide en Ajustes > Comentarios (5.10).

### 5.6 Apariencia

Apariencia controla el aspecto del sitio.

![Pantalla Temas de WordPress](assets/img/ud3/captura-temas.png)

*Figura: Apariencia > Temas con los temas por defecto de WordPress.*

- **Tema activo:** aparece el primero, con su nombre en la franja azul (*Activo: Twenty Twenty-Five*). El botón *Personalizar* abre el editor del sitio para modificarlo.
- **Otros temas instalados:** al pasar el ratón sobre ellos aparecen *Activar* y *Vista previa en vivo* (para ver cómo quedaría el sitio sin cambiar el tema). Pulsando sobre la miniatura se abren los *Detalles del tema*, con su versión, autor, descripción y el enlace *Borrar*.
- **Añadir tema:** el botón junto al título y la tarjeta con el símbolo + abren el buscador del directorio oficial de temas y la opción *Subir tema* para instalar uno desde un archivo `.zip`.
- **Buscar temas instalados:** útil cuando hay muchos temas.

Submenús en un tema de bloques:

- **Temas:** la pantalla de la captura.
- **Editor:** el editor del sitio, donde se modifican la navegación, los estilos globales, las plantillas y los patrones. Lo estudiaremos a fondo en el apartado 7.
- **Fuentes:** la biblioteca de tipografías del sitio. Permite activar las fuentes que trae el tema, instalar otras de Google Fonts o subir archivos de fuentes propios para usarlos luego en los estilos.

Si el tema activo es clásico, en lugar de *Editor* aparecen *Personalizar*, *Widgets* y *Menús*.

### 5.7 Plugins

En Plugins se gestionan los complementos instalados.

![Pantalla Plugins de WordPress](assets/img/ud3/captura-plugins.png)

*Figura: la pantalla Plugins instalados con los dos plugins que trae WordPress.*

- **Botón Añadir plugin:** abre el buscador del directorio oficial de plugins.
- **Filtros:** *Todos*, *Activos*, *Inactivos*, *Actualización disponible* y *Actualizaciones automáticas activadas o desactivadas*. Solo aparecen los que tienen algún plugin.
- **Acciones del plugin:** bajo su nombre, *Activar* o *Desactivar*, *Borrar* (solo cuando está desactivado) y, en muchos plugins, un enlace directo a sus *Ajustes*. Los plugins activos se muestran con fondo azulado y una barra a la izquierda.
- **Descripción:** qué hace el plugin, su versión, su autor y el enlace *Ver detalles*, que abre su ficha del directorio oficial (descripción, valoraciones, compatibilidad y registro de cambios).
- **Actualizaciones automáticas:** el enlace de la última columna activa o desactiva que WordPress actualice ese plugin por su cuenta cuando salga una versión nueva.
- **Aviso de actualización:** cuando existe una versión nueva de un plugin, aparece debajo de su fila una franja amarilla desde la que se pueden ver las novedades y actualizar con un clic.

Los dos plugins de la captura vienen con WordPress: Akismet (antispam, necesita una clave de su servicio) y Hello Dolly (un ejemplo sin utilidad real). Si no los vas a usar, lo recomendable es borrarlos.

Submenús:

- **Plugins instalados:** la lista de la captura.
- **Añadir plugin:** busca e instala plugins del directorio oficial, con pestañas de destacados, populares y recomendados, o sube un plugin en `.zip` con el botón *Subir plugin*.

### 5.8 Usuarios

En Usuarios se gestionan las cuentas que pueden entrar en el panel.

![Pantalla Usuarios de WordPress](assets/img/ud3/captura-usuarios.png)

*Figura: la pantalla Todos los usuarios.*

- **Botón Añadir usuario:** abre el formulario para crear una cuenta.
- **Filtros por rol:** muestran solo los usuarios de un perfil concreto (*Administrador*, *Editor*, *Autor*…). Solo aparecen los roles que tienen algún usuario.
- **Cambiar perfil a…:** marca varios usuarios con las casillas y cámbiales el rol a la vez.
- **Columnas:** nombre de usuario, nombre (vacío si no se ha rellenado en el perfil), correo electrónico, perfil (el rol) y número de entradas publicadas.
- **Acciones del usuario:** al pasar el ratón, *Editar* su perfil, *Ver* sus publicaciones, *Enviar restablecimiento de contraseña* (le llega un correo para crear una nueva) y *Borrar*. Al borrar un usuario, WordPress pregunta a quién atribuir sus entradas para no perderlas.

Submenús:

- **Todos los usuarios:** la lista de la captura.
- **Añadir usuario:** formulario con nombre de usuario (no se puede cambiar después), correo, nombre y apellidos, web, contraseña (WordPress propone una segura), la casilla para enviar un aviso por correo al nuevo usuario y el perfil (rol).
- **Perfil:** los datos de tu propia cuenta: esquema de colores del panel, si quieres ver la barra de herramientas en la web, nombre público, correo, biografía, cambio de contraseña, *contraseñas de aplicación* (para que otros programas accedan por la API REST) y el botón *Cerrar el resto de sesiones*, útil si has iniciado sesión en un equipo ajeno.

Los roles y permisos se explican en detalle en el apartado 9.

### 5.9 Herramientas

Herramientas reúne utilidades de mantenimiento. La más importante es Salud del sitio.

![Pantalla Salud del sitio de WordPress](assets/img/ud3/captura-salud.png)

*Figura: Herramientas > Salud del sitio en una instalación recién hecha.*

- **Indicador de salud:** valoración global del estado técnico del sitio. En la captura aparece *Necesita mejoras*; cuando todo está correcto pasa a *Bien*.
- **Pestañas Estado e Información:** *Estado* muestra los problemas detectados; *Información* recoge todos los datos técnicos del sitio y del servidor (versiones de WordPress, PHP y MySQL, rutas, permisos, plugins, constantes de `wp-config.php`…) con un botón para *Copiar la información del sitio al portapapeles*, muy útil para pedir soporte.
- **Errores críticos y mejoras recomendadas:** cada problema se despliega con una explicación y cómo resolverlo, y lleva una etiqueta con su categoría (seguridad, rendimiento). En la captura hay un error crítico (hay una actualización de WordPress pendiente) y cinco mejoras recomendadas, entre ellas eliminar los plugins y temas que no se usan.

Submenús:

- **Herramientas disponibles:** utilidades varias, como el conversor de categorías a etiquetas.
- **Importar y Exportar:** mover contenidos entre sitios (apartado 11).
- **Salud del sitio:** la pantalla de la captura. El número junto al menú indica los errores críticos.
- **Exportar los datos personales y Borrar los datos personales:** atender las solicitudes que el RGPD reconoce a las personas usuarias. Se introduce el correo de la persona, WordPress le envía un mensaje para confirmar la solicitud y, una vez confirmada, genera un archivo con sus datos o los elimina.
- **Editor de archivos de temas y Editor de archivos de plugins:** permiten modificar el código de temas y plugins desde el navegador. Son peligrosos: un error de sintaxis puede dejar el sitio inaccesible, y si alguien consigue entrar como administrador puede usarlos para inyectar código malicioso. Los desactivaremos con `DISALLOW_FILE_EDIT` (apartado 13.3), y entonces dejarán de aparecer en el menú.

### 5.10 Ajustes

Antes de crear contenido, conviene revisar los Ajustes. Cambiarlos más tarde, especialmente los enlaces permanentes, puede romper enlaces ya compartidos.

![Pantalla Ajustes generales de WordPress](assets/img/ud3/captura-ajustes.png)

*Figura: Ajustes > Generales (la pantalla continúa hacia abajo con el perfil predeterminado, el idioma, la zona horaria y los formatos de fecha y hora).*

- **Título del sitio y descripción corta:** el nombre del sitio y su lema. Aparecen en la cabecera, en la pestaña del navegador y en los resultados de los buscadores.
- **Icono del sitio:** la imagen que se muestra en la pestaña del navegador y en los favoritos. Debe ser cuadrada y de al menos 512 × 512 píxeles.
- **Direcciones de WordPress y del sitio:** la URL de la instalación y la de la web pública. Normalmente son la misma. Cambiarlas mal deja el sitio inaccesible; si ocurre, se corrige con WP-CLI (`wp option update home …` y `wp option update siteurl …`).
- **Correo electrónico de administración:** recibe los avisos del sitio (actualizaciones, nuevos usuarios, errores). Si lo cambias, WordPress pide confirmarlo desde la nueva dirección.
- **Miembros:** si se marca *Cualquiera puede registrarse*, cualquier visitante puede crear una cuenta con el *Perfil predeterminado* indicado debajo. Déjalo desmarcado salvo que lo necesites.
- **Idioma, zona horaria y formatos:** afectan a la fecha de las publicaciones, a las entradas programadas y a los registros.

Cada submenú de Ajustes agrupa un tipo de configuración:

| Ajuste | Qué revisar |
| --- | --- |
| **Generales** | Título y descripción, icono, direcciones, correo de administración, registro de usuarios, idioma, zona horaria (`Madrid`) y formato de fecha. |
| **Conectores** | Conexiones del sitio con servicios externos, como proveedores de inteligencia artificial, y sus claves de acceso. |
| **Escritura** | Categoría y formato de entrada por defecto. |
| **Lectura** | Qué muestra la portada (últimas entradas o una página estática, y cuál es la página de entradas), número de entradas por página, número de elementos y texto completo o extracto en el feed, y visibilidad para los buscadores. |
| **Comentarios** | Si se permiten, si requieren aprobación manual, datos obligatorios del autor, cierre automático en entradas antiguas, avisos por correo y avatares. |
| **Medios** | Tamaños en los que WordPress recorta automáticamente las imágenes subidas y si se organizan en carpetas por año y mes. |
| **Enlaces permanentes** | Estructura de las URL. Elige *Nombre de la entrada* (`/mi-primera-entrada/`): es legible y mejor para el SEO. |
| **Privacidad** | Página de política de privacidad del sitio, con una guía para redactarla. |

Puedes consultar o cambiar cualquier ajuste también con WP-CLI:

```bash
wp option get blogname
wp option update timezone_string 'Europe/Madrid'
wp rewrite structure '/%postname%/'
```

## 6. Creación de contenidos

En este apartado vamos a aprender a crear contenido construyendo un ejemplo real, paso a paso: la página «Curso de Desarrollo Web» de un centro de formación, desde que se crea hasta que se ve publicada en la web. Después crearemos una noticia con categorías, etiquetas e imagen destacada, y veremos los patrones, las revisiones y la navegación.

### 6.1 Entradas y páginas

Lo primero es decidir qué tipo de contenido vamos a crear. WordPress tiene dos tipos principales:

| | **Entradas** | **Páginas** |
| --- | --- | --- |
| Naturaleza | Contenido fechado que se va publicando con el tiempo | Contenido estable, sin fecha relevante |
| Orden | Cronológico inverso (lo más reciente primero) | Jerárquico (páginas superiores e hijas) |
| Clasificación | Categorías y etiquetas | No tienen |
| Aparecen en el feed RSS | Sí | No |
| Plantilla del tema | Muestra autor, fecha, categorías, etiquetas y comentarios | Muestra solo el título y el contenido |
| Ejemplos | Noticias, artículos, novedades | Inicio, Quiénes somos, Contacto, Aviso legal |

La información de un curso (qué se aprende, duración, horario) es estable y no caduca, así que la crearemos como una página. El anuncio del plazo de matrícula es una novedad con fecha, así que será una entrada.

### 6.2 El editor de bloques

Desde la versión 5.0, WordPress usa el editor de bloques (conocido por su nombre de proyecto, *Gutenberg*). Cada elemento del contenido (un párrafo, un título, una imagen, una tabla, un botón) es un bloque independiente que se puede mover, configurar y combinar con otros.

Al abrir el editor se ven tres zonas:

- **Barra superior:** a la izquierda, el botón para volver al panel, el insertador de bloques (+), deshacer y rehacer, y la vista de lista. En el centro, el título del documento. A la derecha, *Guardar como borrador*, la vista previa, el botón para mostrar u ocultar el panel de ajustes, *Publicar* y el menú de opciones (⋮).
- **Lienzo:** el contenido, bloque a bloque, con un aspecto muy parecido al que tendrá en la web.
- **Panel de ajustes:** con dos pestañas. *Página* (o *Entrada*) contiene los ajustes del documento completo; *Bloque* contiene los del bloque seleccionado.

Bloques más utilizados:

| Grupo | Bloques |
| --- | --- |
| Texto | Párrafo, Encabezado, Lista, Cita, Tabla, Código, Detalles |
| Medios | Imagen, Galería, Audio, Vídeo, Archivo, Medios y texto, Portada |
| Diseño | Grupo, Columnas, Fila, Pila, Separador, Espaciador, Botones |
| Widgets | Últimas entradas, Categorías, Calendario, Buscar, RSS, Shortcode |
| Incrustados | YouTube, Vimeo, Spotify y otros servicios (basta con pegar la URL) |

Atajos que ahorran mucho tiempo:

- Escribir `/` en una línea vacía y el nombre del bloque (`/imagen`, `/tabla`) para insertarlo sin abrir el insertador.
- Empezar una línea con `## ` crea un encabezado de nivel 2; con `- ` o `1. ` crea una lista.
- Pegar una URL de YouTube en una línea vacía crea directamente el bloque de vídeo incrustado.
- `Ctrl + Z` deshace y `Ctrl + S` guarda.

### 6.3 Ejemplo guiado: la página «Curso de Desarrollo Web»

#### Paso 1. Crear la página

Ve a Páginas > Añadir página. En los temas de bloques, WordPress muestra primero la ventana *Elige un patrón* con diseños de página completos ya preparados. Son útiles para partir de un diseño hecho, pero en este ejemplo queremos construir la página desde cero, así que la cerramos con la X. Si desmarcas *Mostrar siempre patrones de inicio para las páginas nuevas*, no volverá a aparecer.

![Ventana Elige un patrón al crear una página](assets/img/ud3/contenido-01-patron-inicial.png)

*Figura: patrones de inicio que ofrece el tema al crear una página nueva.*

Al cerrarla aparece el editor vacío, con el texto *Escribe un título* y, debajo, *Teclea / para elegir un bloque*. En el panel de la derecha ya se ven los ajustes de la página: estado *Borrador*, fecha de publicación, slug, autor, plantilla, comentarios y página superior.

![Editor de bloques vacío](assets/img/ud3/contenido-02-editor-vacio.png)

*Figura: el editor de bloques con una página nueva.*

#### Paso 2. Escribir el título y el primer párrafo

Pulsa en *Escribe un título*, escribe «Curso de Desarrollo Web» y pulsa Intro: el cursor baja a un bloque de párrafo. Escribe el texto de presentación del curso.

![Título y primer párrafo](assets/img/ud3/contenido-03-titulo-parrafo.png)

*Figura: el bloque de párrafo seleccionado, con su barra de herramientas y sus ajustes.*

Fíjate en lo que cambia al seleccionar un bloque:

- **La barra de herramientas del bloque:** aparece encima del bloque (en la captura está fijada en la barra superior con la opción *Barra de herramientas superior* del menú ⋮). Contiene el tipo de bloque (pulsando en él se puede transformar, por ejemplo, de párrafo a encabezado o a lista), la alineación, negrita, cursiva, enlace y más opciones de formato.
- **La pestaña Bloque del panel derecho:** muestra los ajustes del párrafo: estilos (*Por defecto*, *Decorativo*, *Subtítulo*, *Notas*, que dependen del tema), color del texto, tamaño de la fuente, color de fondo y dimensiones.
- **La ruta de navegación inferior:** *Página > Párrafo* indica dónde está el bloque seleccionado. Es útil cuando hay bloques dentro de otros.

#### Paso 3. El insertador de bloques

Para añadir bloques de cualquier tipo, pulsa el botón azul + de la barra superior. Se abre el insertador, con tres pestañas:

- **Bloques:** todos los bloques disponibles, agrupados por categorías (texto, medios, diseño, widgets, temas, incrustados). El buscador de arriba los filtra por nombre.
- **Patrones:** diseños formados por varios bloques (los veremos en el apartado 6.6).
- **Medios:** las imágenes y vídeos de la biblioteca, para insertarlos directamente.

![Insertador de bloques abierto](assets/img/ud3/contenido-04-insertador.png)

*Figura: el insertador de bloques con la pestaña Bloques.*

Al pulsar sobre un bloque, se inserta debajo del bloque seleccionado. También se puede arrastrar al lugar exacto del lienzo. Al guardar, aparece abajo el aviso *Borrador guardado* con el enlace *Ver una vista previa*.

#### Paso 4. Añadir un encabezado y una lista

Debajo del párrafo añadimos la sección «¿Qué aprenderás?»:

1. Pulsa Intro al final del párrafo para crear un bloque nuevo y escribe `/encabezado` (o `## ` seguido del texto).
2. Escribe «¿Qué aprenderás?». En la barra del bloque puedes elegir el nivel: usa H2 para las secciones de la página y H3 para las subsecciones. No elijas el nivel por el tamaño de la letra, sino por la estructura: los lectores de pantalla y los buscadores se guían por ellos.
3. Pulsa Intro y escribe `- ` para empezar una lista. Cada Intro crea un elemento nuevo; dos Intro seguidos terminan la lista.

![Encabezado y lista](assets/img/ud3/contenido-05-encabezado-lista.png)

*Figura: el bloque Lista seleccionado; en su barra se elige entre lista con viñetas o numerada.*

El bloque Lista contiene un bloque *Elemento de la lista* por cada línea; por eso el panel derecho muestra sus elementos. En la barra del bloque se cambia entre lista con viñetas y lista numerada, y se aumenta o reduce la sangría para crear sublistas.

#### Paso 5. Insertar una imagen

Vamos a añadir el cartel del curso debajo del párrafo de presentación:

1. Selecciona el párrafo de presentación, pulsa + y elige el bloque Imagen.
2. En el bloque aparecen tres opciones: *Subir* (desde tu ordenador), *Biblioteca de medios* (una imagen ya subida) e *Insertar desde URL*. Pulsa *Subir* y elige el archivo.
3. Con la imagen seleccionada, escribe en el panel derecho el texto alternativo: una descripción breve de lo que muestra la imagen. Es lo que leen los lectores de pantalla y lo que indexan los buscadores.
4. Debajo de la imagen puedes escribir una leyenda, que se mostrará en la web como pie de foto.

![Bloque de imagen con texto alternativo](assets/img/ud3/contenido-06-imagen.png)

*Figura: el bloque Imagen con su barra de herramientas, la leyenda y el texto alternativo en el panel derecho.*

La barra del bloque Imagen permite alinearla, enlazarla, recortarla, añadir texto encima o reemplazarla por otra. La imagen subida queda guardada en la biblioteca de medios (apartado 6.4).

#### Paso 6. Organizar en columnas y añadir un botón

Para mostrar la duración, la modalidad y las plazas una junto a otra usamos el bloque Columnas:

1. Inserta el bloque Columnas y elige la distribución *33 / 33 / 33* (tres columnas iguales).
2. Dentro de cada columna, añade un encabezado H3 («Duración», «Modalidad», «Plazas») y un párrafo con el dato.
3. Debajo, inserta el bloque Botones, escribe «Solicitar información» y, con el icono de enlace de su barra, indica la página a la que lleva (por ejemplo, `/contacto/`).

![Columnas y botón](assets/img/ud3/contenido-07-columnas-boton.png)

*Figura: tres columnas con encabezado y párrafo, y el bloque Botones seleccionado.*

Columnas y Botones son bloques contenedores: dentro llevan otros bloques (Columna y Botón). En la web, las columnas se colocan una debajo de otra automáticamente cuando la pantalla es estrecha, como en un móvil.

#### Paso 7. Añadir una tabla

Añadimos el horario del curso:

1. Inserta un encabezado H2 «Horario».
2. Inserta el bloque Tabla, indica 3 columnas y 5 filas y pulsa *Crear tabla*.
3. Rellena las celdas moviéndote con el tabulador.
4. En el panel derecho, activa *Sección de la cabecera* para que la primera fila sea el encabezado de la tabla, y *Celdas de tabla de ancho fijo* para que todas las columnas midan lo mismo.

![Bloque de tabla con sus ajustes](assets/img/ud3/contenido-08-tabla.png)

*Figura: el bloque Tabla con la sección de cabecera activada.*

Desde el botón de edición de la tabla de su barra (el icono de cuadrícula) se pueden insertar o borrar filas y columnas.

#### Paso 8. Revisar la estructura con la vista de lista

Cuando la página crece, es fácil perderse. El botón Vista de lista (☰, en la barra superior) muestra todos los bloques del documento en orden, como un índice:

- Pulsando en un bloque de la lista se selecciona y el lienzo salta hasta él.
- Arrastrando los bloques en la lista se cambia su orden.
- Las flechas despliegan los bloques que contienen otros (Lista, Columnas, Botones).
- La pestaña *Esquema* muestra solo los encabezados, para comprobar que la jerarquía H2/H3 es correcta.

![Vista de lista del documento](assets/img/ud3/contenido-09-vista-lista.png)

*Figura: la vista de lista con la estructura completa de la página.*

#### Paso 9. Ajustes de la página

Antes de publicar, revisa la pestaña Página del panel derecho:

- **Estado:** *Borrador* hasta que se publique (apartado 6.7).
- **Publicar:** *Inmediatamente* o una fecha futura para programar la publicación.
- **Slug:** la parte final de la URL. WordPress la genera a partir del título (`curso-de-desarrollo-web`); se puede acortar, pero conviene decidirla antes de publicar.
- **Plantilla:** el diseño del tema con el que se mostrará la página (apartado 7).
- **Comentarios:** si se permiten en esta página (normalmente no).
- **Revisiones:** el número de versiones guardadas (apartado 6.7).
- **Superior:** la página de la que depende. Hemos creado antes una página «Cursos» y la elegimos como superior, de modo que la URL será `/cursos/curso-de-desarrollo-web/` y aparecerá como submenú de *Cursos*.
- **Imagen destacada:** la imagen que representa la página en listados y portadas. En este ejemplo no la usamos, porque el tema Twenty Twenty-Five la muestra encima del título y aparecería repetida con la imagen que ya hemos puesto en el contenido. La usaremos en la entrada del apartado 6.5.
- **Mover a la papelera:** al final del panel.

![Ajustes de la página](assets/img/ud3/contenido-10-ajustes-pagina.png)

*Figura: la pestaña Página del panel de ajustes, con la página superior «Cursos».*

#### Paso 10. Guardar el borrador y ver la vista previa

Pulsa Guardar como borrador cada cierto tiempo (WordPress también guarda automáticamente cada pocos minutos). El borrador no es visible en la web.

Para ver cómo quedará antes de publicar, pulsa el icono de la vista previa (el portátil, junto a *Publicar*). Desde ahí se puede ver cómo quedaría en escritorio, tableta o móvil, o abrir la vista previa en una pestaña nueva, que muestra la página con el diseño real del tema: cabecera, menú, tipografías y pie.

![Vista previa de la página](assets/img/ud3/contenido-11-vista-previa.png)

*Figura: la vista previa del borrador con el diseño del tema.*

#### Paso 11. Publicar

Cuando esté lista, pulsa Publicar. WordPress abre las comprobaciones previas a la publicación: un último resumen con la visibilidad (*Pública*, *Privada* o *Protegida con contraseña*) y la fecha de publicación, que todavía se pueden cambiar. Pulsa Publicar otra vez para confirmar.

![Comprobaciones previas a la publicación](assets/img/ud3/contenido-12-prepublicacion.png)

*Figura: el panel «¿Estás listo para publicar?».*

Tras publicar, el panel confirma que la página «está ahora visible» y ofrece su dirección, el botón Ver la página y el botón *Añadir página* para crear otra.

![Página publicada](assets/img/ud3/contenido-13-publicada.png)

*Figura: confirmación de la publicación con la dirección de la página.*

A partir de ahora, el botón *Publicar* se convierte en Guardar (o *Actualizar*): los cambios que hagas en una página publicada no se ven en la web hasta que pulses ese botón.

#### Paso 12. La página en la web

Pulsa Ver la página. Así es como la verá cualquier visitante:

![La página publicada en la web](assets/img/ud3/contenido-14-pagina-web.png)

*Figura: la página «Curso de Desarrollo Web» publicada, con la cabecera y el pie del tema.*

Compara la página con el editor:

- **Lo que hemos escrito:** el título, el párrafo, la imagen con su leyenda, la lista, las columnas, el botón y la tabla aparecen en el mismo orden que en el editor.
- **Lo que pone el tema:** la cabecera con el nombre del sitio y el menú, el pie de página y el estilo de todos los elementos (tipografías, colores, separaciones). Por eso la misma página cambiaría de aspecto con otro tema.
- **El menú:** *Cursos* aparece con una flecha y, al pasar por encima, muestra *Curso de Desarrollo Web*. Como todavía no hemos creado ningún menú, WordPress muestra automáticamente todas las páginas publicadas respetando su jerarquía (apartado 6.8).
- **La barra de herramientas superior:** solo la ves tú porque has iniciado sesión. Desde *Editar la página* vuelves al editor.

### 6.4 Medios

La imagen que subimos en el paso 5 quedó guardada en la biblioteca de medios. Si vas a Medios > Biblioteca y pulsas sobre ella, se abren sus detalles:

![Detalles de un archivo en la biblioteca de medios](assets/img/ud3/contenido-20-medio-detalle.png)

*Figura: los detalles del adjunto de la imagen del curso.*

- **Datos del archivo:** fecha de subida, autor, nombre, tipo, tamaño y dimensiones.
- **Campos editables:** texto alternativo (el que escribimos en el paso 5), título, leyenda y descripción.
- **URL del archivo:** la dirección directa de la imagen, con el botón para copiarla.
- **Editar la imagen:** recortar, girar, voltear y escalar sin programas externos.
- **Enlaces inferiores:** ver la página del adjunto, editar más detalles, descargar el archivo o borrarlo permanentemente.

Al subir una imagen, WordPress la guarda en `wp-content/uploads/AAAA/MM/` (en el ejemplo, `uploads/2026/11/curso-desarrollo-web.jpg`) y genera además copias en varios tamaños (miniatura, mediana y grande) para usar la más adecuada en cada sitio. Buenas prácticas:

- Sube imágenes optimizadas: un ancho de 1600–2000 px suele ser suficiente, en formato WebP o JPEG comprimido.
- Pon nombres de archivo descriptivos (`curso-desarrollo-web.jpg`, no `IMG_2034.jpg`).
- Rellena siempre el texto alternativo. Si la imagen es solo decorativa, déjalo vacío o marca *Marcar como decorativo* en el bloque.
- Usa solo imágenes propias, con licencia libre (Openverse, Wikimedia Commons, Unsplash) o con permiso, y cita al autor cuando la licencia lo exija.

### 6.5 Entradas: categorías, etiquetas e imagen destacada

Ahora creamos una noticia: «Abierto el plazo de matrícula».

#### Paso 1. Crear las categorías

Las categorías son la clasificación principal y jerárquica de las entradas (*Noticias > Eventos*); toda entrada tiene al menos una. Antes de escribir, crea las que vayas a usar en Entradas > Categorías: escribe el nombre, opcionalmente el slug, la categoría superior y una descripción, y pulsa *Añadir nueva categoría*. Creamos *Noticias* y *Eventos*.

![Pantalla de categorías](assets/img/ud3/contenido-16-categorias.png)

*Figura: Entradas > Categorías con las categorías Noticias y Eventos.*

La columna *Cantidad* indica cuántas entradas tiene cada categoría. La categoría *Sin categoría* es la categoría por defecto: no se puede borrar, pero sí cambiarle el nombre.

#### Paso 2. Escribir la entrada y clasificarla

Ve a Entradas > Añadir entrada. El editor es el mismo que el de las páginas, pero la pestaña Entrada del panel derecho tiene paneles propios:

- **Categorías:** marca *Noticias*. Desde *Añadir categoría* se puede crear una nueva sin salir del editor.
- **Etiquetas:** escribe palabras clave separadas por comas o con Intro (*matrícula*, *cursos*). Las etiquetas son libres y no jerárquicas. Úsalas con moderación: diez entradas con cuarenta etiquetas distintas no ayudan a nadie a encontrar nada.
- **Imagen destacada:** en la parte superior del panel, *Establecer la imagen destacada* permite elegir o subir la imagen que representará la entrada en la página del blog, en los listados y al compartirla en redes sociales.
- **Extracto:** un resumen breve que se muestra en los listados en lugar del texto completo.
- **Formato:** algunos temas muestran de forma distinta las entradas de tipo cita, galería, vídeo, etc.

![Entrada con categorías y etiquetas](assets/img/ud3/contenido-17-entrada-editor.png)

*Figura: el editor de una entrada con los paneles Categorías y Etiquetas.*

#### Paso 3. Publicar y ver la entrada

Publica la entrada igual que la página y pulsa Ver la entrada:

![La entrada publicada en la web](assets/img/ud3/contenido-19-entrada-web.png)

*Figura: la entrada publicada, con su imagen destacada, autor, categoría, etiquetas y comentarios.*

La plantilla de entrada del tema muestra elementos que la página no tenía:

- **La imagen destacada:** debajo del título.
- **Los metadatos:** «Escrito por *capturas* en *Noticias*»; el nombre de la categoría es un enlace al archivo con todas las noticias.
- **Las etiquetas:** al final del texto, cada una enlazada a su archivo.
- **La navegación entre entradas:** el enlace a la entrada anterior (*¡Hola, mundo!*).
- **El formulario de comentarios:** porque en las entradas los comentarios están abiertos por defecto.
- **Más entradas:** la lista de las últimas publicaciones.

Además, la entrada aparece en la página del blog y en el feed RSS del sitio (apartado 10).

### 6.6 Patrones

Un patrón es un conjunto de bloques ya diseñado (una cabecera con imagen y botón, una sección de precios, un pie de página…) que se inserta con un clic y luego se edita como cualquier otro contenido. Se encuentran en la pestaña Patrones del insertador, agrupados por categorías: *Contenido inicial*, *Banners*, *Cabeceras*, *Contacto*, *Llamada a la acción*, *Galería*, *Pies de página*, etc. La mayoría los aporta el tema activo.

![Pestaña Patrones del insertador](assets/img/ud3/contenido-18-patrones.png)

*Figura: las categorías de patrones disponibles en el insertador.*

También puedes crear patrones propios: selecciona uno o varios bloques, abre el menú ⋮ de su barra y elige *Crear patrón*. Al crearlo hay que decidir si es sincronizado:

- **No sincronizado:** cada vez que lo insertas se copia; después, cada copia se edita por separado. Sirve como plantilla para ahorrar tiempo.
- **Sincronizado:** todas las copias son el mismo contenido. Si lo editas en un sitio, cambia en todas las páginas donde se usa. Es ideal para un aviso que aparece en varias páginas («Matrícula abierta hasta el 30 de junio»).

Los patrones propios se gestionan en Apariencia > Editor > Patrones (apartado 7).

### 6.7 Estados, visibilidad y revisiones

Cada entrada o página tiene un estado:

| Estado | Significado |
| --- | --- |
| Borrador | En preparación. No es visible en la web. |
| Pendiente de revisión | Terminado, a la espera de que un editor lo publique. Lo usan los colaboradores, que no pueden publicar (apartado 9). |
| Programado | Se publicará automáticamente en la fecha y hora indicadas. |
| Publicado | Visible en la web. |
| Privado | Publicado, pero solo lo ven los usuarios con permiso (editores y administradores). |

La visibilidad se elige en el panel de ajustes o en las comprobaciones previas: *Pública*, *Privada* o *Protegida con contraseña* (el visitante debe escribir una contraseña para ver el contenido).

Las revisiones son las versiones guardadas de cada entrada y página. Cada vez que guardas, WordPress conserva la versión anterior. Pulsando el número de revisiones del panel de ajustes se abre la pantalla de comparación:

![Comparación de revisiones](assets/img/ud3/contenido-15-revisiones.png)

*Figura: comparación entre dos revisiones de la página del curso.*

- **El control deslizante** de la parte superior recorre todas las revisiones, de la más antigua a la más reciente. Los botones *Anterior* y *Siguiente* hacen lo mismo paso a paso.
- **La comparación** muestra en rojo lo eliminado y en verde lo añadido. En la captura se ve que tras publicar se añadió la frase «No necesitas conocimientos previos de programación». El contenido se muestra en el código que WordPress guarda realmente: el HTML de cada bloque con sus comentarios `<!-- wp:... -->`.
- **Compara dos revisiones cualquiera:** permite comparar dos versiones no consecutivas.
- **Restaurar esta revisión:** vuelve a la versión seleccionada. La versión actual no se pierde: queda guardada como una revisión más.

### 6.8 Navegación

El menú del sitio se gestiona de forma diferente según el tipo de tema:

- **En un tema de bloques:** con el bloque Navegación, desde Apariencia > Editor > Navegación.
- **En un tema clásico:** desde Apariencia > Menús.

Si todavía no has creado ningún menú, como en nuestro ejemplo, el bloque Navegación muestra automáticamente todas las páginas publicadas respetando su jerarquía: por eso *Curso de Desarrollo Web* aparece dentro de *Cursos*.

![Editor de navegación](assets/img/ud3/contenido-21-navegacion.png)

*Figura: Apariencia > Editor > Navegación con las páginas del sitio y su jerarquía.*

Desde esta pantalla, el menú ⋮ permite editar la navegación para:

- añadir páginas, entradas, categorías o enlaces personalizados (por ejemplo, a una red social);
- cambiar el orden arrastrando los elementos;
- crear submenús arrastrando un elemento debajo de otro;
- cambiar el texto que se muestra en el menú sin cambiar el título de la página.

Al editar la navegación por primera vez, WordPress convierte la lista automática en un menú propio. A partir de entonces, las páginas nuevas ya no se añaden solas: hay que incluirlas en el menú a mano.

## 7. Temas y plantillas

Un tema determina el aspecto y la estructura del sitio: tipografías, colores, disposición, cabecera, pie y cómo se muestra cada tipo de contenido. Cambiar de tema no borra el contenido, porque este está en la base de datos y no en el tema.

Todo lo que se explica en este apartado se hace desde el panel de administración de WordPress, sin usar la terminal.

### 7.1 Temas de bloques y temas clásicos

| | **Tema de bloques** | **Tema clásico** |
| --- | --- | --- |
| Plantillas | Archivos HTML con bloques (`templates/*.html`) | Archivos PHP (`single.php`, `header.php`…) |
| Personalización | **Editor del sitio** (Apariencia > Editor) | **Personalizador** (Apariencia > Personalizar) y widgets |
| Estilos globales | Archivo `theme.json` y panel *Estilos* | Opciones del tema en el Personalizador y CSS adicional |
| Ejemplos | Twenty Twenty-Five, Twenty Twenty-Four, Ollie | Astra, GeneratePress, Kadence, Twenty Twenty-One |

Los temas por defecto de WordPress (*Twenty Twenty-…*) son temas de bloques mantenidos por el propio proyecto. Son una buena base: ligeros, accesibles y siempre actualizados.

Para saber qué tipo de tema tienes activo, mira el menú Apariencia: si aparece Editor, es un tema de bloques; si aparece Personalizar, es un tema clásico.

### 7.2 Instalar y gestionar temas

#### Buscar e instalar un tema del directorio oficial

1. **Abre el directorio.** Ve a Apariencia > Temas y pulsa Añadir tema. WordPress muestra los temas del [directorio oficial](https://wordpress.org/themes/), con pestañas para ver los Populares, los Recientes y los Temas de bloques.
2. **Busca o filtra.** Escribe el nombre en Buscar temas o usa Filtrar por características para elegir por diseño, funciones (por ejemplo, *Editor del sitio* o *Menú personalizado*) o temática.

![Buscar un tema en Añadir temas](assets/img/ud3/temas-01-buscar-tema.png)

*Figura: búsqueda del tema Ollie en Apariencia > Temas > Añadir tema.*

3. **Previsualiza.** Pasa el ratón por encima del tema y pulsa Detalles y vista previa. A la izquierda verás el autor, la valoración, la versión y la descripción; a la derecha, una vista previa del tema con contenido de ejemplo.
4. **Instala.** Pulsa Instalar. Cuando termine, el botón cambia a Activar.

![Detalles y vista previa de un tema](assets/img/ud3/temas-02-detalle-tema.png)

*Figura: ventana de detalles del tema, con el botón Instalar arriba a la izquierda.*

5. **Prueba antes de activar.** En Apariencia > Temas, los temas instalados tienen el botón Vista previa en vivo, que muestra tu sitio real con ese tema sin que los visitantes lo vean. Si te convence, pulsa Activar.

#### Subir un tema en ZIP

Si el tema no está en el directorio oficial (por ejemplo, un tema comprado o uno exportado de otro sitio), ve a Apariencia > Temas > Añadir tema, pulsa Subir tema, selecciona el archivo `.zip` y pulsa Instalar ahora. Después, actívalo.

Descarga los temas solo de fuentes de confianza: el directorio oficial o la web del autor. Los temas "premium gratis" de webs desconocidas suelen contener código malicioso.

#### Actualizar y borrar temas

- **Actualizar:** cuando hay una versión nueva, aparece un aviso sobre el tema en Apariencia > Temas y en Escritorio > Actualizaciones.
- **Borrar:** pulsa sobre el tema (no puede ser el activo) para abrir Detalles del tema y usa el enlace Borrar de la esquina inferior derecha.

Elimina los temas que no utilices (deja solo el activo, su tema padre si lo tiene y uno por defecto de reserva): un tema inactivo pero desactualizado también puede contener vulnerabilidades.

Para elegir un tema, revisa: fecha de la última actualización, número de instalaciones activas, valoraciones, compatibilidad con tu versión de WordPress, accesibilidad, si es de bloques o clásico y si su licencia y soporte se ajustan a lo que necesitas.

### 7.3 El editor del sitio

En un tema de bloques, Apariencia > Editor abre el editor del sitio. En el panel de la izquierda aparecen sus secciones y, a la derecha, una vista previa del sitio. Al pulsar sobre la vista previa se entra en modo edición.

![Editor del sitio](assets/img/ud3/temas-03-editor-sitio.png)

*Figura: pantalla inicial del editor del sitio (Apariencia > Editor).*

En el siguiente vídeo, de la Academia de Hostinger, se explica cómo usar el editor del sitio. Pulsa la imagen para abrirlo: empieza directamente en el minuto 0:28 y la parte del editor del sitio llega hasta el 2:53. El resto del vídeo trata de Elementor, el Personalizador de los temas clásicos y la edición de código, que no forman parte de este apartado.

[![Vídeo: Cómo personalizar WordPress, de la Academia de Hostinger](assets/img/ud3/video-editor-sitio-hostinger.jpg)](https://www.youtube.com/watch?v=FKp0dvhEN8o&t=28s)

*Vídeo: [Cómo personalizar WordPress](https://www.youtube.com/watch?v=FKp0dvhEN8o&t=28s), de la Academia de Hostinger. Mira del 0:28 al 2:53.*

Estas son las secciones del editor del sitio:

| Sección | Qué contiene |
| --- | --- |
| **Identidad** | Título, descripción, logotipo e icono del sitio |
| **Estilos** | Estilos globales: paleta de colores, tipografías, tamaños, espaciados y estilo de cada tipo de bloque. Incluye variaciones de estilo predefinidas. |
| **Páginas** | Las páginas, editables en contexto |
| **Navegación** | Los menús del sitio |
| **Patrones** | Patrones del sitio y partes de plantilla: Cabecera, Pie de página, Barra lateral |
| **Plantillas** | El diseño de cada tipo de vista: Índice, Entradas individuales, Páginas, Archivo, Búsqueda, 404… |

Plantilla y parte de plantilla son conceptos clave:

```mermaid
flowchart TD
    T["Plantilla: Entrada individual"] --> H["Parte: Cabecera<br/>logotipo + navegación"]
    T --> C["Bloque: Título de la entrada"]
    T --> I["Bloque: Imagen destacada"]
    T --> K["Bloque: Contenido de la entrada"]
    T --> M["Bloque: Comentarios"]
    T --> F["Parte: Pie de página"]
    P["Plantilla: Página"] --> H
    P --> F
```

Una parte de plantilla (como la cabecera) se reutiliza en muchas plantillas: si la cambias una vez, cambia en todo el sitio.

En Plantillas aparecen todas las plantillas del tema con una miniatura. Al pulsar sobre una se abre para editarla con bloques, igual que una página.

![Lista de plantillas](assets/img/ud3/temas-04-plantillas.png)

*Figura: Apariencia > Editor > Plantillas, con el botón Añadir plantilla.*

Puedes crear plantillas nuevas desde Plantillas > Añadir plantilla: por ejemplo, una plantilla específica para la categoría *Noticias* o para una página concreta. También puedes crear plantillas personalizadas y asignarlas a páginas concretas desde el panel *Página > Plantilla* del editor (por ejemplo, una plantilla "Ancho completo sin título" para la página de inicio).

> Los cambios que haces en el editor del sitio se guardan en la base de datos, no en los archivos del tema. Si quieres volver al diseño original, en la lista de plantillas aparece la acción Restablecer. Si quieres que los cambios pasen a formar parte del tema, hay que guardarlos en sus archivos con Create Block Theme (apartado 7.6).

### 7.4 Jerarquía de plantillas

¿Cómo decide WordPress qué plantilla usar? Sigue la jerarquía de plantillas: busca de la más específica a la más general y usa la primera que encuentra en el tema.

![Jerarquía de plantillas de WordPress](assets/img/ud3/jerarquia-plantillas.svg)

*Figura: orden de búsqueda de plantillas para una entrada individual.*

Así, si creas una plantilla `category-noticias`, solo afectará al archivo de la categoría *Noticias*; el resto de categorías seguirá usando `category`, `archive` o `index`.

### 7.5 Modificar un tema desde el editor del sitio

Hay varias formas de modificar el aspecto de un tema de bloques desde Apariencia > Editor, sin instalar nada. De la más sencilla a la más completa:

#### Elegir una variación de estilo

Muchos temas de bloques incluyen variaciones de estilo: combinaciones de colores y tipografías ya preparadas. Ve a Apariencia > Editor > Estilos, pulsa Ver estilos y elige una. La vista previa de la derecha se actualiza al momento.

![Variaciones de estilo de Twenty Twenty-Five](assets/img/ud3/temas-09-variacion-estilo.png)

*Figura: la variación Afternoon de Twenty Twenty-Five. El botón Revisar 1 cambio guarda la elección.*

Para aplicarla, pulsa Revisar 1 cambio… en la parte inferior izquierda y después Guardar.

#### Ajustar colores, tipografía y bloques

Desde Estilos también puedes cambiar cada parte por separado:

- **Tipografía:** fuentes y tamaños del texto, los enlaces, los encabezados, los botones y los pies de foto.
- **Colores:** la paleta del tema (Editar paleta) y el color de cada elemento: enlaces, botones, encabezados y fondo.
- **Fondo, Sombras y Estructura:** imagen de fondo, sombras disponibles y anchura del contenido y de los márgenes.
- **Bloques:** el estilo de un tipo de bloque en todo el sitio (por ejemplo, que todos los botones sean redondeados o que todas las citas tengan un borde de color).
- **CSS adicional:** en el menú ⋮ de Estilos puedes añadir CSS propio para lo que no se pueda hacer con las opciones anteriores.

#### Cambiar plantillas y partes de plantilla

En Plantillas y en Patrones > Partes de plantilla puedes modificar la estructura: mover la imagen destacada encima del título, quitar la fecha de las entradas, añadir una barra lateral, cambiar el pie de página… Recuerda que una parte de plantilla se comparte entre todas las plantillas que la usan.

> Todo lo anterior se guarda en la base de datos, no en los archivos del tema. Funciona, pero tiene dos inconvenientes: si cambias de tema se pierde la personalización y, si exportas el tema, no se incluye. Para que los cambios pasen a formar parte del tema se usa el plugin Create Block Theme (apartado 7.6).

### 7.6 El plugin Create Block Theme

Create Block Theme es el plugin oficial de WordPress para trabajar con temas de bloques sin tocar archivos ni escribir código. Con él puedes crear un tema hijo, guardar en los archivos del tema los cambios hechos en el editor del sitio, crear un tema nuevo desde cero y exportarlo como `.zip`.

#### Instalar y abrir el plugin

1. **Instálalo.** Ve a Plugins > Añadir plugin, busca «Create Block Theme», pulsa Instalar ahora y después Activar. Su interfaz está en inglés.
2. **Ábrelo.** Entra en Apariencia > Editor y pulsa sobre la vista previa para entrar en modo edición. En la barra superior, pulsa el icono de la llave inglesa (Create Block Theme). Se abre un panel con estas opciones:

![Panel de Create Block Theme](assets/img/ud3/temas-05-create-block-theme.png)

*Figura: el panel de Create Block Theme en el editor del sitio.*

| Opción | Para qué sirve |
| --- | --- |
| **Save Changes to Theme** | Guarda en los archivos del tema los cambios hechos en el editor (estilos, plantillas, patrones) |
| **Create Theme Variation** | Guarda los estilos actuales como una variación de estilo del tema |
| **Edit Theme Metadata** | Cambia el nombre, la descripción, el autor o la captura del tema |
| **View theme.json** | Muestra el `theme.json` del tema, sin tener que abrir el servidor |
| **Export Zip** | Descarga el tema completo en un `.zip` |
| **Create Blank Theme** | Crea un tema de bloques nuevo y vacío |
| **Create Theme** | Clona el tema activo (*Clone Theme*) o crea un tema hijo (*Create Child Theme*) |
| **Reset Theme** | Descarta los cambios del editor y vuelve a lo que hay en los archivos del tema |

#### Crear un tema hijo

Si modificas un tema de otra persona y luego se actualiza, puedes perder tus cambios. La solución es un tema hijo: un tema que hereda todo del tema padre y solo contiene lo que cambia. Si se actualiza el padre, el hijo se conserva.

Activa primero el tema que quieres usar como padre (en el ejemplo, *Twenty Twenty-Five*) y, en el panel del plugin:

1. **Elige el tipo.** Pulsa Create Theme y después Create Child Theme.
2. **Ponle nombre.** En Theme Name escribe el nombre del tema hijo, por ejemplo *IAW Hijo*.
3. **Completa los datos.** Despliega Additional Theme MetaData y rellena la descripción y el autor.
4. **Créalo.** Pulsa el botón Create Child Theme. El plugin crea el tema y lo activa.

![Formulario para crear un tema hijo](assets/img/ud3/temas-06-tema-hijo.png)

*Figura: datos del tema hijo IAW Hijo en Create Block Theme.*

Si vuelves a Apariencia > Temas, verás *IAW Hijo* como tema activo. Su tema padre, *Twenty Twenty-Five*, debe seguir instalado: si lo borras, el hijo deja de funcionar.

El plugin ha creado en el servidor la carpeta del tema hijo con estos archivos:

- **`style.css`:** la cabecera del tema. La línea `Template: twentytwentyfive` indica cuál es el tema padre.
- **`theme.json`:** los estilos globales propios del hijo. Se combina con el del padre, así que solo contiene lo que cambia.
- **`readme.txt` y `screenshot.png`:** la descripción y la imagen que aparece en Apariencia > Temas.

> Si quieres ver el contenido de esos archivos sin entrar en el servidor, usa View theme.json en el panel de Create Block Theme, o Herramientas > Editor de archivos de temas. No edites nunca los archivos del tema padre desde ese editor.

#### Guardar los cambios en el tema

Los cambios que haces en el editor del sitio (apartado 7.5) se guardan en la base de datos. Para incorporarlos a los archivos del tema activo:

1. Abre el panel de Create Block Theme en el editor del sitio.
2. Pulsa Save Changes to Theme.
3. Deja marcadas las opciones que quieras guardar: fuentes (*Save Fonts*), estilos (*Save Style Changes*), plantillas (*Save Template Changes*) y patrones (*Save Patterns*).
4. Pulsa Save Changes.

![Guardar los cambios en el tema](assets/img/ud3/temas-10-guardar-cambios-tema.png)

*Figura: opciones de Save Changes to Theme. La paleta de la variación Afternoon pasa al `theme.json` del tema hijo.*

> Haz esto solo con tus propios temas: un tema hijo o un tema creado por ti. Si lo haces sobre un tema de otro autor (por ejemplo, directamente sobre *Twenty Twenty-Five*), la próxima actualización sobrescribirá sus archivos y perderás los cambios.

#### Crear un tema desde cero

Además de crear temas hijos, el plugin permite crear un tema de bloques propio desde cero, sin escribir código. Es útil cuando quieres un diseño totalmente tuyo y no depender de ningún tema padre.

En el panel del plugin, pulsa Create Blank Theme. Escribe el nombre (por ejemplo, *IAW Escuela*), despliega Additional Theme MetaData para añadir la descripción y el autor, y pulsa Create Blank Theme. El plugin crea el tema y lo activa.

![Formulario para crear un tema vacío](assets/img/ud3/temas-07-crear-tema-vacio.png)

*Figura: creación del tema IAW Escuela con Create Blank Theme.*

El tema nuevo contiene lo mínimo:

- **`style.css`, `readme.txt` y `screenshot.png`:** la identificación del tema.
- **`theme.json`:** la configuración de estilos, todavía casi vacía.
- **`templates/index.html`:** una única plantilla, la de último recurso de la jerarquía.
- **`parts/header.html` y `parts/footer.html`:** una cabecera y un pie muy sencillos.

Al abrir el editor verás un sitio sin apenas estilo: tipografía del navegador, enlaces azules y una cabecera básica.

![Tema vacío en el editor del sitio](assets/img/ud3/temas-08-tema-vacio-editor.png)

*Figura: el tema IAW Escuela recién creado, con la plantilla Índice y las partes header y footer.*

A partir de aquí lo construyes todo con bloques, como en el apartado 7.5:

1. **Estilos globales.** En Estilos define la paleta de colores (Colores > Editar paleta), las tipografías (Tipografía; puedes instalar fuentes de Google desde Apariencia > Fuentes) y la anchura del contenido (Estructura).
2. **Cabecera y pie.** En Patrones > Partes de plantilla edita *header* y *footer*: añade el logotipo, el título del sitio, la navegación y los datos de contacto.
3. **Plantillas.** En Plantillas > Añadir plantilla crea las que necesites: Páginas, Entradas individuales, Archivo, Búsqueda y Página 404. Si no creas una, WordPress usará *Índice*.
4. **Patrones.** Crea patrones propios para las secciones que repitas (un aviso, una llamada a la acción, una ficha de curso).
5. **Guardado en el tema.** Cuando el diseño esté terminado, pulsa Save Changes to Theme como se explica más arriba. Así los estilos, las plantillas y los patrones pasan de la base de datos a los archivos del tema.

#### Exportar el tema

Pulsa Export Zip en el panel del plugin para descargar un `.zip` con el tema y todos los cambios guardados en él. Ese archivo se instala en cualquier otro WordPress desde Apariencia > Temas > Añadir tema > Subir tema. Si es un tema hijo, el sitio de destino debe tener instalado también el tema padre.

Antes de exportar, asegúrate de haber pulsado Save Changes to Theme: lo que solo está en la base de datos no se incluye en el `.zip`.

### 7.7 Temas populares y sus posibles modificaciones

En el directorio oficial hay miles de temas. Estos son algunos de los más utilizados; todos tienen versión gratuita y se instalan desde Apariencia > Temas > Añadir tema.

![Vista previa de cuatro temas populares](assets/img/ud3/temas-11-temas-populares.png)

*Figura: el mismo sitio en vista previa con Astra, Kadence y GeneratePress (Personalizador) y Ollie (editor del sitio).*

| Tema | Tipo | Se personaliza desde | Qué se puede modificar |
| --- | --- | --- | --- |
| **Twenty Twenty-Five** | Bloques | Apariencia > Editor | Variaciones de estilo y de tipografía, paleta, plantillas, partes de plantilla y gran cantidad de patrones de página |
| **Ollie** | Bloques | Apariencia > Editor | Variaciones de estilo, más de 50 patrones y diseños de página completos; muy indicado para aprender el editor del sitio |
| **Astra** | Clásico | Apariencia > Personalizar | Colores y tipografía globales, constructor de cabecera y pie, diseño del blog y de las entradas, anchura del contenido y barra lateral |
| **Kadence** | Clásico | Apariencia > Personalizar | Colores y fuentes, constructor de cabecera y pie arrastrando elementos, diseño de entradas, páginas y resultados de búsqueda |
| **GeneratePress** | Clásico | Apariencia > Personalizar | Anchura y disposición (contenedor, barras laterales), colores y tipografía; muy ligero y rápido |

Los temas clásicos se personalizan desde el Personalizador (Apariencia > Personalizar). A la izquierda aparecen los paneles de opciones y a la derecha la vista previa del sitio, que cambia en directo. Los cambios no se ven en la web hasta que pulsas Publicar (o Activar y publicar, si estás probando un tema que aún no está activo).

![Personalizador de Astra](assets/img/ud3/temas-12-personalizador-astra.png)

*Figura: el Personalizador de Astra. Abajo, los botones para ver el sitio como en escritorio, tableta o móvil.*

Modificaciones habituales en los temas clásicos:

- **Identidad del sitio:** logotipo, título, descripción e icono del sitio.
- **Colores y tipografía globales:** colores de texto, enlaces y botones, y las fuentes de los títulos y del cuerpo.
- **Cabecera y pie:** en Astra (Header y Footer) y Kadence (Cabecera y Pie de Página) se construyen arrastrando elementos (logotipo, menú, buscador, botón, redes sociales) a filas y columnas.
- **Disposición:** anchura del contenido, barra lateral a la izquierda, a la derecha o sin ella, y diseño de la lista de entradas.
- **Menús y widgets:** los menús se asignan a las ubicaciones del tema y los widgets se colocan en las barras laterales y el pie.
- **CSS adicional:** el último panel del Personalizador permite añadir CSS propio sin tocar los archivos del tema.

Las opciones marcadas como *Pro* o *Premium* en el Personalizador (por ejemplo, *More Options Available in Kadence Pro* o *Premium Modules Available*) son de pago. Con la versión gratuita se puede hacer una web completa.

> Antes de cambiar de tema en un sitio en producción, prueba el tema con Vista previa en vivo: los menús, los widgets y las opciones del Personalizador no se trasladan de un tema a otro y puede que tengas que volver a configurarlos.

#### Ejemplo: transformar Astra por completo

Astra es uno de los temas más instalados del directorio oficial. En este ejemplo partimos de Astra recién activado, con su aspecto por defecto, y lo convertimos en la web de un centro de formación sin escribir código, solo con el Personalizador.

Este es el estado inicial: cabecera blanca con el título y el menú, entradas en tarjetas sobre fondo gris azulado, enlaces azules y un pie con el texto *Powered by Astra WordPress Theme*.

![Astra con su configuración por defecto](assets/img/ud3/astra-ejemplo-inicial.png)

*Figura: estado inicial, Astra recién activado.*

Activa Astra en Apariencia > Temas y abre Apariencia > Personalizar. Las opciones de Astra están en inglés. Haz los cambios en este orden y comprueba cada uno en la vista previa de la derecha:

1. **Paleta de colores.** En Global > Colors, despliega Global Palette y elige el preset *Sage* (verde azulado). Todo el tema usa los colores de esta paleta, así que con un solo cambio se actualizan los enlaces, los botones, los títulos y el fondo del sitio.
2. **Tipografía.** En Global > Typography, en Body Font elige la fuente *Inter* con un tamaño de 17 px y, en Headings Font, la fuente *Poppins* con peso 700 (negrita). Astra carga estas fuentes de Google Fonts automáticamente.
3. **Botones.** En Global > Buttons, pon un Border Radius de 30 px para que los botones sean redondeados.
4. **Identidad del sitio.** En Header > Logo, escribe la descripción corta «Centro de Formación Profesional» y activa Site Tagline Visibility para que aparezca bajo el título. Aquí también podrías subir el logotipo del centro.
5. **Franja superior de la cabecera.** Pulsa Header > Header Builder. En la parte inferior de la pantalla aparece el constructor de cabecera, con tres filas: Above Header, Primary Header y Below Header. En la fila Above Header, pulsa el + de la zona izquierda y añade el elemento HTML 1; en la zona derecha, añade Social Icons.
6. **Contenido de la franja.** En Header > HTML 1 escribe los datos de contacto («Secretaría: 954 000 000 · secretaria@asir-iaw.es») y, en su pestaña Design, pon el texto en blanco. En Header > Above Header > Design, elige como fondo el color principal de la paleta y pon Bottom Border Size a 0. En Header > Social Icons > Design, pon el color de los iconos en blanco y enlaza tus redes en la pestaña General.
7. **Botón de matrícula.** En el constructor, añade el elemento Button en la zona derecha de Primary Header, junto al menú. En Header > Button, cambia el texto a «Matricúlate» y el enlace a la página de cursos.
8. **Fila principal.** En Header > Primary Header, sube la altura (Height) a 90 px y pon Bottom Border Size a 0 para quitar la línea gris.
9. **Banner del blog.** En Post Types > Blog / Archive > Blog Title Area:
   - activa Enable on Blog / Posts Page?;
   - elige el segundo Banner Layout (banner a todo el ancho);
   - en Structure, despliega Title y Description para escribir un título («Formación que abre puertas») y un subtítulo propios;
   - en la pestaña Design, elige un fondo oscuro de la paleta y pon el título y el texto en blanco.
10. **Tarjetas de las entradas.** En Post Types > Blog / Archive, sube el Border Radius de las tarjetas a 16 px.
11. **Pie de página.** En Footer > Copyright, sustituye el texto por «© [current_year] [site_title] · Centro de Formación Profesional · Sevilla» y pon el color del texto en blanco. Los códigos entre corchetes se sustituyen automáticamente por el año actual y el título del sitio. En Footer > Below Footer > Design, elige como fondo el mismo color oscuro del banner.
12. **Publicar.** Revisa el resultado en escritorio, tableta y móvil con los iconos de la parte inferior del Personalizador y pulsa Publicar.

El resultado es un sitio completamente distinto con el mismo tema y el mismo contenido:

![Astra después de la personalización](assets/img/ud3/astra-ejemplo-final.png)

*Figura: estado final. Franja de contacto, botón de matrícula, banner, nueva paleta, tipografías y pie oscuro.*

Fíjate en que no se ha tocado ningún archivo del tema: todas estas opciones se guardan en la base de datos (en la opción `astra-settings`). Por eso, si Astra se actualiza, la personalización se conserva. Si cambias a otro tema, se perderá, aunque se recupera al volver a activar Astra.

### 7.8 Exportar e importar el diseño

- **Tema completo:** con Create Block Theme > Export Zip y Apariencia > Temas > Añadir tema > Subir tema (apartado 7.6).
- **Patrones:** en Apariencia > Editor > Patrones, cada patrón propio se puede exportar como JSON e importarse en otro sitio con *Importar desde JSON*.
- **Plantillas y estilos editados en el editor:** mientras no los guardes en el tema, están en la base de datos. Se incluyen en las copias de seguridad de la base de datos, pero no en la exportación de contenidos de Herramientas > Exportar.
- **Opciones del Personalizador (temas clásicos):** se guardan en la base de datos. Algunos temas, como Astra o Kadence, tienen su propia opción de exportar e importar ajustes.

### **Práctica 2:** diseño del sitio con plantillas y tema hijo

**Enunciado**

Diseña la web de un centro de formación ficticio sobre tu instalación de la práctica 1. En la parte A crearás el diseño definitivo con un tema hijo; en la parte B, en el mismo sitio, comprobarás que el tema exportado funciona, personalizarás un tema clásico y crearás un tema propio. Al terminar, el sitio debe quedar con el tema hijo activo. Todo se hace desde el panel de WordPress, sin usar la terminal.

**Parte A. Diseño con un tema hijo**

1. Configura los ajustes básicos: título, descripción, zona horaria, enlaces permanentes con el nombre de la entrada y una página estática como portada.
2. Crea al menos cuatro páginas (*Inicio*, *Cursos*, *Quiénes somos*, *Contacto*) y seis entradas repartidas en dos categorías (*Noticias* y *Eventos*), con imagen destacada y texto alternativo.
3. Instala el tema Ollie desde Apariencia > Temas > Añadir tema, pruébalo con Vista previa en vivo y actívalo. Ollie es un tema de bloques muy popular, pensado para el editor del sitio, con numerosas variaciones de estilo y más de 50 patrones de diseño, por lo que permite personalizar mucho sin escribir código.
4. Instala el plugin Create Block Theme y crea un tema hijo de Ollie. Actívalo y, desde Apariencia > Editor > Estilos, elige una variación de estilo y ajusta la paleta de colores y la tipografía a la imagen del centro. Guarda los cambios en el tema hijo con Save Changes to Theme.
5. En el editor del sitio:
   - Modifica la cabecera (logotipo, título y navegación con submenú) y el pie (datos de contacto y enlaces legales), y guarda los cambios en el tema hijo.
   - Crea una plantilla específica para la categoría *Eventos* que se distinga de la de *Noticias*.
   - Crea una plantilla personalizada para la página de inicio y asígnala.
   - Crea un patrón sincronizado (por ejemplo, un aviso de "Matrícula abierta") y úsalo en al menos dos páginas.
6. Exporta el tema hijo con Create Block Theme > Export Zip y el patrón como JSON. Haz las capturas del sitio con el tema hijo antes de seguir con la parte B.

**Parte B. Otros temas en el mismo sitio**

7. Comprueba que la exportación funciona: activa Ollie, borra el tema hijo y vuelve a instalarlo desde Apariencia > Temas > Añadir tema > Subir tema con el `.zip` exportado. Actívalo y comprueba que el sitio se ve igual que antes.
8. Instala Astra, actívalo y transfórmalo siguiendo el ejemplo del apartado 7.7: paleta, tipografía, cabecera con franja superior y botón, banner del blog y pie de página. Haz una captura antes y otra después. Fíjate en que las páginas, las entradas y los menús no cambian: solo cambia el aspecto.
9. Con Create Block Theme > Create Blank Theme, crea un tema propio con tu nombre (se activa al crearlo). Define su paleta y su tipografía, diseña la cabecera y el pie, y crea al menos las plantillas *Páginas* y *Entradas individuales*. Guárdalo con Save Changes to Theme, haz una captura y expórtalo como `.zip`.
10. Vuelve a activar el tema hijo. Después, borra los temas que no vayas a usar: deja solo el tema hijo, Ollie (su tema padre) y un tema por defecto de reserva.

**Entrega:**

- Capturas del sitio principal (escritorio y móvil) y del editor del sitio.
- Capturas de Astra antes y después de la personalización.
- Una captura del tema propio.
- El `.zip` del tema hijo, el `.zip` del tema propio y el JSON del patrón.
- Una breve explicación de la diferencia entre plantilla, parte de plantilla y patrón, y entre el editor del sitio y el Personalizador.

## 8. Plugins

Un plugin (complemento) es un paquete de código PHP que añade o modifica funciones de WordPress sin tocar su núcleo: formularios, SEO, copias de seguridad, tienda en línea, seguridad, estadísticas… Se guardan en `wp-content/plugins/`.

```mermaid
flowchart LR
    N[Núcleo de WordPress] -->|"acciones (hooks)<br/>y filtros"| P1[Plugin de formularios]
    N --> P2[Plugin de SEO]
    N --> P3[Plugin de copias]
    T[Tema] -.->|aspecto| N
```

WordPress ofrece ganchos (*hooks*): puntos de su ejecución donde los plugins pueden "engancharse" para hacer algo (acciones) o modificar un dato (filtros). Así, un plugin cambia el comportamiento sin editar el núcleo, y las actualizaciones no lo borran.

### 8.1 Instalar, activar y eliminar

Todo se hace desde el menú Plugins del panel de administración.

#### Instalar y activar un plugin del directorio oficial

1. **Busca el plugin.** Ve a Plugins > Añadir plugin y escribe su nombre en Buscar plugins. Cada resultado muestra la valoración, el número de instalaciones activas, la fecha de la última actualización y si es compatible con tu versión de WordPress.
2. **Instálalo.** Pulsa Instalar ahora. WordPress descarga el plugin y su traducción al español.
3. **Actívalo.** Cuando termine, el botón cambia a Activar. Un plugin instalado pero no activado no hace nada.

![Instalar un plugin desde el directorio](assets/img/ud3/plugins-01-instalar.png)

*Figura: Yoast SEO instalado y listo para activarse desde Plugins > Añadir plugin.*

#### Gestionar los plugins instalados

En Plugins > Plugins instalados aparecen todos los plugins con sus acciones:

- **Activar / Desactivar:** desactivar detiene el plugin, pero conserva sus archivos y su configuración. Es lo primero que se hace cuando se sospecha que un plugin causa un error.
- **Ajustes:** muchos plugins añaden un enlace directo a su configuración (y, a menudo, su propio menú en la barra lateral).
- **Borrar:** solo aparece en los plugins desactivados. Elimina sus archivos y, en muchos casos, también sus datos de la base de datos. WordPress pide confirmación antes de borrarlo.
- **Activar las actualizaciones automáticas:** el plugin se actualizará solo cuando salga una versión nueva.
- **Acciones en lote:** permite activar, desactivar, actualizar o borrar varios plugins a la vez marcando sus casillas.

![Lista de plugins instalados](assets/img/ud3/plugins-02-lista.png)

*Figura: Yoast SEO activo (con los enlaces Ajustes y Desactivar) y otros dos plugins inactivos (con Activar y Borrar).*

#### Subir un plugin en ZIP

Si el plugin no está en el directorio oficial (uno de pago, o uno hecho por ti, como el del apartado 8.4), pulsa Subir plugin en Plugins > Añadir plugin, selecciona el archivo `.zip` y pulsa Instalar ahora. Después, actívalo.

![Subir un plugin en ZIP](assets/img/ud3/plugins-03-subir.png)

*Figura: el formulario para subir un plugin en formato ZIP.*

> Si subes un ZIP de un plugin que ya está instalado, WordPress te ofrece reemplazar la versión actual por la subida. Así se actualiza un plugin propio.

### 8.2 Cómo elegir un plugin

Cada plugin es código de terceros que se ejecuta en tu servidor. Antes de instalar uno, comprueba:

| Criterio | Qué mirar |
| --- | --- |
| Necesidad | ¿Lo puede hacer WordPress o el tema sin plugin? ¿Ya tienes otro plugin que lo hace? |
| Mantenimiento | Fecha de la última actualización y versión de WordPress con la que se ha probado |
| Popularidad | Número de instalaciones activas y valoraciones |
| Soporte | ¿Se responden las consultas del foro de soporte? |
| Origen | Descárgalo del directorio oficial o de la web de su autor. Nunca uses versiones "nulled" (de pago pirateadas): suelen contener código malicioso. |
| Rendimiento y privacidad | ¿Carga muchos scripts? ¿Envía datos a terceros o instala cookies? |

Menos es más: cada plugin añade código que mantener, posibles conflictos y posibles vulnerabilidades.

### 8.3 Plugins gratuitos más utilizados

Estos son algunos de los plugins gratuitos más instalados, agrupados por la necesidad que cubren. Todos se instalan desde Plugins > Añadir plugin y tienen además una versión de pago con funciones extra, que no necesitamos.

| Necesidad | Plugin | Qué hace |
| --- | --- | --- |
| Posicionamiento (SEO) | Yoast SEO | Analiza cada página, controla cómo aparece en Google y genera el mapa del sitio |
| Copias de seguridad | UpdraftPlus | Copias manuales y programadas de la base de datos y los archivos, y restauración |
| Formularios | Fluent Forms y WPForms | Formularios de contacto, inscripción o encuestas sin programar |
| Seguridad y doble factor | Wordfence y WP 2FA | Cortafuegos, análisis de malware e inicio de sesión con doble factor (2FA) |
| Rendimiento | LiteSpeed Cache | Caché de páginas y optimización de CSS, JavaScript e imágenes |

#### Yoast SEO

El SEO (*Search Engine Optimization*) es el conjunto de técnicas para que una web aparezca bien posicionada en los buscadores. Yoast SEO ayuda a conseguirlo sin conocimientos técnicos:

- **Analiza cada entrada y página** mientras la escribes y te dice qué mejorar, con un semáforo rojo, naranja o verde.
- **Controla el título SEO y la meta descripción**, que son el título y el texto que aparecen en los resultados de Google.
- **Genera automáticamente el mapa del sitio XML** (`/sitemap_index.xml`), la lista de páginas que se envía a los buscadores.
- **Avisa de problemas graves**, como tener desactivada la visibilidad en los buscadores (Ajustes > Lectura).

Ejemplo: optimizar la página *Cursos* para la búsqueda «cursos de informática».

1. **Abre la página.** Edita la página *Cursos* y pulsa el icono de Yoast (la «y») en la barra superior del editor.
2. **Indica la frase clave.** En Frase clave objetivo escribe «cursos de informática». Yoast analiza el texto al momento.
3. **Revisa el análisis.** Despliega Análisis SEO. Cada punto rojo es un problema con su explicación: en la captura, la frase clave no aparece en el texto, no hay enlaces ni imágenes… Corrígelos editando el contenido hasta que la mayoría estén en verde.

![Análisis SEO de Yoast](assets/img/ud3/plugins-04-yoast-analisis.png)

*Figura: el análisis SEO de la página Cursos con sus problemas.*

4. **Define cómo aparecerá en Google.** Pulsa Apariencia en buscadores. Escribe la Meta description (un resumen atractivo de unos 150 caracteres) y, si quieres, cambia el Título SEO. La vista previa muestra el resultado tal como lo vería alguien en Google.
5. **Guarda la página.** Los cambios de Yoast se guardan al guardar o actualizar la página.

![Apariencia en buscadores de Yoast](assets/img/ud3/plugins-05-yoast-buscadores.png)

*Figura: vista previa de Google con la meta description escrita.*

> En nuestras máquinas virtuales Yoast mostrará el aviso «Estás bloqueando el acceso a los robots», porque en la instalación marcamos *Disuade a los motores de búsqueda de indexar este sitio*. Es lo correcto para un sitio de pruebas; en un sitio real hay que desmarcarlo en Ajustes > Lectura.

#### UpdraftPlus

UpdraftPlus hace copias de seguridad completas desde el panel: base de datos, plugins, temas, archivos subidos y el resto de `wp-content`. Permite programarlas, enviarlas a un almacenamiento externo (Google Drive, Dropbox, FTP…) y restaurarlas con un clic. Se configura en Ajustes > Copias de seguridad de UpdraftPlus.

Ejemplo: hacer una copia manual y descargarla.

1. **Lanza la copia.** En la pestaña Copia de seguridad / Restaurar pulsa Hacer ahora una copia de seguridad. En la ventana, deja marcadas la base de datos y los archivos y pulsa de nuevo Hacer ahora una copia de seguridad.

![Copia de seguridad con UpdraftPlus](assets/img/ud3/plugins-06-updraft-copia.png)

*Figura: ventana para realizar una nueva copia de seguridad.*

2. **Espera a que termine.** Una barra muestra el progreso. Al acabar, el último mensaje del registro indica que la copia se ha completado.
3. **Descárgala.** En Copias de seguridad existentes aparece la copia dividida en partes: Base de datos, Plugins, Temas, Subidas y Otros. Pulsa cada una para descargarla a tu ordenador.

![Copias de seguridad existentes en UpdraftPlus](assets/img/ud3/plugins-07-updraft-lista.png)

*Figura: la copia terminada, con sus partes y los botones Restaurar y Borrar.*

4. **Prográmalas.** En la pestaña Ajustes elige la frecuencia de las copias de archivos y de base de datos (por ejemplo, semanal y diaria), cuántas copias conservar y dónde enviarlas.

> Por defecto las copias se guardan en el propio servidor (`wp-content/updraft`). Si el servidor se estropea, se pierden con él: descárgalas o configura un almacenamiento remoto. Las copias de seguridad se tratan en detalle en el apartado 12.

#### Fluent Forms

Fluent Forms permite crear formularios arrastrando campos, sin escribir código, y guarda en la base de datos todo lo que envían los visitantes. Al activarlo crea dos formularios de ejemplo; aparece el menú Fluent Forms.

Ejemplo: un formulario de contacto en una página.

1. **Crea o edita el formulario.** En Fluent Forms > Formularios abre *Contact Form Demo* o pulsa Añadir un nuevo formulario y elige una plantilla. En el editor, arrastra campos desde la derecha (nombre, correo, área de texto, desplegable…) y pulsa sobre un campo para cambiar su etiqueta, por ejemplo de *First Name* a *Nombre*. Pulsa Save Form.

![Editor de Fluent Forms](assets/img/ud3/plugins-08-fluent-editor.png)

*Figura: el editor de Fluent Forms, con los campos disponibles a la derecha.*

2. **Insértalo en una página.** Edita la página *Contacto*, añade el bloque Fluent Forms y elige el formulario. También puedes copiar su shortcode (`[fluentform id="1"]`), que aparece en la lista de formularios, y pegarlo en un bloque Shortcode.

![Formulario de Fluent Forms en una página](assets/img/ud3/plugins-09-fluent-pagina.png)

*Figura: el formulario insertado en una página del sitio.*

3. **Consulta los envíos.** Cada vez que alguien envía el formulario, el mensaje queda guardado en Fluent Forms > Entradas, donde puedes leerlo, marcarlo como leído o exportarlo.

![Entradas recibidas en Fluent Forms](assets/img/ud3/plugins-10-fluent-entradas.png)

*Figura: un mensaje de prueba recibido a través del formulario.*

> En nuestra máquina virtual el envío de correo no funciona, porque el servidor no tiene configurado ningún servicio de correo. Por eso es útil que Fluent Forms guarde los envíos en la base de datos: puedes comprobar que el formulario funciona sin recibir el correo. En un sitio real se usa un plugin SMTP (WP Mail SMTP) con una cuenta de correo del dominio.

#### WPForms

WPForms es otro constructor de formularios muy popular, con cientos de plantillas. Funciona de forma parecida a Fluent Forms, pero su versión gratuita (WPForms Lite) no guarda los envíos en la base de datos: solo los manda por correo. Por eso, en nuestras máquinas virtuales, sin correo, Fluent Forms es más práctico.

1. **Crea el formulario.** Ve a WPForms > Añadir nuevo. Escribe un nombre (por ejemplo, *Solicitud de información*) y elige la plantilla Formulario de contacto simple.
2. **Personalízalo.** En el constructor, añade campos desde Añadir campos y pulsa sobre un campo para cambiar sus opciones en Opciones de campo. En Ajustes > Notificaciones se indica a qué correo se envían los mensajes. Pulsa Guardar.
3. **Insértalo.** Pulsa Incrustar o, desde el editor de la página, añade el bloque WPForms y elige el formulario.

![Constructor de WPForms](assets/img/ud3/plugins-11-wpforms-editor.png)

*Figura: el constructor de WPForms con la plantilla de contacto simple.*

> No instales varios plugins para lo mismo: elige uno de los dos constructores de formularios.

#### Wordfence

Wordfence es el plugin de seguridad más instalado. Incluye un cortafuegos de aplicación web (WAF) que bloquea ataques conocidos, un análisis de malware que compara tus archivos con los originales, límite de intentos de inicio de sesión y doble factor de autenticación (2FA).

Al activarlo pide registrar una licencia gratuita con un correo electrónico (botón Obtén tu licencia de Wordfence). Hasta que no se registra, el plugin muestra el aviso «La instalación de Wordfence está incompleta».

![Licencia de Wordfence](assets/img/ud3/plugins-12-wordfence-licencia.png)

*Figura: Wordfence pide registrar una licencia gratuita para completar la instalación.*

Ejemplo: activar el doble factor para los administradores.

1. **Activa 2FA en el sitio.** Ve a Wordfence > Seguridad de acceso > Ajustes y activa el interruptor Activar 2FA.
2. **Elige quién lo usa.** En ¿Quién puede usar 2FA? indica, para cada rol, si el doble factor es Obligatorio, Opcional o No permitido. Lo recomendable es hacerlo obligatorio para el Administrador. Pulsa Guardar cambios.

![Ajustes de 2FA de Wordfence por rol](assets/img/ud3/plugins-13-wordfence-2fa.png)

*Figura: el doble factor configurado por rol.*

3. **Configura tu cuenta.** En la pestaña Mi 2FA, escanea el código QR con una aplicación de autenticación del móvil (Google Authenticator, Microsoft Authenticator, FreeOTP…). Descarga los códigos de recuperación y guárdalos en lugar seguro: sirven para entrar si pierdes el móvil. Escribe el código de seis cifras que muestra la aplicación y pulsa Activar.

![Configuración de Mi 2FA en Wordfence](assets/img/ud3/plugins-14-wordfence-qr.png)

*Figura: la pantalla Mi 2FA. El código QR y los códigos de recuperación se han difuminado: son secretos.*

A partir de ese momento, al iniciar sesión WordPress pedirá, además de la contraseña, el código que genera la aplicación.

> Haz una copia de seguridad antes de activar el doble factor y no lo pruebes por primera vez con tu única cuenta de administrador: si algo falla, podrías quedarte sin acceso. Ten preparado otro administrador o los códigos de recuperación.

#### WP 2FA

Si solo necesitas el doble factor, sin el resto de funciones de Wordfence, WP 2FA es una alternativa más ligera y sencilla. No uses los dos a la vez.

1. **Define la política.** Ve a WP 2FA > Políticas 2FA > Enforcement and exclusions. En Forzar el uso de 2FA en elige Todos los usuarios, Sólo para usuarios y perfiles específicos (por ejemplo, los administradores y editores) o No forzar a ningún usuario. Pulsa Save settings.

![Políticas de WP 2FA](assets/img/ud3/plugins-15-wp2fa-politicas.png)

*Figura: la política de obligatoriedad del doble factor en WP 2FA.*

2. **Configura cada cuenta.** Cada usuario va a Usuarios > Perfil y, en Ajustes de la identificación de dos factores, pulsa Configurar 2FA. Un asistente le guía para escanear el código QR con la aplicación del móvil e introducir el primer código. Si la política lo obliga, el usuario tendrá que hacerlo en su siguiente inicio de sesión.

![Configurar 2FA desde el perfil](assets/img/ud3/plugins-16-wp2fa-perfil.png)

*Figura: el botón Configurar 2FA en el perfil del usuario.*

#### LiteSpeed Cache

Una caché guarda una copia ya generada de cada página, de modo que WordPress no tiene que ejecutar PHP ni consultar la base de datos en cada visita: la web responde mucho más rápido. LiteSpeed Cache es uno de los plugins de rendimiento más instalados y reúne dos tipos de funciones:

- **Caché de páginas:** solo funciona si el servidor web es LiteSpeed (o con su CDN QUIC.cloud). En nuestro servidor, que usa Apache, el plugin muestra la advertencia «Las funciones de la caché de LSCache en esta página no están disponibles en este momento».
- **Optimización de página:** minifica (elimina espacios y comentarios) y combina archivos CSS y JavaScript, carga las imágenes de forma diferida, etc. Estas funciones sí sirven en Apache.

![Caché de LiteSpeed en un servidor Apache](assets/img/ud3/plugins-17-litespeed-cache.png)

*Figura: la advertencia de LiteSpeed Cache en un servidor que no es LiteSpeed.*

Ejemplo: minificar el CSS del sitio.

1. Ve a LiteSpeed Cache > Optimización de página, pestaña Ajustes de CSS.
2. Pon Minificar CSS en ON y pulsa Guardar cambios.
3. Abre la web en una ventana privada y mira su código fuente (`Ctrl + U`): las hojas de estilo ya no se cargan desde el tema, sino desde `wp-content/litespeed/css/`, en versión minificada.
4. Si algo se ve mal, vuelve a ponerlo en OFF y pulsa Purgar todo en el menú de LiteSpeed de la barra superior.

![Optimización de página de LiteSpeed Cache](assets/img/ud3/plugins-18-litespeed-optimizacion.png)

*Figura: las opciones de optimización de CSS de LiteSpeed Cache.*

> Activa las optimizaciones de una en una y comprueba la web después de cada cambio: combinar o retrasar archivos puede romper el diseño o algunas funciones. En un servidor Apache, si quieres caché de páginas, plugins como WP Super Cache funcionan sin un servidor especial.

#### Otros plugins populares

| Categoría | Plugins | Para qué |
| --- | --- | --- |
| Formularios | Contact Form 7 | Formularios sencillos basados en etiquetas |
| SEO | Rank Math | Alternativa a Yoast SEO |
| Antispam | Akismet, Antispam Bee | Filtrar comentarios y envíos de spam |
| Seguridad | Limit Login Attempts Reloaded | Limitar los intentos de inicio de sesión |
| Copias y migración | All-in-One WP Migration, Duplicator | Mover un sitio completo a otro servidor |
| Imágenes | Smush, Converter for Media | Comprimir imágenes y convertirlas a WebP |
| Constructores visuales | Elementor, Spectra, Kadence Blocks | Diseño de páginas avanzado |
| Tienda en línea | WooCommerce | Productos, carrito, pagos y envíos |
| Correo | WP Mail SMTP | Enviar el correo del sitio mediante un servidor SMTP fiable |
| Legal y cookies | Complianz, CookieYes | Aviso de cookies y bloqueo previo al consentimiento (RGPD) |
| Multilingüe | Polylang, TranslatePress | Sitio en varios idiomas |
| Usuarios y roles | Members, User Role Editor | Crear roles y modificar capacidades (apartado 9.2) |
| Estadísticas | Site Kit by Google, Koko Analytics | Visitas y comportamiento de los usuarios |
| Registro de actividad | Simple History, WP Activity Log | Quién hizo qué y cuándo en el panel |
| Utilidades | Redirection, Create Block Theme | Redirecciones 301, herramientas de tema |

### 8.4 Un plugin propio

Crear un plugin sencillo ayuda a entender cómo funciona WordPress por dentro. Vamos a crear uno que añade un shortcode `[aviso]`: un código entre corchetes que, al escribirlo en una página, se convierte en un recuadro de aviso de color. No hace falta saber PHP: basta con copiar el código con cuidado y entender qué hace cada parte.

Si quieres comprobar el resultado antes de hacerlo, puedes [descargar el plugin terminado](assets/descargas/iaw-avisos.zip).

#### Paso 1. Crear el archivo del plugin

Un plugin puede ser un único archivo PHP dentro de una carpeta. Lo creamos en nuestro ordenador:

1. **Crea la carpeta.** En el Escritorio, crea una carpeta llamada `iaw-avisos` (en minúsculas y sin espacios).
2. **Abre un editor de texto.** Usa el Bloc de notas o, mejor, Visual Studio Code. No uses Word: añade formato que estropea el código.
3. **Copia el código.** Pega exactamente este contenido:

```php
<?php
/*
Plugin Name: IAW Avisos
Description: Añade el shortcode [aviso] para mostrar un recuadro de aviso en cualquier página o entrada.
Version: 1.0
Author: Tu nombre
*/

// Si alguien intenta abrir este archivo directamente desde el navegador, se detiene.
if ( ! defined( 'ABSPATH' ) ) {
    exit;
}

// Esta función crea el recuadro del aviso.
function iaw_mostrar_aviso( $atributos, $contenido = '' ) {

    // Valores que se usan si no se indican en el shortcode.
    $atributos = shortcode_atts(
        array(
            'titulo' => 'Aviso',
            'color'  => '#2a5542',
        ),
        $atributos
    );

    // Limpiamos los datos antes de mostrarlos (seguridad).
    $titulo = esc_html( $atributos['titulo'] );
    $color  = esc_attr( $atributos['color'] );
    $texto  = esc_html( $contenido );

    // Devolvemos el HTML del recuadro.
    return '<div style="border-left: 6px solid ' . $color . '; background: #f6f7f7; padding: 1em; margin: 1em 0;">'
        . '<strong style="color: ' . $color . ';">' . $titulo . '</strong><br>'
        . $texto
        . '</div>';
}

// Registramos el shortcode [aviso] y le decimos qué función debe usar.
add_shortcode( 'aviso', 'iaw_mostrar_aviso' );
```

4. **Guárdalo.** Guarda el archivo dentro de la carpeta con el nombre `iaw-avisos.php`. En el Bloc de notas, elige Tipo: Todos los archivos y Codificación: UTF-8; si no, se guardará como `iaw-avisos.php.txt`.

#### Paso 2. Entender el código

| Parte del código | Qué hace |
| --- | --- |
| `<?php` | Indica que empieza código PHP. Siempre es la primera línea. |
| El comentario `/* ... */` del principio | Es la cabecera del plugin. WordPress lee `Plugin Name`, `Description`, `Version` y `Author` para mostrarlo en la lista de plugins. Sin `Plugin Name`, WordPress no lo reconoce. |
| `if ( ! defined( 'ABSPATH' ) ) { exit; }` | Medida de seguridad: si alguien abre el archivo directamente desde el navegador, sin pasar por WordPress, se detiene. |
| `function iaw_mostrar_aviso( ... ) { ... }` | Define una función: un bloque de instrucciones con nombre. Recibe los atributos del shortcode (`$atributos`) y el texto que va entre `[aviso]` y `[/aviso]` (`$contenido`). El prefijo `iaw_` evita que el nombre coincida con el de otro plugin. |
| `shortcode_atts( array( ... ), $atributos )` | Fija los valores por defecto: si no se indica `titulo`, se usa «Aviso»; si no se indica `color`, se usa verde. |
| `esc_html()` y `esc_attr()` | Limpian los textos antes de mostrarlos para que nadie pueda colar código malicioso en la página (ataques XSS). |
| `return '<div ...>' . $titulo . ...` | Construye el HTML del recuadro. El punto (`.`) une textos en PHP. Lo que devuelve la función es lo que aparece en la página en lugar del shortcode. |
| `add_shortcode( 'aviso', 'iaw_mostrar_aviso' )` | Registra el shortcode: cuando WordPress encuentre `[aviso]` en un contenido, llamará a la función `iaw_mostrar_aviso`. |

#### Paso 3. Comprimir e instalar el plugin

1. **Comprime la carpeta.** Pulsa con el botón derecho sobre la carpeta `iaw-avisos` y elige Comprimir en archivo ZIP (en Windows 11, Comprimir en > Archivo ZIP). Obtendrás `iaw-avisos.zip`. Comprime la carpeta, no solo el archivo PHP.
2. **Súbelo a WordPress.** Ve a Plugins > Añadir plugin, pulsa Subir plugin, selecciona `iaw-avisos.zip` y pulsa Instalar ahora.

![Subir el plugin propio](assets/img/ud3/propio-01-subir.png)

*Figura: el ZIP del plugin seleccionado, listo para instalar.*

3. **Actívalo.** Cuando aparezca «Plugin instalado correctamente», pulsa Activar plugin. *IAW Avisos* aparecerá en la lista de plugins con la descripción que escribimos en la cabecera.

![Plugin propio instalado](assets/img/ud3/propio-02-instalado.png)

*Figura: el plugin se ha instalado a partir del ZIP.*

> Si al activarlo aparece un error, normalmente es un fallo al copiar el código: falta un punto y coma, una comilla o una llave. WordPress desactiva el plugin automáticamente y muestra la línea del error. Corrige el archivo, vuelve a comprimir la carpeta y súbela de nuevo eligiendo Reemplazar actual con la subida.

#### Paso 4. Usar el shortcode

Edita una página, añade un bloque Shortcode (escribe `/shortcode`) y escribe dentro el aviso. Puedes indicar el título y el color (en formato hexadecimal, como en CSS) o dejar los valores por defecto:

```text
[aviso titulo="Matrícula abierta" color="#b3261e"]El plazo de matrícula termina el 30 de junio.[/aviso]

[aviso titulo="Nuevo curso"]En septiembre empieza el curso de Administración de Sistemas.[/aviso]
```

![Shortcodes en el editor](assets/img/ud3/propio-03-shortcode.png)

*Figura: dos avisos escritos en bloques Shortcode.*

Guarda la página y ábrela: cada shortcode se ha convertido en un recuadro.

![Resultado del plugin propio](assets/img/ud3/propio-04-resultado.png)

*Figura: los dos avisos en la página publicada. El segundo usa el color por defecto.*

Para modificar el plugin más adelante, cambia el archivo en tu ordenador, vuelve a comprimir la carpeta y súbela otra vez. También se puede editar desde Plugins > Editor de archivos de plugins, pero un error al guardar puede dejar el sitio sin funcionar, así que es mejor trabajar sobre tu copia y probar en un sitio de pruebas.

## 9. Usuarios y roles

WordPress controla lo que puede hacer cada persona mediante roles. Cada rol es un conjunto de capacidades (*capabilities*): permisos concretos como `edit_posts`, `publish_posts`, `upload_files` o `manage_options`.

![Pirámide de roles de WordPress](assets/img/ud3/roles.svg)

*Figura: roles predeterminados de WordPress, de más a menos permisos.*

| Capacidad | Suscriptor | Colaborador | Autor | Editor | Administrador |
| --- | :---: | :---: | :---: | :---: | :---: |
| Leer y editar su perfil | ✔ | ✔ | ✔ | ✔ | ✔ |
| Escribir y editar sus entradas (sin publicar) | | ✔ | ✔ | ✔ | ✔ |
| Publicar sus entradas | | | ✔ | ✔ | ✔ |
| Subir archivos | | | ✔ | ✔ | ✔ |
| Editar y publicar entradas de otros | | | | ✔ | ✔ |
| Gestionar páginas, categorías y comentarios | | | | ✔ | ✔ |
| Instalar plugins y temas | | | | | ✔ |
| Gestionar usuarios | | | | | ✔ |
| Cambiar los ajustes del sitio | | | | | ✔ |

El Superadministrador solo existe en las instalaciones multisitio (una red de varios sitios WordPress con una sola instalación) y administra la red completa.

### 9.1 Crear y gestionar usuarios

Los usuarios se pueden gestionar de tres formas: desde el panel de administración (lo habitual), desde la terminal con WP-CLI y directamente en la base de datos con phpMyAdmin (útil para recuperar el acceso cuando no se puede entrar al panel).

#### Desde el panel de administración

1. **Crea el usuario.** Ve a Usuarios > Añadir usuario. Rellena el nombre de usuario y el correo (obligatorios), el nombre y los apellidos. WordPress genera una contraseña segura; puedes cambiarla o pulsar Mostrar para copiarla.
2. **Elige el rol.** En el desplegable Perfil elige el rol (Suscriptor, Colaborador, Autor, Editor o Administrador). En WordPress en español, el rol aparece con el nombre *Perfil*.
3. **Decide si avisarle.** Si marcas Enviar aviso al usuario, recibirá un correo con un enlace para establecer su contraseña (en nuestra máquina virtual no se envía correo). Pulsa Añadir usuario.

![Añadir usuario desde el panel](assets/img/ud3/usuarios-01-anadir.png)

*Figura: creación de la usuaria lucia con el rol Editor.*

En Usuarios > Todos los usuarios aparecen todas las cuentas con su rol. Desde aquí puedes:

- **Editar un usuario:** cambiar sus datos, su rol o su contraseña.
- **Cambiar el rol de varios a la vez:** marca sus casillas, elige el rol en Cambiar perfil a… y pulsa Cambiar.
- **Enviar el restablecimiento de la contraseña:** manda al usuario un enlace para crear una nueva.
- **Borrar un usuario:** WordPress pregunta a quién atribuir su contenido, para no perderlo.

![Lista de usuarios](assets/img/ud3/usuarios-02-lista.png)

*Figura: la lista de usuarios con sus roles y las acciones de la usuaria lucia.*

Además:

- **Perfil:** cada usuario puede cambiar su nombre visible, su contraseña y su biografía, y generar contraseñas de aplicación (para acceder a la API REST desde otros programas).
- **Ajustes > Generales:** si activas *Cualquiera puede registrarse*, elige con cuidado el perfil por defecto de los nuevos usuarios (normalmente, *Suscriptor*).

#### Desde la terminal con WP-CLI

```bash
wp user list --fields=ID,user_login,user_email,roles
wp user create lucia lucia@ejemplo.com --role=editor --display_name="Lucía Pérez"
wp user create pablo pablo@ejemplo.com --role=contributor
wp user set-role pablo author
wp user update pablo --user_pass="Cambiar123!"
wp user delete pablo --reassign=1
```

`create` muestra en pantalla la contraseña generada; el usuario debe cambiarla en su primer acceso. `--reassign=1` atribuye el contenido del usuario borrado al usuario con ID 1.

#### Desde phpMyAdmin

phpMyAdmin es una aplicación web para gestionar bases de datos MySQL desde el navegador. Se abre en `https://localhost:8443/phpmyadmin`. Inicia sesión con el usuario y la contraseña de la base de datos que creaste en el apartado 4.5 (`wpuser`). En el panel izquierdo, abre la base de datos `wordpress`.

> Si no lo tienes instalado, instálalo en la VM con `sudo apt install phpmyadmin`. En el asistente, marca *apache2* con la barra espaciadora y responde *Sí* a configurar la base de datos con dbconfig-common.

Los usuarios se guardan en dos tablas (el prefijo `wp_` puede ser otro si lo cambiaste al instalar):

- **`wp_users`:** una fila por usuario con su nombre de usuario (`user_login`), su contraseña cifrada (`user_pass`), su correo y su fecha de alta.
- **`wp_usermeta`:** datos adicionales de cada usuario, uno por fila. Entre ellos está su rol.

![La tabla wp_users en phpMyAdmin](assets/img/ud3/pma-01-wp-users.png)

*Figura: la tabla `wp_users`. Las contraseñas cifradas y el correo personal se han difuminado.*

> Antes de modificar nada en la base de datos, haz una copia de seguridad (pestaña Exportar). Un error aquí puede dejar el sitio inaccesible.

Ejemplo 1: cambiar la contraseña de un usuario. Es la forma de recuperar el acceso al panel cuando se ha olvidado la contraseña y no funciona el correo.

1. Abre la tabla `wp_users` y pulsa Editar en la fila del usuario.
2. En la fila `user_pass`, elige la función MD5 en la columna Función y escribe la nueva contraseña en Valor.
3. Pulsa Continuar. phpMyAdmin ejecuta `UPDATE wp_users SET user_pass = MD5('...') WHERE ID = ...`.

![Cambiar una contraseña con MD5](assets/img/ud3/pma-02-cambiar-contrasena.png)

*Figura: la nueva contraseña con la función MD5.*

El usuario ya puede entrar con la nueva contraseña. MD5 es un cifrado antiguo e inseguro, pero WordPress lo acepta y, en cuanto el usuario inicia sesión, sustituye ese valor por un cifrado moderno.

Ejemplo 2: ver y cambiar el rol de un usuario. El rol se guarda en `wp_usermeta`, en la fila con `meta_key` igual a `wp_capabilities`, y el nivel en la fila `wp_user_level`. Pulsa la pestaña SQL de la tabla `wp_usermeta` y ejecuta:

```sql
SELECT umeta_id, user_id, meta_key, meta_value
FROM wp_usermeta
WHERE meta_key IN ('wp_capabilities', 'wp_user_level')
ORDER BY user_id;
```

![Roles en la tabla wp_usermeta](assets/img/ud3/pma-03-capacidades.png)

*Figura: el rol y el nivel de cada usuario.*

El valor de `wp_capabilities` es un texto serializado de PHP. `a:1:{s:6:"editor";b:1;}` significa: una lista (`a`) de 1 elemento, cuyo nombre es un texto (`s`) de 6 caracteres, `editor`, con valor verdadero (`b:1`). Para cambiar el rol de un usuario, edita esa fila y escribe el del nuevo rol, con el número de caracteres correcto:

| Rol | `wp_capabilities` | `wp_user_level` |
| --- | --- | --- |
| Administrador | `a:1:{s:13:"administrator";b:1;}` | 10 |
| Editor | `a:1:{s:6:"editor";b:1;}` | 7 |
| Autor | `a:1:{s:6:"author";b:1;}` | 2 |
| Colaborador | `a:1:{s:11:"contributor";b:1;}` | 1 |
| Suscriptor | `a:1:{s:10:"subscriber";b:1;}` | 0 |

Ejemplo 3: crear un usuario completo. En la pestaña SQL de la tabla `wp_users`, ejecuta estas sentencias. La primera crea el usuario, la segunda guarda su identificador en una variable y la tercera le asigna el rol de autor:

```sql
INSERT INTO wp_users (user_login, user_pass, user_nicename, user_email, user_registered, display_name)
VALUES ('pablo', MD5('Cambiar123!'), 'pablo', 'pablo@ejemplo.com', NOW(), 'Pablo Gómez');

SET @id = LAST_INSERT_ID();

INSERT INTO wp_usermeta (user_id, meta_key, meta_value) VALUES
(@id, 'wp_capabilities', 'a:1:{s:6:"author";b:1;}'),
(@id, 'wp_user_level', '2');
```

![Crear un usuario con SQL en phpMyAdmin](assets/img/ud3/pma-04-sql-crear-usuario.png)

*Figura: las sentencias SQL en la pestaña SQL, listas para ejecutarse con Continuar.*

El usuario *pablo* aparecerá en Usuarios > Todos los usuarios con el rol Autor y podrá iniciar sesión. Crear usuarios así solo tiene sentido para aprender cómo funciona WordPress por dentro o en una emergencia; en el día a día se usa el panel.

### 9.2 Roles personalizados

A veces ningún rol predeterminado encaja. Por ejemplo, queremos un rol Revisor que pueda editar y publicar entradas de cualquiera (como un editor), pero no pueda borrar contenido ni gestionar páginas.

#### Desde el panel: plugin Members

1. **Instala Members.** Instala y activa el plugin *Members* (o *User Role Editor*). Aparece el menú Members.
2. **Crea el rol.** Ve a Members > Añadir nuevo perfil y escribe el nombre: *Revisor*.
3. **Elige sus capacidades.** Las capacidades están agrupadas en pestañas (General, Entradas, Páginas, Medios…). Marca en la columna Conceder: Leer, Editar entradas, Editar entradas de otros, Editar entradas publicadas, Publicar entradas, Subir archivos y Moderar comentarios. Deja sin marcar las de borrar y las de páginas. El recuadro Perfil de la derecha cuenta las capacidades concedidas.
4. **Guárdalo.** Pulsa Añadir perfil.
5. **Asígnalo y compruébalo.** Asigna el rol a un usuario desde Usuarios y comprueba lo que ve iniciando sesión con él en una ventana privada del navegador.

![Crear un rol con Members](assets/img/ud3/usuarios-03-rol-members.png)

*Figura: el rol Revisor con las capacidades de entradas concedidas.*

#### Desde la terminal con WP-CLI

```bash
wp role create revisor "Revisor"
wp cap add revisor read edit_posts edit_others_posts edit_published_posts publish_posts upload_files moderate_comments
wp cap list revisor
wp user set-role lucia revisor
```

> Los roles y sus capacidades se guardan en la base de datos, en la opción `wp_user_roles` de la tabla `wp_options`, como un texto serializado muy largo. Se puede ver con phpMyAdmin, pero no conviene editarlo a mano: un carácter mal contado rompe todos los roles del sitio. Para los roles, usa el panel o WP-CLI.

### 9.3 Buenas prácticas con usuarios

- **Principio de mínimo privilegio:** da a cada persona el rol mínimo que necesita. Quien solo escribe artículos no necesita ser administrador.
- **Pocas cuentas de administrador:** nominales (una por persona, nunca compartidas) y con doble factor de autenticación (Wordfence o WP 2FA, apartado 8.3).
- **Contraseñas largas y únicas:** elimina o degrada las cuentas que ya no se usan.
- **Nunca `admin` como nombre de usuario:** es el primero que prueban los ataques automatizados.

### **Práctica 3:** usuarios, roles y plugins

**Enunciado**

Amplía el sitio de la práctica 2 para que lo gestione un equipo de personas y para cubrir nuevas necesidades del centro de formación con plugins, incluido uno propio.

**Debes realizar:**

1. **Usuarios de cada rol.** Crea al menos un usuario de cada rol predeterminado: suscriptor, colaborador, autor y editor. Crea al menos uno desde el panel, otro con WP-CLI y otro desde phpMyAdmin (apartado 9.1).
2. **Rol personalizado.** Crea con el plugin Members el rol *Revisor* del apartado 9.2, o uno propio justificado (por ejemplo, *Profesor*, que pueda escribir y publicar entradas de la categoría *Eventos* y subir archivos). Asígnalo a un usuario nuevo e inicia sesión con él para comprobar que sus permisos son los esperados.
3. **Flujo editorial.** Con el colaborador, escribe una entrada y envíala a revisión; con el editor o el revisor, revísala y publícala. Documenta con capturas qué ve cada rol en su menú.
4. **Plugins.** Instala y configura al menos tres de los plugins del apartado 8.3, cada uno con un ejemplo útil para el centro. Por ejemplo:
   - Yoast SEO: frase clave, título SEO y meta descripción de la portada y de la página *Cursos*.
   - UpdraftPlus: una copia de seguridad completa, descargada a tu ordenador, y la programación semanal.
   - Fluent Forms o WPForms: un formulario de solicitud de información en la página *Contacto*.
   - Wordfence o WP 2FA: doble factor obligatorio para los administradores.
   - LiteSpeed Cache: minificación del CSS, comprobando que la web se sigue viendo bien.
5. **Plugin propio.** Crea e instala el plugin `iaw-avisos` del apartado 8.4 y personalízalo. Por ejemplo, cambia el color por defecto por el de tu centro, añade un borde redondeado o un icono al título, o añade un atributo nuevo (como `fecha`, que se muestre debajo del título). Cambia la versión en la cabecera a `1.1`. Úsalo en al menos dos páginas.

**Entrega:** capturas de cada apartado, una tabla de usuarios con su rol (sin contraseñas), una tabla de plugins con su función, su versión y para qué lo has usado, y el `.zip` de tu plugin propio.

## 10. Sindicación de contenidos

Sindicar un contenido es ponerlo a disposición de otros sitios o aplicaciones en un formato estándar, para que puedan leerlo o mostrarlo automáticamente sin visitar la web. El formato más conocido es RSS (y su alternativa Atom): un archivo XML con la lista de las últimas publicaciones.

```mermaid
flowchart LR
    W[Tu WordPress] -->|"/feed/"| L1[Lector de feeds<br/>Thunderbird, extensión del navegador]
    W -->|"/feed/"| O[Otro sitio web<br/>bloque RSS]
    W -->|"/feed/"| S[Servicio de boletines<br/>o redes sociales]
    E[Feed externo<br/>p. ej. un blog de noticias] -->|RSS| W
```

Aunque nuestro sitio solo existe en `localhost`, podemos probar casi todo: el navegador y los programas de Windows sí llegan a la máquina virtual, y la máquina virtual tiene salida a Internet para leer feeds externos. Usaremos la dirección HTTPS del sitio (apartado 4.10).

### 10.1 Los feeds que genera WordPress

WordPress crea los feeds automáticamente, sin necesidad de plugins:

| Feed | Dirección en nuestra máquina virtual |
| --- | --- |
| Últimas entradas (RSS 2.0) | `https://localhost:8443/feed/` |
| Últimas entradas (Atom) | `https://localhost:8443/feed/atom/` |
| Últimos comentarios | `https://localhost:8443/comments/feed/` |
| Una categoría | `https://localhost:8443/category/noticias/feed/` |
| Una etiqueta | `https://localhost:8443/tag/matricula/feed/` |
| Un autor | `https://localhost:8443/author/lucia/feed/` |
| Comentarios de una entrada | La dirección de la entrada seguida de `feed/` |
| Resultados de una búsqueda | `https://localhost:8443/?s=curso&feed=rss2` |

Con los enlaces permanentes simples, las direcciones usan parámetros: `?feed=rss2`, `?cat=3&feed=rss2`…

Ejercicio: ver tu propio feed.

1. **Ábrelo en el navegador.** Escribe `https://localhost:8443/feed/`. Verás el XML del feed: el `<channel>` con el título y la descripción del sitio y, dentro, un `<item>` por cada entrada con su título (`<title>`), enlace (`<link>`), fecha (`<pubDate>`), categorías (`<category>`) y contenido.

![El feed RSS en el navegador](assets/img/ud3/sindicacion-01-feed.png)

*Figura: el feed de las últimas entradas abierto en el navegador.*

2. **Abre el feed de una categoría.** Prueba `https://localhost:8443/category/noticias/feed/`: solo aparecen las entradas de esa categoría.
3. **Cambia lo que incluye.** Ve a Ajustes > Lectura. En Número de elementos recientes que se muestran en los feeds elige, por ejemplo, 5, y en Para cada entrada en el feed, incluir elige Extracto. Guarda y recarga el feed: ahora tiene menos elementos y cada uno solo trae un resumen, lo que obliga al lector a visitar la web para leer el resto.

![Ajustes de los feeds en Ajustes > Lectura](assets/img/ud3/sindicacion-02-lectura.png)

*Figura: el número de elementos del feed y si incluyen el texto completo o el extracto.*

4. **Valídalo.** Abre el [validador de feeds del W3C](https://validator.w3.org/feed/). Como tu sitio solo existe en `localhost`, el validador no puede descargarlo: copia todo el contenido del feed desde el navegador y pégalo en la pestaña Validate by Direct Input.

### 10.2 Suscribirse al feed con un lector

Un lector de feeds comprueba cada cierto tiempo los feeds a los que estás suscrito y te muestra las novedades, sin tener que visitar cada web. Lo más sencillo es usar una extensión del navegador de Windows, que ya conoce el aviso del certificado autofirmado de tu sitio:

1. **Instala la extensión.** En Chrome o Edge, instala desde su tienda de extensiones un lector RSS, como Feedbro.
2. **Suscríbete.** Abre la extensión, elige añadir un nuevo feed y pega `https://localhost:8443/feed/`. Aparecerán tus últimas entradas.
3. **Comprueba que funciona.** Publica una entrada nueva en WordPress y actualiza el feed en la extensión: la entrada nueva aparece en la lista.

Repite el proceso con el feed de una categoría para suscribirte solo a las noticias.

> También puedes usar Thunderbird (Nuevo > Canales y después Administrar suscripciones). Si no consigue descargar el feed, el motivo es el certificado autofirmado: es una limitación del laboratorio, que no ocurre en un sitio real con un certificado válido.

### 10.3 Ofrecer la suscripción en tu sitio

- **Enlace visible al feed:** añade el bloque Iconos sociales en la cabecera o el pie, pulsa + y elige el icono RSS; en su enlace escribe la dirección de tu feed. También vale un bloque Botones con el texto «Suscríbete por RSS».
- **Detección automática:** WordPress ya incluye en el código HTML de cada página etiquetas `<link rel="alternate" type="application/rss+xml">`. Por eso, en muchos lectores basta con escribir la dirección del sitio (`https://localhost:8443`) para que encuentren el feed.
- **Boletines por correo:** para que los visitantes reciban las novedades por correo existen plugins como MailPoet o Newsletter. En nuestra máquina virtual no funcionarán porque no hay servicio de correo.

### 10.4 Mostrar feeds en tu sitio con el bloque RSS

El bloque RSS muestra las últimas entradas de cualquier feed. Sirve para traer a tu web noticias de otros sitios relacionados con su temática.

Ejercicio: una página *Actualidad* con noticias externas y propias.

1. **Crea la página.** Crea una página llamada *Actualidad* y añade un encabezado «Novedades de WordPress».
2. **Añade un feed externo.** Inserta el bloque RSS (escribe `/rss`), pega `https://es.wordpress.org/feed/` y pulsa Usar URL. Puedes usar cualquier otro feed relacionado con tu sitio: el de INCIBE, el de una revista de tecnología, el de un periódico…
3. **Ajusta cómo se muestra.** En el panel Bloque elige el número de elementos y si se muestran el autor, la fecha y el extracto.

![El bloque RSS en el editor](assets/img/ud3/sindicacion-03-bloque-rss.png)

*Figura: el bloque RSS con el feed de es.wordpress.org y sus ajustes.*

4. **Añade tus propias noticias.** Debajo, añade otro encabezado, «Últimas noticias del centro», y el bloque Últimas entradas. En su panel, en Filtros, elige la categoría *Noticias* y activa la fecha.
5. **Publica y comprueba.** Las noticias externas se descargan desde Internet y las tuyas se actualizan solas cada vez que publicas una entrada en esa categoría.

> Para tus propias entradas no uses el bloque RSS con tu feed: WordPress no puede descargar un feed de `https://localhost:8443`, porque el certificado es autofirmado y el puerto no es el habitual. En un sitio real sí funcionaría, pero el bloque Últimas entradas lo hace mejor sin pasar por el feed.

![Resultado de la página con dos bloques RSS](assets/img/ud3/sindicacion-04-resultado-rss.png)

*Figura: la página con las novedades de es.wordpress.org y, debajo, las noticias propias del centro.*

Si necesitas copiar periódicamente las entradas de otros sitios como contenido propio, hay plugins agregadores (WP RSS Aggregator, Feedzy). Respeta siempre los derechos de autor: enlaza a la fuente original y no copies artículos completos sin permiso.

### 10.5 Más allá del RSS: la API REST

WordPress también ofrece sus contenidos en formato JSON a través de su API REST, pensada para que otras aplicaciones (una app móvil, otra web, un programa) lean y escriban contenido. Puedes verla directamente en el navegador:

| Qué obtienes | Dirección |
| --- | --- |
| Las últimas entradas | `https://localhost:8443/wp-json/wp/v2/posts` |
| Solo 3 entradas y algunos campos | `https://localhost:8443/wp-json/wp/v2/posts?per_page=3&_fields=id,date,title,link` |
| Las páginas | `https://localhost:8443/wp-json/wp/v2/pages` |
| Las categorías | `https://localhost:8443/wp-json/wp/v2/categories` |
| Las entradas de una búsqueda | `https://localhost:8443/wp-json/wp/v2/posts?search=curso` |

En Chrome o Edge, marca Dar formato al texto (en Firefox se muestra ya formateado) para leer el JSON con sangrías:

![La API REST en el navegador](assets/img/ud3/sindicacion-05-api-rest.png)

*Figura: las últimas entradas en JSON, con su identificador, fecha, enlace y título.*

Leer contenido público no requiere autenticación; crearlo o modificarlo sí (por ejemplo, con una contraseña de aplicación generada en el perfil del usuario).

> Desde la terminal de la VM se obtiene lo mismo con `curl`, por ejemplo: `curl -s "https://localhost:8443/feed/" | head -n 30` o `curl -s "https://localhost:8443/wp-json/wp/v2/posts?per_page=3"`.

## 11. Importar y exportar contenidos

Mover contenidos entre sitios es una tarea habitual: migrar un blog, fusionar dos webs, cargar un catálogo desde una hoja de cálculo o entregar los datos a otra aplicación. Cada formato tiene su uso:

| Formato | Qué contiene | Herramienta | Uso típico |
| --- | --- | --- | --- |
| WXR (XML de WordPress) | Entradas, páginas, comentarios, categorías, etiquetas, menús, autores y referencias a los medios | Herramientas > Exportar / Importar | Pasar el contenido de un WordPress a otro |
| CSV | Datos en tabla (entradas, usuarios, productos…) | Plugins como WP All Import / WP All Export | Intercambio con hojas de cálculo |
| JSON | Contenido estructurado | API REST; exportación de patrones | Intercambio con otras aplicaciones |
| SQL | La base de datos completa | phpMyAdmin, `mysqldump` | Copias de seguridad y migraciones completas |
| ZIP | Archivos: temas, plugins, medios | Create Block Theme, comprimir carpetas | Mover diseño y archivos |
| RSS | Últimas entradas de un blog | Importador RSS | Traer contenido de otros blogs |

Todos los ejercicios de este apartado se hacen en tu propio sitio.

### 11.1 Exportar con las herramientas de WordPress

1. **Abre el exportador.** Ve a Herramientas > Exportar.
2. **Elige qué exportar.** Todo el contenido, o solo Entradas, Páginas o Medios. En las entradas puedes filtrar por categoría, autor, fechas y estado.
3. **Descárgalo.** Pulsa Descargar el archivo de exportación. Obtendrás un archivo `.xml` con el nombre del sitio y la fecha.

![Exportar contenidos](assets/img/ud3/importar-01-exportar.png)

*Figura: Herramientas > Exportar con la opción Entradas y sus filtros.*

Abre el archivo con un editor de texto (o arrástralo al navegador): es un XML parecido al feed RSS, pero con mucha más información de cada entrada.

> El archivo WXR no incluye los ajustes del sitio, los plugins, el tema, los widgets ni, en la mayoría de los casos, los ajustes de los plugins. Tampoco incluye las imágenes, solo sus direcciones. Para una migración completa hace falta una copia de la base de datos y de `wp-content`, o un plugin de migración.

### 11.2 Importar un archivo WXR

Ejercicio A: cargar contenido de prueba. El proyecto WordPress publica un archivo WXR con más de 100 entradas, páginas, comentarios e imágenes de ejemplo, pensado para probar temas. Es perfecto para ver cómo se comporta tu diseño con mucho contenido.

1. **Descarga el archivo.** Descarga [themeunittestdata.wordpress.xml](https://raw.githubusercontent.com/WPTT/theme-unit-test/master/themeunittestdata.wordpress.xml) (botón derecho > Guardar enlace como).
2. **Instala el importador.** Ve a Herramientas > Importar y, en WordPress, pulsa Instalar ahora. Cuando termine, pulsa Ejecutar el importador.

![Importadores disponibles](assets/img/ud3/importar-02-importadores.png)

*Figura: el importador de WordPress instalado, con el enlace Ejecutar el importador.*

3. **Sube el archivo.** Pulsa Seleccionar archivo, elige el XML y pulsa Subir archivo e importar.
4. **Asigna los autores.** El importador muestra los autores del archivo. Para cada uno puedes crear un usuario nuevo con ese nombre o atribuir su contenido a un usuario existente (por ejemplo, a ti).
5. **Importa los adjuntos.** Marca Descargar e importar archivos adjuntos: el importador descargará las imágenes desde el sitio original, que en este caso está en Internet.

![Asignar los autores al importar](assets/img/ud3/importar-03-autores.png)

*Figura: la asignación de autores y la casilla para importar los adjuntos.*

6. **Espera a que termine.** Puede tardar bastantes minutos, sobre todo por las imágenes. No cierres la pestaña mientras tanto. Al acabar aparece «Todo hecho. ¡Pásalo bien!». Revisa Entradas, Páginas y Medios: el sitio tiene ahora mucho contenido.

![Importación terminada](assets/img/ud3/importar-04-resultado.png)

*Figura: el final de una importación repetida. Los elementos que ya se habían importado se saltan con el aviso «ya existe».*

> Si la importación se corta a medias (la página se queda en blanco o muestra un error), lo más habitual es que PHP haya agotado su tiempo máximo de ejecución. Comprueba que subiste `max_execution_time` a 120 en el apartado 4.4. Después, repite la importación con el mismo archivo: los elementos que ya se importaron se saltan y solo se añade lo que faltaba. Si sigue cortándose, desmarca Descargar e importar archivos adjuntos: las entradas se importan mucho más rápido, aunque sin imágenes.

> Este contenido es solo para pruebas. Cuando termines, bórralo: en Entradas y en Páginas, filtra por el autor que asignaste, selecciónalas todas con la casilla de la cabecera, elige Mover a la papelera y vacía la papelera.

Ejercicio B: exportar y recuperar una categoría. Así se comprueba que una copia en WXR sirve de verdad:

1. Exporta solo las entradas de la categoría *Noticias* (Herramientas > Exportar > Entradas, Categorías: Noticias).
2. Mueve esas entradas a la papelera y vacíala.
3. Impórtalas con Herramientas > Importar > WordPress y el archivo que exportaste.
4. Comprueba que han vuelto con su categoría, sus etiquetas y su fecha.

> Si importas un archivo exportado desde otro WordPress que solo existe en `localhost`, las imágenes no se descargarán: la dirección `localhost` del otro sitio apunta a tu propia máquina. Las entradas se importan igualmente, pero sin sus imágenes.

En Herramientas > Importar hay importadores para otras plataformas: Blogger, Tumblr, LiveJournal, Movable Type y RSS.

### 11.3 Importar entradas desde un feed RSS

El importador RSS crea entradas a partir de un feed. Sirve para traer a WordPress el contenido de un blog de otra plataforma.

1. **Descarga un feed.** Abre en el navegador el feed de un blog externo, por ejemplo `https://es.wordpress.org/feed/`, y guárdalo con Ctrl + S como `feed.xml`.
2. **Instala el importador.** En Herramientas > Importar, en RSS, pulsa Instalar ahora y después Ejecutar el importador.
3. **Importa.** Sube `feed.xml` y pulsa Subir archivo e importar. Cada elemento del feed se convierte en una entrada.
4. **Revisa y borra.** Mira cómo han quedado las entradas en Entradas y bórralas después: son artículos de otra web y no puedes publicarlos como propios.

### 11.4 Contenidos en CSV

Un CSV es una tabla guardada como texto, con los valores separados por comas, que se puede crear con Excel o LibreOffice Calc. WordPress no trae de serie un importador de CSV para entradas, pero el plugin WP All Import (gratuito) lo resuelve.

Para el ejercicio usaremos este CSV con seis cursos y eventos. Puedes [descargarlo](assets/descargas/cursos.csv) o crearlo tú en una hoja de cálculo (guárdalo como CSV UTF-8 para que las tildes y la ñ se importen bien):

```csv
titulo,contenido,categoria,etiquetas,fecha
"Curso de HTML y CSS","Aprende a maquetar páginas web desde cero con HTML5 y CSS3. Duración: 40 horas.",Cursos,"html,css,web",2026-11-15
"Curso de Linux","Administración básica de sistemas Linux: usuarios, permisos, paquetes y servicios. Duración: 60 horas.",Cursos,"linux,sistemas",2026-11-20
...
```

Ejercicio: importar los cursos como entradas.

1. **Instala el plugin.** Instala y activa WP All Import. Aparece el menú All Import.
2. **Sube el archivo.** Ve a All Import > Nueva importación, pulsa Subir un archivo y elige `cursos.csv`. Cuando termine la subida, en Create or modify… elige Entradas y pulsa Set Up Import.
3. **Asigna las columnas.** Se abre la pantalla Drag & Drop. A la derecha aparece el primer registro del CSV con el nombre de cada columna (puedes pasar al siguiente con las flechas). Arrastra cada nombre de columna al campo correspondiente:
   - En Título y contenido, arrastra `titulo` al título y `contenido` al cuadro del contenido. Se escriben como `{titulo[1]}` y `{contenido[1]}`.
   - En Taxonomías, categorías, etiquetas, marca Categorías y arrastra `categoria`. Marca Etiquetas, elige la opción de varios valores separados por comas y arrastra `etiquetas`.
   - En Otras Entrada opciones, en la fecha de publicación elige una fecha concreta y arrastra `fecha`.

![Asignar columnas en WP All Import](assets/img/ud3/importar-05-csv-campos.png)

*Figura: las columnas del CSV, a la derecha, asignadas al título y al contenido de la entrada.*

4. **Revisa los ajustes de importación.** Pulsa Continue to Import Settings. Deja Create new Entradas for each record y pulsa Detección automática para que elija el Identificador único (sirve para que, si repites la importación, actualice las entradas en lugar de duplicarlas). Pulsa Continuar.
5. **Lanza la importación.** En la pantalla Confirm & Run, pulsa el botón para confirmar y ejecutar. En unos segundos aparece «¡Importación completada!» con el número de registros procesados y creados, y el registro de lo que ha hecho.

![Importación CSV terminada](assets/img/ud3/importar-06-csv-resultado.png)

*Figura: los 6 registros del CSV importados como entradas nuevas.*

6. **Comprueba el resultado.** En Entradas, filtra por la categoría *Cursos*: aparecen los cursos con su categoría, sus etiquetas y su fecha. Las entradas con una fecha futura quedan como Programadas: WordPress las publicará automáticamente ese día.

![Entradas creadas desde el CSV](assets/img/ud3/importar-07-csv-entradas.png)

*Figura: los cursos importados. Los de fecha futura aparecen como programados.*

El mismo autor tiene WP All Export, que hace lo contrario: exporta entradas, páginas o usuarios a CSV o Excel eligiendo qué campos incluir. Para usuarios hay plugins específicos, como *Import and export users and customers*.

### 11.5 Exportar la base de datos completa con phpMyAdmin

El WXR solo lleva el contenido. Para llevarse todo el sitio (ajustes, usuarios, plugins, estilos del editor…) hay que exportar la base de datos completa en SQL:

1. **Entra en phpMyAdmin.** Abre `https://localhost:8443/phpmyadmin` e inicia sesión con el usuario de la base de datos (apartado 9.1).
2. **Selecciona la base de datos.** Pulsa `wordpress` en el panel izquierdo.
3. **Exporta.** Pulsa la pestaña Exportar, deja el método de exportación Rápido y el formato SQL y pulsa Exportar. Se descarga un archivo `wordpress.sql`.

![Exportar la base de datos con phpMyAdmin](assets/img/ud3/importar-08-phpmyadmin.png)

*Figura: la pestaña Exportar de phpMyAdmin con el formato SQL.*

Abre el archivo con un editor de texto: contiene las sentencias `CREATE TABLE` e `INSERT INTO` que vuelven a crear todas las tablas con sus datos. Para restaurarlo, se usa la pestaña Importar de phpMyAdmin con ese mismo archivo. Lo veremos en las copias de seguridad (apartado 12).

> Restaurar un SQL sustituye todo el contenido actual de la base de datos por el de la copia. Pruébalo solo si tienes otra copia reciente.

### 11.6 Exportar en JSON con la API REST

Para entregar los datos a otra aplicación, abre en el navegador la dirección de la API REST (apartado 10.5), por ejemplo `https://localhost:8443/wp-json/wp/v2/posts?per_page=100`, y guarda la página con Ctrl + S como `entradas.json`. Repite con `pages` para las páginas y `categories` para las categorías.

> Con WP-CLI, desde la terminal de la VM, se exporta e importa WXR con `wp export` y `wp import`, y la base de datos con `wp db export` y `wp db import`.

## 12. Copias de seguridad

Una copia de seguridad es el seguro de vida del sitio: permite recuperarse de un error humano, una actualización fallida, un ataque o la pérdida del servidor.

![Copias de seguridad de WordPress](assets/img/ud3/copias-seguridad.svg)

*Figura: una copia completa reúne la base de datos y los archivos; la regla 3-2-1 indica cuántas copias guardar y dónde.*

Preguntas que debe responder tu política de copias:

- **Qué:** la base de datos, la carpeta `wp-content` (temas, plugins y archivos subidos) y `wp-config.php`. Conviene anotar también las versiones de WordPress y de PHP.
- **Cuándo:** con una frecuencia acorde a lo que cambia el sitio (un periódico, cada hora; una web corporativa, a diario o semanalmente) y siempre antes de actualizar.
- **Cuánto tiempo:** la retención, por ejemplo 7 copias diarias y 4 semanales.
- **Dónde:** fuera del propio servidor.
- **Cómo se restaura:** un procedimiento documentado y probado.

Veremos cuatro formas de hacer copias, de la más sencilla a la más técnica:

| Método | Ventajas | Inconvenientes |
| --- | --- | --- |
| Plugin (UpdraftPlus) | Todo desde el panel, programable, restauración guiada, almacenamiento remoto | Consume recursos del sitio; depende del plugin |
| phpMyAdmin | Copia exacta de la base de datos desde el navegador | Solo la base de datos, no los archivos |
| Instantánea de VirtualBox | Copia de todo el servidor en segundos y vuelta atrás inmediata | Todo o nada; ocupa mucho espacio; está en el mismo equipo |
| Script en la terminal | Control total y automatizable sin plugins | Requiere acceso SSH y conocimientos de Linux |

### 12.1 Copias con UpdraftPlus

En el apartado 8.3 instalamos UpdraftPlus e hicimos una copia manual. Para que sea una política de copias de verdad, hay que programarla y llevarla fuera del servidor.

#### Programar las copias

1. **Abre los ajustes.** Ve a Ajustes > Copias de seguridad de UpdraftPlus, pestaña Ajustes.
2. **Elige la frecuencia.** En Programación de copia de seguridad de archivos elige, por ejemplo, Weekly (semanal) y en la de base de datos, Daily (diaria): la base de datos cambia cada vez que se publica algo; los archivos, mucho menos.
3. **Elige cuántas conservar.** En retener esta cantidad de copias indica cuántas se guardan antes de borrar la más antigua (por ejemplo, 4 de archivos y 7 de base de datos).
4. **Elige dónde guardarlas.** En Selecciona tu ubicación de almacenamiento remoto pulsa un servicio (Google Drive, Dropbox, FTP, correo electrónico…) y sigue los pasos para conectarlo. Si no eliges ninguno, las copias se quedan en el propio servidor.
5. **Guarda.** Pulsa Guardar cambios.

![Programación de copias en UpdraftPlus](assets/img/ud3/copias-01-updraft-ajustes.png)

*Figura: copias semanales de archivos y diarias de base de datos, y los almacenamientos remotos disponibles.*

> UpdraftPlus programa las copias con el cron de WordPress, que se ejecuta cuando alguien visita el sitio. En nuestra máquina virtual, si nadie la usa, las copias programadas no se lanzarán hasta la siguiente visita.

#### Restaurar una copia

Ejercicio: simular un desastre y recuperar el sitio.

1. **Haz una copia.** En la pestaña Copia de seguridad / Restaurar pulsa Hacer ahora una copia de seguridad y espera a que termine.
2. **Provoca el desastre.** Borra una página y vacía la papelera (o desactiva un plugin, o cambia el título del sitio). Comprueba que la página ya no existe.
3. **Inicia la restauración.** En Copias de seguridad existentes, pulsa Restaurar en la copia que acabas de hacer.
4. **Elige qué restaurar.** Marca los componentes que quieres recuperar: Base de datos, Plugins, Temas, Subidas u Otros. Para recuperar una página basta con la base de datos. Pulsa Siguiente.

![Elegir los componentes a restaurar](assets/img/ud3/copias-02-updraft-restaurar.png)

*Figura: el primer paso de la restauración, con la base de datos seleccionada.*

5. **Confirma.** UpdraftPlus prepara los archivos de la copia y muestra un resumen. Pulsa Restaurar.
6. **Espera sin cerrar la página.** Verás el progreso y un registro de lo que hace. Al acabar aparece una marca verde, el mensaje «Restore successful!» y el botón Volver a la configuración de UpdraftPlus.
7. **Comprueba el resultado.** La página borrada ha vuelto.

![Restauración terminada](assets/img/ud3/copias-03-updraft-restaurado.png)

*Figura: la restauración terminada correctamente.*

> No cierres la pestaña ni pierdas la conexión durante la restauración: el sitio puede quedarse a medias y mostrando «Temporalmente no disponible por mantenimiento programado». Si ocurre, borra el archivo `.maintenance` de la carpeta de WordPress (`sudo rm /var/www/wordpress/.maintenance`) y repite la restauración. Nos pasó al preparar estos apuntes.

### 12.2 Copia de la base de datos con phpMyAdmin

En el apartado 11.5 exportamos la base de datos completa en SQL desde la pestaña Exportar de phpMyAdmin. Ese archivo es una copia de seguridad de la base de datos. Para restaurarla:

1. **Haz antes otra copia.** Restaurar sustituye todo el contenido actual por el de la copia.
2. **Abre la pestaña Importar.** En phpMyAdmin, selecciona la base de datos `wordpress` y pulsa Importar.
3. **Sube la copia.** Pulsa Seleccionar archivo, elige el `.sql` (también admite `.sql.zip` o `.sql.gz`) y pulsa Importar al final de la página.
4. **Comprueba el sitio.** Al terminar, phpMyAdmin indica cuántas consultas se han ejecutado. Abre la web y el panel para comprobar que todo funciona.

![La pestaña Importar de phpMyAdmin](assets/img/ud3/copias-04-phpmyadmin-importar.png)

*Figura: la pestaña Importar, con el límite de tamaño del archivo (100 MB, según `upload_max_filesize`).*

Esta copia solo incluye la base de datos: el contenido, los usuarios y los ajustes. Las imágenes, los temas y los plugins están en `wp-content` y hay que copiarlos aparte (con UpdraftPlus o con el script del apartado 12.4).

### 12.3 Instantáneas de VirtualBox

VirtualBox permite tomar una instantánea (*snapshot*) de la máquina virtual: guarda el estado completo del disco en ese momento (sistema, configuración y WordPress).

1. **Toma la instantánea.** Con la VM apagada, selecciónala en VirtualBox, abre su menú (los tres puntos o Máquina) > Instantáneas y pulsa Tomar. Dale un nombre descriptivo, como *Antes de actualizar plugins*.
2. **Vuelve atrás si algo sale mal.** Selecciona la instantánea y pulsa Restaurar. La VM vuelve exactamente al estado de ese momento.
3. **Borra las que ya no necesites.** Cada instantánea ocupa espacio en el disco del ordenador.

Para tener una copia de la VM completa fuera de VirtualBox, usa Archivo > Exportar servicio virtualizado: genera un archivo `.ova` que se puede guardar en un disco externo.

Es ideal justo antes de una actualización importante, pero no sustituye a las copias de WordPress: es una copia "de todo o nada", ocupa mucho y se guarda en el mismo equipo que la VM. Si se estropea el disco del ordenador, se pierden ambas.

### 12.4 Automatizar las copias con un script

Si tienes acceso a la terminal del servidor, puedes automatizar las copias sin plugins con un script y el programador de tareas `cron`. Es lo que se hace en los servidores profesionales.

Crea el script:

```bash
sudo nano /usr/local/bin/backup-wordpress.sh
```

```bash
#!/bin/bash
# Copia de seguridad diaria de WordPress: base de datos + archivos.
set -euo pipefail

SITIO=/var/www/wordpress
DESTINO=/var/backups/wordpress
FECHA=$(date +%F_%H%M)
DIAS_RETENCION=7

mkdir -p "$DESTINO"

# 1. Base de datos
sudo -u www-data /usr/local/bin/wp --path="$SITIO" db export - | gzip > "$DESTINO/bd_$FECHA.sql.gz"

# 2. Archivos
tar -czf "$DESTINO/archivos_$FECHA.tar.gz" -C /var/www wordpress

# 3. Borrar las copias con más días de los indicados
find "$DESTINO" -type f -name '*.gz' -mtime +"$DIAS_RETENCION" -delete

echo "$(date '+%F %T') Copia completada: $FECHA" >> /var/log/backup-wordpress.log
```

Dale permisos, pruébalo y prográmalo en el `cron` de `root` para que se ejecute cada día a las 3:30:

```bash
sudo chmod 750 /usr/local/bin/backup-wordpress.sh
sudo /usr/local/bin/backup-wordpress.sh
sudo ls -lh /var/backups/wordpress
sudo crontab -e
```

```cron
30 3 * * * /usr/local/bin/backup-wordpress.sh
```

Para cumplir la regla de la copia fuera del servidor, descárgalas a tu equipo desde PowerShell en Windows:

```powershell
scp -P 2222 "usuario@localhost:/var/backups/wordpress/*.gz" .
```

Para restaurarlas desde la terminal:

```bash
wp maintenance-mode activate
sudo rm -rf /var/www/wordpress
sudo tar -xzf /var/backups/wordpress/archivos_2026-11-06_0330.tar.gz -C /var/www
sudo chown -R www-data:www-data /var/www/wordpress
gunzip -c /var/backups/wordpress/bd_2026-11-06_0330.sql.gz | sudo -u www-data /usr/local/bin/wp --path=/var/www/wordpress db import -
wp maintenance-mode deactivate
```

## 13. Actualizaciones

Mantener WordPress actualizado es la medida de seguridad más importante: la mayoría de los sitios comprometidos lo son por plugins o temas desactualizados con vulnerabilidades conocidas. Hay que actualizar cuatro elementos:

| Elemento | Cómo se actualiza por defecto |
| --- | --- |
| Núcleo de WordPress | Automáticamente en las instalaciones recientes, tanto las versiones menores (de mantenimiento y seguridad, como 7.1.4 → 7.1.5) como las mayores (con funciones nuevas, como 7.0 → 7.1). Se puede limitar a las menores. |
| Plugins y temas | Manualmente; se puede activar la actualización automática de cada uno |
| Traducciones | Automáticamente |
| Servidor (Ubuntu, Apache, PHP, MySQL) | Ubuntu instala solo las actualizaciones de seguridad (`unattended-upgrades`); el resto, con `sudo apt update && sudo apt upgrade` |

### 13.1 Procedimiento seguro

![Procedimiento de actualización](assets/img/ud3/ciclo-actualizacion.svg)

*Figura: pasos de una actualización segura.*

1. **Revisa** las notas de la versión y la compatibilidad de los plugins y del tema con la nueva versión.
2. **Haz una copia de seguridad** (con UpdraftPlus) y, en nuestro laboratorio, una instantánea de la VM.
3. **Actualiza** en orden: núcleo, plugins, temas y traducciones.
4. **Verifica:** navega por el sitio, prueba los formularios y revisa Herramientas > Salud del sitio.

En un sitio importante, antes de actualizar el sitio real se prueba la actualización en una copia del sitio (un entorno de pruebas o *staging*).

### 13.2 Actualizar desde el panel

Cuando hay algo pendiente, aparece un número junto a Escritorio > Actualizaciones, en la barra superior y junto a Plugins.

#### La pantalla de actualizaciones

En Escritorio > Actualizaciones aparece todo lo pendiente, agrupado: WordPress, plugins, temas y traducciones.

![Escritorio > Actualizaciones](assets/img/ud3/actualizaciones-01-escritorio.png)

*Figura: la versión actual de WordPress, la configuración de sus actualizaciones automáticas y un plugin pendiente de actualizar.*

- **WordPress:** muestra la versión actual y, si hay una nueva, el botón Actualizar a la versión…. También indica cómo se actualiza solo; con el enlace de debajo puedes cambiar entre actualizar automáticamente todas las versiones o solo las de mantenimiento y seguridad.
- **Plugins y temas:** marca los que quieras y pulsa Actualizar plugins o Actualizar temas.
- **Traducciones:** pulsa Actualizar traducciones.

#### Actualizar un plugin desde la lista

En Plugins > Plugins instalados, los plugins con una versión nueva muestran un aviso amarillo. Revisa los detalles de la versión (qué cambia) y pulsa actualízalo ahora.

![Plugin con una actualización pendiente](assets/img/ud3/actualizaciones-02-plugin-pendiente.png)

*Figura: el aviso de una nueva versión de Editor clásico.*

En unos segundos el aviso cambia a «¡Actualizado!» y la versión nueva aparece debajo de la descripción.

![Plugin actualizado](assets/img/ud3/actualizaciones-03-plugin-actualizado.png)

*Figura: el plugin ya está en la versión 1.7.0.*

#### Actualizaciones automáticas

En la columna Actualizaciones automáticas de Plugins (y en los detalles de cada tema en Apariencia > Temas) puedes pulsar Activar las actualizaciones automáticas. Es recomendable en plugins de confianza y bien mantenidos, y en sitios que no se revisan a menudo. En sitios críticos se prefiere actualizar a mano, con el procedimiento seguro, para poder comprobar cada cambio.

#### Si una actualización rompe el sitio

- **Volver a la versión anterior de un plugin:** el plugin WP Rollback añade el enlace Rollback en la lista de plugins para instalar cualquier versión anterior. También puedes descargar la versión anterior desde la pestaña Avanzado de la página del plugin en wordpress.org y subirla en ZIP (Plugins > Añadir plugin > Subir plugin > Reemplazar actual con la subida).
- **Si el panel no carga:** WordPress suele enviar un correo con un enlace al modo de recuperación, que permite entrar con los plugins problemáticos desactivados. En nuestra VM no hay correo, así que hay que desactivar el plugin desde la terminal (`wp plugin deactivate nombre`) o renombrando su carpeta en `wp-content/plugins`.
- **Si se queda en mantenimiento:** si WordPress se queda en «Temporalmente no disponible por mantenimiento programado», una actualización se interrumpió. Borra el archivo `.maintenance` de la carpeta de WordPress y repite la actualización.
- **Último recurso:** restaura la copia de seguridad o la instantánea que hiciste antes de actualizar.

### 13.3 Desde la terminal y en `wp-config.php`

Con WP-CLI:

```bash
wp core check-update
wp plugin list --update=available
wp core update && wp core update-db
wp plugin update --all
wp theme update --all
wp language core update
wp plugin install classic-editor --version=1.6.5 --force   # volver a una versión anterior
```

Algunas opciones de `wp-config.php` (se añaden antes de la línea `/* ¡Eso es todo, deja de editar! */`):

```php
// Actualizaciones automáticas del núcleo: true (todas) | 'minor' (solo menores) | false (ninguna)
define( 'WP_AUTO_UPDATE_CORE', 'minor' );

// Impedir editar archivos de plugins y temas desde el panel (seguridad)
define( 'DISALLOW_FILE_EDIT', true );
```

El sistema del servidor se actualiza con:

```bash
sudo apt update && sudo apt upgrade
```

## 14. Informes de acceso y estadísticas

Conocer quién visita el sitio, qué páginas se leen, de dónde llegan los visitantes y qué errores se producen permite mejorar el contenido, detectar problemas y descubrir ataques. Hay tres fuentes de información, además del informe técnico de Salud del sitio:

```mermaid
flowchart TD
    A[Informes] --> B["Registros del servidor<br/>(logs de Apache)"]
    A --> C["Estadísticas de visitas<br/>(plugins o servicios)"]
    A --> D["Registro de actividad<br/>(qué hacen los usuarios en el panel)"]
    B --> B1["Todas las peticiones, IP, errores 404,<br/>bots y ataques"]
    C --> C1["Páginas vistas, visitantes,<br/>referencias, dispositivos"]
    D --> D1["Inicios de sesión, cambios,<br/>plugins activados"]
```

### 14.1 Salud del sitio

Herramientas > Salud del sitio analiza la configuración del sitio y del servidor y da una valoración (Bueno, Necesita mejoras…).

- **Estado:** lista los problemas críticos y las mejoras recomendadas, cada una con su categoría (Seguridad, Rendimiento, Privacidad). Pulsa en cada una para ver la explicación y cómo solucionarla. En la captura, WordPress recomienda borrar los plugins y temas inactivos, usar HTTPS y activar una caché.
- **Información:** reúne todos los datos técnicos del sitio y del servidor (versiones de WordPress, PHP y MySQL, límites de PHP, rutas, plugins activos…). El botón Copiar la información del sitio al portapapeles sirve para pedir ayuda en un foro de soporte.

![Salud del sitio](assets/img/ud3/informes-01-salud.png)

*Figura: el estado de salud del sitio con cinco mejoras recomendadas.*

### 14.2 Estadísticas de visitas con un plugin

Un plugin de estadísticas cuenta las visitas que recibe el sitio y las muestra en el panel:

| Plugin | Cómo funciona | Privacidad |
| --- | --- | --- |
| Koko Analytics, Independent Analytics | Guardan las estadísticas en tu propia base de datos, sin cookies | Muy respetuosos: los datos no salen de tu servidor |
| WP Statistics | Estadísticas en tu base de datos, con opciones de anonimización de IP | Configurable |
| Site Kit by Google | Conecta Google Analytics y Search Console | Envía datos a Google y usa cookies: requiere consentimiento. Necesita un sitio publicado en Internet, así que no funciona en nuestra VM |

Ejercicio: estadísticas con Koko Analytics.

1. **Instálalo.** Instala y activa Koko Analytics. No necesita configuración: empieza a contar las visitas en cuanto se activa.
2. **Genera visitas.** Las visitas de los administradores no se cuentan por defecto. Abre el sitio en una ventana privada del navegador (o en otro navegador, o en el móvil con las herramientas de desarrollo) y navega por varias páginas.
3. **Consulta las estadísticas.** Ve a Escritorio > Analíticas. Verás los visitantes, las páginas vistas, las visitas en tiempo real y un gráfico por días. Cambia el periodo con el selector de fechas.

![Estadísticas de Koko Analytics](assets/img/ud3/informes-02-koko.png)

*Figura: los visitantes y las páginas vistas del periodo seleccionado.*

4. **Analiza el contenido.** Más abajo aparecen las páginas más vistas y los referentes, es decir, de qué sitios llegan los visitantes (buscadores, redes sociales, otras webs).

![Páginas más vistas y referentes](assets/img/ud3/informes-03-koko-paginas.png)

*Figura: las páginas más vistas y los sitios de los que llegaron las visitas.*

> Protección de datos: según el RGPD y la normativa española, si las estadísticas usan cookies que no son técnicas (como Google Analytics), hay que pedir el consentimiento antes de instalarlas (con plugins como Complianz o CookieYes) e informar de ello en la política de cookies. Koko Analytics no usa cookies por defecto.

### 14.3 Registro de actividad del panel

Un registro de actividad guarda quién inició sesión, quién falló al iniciarla, quién publicó o borró contenido y qué plugins se activaron o actualizaron. Es muy útil cuando varias personas administran el sitio y para investigar un incidente.

1. **Instálalo.** Instala y activa Simple History (o WP Activity Log). Aparece el menú Simple History.
2. **Genera actividad.** Activa y desactiva un plugin, edita una entrada y cierra sesión. Intenta iniciar sesión con una contraseña incorrecta en una ventana privada.
3. **Consulta el registro.** En Simple History > Registro de eventos aparece cada acción con quién la hizo, cuándo y desde dónde. Puedes buscar y filtrar por fechas, usuarios o tipo de evento.

![Registro de eventos de Simple History](assets/img/ud3/informes-04-simple-history.png)

*Figura: el registro de eventos, con la activación y desactivación de un plugin y un cambio en la salud del sitio.*

### 14.4 Registros de Apache

Los plugins solo ven lo que pasa dentro de WordPress. El servidor web, en cambio, registra todas las peticiones, incluidas las de los bots y los ataques. Cada petición queda en `/var/log/apache2/wordpress_access.log` con el formato *combined*:

```text
88.12.34.56 - - [06/Nov/2026:10:15:32 +0100] "GET /cursos/ HTTP/1.1" 200 15432 "https://www.google.com/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) ..."
```

| Campo | Ejemplo | Significado |
| --- | --- | --- |
| IP | `88.12.34.56` | Quién hace la petición |
| Fecha | `[06/Nov/2026:10:15:32 +0100]` | Cuándo |
| Petición | `"GET /cursos/ HTTP/1.1"` | Método, recurso y protocolo |
| Estado | `200` | Código de respuesta HTTP (200 correcto, 404 no encontrado, 500 error) |
| Tamaño | `15432` | Bytes enviados |
| Referente | `"https://www.google.com/"` | De dónde viene el visitante |
| Agente | `"Mozilla/5.0 ..."` | Navegador o bot |

Para leerlos hace falta la terminal de la VM. Algunas consultas útiles:

```bash
LOG=/var/log/apache2/wordpress_access.log
sudo tail -f $LOG                                                    # peticiones en tiempo real
sudo awk '{print $1}' $LOG | sort | uniq -c | sort -nr | head        # las 10 IP con más peticiones
sudo awk '{print $7}' $LOG | sort | uniq -c | sort -nr | head        # las 10 páginas más pedidas
sudo awk '$9 == 404 {print $7}' $LOG | sort | uniq -c | sort -nr | head   # páginas que no existen
sudo grep -c "POST /wp-login.php" $LOG                               # intentos de inicio de sesión
```

> Ojo con la red NAT: en nuestro laboratorio todas las visitas que llegan desde Windows aparecen con la IP `10.0.2.2` (la puerta de enlace NAT de VirtualBox), y las peticiones que WordPress se hace a sí mismo, con `127.0.0.1`. En un servidor publicado en Internet verías la IP real de cada visitante.

Muchas peticiones `POST /wp-login.php` o `POST /xmlrpc.php` desde la misma IP suelen ser un ataque de fuerza bruta.

#### Informe visual con GoAccess

GoAccess analiza los registros de Apache y genera una página web con gráficos: visitantes únicos por día, páginas más vistas, errores 404, sistemas operativos, navegadores, códigos de estado, etc.

```bash
sudo apt install -y goaccess
sudo goaccess /var/log/apache2/wordpress_access.log --log-format=COMBINED -o ~/informe-accesos.html
sudo chown $USER: ~/informe-accesos.html
```

Descarga el informe a Windows con `scp -P 2222 usuario@localhost:~/informe-accesos.html .` y ábrelo con el navegador.

No dejes el informe en una carpeta pública de la web: contiene direcciones IP, que son datos personales.

### **Práctica 4:** mantenimiento del sitio

**Enunciado**

Realiza las tareas de mantenimiento de tu sitio WordPress como lo haría la persona responsable de su administración.

**Debes realizar:**

1. **Sindicación.**
   - Comprueba en el navegador los feeds general, de una categoría y de comentarios de tu sitio, cambia en Ajustes > Lectura el número de elementos y el extracto, y valida el feed general en el validador del W3C.
   - Suscríbete a tu feed desde una extensión lectora de RSS del navegador (o desde Thunderbird) y comprueba que aparece una entrada nueva al publicarla.
   - Añade un icono RSS visible en la cabecera o el pie que enlace a tu feed.
   - Crea una página *Actualidad* con un bloque RSS de un feed externo relacionado con la temática del sitio y un bloque Últimas entradas con las de una de tus categorías.
2. **Importación y exportación.**
   - Exporta las entradas de una categoría en WXR, muévelas a la papelera, vacíala y recupéralas importando el archivo.
   - Importa el contenido de prueba oficial de WordPress (*Theme Unit Test*), revisa cómo se ve tu diseño con él y bórralo después.
   - Importa al menos seis entradas desde un archivo CSV con WP All Import, con su categoría, sus etiquetas y su fecha.
   - Exporta la base de datos completa en SQL con phpMyAdmin.
   - Guarda en JSON, desde la API REST, el listado de las últimas entradas.
3. **Copias de seguridad.**
   - Configura UpdraftPlus con copias programadas (archivos semanales y base de datos diaria) y un almacenamiento remoto, y descarga una copia a tu equipo.
   - Exporta la base de datos con phpMyAdmin y toma una instantánea de la VM en VirtualBox.
   - Simula un desastre (borra una página y vacía la papelera, y desactiva un plugin) y restaura el sitio con UpdraftPlus. Documenta el tiempo empleado.
   - Opcional: crea y programa el script de copia del apartado 12.4.
4. **Actualizaciones.** Haz una copia antes de actualizar. Desde Escritorio > Actualizaciones, actualiza todo lo pendiente; si todo está al día, instala la versión anterior de un plugin (subiendo su ZIP desde wordpress.org) y actualízalo desde la lista de plugins. Activa las actualizaciones automáticas de al menos un plugin, decide y justifica cómo se actualizará el núcleo y actualiza también los paquetes del sistema (`sudo apt update && sudo apt upgrade`).
5. **Informes y seguridad.**
   - Revisa Herramientas > Salud del sitio y resuelve al menos dos de las mejoras recomendadas.
   - Instala Koko Analytics, genera visitas desde una ventana privada y analiza las páginas más vistas y los referentes.
   - Instala Simple History y muestra el registro de actividad tras trabajar en el panel con varios usuarios.
   - Instala Limit Login Attempts Reloaded, provoca un bloqueo con intentos fallidos y desbloquéalo.
   - Obtén con la terminal las 10 páginas más visitadas y los errores 404, y genera un informe HTML con GoAccess.

**Entrega:** documento con capturas y comandos, los archivos de exportación (XML, CSV, SQL y JSON) y un apartado de conclusiones con la política de mantenimiento que propondrías para el sitio: frecuencia de copias, retención, ubicación, frecuencia de actualizaciones e informes que revisarías cada mes.

## 15. Seguridad básica

Resumen de las medidas vistas a lo largo de la unidad, más algunas adicionales:

| Ámbito | Medida |
| --- | --- |
| Servidor (VM) | Reenvío de puertos limitado a `127.0.0.1`; solo los puertos necesarios; puerto 3306 sin reenviar; cortafuegos `ufw`; sistema actualizado; instantáneas antes de cambios importantes |
| Conexión | HTTPS con redirección automática (en producción, certificado de una autoridad como Let's Encrypt con renovación automática) |
| WordPress | Núcleo, plugins y temas actualizados; eliminar plugins y temas que no se usen; `DISALLOW_FILE_EDIT` |
| Archivos | Propietario `www-data`; directorios `755`, archivos `644`; `wp-config.php` con `640` |
| Base de datos | Usuario exclusivo con permisos solo sobre su base de datos; contraseña robusta |
| Usuarios | Mínimo privilegio; sin usuario `admin`; contraseñas robustas; doble factor para administradores |
| Acceso | Limitar los intentos de inicio de sesión; desactivar XML-RPC si no se usa; plugin de seguridad (Wordfence) |
| Recuperación | Copias automáticas, fuera del servidor y probadas |
| Supervisión | Revisar Salud del sitio, el registro de actividad y los registros de Apache |

### 15.1 Lo que puedes hacer desde el panel

Repasa tu sitio con esta lista. Todo se hace sin terminal:

1. **Salud del sitio.** En Herramientas > Salud del sitio, resuelve las mejoras de la categoría Seguridad.
2. **Plugins y temas.** Borra los plugins desactivados que no uses y los temas inactivos (deja el activo, su tema padre y uno por defecto de reserva). Activa las actualizaciones automáticas de los plugins de confianza.
3. **Usuarios.** En Usuarios, revisa quién es administrador y degrada o borra las cuentas que no lo necesiten. Ningún usuario debe llamarse `admin`.
4. **Doble factor.** Actívalo para los administradores con Wordfence o WP 2FA (apartado 8.3).
5. **Intentos de inicio de sesión.** Limítalos con un plugin, como en el ejemplo siguiente.
6. **Copias.** Comprueba que UpdraftPlus hace copias programadas y que las guarda fuera del servidor.
7. **Registro de actividad.** Revisa de vez en cuando Simple History en busca de inicios de sesión fallidos o cambios que no reconozcas.

### 15.2 Ejemplo: limitar los intentos de inicio de sesión

Un ataque de fuerza bruta prueba miles de contraseñas en el formulario de acceso. Limitar los intentos lo frena: tras varios fallos seguidos, la IP queda bloqueada durante un tiempo.

1. **Instala el plugin.** Instala y activa Limit Login Attempts Reloaded. Cierra el asistente de bienvenida (no hace falta crear una cuenta).
2. **Revisa los ajustes.** En Limit Login Attempts > Ajustes, por defecto permite 4 intentos y bloquea la IP 20 minutos; tras varios bloqueos, la bloquea 24 horas.
3. **Pruébalo.** En una ventana privada, intenta iniciar sesión con un usuario inexistente (por ejemplo, `admin`) y contraseñas incorrectas. Al cuarto intento aparece «Demasiados intentos fallidos».

![Bloqueo por demasiados intentos fallidos](assets/img/ud3/seguridad-01-bloqueo.png)

*Figura: el formulario de acceso bloqueado tras varios intentos fallidos.*

4. **Consulta los intentos.** En Limit Login Attempts > Escritorio aparece el número de intentos fallidos de las últimas 24 horas.

![Escritorio de Limit Login Attempts Reloaded](assets/img/ud3/seguridad-02-llar.png)

*Figura: cuatro intentos de acceso fallidos registrados.*

5. **Desbloquea la IP.** En la pestaña Registros aparecen los bloqueos activos. Pulsa Reiniciar bloqueos para desbloquear.

![Registros de bloqueos](assets/img/ud3/seguridad-03-llar-registros.png)

*Figura: un bloqueo activo y el botón Reiniciar bloqueos. En la lista segura se pueden añadir IP que nunca se bloquearán.*

> En nuestro laboratorio todas las conexiones desde Windows llegan con la misma IP (`10.0.2.2`, la puerta de enlace de la red NAT). Por eso, al bloquear la IP del atacante, también te bloqueas a ti: entra en el panel desde una sesión ya iniciada para pulsar Reiniciar bloqueos, o espera los 20 minutos. En un servidor real cada visitante tiene su propia IP.

### 15.3 Medidas que requieren la terminal

Algunas medidas se configuran en el servidor. Por ejemplo, para desactivar XML-RPC (una vía antigua de acceso remoto muy usada en ataques de fuerza bruta) si no lo necesitas, puedes bloquearlo en Apache, dentro del `<VirtualHost>`:

```apache
<Files xmlrpc.php>
    Require all denied
</Files>
```

Desde el panel se consigue algo parecido con plugins como *Disable XML-RPC-API*, o con la opción correspondiente de Wordfence.

## 16. Proyecto práctico final

### Enunciado

Implanta, configura y diseña en WordPress la página web completa de una organización ficticia, instalada en una máquina virtual con Ubuntu Server 24.04 y accesible por HTTPS desde el equipo anfitrión con Windows. El proyecto integra todo lo trabajado en la unidad: instalación del servidor, diseño con plantillas, plugins, usuarios y roles, sindicación, importación y exportación, copias de seguridad, actualizaciones e informes de acceso. Partirás de una instalación limpia, distinta de la de las prácticas, o de la de las prácticas si la reinicias por completo.

### Temas a elegir

Cada alumno tendrá asignado uno de estos tipos de organización:

1. Academia de idiomas.
2. Restaurante con reservas.
3. Club deportivo.
4. ONG o asociación de voluntariado.
5. Tienda de informática local.
6. Departamento de Informática de un instituto.
7. Agencia de viajes.
8. Estudio de diseño o fotografía (portafolio).
9. Clínica veterinaria.
10. Librería con agenda cultural.
11. Empresa de servicios informáticos.
12. Revista digital de tecnología.

### Trabajo que debes realizar

#### Parte obligatoria

1. **Instalación del servidor.** VM de VirtualBox con Ubuntu Server 24.04, red NAT con reenvío de puertos limitado a `127.0.0.1`, pila LAMP, base de datos con usuario exclusivo, WordPress en español, WP-CLI, HTTPS con certificado autofirmado y redirección desde HTTP. Sin avisos críticos en *Salud del sitio*.
2. **Configuración.** Ajustes generales, de lectura, comentarios, medios y enlaces permanentes adecuados a la organización. Páginas legales: aviso legal, política de privacidad y política de cookies.
3. **Contenido.** Al menos seis páginas con estructura jerárquica (con alguna página hija) y diez entradas en al menos tres categorías, con imágenes optimizadas, texto alternativo y fuentes citadas. Contenido propio, con licencia libre o con permiso de uso.
4. **Diseño y plantillas.** Tema hijo de un tema de bloques con paleta de colores y tipografía propias en `theme.json`. Cabecera y pie personalizados, al menos dos plantillas creadas o modificadas (por ejemplo, una para una categoría y otra personalizada para la portada), un patrón sincronizado y una navegación con submenús. El sitio debe verse correctamente en el móvil.
5. **Plugins.** Al menos cinco plugins configurados que respondan a necesidades reales de la organización: formulario, SEO, seguridad, copias de seguridad y uno o más específicos del tema (reservas, eventos, galería, tienda, multilingüe…). Justifica cada uno con los criterios de selección del apartado 8.2.
6. **Plugin propio.** Un plugin sencillo desarrollado por ti que aporte una función útil al sitio (por ejemplo, un shortcode con información de la organización, un aviso configurable o un bloque de horario), con cabecera correcta, prefijos, comprobación de `ABSPATH` y escapado de la salida.
7. **Usuarios y roles.** Al menos cuatro usuarios con roles distintos, uno de ellos con un rol personalizado creado por ti. Demuestra el flujo editorial: un colaborador envía una entrada a revisión y un editor la publica.
8. **Sindicación.** Enlace visible al feed RSS del sitio, feed de al menos una categoría comprobado en un lector, y un feed externo relacionado con la temática mostrado en alguna página.
9. **Importación y exportación.** Importa parte del contenido desde un CSV, exporta el contenido en WXR y comprueba que el archivo se puede volver a importar (por ejemplo, borrando una categoría de entradas y recuperándola desde el WXR). Exporta también la base de datos en SQL y el tema hijo en `.zip`.
10. **Copias de seguridad.** Copias automáticas de la base de datos y de los archivos (script con `cron` o plugin), con al menos una copia fuera del servidor, y una restauración comprobada.
11. **Actualizaciones.** Procedimiento de actualización seguro aplicado y documentado (copia previa, actualización y verificación), y actualizaciones automáticas configuradas de forma justificada.
12. **Informes de acceso.** Un plugin de estadísticas, un registro de actividad y un informe de los registros de Apache (comandos o GoAccess) con su interpretación: páginas más visitadas, origen de las visitas, errores 404 e intentos de acceso sospechosos.

#### Apartados opcionales

Estos apartados no son obligatorios, pero permiten mejorar la calificación del proyecto:

1. **Opcional A: tienda en línea.** Instala y configura WooCommerce con al menos cinco productos (importados desde CSV), categorías, gastos de envío, impuestos y un método de pago en modo de pruebas. Realiza un pedido completo con una cuenta de cliente.
2. **Opcional B: copias en la nube.** Envía automáticamente las copias de seguridad a un almacenamiento en la nube (Google Drive, Dropbox u otro) con UpdraftPlus o con la herramienta `rclone` desde el script de copia, con una política de retención que borre las copias antiguas. Demuestra una restauración desde la nube. No muestres tokens ni credenciales en el manual.
3. **Opcional C: sitio multilingüe.** Traduce las páginas principales y el menú a un segundo idioma con Polylang o TranslatePress, con selector de idioma.

### Entrega

La entrega principal será un manual completo en PDF que documente la implantación del sitio paso a paso. Debe estar redactado de forma que otra persona, siguiéndolo, pudiera montar un sitio igual desde cero.

El manual tendrá esta estructura:

1. **Portada:** título del proyecto, organización, nombre del alumno, módulo y fecha.
2. **Índice** con los números de página.
3. **Introducción:** la organización, los objetivos del sitio y su estructura (mapa de páginas y menús).
4. **Un capítulo por cada apartado obligatorio** (instalación, configuración, contenido, diseño, plugins, plugin propio, usuarios, sindicación, importación y exportación, copias, actualizaciones e informes). En cada uno:
   - Explica qué se ha hecho y por qué (justifica las decisiones, como la elección de cada plugin con los criterios del apartado 8.2).
   - Describe los pasos seguidos, con capturas de pantalla numeradas y con pie de figura.
   - Incluye los comandos y fragmentos de código como texto, no como imagen, para que se puedan copiar.
   - Muestra la evidencia del resultado (la web pública, el panel, la terminal…).
5. **Capítulo de problemas y soluciones:** errores encontrados durante el proyecto y cómo se resolvieron.
6. **Conclusiones:** la política de mantenimiento que propones para el sitio (frecuencia de copias, retención, ubicación, actualizaciones e informes que revisarías cada mes) y una valoración personal.
7. **Anexos:** tabla de usuarios con su rol (sin contraseñas), tabla de plugins con su versión y función, código completo del plugin propio y fuentes consultadas.
8. **Apartados opcionales,** si se realizan, en capítulos propios.

Formato:

- Un único archivo PDF con el nombre `Apellidos_Nombre_UD3_Proyecto.pdf`.
- Títulos numerados, texto justificado, capturas legibles (recorta lo que no aporte información) y páginas numeradas.
- Se valorará la redacción, la ortografía y la claridad tanto como el contenido técnico.

Entrega además, junto al PDF, el `.zip` del tema hijo, el `.zip` del plugin propio, el archivo de exportación WXR, el CSV de importación y la exportación SQL de la base de datos.

No incluyas contraseñas, claves privadas ni datos personales reales en el manual: tapa o difumina en las capturas cualquier dato sensible (contraseñas, claves, códigos QR del doble factor, direcciones IP de tu casa, correos personales).

### Rúbrica orientativa

| Apartado | Qué se valora |
|---|---|
| Instalación del servidor | VM y red NAT correctas; LAMP configurado; HTTPS operativo. |
| Configuración y contenido | Ajustes adecuados, páginas legales, contenido coherente, bien estructurado y con fuentes. |
| Diseño y plantillas | Tema hijo correcto, plantillas y partes personalizadas, patrón, coherencia visual y adaptación al móvil. |
| Plugins | Selección justificada, configuración correcta y funcionamiento. |
| Plugin propio | Estructura correcta, buenas prácticas de seguridad, utilidad y claridad del código. |
| Usuarios y roles | Roles adecuados, rol personalizado y flujo editorial demostrado. |
| Sindicación e intercambio de contenidos | Feeds ofrecidos y consumidos; importación CSV, exportación e importación WXR y exportación SQL verificadas. |
| Mantenimiento | Copias automáticas fuera del servidor y restauración probada; actualización segura. |
| Informes | Estadísticas, registro de actividad e informe de registros, con interpretación. |
| Manual en PDF | Estructura completa, pasos reproducibles, capturas legibles con pie de figura, código como texto, redacción y ortografía cuidadas y protección de datos sensibles. |
| Opcionales | Tienda, copias en la nube o sitio multilingüe, con evidencia y explicación. |

### Criterios de finalización

La parte obligatoria estará completa cuando el sitio sea accesible por HTTPS desde el navegador del host; tenga el contenido, las páginas legales, el tema hijo, las plantillas y el patrón indicados; funcionen los cinco plugins y el plugin propio; existan los usuarios con sus roles, incluido el rol personalizado; se ofrezcan y consuman feeds; se haya importado contenido desde CSV y exportado y reimportado en WXR; existan copias automáticas con una restauración comprobada; se haya documentado una actualización segura; y se presenten los informes de acceso y de actividad. El manual en PDF debe documentar con evidencias todo ello siguiendo la estructura indicada. También se entregarán el `.zip` del tema hijo, el `.zip` del plugin propio, el archivo WXR, el CSV y la exportación SQL. Los apartados opcionales A, B y C se valoran de forma adicional.

## 17. Fuentes y documentación

- [Documentación oficial de WordPress (usuarios)](https://wordpress.org/documentation/)
- [Learn WordPress: cursos y tutoriales gratuitos oficiales](https://learn.wordpress.org/)
- [Requisitos de WordPress](https://wordpress.org/about/requirements/)
- [Roles y capacidades](https://wordpress.org/documentation/article/roles-and-capabilities/)
- [Manual de temas: jerarquía de plantillas y theme.json](https://developer.wordpress.org/themes/)
- [Temas hijo](https://developer.wordpress.org/themes/advanced-topics/child-themes/)
- [Manual de plugins](https://developer.wordpress.org/plugins/)
- [WordPress Feeds (sindicación)](https://wordpress.org/documentation/article/wordpress-feeds/)
- [Herramientas de importación y exportación](https://wordpress.org/documentation/article/tools-export-screen/)
- [Copias de seguridad de WordPress](https://developer.wordpress.org/advanced-administration/security/backup/)
- [Actualizar WordPress](https://wordpress.org/documentation/article/updating-wordpress/)
- [Seguridad en WordPress (hardening)](https://developer.wordpress.org/advanced-administration/security/hardening/)
- [WP-CLI: documentación de comandos](https://developer.wordpress.org/cli/commands/)
- [API REST de WordPress](https://developer.wordpress.org/rest-api/)
- [Manual de VirtualBox: redes y modo NAT](https://www.virtualbox.org/manual/topics/networkingdetails.html)
- [Documentación de Ubuntu Server](https://documentation.ubuntu.com/server/)
- [Let's Encrypt](https://letsencrypt.org/es/)
- [GoAccess](https://goaccess.io/)
- [Directorio oficial de plugins](https://wordpress.org/plugins/) y [de temas](https://wordpress.org/themes/)
