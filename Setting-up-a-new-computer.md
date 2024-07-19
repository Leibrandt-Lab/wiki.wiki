## User setup

Sign in with the lab's Microsoft account (sign-in info below):

>**Email:** dirac_leibrandtlab@outlook.com

>**Password:** NVc3nt3r

Rename the PC, the convention is to use the name of a ship from Star Wars (e.g. Star Destroyer).

## OneDrive

Open the OneDrive application, and select "Run as Administrator"

Log into any member's Outlook Account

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

Open any `.one` file in `G:\Shared drives\labwide\Thorium Onenotes`. This will set up the notebook for future use.

## Path to code

Create `C:\Users\dirac\code`. Download [GitHub Desktop](https://desktop.github.com) and clone code from the thorium repo. Your file path should be `code\thorium`. The `jupyter` repository can also be copied into the same directory -- this is where we keep jupyter notebook code. Finally, copy the `shell_scripts` repo into the same directory -- this is where we keep useful shortcut scripts to save time. The `hax` repository is our artiq extension, drawing heavily from `jax`.

Use the following credentials to log in to GitHub for the first time.

Username: LeibrandtScientist\
Password: refer to B171 whiteboard

Please use your own GitHub account to create branches and pull requests. This GitHub account is only for convenience setting things up initially.

## Python

Download anaconda package manager from https://www.anaconda.com. We will, in the hax era, exclusively use anaconda to manage python environments. Create a new virtual environment called `artiq` following the legacy instructions on the m-labs website (https://m-labs.hk/artiq/manual-legacy/installing.html).
```
$ conda config --prepend channels https://conda.m-labs.hk/artiq-legacy
$ conda config --append channels conda-forge
$ conda create -n artiq artiq
```
We refer to the legacy manual because the thorium artiq crate runs on artiq 6.

With the `artiq` environment active, install the essential python packages: `ipykernel jupyter notebook pyserial twisted pylabrad matplotlib etc`. Use conda install unless it fails, in which case use pip. (It is best to first upgrade pip by running `pip install --upgrade pip`.)

Install [Tray Launcher](https://github.com/Leibrandt-Lab/wiki/wiki/Tray-Launcher) and load all basic batch scripts.

## LabRAD

Further information on labrad can be found in the corresponding section of the wiki. Copy `scalabrad-0.8.3` and `scalabrad-web-server-2.0.5` from `labwide\Software\LabRAD` into the `C:\Program Files` directory. Install [Java](https://www.java.com/en/download/). Install the version of Chromium in `labwide\Software\LabRAD`.

### LabRAD environment variables

Add the following as environment variables.

- `LABRADNODE`: name of the computer (not the user), e.g. `stonewall`
- `LABRADPASSWORD`: `lab`
- `LABRADPORT`: `7682`
- `LABRADHOST`: `localhost`
- `LABRAD_TLS`: `off`
- `LABRAD_TLS_PORT`: `7643`
- `LABRAD_TLS_REQUIRED`: `off`
- `PYTHONPATH`: `C:\Users\dirac\code`

### LabRAD web interface

The LabRAD web browser interface is accessible in a Chromium window at `localhost:7667` upon running `scalabrad-0.8.3\bin\labrad.bat` and `scalabrad-web-server-2.0.5\bin\labrad.bat`. This process is automated in the `shell_scripts` repository's `run_labrad.bat` file.

The password for the LabRAD web browser interface is the LABRADPASSWORD environment variable (or blank in some cases). The username is blank. 

## Visual Studio Code

Install [Visual Studio Code](https://code.visualstudio.com/).

1. Under Extensions install the Python extension. 
2. "Open" the code folder in the explorer for modules to show up correctly.
3. From the File tab, open Preferences - Settings. Search for venv and use `C:\Users\dirac\.venv` as the venv path. Use `C:\Users\dirac\.venv\artiq\Scripts\python.exe` as the default interpreter path.

## rclone

Download the 64-bit Intel/AMD binary for rclone (https://rclone.org/downloads/)

1. Extract the files into a folder named rclone, move the folder to `C:\Program Files`.
2. Download rclone.conf and rclone_sync.bat from the shell scripts section of github.
3. Start command prompt, navigate to the rclone folder and enter: start rclone.
4. Add `C:\Program Files\rclone` to PATH environmental variables.
5. Move rclone.conf to `C:\Users\Username\AppData\Roaming\rclone\`
6. Create a pcdata in C:\ (Or anywhere else of your choosing, just make sure that the rclone task starts in that directory).
6. Schedule a new task, selecting appropriate scheduling. Under actions, create a new action implementing rclone_sync.bat and start off in the location above the pcdata folder. Now, any files stored in pcdata will be copied over to the data folder in the labwide google drive. 

## SOLIDWORKS 2023

Download the SOLIDWORKS 2023 installer from here: [https://ucla.box.com/s/w2j22sp6x7nhd5fisrvusvsq16xs1tbr](https://ucla.box.com/s/w2j22sp6x7nhd5fisrvusvsq16xs1tbr)

When installing, you will need these two things:

>**Serial:** 9710 0022 3557 8119 P7FV WK3H

>**License server:** 25734@sw.pa.ucla.edu