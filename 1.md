# 🐧 Ud2.1 — Introducción a Linux

> **CFGS Administración de Sistemas Informáticos en Red (ASIR)**
> **Módulo:** Implantación de Sistemas Operativos · **Autor:** Manuel Domínguez

---

## 📑 Índice

1. [Introducción](#1--introducción-a-linux)
2. [Breve historia de Linux](#2--breve-historia-de-linux)
3. [Características del S.O. Linux](#3--características-del-so-linux)
4. [Distribuciones en Linux](#4--distribuciones-en-linux)
5. [Debian](#5--debian)

---

## 1. 🧭 Introducción a Linux

- La elección de un S.O. es una **decisión importante**.
- Hasta hace poco, la única alternativa era **Windows**.
- Instalar otro S.O. distinto a Windows se dejaba para **usuarios avanzados**.
- Actualmente, gracias a que Linux incorpora **instaladores gráficos**, la instalación se ha ido simplificando.

---

## 2. 📜 Breve historia de Linux

- A principios de los años **70** se buscaba un **S.O. multitarea, multiusuario, con un sistema de archivos fiable**.
- **Dennis Ritchie y Ken Thompson** sacan la 1ª versión de un nuevo S.O. al que llamaron **UNIX**.
- En **1982** se puso a la venta la primera versión comercial de UNIX.
- **No se podía estudiar el código fuente.**
- **Andrew Tanenbaum** saca una variante educativa de UNIX, llamada **MINIX**, pero sin ningún tipo de prohibición.
- En **1991**, **Linus Torvalds** desarrolla un nuevo S.O. llamado **LINUX**.
- En **1992**, Linus añadió Linux al **proyecto GNU de Richard Stallman**, naciendo así **GNU/LINUX**.

### ⏳ Línea temporal

| Año | Hito |
|---|---|
| Años 70 | Se busca un S.O. multitarea, multiusuario y con sistema de archivos fiable |
| 1969 | Nace **Unix** en los laboratorios Bell (AT&T) |
| 1982 | Primera versión comercial de UNIX (código fuente cerrado) |
| — | Tanenbaum crea **MINIX** (variante educativa, sin prohibiciones) |
| 1991 | **Linus Torvalds** desarrolla **Linux** |
| 1992 | Linux se añade al proyecto **GNU** de Richard Stallman → **GNU/Linux** |

### 1️⃣ Unix: el original

- **Nacimiento:** 1969, en los laboratorios Bell (AT&T).
- **Creador principal:** Ken Thompson, Dennis Ritchie y otros.
- **Código fuente:** originalmente **propietario y cerrado**.
- **Ejemplos actuales de sistemas Unix certificados:**
  - **AIX** (IBM)
  - **HP-UX** (Hewlett-Packard)
  - **Solaris** (Oracle)
  - **BSD** (FreeBSD, OpenBSD, NetBSD derivan de Unix)

> **En resumen:** Unix fue el **sistema operativo padre**, diseñado para ser **multitarea, multiusuario y estable**.

### 2️⃣ Linux: el clon libre

- **Nacimiento:** 1991, creado por **Linus Torvalds**.
- **Inspiración:** Unix, pero **reescrito desde cero**, sin usar su código propietario.
- **Licencia:** Libre (**GPL**).
- **Ejemplos de distribuciones Linux:** Ubuntu, Debian, Fedora, Red Hat, Arch, etc.

> Así que Linux **no es Unix**, pero sí es **"Unix-like"** (similar a Unix).
> Comparte **la misma filosofía, estructura jerárquica de archivos, comandos y conceptos**.

### 🧩 GNU + Linux = GNU/Linux

A partir de que Linus añadió Linux al proyecto GNU de Richard Stallman, el **núcleo** de LINUX se rodeó de **comandos, utilidades, programas y aplicaciones**.

```text
   GNU                    LINUX                 GNU/Linux
(comandos,          +    (núcleo /       =    Sistema operativo
 utilidades,                kernel)             completo
 programas y
 aplicaciones)
```

---

## 3. ⚙️ Características del S.O. Linux

- ✅ **Multiusuario.**
- ✅ **Multitarea.**
- ✅ **Uso de bibliotecas compartidas:** los programas ejecutables pueden compartir librerías, de forma que los programas ocupan menos espacio.
- ✅ **Multiplataforma:** `amd64`, `arm64`, `i386`, `ia64`, `powerpc`, etc.
- ✅ **Soporta varios sistemas de ficheros:** `ext4`, `ntfs`, etc.
- ✅ **Soporta consolas virtuales:** desde el mismo puesto de trabajo podemos abrir varias sesiones y ejecutar en cada una de ellas uno o varios programas.
- ✅ **Utiliza sistemas gráficos** como **X Window System** o **Wayland** (más moderno y eficiente).

### 🏗️ Capas del sistema en Linux

Piensa en el sistema gráfico de Linux como un **"pastel por capas"**:

```text
Aplicaciones gráficas (Firefox, LibreOffice, etc.)
Aplicaciones de terminal (bash, zsh, etc.)
        ↓
Shell gráfica (GNOME Shell, Plasma Shell, etc.)
        ↓
Entorno de escritorio (GNOME, KDE, XFCE, etc.)
        ↓
Servidor gráfico (Wayland o X11)
        ↓
Shell de línea de comandos (bash, zsh, etc.)
        ↓
Kernel de Linux
        ↓
Hardware
```

| Capa | Ejemplo | Función |
|---|---|---|
| **Kernel** | Linux | Controla el hardware (CPU, memoria, etc.) |
| **Servidor gráfico** | X11 (Xorg) / Wayland | Se comunica con el kernel para mostrar ventanas, gráficos y manejar el ratón/teclado |
| **Entorno de escritorio** | GNOME, KDE Plasma, XFCE, Cinnamon… | Ofrece la interfaz visual (menús, ventanas, paneles, iconos) |

### 🐚 Shell (bash, zsh, etc.)

- Actúa como **intermediaria entre el usuario y el núcleo** del sistema.
- **Lee e interpreta** las órdenes suministradas por el usuario y **se las pasa al núcleo** para su ejecución.

### 🧠 Núcleo o Kernel

- **Controla y gestiona** todos los recursos del sistema.
- **Planifica y coordina** los procesos en ejecución.
- **Maneja directamente el hardware** (CPU, memoria, dispositivos, etc.).

```text
┌─────────────────────────┐
│      Applications       │
└────────────┬────────────┘
             ↕
┌─────────────────────────┐
│         Kernel          │
└──────┬───────┬───────┬──┘
       ↕       ↕       ↕
     CPU    Memory   Devices
```

---

## 4. 📦 Distribuciones en Linux

> ### **Distribución = núcleo + shell + conjunto de aplicaciones**

Una distribución de GNU/Linux es una variante del sistema operativo Linux que **integra el núcleo (kernel) junto con un conjunto de paquetes de software seleccionados para satisfacer las necesidades de un grupo específico de usuarios**. De este modo, surgen ediciones orientadas al **hogar**, a **entornos empresariales** o a **servidores**.

Las distribuciones pueden estar formadas exclusivamente **por software libre**, o bien **incluir aplicaciones y controladores privativos** para mejorar la compatibilidad con cierto hardware o programas.

**Algunas distribuciones conocidas:**

| | | | |
|---|---|---|---|
| Ubuntu | Debian | Fedora | Kali Linux |
| Linux Mint | Arch Linux | Red Hat | |

---

## 5. 🌀 Debian

El **Proyecto Debian** es una comunidad global de **desarrolladores y usuarios** que trabajan de forma **colaborativa** para crear un sistema operativo completamente **libre**.

Este sistema se llama **Debian GNU/Linux**.

A diferencia de otras distribuciones, Debian **no persigue fines comerciales**. Su desarrollo es independiente y **gestionado por voluntarios**, aunque cuenta con el **apoyo de varias organizaciones** que ofrecen infraestructura y recursos.

Debian incluye **más de 59 000 paquetes** de **software precompilado**. Todo este software se distribuye de **forma gratuita y bajo licencias libres**.

### 📝 Ejercicio

Consulta la página oficial de Debian GNU/Linux (<https://www.debian.org/>) y contesta:

1. **¿Quién es el creador de Debian?** ➜ Ver sección *"About Debian"* (al final).
2. **¿Cuándo nace el proyecto Debian?** ➜ Ver sección *"About Debian"*.
3. **Arquitecturas que soporta Debian GNU/Linux** ➜ Buscar: *"architecture"* o *"Supported Architectures"*.
4. **¿Cuál te bajarías para tu equipo? ¿Quién usa Debian?** ➜ Ver sección *"About Debian"*.
5. **¿Cuál es la última versión de Debian?** ➜ Ver sección *"How to get Debian"* → *Imágenes ISO*.

### 🌿 Ramas de Debian

Debian mantiene siempre **al menos tres versiones activas** de su sistema operativo: **estable (stable)**, **en pruebas (testing)** e **inestable (unstable)**.

| Rama | Descripción |
|---|---|
| 🟢 **Estable (Stable)** | Es la **versión oficial y recomendada** para la mayoría de los usuarios. Contiene paquetes exhaustivamente probados y se utiliza principalmente en **entornos de producción**, donde la estabilidad es prioritaria. |
| 🟡 **En pruebas (Testing)** | Incluye paquetes que **aún no han sido incorporados a la versión estable**, pero que se están preparando para ello. Su principal ventaja es que ofrece **versiones más recientes del software**, aunque con un riesgo ligeramente mayor de errores. |
| 🔴 **Inestable (Unstable)** | También conocida como **"Sid"**, es la rama donde se realiza el **desarrollo activo** de Debian. Está pensada para **desarrolladores y usuarios avanzados** que desean probar las últimas versiones y contribuir al proyecto. |

**Flujo de los paquetes entre ramas:**

```text
Desarrollo y pruebas iniciales
            │
            ▼
┌───────────────────────────┐
│ Inestable (unstable)      │
│ → Rama "Sid"              │
│ Paquetes nuevos,          │
│ recién incorporados       │
└─────────────┬─────────────┘
              │
  (Si no se detectan errores graves)
              ▼
┌───────────────────────────┐
│ En pruebas (testing)      │
│ Paquetes candidatos       │
│ a la próxima versión      │
└─────────────┬─────────────┘
              │
  (Tras validación y congelación)
              ▼
┌───────────────────────────┐
│ Estable (stable)          │
│ Versión oficial           │
│ y recomendada             │
└───────────────────────────┘
```

### 🎬 Los nombres de Debian: Toy Story

*Toy Story* es una **película de animación** estrenada en **Estados Unidos el 22 de noviembre de 1995**.
Todas las versiones de **Debian** toman su nombre de **personajes de *Toy Story***, en homenaje a esta película.

| Versión | Nombre | Fecha | Personaje |
|---|---|---|---|
| Debian 1.2 | **Rex** | diciembre 1996 | dinosaurio de plástico |
| Debian 1.3 | **Bo** | junio 1997 | Bo Peep, la pastora |
| Debian 2.0 | **Hamm** | julio 1998 | cerdito hucha |
| Debian 2.1 | **Slink** | marzo 1999 | perrito Slinky |
| Debian 2.2 | **Potato** | agosto 2000 | Señor Cara de Papa |
| Debian 3.0 | **Woody** | julio 2002 | protagonista de *Toy Story* |
| Debian 3.1 | **Sarge** | junio 2005 | sargento de los soldados verdes |
| Debian 4.0 | **Etch** | abril 2007 | pizarra mágica |
| Debian 5.0 | **Lenny** | febrero 2009 | binoculares de cuerda |
| Debian 6.0 | **Squeeze** | febrero 2011 | alienígenas verdes de tres ojos |
| Debian 7.0 | **Wheezy** | mayo 2013 | pingüino de goma con pajarita roja |
| Debian 8.0 | **Jessie** | abril 2015 | muñeca vaquera |
| Debian 9.0 | **Stretch** | junio 2017 | pulpo elástico |
| Debian 10.0 | **Buster** | julio 2019 | perro de Andy |
| Debian 11.0 | **Bullseye** | agosto 2021 | caballo de madera de Woody |
| Debian 12.0 | **Bookworm** | junio 2023 | gusanito verde de *Toy Story 3* |
| Debian 13.0 | **Trixie** | agosto 2025 | dinosaurio azul de *Toy Story 3* |

### 💡 ¿Por qué usamos Debian?

> *"Usamos Debian porque es una distribución **estable, libre y universal**, sobre la que se basan muchas otras.*
> *Es perfecta para aprender cómo funciona Linux desde su base y para formar administradores competentes en cualquier entorno."*

### 🚀 Anécdota: la NASA y Debian

*(Fuente: 20 minutos, 2013 — "La NASA cambia Windows por Linux en la Estación Espacial Internacional (ISS)")*

En **2013**, la NASA decidió **migrar los portátiles de la Estación Espacial Internacional (ISS)** de **Windows XP a Debian GNU/Linux**.

El motivo fue claro:

> *"Necesitábamos un **sistema operativo estable, seguro** y que pudiéramos controlar internamente."*

Con Debian, los ingenieros lograron un entorno más **fiable y personalizable**, ideal para trabajar en un lugar donde **reiniciar un ordenador no es una opción sencilla** 😄.

> **Si Debian es lo bastante estable para la NASA, ¡también lo es para nuestros servidores!**
