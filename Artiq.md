Artiq crates have a number of "cards" that connect with ribbon (EEM) cables to the actual FPGA, sometimes called the core device.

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

Read the various manuals!

General artiq coding manual
https://m-labs.hk/artiq/manual/utilities.html#module-artiq.frontend.artiq_flash

Flashing core device
https://github.com/sinara-hw/Kasli-SOC/wiki/compiling-and-flashing