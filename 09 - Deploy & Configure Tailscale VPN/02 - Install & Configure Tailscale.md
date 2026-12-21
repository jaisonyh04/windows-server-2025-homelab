### Purpose
Install and configure Tailscale on `VPN01` to establish secure connectivity with the corporate tailnet and prepare the server for subnet routing.

---
## 1 - Configure the Tailscale Repository

1. Install the required packages:

```bash
sudo apt update
sudo apt install curl ca-certificates
```

2. Create the keyring directory:

```bash
sudo mkdir -p --mode=0755 /usr/share/keyrings
```

3. Download the official Tailscale repository signing key:

```bash
curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/resolute.noarmor.gpg | sudo tee /usr/share/keyrings/tailscale-archive-keyring.gpg >/dev/null
```

4. Add the official Tailscale stable repository:

```bash
curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/resolute.tailscale-keyring.list | sudo tee /etc/apt/sources.list.d/tailscale.list
```

5. Update the APT package index:

```bash
sudo apt update
```

6. Verify the available Tailscale package:

```bash
apt-cache policy tailscale
```

> [!NOTE]
> The candidate package should originate from `pkgs.tailscale.com/stable/ubuntu`.
>
> The repository signing key allows APT to verify the authenticity and integrity of repository metadata and downloaded packages.

---
## 2 - Install Tailscale

Install Tailscale:

```bash
sudo apt install tailscale
```

Verify the installed version:

```bash
tailscale version
```

---
## 3 - Start and Enable the Tailscale Service

Start the Tailscale service and enable automatic startup:

```bash
sudo systemctl enable --now tailscaled.service
```

Verify the service status:

```bash
systemctl status tailscaled.service
```

---
## 4 - Authenticate VPN01

Connect VPN01 to the tailnet:

```bash
sudo tailscale up --accept-dns=false
```

1. Copy the authentication URL displayed in the terminal.
2. Open the URL in a web browser.
3. Sign in using the Tailscale account designated for the corporate homelab.
4. Complete the authentication process.
5. Approve the device if device approval is enabled.

> [!NOTE]
> The `--accept-dns=false` option prevents Tailscale from applying tailnet DNS settings to VPN01.
>
> VPN01 will continue using `DC01` (`10.10.10.10`) for DNS resolution.

---
## 5 - Verify VPN01 in the Tailscale Admin Console

1. Open the [Tailscale Admin Console](https://login.tailscale.com/admin).
2. Navigate to **Machines**.
3. Locate `vpn01`.
4. Verify that the device is connected.
5. Record the assigned Tailscale IPv4 address.

| Setting           | Expected value         |
| ----------------- | ---------------------- |
| Machine name      | `vpn01`                |
| Operating system  | Linux                  |
| Connection status | Connected              |
| Tailscale IPv4    | Assigned automatically |

---
## 6 - Verification
### Verify Corporate Network Connectivity

```bash
ping -c 4 10.10.10.10
resolvectl query dc01.corp.test
resolvectl status enp1s0
```

> [!NOTE]
> Verify that VPN01 can communicate with DC01 and continues using the corporate DNS server.

### Verify Configuration Persistence

Restart `VPN01`:

```bash
sudo reboot
```

Log in using the `sysadmin` account.

Verify the Tailscale service and connection:

```bash
systemctl is-active tailscaled.service
tailscale status
tailscale ip -4
```

Confirm that:

- The Tailscale service starts automatically.
- VPN01 reconnects without requiring additional authentication.
- The assigned Tailscale IP address remains unchanged.
- VPN01 appears connected in the Tailscale Admin Console.

---
## Key Concepts

### What Is Tailscale?
Tailscale is a mesh VPN solution built on WireGuard that provides encrypted connectivity between authorized devices across different networks.

### What Is a Tailnet?
A tailnet is a private network of devices and identities managed through Tailscale and governed by centralized access policies.

### What Is WireGuard?
WireGuard is a VPN protocol designed to provide secure and efficient encrypted network communication.

### What Is a TUN Device?
A TUN device is a virtual Layer 3 network interface that allows VPN software to exchange IP packets with the operating system.
Tailscale uses `/dev/net/tun` to create the `tailscale0` network interface.

### What Is a Tailscale IP Address?
Tailscale normally assigns each device an IPv4 address from the `100.64.0.0/10` shared address range and an IPv6 address.
These addresses identify devices within the tailnet independently of their local network addresses.

### What Is NAT Traversal?
NAT traversal allows devices behind NAT routers to establish connections without manually configuring inbound port forwarding.
Tailscale attempts to establish direct encrypted connections whenever possible.

### What Is DERP?
Designated Encrypted Relay for Packets (DERP) is Tailscale's relay infrastructure. It relays encrypted traffic when a direct connection between devices cannot be established.

### What Is the Tailscale Admin Console?
The Tailscale Admin Console is a centralized web-based management interface used to administer devices, users, access policies, subnet routes and DNS settings.
