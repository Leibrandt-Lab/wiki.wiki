## User setup

Don't sign in to a Microsoft account at startup, make an offline account instead.

Username: Dirac\
Password: refer to B171 whiteboard

## Disable automatic actions

Disable the sleep / hibernate actions.

Also [disable windows update using the group policy editor](https://www.easeus.com/todo-backup-resource/how-to-stop-windows-10-from-automatically-update.html#part2).

Go to Microsoft Store - Settings - turn off "Updates apps automatically".

Grant all remote desktop permissions. This is necessary e.g. for computers in the cloud which are not connected to monitors.

## Local or isolated network

Connect the computer to the local network (physically, using an ethernet cable). Connecting to the router should give you internet access. Download [Google Chrome](https://www.google.com/chrome/).

## Google Drive

Download [Drive for desktop](https://www.google.com/drive/download/). If this is a shared computer, use the following credentials to log in.

Email: thorium.throwaway@gmail.com\
Password: refer to B171 whiteboard

The lab-wide general purpose shared drive is called labwide.

We will eventually want a shared drive for storing data. We might decide to set up rclone to copy data periodically (through Windows Task Scheduler) from a local data folder to the data drive -- the idea here is that uploading data directly to the shared drive is slow (and possibly error prone), so we save it locally and back it up periodically.

## Path to code

Create `C:\Users\Dirac\code`. Download [GitHub Desktop](https://desktop.github.com) and clone code from the thorium repo. Your file path should be `code\thorium`. Use the following credentials to log in to GitHub for the first time.

Username: LeibrandtScientist\
Password: refer to B171 whiteboard

Please use your own GitHub account to create branches and pull requests. This GitHub account is only for convenience setting things up initially.

## Python

<!---
## Python

Use Microsoft Store to install [Python 3.10](https://www.microsoft.com/store/productId/9PJPW5LDXLZ5).

### Virtual environment

Use the [venv](https://docs.python.org/3/library/venv.html) package to create a virtual environment named `code3` by running the following code in a command prompt window. 

```
cd C:\Users\Dirac
python -m venv .venv/code3
```

Running `C:\Users\Dirac\.venv\code3\Scripts\activate` will activate the code3 environment. For convenience, make an environment variable named code3 with the value `C:\Users\Dirac\.venv\code3\Scripts\activate`. Running `%code3%` in a new command prompt window will activate the environment.
-->

## LabRAD

Copy `scalabrad-0.8.3` and `scalabrad-web-server-2.0.5` from `labwide\Software\LabRAD` into the `C:\Program Files` directory. Install [Java](https://www.java.com/en/download/). Install the version of Chromium in `labwide\Software\LabRAD`. Pip install `pylabrad` and `twisted` with the `code3` environment active. (It is best to first upgrade pip by running `pip install --upgrade pip`.)

### LabRAD environment variables

Add the following as environment variables. We are not allowed to ask LabRAD why...

- `LABRADNODE`: name of the computer (not the user), e.g. `stonewall`
- `LABRADPASSWORD`: `lab`
- `LABRADPORT`: `7682`
- `LABRADHOST`: `localhost`
- `LABRAD_TLS`: `off`
- `LABRAD_TLS_PORT`: `7643`
- `LABRAD_TLS_REQUIRED`: `off`
- `PYTHONPATH`: `C:\Users\Dirac\code`

### LabRAD web interface

The LabRAD web browser interface is accessible in a Chromium window at `localhost:7667` upon running `scalabrad-0.8.3\bin\labrad.bat` and `scalabrad-web-server-2.0.5\bin\labrad.bat`.

The password for the LabRAD web browser interface is the LABRADPASSWORD environment variable (or blank in some cases). The username is blank. 

## Visual Studio Code

Install [Visual Studio Code](https://code.visualstudio.com/). 

1. Under Extensions install the Python extension. 
2. "Open" the code folder in the explorer for modules to show up correctly.
3. From the File tab, open Preferences - Settings. Search for venv and use `C:\Users\Dirac\.venv` as the venv path. Use `C:\Users\Dirac\.venv\code3\Scripts\python.exe` as the default interpreter path.
