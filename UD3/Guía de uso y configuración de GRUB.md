# Guía de GRUB

GRUB es el gestor de arranque de Linux: el programa que permite elegir qué sistema o kernel iniciar. Esta guía resume cómo configurarlo y repararlo.

## 1. Qué es y cómo arranca

Al encender el equipo, el firmware (BIOS o UEFI) busca un gestor de arranque, que carga el kernel y le cede el control. GRUB 2 es el que instalan Debian y Ubuntu por defecto y muestra un menú para elegir sistema operativo, algo imprescindible en el arranque dual. En BIOS se instala en el primer sector del disco (MBR); en UEFI, como fichero `.efi` en la partición EFI (`/boot/efi`).

## 2. Ficheros de configuración

El fichero que lee GRUB al arrancar, `/boot/grub/grub.cfg`, **no se edita a mano**: se genera automáticamente y los cambios se perderían. Lo que se modifica es `/etc/default/grub` (opciones generales) y los scripts de `/etc/grub.d/` (entradas del menú; `40_custom` es para entradas propias). Tras cualquier cambio hay que regenerar la configuración:

```bash
sudo nano /etc/default/grub
sudo update-grub
```

## 3. Opciones principales de /etc/default/grub

| Variable | Qué hace |
| --- | --- |
| `GRUB_DEFAULT` | Entrada que arranca por defecto: un número (empieza en 0), un título entre comillas o `saved` (recuerda la última elegida; requiere `GRUB_SAVEDEFAULT=true`) |
| `GRUB_TIMEOUT` | Segundos que se muestra el menú. Con `0` arranca directamente; con `-1` espera hasta que se elija |
| `GRUB_TIMEOUT_STYLE` | `menu` muestra siempre el menú; `hidden` lo oculta (aparece al mantener pulsada la tecla Mayús) |
| `GRUB_CMDLINE_LINUX_DEFAULT` | Parámetros que se pasan al kernel en el arranque normal (`quiet`, `splash`, `nomodeset`) |
| `GRUB_DISABLE_OS_PROBER` | Con `false`, GRUB detecta otros sistemas instalados, como Windows |
| `GRUB_GFXMODE` | Resolución del menú, por ejemplo `1024x768` |
| `GRUB_BACKGROUND` | Ruta de la imagen de fondo |
| `GRUB_COLOR_NORMAL` y `GRUB_COLOR_HIGHLIGHT` | Colores del texto y de la entrada seleccionada, en formato `primer plano/fondo` |

## 4. Arranque dual con Windows

Lo recomendable es instalar primero Windows y después Linux, porque Windows sobrescribe el gestor de arranque. Si en el menú de GRUB no aparece Windows, se pone `GRUB_DISABLE_OS_PROBER=false` en `/etc/default/grub`, se instala el paquete `os-prober` si hace falta y se ejecuta `sudo update-grub`.

## 5. Uso del menú y de la consola

En el menú se navega con las flechas y se arranca con Intro. Con `e` se edita la entrada seleccionada de forma temporal (se pierde al reiniciar) y se arranca con Ctrl+X; es útil para probar parámetros del kernel. Con `c` se abre la consola de GRUB, desde la que se puede arrancar a mano un sistema:

```bash
ls
set root=(hd0,gpt2)
linux /boot/vmlinuz root=/dev/sda2
initrd /boot/initrd.img
boot
```

En GRUB los discos se numeran desde 0 y las particiones desde 1, por lo que `(hd0,gpt2)` es la segunda partición del primer disco (`/dev/sda2` en Linux).

## 6. Reparar GRUB

Si GRUB desaparece (algo habitual tras instalar Windows), se arranca con un USB *live* de Linux, se monta el sistema instalado y se reinstala GRUB desde un entorno *chroot*. Los nombres de disco y partición dependen del equipo (se consultan con `lsblk`):

```bash
sudo mount /dev/sda2 /mnt
sudo mount /dev/sda1 /mnt/boot/efi      # solo en UEFI
for d in dev proc sys; do sudo mount --bind /$d /mnt/$d; done
sudo chroot /mnt
grub-install /dev/sda                   # en UEFI: grub-install --target=x86_64-efi
update-grub
```

## 7. Práctica: personalizar GRUB

Se realiza en una máquina virtual con Debian, preferiblemente con arranque dual para tener varias entradas en el menú. Antes de empezar se crea una instantánea por si algo impide arrancar. En cada parte se sigue el mismo ciclo: editar `/etc/default/grub`, ejecutar `sudo update-grub`, reiniciar y comprobar el resultado.

**Parte 1. Orden de arranque.** Se consultan las entradas con `grep -E "^(menuentry|submenu)" /boot/grub/grub.cfg` y se cambia `GRUB_DEFAULT` probando tres formas: el número de la entrada, su título entre comillas y `saved`.

**Parte 2. Tiempo de espera.** Se pone `GRUB_TIMEOUT=15` y después se prueban `0`, `-1` y `GRUB_TIMEOUT_STYLE=hidden`, anotando qué cambia en cada caso.

**Parte 3. Imagen de fondo.** Se copia una imagen PNG o JPG a `/boot/grub/` y se configura:

```bash
GRUB_GFXMODE=1024x768
GRUB_BACKGROUND="/boot/grub/fondo.png"
```

Si la imagen no aparece, es probable que haya un tema gráfico activo (`GRUB_THEME`, definido por el paquete `desktop-base`) que tiene prioridad: hay que comentar esa línea y regenerar.

**Parte 4. Colores.** Se definen con los nombres en inglés (`black`, `red`, `light-green`, `yellow`, `white`, etc.):

```bash
GRUB_COLOR_NORMAL="light-cyan/black"
GRUB_COLOR_HIGHLIGHT="black/light-green"
```

Con imagen de fondo, el color de fondo `black` se comporta como transparente. Se elige una combinación en la que el texto se lea bien.

**Entrega.** El contenido final de `/etc/default/grub`, una captura del menú y una explicación breve de lo que ocurrió con cada valor de `GRUB_DEFAULT` y de `GRUB_TIMEOUT`.

**Ampliaciones opcionales:**

- Arrancar otro sistema solo en el siguiente reinicio con `sudo grub-reboot "Nombre de la entrada"` (requiere `GRUB_DEFAULT=saved`).
- Añadir en `/etc/grub.d/40_custom` entradas para apagar (`halt`) y reiniciar (`reboot`) el equipo.
- Instalar un tema gráfico completo con `GRUB_THEME` y modificar su fichero `theme.txt`.
- Proteger la edición de entradas con contraseña (`grub-mkpasswd-pbkdf2` y `set superusers` en `40_custom`).
- Reto por parejas: cada alumno estropea la configuración del compañero, que debe repararla con la consola de GRUB y la tecla `e`.
