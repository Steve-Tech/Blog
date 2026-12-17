---
layout: post
title:  "Realtek RTL8159 10Gbps on Linux without out-of-tree drivers"
---

As mentioned in the [kernel patch for the RTL8159](https://lore.kernel.org/netdev/20260505-rtl8159_net_next-v4-0-1a648a9c4d8d@birger-koblitz.de/):

> The RTL8159 requires firmware for the PHY in order to achieve a 10GBit link
> speed. Without firmware, only 5GBit were achieved. The firmware can be
> extracted from the out-of-tree r8152 driver-code where it is stored in the
> ram17 u8-array.

This quick post will show you how to extract that firmware.

<!--more-->

#### Download the required files

You do firstly need to download the out-of-tree driver from [Realtek's website](https://www.realtek.com/Download/List?cate_id=585). But you don't need to install it, we're just extracting the firmware from it.

You will also need to download my script to extract the firmware:

{% gist Steve-Tech/79979ac29bbfcc59747517863d6fec62 rtl8159-fw-extract.py %}

[View RTL8159 Firmware Extractor on GitHub Gist](https://gist.github.com/Steve-Tech/79979ac29bbfcc59747517863d6fec62)

#### Extract the firmware

1. Extract `r8152.c` from the downloaded driver, the `ram17` array contains the firmware. Place this file in the same directory as `rtl8159-fw-extract.py`.

2. Run `rtl8159-fw-extract.py`, which will extract the firmware from the `ram17` array and format it into a compatible firmware file for the mainline kernel driver.

    ```sh
    python3 rtl8159-fw-extract.py
    ```

3. Copy the resulting `rtl8159-1.fw` file to `/lib/firmware/rtl_nic/rtl8159-1.fw` (create the directories if they don't exist).

    ```sh
    sudo mkdir -p /lib/firmware/rtl_nic
    sudo cp rtl8159-1.fw /lib/firmware/rtl_nic/rtl8159-1.fw
    ```

4. Preferably reboot or alternatively reload the `r8152` kernel module to load the firmware.

    ```sh
    sudo modprobe -r r8152
    sudo modprobe r8152
    ```

    It might also be a good idea to update your initramfs, in case you have `r8152` loading during early boot.

#### Additional Notes

* You can also use [`rtlnic_fw`](https://gitlab.com/koblitz-rtlnic/rtlnic_fw) to produce `rtl8159-1.fw`, but loading up-to-date firmware is more finicky than `rtl8159-fw-extract.py`.
* It is also possible to copy the firmware file from the Windows driver and format it for the Linux driver, but I had stability issues with that.
