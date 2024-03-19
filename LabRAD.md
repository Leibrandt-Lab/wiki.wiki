Labrad is great! (If you know how to use it.) An operational understanding is sufficient for most purposes.

## Labrad servers

Labrad servers are python classes that inherit from the `LabradServer` class. There are various "base" servers that inherit from `LabradServer`. These are meant to be derived from and should not be run directly, e.g. `serial_device_server`, `tcp_server`, or `hv500_base_server` (all located in `thorium\control\servers`). Servers that are meant to be run directly will have node information in a multiline comment above all the code, as shown below. The comment, although invisible to the python compiler, indicates that the server is to be loaded into the labrad web interface (see the following section).

![image](https://github.com/Leibrandt-Lab/wiki/assets/134661263/ae4e2e82-bd03-4291-b927-276f06125ed7)

Servers are the fundamental object of labrad. The simplest and most transparent example is `dlc_base_server`. From `labrad.server` we import the `LabradServer` base class and the `setting` decorator. From the `twisted` module we import the `inlineCallbacks` decorator and the `returnValue` function.

### Asynchronous programming

Labrad runs on the `twisted` module under the hood. `twisted` facilitates asynchronous, callback-based programming, where instead of having blocking code in your program or using threads to run blocking code, you have functions that return immediately and then begin a callback chain when data is available. Let's parse that some. 

Imagine you are writing code to stabilize the temperature of three electronic devices. You command three very slow ADCs that read the temperature of each electronic device and three resistive heating elements. The simplest code would schematically resemble the following.

```
While True:
    T1 = device1.get_temp()
    I1 = current_from_temp(T1)
    heater1.set_current(I1)

    T2 = device1.get_temp()
    I2 = current_from_temp(T2)
    heater1.set_current(I2)

    ...

```

The `inlineCallbacks` decorator is explained best in the [twisted documentation] (https://twisted.org/documents/13.2.0/api/twisted.internet.defer.inlineCallbacks.html). 

![image](https://github.com/Leibrandt-Lab/wiki/assets/134661263/308d9082-490f-4dbe-9a4f-c8962f1d01d5)

## Labrad web interface

The labrad web browser interface is accessible in a Chromium window at `localhost:7667` upon running `scalabrad-0.8.3\bin\labrad.bat` and `scalabrad-web-server-2.0.5\bin\labrad.bat`. These batch files should be in the program files directory (see the "Setting up a new computer" page). To load servers into the interface, it is necessary to run a labrad node. This can all be automated in a single batch file:

```
cd "C:\Program Files\scalabrad-0.8.3\bin"
start labrad.bat
cd "C:\Program Files\scalabrad-web-server-2.0.5\bin"
start labrad-web.bat
cd "C:\Users\Dirac\anaconda3\Scripts"
call activate.bat
CALL conda.bat activate artiq && start pythonw -m labrad.node -w "lab"
```

In this case we run the node in the `artiq` anaconda environment. The password for the labrad web browser interface is the `LABRADPASSWORD` environment variable (or blank in some cases). The username is blank.

The web interface serves a number of functions. Perhaps the most important is it allows one to run and stop servers: `http://localhost:7667/nodes`. This interface is only a convenience: one may run servers in an anaconda prompt by activating the artiq environment (or in an ordinary command prompt in the case of a local python install) and running `python path_to_server/server.py`.


