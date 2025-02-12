# Hardware and gateware

Artiq crates have a number of "cards" that connect with ribbon (EEM) cables to the actual FPGA, sometimes called the core device. Cards can require up to two cables for all functionality (e.g. DDS boards with the SUServo).

Gateware is compiled for a specific core device. (Kasli 2.0 or Kasli-SOC are the two options as of February 2025. Kasli-SOC is faster and generally superior.) A JSON file like the below specifies the core device version, whether it is a master, slave or standalone, the ip address, and the locations / types of the cards plugged into the core device.

```
{
    "target": "kasli_soc",
    "min_artiq_version": "7.0",
    "variant": "ucla4master",
    "hw_rev": "v1.1",
    "base": "master",
    "core_addr": "192.168.1.75",
    "peripherals": [
        {
            "type": "dio",
            "board": "DIO_SMA",
            "ports": [0],
            "bank_direction_low": "input",
            "bank_direction_high": "output"
        },
        {
            "type": "dio",
            "board": "DIO_SMA",
            "ports": [1],
            "bank_direction_low": "output",
            "bank_direction_high": "output"
        },
        {
            "type": "urukul",
            "dds": "ad9910",
            "ports": [2, 3],
            "clk_sel": 2
        },
        {
            "type": "urukul",
            "dds": "ad9910",
            "ports": [4, 5],
            "clk_sel": 2
        },
        {
            "type": "urukul",
            "dds": "ad9910",
            "ports": [6, 7],
            "clk_sel": 2
        },
        {
            "type": "urukul",
            "dds": "ad9912",
            "ports": [8, 9],
            "clk_sel": 2
        },
        {
            "type": "sampler",
            "ports": [10, 11]
        }
    ]
}
```

Gateware can be built into a binary (.bin) file on a computer running ubuntu and the right version of xilinx vivado (2022.2, I think). The .bin file can alternatively be downloaded using afws if you have bought a subscription. Flashing .bin files is easy -- it can be done over ethernet (only Kasli-SOC), by putting the .bin file into the on-board micro SD card (again only Kasli-SOC) or over serial (jtag). All of these are fairly straightforward and described in the manual.

# Device DB file

To control the artiq devices you need a device_db file. That specifies the devices and is a kind of software configuration. Device_db files can be built out of a json file. Artiq_master and artiq_run must refer to a specific ddb file to control devices.

# Data and user interfaces

https://m-labs.hk/artiq/manual/using_data_interfaces.html. You can initialize and mutate and read datasets in artiq code. This can even be live plotted if you use an RPC.

# Running artiq

![image](https://github.com/user-attachments/assets/b97c38f6-6fe6-4d10-9f65-f145cde54bc1)

"-D" option can be used in the msys2 command line to specify the device ip address. A "host" computer usually connects to the crate and then other computers talk to the crate through the host connection.

# Citations

Read the various manuals!

General artiq coding manual (bible)
https://m-labs.hk/artiq/manual/utilities.html#module-artiq.frontend.artiq_flash

Flashing core device
https://github.com/sinara-hw/Kasli-SOC/wiki/compiling-and-flashing