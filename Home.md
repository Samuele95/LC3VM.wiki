![lc3-high-resolution-color-logo](https://github.com/Samuele95/LC3VM/assets/94041647/7f30e97a-e248-46cc-91bf-ae1aaa2bc788)

Implementation of a LC3 Virtual Machine, with a simple Operating System, based on https://www.jmeiners.com/lc3-vm/.
The program is divided into two main components: a OS-like process and a program-execution environment.

## Before starting
This program has been implemented through Linux system calls and POSIX synchronization API. Therefore, it actually can 
run in an environment where those functionalities are available. Additionally, it makes use of the Debian default call
"x-terminal-emulator" to launch a shell for the program-execution environment. The shell environment is set through 
the macro SH_COMMAND in the vm/os.h file. If you wish to use another kind of terminal emulator, just change the value 
associated to the macro.

LC-3 programs must have been already compiled into object files.



## TODO:
The following functionalities still need to be implemented or fixed, hopefully
in a future update:

- Reliability upgrade of the memory locking mechanism, which actually can't
  support an high amount of processes waiting in the POSIX semaphore queue;
- SMP architecture implementation, as an alternative system boot option, in
  order to allow parallel execution of the LC-3 Programs. 
- Socket-based data exchange between VM instances.
