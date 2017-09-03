# What is `terminal`?
The whole premise for `terminal` is to allow cross-platform compatibility. It's the "how" that lets the `atom-python-run` module work it's arbitrary "magic" on any system. `terminal` determines the Operating System and creates the proper parameters based on expected values for that particular system. 

Each OS has it's own internal operations and they usually require specific calls that can typically be considered determinate. This means that we can expect those calls to always be the same.

Windows will always have `cmd`. Mac OS X will always use `terminal`. 

Linux is a bit a more complicated and is a bit less determinate than either Windows or Mac OS X. That's because Windows and Mac OS X only use a single Desktop Environment. Windows uses `aero` and Mac OS X uses `quartz`. Linux happens to have a wide variety of Desktop Environments; `terminal` targets the most common ones to create a default value based on the current Desktop Session.

Each Desktop Environment has a default shell that allows a user to use basic input/output text based operations.This I/O operation typically takes place through a tty instance. A tty instance is also known as a console, terminal, shell, and so on. It has a lot of names. For simplicity, I'll call it by it's most common name; A Command Line Interface or CLI for short.

`terminal` figures out what OS it's running on, sets the default values unless instructed otherwise, and opens a local CLI to execute some type of Interpreter, REPL, Interactive Session, Binary, etc...

For example, this is Putty while connected to a CLI Linux Raspberry Pi session:

![command-line-interface](https://www.westfloridacomponents.com/mm5/graphics/L10/rbpi-command-line-interface.jpg)

`terminal` passes relevant information to the CLI so that the interpreter can execute the given arguments. These arguments are abitrary. In the context of atom-python-run, it works something like this.

`atom -> terminal -> cp -> GivenInterpreter -> GivenSourceFile`

Atom calls terminal, which then calls cp, which then passes the given arguments which are typically defined in the `atom-python-run` settings pane.

`atom -> settings -> packages -> atom-python-run -> settings`

![atom-python-run-settings](https://photos-2.dropbox.com/t/2/AADrIxXrE2R4Krj7jz0lWzDfdYklPlnIoW63OU0rrseoaA/12/17471110/png/32x32/3/1504440000/0/2/atom-python-run-settings.png/EPzrgw0YjL0RIAIoAg/dzifw--aU4-7uCm3IYC-SaF45bYjxLYDRakxsmIXjns?dl=0&size=2048x1536&size_mode=3)

We have an `Extension Filter`, 2 `Command` Fields each with an option to toggle the use of `cp`. `cp` is executed by default. When this option is checked off, `cp` will execute. When this option is unchecked, `cp` is not executed. In either case, `terminal` executes and starts a `<ChildProcess>` appropriate for the local system.

The `Command` fields are the arguments passed to the `<ChildProcess>`.

In a Win32 environment. It could be executed like this.

`c:\> cmd /c start python .\cp\main.py python hello.py`

These are the arguments that are passed to terminal by default for a Win32 environment.

Similarily, in a Linux environment, it could be executed like this.

`$ gnome-terminal -x python ./cp/main.py python hello.py`

These are the arguments that are passed to terminal by default for a Linux environment.

`terminal` is responsible for figuring out what CLI it will use and how to execute the arguments passed to that CLI.

For further details, take a look at the [[How does terminal work?|how-does-terminal-work]] section of this wiki.