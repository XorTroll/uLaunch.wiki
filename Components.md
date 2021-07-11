# uLaunch components

## uDaemon

uDaemon is the **main process** - the actual, literal HOME menu replacement - and serves as a **backend** for the actual menu the user will interact with (uMenu), handling HOME menu functionality.

uDaemon handles essential HOME menu functionality, like suspending/closing titles, closing applets, detecting power button or HOME button presses...

It also provides uMenu everything necessary via their `dmi` communication system.

## uMenu

uMenu is a **library applet** (runnign over the eShop applet) which is the HOME menu **the user will see and interact with**.

uMenu is launched and terminated by uDaemon when necessary. In order to handle special HOME menu functionality (closing titles, launching them...) it communicates with uDaemon via their `dmi` communication system.

## uHbTarget

Essentially, uHbTarget is a wrapper, a custom nx-hbloader version, which is compiled into 3 builds, one for each kind of process type, to be able to easily **launch homebrew** in applet or application mode.

## uViewer

uViewer is the PC toolbox for uLaunch. Has two main purposes:

- Receiving and **displaying the console's screen** if uLaunch has that option enabled and it's connected over USB.

- **Creating new custom main menu entries** with the help of custom plugins, providing a RetroArch one for really simple ROM forwarder generation.