# uLaunch components

## uSystem

uSystem is the **main process** - the actual, literal HOME menu replacement - and serves as a **backend** for the actual menu the user will interact with (uMenu), handling HOME menu functionality.

uSystem handles essential HOME menu functionality, like suspending/closing titles, closing applets, detecting power button or HOME button presses...

It also provides uMenu everything necessary via their `smi` communication system.

## uMenu

uMenu is a **library applet** (running temporarily over the eShop applet when launched) which is the HOME menu **the user will see and interact with**.

uMenu is launched and terminated by uSystem when necessary. In order to handle special HOME menu functionality (closing titles, launching them...) it communicates with uSystem via their `smi` communication system.

## uLoader

uLoader is a wrapper, a custom nx-hbloader implementation, which allows to easily **launch homebrew** in applet or application mode or even to **choose homebrews** as some sort of system file dialog.

## uManager

uManager is a homebrew NRO application used for controlling uLaunch. Here only those tasks which cannot be performed outside uLaunch (like enabling or disabling uLaunch itself) are controlled, while other more trivial settings (menu entries and so on) are controlled and managed on uLaunch itself.
