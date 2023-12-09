# BASH Initialization Process
The BASH shell (**/bin/bash**) uses a number of initialization files to allow both the SysAdmin and/or the individual user to control and customize their shell environment. These are my notes from exploration on **SLES v15**.

## Login or Non Login
Shells are either **Login** or **Non-Login**. A **Login** shell further may be _**Interactive**_ or **_Non-Interactive_**. Generally, a **Non-Login** shell is always **_Non-Interactive_**.

* An **_Interactive_** **Login** shell is generally seen in a process list with a preceding dash, like **-bash**. An example would be the shell session you enter when you SSH to a host.
* A **Non-Login** shell is created when, for example, a script spawns a sub-shell, which it might do to execute a command.

The [GNU BASH website](https://www.gnu.org/software/bash/manual/html_node/Interactive-Shells.html#Interactive-Shells) has more information on this topic.

## Initialization Files
Generally, a BASH shell that is **_Non-Interactive_** will look for the **BASH_ENV** environment variable. If the variable is defined and specifies a file that exists, then the shell will read and execute that file _as its sole source of initialization_.

In the **SLES** environment specifically, an **_Interactive_** **Login** shell will read and execute the following files, in the following order:

* /etc/profile
* /etc/profile.local
* /etc/bash.bashrc
* /etc/bash.bashrc.local
* ~/.bashrc
* ~/.bash_profile

That does seem to differ somewhat from the process described in the GNU documentation.

Assuming that the **BASH_ENV** environment variable is not defined, an **_Non-Interactive_** **Non-Login** shell will read and execute the following files, in the following order:

* /etc/bash.bashrc
* /etc/bash.bashrc.local
* ~/.bashrc

It does not appear that the default **BASH** configuration in SLES reads **~/.profile**, although it would certainly be possible to cause that to happen by invoking it from **~/.bashrc**

# Links
* [GNU BASH Manual](https://www.gnu.org/software/bash/manual/html_node/index.html)