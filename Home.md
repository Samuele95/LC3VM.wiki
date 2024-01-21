![lc3-high-resolution-color-logo](https://github.com/Samuele95/LC3VM/assets/94041647/7f30e97a-e248-46cc-91bf-ae1aaa2bc788)

Implementation of a LC3 Virtual Machine, with a simple Operating System, based on https://www.jmeiners.com/lc3-vm/.

## Before starting
**Please, read carefully the instructions in the [How it works](https://github.com/Samuele95/LC3VM/wiki/How-it-works) section. They contain important information regarding how to write and compile programs**

This program has been implemented through Linux system calls and POSIX synchronization API. Therefore, it actually can 
run in an environment where those functionalities are available. Additionally, the terminal version makes use of the Debian default call
```x-terminal-emulator``` to launch a shell for the program-execution environment. The shell environment is set through 
the macro ```SH_COMMAND``` in the ```vm/os.h``` file. If you wish to use another kind of terminal emulator, just change the value 
associated to the macro.

## Credits
The following projects have been embedded to this application, in order to use their functionalities:
- [gtk-notepad](https://github.com/JadedTuna/gtk-notepad.git) by [JadedTuna](https://github.com/JadedTuna), as an embedded text editor in the GUI version of the program;
- [texor](https://github.com/kyletolle/texor.git) by [kyletolle](https://github.com/kyletolle) , as an embedded terminal text editor;
- GNOME's [vte](https://github.com/GNOME/vte.git), Virtual TErminal embedded in GTK application;

![lc3screen](https://github.com/Samuele95/LC3VM/assets/94041647/f6c6872f-d6d6-486c-a690-e02e84995437)