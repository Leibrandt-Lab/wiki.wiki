# Setting up the VPN
Nearly all lab computers are on a local network via our lab's wi-fi router. This router is locally hosting an OpenVPN server, which allows us to VPN into the lab's local network remotely. To do so, you will need to set up a VPN connection on your own computer. Follow the steps below.

1. Download and install the VPN client: [OpenVPN Connect](https://openvpn.net/client/)
2. Upon starting the OpenVPN Connect software, you will have the option to either use a URL or upload a configuration file; we will be using a configuration file
3. Click on `Upload File` and upload the .OVPN config file
4. The OpenVPN configuration file is located in the group's sharepoint drive: `Leibrandt Lab > General > Software > OpenVPN > OpenVPN-Config.ovpn`
5. Click (or toggle the switch to) connect to the VPN. That's it! If successful, you should be connected to the lab's local network now!