### Purpose
Configure `VPN01` as a Tailscale subnet router to provide authorized remote clients with access to the `corp.test` corporate network.

---
## 1 - Check the current IPv4 forwarding configuration

```bash
sysctl net.ipv4.ip_forward
```

Review the existing firewall configuration:

```bash
sudo ufw status verbose
sudo nft list ruleset
```

> [!NOTE]
> Forwarded traffic should be denied by default unless explicitly permitted. Review the existing firewall configuration before enabling IP forwarding. Do not disable existing firewall protections.

---
## 2 - Enable IP Forwarding

1. Create a persistent kernel configuration file:

```bash
sudo nano /etc/sysctl.d/99-tailscale.conf
```

2. Add the following configuration:

```ini
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
```

3. Save and exit (**Ctrl** `+` **O** → **Enter** → **Ctrl** `+` **X**).

4. Apply the configuration:

```bash
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```

5. Verify that IP forwarding is enabled:

```bash
sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding
```

Expected output:

```text
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
```

> [!NOTE]
> Configuration files stored in `/etc/sysctl.d/` allow kernel parameters to persist across system restarts.
>
> IPv4 forwarding is required for the corporate subnet. IPv6 forwarding is also enabled following Tailscale's standard Linux subnet router configuration.

---
## 3 - Advertise the Corporate Subnet

Configure `VPN01` to advertise the corporate network:

```bash
sudo tailscale set --advertise-routes=10.10.10.0/24
```

### Configuration Parameters

| Parameter          | Purpose                                      |
| ------------------ | -------------------------------------------- |
| `tailscale set`    | Modifies the existing Tailscale configuration |
| `--advertise-routes` | Specifies the networks reachable via VPN01  |
| `10.10.10.0/24`    | Corporate network advertised to the tailnet |

> [!NOTE]
> Using `tailscale set` modifies the specified setting without resetting the existing Tailscale configuration.
>
> `VPN01` will continue using `DC01` as its DNS server.

---
## 4 - Approve the Advertised Subnet

1. Open the [Tailscale Admin Console](https://login.tailscale.com/admin).
2. Navigate to **Machines**.
3. Locate `vpn01`.
4. Select **...** → **Set up subnet router...**.
5. Enable the advertised subnet `10.10.10.0/24`.
6. Save the configuration.
7. Verify that the subnet route is approved.

```text
10.10.10.0/24
```

7. Select **Save**.
8. Verify that the subnet route is approved.

> [!NOTE]
> Route advertisement makes the corporate subnet available for approval.
>
> Route approval allows the subnet route to be distributed to Tailscale clients.
>
> Access policies independently determine which users and devices are authorized to communicate with the advertised subnet.

---
## 5 - Verification

### Verify IP Forwarding

```bash
sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding
```

> [!NOTE]
> Verify that both parameters return `1`.

### Verify Tailscale Configuration

```bash
sudo tailscale debug prefs
```

Locate the following configuration parameters:

```json
"AdvertiseRoutes": [
    "10.10.10.0/24"
],
"NoSNAT": false,
"RouteAll": false,
"CorpDNS": false
```

| Parameter         | Expected value   | Purpose                       |
| ----------------- | ---------------- | ----------------------------- |
| `AdvertiseRoutes` | `10.10.10.0/24`  | Advertised corporate subnet   |
| `NoSNAT`          | `false`          | Source NAT remains enabled    |
| `RouteAll`        | `false`          | Do not accept subnet routes   |
| `CorpDNS`         | `false`          | Do not apply tailnet DNS      |

> [!NOTE]
> The `tailscale debug prefs` command displays internal configuration preferences. Its output format may change between Tailscale versions.

### Verify the Tailscale Admin Console

1. Navigate to **Machines** → **vpn01**.
2. Verify that VPN01 is connected.
3. Verify that `10.10.10.0/24` is approved under **Subnets**.

### Verify Configuration Persistence

Restart VPN01:

```bash
sudo reboot
```

Log in using the `sysadmin` account.

Verify the Tailscale service and IP forwarding:

```bash
systemctl is-active tailscaled.service
sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding
tailscale status
```

Verify that:

- The Tailscale service starts automatically.
- VPN01 reconnects to the tailnet.
- IP forwarding remains enabled.
- The corporate subnet remains advertised and approved.

---
## Key Concepts

### What Is a Subnet Router?
A subnet router connects a Tailscale network to a conventional IP network, allowing authorized clients to access devices that do not have Tailscale installed.

### What Is IP Forwarding?
IP forwarding allows an operating system to route packets between network interfaces instead of processing only traffic addressed to itself.

VPN01 forwards traffic between `tailscale0` and the corporate network interface.

### What Is Route Advertisement?
Route advertisement informs the Tailscale control plane that a subnet can be reached through a particular device.

VPN01 advertises the corporate subnet `10.10.10.0/24`.

### What Is Route Approval?
Route approval authorizes an advertised subnet route for distribution to Tailscale clients.

It does not independently grant permission to access the destination network.

### What Is Source NAT (SNAT)?
Source Network Address Translation modifies the source IP address of forwarded packets.

Tailscale subnet routers use SNAT by default. Corporate devices receiving connections through VPN01 normally see `10.10.10.40` as the source IP address.

This allows corporate devices to return traffic without requiring additional static routes.

### Subnet Router vs. Exit Node

| Feature        | Subnet Router              | Exit Node                  |
| -------------- | -------------------------- | -------------------------- |
| Purpose        | Access specific networks   | Route general Internet traffic |
| Traffic scope  | Advertised subnets         | Default routes             |
| Corporate VPN  | Internal resource access   | Centralized Internet access |
| VPN01          | Enabled                    | Disabled                   |
