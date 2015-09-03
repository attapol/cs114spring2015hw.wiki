### Git
Following tutorial will guide you to set up `git` on your system.
Many processes in the tutorial are heavily relying on executing command using command line interface (CLI). 

* **Note that** using CLI is beyond the scope of this tutorial. Students who are not familiar with CLI, please let the instructor know. 

#### On Linux
Most major Linux distributions have `git` on their default package repositories. For example, in _Ubuntu_, it is as simple as one command to install git on the local system
```bash
sudo apt-get install git
```

* **Note that** installing packages using a package manager needs administrative permits, which here activated by `sudo` command.

In you are on a Linux system other than Ubuntu/Debian, refer to [git official website](http://git-scm.com/download/linux) to see a proper command for your system.

#### On Mac OS X
`git` for Mac is included in the `Xcode Command Line Tools` package from Apple. If the package is not installed, you would be prompted to install one by running command
```bash
git
```
in terminal.

#### On Windows
The official website provides [GUI installer](http://git-scm.com/download/win) of `git` binary for windows. Use it. We highly recommend choose _'check out as-is, push as-is'_ option for line break to avoid any further unnecessary conflict especially if you are working with people using different operating systems.

* **Note that** by installing `git` for Windows you will also get a concise version of `mingw`. It is named as _git bash_ in the start menu. 
Using `mingw` will give a more unix-like CLI, for instance, directory delimiter in `mingw` is forward slash, like in all [POSIX](https://en.wikipedia.org/wiki/POSIX) system.
