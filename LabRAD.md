Labrad is great! (If you know how to use it.) An operational understanding is sufficient for most purposes.

## Labrad servers

Labrad servers are python classes that inherit from the `LabradServer` class. There are various "base" servers that inherit from `LabradServer`. These are meant to be derived from and should not be run directly, e.g. `serial_device_server`, `tcp_server`, or `hv500_base_server` (all located in `thorium\control\servers`). Servers that are meant to be run directly will have node information in a multiline comment above all the code, as shown below. The comment, although invisible to the python compiler, indicates that the server is to be loaded into the labrad web interface (see the following section).

![image](https://github.com/Leibrandt-Lab/wiki/assets/134661263/ae4e2e82-bd03-4291-b927-276f06125ed7)

Servers are the fundamental object of labrad. The simplest and most transparent example is `dlc_base_server`. From `labrad.server` we import the `LabradServer` base class and the `setting` decorator. From the `twisted` module we import the `inlineCallbacks` decorator and the `returnValue` function.

### Asynchronous programming and twisted

Labrad runs on the twisted module under the hood. Twisted facilitates asynchronous, callback-based programming, where instead of having blocking code in your program or using threads to run blocking code, you have functions that return immediately and then begin a callback chain when data is available. Let's parse that some. 

Imagine you are writing code to stabilize the temperature of three electronic devices. You command three very slow ADCs that can read the temperature of each electronic device and a resistive heating element for each device. The simplest code would schematically resemble the following.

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

While this is perfectly executable python code, it is slower than is strictly necessary. The `device1_get_temp()` call takes ages to return a result because your ADCs are slow and blocks the second feedback sequence (addressing the second device) from executing. This is called a blocking call or blocking code. Ideally we would somehow run each feedback sequence in parallel. This is precisely what twisted's deferred construct allows. In particular, we write the `get_temp` function to return a deferred (see inlineCallbacks later).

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

The deferred `T1_def` can be thought of as a placeholder for the ADC's temperature reading. The script runs `T1_def = device1_get_temp()` without waiting for a response from the ADC and schedules the next couple of lines to run when the ADC finally returns a temperature reading. This allows twisted's director (called the reactor) to proceed to the following lines of code without delay and thereby request temperature readings from many devices in quick succession. When the first ADC returns a temperature reading, it is said the deferred "fires" and the twisted's reactor promptly runs the associated callback (or callback chain) before continuing on. The advantage of querying each slow-to-return ADC simultaneously is clear -- we are *waiting in parallel*. This approach is especially powerful in the case of a large number of slow ADCs or, better, in the case of many different lab devices communicating with a single PC simultaneously.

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


