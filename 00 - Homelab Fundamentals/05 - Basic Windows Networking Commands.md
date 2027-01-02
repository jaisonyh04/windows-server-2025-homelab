### Purpose
Practice basic Windows networking commands commonly used in IT Support, Help Desk and System Administration to identify network configurations and troubleshoot connectivity, DNS, DHCP and routing issues.

---
## 1. Using the ping Command

The `ping` command tests network reachability using ICMP Echo Request and Echo Reply messages.

### Ping an IP Address

Open Command Prompt and run:

```cmd
ping 10.10.10.10
```

Verify:

- Reply from the destination.
- Round-trip time in milliseconds.
- Packets sent, received and lost.

### Ping a Hostname

```cmd
ping DC01.corp.test
```

Verify that the hostname resolves to the correct IP address and that the destination responds.

### Continuous Ping

```cmd
ping -t 10.10.10.10
```

Press `Ctrl + C` to stop.

### Specify the Number of Requests

```cmd
ping -n 6 10.10.10.10
```

Sends six ICMP Echo Requests instead of the default four.

### Practical Use

- Troubleshoot network connectivity issues.
- Check whether a server is reachable.
- Monitor network reachability during server restarts or maintenance.
- Identify possible name resolution issues.

> [!important]
> A failed ping does not necessarily mean that the destination is offline. A firewall may be blocking ICMP traffic.

---
## 2. Using the ipconfig Command

The `ipconfig` command displays and manages TCP/IP configuration.

### Display Basic Network Configuration

```cmd
ipconfig
```

Identify:

- IPv4 address.
- IPv6 address.
- Subnet mask.
- Default gateway.

### Display Detailed Network Configuration

```cmd
ipconfig /all
```

Identify:

- Hostname.
- Physical address (MAC address).
- DHCP status.
- DHCP server.
- DNS servers.
- DHCP lease information.

### Release and Renew a DHCP Lease

Open Command Prompt as Administrator.

Release the current DHCP configuration:

```cmd
ipconfig /release
```

Request DHCP configuration:

```cmd
ipconfig /renew
```

Verify:

```cmd
ipconfig /all
```

> [!important]
> These commands apply to DHCP-enabled network adapters. Releasing a DHCP lease temporarily interrupts IPv4 connectivity. Perform this exercise from the virtual machine console rather than through a remote connection.
>
> Renewing a DHCP lease does not guarantee that a different IP address will be assigned.

### Flush the DNS Cache

```cmd
ipconfig /flushdns
```

Expected result:

```text
Successfully flushed the DNS Resolver Cache.
```

This command removes dynamically cached DNS records, including negative DNS responses.

### Practical Use

- Identify incorrect network configurations.
- Troubleshoot DHCP-related connectivity issues.
- Identify APIPA addresses (169.254.x.x).
- Identify incorrect DNS server configurations.
- Remove outdated DNS cache entries.

---
## 3. Using the getmac Command

The `getmac` command displays the MAC addresses of network adapters.

Open Command Prompt and run:

```cmd
getmac
```

Identify the physical address of the network adapter.

### Practical Use

- Identify network adapters.
- Collect information for DHCP reservations.
- Collect network information for asset inventory and troubleshooting.

---
## 4. Using the hostname Command

The `hostname` command displays the local computer name.

Open Command Prompt and run:

```cmd
hostname
```

Expected result when executed on WIN11-01:

```text
WIN11-01
```

### Practical Use

- Identify a workstation during remote support.
- Identify a computer account in Active Directory.
- Collect computer information when documenting IT support tickets.

---
## 5. Using the nslookup Command

The `nslookup` command queries DNS servers to troubleshoot name resolution.

### Forward DNS Lookup

Resolve a hostname to an IP address:

```cmd
nslookup DC01.corp.test
```

Expected hostname and IPv4 address:

```text
Name:    DC01.corp.test
Address: 10.10.10.10
```

### Reverse DNS Lookup

Resolve an IP address to a hostname:

```cmd
nslookup 10.10.10.10
```

> [!note]
> Reverse DNS resolution requires a corresponding PTR record in DNS.

### Resolve an External Domain Name

```cmd
nslookup google.com
```

Verify that the DNS server returns one or more IP addresses.

### Practical Use

- Troubleshoot DNS resolution issues.
- Identify the IP address associated with a hostname.
- Identify the hostname associated with an IP address.
- Verify internal and external DNS resolution.

---
## 6. Using the tracert Command

The `tracert` command identifies the network path toward a destination and displays response times for each responding hop.

### Trace a Network Route

```cmd
tracert google.com
```

Identify:

- Intermediate network hops.
- IP addresses or hostnames.
- Round-trip response times.
- Request timeouts.

### Specify the Maximum Number of Hops

```cmd
tracert -h 5 google.com
```

Limits the trace to a maximum of five hops.

### Practical Use

- Troubleshoot routing issues.
- Identify intermediate routers.
- Investigate network latency.
- Identify where communication may be failing along a network path.

> [!important]
> An asterisk (*) or request timeout does not necessarily indicate packet loss or a routing failure. Some routers do not respond to traceroute probes but continue forwarding network traffic.


---
## Key Concepts

### TCP/IP
A suite of networking protocols used to enable communication between devices across networks.

### ICMP
Internet Control Message Protocol. Used to report network errors and perform network diagnostics through tools such as ping and tracert.

### IP Address
A logical address used to identify a network interface and communicate across IP networks.

### Subnet Mask
Determines which portion of an IPv4 address identifies the network and which portion identifies the host.

### Default Gateway
A router used to forward network traffic to destinations outside the local subnet when no more specific route exists.

### DHCP
Dynamic Host Configuration Protocol. Automatically provides IP addresses and other network configuration to clients.

### DHCP Lease
The period during which a client is authorized to use an IP address assigned by a DHCP server.

### APIPA
Automatic Private IP Addressing. Allows Windows to assign itself an IPv4 link-local address in the 169.254.0.0/16 range when DHCP configuration cannot be obtained.

### MAC Address
A data-link layer address used to identify a network interface during local network communication.

### DNS
Domain Name System. Resolves domain names to IP addresses and provides other network resource information.

### DNS Cache
Locally stored DNS records used to reduce repeated DNS queries and improve name resolution performance.

### Forward DNS Lookup
Resolves a hostname to an IP address using DNS records such as A and AAAA records.

### Reverse DNS Lookup
Resolves an IP address to a hostname using PTR records.

### Network Hop
A step along a network path, typically representing a router forwarding traffic toward its destination.

### Latency
The time required for data to travel across a network.

### Packet Loss
Occurs when transmitted packets fail to reach their destination.

---
