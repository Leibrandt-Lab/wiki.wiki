Labrad is great! (If you know how to use it.) An operational understanding is sufficient for most purposes.

### LabRAD servers

Labrad servers are python classes that inherit from the `LabradServer` class. There are various "base" servers that inherit from `LabradServer` but are not meant to be run directly, only derived from, e.g. `serial_device_server`, `tcp_server`, or `hv500_base_server` (all located in `C:\Users\Dirac\code\thorium\control\servers`).

### LabRAD web interface

The LabRAD web browser interface is accessible in a Chromium window at `localhost:7667` upon running `scalabrad-0.8.3\bin\labrad.bat` and `scalabrad-web-server-2.0.5\bin\labrad.bat`. These batch files should be in the program files directory (see the "Setting up a new computer" page).

The password for the LabRAD web browser interface is the LABRADPASSWORD environment variable (or blank in some cases). The username is blank.

The web interface serves a number of functions. Perhaps the most important is it allows one to run and stop servers: `http://localhost:7667/nodes`. This interface is only a convenience: one may run servers in an anaconda prompt by activating the artiq environment (or in an ordinary command prompt in the case of a local python install) and running `python path_to_server/server.py`.


