# terminal.js

## Index

[[part 1|how-does-terminal-work#terminaljs---part-1]]

## terminal.js - part 1
### how it's supposed to work in theory
**coffeescript or javascript?**
atom uses coffeescript by default (imho is still a curveball) and can still use javascript because node is built-in to it by default. npm provides a coffeescript package which is used by node to translate and/or execute the code. i'm comfortably acquainted with javascript, so i wrote it in javascript.

**where i'm going with this?**
i'll start with **linux** first, then work my way to **mac os x**, and then leave **windows** for last. **linux** is the most complicated out of the 3 and requires extra information that the others do not. **mac os x** requires an extra step that windows does not. this basically means that **windows** has the most basic setup, mainly in part because of its unilateral, and universal, nature.

**what is a tty?**
the idea was to create an object named `tty`. the object `tty` is meant to handle a terminal, or console, or command line interface window. it has many names, most of which have been adapted throughout [history](https://en.wikipedia.org/wiki/Teleprinter). which is why i constantly refer to it as a tty, terminal, or cli instance; because that's exactly what it is. 

today, on a modern linux console, each active login terminal session is referred to as a `tty`. which is what i named it after. in windows, we informally refer to it as the dos-prompt, or command prompt.

**what is a tty in atom-python-run?**
the first step is to identify the operating system. after that, we determine the default shell, its execution option, and the script to be executed. in `atom-python-run`, that script happens to be `cp`. `cp` then executes a script to be passed to it. this is usually a command set in settings and looks something like this: `python {file}`. hit f5 or f6 and you create a terminal instance which calls a script within that terminal instance.

**what is a tty process?**
node has a few modules, objects, and methods for handling processes. the one used in `atom-python-run` is `child_process.spawn`. because javascript is functional (and weird with scoping) and is an event-driven language, you can only interact with a spawned process during an occurring event. it's easier to just feed it input and grab the output than to manipulate the process; which is why `cp` is used. instead of creating a view, we ask the OS to create a tty instance. `cp` executes the selected script and "holds" the instance open waiting for user input.

## terminal.js - part 2
### how it works in application
**at a glance**
first we determine the OS, set the `tty` for the OS, `spawn` a `tty` that calls `cp`, and `cp` handles that process. this is all automated so we don't have to hard code anything in to the module, the plugin, or the any of its dependencies. this also allows a bit of flexibility on the programmers, and end users, part and allows us to be able to do this
```
let log = true;
let options = {
    cwd: info.dir,
    detached: true,
};
cmds = [log, options, nocp, ...cmds];
let tty = terminal.type.spawns_tty(...cmds);
tty.unref();
```
let me explain from the start. 

```terminal.type.spawns_tty(...cmds);```

`terminal` is the module name and `type` is the object. `terminal.type.spawns_tty` is a method that wraps `child_process.spawn` and executes according to the environment its in. 

all the logic that asks if this is windows, if it is windows, what shell am i using, if im using that shell, what option am i using, if im using that option, what am i executing; and so on and so forth is handled by the `terminal.type` object automatically in the background.

**linux**
linux has a variety of desktop environments and with these environments a variety of graphical terminals each with their own options as well. the list is long. i went for the most common environments and terminals. its ugly and can't really be helped.

first i ask it what desktop session it's using. this function returns the terminal name as a string. we then use the terminal to figure out what option its using. from there, we have an object that has the terminal name and option for that environment.
```
let shell = function () {
    switch (process.env.GDMSESSION) {
        // if session is using gtk
        case 'ubuntu':
        case 'ubuntu-2d':
        case 'gnome':
        case 'gnome-shell':
        case 'gnome-classic':
        case 'gnome-fallback':
        case 'cinnamon':
            return "gnome-terminal";
        // xfce session has its own terminal, xfce is gtk compatible
        case 'xfce':
            return "xfce4-terminal";
        // if session is using qt, kde and lxde are qt compatible
        case 'kde-plasma':
            return "konsole";
        case 'Lubuntu':
            return "lxterminal";
        default:
            // attempt to determine desktop session
            switch (process.env.XDG_CURRENT_DESKTOP) {
                case 'Unity':
                case 'GNOME':
                case 'X-Cinnamon':
                    return "gnome-terminal";
                case 'XFCE':
                    return "xfce4-terminal";
                case 'KDE':
                    return "konsole";
                case 'LXDE':
                    return "lxterminal";
                // if unknown session, default to xterm
                default:
                    return "xterm";
            }
    }
};


let shell_option = function (shell) {
    // determine the shells default execution option
    switch (shell) {
        case 'gnome-terminal':
        case 'xfce4-terminal':
            return "-x"
        case 'konsole':
        case 'lxterminal':
        default:
            return "-e"
    }
};


let Terminal = function (name, option) {
    this.name = name;
    this.option = option;
};


let name = shell();
let option = shell_option(name);

exports.terminal = new Terminal(name, option);
```
linux is the only environment that we do this for. darwin uses `quartz` and windows uses `aero`. darwin happens to use the `terminal.app` while windows uses `cmd` or `powershell`. the newer version of windows 10 with the fall creators update will officially include windows subsystem for linux (WSL) as well.

**darwin/mac os x**
darwin uses quartz desktop environment and a utility named `osascript` to execute scripts within a terminal. this means the command is passed to `osascript` and is directly passed to `terminal.app`. this is more clearly explained with the `terminal.type.has_a_tty` method used as an example.

## terminal.js - part 3
### how to determine if we have a tty
**has_a_script**
this is a function that determines the default script to execute during the tty instantiation. if no filepath is given, it determines the default path to use, which is an absolute path. this allows us to use a relative path instead if we need to. this is as much for flexibility as it is dependability.
```
let has_a_script = function (filepath) {
    if (null == filepath) {
        if ('win32' === process.platform) {
            filepath = `${process.env.USERPROFILE}\\.atom\\packages\\atom-python-run\\cp\\main.py`;
        } else {
            filepath =  `${process.env.HOME}/.atom/packages/atom-python-run/cp/main.py`;
        }
    }
    return filepath;
};
```

**has_a_tty**
the general outline is that 1 of 3 objects will be created. only 1 object is ever created. each object has the general outline of having the the `shell`, `option`, `call`, and `script` to be executed by `child_process.spawn`. 

```
let Win32TTY = function (filepath) {
    this.shell = process.env.COMSPEC;
    this.option = ['/c', 'start'];
    this.call = 'python';
    this.script = has_a_script(filepath);
};
```

this object is a model of how to create a base tty instance within that operating systems environment. the only instance in which we add an extra "member" to the model is when we happen to be executing in darwin and need to call the anonymous function called `command`.

```
let DarwinTTY = function (filepath) {
    this.shell = 'osascript';
    this.option = '-e';
    this.call = 'python'
    this.script = has_a_script(filepath);
    this.command = function (...args) {
        let path = this.call + " " + this.script;
        for (let token of args) {
            path += ` ${token}`;
        }
        return `tell app "Terminal" to do script "${path}"`
    };
};
```
instead of calling `shell`, `option`, `call`, and `script` individually, we allow `command` to carefully construct what `osascript` expects; a string that is executed in a specific format. it has to be passed this way, otherwise it will fail. i tried many methods before coming to this conclusion.

**the bigger picture**
i explain this is more detail while explaining the spawn wrapper set. for now, this is what `terminal.type.has_a_tty` looks like as a general model.
```
const linux = require('./linux');


let has_a_script = function (filepath) {
    if (null == filepath) {
        if ('win32' === process.platform) {
            filepath = `${process.env.USERPROFILE}\\.atom\\packages\\atom-python-run\\cp\\main.py`;
        } else {
            filepath =  `${process.env.HOME}/.atom/packages/atom-python-run/cp/main.py`;
        }
    }
    return filepath;
};


let Win32TTY = function (filepath) {
    this.shell = process.env.COMSPEC;
    this.option = ['/c', 'start'];
    this.call = 'python';
    this.script = has_a_script(filepath);
};


let LinuxTTY = function (filepath) {
    this.shell = linux.terminal.name;
    this.option = [linux.terminal.option];
    this.call = 'python';
    this.script = has_a_script(filepath);
};


let DarwinTTY = function (filepath) {
    this.shell = 'osascript';
    this.option = '-e';
    this.call = 'python'
    this.script = has_a_script(filepath);
    this.command = function (...args) {
        let path = this.call + " " + this.script;
        for (let token of args) {
            path += ` ${token}`;
        }
        return `tell app "Terminal" to do script "${path}"`
    };
};


let has_a_tty = function (filepath) {
    switch (process.platform) {
        case 'win32':
            return new Win32TTY(filepath);
        case 'linux':
            return new LinuxTTY(filepath);
        case 'darwin':
            return new DarwinTTY(filepath);
    }
};


exports.has_a_tty = has_a_tty;
```
note that `has_a_tty` is a function that returns an object. it is not an object itself. 

this also allows us to change these properties later if we want to allowing some flexibility. javascript only really has privacy while executing an anonymous function or setting a `prototype`. otherwise, any attribute of that object is public.

this allows me to later make a call to change the `shell`, `option`, `call`, and `script` later on if i want to or need to. for example, i can change the `shell` before the `spawn` wrapper is called and it will attempt to use that `shell` instead.

```
terminal.type.has_a_tty.shell = 'terminator';
terminal.type.has_a_tty.option = ['-e'];
terminal.type.spawns_tty(...cmds);
```