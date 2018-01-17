# Contents
- [[Overview|00-readme#overview]]
- [[Readme|00-readme#readme]]
- [[Releases|00-readme#releases]]
- [[Contributions|00-readme#contributions]]

## Overview
A lot of users typically experience similar issues. Sometimes as users we fail to report specific details that could help developers and other users as well. It's not fully the users fault since they are unaware of those details. 

Typically, a user will prefer to just use the software and not neccessarily need to know how the software may operate. This is known as [black-boxing](https://en.wikipedia.org/wiki/Black_box).

In certain situations, especially as a developer using development tools, this frequently fails to be the case. Generally (in my experience), the less you know about the tools that you utilize, the more frustration you will experience.

As a developer there is only so much we can do to resolve or mitigate a particular issue. I hope to resolve those problems by addressing them here.

## Readme
1. Make sure you **read** the [README.md](https://github.com/foreshadow/atom-python-run/blob/master/README.md); Esspecially the sections based on [Issues](https://github.com/foreshadow/atom-python-run#issues) and [Logs](https://github.com/foreshadow/atom-python-run#logs) before newing an issue.

1. Take a look at the basics so that you know [how to use atom-python-run](https://github.com/foreshadow/atom-python-run/wiki/12-How-Do-I-Use-atom-python-run) properly.

1. If you are unsure of anything, please refer to [Wiki](https://github.com/foreshadow/atom-python-run/wiki) first. I've put a lot of time and effort in to the documentation. [#RTFM](https://github.com/foreshadow/atom-python-run/wiki)

1. A issue may not be replied to if _Logs_, _Error Messages_, and _Version_ details are missing. Reproduction steps are a big help in reproducing a specific case by case scenario.

1. A issue may remain unresolved and be eventually closed or merged with another resembling issue if you reply with little, or no detail, on how you handled your issue.

1. Re-open closed issues if the issue seems to be related to yours; even if it's old. Provide information based on your circumstances. Other people may be exepriencing a similar issue. Saying, "_Me too_", and, "_Same here_", doesn't help any one. Provide details!

1. Ask any general (or specific) questions that you may have, [here](https://github.com/foreshadow/atom-python-run/issues/69), that may not neccessarily be an issue.

## Releases
Sometimes a new update breaks the experience which can be frustrating. You can always revert to an older version to remedy your current situation. You are not obligated in any way to use the lastest package.

**Note**: If you do this, you will no longer recieve updates. You will be stuck with the version you manually installed. If you choose to update, you'll have to manually remove the package, and then use Atom to install the latest package release.

1. Remove the currently installed version of `atom-python-run`

1. You can find release versions [here](https://github.com/foreshadow/atom-python-run/releases) as a compressed archive file.

1. Select the archive version that you'd like to download by clicking on **zip** or **tar.gz**

1. Decompress the archived repository. This will extract the `atom-python-run` package.

1. Move the directory to somewhere out of sight and out of mind. Make note of the directory that you place the package in. Documents is usually a good place.

1. Open the command line (even if you don't know how to use it).

### Windows
`win + r` -> `cmd` -> `ok`

link the package to Atom and type in the console window

```ms-dos
C:\> apm link %userprofile%\Documents\atom-python-run
```

to unlink the package

```ms-dos
C:\> apm unlink %userprofile%\Documents\atom-python-run
```

### Mac OS X/Linux

(Mac Users) `cmd + space` -> `terminal` -> `enter`

(Linux Users) Open your preferred terminal

link the package to Atom and type in the console window

```bash
$ apm link ~/Documents/atom-python-run
```

to unlink the package

```bash
$ apm unlink ~/Documents/atom-python-run
```

## Contributions
We are a community of volunteers and do not get paid for our work or efforts. Please do not treat us as if this is the case. Be polite and courteous at all times and we will reply and handle your issue if we can. 

Please new an issue or make a pull request if you can figure out a fix on your own. Add details and documentation if you can, or need to, to relfect any changes you may have made.