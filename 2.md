# 🐧 Resumen Linux — Comandos básicos

> **Ciclo:** ASIR · **Autor:** Manuel Domínguez
> Apuntes de referencia rápida para el examen.

---

## 📑 Índice

1. [Archivos importantes](#1--archivos-importantes)
2. [Información del sistema](#2--información-del-sistema)
3. [Acceso a un recurso compartido](#3--acceso-a-un-recurso-compartido)
4. [Ayuda](#4--ayuda)
5. [Historial](#5--historial)
6. [Los primeros comandos](#6--los-primeros-comandos)
7. [Desconectarse](#7--desconectarse)
8. [Apagar y reiniciar](#8--apagar-y-reiniciar)
9. [Alias](#9--alias)
10. [Editores de texto](#10--editores-de-texto)
11. [Visualizar ficheros](#11--visualizar-ficheros)
12. [Ficheros y directorios](#12--ficheros-y-directorios)
13. [Ínodos y enlaces](#13--ínodos-y-enlaces)
14. [Localizar archivos](#14--localizar-archivos)
15. [Empaquetar y comprimir](#15--empaquetar-y-comprimir)
16. [Filtros](#16--filtros)
17. [Permisos](#17--permisos)
18. [Sticky bit](#18--sticky-bit)
19. [PATH e instalación de paquetes](#19--path-e-instalación-de-paquetes)
20. [Claves públicas y privadas (SSH)](#20--claves-públicas-y-privadas-ssh)
21. [Montaje](#21--montaje)

---

## 1. 📂 Archivos importantes

| Comando / Archivo | Descripción | Ejemplo |
|---|---|---|
| `journalctl -f` | Logs del sistema | Apache: `journalctl -u apache2.service` |
| `/var/log/syslog` | Logs del sistema | No se instala por defecto: `apt install rsyslog` |
| `dmesg` | Registro en el arranque del sistema | |
| `/etc/network/interfaces`<br>`/etc/resolv.conf` | Configuración de la red en **Debian** | `systemctl restart networking.service` |
| `/etc/netplan/50-cloud-init.yaml` | Configuración de la red en **Ubuntu Server** | `netplan apply` |
| `/etc/hostname` | Configuración del nombre del equipo | |
| `/etc/hosts` | Configuración de los DNS local | `192.168.0.35 debian1` |
| `/etc/fstab` | Configuración de puntos de montaje | |
| `/etc/apt/sources.list` | Configuración de repositorios | |
| `.bashrc` `.bash_profile` `.bash_logout` | Configuración del terminal de usuario | |

---

## 2. 💻 Información del sistema

| Comando | Descripción | Ejemplo |
|---|---|---|
| `lsb_release -a` | Versión del sistema operativo | `cat /etc/os-release` |
| `gnome-shell --version` | Versión de GNOME | |
| `uname -a` | Información del S.O., núcleo y arquitectura | |
| `free` | Memoria RAM | `free -m` · `free -h` |
| `df -hT` | Sistemas de archivos montados | |
| `du -h nombrecarpeta` | Tamaño de una carpeta | `du -hs /home` → tamaño total |
| `lsblk` ; `fdisk -l` | Información de los discos | `blkid -s UUID` |

---

## 3. 🔗 Acceso a un recurso compartido

| Comando | Descripción |
|---|---|
| `smb://192.168.2.X/carpeta` | Conectarnos a una carpeta compartida |

---

## 4. 🆘 Ayuda

| Comando | Descripción | Ejemplo |
|---|---|---|
| `man comando` | Nos da la ayuda de un comando | `man 5 passwd` → muestra la ayuda del comando `passwd` en la **sección 5** |
| `whatis comando` | Breve descripción de un comando | |
| `apropos palabra` | Lista de comandos que contengan la palabra indicada | |

**Atajos dentro de `man`:**

| Tecla | Acción |
|---|---|
| `q` | Salir |
| `Av Pág` / `Re Pág` | Avanzar / retroceder página |
| `g` | Primera línea |
| `G` | Última línea |
| `H` | Ayuda del manual |
| `/cadena` | Buscar una cadena |
| `n` | Avanza a la siguiente búsqueda |
| `N` | Avanza a la anterior |

---

## 5. 🕘 Historial

| Comando | Descripción |
|---|---|
| `history` | Muestra el historial |
| `!Nº` | Ejecuta el comando del historial que se encuentra en la posición Nº |
| `Ctrl + r` | Busca un comando en el historial |
| `Ctrl + r` (otra vez) | Busca la siguiente coincidencia |
| `history -c` | Limpia el historial del terminal actual |

---

## 6. 🚀 Los primeros comandos

| Comando | Descripción |
|---|---|
| `clear` | Limpia la pantalla |
| `pwd` | Muestra el directorio actual |
| `whoami` | Indica el usuario actual |
| `tty` | Muestra el terminal en el que nos encontramos |
| `who` | Muestra los usuarios conectados |
| `last` | Las últimas conexiones realizadas |
| `comando1 ; comando2` | Ejecuta el primer comando y a continuación el segundo |
| `comando1 && comando2` | Ejecuta el primer comando y, si no hay error, ejecuta el segundo |

---

## 7. 🔒 Desconectarse

| Comando | Descripción |
|---|---|
| `exit` o `Ctrl + d` | Cierra la sesión |
| `Windows + L` | Bloquea la sesión actual |

---

## 8. ⏻ Apagar y reiniciar

| Comando | Descripción | Ejemplo |
|---|---|---|
| `# shutdown` | Apaga / reinicia el equipo | `# shutdown -r now` → reinicia el equipo inmediatamente<br>`# shutdown -h now` → apaga el equipo inmediatamente |
| `# poweroff` | Apaga el equipo | `# poweroff -f` → fuerza el apagado del equipo |
| `# reboot` | Reinicia el equipo | |

**Más opciones de `shutdown`:**

```bash
# shutdown -h +tiempo     # apaga el ordenador transcurrido un tiempo
# shutdown -h hora        # apaga el ordenador a una hora
# shutdown -c             # cancela la orden de apagado
# shutdown -h +15 El sistema se va a apagar. Disculpe las molestias.
```

---

## 9. 🏷️ Alias

| Comando | Descripción | Ejemplo |
|---|---|---|
| `alias` | Ver los alias del usuario | |
| `alias nombre_alias='comando'` | Creación de un alias de forma **temporal** | `alias limpiar='clear'`<br>`alias fecha='date'` |
| `unalias nombre_alias` | Borra el alias de forma temporal | |
| `.bashrc` | En este fichero se crean los alias de forma **permanente** | |

---

## 10. ✏️ Editores de texto

| Editor | Configuración |
|---|---|
| **Nano** | `/etc/nanorc` |
| **Vi / Vim** | |

---

## 11. 👀 Visualizar ficheros

| Comando | Descripción | Ejemplo |
|---|---|---|
| `cat` | Visualiza el contenido de un fichero | `cat -n prueba` → muestra el archivo con las líneas enumeradas |
| `head` | Visualiza las primeras 10 líneas de un fichero | `head -n 5 prueba` → muestra las primeras 5 líneas |
| `tail` | Visualiza las últimas 10 líneas de un fichero | `tail -n 5 prueba` → muestra las últimas 5 líneas<br>`tail -f archivo` → lo mantiene abierto y vemos los cambios |
| `diff` | Muestra las diferencias entre dos ficheros | `diff -y fichero1 fichero2` → muestra las diferencias en dos columnas |
| `wc` | Cuenta líneas, palabras y bytes (caracteres) | `wc archivo`<br>`wc -l archivo` → cuenta el número de líneas |

---

## 12. 📁 Ficheros y directorios

### `cd` — Acceder a un directorio

| Comando | Descripción |
|---|---|
| `cd` | Nos lleva al directorio de trabajo |
| `cd ..` | Accedemos al directorio padre |
| `cd .` ó `cd ./` | Accedemos al propio directorio |

### `ls` — Mostrar el contenido de un directorio

| Comando | Descripción |
|---|---|
| `ls -l` | Listado largo: permisos, nº de enlaces, … |
| `ls -a` | Muestra todos los archivos, incluidos los ocultos (empiezan por `.`) |
| `ls -R` | Listado recursivo |
| `ls -d` | Muestra los nombres de los directorios como otros archivos en vez de listar su contenido |

### Crear, borrar, copiar y mover

| Comando | Descripción | Ejemplo |
|---|---|---|
| `mkdir directorio` | Crea un directorio | |
| `mkdir -p directorio` | Crea directorios intermedios | |
| `rm -r directorio\|fichero` | Borra un archivo o directorio (aunque esté lleno) | `rm -rf directorio` → fuerza el borrado del directorio |
| `cp origen destino` | Copia archivos | |
| `cp -r origen destino` | Copia directorios, aunque estén llenos | |
| `mv` | Mueve o renombra archivos o directorios | |

---

## 13. 🔗 Ínodos y enlaces

| Comando | Descripción |
|---|---|
| `ls -i nombre_archivo` | Muestra el inodo del archivo |
| `ln origen destino` | Crea un enlace **duro** o físico |
| `ln -s origen destino` | Crea un enlace **blando** (simbólico) |

---

## 14. 🔎 Localizar archivos

| Comando | Descripción | Ejemplo |
|---|---|---|
| `find [ruta] [criterio] [acción] \;` | Busca un archivo y realiza una acción | `find / -iname "joe*" -exec cp {} /home/heidi \;` |

---

## 15. 📦 Empaquetar y comprimir

### `zip`

```bash
zip archivo.zip ficheros_a_comprimir      # Comprimir
unzip -v archivo.zip                      # Visualizar
unzip archivo.zip -d Directorio_destino   # Descomprimir
```

### `tar.gz` — Empaqueta y comprime

```bash
tar -zcvf archivo.tar.gz archivos_origen  # Empaquetar y comprimir
tar -ztvf archivo.tar.gz                  # Visualizar
tar -zxvf archivo.tar.gz -C destino       # Descomprimir y desempaquetar
```

### `tar.bz2` — Empaqueta y comprime

```bash
tar -jcvf archivo.tar.bz2 archivos_origen # Empaquetar y comprimir
tar -jtvf archivo.tar.bz2                 # Visualizar
tar -jxvf archivo.tar.bz2 -C destino      # Descomprimir y desempaquetar
```

---

## 16. 🧰 Filtros

### `sort` — Ordena

```bash
sort -t[separador] -k[nº campo] fichero
```

- `-t` → separador de campos
- `-k` → nº del campo a ordenar
- Cuando el separador de campos es un **espacio o un tabulador** no hay que indicar nada.

```bash
sort -t, -k2 prueba        # ordena por el campo 2
sort -t: -k 2,4 prueba     # ordena por los campos 2, 3 y 4
sort -t: -k2 -k4 prueba    # ordena primero por el 2 y luego por el 4
```

### `tr` — Cambia unos caracteres por otros

```bash
tr [opciones] conj1 conj2
comando | tr [opciones] conj1 conj2
```

| Opción | Descripción |
|---|---|
| `-s` | Sustituye un conjunto de caracteres repetidos por uno solo |
| `-c` | Sustituye todos los caracteres que **no** se especifiquen en el conj1 (lo contrario a lo que se indique) |
| `-d` | Elimina caracteres |

### `sed` — Sustituye una cadena por otra

```bash
sed s/cadena1/cadena2/ archivo_entrada     # Modifica las apariciones de cadena1 por cadena2 (una por línea)
sed s/cadena1/cadena2/g archivo_entrada    # Con g modifica TODAS las apariciones de una línea
```

### `grep` — Busca coincidencias en un fichero

```bash
grep [opciones] patrón fichero
cat fichero | grep [opciones] patrón
```

| Opción | Descripción |
|---|---|
| `-i` | Ignora mayúsculas o minúsculas |
| `-v` | Devuelve las líneas que **no** contienen el patrón |
| `-c` | Cuenta las líneas en las que se ha encontrado el patrón |
| `-r` | Busca una cadena en una estructura de directorios |
| `-w` | Selecciona aquellas líneas que contienen exactamente esa cadena |

### `cut` — Extrae campos de un fichero

```bash
cut -d[separador] -f[campo] fichero
cat fichero | cut -d[separador] -f[campo]
```

- `-d` → separador de campos
- `-f` → campo a extraer
- Cuando el separador de campos es un **tabulador** no hay que indicar nada. Si es un **espacio** debe ir entre `' '`.

```bash
cat prueba | cut -d: -f1,3,5     # Selecciona los campos 1, 3 y 5
cat prueba | cut -d' ' -f3-5     # Selecciona los campos 3, 4 y 5
```

### `paste` — Une varios archivos, línea por línea

```bash
paste -d: fichero1 fichero2
```

- `-d:` indica el separador que utilizará para unir los dos ficheros.

### `awk` — Extrae campos que cumplan una determinada condición

```bash
awk -F[separador] '[condición] {orden}' fichero
```

**Operaciones lógicas:** `&&` → operación **Y** · `||` → operación **OR**

```bash
awk -F: '{print $5 "-" $4}' fichero         # Extrae el campo 5 y el campo 4, separados por -
awk -F: '{print $0}' fichero                # Extrae todos los campos
awk -F: '$1==1000 {print $2}' fichero       # Si el campo 1 es igual a 1000, extrae el campo 2
awk -F: '$1=1000 {print $2}' fichero        # Asígnale al campo 1 el valor 1000 y después muestra el campo 2
awk -F: '$5 > 100 && $5 <= 200 {print $8}' fichero   # Si el campo 5 es mayor que 100 y menor o igual que 200, extrae el campo 8
awk -F: '$2!="ES" {print $1}' fichero       # Si el campo 2 es distinto de ES, extrae el campo 1
```

### `join` — Une ficheros

**Condiciones para unirlos:**

- Los ficheros deben tener un campo en común.
- Los ficheros deben estar ordenados por ese campo.

```bash
join -t[delimitador] -1 [campo común 1er fichero] -2 [campo común 2º fichero] fichero1 fichero2
```

---

## 17. 🔐 Permisos

| Comando | Descripción | Ejemplo |
|---|---|---|
| `id` | Muestra el uid y gid de un usuario | |
| `chmod` | Da permisos a un archivo. `-R` → de forma recursiva | `chmod 746 agua`<br>`chmod u=rwx,g+r agua` |
| `umask` | Nos da la máscara. En `.bashrc` → la cambiamos **permanentemente** | `umask xxx` → cambia la máscara temporalmente |
| `chown [opciones] usuario_nuevo[:grupo_nuevo] fichero` | Cambia un fichero de usuario y/o grupo | `chown -R www-data:www-data *` |

**Referencia para `chmod`:**

| Quién | Letra | | Permiso | Letra |
|---|---|---|---|---|
| Usuario | `u` | | Lectura | `r` |
| Grupo | `g` | | Escritura | `w` |
| Otros | `o` | | Ejecución | `x` |

---

## 18. 📌 Sticky bit

| Comando | Descripción | Ejemplo |
|---|---|---|
| Sticky bit | Aplicado a un directorio hará que los archivos creados en él sólo puedan ser borrados por su propietario | `chmod o+t prueba` |

---

## 19. 📥 PATH e instalación de paquetes

### Variable `PATH`

Esta variable contiene una lista de directorios donde el sistema buscará los archivos ejecutables.

```bash
echo $PATH

# Añadir un directorio nuevo al PATH
export PATH=$PATH:nuevo_directorio      # al final
export PATH=nuevo_directorio:$PATH      # al principio
```

### Gestión de paquetes (APT)

| Acción | Comando |
|---|---|
| **Actualizar** lista de paquetes | `# apt-get update` |
| **Actualizar** paquetes | `# apt-get upgrade` |
| **Actualizar** distribución | `# apt-get dist-upgrade` |
| **Instalar** | `# apt-get install paquete` |
| **Reinstalar** | `# apt-get install --reinstall paquete` |
| **Eliminar** | `# apt-get remove paquete` |
| **Eliminar** (con configuración) | `# apt-get remove --purge paquete` |
| **Caché** `/var/cache/apt/archives` | `# apt-get clean` |
| **Caché** `/var/cache/apt/archives` | `# apt-get autoclean` |
| **Búsqueda** | `# apt-cache search palabra\|patrón` |
| **Información** sobre un paquete | `apt show nombrePaquete` |
| **Versión instalada** | `apt policy nombrePaquete` |

---

## 20. 🔑 Claves públicas y privadas (SSH)

| Comando | Descripción | Ejemplo |
|---|---|---|
| `ssh-keygen` | Genera un par de claves pública y privada | |
| `ssh-copy-id` | Copia la clave pública a un servidor remoto | `ssh-copy-id -i clavepublica root@IPremota` |

---

## 21. 💽 Montaje

| Comando | Descripción | Ejemplo |
|---|---|---|
| `mount` | Montaje | `mount` ; `mount /dev/sda1 /mnt` |
| `chroot` | Se utiliza para cambiar el directorio raíz | `chroot /mnt` |
