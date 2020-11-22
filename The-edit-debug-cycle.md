When working on SnowflakeOS, how does one go about adding new bugs to it?

It's simple, really.

## First, write whatever you feel might work.

Then, you open your favorite terminal, which is guake, naturally, and you do one of these things:

+ `make -j qemu`, if you've edited only the kernel and/or modules folders
+ `make clean; make -j qemu`, if you've touched the libc or ui folders

The `make clean` bit is needed when editing dependencies like the libc and ui lib because touching these doesn't trigger a rebuild of the rest, which is unfortunate, and needs to be fixed.

Note that before running anything, you've opened another tmux tab/terminal running `tail -F serial.log`; that'll show you the realtime output of SnowflakeOS's serial, i.e. all of your prints.

## It doesn't work

> No way!!

Once you've fixed every single error and warning, and your code looks like it should work, but doesn't for some reason, it's time to debug it. Here, you have a few options:

+ building with `make clean; make qemu UBSAN=1` to catch null pointers and undefined behavior, complete with line numbers and stacktrace
+ `printk`, `printke` and `printf` like a crazy person: my go-to if ubsan reveals nothing
+ placing breakpoints with `BREAK()` and running `make bochs`: this gets to the bottom of the worst bugs, every time
+ adding a well-placed `stacktrace_print()` or `while (1);`: helpful for looking at the page tables, memory or what have you, with either qemu or bochs
+ remote gdb with qemu is broken for some reason, don't lose time there

### qemu specifics

+ `q` quits the whole thing
+ `info mem` and `info tlb` show paging information
+ qemu's fast, that's the main attraction, it's awesome for print-based debugging and a fast edit/run cycle

### bochs specifics

+ `help` shows you a lot
+ `info tab` gets you page tables
+ `print-stack` does what it says, and symbols are loaded so you get the backtrace too, when the execution's in kernel
+ `bt` also gets you a baktrace
+ pressing enter executes the current instruction
+ double-clicking a line sets a breakpoint on it
+ `c` continues execution