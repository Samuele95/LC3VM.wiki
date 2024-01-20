# Software architecture
Application is divided into four autonomous modules as follows. 
Implementation details are given in the [About](https://github.com/Samuele95/LC3VM/wiki/About) section

![arch](https://github.com/Samuele95/LC3VM/assets/94041647/412f9a9a-1bb7-4f2e-a788-77662a886cd0)

# Technologies used
The following technologies, tools and project have been used:
- C language, with POSIX libraries;
- Make build system
- Flex and Bison tools for compiler generation;
- GTK libraries for user interface;
- GNOME's [vte](https://github.com/GNOME/vte.git), Virtual TErminal embedded in GTK application;
- Netcat and Bash for the file exchanging module
- [gtk-notepad](https://github.com/JadedTuna/gtk-notepad.git) by [JadedTuna](https://github.com/JadedTuna), as an embedded text editor in the GUI version of the program;
- [texor](https://github.com/kyletolle/texor.git) by [kyletolle](https://github.com/kyletolle) , as an embedded terminal text editor. 