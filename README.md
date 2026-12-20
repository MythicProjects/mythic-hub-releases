<p align="center">
  <img src="images/icon.png" width="96" alt="">
</p>

<h1 align="center">Mythic Hub</h1>

<p align="center">
  Trabajos de clientes, proyectos propios y documentación en un mismo sitio,<br>
  con sus tareas, horas y archivos. Sin cuentas ni nube.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Descargar la última versión</b></a> ·
  <a href="#instalar">Instalar</a> ·
  <a href="#varios-equipos">Varios equipos</a> ·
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
- **Personalización.** 10 temas, modo claro y oscuro, tu logo y tu nombre.

Todo son carpetas y archivos normales: la app solo añade una carpeta `.mythic` con las tareas, el
registro y la ficha de cada proyecto. Si un día dejas de usarla, tus archivos siguen igual.

![Documentos](images/docs.png)

## Instalar

Descarga el archivo de tu sistema en [Releases](../../releases/latest), en «Assets».

### Windows 10 / 11 (64 bits)

1. Descarga `mythic-hub-<versión>-win-x64.exe` y ábrelo.
2. El instalador no está firmado, así que Windows puede avisar con SmartScreen:
   **Más información → Ejecutar de todas formas**.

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

## Varios equipos

La app no sincroniza nada: usa la herramienta que prefieras (Syncthing, Nextcloud, una carpeta en
la nube…) para tener las mismas carpetas en todos tus equipos. Como cada proyecto guarda sus
tareas, registro y ficha en su carpeta `.mythic`, en cada equipo basta con añadir la carpeta una vez
(**Añadir carpeta** en su sección) y verás lo mismo.

Si cambias las tareas de un proyecto en dos equipos a la vez y tu herramienta deja dos versiones,
la app las une sola sin perder ninguna.

## Problemas y sugerencias

Abre un [issue](../../issues/new/choose) con la versión (Ajustes › Aplicación), tu sistema y
qué ha pasado.

## Licencia

Mythic Hub es **gratuito** pero **no es código abierto**: puedes usarlo libremente, también para
trabajar, pero no copiarlo, modificarlo, redistribuirlo ni venderlo. Texto completo en
[LICENSE.txt](LICENSE.txt) y dentro de la app (Ajustes › Licencia). Los componentes de terceros
(Electron, CodeMirror…) conservan sus propias licencias (Ajustes › Terceros).

Este repositorio solo contiene los instaladores; el código fuente es privado.

---

## English

**Mythic Hub** keeps client work, personal projects and documentation in one place, with their
tasks, hours and files. No accounts, no cloud.

- **Download:** [latest release](../../releases/latest). Windows 10/11: the `.exe` installer
  (unsigned: *More info → Run anyway*). Linux: the `.AppImage` (any distro, updates itself) or the
  `.pacman` package for Arch/CachyOS.
- **Updates:** Windows and AppImage update themselves; the `.pacman` package is updated by hand.
- **Several computers:** the app does not sync; use your own tool (Syncthing, Nextcloud…). Each
  project keeps its tasks and settings in its `.mythic` folder, so every computer sees the same.
- **Your data:** plain folders and files; the app only adds a `.mythic` folder per project.
- **License:** free to use, including for work; closed source, no copying, modifying or
  redistribution. See [LICENSE.txt](LICENSE.txt).
- The interface is in Spanish.

© 2026 Mythic Projects
