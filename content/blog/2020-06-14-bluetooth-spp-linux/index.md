---
title: "Quick tip: How to connect to Bluetooth SPP (serial port profile) devices in linux"
date: 2020-06-14T17:48:00+00:00
slug: "quick-tip-how-to-connect-to-bluetooth-spp-serial-port-profile-devices-in-linux"
aliases:
  - /2020/06/14/quick-tip-how-to-connect-to-bluetooth-spp-serial-port-profile-devices-in-linux/
comments: false
---

First, scan to find the MAC address of the device:

```bash
hcitool scan
```

Then, use the `rfcomm` command to connect to the specified MAC (it must be run as root):

```bash
sudo rfcomm connect /dev/rfcomm0 AA:BB:CC:DD:EE:FF 1
```

This will create the `rfcomm0` file inside your `/dev/`. Now just use any terminal to write to and read from it:

```bash
picocom /dev/rfcomm0
```

Or just write to it using `echo`:

```bash
echo "Test" >> /dev/rfcomm0
```

No baud-rate information is needed, as it is Bluetooth that dictates the speed.
