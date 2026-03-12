Use `C:\Users\dirac\OneDrive - University of California\Leibrandt Lab\Software\OpalKelly\FrontPanel SDK\FrontPanelUSB-Win-Win32-4.3.1.exe` to install the usb driver and necessary files. Download the sample bitfile `20111007-FP40-XEM6010-LX150.zip` from the OK pins browser `https://pins.opalkelly.com/downloads` (to produce `flashloader.bit`). Otherwise follow instructions `https://github.com/nist-ionstorage/digital-servo/tree/master`.

Gateware is flashed by connecting to the FPGA over usb and running the flashloader:

![image](https://github.com/user-attachments/assets/37720bce-629d-4e70-b0b7-fc848d49d608)

NOTE: It is sometimes necessary to copy the front panel dll file into the working directory *before* running flashloader.exe ``C:\Program Files\Opal Kelly\FrontPanelUSB\API-32"

<img width="1402" height="731" alt="image" src="https://github.com/user-attachments/assets/7876873a-d150-42a3-95e0-ff5514d3a3b1" />
