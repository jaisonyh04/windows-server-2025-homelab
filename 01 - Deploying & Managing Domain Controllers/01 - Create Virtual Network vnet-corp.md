### Purpose

Create a private virtual network for the homelab.

---
## 1 - Create the Virtual Network

1. Open *Virtual Machine Manager* → *Edit* → *Connection Details* → *Virtual Networks*.
2. Press **Add Network** `+` to create a new network.
3. Configure:

```
Name: vnet-corp
Mode: NAT
Forward to: Any physical device

IPv4 configuration:

Network: 10.10.10.0/24

DHCP:
Enabled

DHCP range:
10.10.10.100
10.10.10.200
```

4. Click **Finish**.


<img width="803" height="629" alt="Screenshot_20261211_022044" src="https://github.com/user-attachments/assets/b03b9163-ab37-425f-bdcd-a7c101d1c57e" />

 

> [!NOTE]
> Assigning static server addresses outside the DHCP pool prevents the DHCP server from dynamically allocating those same addresses to other devices.
