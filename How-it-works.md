## Brief description
The main process of the program is a basic OS, which gives you an user interface with all the necessary information to
use the program efficiently. At the start, some basic system details are given, as the location of the virtualized 
"system volume" from which LC3 programs (object files) can be picked up for execution.

From the main menu, you can press "1" to choose a program to launch among the ones stored in the system volume. The system
volume is a folder created by the program itself in the current execution path of the program, and it is labeled as "utils".
From the host-OS, you can put LC3 object files straight inside this folder, allowing the Virtual Machine to index them 
and the user to pick them up for execution. Programs may be chosen just typing the index associated to the object file, which
is shown on screen. Once the program has been chosen, a separate shell is launched which runs in background. The shell shows
the program execution, but in the meanwhile the main process (the OS) continue it's execution and the user can interact with it.

The system is implemented through a virtual memory hardware, which is shared among all the programs which are launched.
Just one process at the time is granted the access to the system memory, therefore if more programs are launched a waiting queue
is instantiated. This mechanism makes use of the POSIX semaphore api, to grant correct access to the critical section.

Typing "2" from the main menu, the OS shows the user all the relevant information about the system, like for example the number
of processes launched from the system boot as the location of the system volume or the total amount of hard-drive space used by
the virtual machine. The amount of virtual memory granted to the program is about 8.0 GB.

Typing "4" from the main menu, the system shuts down, clearing the terminal and freeing all resources.