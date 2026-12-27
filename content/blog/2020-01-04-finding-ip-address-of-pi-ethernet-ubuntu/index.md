---
title: "Quick tip: finding IP address of a PI connected thru Ethernet to your computer (with Ubuntu)"
date: 2020-01-04T11:31:00+00:00
slug: "quick-tip-finding-ip-address-of-a-pi-connected-thru-ethernet-to-your-computer-with-ubuntu"
aliases:
  - /2020/01/04/quick-tip-finding-ip-address-of-a-pi-connected-thru-ethernet-to-your-computer-with-ubuntu/
tags: ["dnsmasq", "ethernet", "ip", "nmtui"]
comments: false
---

If you need to configure a wireless connection to your board but don't want to wire it to your router (because you are lazy like me), you can connect it directly to your computer with an Ethernet cable and SSH into it:

1. Connect the board to your computer with an Ethernet cable.
2. Open the terminal and execute:

```bash
nm-connection-editor
```

3. Go to **Wired Connection Settings > IPv4 Settings**, change **Method** to **"Shared to other computers"**, and save it:

![IPv4 Settings in nm-connection-editor](nm-connection-editor.png)

4. Now open the terminal and run:

```bash
cat /var/lib/misc/dnsmasq.leases
```

You will get the board IP there:

![Finding the board IP in dnsmasq.leases](dnsmasq-leases.png)

With this IP you can SSH into the board and configure the wireless connection, in my case using tools like `nmtui` or `armbian-config`.
