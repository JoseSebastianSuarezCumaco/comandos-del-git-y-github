# CURSO COMPLETO DE GIT Y GITHUB

## Introduccion

En el desarrollo de software, es muy importante poder llevar un control de los cambios que hacemos en el codigo y poder trabajar de manera eficiente con otros. Para esto, **Git** y ****GitHub** son herramientas fundamentales.

**Git** es un sistema que nos ayuda a gestionar los cambios que hacemos en el codigo de nuestros proyectos. Con **Git** podemos llevar un historial de todo lo que hacemos, guardar versiones anteriores de nuestro codigo y trabajar en diferentes ramas sin que se nos mezclen los cambios. Es como tener una copia de seguridad de todo el trabajo que hacemos, y poder volver atras si cometemos un error.

**GitHub**, por otro lado, es una plataforma en línea donde podemos guardar nuestros proyectos de **Git** y trabajar de manera colaborativa con otras personas. Nos permite subir nuestro codigo a la nube, compartirlo con otros desarrolladores, hacer cambios y recibir recomendaciones. Tambien tiene herramientas para facilitar la revisión del codigo y la organizacion de tareas dentro de un proyecto.

Este curso esta diseñado para enseñarnos a usar **Git** y **GitHub** de manera efectiva, desde lo más basico hasta funciones mas avanzadas, para que podamos gestionar nuestros proyectos de forma profesional y organizada.

### ¿Que es Git?
**Git** es un software de control de versiones diseñado por *linus Torvalds*, pensando en la eficiencia, la confiabilidad y compatibilidad del mantenimiento de versiones de aplicaciones cuando estas tienen un gran numero de archivos de codigo fuente. Su proposito es llevar registro de los cambios en archivos de computadora incluyendo coordinar el trabajo que varias personas realizan sobre archivos compartidos en un repositorio de codigo.

Al principio, **Git** se penso como un motor de bajo nivel sobre el cual otros pudieran escribir la interfaz de usuario o *front end* como *Cogito* o *StGIT*.​ Sin embargo, **Git** se ha convertido desde entonces en un sistema de control de versiones con funcionalidad plena. Hay algunos proyectos de mucha relevancia que ya usan **Git**, en particular, el grupo de programacion del núcleo **Linux**.

## Para mas informacion sobre el Git, aca hay un libro entero:

Libro [Lea el libro aqui](https://git-scm.com/book/en/v2)

![Libro Git](./Libro-GIT.png)

### Instalacion de Git
- Paso 1: Entramos a la [pagina oficial](https://git-scm.com/)
![](./Pagina-oficial.png)
y le damos a [Dowloads](https://git-scm.com/downloads)
- Paso 2: En este apartado elegimos nuestro sistema operativo, puede ser [Mac Os](https://git-scm.com/downloads/mac):
![](./mac-os.png)
Tambien puede ser [Windows](https://git-scm.com/downloads/win):
![](./windows.png)
O tambien [Linux and Unix](https://git-scm.com/downloads/linux):
![](./linux-and-unix.png)

### Nota:
 Cada sistema operativo puede ser instalado de diferente forma, normalmente se hace a traves de el **Simbolo del sistema** u  en otras palabras **cmd**.
 dichos comandos estan en el apartado de abajo de descargas **(para su sistema operativo)**
 ![](./windows.png)
 Se abre el cmd **(Simbolo del sistema)**
 ![](./cmd.png)
 Y se pega el codigo, y dado a eso se comenzara a instalar la aplicacion en nuestros *sistemas operativos*
 ![](./cmd-comando.png)
 ### ¿Como puedo ver si ya tengo instalado el Git?
 Muy sencillo, para saberlo se utiliza el comando
 ```git``` en el cmd y saldra esto si lo tienes instalado:
 ![](./verificar-git-instalado.png)
 ### ¿Quieres ver la version de Git que tienes instalada?
 pon ``git --version`` o ``git -v`` en el **cmd**
 ![](./version-git.png)

## Como veo la ayuda de Git en los comandos
Si pones ``git --help`` aparecera una lista general de los comandos más usados y una breve descripción de cada uno
![](./ayuda-comandos.png)

### ¿como hago para ver los directorios de tenemos?
ejecuta **en power shell** (solo windows) el comando ``ls``
saldra esto
![](./ls.png)

Este comando muestra los archivos y carpetas que existen en el directorio actual.

``cd``
![](./cd.png)

Sirve para desplazarnos entre las carpetas que se muestran al usar ls.
Por ejemplo, si queremos ir al escritorio, debemos escribir:

``cd desktop``
![](./cdd.png)

Una vez dentro del escritorio, crearemos una carpeta donde guardaremos nuestro proyecto.
Para hacerlo, utilizamos el comando:

``mkdir "nombre de la carpeta"``
![](./prueba.png)

Después ingresamos a la carpeta recién creada con:

``cd "nombre de la carpeta"``
![](./prueba2.png)

Cuando estemos dentro, podremos realizar la configuración inicial de Git para empezar a usarlo.

El primer paso será asignar el nombre de usuario que se usará en Git:

``git config --global user.name "nombre de usuario"``

![](./nombre.png)

Luego registramos nuestro correo electrónico con el siguiente comando:

``git config --global user.email "masquebugs1@gmail.com"``

![](./gmail.png)

Con esta configuración básica, Git queda listo para comenzar a trabajar.

# Comandos basicos
``git status``
![](./git-status.png)
``git clone`` Clona un repositorio en un nuevo directorio.
![](./git-clone.png)

``git init`` Crea un repositorio Git vacio o reinicializa uno existente.
![](./git-init.png)

``git add`` Agrega el contenido de los archivos al indice.
![](./git-add.png)

``git mv`` Mueve o renombra un archivo, un directorio o un enlace simbolico.
![](./git-mv.png)



``git fetch`` Descarga objetos y referencias desde otro repositorio.
![](./descargarob.png)
``git pull`` Descarga e integra cambios desde otro repositorio o una rama local.

Para saber el registro de los datos que he añadido al git solamente de bemos escribir el comand:
``git log``
![](./problema.png)

# fin