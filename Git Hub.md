# GitHub

A continuación ingresaremos al sitio oficial de GitHub:

[Git Hub](https://github.com/)
![Libro Git](./oficialgithub.png)
Con GitHub dejaremos de trabajar únicamente con repositorios locales, ya que esta plataforma nos permite guardar nuestros proyectos directamente en la nube.
El siguiente paso será crear un nuevo repositorio dentro de GitHub.

Después de registrarnos o iniciar sesión, accedemos a nuestro perfil personal:

![Libro Git](./perfilpersonal.png)
y despues vamos al apartado de repositorios
![Libro Git](./repositorios.png)
Allí haremos clic en “New” para crear un repositorio nuevo:

![Libro Git](./new.png)
Escribimos el nombre que queremos darle y presionamos el botón verde “Create Repository” para finalizar la creación:
![Libro Git](./verde.png)
Como ya contamos con un repositorio local previamente configurado, solo necesitamos conectar ese repositorio local con el que acabamos de crear en GitHub, usando los siguientes comandos:

``git remote add origin https://github.com/JoseSebastianSuarezCumaco/prueba-3.git``

![Libro Git](./local.png)

``git branch -M main``
![Libro Git](./local2.png)

Al ejecutar el último comando, Git solicitará que iniciemos sesión con nuestra cuenta de GitHub, para poder realizar la conexión correctamente:

``git push -u origin main``
![Libro Git](./local3.png)

Una vez iniciemos sesión, veremos que el repositorio se ha cargado correctamente en GitHub:

![Libro Git](./local4.png)

## Conclusiones

Trabajar con **Git** y **GitHub** ofrece una gran ventaja en el desarrollo de proyectos, ya que permite que varios programadores colaboren al mismo tiempo sin interferir entre si.
Estas herramientas facilitan la gestión de versiones, el seguimiento de cambios y la posibilidad de restaurar o dividir el trabajo en distintas ramas, lo que ayuda a mantener un proceso de desarrollo mucho más ordenado confiable.
