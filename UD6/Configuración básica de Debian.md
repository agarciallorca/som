# Configuración básica de Debian

*Sistemas Operativos Monopuesto · 1º SMR · Debian 13 (trixie)*

## Introducción

Instalar un sistema operativo es solo el primer paso. Cuando el instalador termina y el equipo arranca por primera vez, el sistema funciona, pero casi nunca está listo para trabajar: hay que comprobar que la red está bien configurada, darle al equipo un nombre que lo identifique, asegurarse de que los repositorios de software son los correctos, aplicar las actualizaciones pendientes e instalar los programas que vamos a necesitar. A este conjunto de tareas se le suele llamar **configuración post-instalación**.

En este documento vamos a ver esas tareas en Debian, una de las distribuciones de GNU/Linux más veteranas y estables, y la base de otras muy conocidas como Ubuntu o Linux Mint. Casi todo lo haremos desde la terminal, porque es la forma de trabajar que funciona igual en un equipo con escritorio y en un servidor sin entorno gráfico, y porque nos permite entender qué está pasando realmente en el sistema. Cuando exista una herramienta gráfica equivalente, la mencionaremos.

Los ejemplos están pensados para Debian 13 instalado en una máquina virtual de VirtualBox, pero son válidos en un equipo físico cambiando los nombres de las interfaces de red y las direcciones IP por las que correspondan.

## Antes de empezar: el usuario root y sudo

Casi todas las tareas de este documento modifican la configuración del sistema, y eso solo puede hacerlo el **administrador**, que en Linux se llama **root**. Un usuario normal puede usar el equipo, pero no puede cambiar la red, instalar programas ni tocar archivos de `/etc`. Hay dos formas de obtener esos privilegios.

La primera es **convertirse en root** con el comando `su -`. El sistema pide la contraseña de root y, a partir de ese momento, todo lo que escribamos se ejecuta como administrador. El símbolo del indicador cambia de `$` a `#` para recordárnoslo. El guion después de `su` es importante: hace que se cargue el entorno completo de root, incluidas las rutas donde están los comandos de administración. Para volver a nuestro usuario escribimos `exit`.

```
usuario@debian:~$ su -
Contraseña:
root@debian:~# exit
```

La segunda forma es **sudo**, que permite ejecutar un único comando como administrador anteponiendo la palabra `sudo`. En este caso se pide la contraseña de nuestro propio usuario, no la de root. Es más seguro que trabajar como root todo el rato, porque los privilegios solo se usan en el comando concreto que los necesita y queda registro de quién hizo qué.

```
usuario@debian:~$ sudo apt update
```

En Debian, que sudo funcione o no depende de lo que hiciéramos durante la instalación. Si **dejamos en blanco la contraseña de root**, el instalador desactiva la cuenta de root y añade nuestro usuario al grupo `sudo`, así que sudo funciona directamente. Si, en cambio, **pusimos contraseña a root**, nuestro usuario no tiene permiso para usar sudo y el sistema responderá que no está en el archivo *sudoers*. Para solucionarlo, nos hacemos root y añadimos el usuario al grupo `sudo`:

```
usuario@debian:~$ su -
root@debian:~# apt install sudo
root@debian:~# usermod -aG sudo usuario
root@debian:~# exit
```

La opción `-aG` significa «añadir (*append*) al grupo», y es importante no olvidar la `a`, porque sin ella el usuario saldría de todos los demás grupos a los que pertenece. Los cambios de grupo no se aplican a la sesión abierta: hay que **cerrar la sesión y volver a entrar** (o reiniciar). Después podemos comprobarlo con el comando `groups`, que debe mostrar `sudo` entre los grupos del usuario.

En el resto del documento usaremos `sudo` delante de los comandos que lo necesitan. Si trabajas como root, simplemente omítelo.

## Nombre del equipo

Cada equipo tiene un **nombre de host** (*hostname*) que lo identifica en la red. Es el nombre que aparece en el indicador de la terminal (`usuario@debian`) y el que verán otros equipos cuando compartamos recursos. En un aula o en una empresa conviene que cada equipo tenga un nombre único y con un criterio claro, por ejemplo `aula2-pc05` o `smr-debian01`.

Un nombre de host válido solo puede contener letras sin tildes, números y guiones, no puede empezar ni terminar por guion y no debe tener espacios. Aunque se admiten mayúsculas, lo habitual es escribirlo todo en minúsculas.

Para ver el nombre actual y cambiarlo usamos `hostnamectl`:

```
hostnamectl
sudo hostnamectl set-hostname smr-debian01
```

Este comando guarda el nuevo nombre en el archivo `/etc/hostname`, que contiene únicamente esa línea. Sin embargo, hay un segundo archivo que también debemos actualizar: `/etc/hosts`. Este archivo relaciona nombres con direcciones IP y el sistema lo consulta antes que a cualquier servidor DNS. Debian incluye en él una línea que asocia la dirección `127.0.1.1` con el nombre del propio equipo. Si cambiamos el nombre y no actualizamos esa línea, algunos programas (sudo, por ejemplo) tardarán varios segundos en responder o mostrarán avisos de que no pueden resolver el nombre del equipo.

Abrimos el archivo con un editor, por ejemplo `sudo nano /etc/hosts`, y dejamos las primeras líneas así:

```
127.0.0.1       localhost
127.0.1.1       smr-debian01
```

Para que el nombre se vea en el indicador de la terminal basta con abrir una terminal nueva; para que todo el sistema lo use de forma coherente, lo más sencillo es reiniciar.

## Configuración de red

### Conceptos que necesitamos

Para que un equipo se comunique en una red IPv4 necesita cuatro datos. La **dirección IP** identifica al equipo dentro de la red (por ejemplo `192.168.1.50`). La **máscara de red** indica qué parte de esa dirección corresponde a la red y qué parte al equipo; en Linux casi siempre se escribe en notación abreviada, de modo que `/24` equivale a `255.255.255.0`. La **puerta de enlace** (*gateway*) es el router al que el equipo envía todo lo que va dirigido fuera de su red, por ejemplo a Internet. Por último, los **servidores DNS** son los que traducen nombres como `debian.org` en direcciones IP.

Estos datos pueden obtenerse de dos maneras. Con configuración **dinámica (DHCP)** un servidor de la red, normalmente el router, los asigna automáticamente cuando el equipo se conecta; es lo habitual en equipos de usuario. Con configuración **estática** los escribimos nosotros a mano y no cambian nunca; es lo habitual en servidores, impresoras y cualquier equipo al que otros necesiten encontrar siempre en la misma dirección.

### Consultar la configuración actual

Antes de cambiar nada conviene saber cómo está la red. El comando principal es `ip`:

```
ip a
ip route
```

`ip a` (abreviatura de `ip address`) muestra las **interfaces de red** del equipo y sus direcciones. Siempre aparecerá `lo`, la interfaz de *loopback*, que el equipo usa para hablar consigo mismo y que tiene la dirección `127.0.0.1`. La tarjeta de red real tendrá un nombre como `enp0s3`, que es el que suele recibir la tarjeta de una máquina virtual de VirtualBox. Estos nombres no son caprichosos: indican el tipo de interfaz (`en` es Ethernet, `wl` sería wifi) y su posición en el bus del equipo. Debemos fijarnos bien en el nombre de nuestra interfaz, porque lo usaremos en la configuración.

`ip route` muestra la tabla de rutas; la línea que empieza por `default via` nos dice cuál es la puerta de enlace. Los servidores DNS en uso aparecen en el archivo `/etc/resolv.conf`, que podemos ver con `cat /etc/resolv.conf`.

Para comprobar que la red funciona usamos `ping`, que envía pequeños paquetes a otro equipo y espera respuesta. Se detiene con `Ctrl+C`, o podemos indicar el número de envíos con `-c`. Es útil hacer la prueba por pasos, porque así sabremos dónde está el fallo si algo no responde:

```
ping -c 4 192.168.1.1
ping -c 4 8.8.8.8
ping -c 4 debian.org
```

Si responde la puerta de enlace, la red local funciona. Si además responde `8.8.8.8`, tenemos salida a Internet. Si responde todo menos `debian.org`, el problema está en el DNS.

### Dos sistemas para configurar la red

En Debian conviven dos herramientas para gestionar la red, y es fundamental saber cuál está usando nuestro equipo, porque **cada interfaz debe gestionarla solo una de ellas**.

Si instalamos Debian **sin entorno de escritorio** (un servidor, por ejemplo), la red la gestiona el sistema clásico **ifupdown**, que lee su configuración del archivo `/etc/network/interfaces`. Si instalamos **un escritorio** como GNOME, KDE o XFCE, la red la gestiona **NetworkManager**, el servicio que está detrás del icono de red del panel y que también se maneja desde la terminal con `nmcli`. En este último caso, el archivo `/etc/network/interfaces` solo contiene la interfaz `lo`.

Un error muy frecuente es configurar una interfaz en `/etc/network/interfaces` en un equipo con escritorio: NetworkManager deja de gestionarla, el icono de red indica que no hay conexión y los cambios que hagamos desde el entorno gráfico no tienen efecto.

### Red con ifupdown (equipos sin escritorio)

El archivo `/etc/network/interfaces` describe cada interfaz en un bloque. Una interfaz configurada por **DHCP** tiene este aspecto, que es el que deja el instalador:

```
auto lo
iface lo inet loopback

allow-hotplug enp0s3
iface enp0s3 inet dhcp
```

La línea `auto` (o `allow-hotplug`) indica que la interfaz se activa al arrancar, y la línea `iface` indica cómo se configura: `inet` es IPv4 y `dhcp` el método.

Para pasarla a **configuración estática** editamos el archivo con `sudo nano /etc/network/interfaces` y sustituimos el bloque de `enp0s3` por este, adaptando las direcciones a nuestra red:

```
auto enp0s3
iface enp0s3 inet static
    address 192.168.1.50/24
    gateway 192.168.1.1
```

Los servidores DNS se escriben en `/etc/resolv.conf`, con una línea `nameserver` por cada servidor:

```
nameserver 8.8.8.8
nameserver 1.1.1.1
```

Para aplicar los cambios hay que reiniciar la interfaz o el servicio de red. La forma más fiable es desactivar y volver a activar la interfaz:

```
sudo ifdown enp0s3
sudo ifup enp0s3
```

También podemos reiniciar el servicio completo con `sudo systemctl restart networking`, o simplemente reiniciar el equipo. Después comprobamos el resultado con `ip a`, `ip route` y `ping`. Si trabajamos conectados por red a un equipo remoto, hay que tener mucho cuidado: un error en la configuración nos dejará sin conexión con él.

### Red con NetworkManager (equipos con escritorio)

En un equipo con escritorio lo más cómodo es usar la configuración gráfica de red (en GNOME, *Configuración → Red*, y el icono del engranaje junto a la conexión cableada). En la pestaña IPv4 se cambia el método de *Automático (DHCP)* a *Manual* y se rellenan la dirección, la máscara, la puerta de enlace y los DNS. Al terminar hay que desactivar y activar la conexión para que se aplique.

Desde la terminal se usa `nmcli`. NetworkManager trabaja con **conexiones**, que son perfiles de configuración asociados a un dispositivo; una misma tarjeta puede tener varias conexiones (por ejemplo, una para casa y otra para el instituto), aunque solo una activa a la vez. Primero vemos los dispositivos y las conexiones existentes:

```
nmcli device status
nmcli connection show
```

El nombre de la conexión cableada suele ser `Conexión cableada 1` (o `Wired connection 1` si el sistema está en inglés). Como contiene espacios, hay que escribirlo entre comillas. Para configurarla de forma estática:

```
sudo nmcli connection modify "Conexión cableada 1" ipv4.method manual ipv4.addresses 192.168.1.50/24 ipv4.gateway 192.168.1.1 ipv4.dns "8.8.8.8 1.1.1.1"
sudo nmcli connection up "Conexión cableada 1"
```

Y para volver a DHCP, dejando vacíos los datos manuales:

```
sudo nmcli connection modify "Conexión cableada 1" ipv4.method auto ipv4.addresses "" ipv4.gateway "" ipv4.dns ""
sudo nmcli connection up "Conexión cableada 1"
```

Con NetworkManager no se debe editar `/etc/resolv.conf` a mano, porque es el propio servicio quien lo genera a partir de los DNS de la conexión activa y sobrescribiría nuestros cambios.

### La red en VirtualBox

Cuando trabajamos en una máquina virtual, la configuración de red de Debian depende también de cómo esté configurado el adaptador en VirtualBox. Con el modo **NAT** (el predeterminado) la máquina recibe por DHCP una dirección del tipo `10.0.2.15` y sale a Internet a través del anfitrión, pero los demás equipos de la red no pueden verla. Con el modo **adaptador puente** la máquina se conecta a la red física como un equipo más, recibe una dirección del mismo rango que el anfitrión y puede comunicarse con el resto del aula. Para practicar la configuración estática con direcciones de la red del aula, lo adecuado es usar el adaptador puente.

## Los repositorios de software

En Debian, como en la mayoría de distribuciones GNU/Linux, el software no se descarga de páginas web sueltas, sino de **repositorios**: servidores que contienen miles de programas empaquetados, revisados y probados para funcionar juntos en esa versión concreta de la distribución. Cada programa se distribuye en un **paquete** (archivo `.deb`) que incluye los archivos del programa e información sobre de qué otros paquetes depende. La herramienta que descarga, instala y actualiza paquetes desde los repositorios es **APT**.

APT necesita saber de qué repositorios obtener el software. En Debian 13 esta información está en el archivo `/etc/apt/sources.list.d/debian.sources`, con un formato de bloques llamado *deb822*. En sistemas actualizados desde versiones anteriores puede seguir estando en el archivo clásico `/etc/apt/sources.list`, con una línea por repositorio. Un archivo `debian.sources` típico tiene este aspecto:

```
Types: deb
URIs: http://deb.debian.org/debian
Suites: trixie trixie-updates
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb
URIs: http://security.debian.org/debian-security
Suites: trixie-security
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
```

Cada bloque indica la dirección del servidor (`URIs`), la versión de Debian (`Suites`: `trixie` es el nombre en clave de Debian 13, `trixie-updates` contiene actualizaciones de la versión y `trixie-security` las de seguridad) y las secciones que queremos usar (`Components`). La sección `main` contiene software completamente libre y es la única que Debian considera parte oficial de la distribución; `contrib` contiene software libre que depende de software que no lo es; `non-free` contiene software con licencias no libres, y `non-free-firmware` contiene el firmware privativo que necesitan muchas tarjetas de red, wifi o gráficas.

Un problema típico tras instalar desde un DVD o una imagen ISO completa es que el instalador deja configurado **el propio disco de instalación como repositorio**. Cuando más tarde intentamos instalar algo, APT nos pide que insertemos el disco. La solución es abrir el archivo de repositorios y eliminar o comentar (con `#` al principio) la entrada que hace referencia a `cdrom`, asegurándonos de que quedan las entradas de `deb.debian.org` y `security.debian.org`.

Nunca debemos mezclar repositorios de distintas versiones de Debian ni de otras distribuciones como Ubuntu: es la forma más rápida de acabar con un sistema roto, con paquetes incompatibles entre sí.

## Actualización del sistema

Mantener el sistema actualizado es una de las tareas de administración más importantes, sobre todo por seguridad: muchas actualizaciones corrigen vulnerabilidades que podrían aprovecharse para atacar el equipo. En Debian el proceso tiene siempre dos pasos que es importante no confundir.

El primer paso es `apt update`. Este comando **no actualiza ningún programa**: lo que hace es descargar de los repositorios la lista actualizada de paquetes disponibles y sus versiones. Es como consultar el catálogo más reciente de una tienda antes de hacer un pedido. Al terminar, nos indica cuántos paquetes pueden actualizarse, y podemos ver cuáles son:

```
sudo apt update
apt list --upgradable
```

El segundo paso es `apt upgrade`, que **descarga e instala las nuevas versiones** de los paquetes instalados, comparando lo que tenemos con el catálogo que acabamos de descargar. Antes de hacer nada nos muestra qué va a cambiar y cuánto espacio ocupará, y nos pide confirmación:

```
sudo apt upgrade
```

`apt upgrade` es prudente: nunca elimina paquetes. Si alguna actualización necesita quitar un paquete o hacer cambios más profundos en las dependencias, la deja pendiente. Para esos casos existe `sudo apt full-upgrade`, que sí puede eliminar paquetes cuando es necesario; conviene leer con atención lo que propone antes de aceptar.

Si lo que se ha actualizado es el núcleo (*kernel*) o componentes básicos del sistema, los cambios no tendrán efecto hasta que reiniciemos el equipo.

En un equipo con escritorio también podemos actualizar desde la aplicación gráfica **Software** de GNOME (o **Discover** en KDE), que avisa periódicamente de las actualizaciones disponibles. Internamente hace lo mismo que los comandos anteriores. En servidores es habitual instalar el paquete `unattended-upgrades`, que aplica automáticamente las actualizaciones de seguridad sin intervención del administrador.

## Instalación de software

### Buscar un paquete

Antes de instalar un programa necesitamos saber cómo se llama su paquete, que no siempre coincide con el nombre del programa. Para buscarlo usamos `apt search`, que busca en los nombres y descripciones de todos los paquetes de los repositorios, y `apt show`, que muestra la información detallada de uno concreto: versión, tamaño, dependencias y descripción.

```
apt search editor de imágenes
apt search gimp
apt show gimp
```

Estos comandos solo consultan información, así que no necesitan `sudo`. Si la búsqueda devuelve demasiados resultados, podemos encadenarla con `grep` o hacer la búsqueda más concreta.

### Instalar desde los repositorios

Para instalar uno o varios paquetes usamos `apt install`:

```
sudo apt install gimp
sudo apt install htop tree curl
```

APT calcula automáticamente qué **dependencias** necesita el programa (bibliotecas y otros paquetes sin los que no puede funcionar), nos muestra la lista completa de lo que va a instalar y el espacio que ocupará, y pide confirmación. Esta gestión automática de dependencias es una de las grandes ventajas de los gestores de paquetes frente a descargar instaladores sueltos: no tenemos que buscar nada por nuestra cuenta y todo procede de una fuente fiable.

La opción `-y` responde «sí» automáticamente a la confirmación. Es cómoda en scripts, pero conviene no acostumbrarse a usarla a mano, porque nos impide revisar qué va a cambiar en el sistema.

### Instalar un paquete .deb descargado

A veces un programa no está en los repositorios de Debian y su fabricante lo distribuye como archivo `.deb` en su web. Se puede instalar con `apt install` indicando la ruta del archivo; el `./` es necesario para que APT entienda que se trata de un archivo y no del nombre de un paquete del repositorio:

```
sudo apt install ./programa_1.0_amd64.deb
```

De esta forma APT instala también las dependencias que falten. Hay que tener en cuenta que los paquetes descargados así no se actualizan con `apt upgrade` (salvo que el propio paquete añada su repositorio) y que su seguridad depende de quién los distribuye, por lo que solo debemos usarlos cuando procedan de una fuente de confianza.

Debajo de APT trabaja una herramienta de más bajo nivel, `dpkg`, que es la que realmente instala los archivos `.deb` pero sin resolver dependencias. Nos resultará útil para consultar qué hay instalado: `dpkg -l` lista todos los paquetes instalados y `dpkg -L nombre` muestra los archivos que ha instalado un paquete concreto.

```
dpkg -l | grep gimp
dpkg -L tree
```

## Eliminación de software

Para desinstalar un programa APT ofrece dos comandos con una diferencia importante. `apt remove` elimina los archivos del programa pero **conserva sus archivos de configuración** del sistema (los de `/etc`), de modo que, si volvemos a instalarlo más adelante, recuperará la configuración que tenía. `apt purge` elimina **el programa y también su configuración**, dejando el sistema como si nunca se hubiera instalado.

```
sudo apt remove gimp
sudo apt purge gimp
```

Ninguno de los dos borra los archivos personales que el programa haya creado en la carpeta de cada usuario (por ejemplo, la carpeta oculta `~/.config/GIMP`); esos hay que eliminarlos a mano si queremos.

Cuando instalamos un programa, APT instala también sus dependencias. Al eliminarlo, esas dependencias se quedan en el sistema aunque ya nadie las necesite. Para limpiarlas usamos `apt autoremove`, que detecta los paquetes que se instalaron automáticamente como dependencia y que ya no son necesarios. APT nos avisa cuando hay paquetes en esta situación.

```
sudo apt autoremove
```

Por último, APT guarda una copia de cada paquete descargado en `/var/cache/apt/archives`. Con el tiempo esta carpeta puede ocupar bastante espacio, y podemos vaciarla con `sudo apt clean`. No afecta a los programas instalados; simplemente, si hay que reinstalar algo, se volverá a descargar.

## Otros entornos de escritorio

En Windows, el aspecto del sistema (la barra de tareas, el menú de inicio, las ventanas) forma parte inseparable del sistema operativo. En GNU/Linux no ocurre así: el **entorno de escritorio** es un conjunto de programas como cualquier otro, que se instala sobre el sistema y que se puede cambiar sin tocar nada de lo demás. Por eso en una misma instalación de Debian pueden convivir varios escritorios, y cada usuario elige cuál usar al iniciar sesión.

Debian 13 instala por defecto **GNOME**, pero hay otras opciones muy utilizadas. **KDE Plasma** es muy completo y personalizable. **Xfce** y **LXQt** son más ligeros y consumen menos memoria, lo que los hace adecuados para máquinas virtuales o equipos antiguos. **MATE** y **Cinnamon** mantienen un aspecto clásico, con panel y menú de aplicaciones tradicionales. Instalar varios y probarlos es una buena manera de entender qué es realmente un escritorio y qué es el sistema que hay debajo.

### Instalar otro escritorio

Hay dos formas de hacerlo. La primera es `tasksel`, una herramienta de Debian que agrupa los paquetes por tareas. Se ejecuta con `sudo tasksel` y muestra un menú en modo texto donde se marcan con la barra espaciadora los escritorios que queremos instalar (*GNOME*, *Xfce*, *KDE Plasma*, etc.) y se confirma con *Aceptar*. Es la misma pantalla que aparece durante la instalación de Debian, así que resulta familiar.

La segunda es instalar directamente el paquete que contiene el escritorio con `apt`. Estos paquetes se llaman **metapaquetes**: no contienen un programa propio, sino que dependen de todos los paquetes que forman el escritorio, de modo que al instalarlos APT descarga el conjunto completo.

```
sudo apt install task-xfce-desktop
sudo apt install kde-plasma-desktop
```

La instalación descarga un número elevado de paquetes y puede tardar bastante, así que conviene tener la red funcionando y el sistema actualizado antes de empezar. Durante el proceso, si el nuevo escritorio trae su propio **gestor de inicio de sesión** (la pantalla donde se elige el usuario y se escribe la contraseña, como `sddm` en KDE o `lightdm` en Xfce), el sistema mostrará una ventana preguntando cuál de ellos debe usarse por defecto. Es indiferente para el funcionamiento, y se puede cambiar más adelante.

Cuando termine la instalación, lo más recomendable es reiniciar el equipo.

### Usar el escritorio instalado

No hay que desinstalar GNOME para usar el nuevo escritorio. En la pantalla de inicio de sesión, antes de escribir la contraseña, aparece un icono (normalmente un engranaje o una rueda dentada, junto al botón de entrar o en una esquina) que permite elegir la **sesión**. En la lista aparecerán los escritorios disponibles: *GNOME*, *Xfce Session*, *Plasma*, etc. Se selecciona el deseado y se inicia sesión con normalidad; el sistema recuerda la última elección de cada usuario.

En algunos escritorios aparecen dos variantes, por ejemplo *Plasma (Wayland)* y *Plasma (X11)*. **X11** y **Wayland** son dos sistemas gráficos distintos sobre los que funciona el escritorio. Wayland es el más moderno, pero en máquinas virtuales puede dar problemas de rendimiento o de pantalla; si algo no se ve o no responde bien, la solución más rápida es cerrar la sesión y volver a entrar eligiendo la variante X11.

Si hay varios gestores de inicio de sesión instalados, solo uno es el predeterminado. Para ver cuál es y para cambiarlo:

```
cat /etc/X11/default-display-manager
sudo dpkg-reconfigure gdm3
```

El segundo comando abre el mismo asistente que apareció durante la instalación (si el gestor actual es otro, se escribe su nombre en lugar de `gdm3`). El cambio se aplica al reiniciar.

### Desinstalar un escritorio

Antes de eliminar un escritorio hay que asegurarse de que **no es el único que hay instalado** y de que no estamos usando su sesión en ese momento: se cierra la sesión y se entra con otro escritorio, por ejemplo GNOME. Si nos quedamos sin ninguno, el equipo arrancará solo en modo texto.

Como la instalación se hizo con metapaquetes, la desinstalación tiene dos pasos. Primero se purga el metapaquete, lo que hace que todos los paquetes que dependen de él dejen de ser necesarios; después se eliminan con `autoremove`:

```
sudo apt purge task-xfce-desktop xfce4
sudo apt autoremove --purge
```

Con `autoremove` hay que leer con atención la lista de paquetes que propone eliminar antes de confirmar, porque algunos escritorios comparten programas entre sí y no queremos llevarnos por delante componentes que usa el escritorio que sí queremos conservar. También conviene comprobar con `cat /etc/X11/default-display-manager` que el gestor de inicio de sesión que queda es el esperado, y reiniciar al terminar. Como ocurre con cualquier programa, la configuración personal del escritorio (por ejemplo, la carpeta oculta `~/.config/xfce4`) permanece en la carpeta de cada usuario y se elimina a mano si se desea.

## Otros ajustes básicos

### Fecha, hora y zona horaria

Una hora incorrecta parece un detalle menor, pero causa problemas reales: los certificados de las páginweb seguras parecen caducados, las actualizaciones fallan y los registros del sistema quedan con fechas engañosas. Para consultarla y ajustarla se usa `timedatectl`:

```
timedatectl
sudo timedatectl set-timezone Europe/Madrid
```

El comando `timedatectl list-timezones` muestra todas las zonas horarias disponibles. En la salida de `timedatectl` conviene comprobar también que la sincronización automática con servidores de hora (NTP) está activa.

### Idioma y teclado

El idioma del sistema y el formato de fechas y números dependen de la **configuración regional** (*locale*), y la distribución del teclado se configura por separado. Ambas se eligen durante la instalación, pero si nos equivocamos, o si el teclado no escribe la ñ correctamente, podemos cambiarlas después:

```
localectl
sudo dpkg-reconfigure locales
sudo dpkg-reconfigure keyboard-configuration
```

Los dos últimos comandos abren un asistente en modo texto. Para un sistema en español de España, el *locale* adecuado es `es_ES.UTF-8` y la distribución de teclado, *Español*. En un equipo con escritorio, el teclado y el idioma también pueden cambiarse desde la configuración gráfica.

## Resumen: orden recomendado tras instalar

Después de instalar Debian, un orden lógico de trabajo es el siguiente. Primero nos aseguramos de que podemos administrar el sistema, comprobando que nuestro usuario puede usar `sudo` o añadiéndolo al grupo correspondiente. A continuación verificamos la red con `ip a`, `ip route` y `ping`, y, si el equipo lo requiere, le asignamos una configuración estática con la herramienta adecuada: ifupdown si no tiene escritorio, NetworkManager si lo tiene. Después le damos un nombre significativo con `hostnamectl`, sin olvidar actualizar `/etc/hosts`.

Con la red funcionando, revisamos los repositorios, eliminando la entrada del disco de instalación si existe, y actualizamos el sistema con `apt update` seguido de `apt upgrade`, reiniciando si se ha actualizado el núcleo. Comprobamos que la hora, la zona horaria, el idioma y el teclado son correctos. Finalmente, instalamos el software que vayamos a necesitar y, cuando eliminemos programas, usamos `apt autoremove` para no dejar dependencias huérfanas.

Seguir siempre el mismo orden y comprobar cada paso antes de pasar al siguiente nos ahorrará muchos problemas: si algo falla, sabremos exactamente en qué punto ocurrió.
