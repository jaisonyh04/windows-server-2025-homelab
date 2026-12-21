
### Purpose

Deploy Tailscale using Docker Compose on the Arch Linux host.

---
## 1 - Verify the Prerequisites

On the Arch Linux host, verify that Docker Engine is running:

```bash
systemctl is-active docker.service
```

Verify that the TUN device is available:

```bash
ls -l /dev/net/tun
```

If the TUN device is unavailable, load the corresponding kernel module:

```bash
sudo modprobe tun
```

Verify container connectivity to DC01:

```bash
sudo docker run --rm alpine ping -c 4 10.10.10.10
```

Verify container Internet connectivity:

```bash
sudo docker run --rm alpine wget -qO /dev/null https://example.com && echo "Internet OK"
```

---
## 2 - Create the Docker Compose Configuration

Create the Tailscale project directory:

```bash
sudo mkdir -p /opt/containers/tailscale
cd /opt/containers/tailscale
```

Create the Docker Compose configuration file:

```bash
sudo nano compose.yaml
```

Add the following configuration:

```yaml
services:
  tailscale:
    image: tailscale/tailscale:latest
    container_name: tailscale
    hostname: vpn01

    environment:
      TS_HOSTNAME: vpn01
      TS_STATE_DIR: /var/lib/tailscale
      TS_USERSPACE: "false"
      TS_AUTH_ONCE: "true"
      TS_ACCEPT_DNS: "false"

    volumes:
      - tailscale-state:/var/lib/tailscale

    devices:
      - /dev/net/tun:/dev/net/tun

    cap_add:
      - NET_ADMIN

    sysctls:
      net.ipv4.ip_forward: "1"

    restart: unless-stopped

volumes:
  tailscale-state:
```

Save and close the file.

### Configuration Parameters

| Parameter | Description |
| --- | --- |
| `image` | Official Tailscale container image. |
| `container_name` | Assigns a fixed container name. |
| `hostname` | Defines the container hostname. |
| `TS_HOSTNAME` | Defines the device name within the tailnet. |
| `TS_STATE_DIR` | Specifies the Tailscale state directory. |
| `TS_USERSPACE` | Enables kernel-mode networking when set to false. |
| `TS_AUTH_ONCE` | Reuses the existing authentication state. |
| `TS_ACCEPT_DNS` | Prevents the container from adopting tailnet DNS settings. |
| `volumes` | Preserves Tailscale authentication state. |
| `devices` | Provides access to the host TUN device. |
| `NET_ADMIN` | Grants network administration capabilities. |
| `sysctls` | Enables IPv4 forwarding within the container. |
| `restart` | Restarts the container automatically unless explicitly stopped. |

> [!NOTE]
> Docker Compose automatically creates a dedicated bridge network for the project. Subnet advertisement will be configured in the next procedure.

---
## 3 - Deploy the Tailscale Container

Validate the Docker Compose configuration:

```bash
sudo docker compose config
```

Download the official Tailscale image:

```bash
sudo docker compose pull
```

Create and start the container:

```bash
sudo docker compose up -d
```

Verify the container status:

```bash
sudo docker compose ps
```

---
## 4 - Authenticate the Tailscale Container

Display the container logs:

```bash
sudo docker compose logs tailscale
```

Locate the authentication URL.

1. Open the authentication URL in a web browser.
2. Sign in using the Tailscale account designated for the corporate homelab.
3. Complete the authentication process.
4. Approve the device if device approval is enabled.

Open the [Tailscale Admin Console](https://login.tailscale.com/admin).

1. Navigate to **Machines**.
2. Locate `vpn01`.
3. Verify that the device is connected.
4. Record the assigned Tailscale IPv4 address.

> [!IMPORTANT]
> Do not publish authentication URLs, authentication keys or persistent Tailscale state files in the GitHub repository.

---
## 5 - Verification

### Verify Container Status

```bash
sudo docker compose ps
```

Expected status:

```text
Up
```

### Verify Tailscale Connectivity

```bash
sudo docker compose exec tailscale tailscale status
sudo docker compose exec tailscale tailscale ip -4
```

Verify that the container is authenticated and has an assigned Tailscale IP address.

### Verify the Installed Version

```bash
sudo docker compose exec tailscale tailscale version
```

Record the installed Tailscale version.

### Verify the Tailscale Network Interface

```bash
sudo docker compose exec tailscale ip addr show tailscale0
```

Verify that the `tailscale0` virtual network interface exists.

### Verify the Docker Network

```bash
sudo docker network ls
sudo docker network inspect tailscale_default
```

Verify that the Tailscale container is attached to the dedicated Docker bridge network and that its subnet does not overlap with existing networks.

### Verify Corporate Network Connectivity

```bash
sudo docker compose exec tailscale ping -c 4 10.10.10.10
```

Verify that the Tailscale container can communicate with DC01.

### Verify Persistent Storage

```bash
sudo docker volume ls
sudo docker volume inspect tailscale_tailscale-state
```

Verify that the persistent volume exists.

### Verify Container Persistence

Recreate the container:

```bash
sudo docker compose up -d --force-recreate
```

Verify the Tailscale connection:

```bash
sudo docker compose exec tailscale tailscale status
sudo docker compose exec tailscale tailscale ip -4
```

Confirm that:

- The container reconnects automatically.
- No additional authentication is required.
- The assigned Tailscale IP address remains unchanged.
- No duplicate device is created in the Tailscale Admin Console.

> [!WARNING]
> Do not execute `docker compose down -v` unless intentionally deleting the persistent Tailscale state.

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

### What Is Kernel-Mode Networking?

Kernel-mode networking allows Tailscale to use the Linux kernel networking stack for VPN packet processing and routing.

### What Are Linux Capabilities?

Linux capabilities grant specific administrative permissions without requiring unrestricted privileged access.

The `NET_ADMIN` capability allows Tailscale to configure network interfaces and routing rules.

### What Is Persistent Container Storage?

Persistent storage allows application data to survive container removal and recreation.

Tailscale uses a Docker volume to preserve its authentication state and device identity.

---
## References

- [Tailscale - Docker](https://tailscale.com/docs/features/containers/docker)
- [Tailscale - Docker Configuration Parameters](https://tailscale.com/docs/features/containers/docker/docker-params)
- [Tailscale - Official Docker Image](https://hub.docker.com/r/tailscale/tailscale)
- [Docker - Compose Documentation](https://docs.docker.com/compose/)
- [Docker - Volumes](https://docs.docker.com/engine/storage/volumes/)
