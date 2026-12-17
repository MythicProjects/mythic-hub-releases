<p align="center">
  <img src="images/icon.png" width="96" alt="">
</p>

<h1 align="center">Mythic Hub</h1>

<p align="center">
  Trabajos de clientes, proyectos propios y documentación en un mismo sitio, con sus tareas,<br>
  y sincronizados entre tus equipos por la red local. Sin cuentas ni nube.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Descargar la última versión</b></a> ·
  <a href="#instalar">Instalar</a> ·
  <a href="#sincronizar-dos-equipos">Sincronizar</a> ·
  <a href="../../issues">Avisar de un problema</a> ·
  <a href="#english">English</a>
</p>

![Proyectos](images/projects.png)

## Qué hace

- **Work, Proyectos y Documentos.** Cada carpeta es una tarjeta con portada, etiqueta de color y
  progreso. Se abre con su programa (Blender, Unity, VS Code, Affinity, Obsidian), y sus archivos
  principales (`.blend`, `project.godot`, `.psd`…) se fijan para abrirlos con un clic.
- **Tareas.** «Hoy» reúne lo vencido y lo pendiente de todos los proyectos. Se guardan en formato
  Obsidian Tasks, así que también se editan desde Obsidian.
- **Horas.** Cronómetro y registro de horas en los trabajos de clientes.
- **Archivos.** Explorador del proyecto dentro de la app: mover, renombrar, fijar los archivos
  sin pasar por el explorador del sistema.
- **Documentos.** Lee y edita vaults de Obsidian: vista dividida, enlaces `[[…]]` que se
  actualizan al renombrar o mover, imágenes, carpetas y búsqueda.
- **Sincronización.** Entre tus equipos por la red local, con Syncthing integrado. Eliges qué
  proyectos se sincronizan; nada sale de tu red.
- **Personalización.** 10 temas, modo claro y oscuro, tu logo y tu nombre.

Todo son carpetas y archivos normales: la app solo añade una carpeta `.mythic` con las tareas y
la configuración de cada proyecto. Si un día dejas de usarla, tus archivos siguen igual.

![Documentos](images/docs.png)

## Instalar

Descarga el archivo de tu sistema en [Releases](../../releases/latest), en «Assets».

### Windows 10 / 11 (64 bits)

1. Descarga `mythic-hub-<versión>-win-x64.exe` y ábrelo.
2. El instalador no está firmado, así que Windows puede avisar con SmartScreen:
   **Más información → Ejecutar de todas formas**.
3. La primera vez que sincronices, Windows pregunta por el firewall: permite **Redes privadas**.

### Linux (64 bits)

**AppImage** (cualquier distribución, se actualiza sola):

```bash
chmod +x mythic-hub-<versión>-linux-x86_64.AppImage
./mythic-hub-<versión>-linux-x86_64.AppImage
```

Si no arranca, instala FUSE 2 (`sudo pacman -S fuse2` en Arch/CachyOS, `sudo apt install libfuse2` en Ubuntu/Debian).

**Paquete para Arch / CachyOS** (aparece en el menú; se actualiza a mano):

```bash
sudo pacman -U mythic-hub-<versión>-linux-x64.pacman
```

## Actualizaciones

En Windows y con el AppImage, la app busca versiones nuevas al arrancar y cada 6 horas, las
descarga en segundo plano y te ofrece **Reiniciar y actualizar**. Con el paquete `.pacman`,
descarga la nueva versión e instálala con el mismo comando.

## Sincronizar dos equipos

1. Abre Mythic Hub en los dos equipos, conectados a la misma red.
2. En uno de ellos, **Sincronización → Equipos**: el otro aparece en «Mythic Hub en tu red».
   Pulsa **Conectar**, y en el otro **Aceptar**. Si no aparece, usa «Añadir por ID».
3. Activa el interruptor de cada proyecto que quieras compartir. En el otro equipo eliges en qué
   carpeta guardarlo.

Usa el puerto **22100** (TCP y UDP) y el **21027** (UDP) para encontrar equipos en la red. Si tienes
un firewall en Linux, ábrelos:

```bash
sudo ufw allow 22100 && sudo ufw allow 21027/udp
```

La sincronización solo funciona dentro de tu red local: no usa servidores externos.

## Problemas y sugerencias

Abre un [issue](../../issues/new/choose) con la versión (Ajustes › Aplicación), tu sistema y
qué ha pasado.

## Licencia

Mythic Hub es **gratuito** pero **no es código abierto**: puedes usarlo libremente, también para
trabajar, pero no copiarlo, modificarlo, redistribuirlo ni venderlo. Texto completo en
[LICENSE.txt](LICENSE.txt) y dentro de la app (Ajustes › Licencia). Los componentes de terceros
(Electron, Syncthing…) conservan sus propias licencias (Ajustes › Terceros).

Este repositorio solo contiene los instaladores; el código fuente es privado.

---

## English

**Mythic Hub** keeps client work, personal projects and documentation in one place, with their
tasks, and syncs them between your computers over your local network. No accounts, no cloud.

- **Download:** [latest release](../../releases/latest). Windows 10/11: the `.exe` installer
  (unsigned: *More info → Run anyway*). Linux: the `.AppImage` (any distro, updates itself) or the
  `.pacman` package for Arch/CachyOS.
- **Updates:** Windows and AppImage update themselves; the `.pacman` package is updated by hand.
- **Sync:** pair two computers in *Sincronización → Equipos* and switch on each project to share.
  Uses ports 22100 (TCP/UDP) and 21027 (UDP), local network only.
- **Your data:** plain folders and files; the app only adds a `.mythic` folder per project.
- **License:** free to use, including for work; closed source, no copying, modifying or
  redistribution. See [LICENSE.txt](LICENSE.txt).
- The interface is in Spanish.

© 2026 Mythic Projects
