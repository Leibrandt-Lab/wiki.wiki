## User setup

Don't sign in to a Microsoft account at startup, make an offline account instead.

Username: Dirac\
Password: check whiteboard in B171

## Disable automatic actions

Disable the sleep / hibernate actions.

Also [disable windows update using the group policy editor](https://www.easeus.com/todo-backup-resource/how-to-stop-windows-10-from-automatically-update.html#part2).

Go to Microsoft Store - Settings - turn off "Updates apps automatically".

Finally, grant all remote desktop permissions. This is necessary e.g. for computers in the cloud which are not connected to monitors.

## Local or isolated network

Connect the computer to the local network (physically, using an ethernet cable). Connecting to the router should give you internet access. Download [Google Chrome](https://www.google.com/chrome/).

## Path to code

Create `C:\Users\Dirac\code`. Download [GitHub Desktop](https://desktop.github.com) and clone code from the thorium repo (i.e. your file path should be `code\thorium`). Use the following credentials to log in to GitHub for the first time.

Username: LeibrandtScientist\
Password: check whiteboard in B171

Please use your own GitHub account to create branches and pull requests. This GitHub account is only for convenience setting things up.

## Python

Use the Windows store to install [Python 3.10](www.python.org/broken-link).

### Virtual environment

Use the [venv](https://docs.python.org/3/library/venv.html) package to make a virtual environment.

