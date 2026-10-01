Labrad is great! (If you know how to use it.) An operational understanding is sufficient for most purposes.

# Addendum - LabRad for dummies called Nick, writte by Nick

Step 1: run

windows cmd : C:\Users\Dirac\anaconda3\envs\artiq\Scripts\launcher.exe run



Step2: use tray launcher to launch

## Labrad servers

Labrad servers are python classes that inherit from the `LabradServer` class. There are various "base" servers that inherit from `LabradServer`. These are meant to be derived from and should not be run directly, e.g. `serial_device_server`, `tcp_server`, or `hv500_base_server` (all located in `thorium\control\servers`). Servers that are meant to be run directly will have node information in a multiline comment above all the code, as shown below. The comment, although invisible to the python compiler, indicates that the server is to be loaded into the labrad web interface (see the following section).

![image](https://github.com/Leibrandt-Lab/wiki/assets/134661263/ae4e2e82-bd03-4291-b927-276f06125ed7)

A labrad server usually communicates with one experimental device, e.g. a voltage supply. Commands are programmed into servers to e.g. set the supplied voltage or read back the current voltage. Server commands can be called through the labrad connection object (see jupyter notebook code below).

### Asynchronous programming and twisted

Labrad runs on twisted. The twisted python module facilitates "asynchronous, callback-based programming, where instead of having blocking code in your program or using threads to run blocking code, you have functions that return immediately and then begin a callback chain when data is available". Let's parse that some. 

Suppose you are writing code to stabilize the temperature of three devices. You have access to three very slow ADCs and three resistive heating elements, one for each laser diode. The simplest code would schematically resemble the following.

```
while True:
    T1 = device1_get_temp()
    I1 = current_from_temp(T1)
    heater1_set_current(I1)

    T2 = device2_get_temp()
    I2 = current_from_temp(T2)
    heater2_set_current(I2)

    ...
```

While this is perfectly executable python code, it is slower than is strictly necessary. The `device1_get_temp()` call takes ages to return a result (the ADCs are slow) and blocks the next feedback sequence, addressing the second device, from executing. This is called a blocking call or blocking code. Ideally we would somehow run each feedback sequence in parallel. This is precisely what twisted's [deferred](https://docs.twistedmatrix.com/en/stable/core/howto/defer.html) construct allows. In particular, we write the `get_temp` function to return a deferred (see `inlineCallbacks` later).

```
while True:
    T1_def = device1_get_temp()
    T1_def.add_callback(current_from_temp)
    T1_def.add_callback(heater1_set_current)

    T2_def = device1_get_temp()
    T2_def.add_callback(current_from_temp)
    T2_def.add_callback(heater1_set_current)
    ...
```

The deferred `T1_def` can be thought of as a placeholder for the ADC's temperature reading. The script runs `T1_def = device1_get_temp()` without waiting for a response from the ADC and schedules the next couple of lines to run when the ADC returns a temperature reading. This allows twisted's director (called the reactor) to proceed to the following lines of code without delay and thereby request temperature readings from all of the ADCs in quick succession. When the first ADC finally returns a temperature reading, the deferred "fires" and twisted's reactor promptly runs the associated callback (or callback chain) before continuing on. The advantage of querying each slow-to-return ADC simultaneously is clear -- we are **waiting in parallel**. This approach is especially powerful in the case of a large number of slow ADCs or, more generally, in the case of many different lab devices communicating with a network of PCs simultaneously.

## Server Example

The simplest and most transparent example of a labrad server is `dlc_base_server` in `thorium\control\servers`. From `labrad.server` we import the `LabradServer` base class and the `setting` decorator. From the `twisted` module we import the `inlineCallbacks` decorator and the `returnValue` function.

![image](https://github.com/Leibrandt-Lab/wiki/assets/134661263/308d9082-490f-4dbe-9a4f-c8962f1d01d5)

The `inlineCallbacks` decorator is best described in the [twisted documentation](https://twisted.org/documents/13.2.0/api/twisted.internet.defer.inlineCallbacks.html). In short, the `inlineCallbacks` decorator allows one to write code around a deferred as though it is an ordinary variable. Do not be fooled: the deferred is being treated by the reactor in exactly the same way as the slow ADC example above. Crucially, `inlineCallbacks` always returns a deferred when fed a generator in the form of a yield, such that the reactor will treat the wrapped function asynchronously. This applies equally to the `setting` decorator which derives from `inlineCallbacks`. When returning values with either decorator, the `returnValue` function is preferred for clarity despite the fact that an ordinary `return` will work identically in python 3. (The motivated reader is encouraged to learn about Signals and ErrBacks.)

The setting decorator is reserved for frontend server functions. For example, we have a setting to get the current piezo voltage in `dlc_base_server`. It is possible to access settings / server functions through the labrad connection object as seen below. Multiple labrad connections can be made to the same labrad node. The node's ip address is specified by the `host` kwarg when creating a connection. In particular, any labrad node on the local network can be accessed by any PC connected to the local network, such that it is possible to control any device from any lab computer.

![image](https://github.com/Leibrandt-Lab/wiki/assets/134661263/73111448-9fcc-4643-9d8e-3fec3b14d381)

Note the syntax for settings. For example, if I want to take a string as an input and return a float array, I would use 
```
@setting(2, var_str="s", returns='*v')
def example_function(var_str):
    ...
```

For more, refer to https://sourceforge.net/p/labrad/wiki/DataTypes/.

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

_Note: This batch file, named `run_labrad.bat`, can be found on any of the lab's computers.

In this case we run the node in the `artiq` anaconda environment (by opening an Anaconda Command Prompt).

Once this is done, we can access the LabRAD web browser interface by opening a Chromium window and typing `localhost:7667`. The password for the labrad web browser interface is the `LABRADPASSWORD` environment variable (or blank in some cases). The username is blank.

The web interface serves a number of functions. Perhaps the most important is it allows one to run and stop servers: `http://localhost:7667/nodes`. This interface is only a convenience: one may run servers in an anaconda prompt by activating the artiq environment (or in an ordinary command prompt in the case of a local python install) and running `python path_to_server/server.py`.

## Labrad's datavault and parametervault

Labrad also has a framework for recording data and parameters upon running an experiment. It is yet to be seen whether we will use these functionalities or rely on the equivalents in artiq... There is also scriptscanner which is labrad's analog to artiq's scheduler. We might decide to run artiq experiments unless scriptscanner offers a specific advantage -- not too hard to set up IIRC.