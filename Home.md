# Fundamentos de Linux

<div align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/35/Tux.svg/1024px-Tux.svg.png" alt="Imagen Linux" width="300"/>
</div>
  
## Índice
- [Introducción a Linux](#introducción-a-linux)
  * [Directorios y Estructuras](#directorios-y-estructuras)
  * [Control, Procesos y Descriptores](#control-procesos-y-descriptores)
  * [Comandos muy basicos](#comandos-muy-basicos)
- [Permisos](#permisos)


# Introducción a Linux

Linux es un sistema operativo open-source concebido por Linus Torvalds, en si GNU/Linux tiene lo que comun mente se denomina Distros, de para entenderlo de manera sencilla Linux se ocupa del Kernel (el encargado de gestionar el hardware) y las distros se ocupan de la gestion de paquetes, cada Distro puede contener paquetes distintos, lo que en si las hacen distintas entre si, aunque seguiras pudiendo usar todo lo relacionado a Linux en cualquiera de estas distros.

La terminal o "shell" es la aplicacion mas usada y no es mas que un entorno para ejecutar comandos o aplicaciones. Siempre que abras una shell eres alguien dentro de ella, en este caso un usuario del sistema. Puedes ver esto usando `whoami`, todo usuario tiene por defecto ciertos grupos (el grupo del propio usuario), estos grupos los podremos listar usando el comando `id`, hay que tener especial atencion a ciertos grupos porque nos daran pistas si podemos escalar privilegios o no, pero esto lo explicare mas adelante.

Si dentro de estos grupos estuviesemos en un grupo llamado sudo, podriamos hacer un `sudo su` para convertirnos en el usuario root o incluso poner sudo delante del comando a ejecutar para que este comando lo ejecute como ese usuario, es decir, con todos los permisos posibles, que para que se entienda, nuestro usuario al estar dentro de ese grupo nos permite ejecutar acciones o convertirnos en el usuario con mayor privilegio del sistema, el usuario root.

## Directorios y Estructuras

Linux al igual que Windows y MacOS, tiene un sistema de carpetas, donde `/` es el directorio raiz del que extienden todos los demas, para irnos habituando, existen muchos niveles, pero para irnos haciendo una idea nos fijaremos en los basicos, por ejemplo:

El directorio `/bin` almacena binarios esenciales para el sistema, tambien tenemos a su hermano `/sbin` que es muy parecido a /bin pero con la diferencia de que /sbin contiene binarios esenciales que solo los administradores requieren.

Tambien tenemos `/usr` que almacena archivos de distintos tipos que no son esenciales para el sistema, dentro de este directorio tenemos algunos como:

  - `/usr/bin` -> Contiene ejecutables que pueden correr los usuarios.
  - `/usr/sbin` -> Contiene ejecutables no esenciales que pueden usarse por los administradores.
  - `/usr/lib` -> Contiene bibliotecas y modulos compartidos.

Luego tenemos un directorio que hay que saberse si o si puesto que almacena configuraciones del sistema, el directorio es `/etc`
Algunos de los archivos mas explotados y vistos de este directorio son:

  - `/etc/passwd` -> Te sirve principalmente para listar usuarios y obtener cierta informacion, como si poseen una shell.
  - `/etc/sudoers` -> Aqui se guarda la configuracion de permisos para el comando sudo.
  - `/etc/shadow` -> Sirve para almacenar las contraseñas cifradas de los usuarios.
  - `/etc/hosts` -> Relaciona las ips con los nombres del host, si pones localhost te lleva a la 127.0.0.1 (como un DNS)

Y por ultimo y no menos importante tenemos el `/dev/null` digamos que es un agujero negro donde enviamos las cosas para que no sean devueltas.

Hay muchos mas pero eso os lo dejo para que investigueis.


## Control, Procesos y Descriptores

A la hora de ejecutar comandos podemos concatenarlos de varias maneras, ejemplo, si yo en la terminal probase a poner: 

```shell 
echo "Primera Fila"; echo "Segunda Fila"; whoami

```
Esto lo que haria seria imprimirme Primera Fila, despues saltaria de linea indicando un nuevo comando, imprimiria Segunda Fila, volveria a hacer un salto de linea e imprimira el usuario que somos. Asi podriamos ejecutar varios comandos a la vez.

Pasa algo parecido con `&&` o `||` que ejecutan varios comandos, si sabeis de programacion entendereis porque no es lo mismo que aplicar el `;` y es que cuando usamos el `&&` lo que estamos diciendo es que si el primer comando ha devuelto un estado existoso, es decir, un stout que es lo mismo que un 1, solo si eso sucediese ejecutaria el segundo comando. Ejemplo:

```shell
# Esto SI ejecutaria el segundo comando
echo "Hola" && ls


# Esto NO ejecutaria el segundo comando
eko "Hola" && ls
```
Y por que no? porque el comando eko nos estaria devolviendo un codigo de error, es decir, un stderr que se representa con el 2, como leeriamos entonces la sentencia escrita? ejecuta el primer comando Y SI FUNCIONA, ejecuta el segundo. El otro caso seria el opuesto, ejecutar el segundo comando cuando falle el primero, eso lo hacemos con el ||.

```shell
# Esto NO ejecutaria el segundo comando.
echo "Hola" || whoami


# Esto SI ejecutaria el segundo comando.
eko "Hola" || whoami
```

Una vez tenemos claro esto, podemos jugar con lo que se conoce como flujos. Que pasa si quiero que un programa que tengo, pongamosle que se llama myprograma, me muestre todos los errores, pero como hemos metido tantos print me va a costar mucho verlos.

Pues hariamos algo asi:

```shell
myprograma 1> /dev/null # (O si no un archivo si quieres enviar lo encontrado ahi)
```
Lo que estamos haciendo aqui es decir, oye ejecutame este comando y todos los stout, es decir cosas que no sean errores, envialas al agujero negro que no las quiero ver, o a un archivo por si las quiero ver mas tarde, y por pantalla te mostrara lo restante, que en este caso son los errores. Podemos hacer lo mismo a la inversa.

```shell
myprograma 2> /dev/null
```
Aqui no nos mostraria por pantalla los errores pero si las salidas del programa que no sean errores, como por ejemplo un echo.

Pero imaginate que quiero ver myprograma en un archivo, si yo hiciese esto: 
```shell 
myprograma > ver_archivo 
```
Tendria un problema, el output del programa exitoso lo meteria en ver_archivo, pero los errores me los imprimiria en pantalla, cosa que no quiero, entonces lo que podemos es decirle lo siguiente: convierteme los errores (stdout) en una salida exitosa (sterr), eso se diria asi:
```shell
myprograma > ver_archivo 2>&1
```
Basicamente el 2 se refiere al stdout, el signo mayor a que me lo convierta en, y el &1 es el sterr, y diras, no era 1 solo?, el & lo que indica es que lo que vamos a poner no es un archivo, si no un descriptor (que es como se les conoce), pero esta manera es muy enredada. La mejor es la siguiente:

```shell
myprograma &> ver_archivo
```
Aqui le diriamos que cualquier salida que hubiese, ya sea sterr o stdout, nos la redirija a ver_archivo, es como poner un 1> y 2> a la vez.

## Comandos muy basicos

`whoami` -> Al ejecutarlo te imprime por pantalla el nombre de usuario que eres en esa terminal.

`id` -> Lista todos los grupos a los que pertenece el usuario.

`echo` -> Imprime un texto por pantalla, aun que puede ser usado de otras maneras.

`cat` -> Lista el contenido de un archivo.

`ls` -> Lista el contenido de un directorio.

`pwd` -> Te indica en la ruta que te encuentras.

`which` -> Localiza la ruta del comando especificado.

`command -v` -> Al igual que which localiza la ruta del comando especificado. 

`grep` -> Se usa para poder filtrar y buscar.

`cd` -> Utilizado para moverse entre directorios.

`sudo su` -> Convertirnos en el usuario root, SOLO PARA USUARIOS AUTORIZADOS.

`sudo [COMANDO]` -> Ejecuta el comando designado como root en vez de como tu usuario.

Los analizaremos en detalle en la seccion de scripting.


Permisos
===========
