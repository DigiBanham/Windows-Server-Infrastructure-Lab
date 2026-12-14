# Windows Server Infrastructure Lab

Hands-on Windows Server infrastructure deployment and network-service administration in Oracle VirtualBox. This repository documents the virtualization environment, DNS, DHCP, routing/NAT, Windows Time and initial file resource permissions used by the companion [Active Directory Domain Services Portfolio](https://github.com/DigiBanham/Active-Directory-DS-Portfolio). Both repositories describe the same shared lab, not two independent deployments.

## Project at a glance

| Metric | Lab result |
|---|---:|
| Virtual machines (shared environment) | 2 |
| Server | 1 (`DC1`) |
| Client | 1 (`CLIENT1`) |
| Internal IPv4 subnet | `172.16.0.0/24` |
| DHCP address pool | 101 addresses (`172.16.0.100`–`172.16.0.200`) |
| Implementation modules | 4 |
| Troubleshooting case study files | 3 |
| Source screenshots indexed | 70 |

## Explore by technical competency

| Competency | Documentation |
|---|---|
| Virtualization, addressing, server configuration | [Environment and server configuration](Documentation/01-Environment-and-Server-Configuration.md) |
| Routing and outbound connectivity | [RRAS/NAT](Documentation/03-Routing-and-Remote-Access.md) |
| Automatic client addressing | [DHCP server configuration](Documentation/04-DHCP-Server-Configuration.md) |
| DNS registration and listening interfaces | [Multihomed DNS registration](Troubleshooting/01-Multihomed-DNS-Registration.md) |
| DNS resolution and forwarder diagnostics | [DNS forwarder reachability](Troubleshooting/02-DNS-Forwarder-Reachability.md) |
| Windows Time and NTP | [Domain controller health and time synchronization](Troubleshooting/03-Domain-Controller-Health-and-Time.md) |
| Resource permissions | [Initial NTFS exercise](Documentation/05-File-Resource-Permissions.md) |
| Command-line administration | [PowerShell command index](PowerShell/README.md) |
| Evidence and references | [Screenshot index](Screenshots/README.md) · [Technical references](References/README.md) |

## Network architecture

![Current shared lab network topology](Architecture/Network-Topology.png)

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Server | `DC1` — Windows Server 2025 Datacenter Evaluation, Desktop Experience |
| Client | `CLIENT1` — Windows 11 Enterprise Evaluation (VirtualBox VM name `LabClient3`) |
| DC1 External | VirtualBox NAT; DHCP-assigned IPv4, observed `10.0.2.15` |
| DC1 Internal | VirtualBox Internal Network; static `172.16.0.1/24`, no default gateway |
| DHCP range | `172.16.0.100`–`172.16.0.200` |
| Client gateway and DNS | `172.16.0.1` |
| Domain | `juancloudsolutions.com` |

## Implementation highlights

- Deployed two VMs, assigned virtual hardware, configured dual network interfaces and verified static addressing and routing.
- Configured IPv4 DNS client settings and DNS listening/registration on a multihomed domain controller.
- Configured a DHCP scope, server authorization, and gateway and DNS options; verified the interface binding, client lease and connectivity.
- Implemented RRAS routing/NAT with separate internal and external interfaces; verified external DNS resolution and outbound TCP/443 connectivity.
- Tested DNS forwarders over IPv4/IPv6 and UDP/TCP, removed an unreachable forwarder and verified external resolution; retained diagnostic limitations.
- Configured two external NIST NTP peers and verified Stratum 2 synchronization and a passing DCDIAG Windows Time check.
- Examined direct group-based NTFS resource permissions; full AGDLP resource assignment and effective access are not yet verified.

## Scope and design notes

- Resource-constrained, self-directed lab, not production architecture: AD DS, DNS, DHCP, RRAS and time services share DC1. Production role separation and redundancy require design review.
- RRAS provides routing/NAT only; VPN and DirectAccess are not implemented.
- Domain deployment, AD-integrated DNS/service discovery, account administration, authorization testing and AD-specific scripts are in the [AD DS portfolio](https://github.com/DigiBanham/Active-Directory-DS-Portfolio).
- Original evidence filenames and paths are retained even where directory names reflect the original integrated project. Module numbering is retained where practical.

## 🧭 Current learning and planned extensions

**Currently learning / in progress:** Windows endpoint and network troubleshooting, ITSM ticketing workflows, shared folders, share/NTFS permissions, AGDLP resource assignment and effective-access validation. A dedicated domain member file server is a proposed expansion, subject to available hardware; it has not been deployed.

**Planned — advanced projects:** Server Core administration and [infrastructure PowerShell automation](PowerShell/README.md#deferred-automation-plans). No future configuration is represented as completed.
