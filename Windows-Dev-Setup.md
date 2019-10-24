1. Open project folder in visual studio code

2. Open 3 terminals to the project folder

3. In the first terminal, run `Tools\OpenOCDWin.bat` (cannot double click it, must run from terminal)

4. In the second terminal, go to the build folder, and run `arm-none-eabi-gdb stm32h7_test_led.elf` (or replace with whatever your output elf file is called

5. In GDB, type `target extended-remote 127.0.0.1:3333` and hit enter

6. In the third terminal, run `make`,  this is how you compile the program

7. in the GDB terminal, type the `load` command and press enter

8. type the `start` command and press enter



Helpful GDB commands:

load : reload the binary (elf file)
start : restart the program
break file:lineNumber Add a breakpoint

Ctrl-c : pause
continue: continue the progam...
print <variable name> print the value of a variable
info locals - print local variables on the stack
info args - print function args
info variables - print all variables



