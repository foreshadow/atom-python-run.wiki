# What is `terminal`?
The whole premise for `terminal` is to allow cross-platform compatibility. 

It's the "how" that lets the `atom-python-run` module work it's arbitrary "magic" on any system.

`terminal` determines the Operating System and creates the proper parameters based on expected values for that particular system. 

Because each OS has it's own internal operations, they usually require specific calls that can be considered determinate. This means that those calls will always be the same.

Windows will always have `cmd`. Mac OS X will always use `terminal`. 

Linux is a bit a more complicated and is a bit less determinate than either Windows or Mac OS X. 

That's because Windows and Mac OS X only use a single Desktop Environment. Windows uses `aero` and Mac OS X uses `quartz`. 

Each Desktop Environment has a default shell that allows a user to use basic input/output text based operations. 

This I/O operation typically takes place through a tty instance. A tty instance is also known as a console, terminal, shell, and so on. It has a lot of names. For simplicity, I'll call it by it's most common name. A terminal.