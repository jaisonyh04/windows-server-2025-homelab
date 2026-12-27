### Purpose
Reserve a range of static IP addresses for future homelab services connected to the default virtual network, preventing conflicts with dynamically assigned IP addresses.

### Network Configuration

|Setting|Value|
|---|---|
|Virtual network|`default`|
|Network mode|NAT|
|Network address|`192.168.122.0/24`|
|Default gateway|`192.168.122.1`|
|Static IP range|`192.168.122.2–99`|
|DHCP start|`192.168.122.100`|
|DHCP end|`192.168.122.254`|

---
## 1. Modify the DHCP Range

1. Shut down any virtual machines connected to the `default` virtual network.
2. Open **Virtual Machine Manager**.
3. Navigate to **Edit** → **Connection Details** → **Virtual Networks**.
4. Select `default`.
5. Click **Stop Network**.
6. Select the **XML** tab.
7. Locate the `<dhcp>` section and modify it as follows:

```xml
<dhcp>
  <range start='192.168.122.100' end='192.168.122.254'/>
</dhcp>
```

8. Click **Apply**.
9. Click **Start Network**.
10. Ensure that **Autostart** is enabled.

> [!NOTE]  
> If the XML editor is unavailable, navigate to **Edit** → **Preferences** and enable XML editing.

---
## 2. Verification

On the Arch Linux host, run:

```bash
sudo virsh net-dumpxml default
```

Verify that the output contains:

```bash
<ip address='192.168.122.1' netmask='255.255.255.0'>
  <dhcp>
    <range start='192.168.122.100' end='192.168.122.254'/>
  </dhcp>
</ip>
```

Verify that both virtual networks are active:

```bash
sudo virsh net-list --all
```

Expected output:

```bash
 Name        State    Autostart   Persistent
----------------------------------------------
 default     active   yes         yes
 vnet-corp   active   yes         yes
```
<img width="751" height="260" alt="image" src="https://github.com/user-attachments/assets/ce733d9c-a662-4242-bd00-7e09c23666f1" />
