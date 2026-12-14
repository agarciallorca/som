# La terminal en Linux: bash

## Índice
1. [Primeros pasos](#1-primeros-pasos)
2. [Rutas absolutas y relativas (repaso)](#2-rutas-absolutas-y-relativas-repaso)
3. [Comodines](#3-comodines)
4. [Gestión de archivos y directorios](#4-gestión-de-archivos-y-directorios)
5. [Obtener y mostrar contenido](#5-obtener-y-mostrar-contenido)
6. [Redirecciones](#6-redirecciones)
7. [Tuberías (pipelines)](#7-tuberías-pipelines)
8. [Filtros de texto](#8-filtros-de-texto-wc-sort-cut-y-tr)
9. [Permisos y atributos](#9-permisos-y-atributos)
10. [Usuarios y grupos locales](#10-usuarios-y-grupos-locales)
11. [Procesos](#11-procesos)
12. [Comandos de red básicos](#12-comandos-de-red-básicos)
13. [Ejercicios finales](#13-ejercicios-finales)

Este material te introduce en el uso de la terminal de Linux. Los ejemplos están pensados para Debian y Ubuntu. Cada comando tiene su ficha, con su descripción, su sintaxis y sus opciones más usadas, y cada apartado termina con ejercicios.

## 1. Primeros pasos

Una **terminal** es la ventana en la que escribes comandos; la **shell** es el programa que los interpreta y ejecuta. En Debian y Ubuntu la shell por defecto es **bash**, y es la que usaremos. En Linux todo funciona con **texto**: los comandos reciben y producen líneas de texto.

**Cómo abrirla:** busca *Terminal* en el menú de aplicaciones de tu escritorio.

**El indicador (prompt).** Lo que aparece antes del cursor te da información:

```text
alumno@equipo:~$
```

- `alumno` es el usuario con el que has entrado y `equipo`, el nombre de la máquina.
- `~` es el directorio donde estás; aquí, tu carpeta personal.
- `$` indica que eres un usuario normal. Si ves `#`, eres el administrador (`root`).

**Estructura de un comando.** Un comando se escribe como `comando [opciones] [argumentos]`. Las opciones empiezan por `-` (forma corta, como `-l`) o por `--` (forma larga, como `--help`), y las cortas se pueden juntar: `ls -la` equivale a `ls -l -a`.

**Linux distingue mayúsculas de minúsculas:** `Notas.txt` y `notas.txt` son archivos distintos, y `LS` no es un comando.

**Trucos que te ahorrarán tiempo:**

- `Tab` autocompleta comandos, archivos y carpetas; si lo pulsas dos veces, muestra las opciones posibles.
- Flecha arriba recupera los comandos anteriores, y `history` los lista todos.
- `Ctrl + C` cancela el comando que se está ejecutando y `clear` limpia la pantalla.
- **Ayuda:** `man comando` abre el manual y `comando --help` muestra un resumen.

#### `man`

Muestra el manual de un comando: qué hace, su sintaxis y todas sus opciones.

**Sintaxis:** `man [sección] comando`

**Opciones más usadas:**

- `-k palabra`: busca entre los manuales por una palabra clave, útil cuando no recuerdas el nombre del comando.

**Dentro del manual:**

- `Espacio` y `b`: avanzan y retroceden una página.
- `/texto`: busca ese texto; `n` salta a la siguiente coincidencia.
- `q`: sale.

```bash
man ls
ls --help
man -k copy
```

#### `sudo`

Ejecuta un comando con privilegios de administrador. Te pide tu contraseña, y al escribirla no se ve nada en pantalla.

**Sintaxis:** `sudo [opciones] comando`

**Opciones más usadas:**

- `-u usuario`: ejecuta el comando como ese usuario, en lugar de como `root`.
- `-i`: abre una shell de administrador.
- `-l`: muestra qué comandos tienes permitido ejecutar con `sudo`.

```bash
sudo whoami
sudo ls /root
```

En Debian, si durante la instalación se puso contraseña a `root`, es posible que tu usuario no pueda usar `sudo`. En ese caso se cambia a administrador con `su -`, que verás en el apartado de usuarios.

### Ejercicios

1. Abre una terminal e identifica en el indicador tu usuario, el nombre del equipo y el directorio actual.
2. Ejecuta `ls --help` y `man ls`. Busca la opción que muestra los tamaños en un formato fácil de leer.
3. Escribe `ls /et` y pulsa `Tab`. Después escribe `ls /` y pulsa `Tab` dos veces. ¿Qué ocurre en cada caso?
4. Escribe `LS`. ¿Qué mensaje obtienes y por qué?
5. Ejecuta `sudo whoami`. ¿Qué respuesta obtienes y qué indica?

## 2. Rutas absolutas y relativas (repaso)

En Linux no hay unidades como `C:`. Todo el sistema de archivos cuelga de un único árbol cuya raíz es `/`. Los discos y las memorias USB se **montan** en alguna carpeta de ese árbol, normalmente bajo `/media` o `/mnt`.

Algunas carpetas que conviene conocer:

| Carpeta | Contenido |
| --- | --- |
| `/` | La raíz del sistema de archivos |
| `/home` | Las carpetas personales de los usuarios, como `/home/alumno` |
| `/root` | La carpeta personal del administrador |
| `/etc` | Los archivos de configuración del sistema |
| `/tmp` | Archivos temporales |
| `/mnt` y `/media` | Dispositivos montados |
| `/dev` | Dispositivos: discos, terminales... |
| `/var` | Datos que cambian, como los registros de `/var/log` |

- Una **ruta absoluta** empieza por `/` y vale desde cualquier sitio: `/home/alumno/clase/notas.txt`.
- Una **ruta relativa** parte del directorio actual.

El separador es la barra normal `/`. Símbolos útiles:

| Símbolo | Significado |
| --- | --- |
| `.` | El directorio actual |
| `..` | El directorio superior (el «padre») |
| `/` | La raíz del sistema |
| `~` | Tu carpeta personal, como `/home/alumno` |
| `-` | Con `cd`, vuelve al directorio anterior |

Tomemos este árbol como ejemplo:

```text
/home/alumno/clase
├── apuntes
│   ├── tema1.txt
│   └── tema2.txt
├── practicas
│   └── p1.odt
└── notas.txt
```

Si estamos en `/home/alumno/clase/apuntes`, para llegar a `notas.txt`:

- Absoluta: `/home/alumno/clase/notas.txt`
- Relativa: `../notas.txt` (subo un nivel y ahí está)

Y para llegar a `p1.odt`: `../practicas/p1.odt`.

**Espacios en los nombres.** Si un nombre lleva espacios, hay que ponerlo entre comillas o escribir una barra invertida antes de cada espacio. Si no, la shell cree que cada palabra es un argumento distinto:

```bash
cd "Mis documentos"
cd Mis\ documentos
```

#### `pwd`

Muestra el directorio actual como una ruta absoluta.

**Sintaxis:** `pwd`

No tiene opciones de uso habitual.

#### `cd`

Cambia el directorio actual.

**Sintaxis:** `cd [ruta]`

**Valores más usados:**

- Sin argumentos: vuelve a tu carpeta personal.
- `..`: sube a la carpeta superior.
- `~`: tu carpeta personal, también `~/clase` para una carpeta dentro de ella.
- `-`: vuelve al directorio en el que estabas antes.
- `/`: va a la raíz del sistema.

```bash
pwd
cd /home/alumno/clase/apuntes
cd ../practicas
cd ~
cd -
```

### Ejercicios

Usa el árbol de `/home/alumno/clase` de este apartado.

1. Estás en `/home/alumno/clase/practicas`. Escribe la ruta absoluta y la ruta relativa de `tema2.txt`.
2. Estás en `/home/alumno/clase/apuntes`. ¿Dónde acabas si escribes `cd ../..`? ¿Y si escribes `cd ../practicas`?
3. ¿Qué dos comandos distintos te llevan a tu carpeta personal desde cualquier sitio?
4. Estás en `/etc` y escribes `cd /var/log` y luego `cd -`. ¿Dónde estás ahora? ¿Y si escribes `cd -` otra vez?
5. Quieres entrar en una carpeta que se llama `Apuntes de clase`. Escribe el comando de dos formas distintas.

## 3. Comodines

Los **comodines** permiten referirse a varios archivos a la vez sin escribir cada nombre. En Linux es la propia **shell** quien los sustituye por los nombres que coinciden **antes** de ejecutar el comando. Puedes comprobarlo con `echo`, que se limita a mostrar lo que recibe:

```bash
echo *.txt
```

Ese comando no busca nada: la shell lo convierte en algo como `echo tema1.txt tema2.txt notas.txt`.

| Comodín | Significado | Ejemplo |
| --- | --- | --- |
| `*` | Cualquier cantidad de caracteres (incluso ninguno) | `*.txt` → todos los `.txt` |
| `?` | Exactamente un carácter | `tema?.txt` → `tema1.txt`, `temaA.txt`... |
| `[ ]` | Un carácter de entre los indicados o del rango | `tema[12].txt`, `tema[a-c].txt` |
| `[! ]` | Un carácter que **no** esté entre los indicados | `tema[!1].txt` → `tema2.txt`, `temaA.txt`... |

**Los archivos ocultos** (los que empiezan por un punto) no los incluye `*`. Para verlos hay que indicarlo, por ejemplo con `ls -a`.

Ejemplos, en la carpeta `apuntes`:

```bash
ls *.txt
ls tema?.txt
ls tema[12].txt
ls t*
```

Los comodines se pueden usar con casi cualquier comando: copiar, mover, borrar... Por eso hay que ser prudente: `rm *` borra **todo** lo que hay en la carpeta actual. Una buena costumbre es probar el patrón primero con `ls` o con `echo`, y borrar solo cuando veas que coincide únicamente con lo que quieres.

### Ejercicios

Imagina que la carpeta `apuntes` contiene estos archivos: `tema1.txt`, `tema2.txt`, `tema10.txt`, `tema1.odt`, `notas.txt` y `resumen_tema1.txt`.

1. ¿Qué archivos coinciden con `tema?.txt`? ¿Y con `tema*.txt`?
2. ¿Y con `*tema1*`? ¿Y con `tema[12].*`? ¿Y con `tema[!1].txt`?
3. Escribe un patrón que seleccione solo los `.txt` cuyo nombre empieza por `tema`.
4. Escribe el comando que lista solo esos archivos.
5. ¿Qué mostrará `echo *.odt`? ¿Y `echo *.pdf` si no hay ningún `.pdf`?

## 4. Gestión de archivos y directorios

### Listar

#### `ls`

Lista el contenido de un directorio.

**Sintaxis:** `ls [opciones] [ruta]`

**Opciones más usadas:**

- `-l`: formato largo, con permisos, propietario, tamaño y fecha de cada elemento.
- `-a`: incluye los archivos ocultos (los que empiezan por punto).
- `-h`: junto con `-l`, muestra los tamaños en un formato legible (KB, MB...).
- `-R`: entra también en las subcarpetas.
- `-t` y `-S`: ordenan por fecha y por tamaño, respectivamente. Con `-r` se invierte el orden.

```bash
ls
ls -l
ls -la
ls -lh /etc
ls -R clase
ls -lS /etc
```

### Comprobar si existe un archivo o carpeta

Antes de copiar, borrar o crear algo, a veces conviene comprobar si ya existe.

#### `test`

Evalúa una condición sobre un archivo o carpeta. No escribe nada en pantalla: el resultado se guarda en una variable especial, `$?`, que vale `0` si la condición es cierta y otro número si es falsa. También se puede escribir entre corchetes, con un espacio después de `[` y antes de `]`.

**Sintaxis:** `test condición ruta` o `[ condición ruta ]`

**Condiciones más usadas:**

- `-e`: la ruta existe.
- `-f`: existe y es un archivo normal.
- `-d`: existe y es una carpeta.
- `-r`: existe y se puede leer.

Para actuar según el resultado se usan `&&` (ejecuta el comando siguiente solo si el anterior ha ido bien) y `||` (solo si ha ido mal):

```bash
test -e notas.txt && echo "El archivo existe"
test -d apuntes && echo "apuntes es una carpeta"
[ -f practicas ] || echo "practicas no es un archivo"
echo $?
```

### Crear

#### `mkdir`

Crea una o varias carpetas.

**Sintaxis:** `mkdir [opciones] carpeta ...`

**Opciones más usadas:**

- `-p`: crea también las carpetas intermedias que falten, y no da error si la carpeta ya existe.
- `-v`: muestra cada carpeta que crea.

#### `touch`

Crea un archivo vacío. Si el archivo ya existe, no lo modifica: solo actualiza su fecha de modificación.

**Sintaxis:** `touch archivo ...`

No tiene opciones de uso habitual. Se pueden indicar varios archivos a la vez.

```bash
mkdir pruebas
mkdir -p proyecto/docs/imagenes
touch vacio.txt
touch tema1.txt tema2.txt tema3.txt
```

### Copiar, mover y renombrar

#### `cp`

Copia archivos y carpetas.

**Sintaxis:** `cp [opciones] origen ... destino`

**Opciones más usadas:**

- `-r`: copia carpetas con todo su contenido. Sin esta opción, `cp` se niega a copiar una carpeta.
- `-i`: pregunta antes de sobrescribir un archivo existente.
- `-v`: muestra lo que va copiando.
- `-u`: copia solo si el origen es más nuevo que el destino o no existe.

#### `mv`

Mueve archivos y carpetas. También sirve para **renombrar**, porque cambiar el nombre es lo mismo que mover a otro nombre.

**Sintaxis:** `mv [opciones] origen ... destino`

**Opciones más usadas:**

- `-i`: pregunta antes de sobrescribir.
- `-n`: no sobrescribe nunca.
- `-v`: muestra lo que va moviendo.

```bash
cp notas.txt copia.txt
cp *.txt practicas/
cp -r apuntes backup
mv notas.txt practicas/
mv copia.txt copia_vieja.txt
```

Cuando el destino de `cp` o `mv` es una carpeta que existe, el archivo se copia o se mueve dentro de ella. Si no existe, el destino es el nombre nuevo.

### Borrar

#### `rm`

Borra archivos y, con `-r`, carpetas.

**Sintaxis:** `rm [opciones] ruta ...`

**Opciones más usadas:**

- `-r`: borra carpetas con todo su contenido.
- `-i`: pide confirmación antes de borrar cada elemento.
- `-f`: no pregunta y no da error si algo no existe.
- `-v`: muestra lo que va borrando.

#### `rmdir`

Borra carpetas, pero solo si están vacías.

**Sintaxis:** `rmdir carpeta ...`

```bash
rm copia_vieja.txt
rm -i *.tmp
rmdir pruebas
rm -r backup
```

> **Cuidado:** en la terminal no hay papelera. Lo que se borra con `rm` **no se puede recuperar**, y `rm -rf` borra sin preguntar nada. Antes de borrar con comodines, comprueba qué archivos coinciden con `ls` o con `echo`, igual que harías con una simulación.

### Buscar archivos

#### `find`

Busca archivos y carpetas dentro de un directorio y de todas sus subcarpetas, según su nombre, tipo, tamaño o fecha.

**Sintaxis:** `find [ruta] [criterios] [acción]`

**Opciones más usadas:**

- `-name "patrón"`: busca por nombre. El patrón va entre comillas para que lo interprete `find` y no la shell. `-iname` no distingue mayúsculas.
- `-type f` o `-type d`: solo archivos o solo carpetas.
- `-size +1M`: archivos de más de 1 MB (`-size -1M` para los más pequeños).
- `-mtime -7`: modificados en los últimos 7 días.
- `-maxdepth n`: no baja más de `n` niveles de subcarpetas.
- `-delete`: borra lo que encuentra. Úsalo solo después de comprobar con el mismo comando, sin `-delete`, qué va a borrar.

```bash
find . -name "*.txt"
find /home/alumno -type d -name "apuntes"
find /etc -maxdepth 1 -iname "*.conf"
find . -type f -size +1M
```

### Espacio en disco

#### `df`

Muestra el espacio total, usado y libre de los sistemas de archivos montados. Su nombre viene de *disk free*. Las columnas son el dispositivo, el tamaño, lo usado, lo disponible, el porcentaje de uso y el punto donde está montado.

**Sintaxis:** `df [opciones] [ruta]`

**Opciones más usadas:**

- `-h`: muestra los tamaños en un formato legible (KB, MB, GB...).
- `-T`: añade el tipo de sistema de archivos, como `ext4`.
- `ruta`: muestra solo el sistema de archivos que contiene esa ruta.

#### `du`

Calcula cuánto espacio ocupa un archivo o una carpeta con todo su contenido. Su nombre viene de *disk usage*. Mientras que `df` mira el sistema de archivos completo, `du` mide carpetas concretas.

**Sintaxis:** `du [opciones] [ruta ...]`

**Opciones más usadas:**

- `-h`: muestra los tamaños en un formato legible.
- `-s`: muestra solo el total de cada ruta, sin desglosar las subcarpetas.
- `-a`: incluye también los archivos; por defecto, solo se muestran carpetas.
- `--max-depth=n`: limita el desglose a `n` niveles de subcarpetas.

```bash
df
df -h
df -hT
df -h ~
du -sh ~
du -h --max-depth=1 /var
du -ah clase
```

En carpetas que no puedes leer, `du` muestra errores de permiso. Es normal, y se pueden ocultar con la redirección `2> /dev/null` que verás en el apartado 6.

### Ejercicios

Trabaja en tu carpeta personal.

1. Crea la estructura `clase/apuntes` y `clase/practicas` con un único comando y, dentro de `apuntes`, los archivos `tema1.txt`, `tema2.txt` y `tema3.txt`.
2. Lista con detalle y con tamaños legibles el contenido de `clase`, y después lista de forma recursiva toda la estructura.
3. Copia `tema1.txt` y `tema2.txt` a `practicas` con un único comando que use un comodín con corchetes.
4. Renombra `tema3.txt` como `tema3_borrador.txt` y muévelo a `practicas`, todo en un solo comando.
5. Con `test`, comprueba que `practicas/tema3_borrador.txt` existe y que `apuntes/tema3.txt` ya no.
6. Copia toda la carpeta `apuntes` con el nombre `apuntes_copia`. Antes de borrarla, mira con `ls` qué contiene; después bórrala con `rm`.
7. Con `find`, localiza todos los archivos `.txt` que hay dentro de `clase`.
8. Averigua con `df -h` cuánto espacio libre queda en la partición donde está tu carpeta personal.
9. Mide con `du -sh` el tamaño de la carpeta `clase` y el de tu carpeta personal completa.
10. Muestra el desglose por subcarpetas de `/var`, solo un nivel y con tamaños legibles. Puede que veas errores de permiso en algunas carpetas.

## 5. Obtener y mostrar contenido

### Leer el contenido de un archivo

#### `cat`

Muestra el contenido de uno o varios archivos de texto. Si le das varios, los escribe uno detrás de otro.

**Sintaxis:** `cat [opciones] archivo ...`

**Opciones más usadas:**

- `-n`: numera todas las líneas.

#### `less`

Muestra un archivo página a página, y permite moverse por él y buscar.

**Sintaxis:** `less archivo`

**Teclas durante la lectura:**

- `Espacio` y `b`: avanzan y retroceden una página.
- `/texto`: busca ese texto; `n` salta a la siguiente coincidencia.
- `q`: sale.

#### `head` y `tail`

`head` muestra el **principio** de un archivo y `tail`, el **final**. Por defecto muestran 10 líneas.

**Sintaxis:** `head [opciones] archivo` y `tail [opciones] archivo`

**Opciones más usadas:**

- `-n número`: cuántas líneas mostrar. Se puede escribir también `-5`.
- `-f` (solo `tail`): sigue mostrando las líneas nuevas que se añadan al archivo; sirve para ver un registro en directo. Se sale con `Ctrl + C`.

```bash
cat /etc/os-release
cat -n notas.txt
less /etc/services
head -n 3 /etc/passwd
tail -n 3 /etc/passwd
```

### Escribir texto

#### `echo`

Muestra un texto en pantalla. Combinado con redirecciones, lo escribe en un archivo.

**Sintaxis:** `echo [opciones] texto`

**Opciones más usadas:**

- `-n`: no añade el salto de línea al final.

```bash
echo Hola clase
echo "Hoy es $(date)"
echo $HOME
```

La shell sustituye `$HOME` por su valor, la ruta de tu carpeta personal, y `$(comando)` por lo que escribe ese comando.

#### `nano`

Editor de texto sencillo que funciona dentro de la terminal. Sirve para crear y modificar archivos de varias líneas.

**Sintaxis:** `nano archivo`

**Teclas más usadas** (aparecen indicadas en la parte inferior de la pantalla; `^` significa la tecla `Ctrl`):

- `Ctrl + O`: guarda el archivo (confirma el nombre con `Enter`).
- `Ctrl + X`: sale del editor.
- `Ctrl + W`: busca un texto.

### Buscar texto dentro de archivos

#### `grep`

Busca un texto en uno o varios archivos, o en la salida de otro comando, y muestra las líneas que lo contienen.

**Sintaxis:** `grep [opciones] "texto" [archivo ...]`

**Opciones más usadas:**

- `-i`: no distingue mayúsculas de minúsculas.
- `-n`: muestra el número de cada línea encontrada.
- `-c`: no muestra las líneas, solo cuántas coinciden.
- `-v`: muestra las líneas que **no** contienen el texto.
- `-r`: busca en todos los archivos de una carpeta y sus subcarpetas.

```bash
grep "root" /etc/passwd
grep -in "error" notas.txt
grep -c "bash" /etc/passwd
grep -rn "hola" clase
```

### Ver la estructura de carpetas

#### `tree`

Dibuja el árbol de carpetas a partir de una ruta. Puede que no venga instalado; en Debian y Ubuntu se instala con `sudo apt install tree`.

**Sintaxis:** `tree [opciones] [ruta]`

**Opciones más usadas:**

- `-a`: incluye los archivos ocultos.
- `-d`: muestra solo las carpetas.
- `-L n`: limita la profundidad a `n` niveles.

```bash
tree clase
tree -L 1 /etc
```

### Ejercicios

1. Crea con `nano` el archivo `lista.txt` con tres líneas de texto y muéstralo después con `cat -n`.
2. Muestra solo las dos primeras líneas de `lista.txt` y, con otro comando, solo las dos últimas.
3. Busca en `lista.txt` una de las palabras que escribiste, mostrando el número de línea. Repite la búsqueda escribiendo la palabra con otras mayúsculas y la opción que las ignora.
4. Muestra con `tree` la estructura de la carpeta `clase`; instala el comando si hace falta.
5. Muestra el contenido de `/etc/os-release` con `cat` y el de `/etc/services` con `less`. En `less`, busca la palabra `ssh` y sal.

## 6. Redirecciones

Todo comando tiene una **entrada estándar** (por defecto, el teclado), una **salida estándar** (por defecto, la pantalla) y una **salida de errores** (también la pantalla). Una **redirección** cambia alguno de esos destinos: por ejemplo, guardar el resultado en un archivo en lugar de mostrarlo.

| Operador | Qué hace | Ejemplo |
| --- | --- | --- |
| `>` | Guarda la salida normal en un archivo y **sobrescribe** lo que hubiera | `ls > listado.txt` |
| `>>` | **Añade** la salida normal al final del archivo | `ls >> listado.txt` |
| `2>` | Guarda los errores en un archivo | `ls /noexiste 2> errores.txt` |
| `2>>` | Añade los errores al final del archivo | `ls /noexiste 2>> errores.txt` |
| `2>&1` | Envía los errores al mismo sitio que la salida normal | `ls /noexiste > todo.txt 2>&1` |
| `&>` | Guarda salida normal y errores en el mismo archivo (atajo de bash) | `ls /noexiste &> todo.txt` |
| `<` | Usa un archivo como entrada | `tr a-z A-Z < nombres.txt` |

El número que precede al símbolo indica de qué salida se trata: `1` es la salida normal (se puede omitir) y `2`, la de errores.

> **Cuidado:** `>` sobrescribe el archivo sin avisar. Si no quieres perder lo que ya contiene, usa `>>`.

### Guardar la salida en un archivo

```bash
ls > listado.txt
ls >> listado.txt
ls /noexiste 2> errores.txt
ls clase /noexiste > todo.txt 2>&1
```

La primera línea crea `listado.txt` con el contenido de la carpeta y la segunda le añade el mismo listado al final. En las dos últimas, la primera guarda solo el error en `errores.txt` y la segunda guarda juntos el listado de `clase` y el error de la carpeta que no existe.

### Dar un archivo como entrada

Con `<`, un comando lee sus datos de un archivo en lugar del teclado. Casi todos los comandos admiten directamente el nombre del archivo (por ejemplo, sort nombres.txt) y no la necesitan, pero es imprescindible con los que no lo admiten, como `tr`, que verás más adelante.

```bash
tr a-z A-Z < nombres.txt
```

Aquí `tr` convierte a mayúsculas el contenido de `nombres.txt`. Si escribieras `tr a-z A-Z nombres.txt`, daría error, porque `tr` no admite nombres de archivo.

### Descartar la salida

Linux tiene un archivo especial, `/dev/null`, que descarta todo lo que se le envía. Sirve para no ver ni guardar lo que muestra un comando:

```bash
ls /etc > /dev/null
ls /noexiste 2> /dev/null
```

### Ejercicios

1. Guarda en `listado.txt` el listado de `clase` y añade después el de `apuntes`, sin borrar lo anterior.
2. Ejecuta `ls clase /noexiste`. Guarda en `todo.txt` lo que lista y el error, y después guarda solo el error en `errores.txt`.
3. ¿Qué contendrá `f.txt` después de ejecutar estas tres líneas, una tras otra: `echo uno > f.txt`, `echo dos >> f.txt` y `echo tres > f.txt`?
4. Escribe cómo darías el archivo `nombres.txt` como entrada a tr a-z A-Z, que convierte el texto a mayúsculas y que estudiarás más adelante. ¿Por qué no sirve escribir tr a-z A-Z nombres.txt?
5. Ejecuta `ls /etc > /dev/null` y después `ls /noexiste > /dev/null`. ¿Qué ves en cada caso y por qué?

## 7. Tuberías (pipelines)

Una **tubería** conecta comandos en cadena: la salida de uno pasa directamente como entrada del siguiente, sin archivos intermedios. Se escribe con el símbolo `|` y se pueden encadenar todos los comandos que haga falta.

**Sintaxis:** `comando1 | comando2 | comando3`

En Linux, por la tubería viaja siempre **texto**, línea a línea. Los comandos del sistema están pensados para leer texto, transformarlo y escribirlo, y por eso encajan unos con otros como piezas. Esa es la gran idea de la terminal de Linux: comandos sencillos que hacen una sola cosa y se combinan entre sí.

> No confundas `|` con `>`: la tubería envía el resultado a **otro comando**, y la redirección lo envía a **un archivo**.

#### `tee`

Lee de la tubería y escribe lo que recibe en pantalla **y** en un archivo a la vez. Es útil cuando quieres ver un resultado y, además, guardarlo.

**Sintaxis:** `comando | tee [opciones] archivo`

**Opciones más usadas:**

- `-a`: añade al final del archivo en lugar de sobrescribirlo.

### Ejemplos

```bash
ls -l /etc | less
cat /etc/passwd | grep bash
cat /etc/passwd | head -n 5 | tail -n 2
ls /etc | grep conf | tee confs.txt
```

La primera línea lee el listado por páginas. La segunda filtra las líneas que contienen `bash`. La tercera se queda con las cinco primeras líneas y, de ellas, con las dos últimas, es decir, las líneas 4 y 5. La cuarta muestra los nombres de `/etc` que contienen «conf» y los guarda además en `confs.txt`.

Una tubería y una redirección se pueden combinar: la tubería procesa el resultado y la redirección lo guarda al final.

```bash
ls /etc | grep conf > confs.txt
```

### Ejercicios

1. Muestra solo las líneas 4 y 5 de `/etc/passwd` usando `head` y `tail` en una tubería.
2. Muestra el listado de `/etc` por páginas.
3. Muestra en pantalla los nombres de `/etc` que contienen `conf` y guárdalos a la vez en `confs.txt`.
4. Guarda en `shells.txt` las líneas de `/etc/passwd` que contienen `bash`, sin mostrarlas en pantalla.
5. Explica con tus palabras la diferencia entre `|` y `>`, y pon un ejemplo de cada uno.

## 8. Filtros de texto: wc, sort, cut y tr

Un **filtro** es un comando que lee texto (de un archivo o de la tubería), lo transforma y escribe el resultado. Los cuatro que ves aquí son sencillos, y su verdadera utilidad aparece al combinarlos con tuberías.

Para los ejemplos usaremos este archivo, `alumnos.txt`, con tres campos separados por dos puntos: nombre, nota y ciudad. Créalo con `nano`:

```text
Ana:7:Valencia
Luis:10:Alicante
Marta:5:Castellón
Pablo:8:Valencia
Eva:10:Alicante
```

#### `wc`

Cuenta las líneas, las palabras y los bytes de un archivo (su nombre viene de *word count*).

**Sintaxis:** `wc [opciones] [archivo ...]`

**Opciones más usadas:**

- `-l`: cuenta solo las líneas.
- `-w`: cuenta solo las palabras.
- `-c`: cuenta solo los bytes.
- `-m`: cuenta solo los caracteres, que no es lo mismo que los bytes cuando hay letras con tilde.

Sin opciones muestra los tres números seguidos y el nombre del archivo. Si lee de una tubería, no hay nombre de archivo y solo aparece el número.

```bash
wc alumnos.txt
wc -l alumnos.txt
ls /etc | wc -l
```

La última línea cuenta cuántos elementos hay en `/etc`: `ls` escribe uno por línea y `wc -l` cuenta las líneas.

#### `sort`

Ordena las líneas de un texto.

**Sintaxis:** `sort [opciones] [archivo]`

**Opciones más usadas:**

- `-r`: orden inverso.
- `-n`: ordena como **números** y no como texto. Sin esta opción, `10` se coloca antes que `5`, porque compara carácter a carácter y `1` va antes que `5`.
- `-u`: elimina las líneas repetidas.
- `-t carácter`: indica el separador de campos.
- `-k n`: ordena por el campo número `n` en lugar de por toda la línea. Se usa junto con `-t`.

```bash
sort alumnos.txt
sort -r alumnos.txt
sort -t: -k2 alumnos.txt
sort -t: -k2 -n alumnos.txt
sort -t: -k2 -nr alumnos.txt
```

Las dos últimas líneas ordenan por la nota (el campo 2) como número, de menor a mayor y de mayor a menor. La tercera, que no usa `-n`, ordena la nota como texto, y por eso `10` queda antes que `5`.

#### `cut`

Extrae columnas de cada línea de un texto.

**Sintaxis:** `cut -d delimitador -f campos [archivo]` o `cut -c posiciones [archivo]`

**Opciones más usadas:**

- `-d carácter`: el delimitador que separa los campos. Si no se indica, `cut` usa el tabulador.
- `-f campos`: qué campos mostrar, contados desde 1: `-f1` uno solo, `-f1,3` el primero y el tercero, `-f2-` del segundo en adelante.
- `-c posiciones`: en lugar de campos, extrae caracteres por su posición, por ejemplo `-c1-3` para los tres primeros.

```bash
cut -d: -f1 alumnos.txt
cut -d: -f1,3 alumnos.txt
cut -c1-3 alumnos.txt
cut -d: -f1 /etc/passwd
```

La última línea muestra los nombres de todos los usuarios del sistema, que son el primer campo de `/etc/passwd`.

#### `tr`

Sustituye o borra caracteres sueltos (su nombre viene de *translate*). Tiene una particularidad: **no admite nombres de archivo**, solo lee de la entrada estándar. Por eso se usa con una tubería o con la redirección `<`.

**Sintaxis:** `tr [opciones] conjunto1 [conjunto2]`

Sin opciones, cada carácter de `conjunto1` se cambia por el que ocupa su misma posición en `conjunto2`. Los conjuntos pueden ser listas de caracteres, rangos como `a-z` o clases como `[:upper:]`.

**Opciones más usadas:**

- `-d`: borra los caracteres de `conjunto1`, y no hace falta `conjunto2`.
- `-s`: si un carácter de `conjunto1` aparece repetido seguido, lo deja una sola vez.

```bash
echo "hola mundo" | tr a-z A-Z
tr a-z A-Z < alumnos.txt
tr ':' ';' < alumnos.txt
tr -d ':' < alumnos.txt
echo "a    b     c" | tr -s ' '
```

Los ejemplos pasan el texto a mayúsculas, cambian los dos puntos por puntos y coma, quitan los dos puntos y reducen los espacios repetidos a uno. `tr` trabaja con caracteres sueltos de un byte, así que no convierte letras como `é` o `ñ`.

### Combinar filtros

Lo más potente es encadenarlos. Cada comando hace un paso:

```bash
cut -d: -f3 alumnos.txt | sort -u
cut -d: -f3 alumnos.txt | sort -u | wc -l
sort -t: -k2 -nr alumnos.txt | head -n 3 | cut -d: -f1
cut -d: -f1 alumnos.txt | tr a-z A-Z
cut -d: -f7 /etc/passwd | sort -u
```

La primera muestra las ciudades sin repetir; la segunda cuenta cuántas hay distintas. La tercera ordena por nota de mayor a menor, se queda con las tres primeras líneas y muestra solo los nombres. La cuarta muestra los nombres en mayúsculas y la quinta, los intérpretes de órdenes distintos que usan los usuarios del sistema.

### Ejercicios

Crea antes `alumnos.txt` con `nano`.

1. ¿Cuántas líneas, palabras y bytes tiene `alumnos.txt`? ¿Cómo muestras solo el número de líneas?
2. Ordena `alumnos.txt` alfabéticamente y también en orden inverso.
3. Ordénalo por nota de mayor a menor. ¿Qué pasa con las notas `10` si olvidas la opción `-n`?
4. Muestra solo los nombres y, con otro comando, el nombre y la ciudad de cada alumno.
5. Averigua cuántas ciudades distintas hay, combinando `cut`, `sort` y `wc`.
6. Muestra los nombres en mayúsculas.
7. Cambia los dos puntos por comas y guarda el resultado en `alumnos.csv`.
8. Con `/etc/passwd`: muestra los distintos intérpretes de órdenes que aparecen, sin repetir, y cuenta cuántos usuarios hay.

## 9. Permisos y atributos

Cada archivo y carpeta tiene un **propietario** (un usuario), un **grupo** y unos **permisos** para tres clases de personas: el propietario (`u`, de *user*), el grupo (`g`) y todos los demás (`o`, de *others*). Los permisos se ven con `ls -l`:

```text
-rwxr-xr-- 1 ana alumnos 1204 dic 10 12:30 informe.sh
```

- El primer carácter es el tipo: `-` archivo, `d` carpeta, `l` enlace.
- Los nueve siguientes son tres grupos de tres: `rwx` para el propietario, `r-x` para el grupo y `r--` para los demás. Un guion significa que ese permiso no está concedido.
- Después vienen el número de enlaces, el propietario (`ana`), el grupo (`alumnos`), el tamaño, la fecha y el nombre.

Cada permiso significa algo distinto en un archivo y en una carpeta:

| Permiso | En un archivo | En una carpeta |
| --- | --- | --- |
| `r` (leer) | Ver su contenido | Listar lo que contiene |
| `w` (escribir) | Modificarlo | Crear, borrar y renombrar elementos dentro |
| `x` (ejecutar) | Ejecutarlo como programa | Entrar en ella con `cd` y acceder a lo que contiene |

Los permisos también se pueden escribir con números: `r` vale 4, `w` vale 2 y `x` vale 1, y se suman para cada clase. Así, `rwx` es 7, `rw-` es 6, `r-x` es 5 y `r--` es 4. El modo `754` significa, por tanto, `rwxr-xr--`.

#### `chmod`

Cambia los permisos de un archivo o carpeta. Solo puede hacerlo su propietario o el administrador.

**Sintaxis:** `chmod [opciones] modo ruta ...`

El **modo** se puede indicar de dos formas:

- **Simbólica:** quién (`u`, `g`, `o` o `a` para todos), una operación (`+` añade, `-` quita, `=` fija exactamente) y los permisos (`r`, `w`, `x`). Por ejemplo, `u+x` o `g-w,o-r`.
- **Numérica:** tres cifras, una por clase, como `644` o `755`.

**Opciones más usadas:**

- `-R`: aplica el cambio a una carpeta y a todo su contenido.
- `-v`: muestra lo que cambia.

```bash
chmod u+x script.sh
chmod g-w,o-r notas.txt
chmod a=r notas.txt
chmod 644 notas.txt
chmod 755 script.sh
chmod -R 750 proyecto
```

#### `chown`

Cambia el propietario y, si se quiere, el grupo de un archivo o carpeta. Normalmente requiere `sudo`. El comando `chgrp grupo ruta` cambia solo el grupo.

**Sintaxis:** `chown [opciones] propietario[:grupo] ruta ...`

**Opciones más usadas:**

- `-R`: aplica el cambio a una carpeta y a todo su contenido.

```bash
sudo chown ana notas.txt
sudo chown ana:alumnos notas.txt
sudo chown :alumnos notas.txt
```

### Atributos

Además de los permisos, hay dos formas de «marcar» un archivo.

**Archivos ocultos.** En Linux, un archivo o carpeta es oculto si su nombre empieza por un punto. No aparece en un `ls` normal, pero sí con `ls -a`. Para ocultar algo basta con renombrarlo: `mv notas .notas`.

**Atributos del sistema de archivos.** En sistemas de archivos como ext4, el más habitual en Debian, existen atributos especiales que controlan lo que se puede hacer con un archivo, incluso siendo administrador.

#### `chattr` y `lsattr`

`chattr` activa o desactiva atributos y `lsattr` los muestra. El atributo más útil es `i` (*inmutable*): un archivo inmutable no se puede modificar, borrar ni renombrar, ni siquiera como `root`, hasta que se quite el atributo. Requieren `sudo` para cambiar atributos.

**Sintaxis:** `chattr [+|-]atributos archivo` y `lsattr [archivo]`

**Atributos más usados:**

- `+i` y `-i`: activa y desactiva el atributo inmutable.
- `+a` y `-a`: activa y desactiva «solo añadir»: se puede añadir texto al final del archivo, pero no cambiar lo que ya contiene.

```bash
touch fijo.txt
sudo chattr +i fijo.txt
lsattr fijo.txt
rm fijo.txt
sudo chattr -i fijo.txt
```

El `rm` de ese ejemplo falla con un mensaje de operación no permitida, hasta que se desactiva el atributo.

### Ejercicios

1. Crea `secreto.txt` y muestra sus permisos con `ls -l`. ¿Qué permisos tienen el propietario, el grupo y los demás?
2. Quita a «los demás» todos los permisos con la notación simbólica y comprueba el resultado.
3. Dale al archivo los permisos `640` con la notación numérica. Explica qué significa cada cifra.
4. Crea `hola.sh` con `echo 'echo Hola desde el script' > hola.sh` e intenta ejecutarlo con `./hola.sh`. ¿Qué ocurre? Dale el permiso necesario y ejecútalo de nuevo.
5. Oculta `secreto.txt` renombrándolo, y comprueba con `ls` y con `ls -a` que se comporta como oculto.
6. Crea `fijo.txt`, hazlo inmutable e intenta borrarlo, también con `sudo`. Después quita el atributo y bórralo.
7. ¿Qué permiso necesita una carpeta para que puedas entrar en ella con `cd`?

## 10. Usuarios y grupos locales

Linux es un sistema **multiusuario**. Cada usuario tiene un nombre, un número de identificación (**UID**), un grupo principal, una carpeta personal y un intérprete de órdenes (la shell). El administrador es `root`, y su UID es 0. La información está en archivos de texto:

| Archivo | Contenido |
| --- | --- |
| `/etc/passwd` | Los usuarios: una línea por usuario, con campos separados por `:` (nombre, `x`, UID, GID, comentario, carpeta personal y shell) |
| `/etc/group` | Los grupos y sus miembros |
| `/etc/shadow` | Las contraseñas cifradas; solo puede leerlo `root` |

Puedes consultar esos archivos con los comandos que ya conoces, como `cut -d: -f1 /etc/passwd`. Para **modificarlos** se usan los comandos de esta sección, que requieren `sudo`.

### Saber quién eres

#### `whoami`, `id` y `groups`

`whoami` muestra tu nombre de usuario, `id` muestra tu UID, tu grupo principal y todos tus grupos, y `groups` lista los grupos a los que perteneces.

**Sintaxis:** `whoami`, `id [opciones] [usuario]` y `groups [usuario]`

**Opciones más usadas de `id`:**

- `-u`: muestra solo el UID.
- `-g`: muestra solo el identificador del grupo principal.
- `-G`: muestra los identificadores de todos los grupos.
- `-n`: junto con las anteriores, muestra nombres en lugar de números.

```bash
whoami
id
groups
id -Gn
```

### Usuarios

#### `useradd`

Crea un usuario nuevo.

**Sintaxis:** `sudo useradd [opciones] nombre`

**Opciones más usadas:**

- `-m`: crea su carpeta personal. Sin esta opción, el usuario no tiene `/home/nombre`.
- `-s shell`: el intérprete de órdenes, por ejemplo `-s /bin/bash`.
- `-G grupos`: grupos secundarios a los que añadirlo, separados por comas.
- `-c "texto"`: un comentario, normalmente el nombre completo.

En Debian y Ubuntu existe también `adduser`, que es más cómodo: `sudo adduser nombre` crea el usuario con su carpeta personal y te hace las preguntas necesarias, incluida la contraseña.

#### `passwd`

Cambia la contraseña de un usuario. Sin nombre, cambia la tuya; con `sudo` y un nombre, la de otro usuario. Al escribirla no se ve nada en pantalla.

**Sintaxis:** `passwd [opciones] [usuario]`

**Opciones más usadas:**

- `-l` y `-u`: bloquean y desbloquean la cuenta.
- `-e`: obliga al usuario a cambiar la contraseña la próxima vez que entre.
- `-S`: muestra el estado de la cuenta; una `L` indica que está bloqueada y una `P`, que tiene contraseña.

#### `usermod`

Modifica un usuario que ya existe.

**Sintaxis:** `sudo usermod [opciones] usuario`

**Opciones más usadas:**

- `-aG grupo`: **añade** el usuario a un grupo secundario. La `-a` es imprescindible: sin ella, `-G` sustituye todos sus grupos por el indicado.
- `-s shell`: cambia su intérprete de órdenes.
- `-L` y `-U`: bloquean y desbloquean la cuenta.

#### `userdel`

Elimina un usuario.

**Sintaxis:** `sudo userdel [opciones] usuario`

**Opciones más usadas:**

- `-r`: elimina también su carpeta personal. Sin esta opción, la carpeta se queda en el disco.

### Grupos

Los grupos permiten dar permisos a varios usuarios a la vez.

#### `groupadd`, `groupdel` y `gpasswd`

`groupadd` crea un grupo y `groupdel` lo elimina. Para quitar a un usuario de un grupo, se usa `gpasswd`; para añadirlo se puede usar `usermod -aG` o también `gpasswd`.

**Sintaxis:** `sudo groupadd grupo`, `sudo groupdel grupo` y `sudo gpasswd [opciones] grupo`

**Opciones más usadas de `gpasswd`:**

- `-a usuario`: añade el usuario al grupo.
- `-d usuario`: quita el usuario del grupo.

Un usuario no empieza a notar los grupos nuevos hasta que vuelve a iniciar sesión.

### Consultar y cambiar de usuario

#### `getent`

Consulta las bases de datos del sistema, como las de usuarios y grupos. Muestra lo mismo que `/etc/passwd` y `/etc/group`, pero incluye también los usuarios que no estén en esos archivos, por ejemplo los de una red.

**Sintaxis:** `getent base [nombre]`

```bash
getent passwd alumno
getent group sudo
```

#### `su`

Cambia de usuario dentro de la terminal. Sin nombre, cambia a `root`. Para volver al usuario anterior se escribe `exit`.

**Sintaxis:** `su [opciones] [usuario]`

**Opciones más usadas:**

- `-`: abre una sesión completa del usuario, con su entorno y en su carpeta personal.
- `-c "comando"`: ejecuta un solo comando como ese usuario y vuelve.

### Ejemplos

```bash
sudo useradd -m -s /bin/bash ana
sudo passwd ana
sudo groupadd equipo
sudo usermod -aG equipo ana
id ana
sudo gpasswd -d ana equipo
sudo usermod -L ana
sudo passwd -S ana
su - ana
sudo userdel -r ana
sudo groupdel equipo
```

Esta secuencia crea el usuario `ana` con su contraseña, crea el grupo `equipo` y la añade; comprueba sus grupos, la quita del grupo, bloquea la cuenta y consulta su estado, entra como ella y, por último, elimina el usuario y el grupo.

### Ejercicios

Haz estos ejercicios en una máquina virtual o en un equipo de pruebas.

1. Muestra tu usuario, tu UID y tus grupos con `whoami`, `id` y `groups`. ¿Perteneces al grupo `sudo`?
2. Averigua cuántos usuarios hay en `/etc/passwd` y muestra sus nombres, usando `wc` y `cut`.
3. Crea el usuario `alumno1` con `useradd` y el usuario `alumno2` con `adduser`. Ponle contraseña a `alumno1`.
4. Crea el grupo `estudiantes`, añade a él los dos usuarios y comprueba el resultado con `id` y con `getent group`.
5. Bloquea la cuenta de `alumno2` y comprueba su estado con `passwd -S`.
6. Cambia a `alumno1` con `su -`, comprueba con `whoami` y `pwd` dónde estás y vuelve con `exit`.
7. Limpia lo que has creado: elimina los dos usuarios, con sus carpetas personales, y el grupo.

## 11. Procesos

Un **proceso** es un programa en ejecución. Cada uno tiene un identificador único, el **PID**, y un proceso **padre** que lo ha lanzado. Un proceso puede estar en **primer plano**, si la terminal espera a que termine, o en **segundo plano**, si te devuelve el control mientras sigue ejecutándose. Para practicar de forma segura usaremos `sleep`, que no hace nada: simplemente espera.

#### `sleep`

Espera el número de segundos indicado y termina. Es el proceso ideal para hacer pruebas.

**Sintaxis:** `sleep tiempo`

El tiempo admite un sufijo: `s` segundos (por defecto), `m` minutos, `h` horas.

### Ver procesos

#### `ps`

Muestra una foto de los procesos en ejecución en ese instante. Sin opciones, solo muestra los de tu terminal.

**Sintaxis:** `ps [opciones]`

**Opciones más usadas:**

- `aux`: todos los procesos de todos los usuarios, con el usuario, el consumo de CPU y de memoria y la orden. Esta forma se escribe sin guion.
- `-ef`: todos los procesos en formato completo, con el PID de su padre.
- `-u usuario`: solo los procesos de ese usuario.
- `-p PID`: solo el proceso con ese PID.
- `--sort=-%mem`: ordena de mayor a menor consumo de memoria; con `%cpu` se ordena por CPU.

En la salida de `ps aux`, las columnas más útiles son `USER` (quién lo ejecuta), `PID`, `%CPU`, `%MEM` y `COMMAND` (el programa).

```bash
ps
ps aux
ps -ef
ps -u alumno
ps aux --sort=-%mem | head -n 6
```

La última línea muestra los cinco procesos que más memoria usan; el sexto resultado es la fila de cabecera.

#### `top`

Muestra los procesos en tiempo real, ordenados por defecto por consumo de CPU, junto con un resumen del estado del equipo.

**Sintaxis:** `top [opciones]`

**Opciones más usadas:**

- `-u usuario`: muestra solo los procesos de ese usuario.

**Teclas dentro de `top`:**

- `P` y `M`: ordena por CPU o por memoria.
- `k`: pide un PID y envía una señal para terminar ese proceso.
- `q`: sale.

#### `pgrep`

Busca procesos por su nombre y devuelve sus PID. Es más cómodo que filtrar la salida de `ps`.

**Sintaxis:** `pgrep [opciones] nombre`

**Opciones más usadas:**

- `-l`: muestra también el nombre del proceso junto a su PID.
- `-u usuario`: solo los procesos de ese usuario.
- `-f`: busca en la línea de orden completa, no solo en el nombre.

### Segundo plano

#### `&`, `jobs`, `fg` y `bg`

Si escribes `&` al final de un comando, se ejecuta en segundo plano y recuperas el indicador de inmediato. `jobs` lista las tareas de la terminal, `fg` trae una al primer plano y `bg` hace que una tarea detenida siga ejecutándose en segundo plano.

**Sintaxis:** `comando &`, `jobs [-l]`, `fg [%n]` y `bg [%n]`

**Opciones y valores más usados:**

- `jobs -l`: añade el PID de cada tarea.
- `%n`: el número de tarea que muestra `jobs`; sin él, se usa la última.
- `Ctrl + Z`: detiene el proceso en primer plano y lo deja en pausa; luego se puede reanudar con `bg` o con `fg`.
- `Ctrl + C`: lo cancela.

### Terminar procesos

#### `kill`

Envía una **señal** a un proceso, indicado por su PID. Por defecto la señal pide al proceso que termine de forma ordenada.

**Sintaxis:** `kill [-señal] PID ...`

**Señales más usadas:**

- `-15` (`TERM`): pide que termine, y es la que se usa si no indicas ninguna.
- `-9` (`KILL`): lo fuerza a terminar sin darle opción de cerrar nada. Úsala solo si la anterior no funciona.
- `-l`: lista todas las señales.

#### `pkill` y `killall`

Envían una señal a todos los procesos con un nombre, sin necesidad de conocer su PID.

**Sintaxis:** `pkill [opciones] nombre` y `killall [opciones] nombre`

**Opciones más usadas:**

- `-9`: fuerza la terminación.
- `-u usuario`: afecta solo a los procesos de ese usuario (en `pkill`).

### Ejemplos

```bash
sleep 300 &
jobs
pgrep -l sleep
ps aux | grep sleep
kill 4321
sleep 300 &
sleep 300 &
pkill sleep
```

Primero se lanza un `sleep` en segundo plano y se localiza de dos formas: con `pgrep`, y con `ps` filtrado con `grep` (en este caso aparecerá también la propia línea de `grep`). El número `4321` es un PID de ejemplo, que tendrás que sustituir por el real. Al final se lanzan dos más y se terminan todos de golpe por su nombre.

> Practica solo con procesos propios y de prueba, como `sleep`. Terminar un proceso del sistema puede dejar el equipo inestable.

### Ejercicios

1. Lanza `sleep 300 &`, localiza su PID con `pgrep` y con `ps`, y termínalo con `kill`.
2. Lanza tres `sleep` en segundo plano y termínalos todos con un único comando usando el nombre.
3. Lanza `sleep 300` en primer plano. ¿Puedes escribir otros comandos? Cancélalo con `Ctrl + C`. Repítelo, pero esta vez detenlo con `Ctrl + Z`, pásalo a segundo plano con `bg`, tráelo de nuevo con `fg` y cancélalo.
4. Muestra los cinco procesos que más memoria usan.
5. Abre `top`, ordena por CPU y luego por memoria, y sal.
6. Averigua cuántos procesos hay en ejecución, combinando `ps -e` y `wc -l`. Ten en cuenta la fila de cabecera.

## 12. Comandos de red básicos

Los comandos de red sirven para consultar la configuración de la tarjeta de red, comprobar si otro equipo responde y diagnosticar problemas de conexión. Algunos pueden no estar instalados; en Debian y Ubuntu se instalan con `sudo apt install iputils-ping`.

### Configuración de red

#### `hostname`

Muestra el nombre del equipo.

**Sintaxis:** `hostname [opciones]`

**Opciones más usadas:**

- `-I`: muestra todas las direcciones IP del equipo.

#### `ip`

Muestra y configura las interfaces de red, las direcciones y las rutas. Sustituye a los antiguos `ifconfig` y `route`.

**Sintaxis:** `ip [opciones] objeto [comando]`

**Objetos más usados:**

- `ip addr` (o `ip a`): las direcciones IP de cada interfaz. La línea `inet` da la dirección IPv4 y el prefijo, por ejemplo `192.168.1.20/24`.
- `ip route`: la tabla de rutas. La línea que empieza por `default via` indica la **puerta de enlace**.
- `ip link`: el estado de las interfaces, con su dirección física (MAC).

**Opciones más usadas:**

- `-br`: salida resumida, una línea por interfaz.
- `-4`: muestra solo IPv4.

```bash
hostname
hostname -I
ip addr
ip -br addr
ip -4 addr
ip route
cat /etc/resolv.conf
```

Los servidores DNS que usa el equipo aparecen en las líneas `nameserver` del archivo `/etc/resolv.conf`.

### Comprobar la conectividad

#### `ping`

Envía pequeños paquetes a otro equipo y mide si responde y cuánto tarda. En Linux, el comando **no se detiene solo**: sigue enviando hasta que pulses `Ctrl + C`, y entonces muestra un resumen con los paquetes perdidos.

**Sintaxis:** `ping [opciones] destino`

**Opciones más usadas:**

- `-c número`: envía solo ese número de paquetes y termina.
- `-i segundos`: intervalo entre paquetes.
- `-4`: fuerza el uso de IPv4.

```bash
ping -c 4 8.8.8.8
ping -c 4 www.google.com
ping -c 10 192.168.1.1
```

Si todo va bien, verás líneas de respuesta con el tiempo en milisegundos. Un mensaje como «Destination Host Unreachable» indica que no hay camino hasta el destino, y «Name or service not known», que no se ha podido resolver el nombre. Hay equipos que bloquean el `ping` con el cortafuegos y no responden aunque estén encendidos.

### Resumen

| Tarea | Comando |
| --- | --- |
| Nombre del equipo | `hostname` |
| Direcciones IP | `ip addr` |
| Puerta de enlace | `ip route` |
| Servidores DNS | `cat /etc/resolv.conf` |
| Probar conectividad | `ping -c 4` |

### Ejercicios

1. Averigua la dirección IPv4, el prefijo, la puerta de enlace y el servidor DNS de tu equipo, con `ip addr`, `ip route` y `/etc/resolv.conf`.
2. Muestra con `ip -br addr` un resumen de las interfaces. ¿Cuáles están activas?
3. Haz `ping -c 4` a tu puerta de enlace, a `8.8.8.8` y a `www.google.com`. Si fallara solo el último, ¿qué problema sospecharías y por qué?
4. Guarda en `ping.txt` el resultado de `ping -c 4 8.8.8.8` y muestra con `tail` solo las líneas finales, donde aparece el porcentaje de paquetes perdidos.

## 13. Ejercicios finales

Estos ejercicios combinan varios apartados del material. Hazlos en una carpeta de pruebas. Los que tocan usuarios y permisos, hazlos en una máquina virtual o en un equipo de pruebas.

### Ejercicio 1. Copia de seguridad de documentación

Practica rutas, comodines, gestión de archivos, redirecciones y filtros.

1. Crea la carpeta `proyecto` con las subcarpetas `docs` y `logs`, con un único comando. En `docs` crea `manual.txt`, `guia.txt`, `notas.odt` y `datos.csv`; en `logs`, `enero.log` y `febrero.log`.
2. Escribe una línea de texto en `manual.txt` y otra más larga en `guia.txt`, usando `echo` y redirecciones, para que tengan tamaños distintos.
3. Crea la carpeta `backup` y copia en ella solo los archivos `.txt` de `docs`, usando un comodín.
4. Comprueba con `test` que `backup/manual.txt` existe.
5. Muestra solo el tamaño y el nombre de los archivos de `docs`, ordenados de mayor a menor tamaño. Pista: combina `ls -lS`, `tr -s ' '` para dejar un solo espacio entre columnas y `cut` para quedarte con las columnas 5 y 9.
6. Haz una copia completa de `proyecto` con el nombre `proyecto_copia` y cuenta cuántos archivos tiene, combinando `find` y `wc`.

### Ejercicio 2. Informe de diagnóstico del equipo

Combina redirecciones, tuberías, red, procesos y búsqueda de texto.

1. Crea `diagnostico.txt` con el nombre del equipo, el usuario actual, la configuración de red (`ip addr`) y los 5 procesos que más memoria usan. Usa `>` solo para el primer dato y `>>` para los demás.
2. Busca en el informe las líneas que contienen ` inet  ` (con el espacio final), que son las direcciones IPv4.
3. Añade al final del informe el resultado de `ping -c 2 8.8.8.8`, enviando al archivo también los errores, si los hubiera.
4. Muestra con `tail` solo las 10 últimas líneas del informe.

### Ejercicio 3. Análisis de los usuarios del sistema

Practica `cut`, `sort`, `wc`, `tr` y `grep` sobre `/etc/passwd`.

1. ¿Cuántos usuarios hay registrados?
2. Muestra los nombres de usuario ordenados alfabéticamente.
3. Muestra los intérpretes de órdenes distintos que aparecen, sin repetir, y cuenta cuántos son.
4. ¿Cuántos usuarios tienen `/bin/bash` como intérprete?
5. Muestra cada usuario junto a su carpeta personal, separados por una coma en lugar de por dos puntos.
6. Muestra los tres UID más altos que aparecen en el archivo.
7. Guarda en `usuarios.txt` los nombres de usuario en mayúsculas.

### Ejercicio 4. Carpeta compartida para un equipo de trabajo

Integra usuarios, grupos y permisos. Usa `sudo`.

1. Crea los usuarios `ana`, `luis` y `pedro`, y el grupo `equipo`. Añade a `ana` y a `luis` al grupo, pero no a `pedro`.
2. Crea la carpeta `/srv/compartida` y dentro de ella el archivo `plan.txt`.
3. Haz que el grupo propietario de la carpeta y del archivo sea `equipo`, y que el propietario y el grupo puedan leer y escribir (y entrar en la carpeta) mientras que los demás no tengan ningún permiso.
4. Comprueba que `ana` puede crear un archivo en la carpeta: `sudo -u ana touch /srv/compartida/ana.txt`.
5. Comprueba que `pedro` no puede ni listar la carpeta. ¿Qué mensaje obtienes?
6. Haz `plan.txt` inmutable y comprueba que ni `ana` ni tú, con `sudo`, podéis borrarlo. Después quita el atributo.
7. Limpia todo lo que has creado: archivos, carpeta, usuarios y grupo.

### Ejercicio 5. ¿Qué ocupa el espacio?

Combina el espacio en disco con tuberías y redirecciones.

1. Muestra con `df -h` el espacio de los sistemas de archivos. ¿Qué porcentaje está usado en el que se monta en `/`?
2. Muestra solo el espacio de la partición donde está tu carpeta personal.
3. Mide con `du -sh` el tamaño de tu carpeta personal.
4. Muestra las cinco carpetas de primer nivel de tu carpeta personal que más espacio ocupan, combinando `du`, `sort` y `head`. Pista: usa `du --max-depth=1` sin la opción `-h`, para poder ordenar con `sort -n`, y recuerda que la primera línea será la propia carpeta personal.
5. Guarda en `grandes.txt` los archivos de más de 10 MB que haya en tu carpeta personal, usando `find` y ocultando los errores de permisos.
6. Cuenta cuántos archivos hay en `grandes.txt`.

### Ejercicio 6. Limpieza de archivos temporales

Mezcla comodines, atributos y búsqueda de archivos.

1. Crea una carpeta `temp` con los archivos `a.tmp`, `b.tmp`, `c.log` y `d.txt`.
2. Haz `b.tmp` inmutable.
3. Antes de borrar, comprueba con `ls` qué archivos coinciden con `*.tmp`.
4. Bórralos con `rm`. ¿Qué ocurre con `b.tmp`? Resuélvelo y comprueba que no queda ningún `.tmp`.
5. Comprueba que `c.log` y `d.txt` siguen ahí.
6. Crea de nuevo los `.tmp` y bórralos esta vez con `find`, usando la opción que borra. Antes, ejecuta el mismo `find` sin esa opción para ver qué va a borrar.
