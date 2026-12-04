# Línea de comandos en Windows: CMD y PowerShell

## Índice
1. [Primeros pasos](#1-primeros-pasos)
2. [Rutas absolutas y relativas](#2-rutas-absolutas-y-relativas)
3. [Comodines](#3-comodines)
4. [Gestión de archivos y directorios](#4-gestión-de-archivos-y-directorios)
5. [Obtener y mostrar contenido](#5-obtener-y-mostrar-contenido)
6. [Redirecciones](#6-redirecciones)
7. [Tuberías (pipelines)](#7-tuberías-pipelines)
8. [Permisos y atributos](#8-permisos-y-atributos)
9. [Usuarios y grupos locales](#9-usuarios-y-grupos-locales)
10. [Procesos](#10-procesos)
11. [Comandos de red básicos](#11-comandos-de-red-básicos)
12. [Ejercicios finales](#12-ejercicios-finales)

## 1. Primeros pasos

Windows tiene dos intérpretes de comandos:

- **CMD** (`cmd.exe`): el clásico, heredado de MS-DOS. Comandos cortos y sencillos.
- **PowerShell**: el moderno. Sus comandos se llaman **cmdlets**, tienen forma `Verbo-Sustantivo` (`Get-Process`, `New-Item`...) y lo que se envía de uno a otro son objetos, no solo texto.

En este material trabajaremos sobre todo con **PowerShell**, pero conocerás también el equivalente en CMD, porque te lo encontrarás en equipos antiguos, scripts `.bat` y entornos de recuperación.

Cada bloque de ejemplo lleva encima una etiqueta (**CMD**, **PowerShell** o **CMD y PowerShell**) que indica dónde se escribe ese código. Fíjate siempre en ella antes de copiar un comando.

**Cómo abrirlos:** pulsa `Win + R` y escribe `powershell` o `cmd`. Para tareas de administración, busca el programa en el menú Inicio y elige *Ejecutar como administrador*.

**Trucos que te ahorrarán tiempo:**

- `Tab` autocompleta nombres de comandos, archivos y carpetas.
- Flecha arriba recupera comandos anteriores; `Ctrl + C` cancela el que se está ejecutando.
- `cls` limpia la pantalla (en ambas).
- **Ayuda:** en CMD, `comando /?`; en PowerShell, `Get-Help Comando -Examples`.

#### `Get-Help` (PowerShell)

Muestra la ayuda de un comando: qué hace, su sintaxis y ejemplos. En CMD el equivalente es `comando /?`.

**Sintaxis:** `Get-Help comando [opciones]`

**Opciones más usadas:**

- `-Examples`: muestra solo los ejemplos de uso.
- `-Full`: ayuda completa, con todos los parámetros explicados.
- `-Online`: abre la ayuda en el navegador.

#### `Get-Command` (PowerShell)

Busca comandos por su nombre. Con comodines, te ayuda a encontrar el que necesitas.

**Sintaxis:** `Get-Command patrón [opciones]`

**Opciones más usadas:**

- `-Verb`: filtra por verbo, por ejemplo `Get-Command -Verb Get`.
- `-Noun`: filtra por sustantivo, por ejemplo `Get-Command -Noun Process`.

**PowerShell**

```powershell
Get-Help Get-ChildItem -Examples
Get-Command *process*
```

El segundo comando busca todos los cmdlets que contienen «process» en su nombre. Muy útil cuando no recuerdas cómo se llama algo.

**Alias.** PowerShell incluye alias para que te sea familiar: `dir`, `cd`, `copy`, `del`, `type`, `cls`... funcionan también en PowerShell, pero son atajos de los cmdlets reales (`dir` es en realidad `Get-ChildItem`). Con `Get-Alias dir` puedes ver a qué comando equivale.

### Ejercicios

1. Abre CMD y PowerShell. ¿En qué se diferencia el indicador (el texto que aparece antes del cursor) de cada uno?
2. Con `Get-Alias`, averigua a qué cmdlet corresponden `ls`, `cat` y `ps`.
3. Muestra con `Get-Help` ejemplos de uso de `Get-Process`. Después, consulta en CMD la ayuda de `ipconfig` con `/?`.
4. Escribe `Get-Ch` y pulsa `Tab` varias veces. ¿Qué comandos te va proponiendo?

## 2. Rutas absolutas y relativas (repaso)

- Una **ruta absoluta** empieza desde la unidad: `C:\Clase\notas.txt`. Vale desde cualquier sitio.
- Una **ruta relativa** parte de la carpeta donde estás ahora (el **directorio actual**).

Símbolos útiles:

| Símbolo | Significado |
| --- | --- |
| `.` | La carpeta actual |
| `..` | La carpeta superior (el «padre») |
| `\` | Raíz de la unidad actual (por ejemplo `\Clase`) |
| `~` | Carpeta personal del usuario (solo PowerShell) |

Tomemos como ejemplo este árbol:

```text
C:\Clase
├── Apuntes
│   ├── tema1.txt
│   └── tema2.txt
├── Practicas
│   └── p1.docx
└── notas.txt
```

Si estamos en `C:\Clase\Apuntes`, para llegar a `notas.txt`:

- Absoluta: `C:\Clase\notas.txt`
- Relativa: `..\notas.txt` (subo un nivel y ahí está)

Y para llegar a `p1.docx`: `..\Practicas\p1.docx`.

**Saber dónde estás y moverte:**

| Acción | CMD | PowerShell |
| --- | --- | --- |
| Ver directorio actual | `cd` | `Get-Location` (alias `pwd`) |
| Cambiar de carpeta | `cd ruta` | `Set-Location ruta` (alias `cd`) |
| Cambiar de unidad | `D:` | `D:` |

#### `cd` (CMD)

Cambia el directorio actual. Sin argumentos, muestra cuál es el directorio actual.

**Sintaxis:** `cd [/d] [ruta]`

**Opciones y valores más usados:**

- `/d`: cambia también de unidad, por ejemplo `cd /d D:\Datos`.
- `..`: sube a la carpeta superior.
- `\`: va a la raíz de la unidad actual.

#### `Set-Location` (PowerShell)

Cambia el directorio actual. Su alias es `cd`, así que se escribe igual que en CMD, pero cambia de unidad directamente.

**Sintaxis:** `Set-Location [-Path] ruta`

**Opciones y valores más usados:**

- `-Path`: la ruta de destino (se puede omitir el nombre del parámetro).
- `..` y `~`: carpeta superior y carpeta personal.
- `-LiteralPath`: toma la ruta tal cual, sin interpretar comodines.

#### `Get-Location` (PowerShell)

Muestra el directorio actual. Su alias es `pwd`.

**Sintaxis:** `Get-Location`

No tiene opciones de uso habitual.

**PowerShell**

```powershell
Get-Location
Set-Location C:\Clase\Apuntes
cd ..\Practicas
cd ~
```

En CMD, `cd` no cambia de unidad por sí solo: si estás en `C:` y escribes `cd D:\Datos`, seguirás en `C:`. Hay que escribir primero `D:` o usar `cd /d D:\Datos`. En PowerShell, `cd D:\Datos` sí cambia de unidad directamente.

**Espacios en las rutas.** Si algún nombre lleva espacios, la ruta va entre comillas:

**CMD y PowerShell**

```powershell
cd "C:\Mis Documentos\Apuntes de clase"
```

Si no lo haces, el intérprete cree que cada palabra es un argumento distinto.

### Ejercicios

Usa el árbol de `C:\Clase` de este apartado.

1. Estás en `C:\Clase\Practicas`. Escribe la ruta absoluta y la ruta relativa de `tema2.txt`.
2. Estás en `C:\Clase\Apuntes`. ¿Dónde acabas si escribes `cd ..\..`? ¿Y si escribes `cd ..\Practicas`?
3. ¿Qué comando de PowerShell te lleva a tu carpeta personal desde cualquier sitio?
4. Quieres entrar en `C:\Mis Documentos\Apuntes de clase`. Escribe el comando correcto y explica qué pasaría si no usaras comillas.
5. En CMD estás en `C:\` y quieres ir a `D:\Datos`. Escribe dos formas distintas de hacerlo.

## 3. Comodines

Los **comodines** permiten referirse a varios archivos a la vez sin escribir cada nombre.

| Comodín | Significado | Ejemplo |
| --- | --- | --- |
| `*` | Cualquier cantidad de caracteres (incluso ninguno) | `*.txt` → todos los `.txt` |
| `?` | Exactamente un carácter | `tema?.txt` → `tema1.txt`, `temaA.txt`... |
| `[ ]` | Un carácter de entre los indicados (solo PowerShell) | `tema[12].txt` → `tema1.txt` y `tema2.txt` |

Ejemplos (en la carpeta `C:\Clase\Apuntes`):

**PowerShell**

```powershell
Get-ChildItem *.txt          # todos los .txt
Get-ChildItem tema?.txt      # tema seguido de un solo carácter
Get-ChildItem tema[12].txt   # solo tema1.txt y tema2.txt
Get-ChildItem t*             # todo lo que empiece por t
```

En CMD solo funcionan `*` y `?`:

**CMD**

```cmd
dir *.txt
dir tema?.txt
```

Los comodines se usan con casi cualquier comando de archivos: copiar, mover, borrar... Por eso hay que ser prudente: `del *.*` o `Remove-Item *` borran **todo** lo de la carpeta actual.

### Ejercicios

Imagina que la carpeta `Apuntes` contiene estos archivos: `tema1.txt`, `tema2.txt`, `tema10.txt`, `tema1.docx`, `notas.txt` y `resumen_tema1.txt`.

1. ¿Qué archivos coinciden con `tema?.txt`? ¿Y con `tema*.txt`?
2. ¿Y con `*tema1*`? ¿Y con `tema[12].*`?
3. Escribe un patrón que seleccione solo los `.txt` cuyo nombre empieza por `tema`.
4. Escribe el comando de PowerShell que lista solo esos archivos.

## 4. Gestión de archivos y directorios

### Listar

#### `dir` (CMD)

Lista los archivos y subcarpetas de un directorio, con su fecha y tamaño.

**Sintaxis:** `dir [ruta] [opciones]`

**Opciones más usadas:**

- `/a`: muestra también los archivos ocultos y de sistema.
- `/s`: incluye el contenido de las subcarpetas.
- `/b`: formato simple, solo los nombres.
- `/o:n`: ordena por nombre (`/o:d` por fecha, `/o:s` por tamaño).
- `/p`: hace una pausa en cada pantalla.

**CMD**

```cmd
dir
dir /a
dir /s *.txt
```

#### `Get-ChildItem` (PowerShell)

Lista el contenido de una carpeta. Sus alias son `dir`, `ls` y `gci`. Devuelve objetos con nombre, tamaño, fecha y atributos.

**Sintaxis:** `Get-ChildItem [[-Path] ruta] [-Filter patrón] [opciones]`

**Opciones más usadas:**

- `-Force`: incluye los elementos ocultos y de sistema.
- `-Recurse`: entra también en las subcarpetas.
- `-Filter`: filtra por nombre, por ejemplo `-Filter *.txt`.
- `-File` y `-Directory`: muestra solo archivos o solo carpetas.
- `-Name`: muestra solo los nombres.

**PowerShell**

```powershell
Get-ChildItem
Get-ChildItem -Force
Get-ChildItem -Recurse -Filter *.txt
Get-ChildItem -Directory
```

### Comprobar si existe un archivo o carpeta

Antes de copiar, borrar o crear algo, a veces conviene comprobar si ya existe.

#### `if exist` (CMD)

Ejecuta un comando solo si el archivo o la carpeta existe.

**Sintaxis:** `if [not] exist ruta comando`

**Opciones más usadas:**

- `not`: invierte la condición, de modo que el comando se ejecuta solo si **no** existe.
- Barra final (`\`) en la ruta: para comprobar una carpeta, la ruta termina en `\`, por ejemplo `Pruebas\`.

**CMD**

```cmd
if exist notas.txt echo El archivo existe
if not exist Pruebas\ mkdir Pruebas
```

#### `Test-Path` (PowerShell)

Comprueba si existe una ruta. Devuelve `True` si existe y `False` si no, y ese resultado es el que permite a un script decidir qué hacer.

**Sintaxis:** `Test-Path [-Path] ruta [opciones]`

**Opciones más usadas:**

- `-PathType Leaf`: comprueba que la ruta exista **y sea un archivo**.
- `-PathType Container`: comprueba que la ruta exista **y sea una carpeta**.
- `-Path`: admite comodines, por ejemplo `Test-Path *.txt` dice si hay algún `.txt`.

**PowerShell**

```powershell
Test-Path C:\Clase\notas.txt
Test-Path C:\Clase\Apuntes -PathType Container
Test-Path C:\Clase\*.txt
```

### Crear carpetas y archivos

#### `mkdir` (CMD)

Crea una carpeta (también se escribe `md`). Crea las carpetas intermedias que falten.

**Sintaxis:** `mkdir ruta`

No tiene opciones de uso habitual. Si el nombre lleva espacios, la ruta va entre comillas.

**CMD**

```cmd
mkdir Pruebas
```

#### `New-Item` (PowerShell)

Crea un archivo o una carpeta.

**Sintaxis:** `New-Item [-Path] ruta -ItemType tipo [-Name nombre] [-Value texto]`

**Opciones más usadas:**

- `-ItemType`: `File` para un archivo, `Directory` para una carpeta.
- `-Name`: nombre del elemento; con `-Path` se indica dónde crearlo.
- `-Value`: texto con el que se crea el archivo.
- `-Force`: crea las carpetas intermedias; si el archivo ya existe, lo sobrescribe.

**PowerShell**

```powershell
New-Item -ItemType Directory -Name Pruebas
New-Item -ItemType File -Name vacio.txt
New-Item -ItemType File -Path .\Pruebas\datos.txt
```

### Copiar, mover y renombrar

#### `copy` (CMD)

Copia uno o varios archivos a otro lugar. No copia carpetas enteras.

**Sintaxis:** `copy origen [destino] [opciones]`

**Opciones más usadas:**

- `/y`: sobrescribe sin preguntar.
- `/-y`: pregunta antes de sobrescribir.
- `/v`: verifica que la copia se ha hecho bien.

#### `xcopy` (CMD)

Copia archivos y carpetas completas, con sus subcarpetas.

**Sintaxis:** `xcopy origen destino [opciones]`

**Opciones más usadas:**

- `/e`: copia las subcarpetas, incluidas las vacías.
- `/s`: copia las subcarpetas, excepto las vacías.
- `/i`: si el destino no existe, lo trata como una carpeta sin preguntar.
- `/y`: sobrescribe sin preguntar.
- `/h`: incluye los archivos ocultos y de sistema.

#### `move` (CMD)

Mueve archivos o carpetas a otro lugar. También sirve para renombrar carpetas.

**Sintaxis:** `move origen destino`

**Opciones más usadas:**

- `/y`: sobrescribe sin preguntar.

#### `ren` (CMD)

Cambia el nombre de un archivo o carpeta (también se escribe `rename`).

**Sintaxis:** `ren nombreActual nombreNuevo`

No tiene opciones de uso habitual. Admite comodines (`ren *.txt *.bak`) y el nombre nuevo se escribe sin ruta.

**CMD**

```cmd
copy notas.txt copia.txt
copy *.txt Pruebas\
xcopy Apuntes Backup /E /I
move notas.txt Pruebas\
ren copia.txt copia_vieja.txt
```

#### `Copy-Item` (PowerShell)

Copia archivos y carpetas. Sus alias son `copy` y `cp`.

**Sintaxis:** `Copy-Item [-Path] origen [-Destination] destino [opciones]`

**Opciones más usadas:**

- `-Recurse`: copia el contenido de las carpetas.
- `-Force`: permite sobrescribir elementos de solo lectura.
- `-Filter`: copia solo lo que coincide con el patrón.
- `-WhatIf`: simula la copia sin hacerla.

#### `Move-Item` (PowerShell)

Mueve archivos y carpetas. Sus alias son `move` y `mv`.

**Sintaxis:** `Move-Item [-Path] origen [-Destination] destino [opciones]`

**Opciones más usadas:**

- `-Force`: sobrescribe el destino si ya existe.
- `-WhatIf`: simula el movimiento sin hacerlo.

#### `Rename-Item` (PowerShell)

Cambia el nombre de un archivo o carpeta. Sus alias son `ren` y `rni`.

**Sintaxis:** `Rename-Item [-Path] ruta [-NewName] nombreNuevo`

**Opciones más usadas:**

- `-NewName`: el nombre nuevo, sin ruta.
- `-WhatIf`: simula el cambio sin hacerlo.

**PowerShell**

```powershell
Copy-Item notas.txt copia.txt
Copy-Item *.txt Pruebas\
Copy-Item Apuntes Backup -Recurse
Move-Item notas.txt Pruebas\
Rename-Item copia.txt copia_vieja.txt
```

Para copiar una **carpeta con todo su contenido** hay que indicarlo: `-Recurse` en PowerShell, `xcopy ... /E /I` en CMD. Si no, solo se copia la carpeta vacía (o da error).

Mover un archivo a otra carpeta con otro nombre lo renombra a la vez, así que `Move-Item` y `Rename-Item` son muy parecidos.

### Borrar

#### `del` (CMD)

Borra uno o varios archivos (también se escribe `erase`). No borra carpetas.

**Sintaxis:** `del [opciones] archivo`

**Opciones más usadas:**

- `/p`: pide confirmación antes de borrar cada archivo.
- `/f`: fuerza el borrado de archivos de solo lectura.
- `/s`: borra también los archivos de las subcarpetas.
- `/q`: modo silencioso, sin pedir confirmación.

#### `rmdir` (CMD)

Borra una carpeta (también se escribe `rd`). Sin opciones, solo borra carpetas vacías.

**Sintaxis:** `rmdir [opciones] carpeta`

**Opciones más usadas:**

- `/s`: borra la carpeta con todo su contenido.
- `/q`: no pide confirmación (se usa junto con `/s`).

**CMD**

```cmd
del copia_vieja.txt
rmdir Pruebas
rmdir /s /q Pruebas
```

#### `Remove-Item` (PowerShell)

Borra archivos y carpetas. Sus alias son `del`, `rm`, `rd` y `rmdir`.

**Sintaxis:** `Remove-Item [-Path] ruta [opciones]`

**Opciones más usadas:**

- `-Recurse`: borra las carpetas con su contenido. Sin esta opción, pide confirmación si la carpeta no está vacía.
- `-Force`: borra también elementos ocultos y de solo lectura.
- `-WhatIf`: simula el borrado sin hacerlo.
- `-Confirm`: pide confirmación en cada elemento.

**PowerShell**

```powershell
Remove-Item copia_vieja.txt
Remove-Item Pruebas -Recurse
```

> **Cuidado:** desde la terminal, lo borrado **no pasa por la papelera**. No hay vuelta atrás.

PowerShell tiene dos salvavidas muy recomendables:

**PowerShell**

```powershell
Remove-Item *.tmp -WhatIf     # simula: muestra qué haría sin borrar nada
Remove-Item *.tmp -Confirm    # pide confirmación en cada archivo
```

Acostúmbrate a probar primero con `-WhatIf` cuando uses comodines.

### Resumen

| Tarea | CMD | PowerShell |
| --- | --- | --- |
| Listar | `dir` | `Get-ChildItem` |
| Crear carpeta | `mkdir` | `New-Item -ItemType Directory` / `mkdir` |
| Crear archivo | `—` | `New-Item -ItemType File` |
| Copiar | `copy` / `xcopy` | `Copy-Item` |
| Mover | `move` | `Move-Item` |
| Renombrar | `ren` | `Rename-Item` |
| Borrar archivo | `del` | `Remove-Item` |
| Borrar carpeta | `rmdir /s` | `Remove-Item -Recurse` |

### Ejercicios

Trabaja en tu carpeta personal. Usa PowerShell, salvo que se indique otra cosa.

1. Crea la estructura `Clase\Apuntes` y `Clase\Practicas`, y dentro de `Apuntes` los archivos `tema1.txt`, `tema2.txt` y `tema3.txt`.
2. Lista solo los archivos `.txt` de `Clase`, incluidas las subcarpetas.
3. Copia `tema1.txt` y `tema2.txt` a `Practicas` con un único comando que use un comodín con corchetes.
4. Renombra `tema3.txt` como `tema3_borrador.txt` y muévelo a `Practicas`.
5. Con `Test-Path`, comprueba que `Practicas\tema3_borrador.txt` existe y que `Apuntes\tema3.txt` ya no.
6. Copia toda la carpeta `Apuntes` con el nombre `Apuntes_copia`. Después bórrala: primero con `-WhatIf`, para ver qué haría, y luego de verdad.
7. Repite el paso 6 en CMD, con `xcopy` y `rmdir`.

## 5. Obtener y mostrar contenido

### Leer el contenido de un archivo

#### `type` (CMD)

Muestra en pantalla el contenido de un archivo de texto.

**Sintaxis:** `type archivo [archivo2 ...]`

No tiene opciones de uso habitual. Si el archivo es largo, se combina con `more`: `type archivo | more`.

#### `more` (CMD)

Muestra un texto página a página, bien de un archivo o bien de la salida de otro comando.

**Sintaxis:** `more archivo` o `comando | more`

**Teclas durante la lectura:**

- `Espacio`: avanza una página.
- `Enter`: avanza una línea.
- `q`: sale.

**CMD**

```cmd
type notas.txt
more notas.txt
```

#### `Get-Content` (PowerShell)

Lee el contenido de un archivo línea a línea. Sus alias son `type`, `cat` y `gc`.

**Sintaxis:** `Get-Content [-Path] ruta [opciones]`

**Opciones más usadas:**

- `-TotalCount n`: muestra solo las `n` primeras líneas (también `-Head`).
- `-Tail n`: muestra solo las `n` últimas líneas.
- `-Wait`: sigue mostrando las líneas nuevas que se añadan al archivo.
- `-Raw`: devuelve todo el archivo como un único texto, no línea a línea.

**PowerShell**

```powershell
Get-Content notas.txt
Get-Content notas.txt -TotalCount 5
Get-Content notas.txt -Tail 5
Get-Content registro.log -Wait
```

### Escribir texto en pantalla y en archivos

#### `echo` (CMD)

Muestra un texto en pantalla. Combinado con `>` o `>>`, lo escribe en un archivo.

**Sintaxis:** `echo texto`

No tiene opciones de uso habitual. Dos usos útiles: `echo.` escribe una línea vacía, y `echo %USERNAME%` muestra el valor de una variable. Las comillas se muestran tal cual.

**CMD**

```cmd
echo Hola clase
echo Hola clase > saludo.txt
echo Otra línea >> saludo.txt
```

#### `Write-Output` y `Write-Host` (PowerShell)

`Write-Output` (alias `echo`) envía un valor a la salida, que normalmente es la pantalla, y puede pasarse a otro comando con `|`. `Write-Host` escribe directamente en pantalla.

**Sintaxis:** `Write-Output valor` y `Write-Host texto [opciones]`

**Opciones más usadas:**

- `-ForegroundColor` (`Write-Host`): color del texto, por ejemplo `-ForegroundColor Green`.
- `-NoNewline` (`Write-Host`): no salta de línea al terminar.

#### `Out-File` (PowerShell)

Envía la salida de un comando a un archivo. Equivale a `>`.

**Sintaxis:** `comando | Out-File [-FilePath] ruta [opciones]`

**Opciones más usadas:**

- `-Append`: añade al final en lugar de sobrescribir (como `>>`).
- `-Encoding`: codificación del archivo, por ejemplo `utf8`.
- `-NoClobber`: no sobrescribe si el archivo ya existe.

#### `Set-Content` y `Add-Content` (PowerShell)

`Set-Content` escribe un texto en un archivo y **reemplaza** lo que hubiera. `Add-Content` lo **añade** al final.

**Sintaxis:** `Set-Content [-Path] ruta [-Value] texto` y `Add-Content [-Path] ruta [-Value] texto`

**Opciones más usadas:**

- `-Value`: el texto a escribir (se puede omitir el nombre del parámetro).
- `-Encoding`: codificación del archivo.

**PowerShell**

```powershell
Write-Output "Hola clase"
"Hola clase" | Out-File saludo.txt
Add-Content saludo.txt "Otra línea"
Set-Content saludo.txt "Contenido nuevo"
```

### Buscar texto dentro de archivos

#### `findstr` (CMD)

Busca un texto dentro de uno o varios archivos y muestra las líneas que lo contienen.

**Sintaxis:** `findstr [opciones] "texto" archivos`

**Opciones más usadas:**

- `/i`: no distingue mayúsculas de minúsculas.
- `/n`: muestra el número de cada línea.
- `/s`: busca también en las subcarpetas.
- `/v`: muestra las líneas que **no** contienen el texto.
- `/c:"frase"`: busca la frase completa, con espacios.

**CMD**

```cmd
findstr "examen" *.txt
findstr /i /n "examen" notas.txt
```

#### `Select-String` (PowerShell)

Busca un texto o un patrón (expresión regular) en archivos o en la salida de otro comando. Indica archivo, número de línea y línea encontrada.

**Sintaxis:** `Select-String -Pattern patrón -Path archivos [opciones]`

**Opciones más usadas:**

- `-CaseSensitive`: distingue mayúsculas de minúsculas.
- `-SimpleMatch`: busca el texto literal, sin interpretarlo como expresión regular.
- `-NotMatch`: muestra las líneas que **no** coinciden.
- `-Context n,m`: muestra `n` líneas antes y `m` después de cada coincidencia.

**PowerShell**

```powershell
Select-String -Pattern "examen" -Path *.txt
Select-String "examen" notas.txt
```

### Ver la estructura de carpetas

Otro comando muy visual es `tree`, que dibuja el árbol de carpetas (existe en ambas):

#### `tree` (CMD y PowerShell)

Dibuja el árbol de carpetas a partir de una ruta.

**Sintaxis:** `tree [ruta] [opciones]`

**Opciones más usadas:**

- `/f`: muestra también los archivos de cada carpeta.
- `/a`: usa caracteres ASCII en lugar de los gráficos, útil si se ven mal los símbolos.

**CMD y PowerShell**

```cmd
tree C:\Clase /f
```

### Ejercicios

1. Crea `lista.txt` con tres líneas: usa `Set-Content` para la primera y `Add-Content` para las otras dos.
2. Muestra solo las dos primeras líneas de `lista.txt` y, con otro comando, solo las dos últimas.
3. Busca una de las palabras que escribiste en `lista.txt` mostrando el número de línea: con `findstr` en CMD y con `Select-String` en PowerShell.
4. Muestra con `tree` la estructura de `Clase`, incluidos los archivos.
5. Muestra el contenido del archivo `C:\Windows\System32\drivers\etc\hosts` con `type` en CMD y con `Get-Content` en PowerShell.

## 6. Redirecciones

Todo comando recibe datos por una **entrada** (normalmente el teclado) y produce una **salida normal** y, si algo falla, una **salida de errores**. Por defecto, las dos salidas van a la pantalla. Una **redirección** cambia ese destino: por ejemplo, guardar el resultado en un archivo en lugar de mostrarlo.

| Operador | Qué hace | Ejemplo |
| --- | --- | --- |
| `>` | Guarda la salida normal en un archivo y **sobrescribe** lo que hubiera | `dir > listado.txt` |
| `>>` | **Añade** la salida normal al final del archivo | `dir >> listado.txt` |
| `2>` | Guarda los errores en un archivo | `dir C:\NoExiste 2> errores.txt` |
| `2>>` | Añade los errores al final del archivo | `dir C:\NoExiste 2>> errores.txt` |
| `2>&1` | Envía los errores al mismo sitio que la salida normal | `dir C:\NoExiste > todo.txt 2>&1` |
| `<` | Usa un archivo como entrada (solo CMD) | `sort < nombres.txt` |

El número que precede al símbolo indica de qué salida se trata: `1` es la salida normal (se puede omitir) y `2`, la de errores.

> **Cuidado:** `>` sobrescribe el archivo sin avisar. Si no quieres perder lo que ya contiene, usa `>>`.

### Guardar la salida en un archivo

**CMD y PowerShell**

```cmd
dir > listado.txt
dir >> listado.txt
dir C:\NoExiste 2> errores.txt
dir C:\NoExiste > todo.txt 2>&1
```

La primera línea crea `listado.txt` con el contenido de la carpeta y la segunda le añade el mismo listado al final. Las dos últimas usan una carpeta que no existe para provocar un error: en la primera el error queda en `errores.txt`; en la segunda, error y salida normal se guardan juntos en `todo.txt`.

En PowerShell también puedes usar los cmdlets `Out-File`, `Set-Content` y `Add-Content` que viste en el apartado 5.

### Dar un archivo como entrada

En CMD, `<` hace que un comando lea sus datos de un archivo en lugar del teclado. PowerShell no admite `<`: allí se usa `Get-Content` con una tubería.

**CMD**

```cmd
sort < nombres.txt
```

**PowerShell**

```powershell
Get-Content nombres.txt | Sort-Object
```

### Descartar la salida

A veces no quieres ver ni guardar lo que muestra un comando. Se puede enviar a un destino que lo descarta:

**CMD**

```cmd
dir > nul
```

**PowerShell**

```powershell
Get-ChildItem > $null
```

### Ejercicios

1. Guarda en `listado.txt` el listado de `Clase` y añade después el de `Apuntes`, sin borrar lo anterior.
2. Ejecuta `dir Clase C:\NoExiste`. Guarda en `todo.txt` lo que lista y el error, y después guarda solo el error en `errores.txt`.
3. ¿Qué contendrá `f.txt` después de ejecutar estas tres líneas, una tras otra: `echo uno > f.txt`, `echo dos >> f.txt` y `echo tres > f.txt`?
4. Escribe cómo darías el archivo `nombres.txt` como entrada al comando que ordena, en CMD y en PowerShell.
5. Ejecuta `Get-ChildItem Clase -Recurse > $null`. ¿Qué ves en pantalla y por qué?

## 7. Tuberías (pipelines)

Una **tubería** conecta comandos en cadena: la salida de uno pasa directamente como entrada del siguiente, sin archivos intermedios. Se escribe con el símbolo `|` y se pueden encadenar todos los comandos que haga falta.

**Sintaxis:** `comando1 | comando2 | comando3`

Hay una diferencia importante entre los dos intérpretes:

- En **CMD** por la tubería viaja **texto**. Cada comando recibe líneas de texto y tiene que saber interpretarlas, como hacen `sort`, `findstr` o `more`.
- En **PowerShell** viajan **objetos**, con sus propiedades (nombre, tamaño, CPU...). Por eso se puede ordenar o filtrar por una propiedad sin tratar el texto.

> No confundas `|` con `>`: la tubería envía el resultado a **otro comando**, y la redirección lo envía a **un archivo**.

### Tuberías en CMD

#### `sort` (CMD)

Ordena alfabéticamente las líneas de un texto.

**Sintaxis:** `sort [opciones] [archivo]`

**Opciones más usadas:**

- `/r`: orden inverso (de la Z a la A).
- `/+n`: empieza a comparar en el carácter `n` de cada línea.

**CMD**

```cmd
dir /b | sort
dir /b | sort /r
tasklist | findstr notepad
type notas.txt | more
```

Cada línea une comandos que ya conoces: se ordena el listado, se filtran los procesos que contienen «notepad» y se lee un archivo por páginas.

### Tuberías en PowerShell

Los cmdlets que ordenan, seleccionan y filtran objetos son los que más se usan en una tubería.

#### `Sort-Object` (PowerShell)

Ordena los objetos que le llegan por la tubería. Su alias es `sort`.

**Sintaxis:** `comando | Sort-Object [-Property] propiedad [opciones]`

**Opciones más usadas:**

- `-Descending`: orden de mayor a menor (por defecto es ascendente).
- `-Unique`: elimina los elementos repetidos.

#### `Select-Object` (PowerShell)

Elige qué propiedades (columnas) o cuántos elementos se quedan. Su alias es `select`.

**Sintaxis:** `comando | Select-Object [-Property] propiedades [opciones]`

**Opciones más usadas:**

- `-First n`: se queda con los `n` primeros.
- `-Last n`: se queda con los `n` últimos.
- `-Skip n`: se salta los `n` primeros.

#### `Out-Host` (PowerShell)

Envía el resultado a la pantalla. Su opción más útil es la paginación.

**Sintaxis:** `comando | Out-Host [-Paging]`

**Opciones más usadas:**

- `-Paging`: muestra el resultado página a página, como `more`.

#### `Where-Object` (PowerShell)

Filtra los objetos que llegan por la tubería y deja solo los que cumplen una condición. Su alias es `where`.

**Sintaxis:** `comando | Where-Object propiedad -operador valor`

**Operadores de comparación más usados:**

- `-eq` y `-ne`: igual y distinto.
- `-gt` y `-lt`: mayor que y menor que.
- `-like`: coincide con un patrón con comodines, por ejemplo `-like "*.txt"`.

**PowerShell**

```powershell
Get-ChildItem | Sort-Object Length -Descending
Get-ChildItem | Select-Object Name, Length
Get-ChildItem | Sort-Object LastWriteTime | Select-Object -First 3
Get-ChildItem | Out-Host -Paging
```

Para quedarte solo con los elementos que cumplan una condición se usa `Where-Object`:

**PowerShell**

```powershell
Get-Process | Where-Object CPU -gt 10
Get-ChildItem | Where-Object Length -gt 1MB
Get-ChildItem | Where-Object Name -like "*.txt"
```

### Combinar tuberías y redirecciones

Una tubería procesa el resultado y una redirección lo guarda al final. Se pueden usar a la vez:

**CMD y PowerShell**

```cmd
tasklist | findstr notepad > resultado.txt
```

**PowerShell**

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 > top5.txt
```

### Ejercicios

1. Muestra los 5 archivos más grandes de `C:\Windows` (solo nombre y tamaño).
2. Muestra los 5 procesos que más memoria usan.
3. Con `Where-Object`, lista los archivos de `C:\Windows` de más de 1 MB.
4. En CMD, muestra los nombres de lo que hay en `C:\Windows` ordenados de la Z a la A y por páginas.
5. Guarda en `top5.txt` los 5 procesos que más CPU consumen y comprueba el archivo con `Get-Content`.
6. Explica con tus palabras la diferencia entre `|` y `>`, y pon un ejemplo de cada uno.

## 8. Permisos y atributos

Hay que distinguir dos cosas:

- **Atributos**: propiedades básicas del archivo (solo lectura, oculto, sistema, archivo).
- **Permisos (NTFS)**: qué puede hacer cada usuario o grupo con el archivo (leer, modificar, control total...). Solo existen en unidades con sistema de archivos NTFS.

### Atributos

#### `attrib` (CMD y PowerShell)

Muestra o cambia los atributos de un archivo o carpeta. Sin atributos, solo los muestra.

**Sintaxis:** `attrib [+r|-r] [+h|-h] [+s|-s] [+a|-a] [ruta] [opciones]`

**Opciones más usadas:**

- `+` y `-`: activan o desactivan el atributo que les sigue (`r`, `h`, `s` o `a`).
- `/s`: aplica el cambio a los archivos de las subcarpetas.
- `/d`: aplica el cambio también a las carpetas.

**CMD** (también funciona en PowerShell)

```cmd
attrib notas.txt
attrib +r notas.txt
attrib +h notas.txt
attrib -r -h notas.txt
```

| Atributo | Letra | Significado |
| --- | --- | --- |
| Solo lectura | `R` | No se puede modificar ni borrar sin quitar antes el atributo |
| Oculto | `H` | No aparece en listados normales |
| Sistema | `S` | Archivo del sistema operativo |
| Archivo | `A` | Cambiado desde la última copia de seguridad |

`+` activa el atributo y `-` lo desactiva. `attrib` también funciona en PowerShell. Para ver y cambiar atributos con cmdlets:

#### `Get-Item` y `Set-ItemProperty` (PowerShell)

`Get-Item` obtiene un archivo o carpeta como objeto, con propiedades como `Attributes`. `Set-ItemProperty` cambia una de esas propiedades.

**Sintaxis:** `Get-Item ruta` y `Set-ItemProperty [-Path] ruta -Name propiedad -Value valor`

**Opciones más usadas:**

- `-Name`: la propiedad que se cambia, por ejemplo `IsReadOnly` o `Attributes`.
- `-Value`: el valor nuevo, por ejemplo `$true`.

**PowerShell**

```powershell
(Get-Item notas.txt).Attributes
Set-ItemProperty notas.txt -Name IsReadOnly -Value $true
Get-ChildItem -Force -Hidden
```

Prueba esto: pon un archivo como oculto, haz un listado normal y después un `Get-ChildItem -Force`. ¿Qué diferencia ves?

### Permisos con `icacls`

`icacls` sirve en CMD y en PowerShell, y es la herramienta principal para cambiar permisos NTFS desde la terminal.

#### `icacls` (CMD y PowerShell)

Muestra y modifica los permisos NTFS de archivos y carpetas. Sin opciones, muestra los permisos actuales.

**Sintaxis:** `icacls ruta [opciones]`

**Opciones más usadas:**

- `/grant usuario:permiso`: concede un permiso.
- `/deny usuario:permiso`: deniega un permiso.
- `/remove usuario`: quita los permisos de ese usuario.
- `/inheritance:r`: quita los permisos heredados de la carpeta superior.
- `/reset`: restablece los permisos a los heredados por defecto.
- `/t`: aplica la operación también a las subcarpetas y archivos.

**CMD y PowerShell**

```cmd
icacls notas.txt
```

Muestra a quién afecta cada permiso y de qué tipo es. Los permisos más habituales son:

| Código | Permiso |
| --- | --- |
| `F` | Control total |
| `M` | Modificar |
| `RX` | Leer y ejecutar |
| `R` | Solo lectura |
| `W` | Solo escritura |

Añadir, denegar y quitar permisos a un usuario (necesitas una terminal de **administrador**):

**CMD y PowerShell**

```cmd
icacls notas.txt /grant ana:R
icacls notas.txt /deny ana:W
icacls notas.txt /remove ana
```

Para carpetas se usa `(OI)(CI)` para que los permisos se hereden por los archivos y subcarpetas que contiene. En PowerShell hay que entrecomillar ese argumento, porque los paréntesis tienen significado especial:

**PowerShell**

```powershell
icacls Practicas /grant "ana:(OI)(CI)M"
```

En PowerShell también puedes consultar los permisos como objeto:

#### `Get-Acl` (PowerShell)

Obtiene los permisos de un archivo o carpeta como objeto. Su propiedad `Access` lista quién puede hacer qué. Para aplicar permisos con cmdlets existe `Set-Acl`.

**Sintaxis:** `Get-Acl [-Path] ruta`

No tiene opciones de uso habitual: normalmente se consulta `(Get-Acl ruta).Access`.

**PowerShell**

```powershell
(Get-Acl notas.txt).Access
```

> Una denegación (`/deny`) tiene prioridad sobre un permiso concedido. Úsala con cuidado.

### Ejercicios

Trabaja con un archivo de prueba llamado `secreto.txt`.

1. Crea `secreto.txt`, ponlo como oculto y comprueba que no aparece en un listado normal pero sí con `-Force`. Después quítale el atributo.
2. Márcalo como solo lectura e intenta añadirle una línea con `Add-Content`. ¿Qué ocurre? Quita después el atributo.
3. Muestra sus permisos con `icacls` y con `Get-Acl`.
4. En una terminal de administrador, concede al grupo `Usuarios` (`Users` en un Windows en inglés) permiso de lectura y ejecución sobre `secreto.txt`. Comprueba con `icacls` que aparece y quítalo después con `/remove`.
5. ¿Qué diferencia hay entre el atributo de solo lectura y un permiso NTFS de lectura?

## 9. Usuarios y grupos locales

Todos los comandos de esta sección requieren una terminal **como administrador**.

### Usuarios

#### `net user` (CMD)

Gestiona las cuentas de usuario locales. Sin argumentos, lista los usuarios; con un nombre, muestra los datos de esa cuenta.

**Sintaxis:** `net user [usuario [contraseña]] [opciones]`

**Opciones más usadas:**

- `/add`: crea el usuario.
- `/delete`: elimina el usuario.
- `/active:no` y `/active:yes`: deshabilita o habilita la cuenta.
- `/fullname:"Nombre"`: asigna el nombre completo.
- `*` en lugar de la contraseña: la pide por teclado sin mostrarla, por ejemplo `net user ana * /add`.

**CMD**

```cmd
net user
net user ana
net user ana Clave123! /add
net user ana /active:no
net user ana /delete
```

#### Cmdlets de usuarios locales (PowerShell)

Cada acción tiene su propio cmdlet:

| Cmdlet | Qué hace | Sintaxis básica |
| --- | --- | --- |
| `Get-LocalUser` | Lista los usuarios locales | `Get-LocalUser [-Name nombre]` |
| `New-LocalUser` | Crea un usuario | `New-LocalUser -Name nombre -Password contraseña` |
| `Set-LocalUser` | Modifica un usuario | `Set-LocalUser -Name nombre [-Password contraseña] [-Description texto]` |
| `Disable-LocalUser` | Deshabilita la cuenta | `Disable-LocalUser -Name nombre` |
| `Enable-LocalUser` | Habilita la cuenta | `Enable-LocalUser -Name nombre` |
| `Remove-LocalUser` | Elimina el usuario | `Remove-LocalUser -Name nombre` |

**Opciones más usadas de `New-LocalUser`:**

- `-Password`: la contraseña, que debe ser un `SecureString` (se obtiene con `Read-Host -AsSecureString`).
- `-NoPassword`: crea la cuenta sin contraseña.
- `-FullName` y `-Description`: nombre completo y descripción de la cuenta.
- `-AccountNeverExpires`: la cuenta no caduca.

**PowerShell**

```powershell
Get-LocalUser
Get-LocalUser -Name ana
$pw = Read-Host "Contraseña" -AsSecureString
New-LocalUser -Name ana -Password $pw -FullName "Ana Pérez" -Description "Alumna"
Disable-LocalUser -Name ana
Enable-LocalUser -Name ana
Remove-LocalUser -Name ana
```

- `net user` sin nada más lista los usuarios; con un nombre, muestra sus datos.
- La contraseña en PowerShell se lee con `Read-Host -AsSecureString`, así no queda escrita a la vista en pantalla.
- **Deshabilitar** una cuenta (`/active:no` o `Disable-LocalUser`) es preferible a borrarla si solo quieres impedir que entre.

### Grupos

Los grupos permiten dar permisos a varios usuarios a la vez. Los nombres de los grupos predefinidos dependen del idioma de Windows: en español son `Administradores` y `Usuarios`; en inglés, `Administrators` y `Users`.

#### `net localgroup` (CMD)

Gestiona los grupos locales y sus miembros. Sin argumentos, lista los grupos; con el nombre de un grupo, lista sus miembros.

**Sintaxis:** `net localgroup [grupo [usuario]] [opciones]`

**Opciones más usadas:**

- `/add`: crea el grupo, o añade el usuario al grupo si se indica uno.
- `/delete`: elimina el grupo, o quita al usuario del grupo si se indica uno.
- `/comment:"texto"`: añade una descripción al crear el grupo.

**CMD**

```cmd
net localgroup
net localgroup Administradores
net localgroup Estudiantes /add
net localgroup Estudiantes ana /add
net localgroup Estudiantes ana /delete
```

#### Cmdlets de grupos locales (PowerShell)

| Cmdlet | Qué hace | Sintaxis básica |
| --- | --- | --- |
| `Get-LocalGroup` | Lista los grupos locales | `Get-LocalGroup [-Name nombre]` |
| `New-LocalGroup` | Crea un grupo | `New-LocalGroup -Name nombre [-Description texto]` |
| `Remove-LocalGroup` | Elimina un grupo | `Remove-LocalGroup -Name nombre` |
| `Get-LocalGroupMember` | Lista los miembros de un grupo | `Get-LocalGroupMember -Group grupo` |
| `Add-LocalGroupMember` | Añade un miembro a un grupo | `Add-LocalGroupMember -Group grupo -Member usuario` |
| `Remove-LocalGroupMember` | Quita un miembro de un grupo | `Remove-LocalGroupMember -Group grupo -Member usuario` |

Los parámetros clave son siempre `-Name` (el grupo que se crea o borra), `-Group` (el grupo sobre el que se actúa) y `-Member` (el usuario que entra o sale).

**PowerShell**

```powershell
Get-LocalGroup
Get-LocalGroupMember -Group Administradores
New-LocalGroup -Name Estudiantes
Add-LocalGroupMember -Group Estudiantes -Member ana
Remove-LocalGroupMember -Group Estudiantes -Member ana
Remove-LocalGroup -Name Estudiantes
```

Para ver quién eres y a qué grupos perteneces:

#### `whoami` (CMD y PowerShell)

Muestra el usuario con el que estás trabajando.

**Sintaxis:** `whoami [opciones]`

**Opciones más usadas:**

- `/groups`: muestra los grupos a los que pertenece el usuario.
- `/priv`: muestra los privilegios del usuario.
- `/all`: muestra toda la información junta.

**CMD y PowerShell**

```cmd
whoami
whoami /groups
```

### Resumen

| Tarea | CMD | PowerShell |
| --- | --- | --- |
| Listar usuarios | `net user` | `Get-LocalUser` |
| Crear usuario | `net user nombre clave /add` | `New-LocalUser` |
| Borrar usuario | `net user nombre /delete` | `Remove-LocalUser` |
| Listar grupos | `net localgroup` | `Get-LocalGroup` |
| Añadir a un grupo | `net localgroup grupo usuario /add` | `Add-LocalGroupMember` |
| Ver miembros | `net localgroup grupo` | `Get-LocalGroupMember` |

### Ejercicios

Haz estos ejercicios en una máquina virtual o en un equipo de pruebas, con una terminal de administrador.

1. Lista los usuarios locales con `net user` y con `Get-LocalUser`. ¿Qué cuentas están deshabilitadas?
2. Crea el usuario `alumno1` con PowerShell y el usuario `alumno2` con `net user`, pidiendo la contraseña por teclado.
3. Crea el grupo `Estudiantes`, añade a él los dos usuarios y muestra sus miembros.
4. Deshabilita `alumno2` y comprueba su estado con `Get-LocalUser`.
5. Con `whoami /groups`, averigua a qué grupos perteneces. ¿Eres administrador?
6. Limpia lo que has creado: elimina los dos usuarios y el grupo.

## 10. Procesos

Un **proceso** es un programa en ejecución. Cada uno tiene un nombre y un identificador único, el **PID**.

### Ver procesos

#### `tasklist` (CMD)

Lista los procesos en ejecución, con su nombre, su PID y la memoria que usan.

**Sintaxis:** `tasklist [opciones]`

**Opciones más usadas:**

- `/FI "filtro"`: filtra los resultados, por ejemplo `/FI "IMAGENAME eq notepad.exe"` o `/FI "PID eq 1234"`.
- `/V`: más detalle, con el usuario y el título de la ventana.
- `/SVC`: muestra los servicios que ejecuta cada proceso.
- `/FO`: formato de salida: `TABLE`, `LIST` o `CSV`.

**CMD**

```cmd
tasklist
tasklist /FI "IMAGENAME eq notepad.exe"
```

#### `Get-Process` (PowerShell)

Lista los procesos en ejecución como objetos, con propiedades como `CPU` o `WorkingSet` (memoria). Sus alias son `ps` y `gps`.

**Sintaxis:** `Get-Process [[-Name] nombre] [-Id pid]`

**Opciones más usadas:**

- `-Name`: filtra por nombre, sin `.exe`. Admite comodines, por ejemplo `Get-Process note*`.
- `-Id`: filtra por PID.
- `-IncludeUserName`: añade el usuario propietario (requiere terminal de administrador).

**PowerShell**

```powershell
Get-Process
Get-Process -Name notepad
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5
Get-Process | Sort-Object WorkingSet -Descending | Select-Object -First 5
```

Los dos últimos ejemplos muestran los 5 procesos que más CPU y más memoria consumen. En PowerShell el nombre del proceso se escribe **sin** `.exe`.

### Iniciar un proceso

#### `start` (CMD)

Inicia un programa, o abre un archivo con la aplicación asociada.

**Sintaxis:** `start programa [argumentos]`

**Opciones más usadas:**

- `/wait`: espera a que el programa termine antes de devolver el control.
- `/min` y `/max`: inicia la ventana minimizada o maximizada.

**CMD**

```cmd
start notepad
```

#### `Start-Process` (PowerShell)

Inicia un programa, o abre un archivo con la aplicación asociada. Sus alias son `start` y `saps`.

**Sintaxis:** `Start-Process [-FilePath] programa [[-ArgumentList] argumentos] [opciones]`

**Opciones más usadas:**

- `-Wait`: espera a que el programa termine.
- `-Verb RunAs`: lo ejecuta como administrador.
- `-WindowStyle`: `Minimized`, `Maximized` u otros, para elegir el estado de la ventana.

**PowerShell**

```powershell
Start-Process notepad
Start-Process notepad .\notas.txt
```

### Finalizar un proceso

Primero localiza el PID con `tasklist` o `Get-Process`; luego:

#### `taskkill` (CMD)

Finaliza uno o varios procesos, indicándolos por su PID o por su nombre.

**Sintaxis:** `taskkill /PID pid` o `taskkill /IM nombre.exe [opciones]`

**Opciones más usadas:**

- `/PID`: finaliza el proceso con ese identificador.
- `/IM`: finaliza los procesos con ese nombre de imagen, por ejemplo `notepad.exe`.
- `/F`: fuerza el cierre.
- `/T`: finaliza también los procesos hijos.

**CMD**

```cmd
taskkill /PID 1234
taskkill /IM notepad.exe
taskkill /IM notepad.exe /F
```

#### `Stop-Process` (PowerShell)

Finaliza uno o varios procesos. Sus alias son `kill` y `spps`.

**Sintaxis:** `Stop-Process -Id pid` o `Stop-Process -Name nombre [opciones]`

**Opciones más usadas:**

- `-Id`: finaliza el proceso con ese PID.
- `-Name`: finaliza los procesos con ese nombre, sin `.exe`.
- `-Force`: fuerza el cierre sin pedir confirmación.
- `-WhatIf`: simula la acción sin hacerla.

**PowerShell**

```powershell
Stop-Process -Id 1234
Stop-Process -Name notepad
Stop-Process -Name notepad -Force
```

`/F` y `-Force` obligan al proceso a cerrarse sin darle oportunidad de guardar. Úsalos solo cuando el cierre normal no funcione, porque puedes perder datos.

> Terminar un proceso del sistema puede dejar el equipo inestable. En clase, practica solo con programas como el Bloc de notas o la Calculadora.

| Tarea | CMD | PowerShell |
| --- | --- | --- |
| Listar procesos | `tasklist` | `Get-Process` |
| Iniciar | `start` | `Start-Process` |
| Finalizar | `taskkill` | `Stop-Process` |

### Ejercicios

Practica solo con programas inofensivos, como el Bloc de notas o la Calculadora.

1. Abre el Bloc de notas con `Start-Process`, localiza su PID con `Get-Process` y ciérralo usando ese PID.
2. Haz lo mismo en CMD, con `start`, `tasklist` filtrando por nombre y `taskkill`.
3. Abre tres ventanas del Bloc de notas y ciérralas todas con un único comando, usando el nombre del proceso.
4. Ejecuta `Start-Process notepad -Wait`. ¿Qué observas en la terminal mientras el Bloc de notas está abierto? ¿Y cuando lo cierras?
5. Averigua qué proceso consume más CPU en este momento y cuál usa más memoria.

## 11. Comandos de red básicos

Los comandos de red sirven para consultar la configuración de la tarjeta de red, comprobar si otro equipo responde y diagnosticar problemas de conexión. La mayoría son programas del sistema (`ipconfig`, `ping`...) que funcionan igual en CMD y en PowerShell; PowerShell añade además sus propios cmdlets.

### Configuración de red

#### `hostname` (CMD y PowerShell)

Muestra el nombre del equipo en la red.

**Sintaxis:** `hostname`

No tiene opciones de uso habitual.

#### `ipconfig` (CMD y PowerShell)

Muestra la configuración de red de las tarjetas del equipo: dirección IP, máscara y puerta de enlace.

**Sintaxis:** `ipconfig [opciones]`

**Opciones más usadas:**

- `/all`: información completa, con la dirección física (MAC), los servidores DNS y si se usa DHCP.
- `/release` y `/renew`: liberan y vuelven a pedir la configuración al servidor DHCP (requieren terminal de administrador).
- `/flushdns`: vacía la caché de resolución de nombres.
- `/displaydns`: muestra el contenido de esa caché.

**CMD y PowerShell**

```cmd
hostname
ipconfig
ipconfig /all
ipconfig /flushdns
```

En la salida de `ipconfig` fíjate sobre todo en la **dirección IPv4**, la **máscara de subred** y la **puerta de enlace predeterminada**.

#### `Get-NetIPConfiguration` (PowerShell)

Muestra la configuración IP de cada interfaz de red: dirección, puerta de enlace y servidores DNS.

**Sintaxis:** `Get-NetIPConfiguration [opciones]`

**Opciones más usadas:**

- `-Detailed`: más información de cada interfaz.
- `-InterfaceAlias nombre`: muestra solo la interfaz indicada.
- `-All`: incluye también las interfaces desconectadas.

**PowerShell**

```powershell
Get-NetIPConfiguration
Get-NetIPConfiguration -Detailed
```

### Comprobar la conectividad

#### `ping` (CMD y PowerShell)

Envía pequeños paquetes a otro equipo y mide si responde y cuánto tarda. Sirve para comprobar si hay conexión con él.

**Sintaxis:** `ping [opciones] destino`

**Opciones más usadas:**

- `-n número`: cuántas peticiones envía (por defecto, 4).
- `-t`: envía sin parar hasta que pulses `Ctrl + C`.
- `-4`: fuerza el uso de IPv4.
- `-a`: intenta mostrar el nombre del equipo asociado a la dirección.

**CMD y PowerShell**

```cmd
ping 8.8.8.8
ping www.google.com
ping -n 10 192.168.1.1
ping -t 192.168.1.1
```

Si todo va bien, verás líneas de respuesta con el tiempo en milisegundos. Mensajes como «Tiempo de espera agotado» o «Host de destino inaccesible» indican un problema, aunque hay equipos que bloquean el `ping` con el cortafuegos y no responden aunque estén encendidos.

#### `Test-Connection` (PowerShell)

Hace lo mismo que `ping`, pero devuelve objetos que se pueden filtrar o comprobar desde un script.

**Sintaxis:** `Test-Connection destino [opciones]`

**Opciones más usadas:**

- `-Count n`: cuántas peticiones envía.
- `-Quiet`: devuelve solo `True` o `False`, según haya respuesta o no.

**PowerShell**

```powershell
Test-Connection 8.8.8.8
Test-Connection www.google.com -Count 2
Test-Connection 192.168.1.1 -Quiet
```

#### `tracert` (CMD y PowerShell)

Muestra por qué equipos (saltos) pasan los paquetes hasta llegar al destino. Es útil para ver dónde se corta una conexión.

**Sintaxis:** `tracert [opciones] destino`

**Opciones más usadas:**

- `-d`: no resuelve los nombres de los equipos intermedios, y así va más rápido.
- `-h n`: número máximo de saltos.

**CMD y PowerShell**

```cmd
tracert www.google.com
tracert -d www.google.com
```

#### `Test-NetConnection` (PowerShell)

Comprueba la conectividad con un destino y, además, permite probar si un puerto concreto está abierto. Su alias es `tnc`.

**Sintaxis:** `Test-NetConnection [-ComputerName] destino [opciones]`

**Opciones más usadas:**

- `-Port n`: comprueba si el puerto TCP indicado acepta conexiones.
- `-TraceRoute`: muestra la ruta hasta el destino, como `tracert`.

**PowerShell**

```powershell
Test-NetConnection www.google.com
Test-NetConnection www.google.com -Port 443
Test-NetConnection www.google.com -TraceRoute
```

### Resolución de nombres (DNS)

El **DNS** traduce nombres como `www.google.com` en direcciones IP. Estos comandos permiten consultarlo.

#### `nslookup` (CMD y PowerShell)

Consulta a un servidor DNS la dirección IP asociada a un nombre.

**Sintaxis:** `nslookup nombre [servidorDNS]`

**Opciones más usadas:**

- `servidorDNS`: pregunta a ese servidor en lugar de al configurado en el equipo.
- `-type=tipo`: pide un tipo de registro concreto, como `A`, `MX` (correo) o `NS`.

**CMD y PowerShell**

```cmd
nslookup www.google.com
nslookup www.google.com 8.8.8.8
nslookup -type=MX gmail.com
```

#### `Resolve-DnsName` (PowerShell)

Consulta el DNS y devuelve el resultado como objetos.

**Sintaxis:** `Resolve-DnsName nombre [opciones]`

**Opciones más usadas:**

- `-Server dirección`: pregunta a ese servidor DNS.
- `-Type tipo`: tipo de registro, como `A`, `MX` o `NS`.

**PowerShell**

```powershell
Resolve-DnsName www.google.com
Resolve-DnsName www.google.com -Server 8.8.8.8
Resolve-DnsName gmail.com -Type MX
```

### Conexiones y puertos

#### `netstat` (CMD y PowerShell)

Muestra las conexiones de red activas y los puertos en los que el equipo está escuchando.

**Sintaxis:** `netstat [opciones]`

**Opciones más usadas:**

- `-a`: muestra todas las conexiones y los puertos en escucha.
- `-n`: muestra direcciones y puertos en números, sin resolver nombres.
- `-o`: añade el PID del proceso que usa cada conexión.
- `-b`: añade el nombre del programa de cada conexión (requiere administrador).

**CMD y PowerShell**

```cmd
netstat
netstat -an
netstat -ano
```

En la columna de estado verás, por ejemplo, `LISTENING` (esperando conexiones) o `ESTABLISHED` (conexión activa). Con el PID de `-o` puedes averiguar qué programa es: `tasklist /FI "PID eq 1234"` en CMD o `Get-Process -Id 1234` en PowerShell.

#### `Get-NetTCPConnection` (PowerShell)

Lista las conexiones TCP como objetos, con su estado y el PID del proceso (`OwningProcess`).

**Sintaxis:** `Get-NetTCPConnection [opciones]`

**Opciones más usadas:**

- `-State estado`: filtra por estado, por ejemplo `Listen` o `Established`.
- `-LocalPort n`: filtra por el puerto local.
- `-RemotePort n`: filtra por el puerto remoto.

**PowerShell**

```powershell
Get-NetTCPConnection
Get-NetTCPConnection -State Listen
Get-NetTCPConnection -LocalPort 80
```

### Resumen

| Tarea | CMD | PowerShell |
| --- | --- | --- |
| Nombre del equipo | `hostname` | `hostname` |
| Configuración IP | `ipconfig /all` | `Get-NetIPConfiguration` |
| Probar conectividad | `ping` | `Test-Connection` |
| Ruta hasta un destino | `tracert` | `Test-NetConnection -TraceRoute` |
| Consultar el DNS | `nslookup` | `Resolve-DnsName` |
| Conexiones y puertos | `netstat -ano` | `Get-NetTCPConnection` |

### Ejercicios

1. Averigua la dirección IPv4, la máscara, la puerta de enlace y los servidores DNS de tu equipo, con `ipconfig /all` y con `Get-NetIPConfiguration`.
2. Haz `ping` a tu puerta de enlace, a `8.8.8.8` y a `www.google.com`. Si fallara solo el último, ¿qué problema sospecharías y por qué?
3. Ejecuta `tracert -d www.google.com`. ¿Cuántos saltos hay hasta el destino?
4. Consulta con `nslookup` la dirección IP de `www.google.com` y, con `Resolve-DnsName`, los registros de correo (MX) de `gmail.com`.
5. Con `netstat -ano`, localiza una conexión `ESTABLISHED` y averigua qué programa es a partir de su PID.
6. Comprueba con `Test-NetConnection` si el puerto 443 de `www.google.com` está accesible.

## 12. Ejercicios finales

Estos ejercicios combinan varios apartados del material. Hazlos en PowerShell en una carpeta de pruebas y, cuando se indique, repite la parte equivalente en CMD. Los que tocan usuarios y permisos, hazlos en una máquina virtual o en un equipo de pruebas.

### Ejercicio 1. Copia de seguridad de documentación

Practica rutas, comodines, gestión de archivos, redirecciones y tuberías.

1. Crea la carpeta `Proyecto` con las subcarpetas `Docs` y `Logs`. En `Docs` crea `manual.txt`, `guia.txt`, `notas.docx` y `datos.csv`; en `Logs`, `enero.log` y `febrero.log`.
2. Crea la carpeta `Backup` y copia en ella solo los archivos `.txt` de `Docs`, usando un comodín.
3. Comprueba con `Test-Path` que `Backup\manual.txt` existe.
4. Guarda en `informe.txt` el listado de todo `Proyecto`, subcarpetas incluidas, ordenado por tamaño de mayor a menor y mostrando solo el nombre y el tamaño.
5. En CMD, haz una copia completa de `Proyecto` con el nombre `Proyecto_copia` usando `xcopy` y guarda en `listado_cmd.txt` la lista de nombres de todo `Proyecto` con `dir /s /b`.

### Ejercicio 2. Informe de diagnóstico del equipo

Combina redirecciones, tuberías, red, procesos y búsqueda de texto.

1. Crea `diagnostico.txt` con el nombre del equipo, el usuario actual, la configuración IP (`ipconfig`) y los 5 procesos que más memoria usan. Usa `>` solo para el primer dato y `>>` para los demás.
2. Busca en el informe la línea que contiene `IPv4`, con `Select-String` en PowerShell y con `findstr` en CMD.
3. Añade al final del informe el resultado de `ping -n 2 8.8.8.8`, enviando al archivo también los errores, si los hubiera.
4. Muestra con `Get-Content` solo las 10 últimas líneas del informe.

### Ejercicio 3. Carpeta compartida para un equipo de trabajo

Integra usuarios, grupos, permisos y atributos. Usa una terminal de administrador.

1. Crea los usuarios `ana` y `luis` y el grupo `Equipo`, y añade a los dos usuarios al grupo.
2. Crea la carpeta `C:\Compartida` y dentro de ella el archivo `plan.txt`.
3. Concede al grupo `Equipo` permiso de modificar sobre `C:\Compartida`, de forma que lo heredan los archivos y subcarpetas, y comprueba el resultado con `icacls`.
4. Haz `plan.txt` de solo lectura y comprueba qué ocurre al intentar escribir en él. Después quita el atributo.
5. Deniega a `luis` el permiso de escritura sobre `plan.txt`. ¿Qué ocurre con él aunque su grupo tenga permiso de modificar? ¿Por qué?
6. Limpia todo: elimina los permisos añadidos, el archivo, la carpeta, los usuarios y el grupo.

### Ejercicio 4. ¿Qué programa está escuchando?

Une red, procesos y tuberías.

1. Lista con `Get-NetTCPConnection` las conexiones en estado `Listen`, mostrando solo el puerto local y el PID (`OwningProcess`), ordenadas por puerto.
2. Elige un PID de la lista y averigua el nombre del programa con `Get-Process -Id`.
3. En CMD, consigue lo mismo combinando `netstat -ano` y `findstr LISTENING`, y después `tasklist` filtrando por ese PID.
4. ¿Qué diferencia hay entre los dos métodos en lo que viaja por la tubería: texto u objetos? ¿Cuál te ha resultado más cómodo y por qué?

### Ejercicio 5. Limpieza de archivos temporales

Mezcla comodines, atributos y gestión de archivos.

1. Crea una carpeta `Temp` con los archivos `a.tmp`, `b.tmp`, `c.log` y `d.txt`.
2. Marca `b.tmp` como solo lectura.
3. Simula con `-WhatIf` el borrado de todos los `.tmp`. ¿Qué archivos aparecen?
4. Bórralos de verdad. ¿Qué ocurre con `b.tmp`? Resuélvelo sin quitar el atributo a mano.
5. Comprueba con `Test-Path` que ya no queda ningún `.tmp` y que `c.log` y `d.txt` siguen ahí.
6. Repite el ejercicio en CMD con `del`. ¿Qué opción necesitas para borrar el archivo de solo lectura?
