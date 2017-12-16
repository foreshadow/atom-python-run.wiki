# How Do I Use atom-python-run?

## Contents
1. [[Introduction|12-How-Do-I-Use-atom-python-run#introduction]]
1. [[Pre-Install|12-How-Do-I-Use-atom-python-run#pre-install]]
1. [[Post-Install|12-How-Do-I-Use-atom-python-run#post-install]]
1. [[Settings|12-How-Do-I-Use-atom-python-run#atom-python-run-Settings-and-Atoms-console]]
1. [[Hello World|12-How-Do-I-Use-atom-python-run#hello-world]]
1. [[Cant save a buffer with no file|12-How-Do-I-Use-atom-python-run#Executing-an-empty-buffer]]
1. [[Console Log|12-How-Do-I-Use-atom-python-run#console-log]]
1. [[cp Log|12-How-Do-I-Use-atom-python-run#cp-log]]
1. [[Console vs cp Log|12-How-Do-I-Use-atom-python-run#console-vs-cp-log]]
1. [[Summary|12-How-Do-I-Use-atom-python-run#summary]]

## Introduction
The package it self is actually fairly simple. If you are unfamiliar with how the Command Line Interface (CLI) works, it may be a bit tricky to set, navigate, and manipulate. 

That's why I made this [Wiki](https://github.com/foreshadow/atom-python-run/wiki), [README](https://github.com/foreshadow/atom-python-run/wiki/00-Readme), and [Guide](https://github.com/foreshadow/atom-python-run/wiki/12-How-Do-I-Use-atom-python-run) to walk you through the basics. 

This guide is less of a how-to and more of a visual reference than anything else. This way you have a visual aide and know what to look for (in a "physical" sense").

## Pre-Install

1. _install_ **python** (2 and 3 are both supported) 
1. make sure to add it to the `PATH` environment variable during installation. Theres usually a small checkbox that let's you mark this as an option. 
1. use **Atom** to install **atom-python-run**. `ctrl + ,` will open up the **Settings** panel.

![atom-python-run-pre-install](https://i.imgur.com/CJFRh8d.png)

## Post-Install
After you have installed atom-python-run package in Atom, you can manipulate the settings, or you can use the default settings, and begin coding right away.

![atom-python-run-post-install](https://i.imgur.com/aErwduZ.png)

## atom-python-run Settings and Atom's console
Let's take a peek at the settings and atom's console first. To open atom's console, press `ctrl + alt + i` on windows or linux. In mac os x, it's `cmd + alt + i`. A panel to the right will now be displayed. We can click on the settings button to look at atom-python-run's settings too. We'll leave those for default for now. You can always change them later to suite your needs.

![atom-python-run-settings-with-console](https://i.imgur.com/7I6NizC.png)

We can move the console to the bottom of the window or detach it all together. Sometimes I detach it so I can see more and get a bit of flexibility. There is no rule or guideline for this. It's just preference.

![atom-python-run-settings-with-console](https://i.imgur.com/xnEAj5B.png)

## Hello-World
Like all beginnings in the coding community, we can start off with a `hello, world` application.

`ctrl + n` to create a new buffer and panel in atom. Depending on which version of python you installed depends on how you can write it up. I usually go for forwards compatibility over backwards compatibility because `python2` will be officially deprecated starting in 2020.

```python
from __future__ import print_function
print('Hello, World!')
```

![atom-python-run-hello-world](https://i.imgur.com/G5EDQvY.png)

`ctrl + shift + s` to `save as` **hello-world.py**. then `f5` or `f6` to execute. atom's `console.log` will create the initial log first which you can see to right in the image below.

![atom-python-run-hello-world-with-console](https://i.imgur.com/Nnjezgk.png)

**NOTE**: Always use a `hello, world` application for testing atom-python-run. It will simplify everyone's life in the long run.

## Executing an empty buffer
You can attempt to execute a buffer, but it will fail, and fail miserably. You should always _save your source code as a file first and then execute after_. Any changes made afterwards can be saved and executed simultaneously. atom-python-run will **always** attempt to save the file first **before** executing it. If not, you'll see something like this.

![atom-python-run-no-file-error](https://i.imgur.com/l6nTXg5.png)

## Console Log
When a problem occurs, you'll want to refer to the logs. They are there to help you, and us (the devs), to isolate the problem that your experiencing.

The first log is Atom's Console Log. You can toggle whether it is on or off in your settings. You can see the output in the console pane to the right.

![atom-python-run-settings-with-console-howto](https://i.imgur.com/tyexPmy.png)

## cp Log
The second log is the `cp` log. This log is often confused with the `console.log`. They are different and log different pieces of information for different reasons. You can find the technical details in the wiki [here](https://github.com/foreshadow/atom-python-run/wiki/02-Getting-Started#cp-terminal-and-atom-python-run).

![atom-python-run-cp-log](https://i.imgur.com/MAuk3Ba.png)

## Console vs CP Log
Yes, they are different. One is temporarily written to atom's console. The other is written to a file on your local hard drive (or where ever you installed atom). You can tweak where these files are stored by manipulating the path in source code.

![atom-python-run-logging-diff](https://i.imgur.com/R0VfOnH.png)

## Summary
You can do much more with atom-python-run! You can take a look at the [settings](https://github.com/foreshadow/atom-python-run#settings) section of the [README.md](https://github.com/foreshadow/atom-python-run/wiki/00-Readme) for more information. If you'd like more technical detail, feel free to poke around the [wiki](https://github.com/foreshadow/atom-python-run/wiki). The [wiki](https://github.com/foreshadow/atom-python-run/wiki) is under constant construction, so feel free to add to it, improve it, or fix it so that it's current and relevant to the repo.