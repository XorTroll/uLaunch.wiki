# uLaunch components

## QDaemon

QDaemon is the **main process** (the actual, literal HOME menu replacement), and serves as a **backend or daemon** for the actual menu the user will interact with.

QDaemon handles vital HOME menu functionality, like suspending/closing titles, closing applets, detecting power button or HOME button presses...

It also provides the menu everything necessary via their communication system.

## QMenu

QMenu is a **library applet** (using eShop applet as donor FWIW) which is the HOME menu **the user will see and interact with**.

QMenu is launched and closed by QDaemon when necessary. In order to handle special HOME menu functionality (closing titles, launching them...) it communicates with QDaemon via their communication system.

## QHbTarget

These two processes (one is a library applet and the other one a -system- application) handle **homebrew launching** for uLaunch. Their common code is a barely edited port of nx-hbloader.

One is used when launching homebrew as applet, and the other one as application.

## uViewer

uViewer is the PC toolbox for uLaunch. Has two main purposes:

- Receiving and **displaying the console's screen** if uLaunch has that option enabled and it's connected over USB.

- **Creating new custom main menu entries** with the help of custom plugins, providing a RetroArch one for really simple ROM forwarder generation.