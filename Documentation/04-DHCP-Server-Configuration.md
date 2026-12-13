# DHCP Server Configuration

## Overview

I installed and configured the DHCP Server role on **DC1**, my Windows Server 2025 domain controller. The DHCP service provides IPv4 network configuration to clients connected to the lab's internal VirtualBox network.

I configured a DHCP scope for the `172.16.0.0/24` subnet. The scope distributes an IP address, default gateway, DNS server, and DNS domain suffix to clients. DC1's Internal adapter (`172.16.0.1`) serves as the default gateway and DNS server for the internal network.

## 1. Lab Environment and Network Design

I built the lab in Oracle VirtualBox with two virtual machines:

- **DC1:** Windows Server 2025 Datacenter Evaluation (Desktop Experience), configured as the domain controller and DHCP server.
- **CLIENT1:** Windows 11 Enterprise Evaluation, connected to the same VirtualBox Internal Network as DC1's Internal adapter.

The Active Directory domain is `juancloudsolutions.com`.

### DC1 network adapters

| Adapter | VirtualBox connection | IPv4 configuration | Purpose |
|---|---|---|---|
| External | NAT | DHCP-assigned address; previously observed as `10.0.2.15` | Upstream connectivity |
| Internal | Internal Network | Static `172.16.0.1/24`; no default gateway | Domain and client network |

The DHCP scope serves the `172.16.0.0/24` internal subnet. DC1's Internal adapter uses the static address `172.16.0.1`, which is outside the DHCP pool.

### Client traffic flow

1. CLIENT1 obtains its IPv4 configuration from DC1's DHCP service over the Internal Network.
2. CLIENT1 uses `172.16.0.1` as its default gateway.
3. DC1 forwards client traffic through its Routing and Remote Access (RRAS) NAT configuration.
4. DC1's External adapter sends the traffic to the VirtualBox NAT network.

The Internal adapter does not have a default gateway. The upstream default route is configured on DC1's External adapter.

## 2. DHCP Server Role Installation

I installed the DHCP Server role through **Server Manager > Add Roles and Features** and included the DHCP management tools.

![Installing the DHCP Server role through Server Manager](../Screenshots/Network-Services/DHCP/01-DHCP-Install.png)

*Figure 1. DHCP Server role and management tools installation.*

### DHCP post-installation configuration

After installing the role, I opened the DHCP Post-Installation Configuration Wizard. The post-installation task creates two security groups for DHCP administration:

- **DHCP Administrators:** Provides permissions to manage DHCP server settings.
- **DHCP Users:** Provides read-only access to DHCP server information.

These groups support delegated administration of the DHCP service.

![DHCP post-installation wizard describing the security-group creation task](../Screenshots/Network-Services/DHCP/02-DHCP-Post-Install.png)

*Figure 2. DHCP Post-Installation Configuration Wizard describing the DHCP Administrators and DHCP Users groups.*

In an Active Directory environment, the DHCP server must also be authorized in Active Directory before it can lease addresses. Authorization is covered in Section 5.

After completing the post-installation configuration, I opened the DHCP management console from **Server Manager > Tools > DHCP**.

![Opening the DHCP management console from Server Manager](../Screenshots/Network-Services/DHCP/01a-Openning-DHCP.png)

*Figure 3. DHCP management console available from Server Manager's Tools menu.*

## 3. DHCP Scope Configuration

I created an IPv4 scope for the internal VirtualBox network by starting the **New Scope** workflow from the DHCP management console.

![Starting the New Scope workflow in the DHCP console](../Screenshots/Network-Services/DHCP/03a-New-DHCP-Scope.png)

*Figure 4. Starting DHCP scope creation.*

### Scope name

I named the scope `172.16.0.100 - 200` to identify the address range assigned to the internal network.

![Configuring the DHCP scope name](../Screenshots/Network-Services/DHCP/03b-DHCP-Scope-Name.png)

*Figure 5. DHCP scope name and description.*

### Address range and subnet mask

I configured the following IPv4 address range and subnet mask:

| Setting | Configured value |
|---|---|
| Scope ID / subnet | `172.16.0.0` |
| Start address | `172.16.0.100` |
| End address | `172.16.0.200` |
| Subnet mask | `255.255.255.0` |
| Prefix length | `/24` |

![Configuring the DHCP address range and subnet mask](../Screenshots/Network-Services/DHCP/03b-DHCP-Scope-Rage.png)

*Figure 6. DHCP scope address range and `/24` subnet mask.*

I selected this range to accommodate the relatively small number of virtual machines and clients expected in the lab. The configured range includes both endpoints, so `172.16.0.100` through `172.16.0.200` provides **101 addresses**.

### Address exclusions and lease duration

I did not configure any address exclusions. DC1's static address (`172.16.0.1`) is outside the dynamic pool and therefore does not need to be excluded.

I configured the DHCP lease duration to **8 days**.

## 4. DHCP Scope Options and Activation

I configured the scope options so DHCP clients receive the network settings required to participate in the domain and communicate beyond the local subnet.

### Default gateway

I configured DHCP Option 003 (Router) with `172.16.0.1`, the IPv4 address assigned to DC1's **Internal** network adapter.

CLIENT1 uses this address as its default gateway when communicating with destinations outside the local subnet. DC1's RRAS/NAT configuration forwards that traffic through its External adapter to the VirtualBox NAT network.

The gateway option is distributed to DHCP clients; it is not configured as a default gateway on DC1's Internal adapter.

I corrected the gateway value in the DHCP scope options and captured an updated screenshot showing `172.16.0.1`.

![DHCP Option 003 configured with the corrected internal gateway address](../Screenshots/Network-Services/DHCP/03c-DHCP-Configuring-Gateway-For-Internal-Clients.png)

*Figure 7. DHCP Option 003 — Router configured as `172.16.0.1`.*

### DNS settings

I configured the parent DNS domain as `juancloudsolutions.com` and the DNS server address as `172.16.0.1`.

| DHCP option | Configured value | Purpose |
|---|---|---|
| 006 — DNS Servers | `172.16.0.1` | Directs clients to the DNS service on DC1 |
| 015 — DNS Domain Name | `juancloudsolutions.com` | Supplies the domain DNS suffix |
| WINS | Not configured | No WINS server is used in this lab |

These settings direct DHCP clients to the domain controller's DNS service for name resolution.

![Configuring the DHCP parent domain and DNS server address](../Screenshots/Network-Services/DHCP/03d-DHCP-Parent-Domain-and-DNS-IP.png)

*Figure 8. DHCP parent domain and DNS server configuration.*

### Scope activation

At the end of the scope creation workflow, I selected the option to activate the scope immediately.

![Selecting the option to activate the DHCP scope](../Screenshots/Network-Services/DHCP/03e-DHCP-Activate-Scope.png)

*Figure 9. Activating the DHCP scope during scope creation.*

## 5. DHCP Server Authorization and Interface Binding

### Active Directory authorization

Because DC1 is joined to the Active Directory domain, the DHCP server must be authorized in Active Directory before it can lease addresses to domain clients.

I used the **Authorize** command in the DHCP management console to authorize the server.

![DHCP console server menu with the Authorize command selected](../Screenshots/Network-Services/DHCP/04-Authorize-Server-For-DHCP.png)

*Figure 10. DHCP server authorization command in the management console.*

I confirmed the authorization with:

```powershell
Get-DhcpServerInDC | Format-Table DnsName, IPAddress
```

DC1 (`dc1.juancloudsolutions.com`) appears in the authorized server list. The listed address, `10.0.2.15`, is DC1's External adapter address on the VirtualBox NAT network. The authorization entry is a directory record of which servers are allowed to lease addresses; it does not control which adapter serves clients. That is set by the interface binding below.

![Get-DhcpServerInDC output listing dc1.juancloudsolutions.com as an authorized DHCP server](../Screenshots/Network-Services/DHCP/04a-DC1-DHCP-Authorization-Verification.png)

*Figure 11. DC1 listed as an authorized DHCP server in Active Directory.*

### Network adapter binding

DC1 has two adapters, but only the Internal adapter should answer DHCP requests. The DHCP Server service binds only to network connections that have a static IPv4 address. A connection that obtains its own address through DHCP is not eligible for a DHCP server binding.

DC1's Internal adapter uses the static address `172.16.0.1`, so it is eligible. The External adapter receives its address from the VirtualBox NAT DHCP service, so the DHCP Server service does not bind to it.

I checked the bindings with:

```powershell
Get-DhcpServerv4Binding |
    Format-Table InterfaceAlias, IPAddress, BindingState
```

The output lists only the Internal adapter (`172.16.0.1`) with `BindingState` set to `True`. The External adapter does not appear because its DHCP-assigned address makes it ineligible for binding. Because of this, no `Set-DhcpServerv4Binding` change was needed to keep the DHCP service off the External adapter.

![Get-DhcpServerv4Binding output showing the Internal adapter bound at 172.16.0.1](../Screenshots/Network-Services/DHCP/06-DHCP-NetAdapter-Binding.png)

*Figure 12. DHCP server binding enabled on the Internal adapter only.*

## 6. DHCP Server and Scope Verification

I used PowerShell on DC1 to confirm the scope configuration and the options delivered to clients. The authorization and binding checks are covered in Section 5.

### Scope configuration

```powershell
Get-DhcpServerv4Scope -ScopeId 172.16.0.0 |
    Format-List ScopeId, Name, State, StartRange, EndRange,
                SubnetMask, LeaseDuration
```

The scope is `Active`, with the range `172.16.0.100`–`172.16.0.200`, subnet mask `255.255.255.0` and an 8-day lease duration.

![Get-DhcpServerv4Scope output showing the active 172.16.0.0 scope, range, mask and 8-day lease](../Screenshots/Network-Services/DHCP/07-DHCP-Scope-Configuration-Verification.png)

*Figure 13. Scope configuration for `172.16.0.0/24`.*

### Scope options

```powershell
Get-DhcpServerv4OptionValue -ScopeId 172.16.0.0 |
    Format-Table OptionId, Name, Value -AutoSize
```

The output confirms the configured scope options:

- Option 003 — Router: `172.16.0.1`
- Option 006 — DNS Servers: `172.16.0.1`
- Option 015 — DNS Domain Name: `juancloudsolutions.com`
- Option 051 — Lease: `691200` seconds (8 days)

![Get-DhcpServerv4OptionValue output listing the router, DNS server, DNS domain name and lease options](../Screenshots/Network-Services/DHCP/08-DHCP-Scope-Options-Verification.png)

*Figure 14. Scope options returned for `172.16.0.0`.*

### Additional checks

I also ran these checks without capturing screenshots:

| Command | Result |
|---|---|
| `Get-WindowsFeature -Name DHCP` | DHCP Server role `Installed` |
| `Get-Service -Name DHCPServer` | DHCP Server service `Running` |
| `Get-DhcpServerv4ExclusionRange -ScopeId 172.16.0.0` | No exclusion ranges returned |
| `Get-DhcpServerv4ScopeStatistics -ScopeId 172.16.0.0` | One address in use (CLIENT1) |

The DHCP management console also displays green status icons for the server and IPv4 node.

![DHCP management console displaying green status icons](../Screenshots/Network-Services/DHCP/05-IPv4-Green-Icon-Status.png)

*Figure 15. DHCP management console status following configuration.*

## 7. CLIENT1 Lease and Connectivity Validation

CLIENT1 originally had an APIPA address, as shown in the [CLIENT1 initial configuration screenshot](../Screenshots/Environment-Setup/07-Client-Initial-IP-Configuration.png). After the DHCP server was configured, I validated the client side.

### Client lease

On CLIENT1, I released and renewed the lease, then reviewed the full configuration:

```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
```

CLIENT1 received the expected configuration from DC1:

| Setting | Result |
|---|---|
| IPv4 address | `172.16.0.100` (first address in the pool) |
| Subnet mask | `255.255.255.0` |
| Default gateway | `172.16.0.1` |
| DHCP server | `172.16.0.1` |
| DNS server | `172.16.0.1` |
| DNS suffix | `juancloudsolutions.com` |

![ipconfig /all output on CLIENT1 showing the 172.16.0.100 lease, gateway, DNS server and DNS suffix from DC1](../Screenshots/Network-Services/DHCP/10-CLIENT1-DHCP-Verification-With-Ipconfig.png)

*Figure 16. CLIENT1 lease and options after `ipconfig /renew`.*

### Server-side lease record

On DC1, I confirmed the matching lease:

```powershell
Get-DhcpServerv4Lease -ScopeId 172.16.0.0 |
    Format-Table IPAddress, HostName, ClientId, AddressState
```

The lease table shows `172.16.0.100` assigned to `CLIENT1.juancloudsolutions.com` in the `Active` state.

![Get-DhcpServerv4Lease output showing an active lease for CLIENT1 at 172.16.0.100](../Screenshots/Network-Services/DHCP/11-CLIENT1-DHPC-Lease.png)

*Figure 17. Active DHCP lease for CLIENT1 on DC1.*

### Connectivity tests

I ran separate tests on CLIENT1 for gateway reachability, internal DNS, external DNS and outbound HTTPS:

```powershell
# Gateway reachability
Test-Connection 172.16.0.1 -Count 4

# Domain DNS resolution through DC1
Resolve-DnsName juancloudsolutions.com -Server 172.16.0.1

# Public DNS resolution through DC1
Resolve-DnsName www.microsoft.com -Server 172.16.0.1

# Outbound HTTPS through RRAS/NAT
Test-NetConnection www.microsoft.com -Port 443
```

All four tests succeeded. The gateway replied to four pings, DC1 resolved both the domain name and `www.microsoft.com`, and `Test-NetConnection` returned `TcpTestSucceeded : True` from source address `172.16.0.100`.

![CLIENT1 gateway ping and domain DNS resolution results](../Screenshots/Network-Services/DHCP/12-CLIENT1-Gateway-and-Domain-DNS-Tests.png)

*Figure 18. Gateway reachability and domain DNS resolution from CLIENT1.*

![CLIENT1 public DNS resolution and successful TCP 443 test to www.microsoft.com](../Screenshots/Network-Services/DHCP/13-CLIENT1-External-DNS-and-HTTPS-Tests.png)

*Figure 19. Public DNS resolution and outbound HTTPS from CLIENT1.*

The lease confirms DHCP address assignment. The successful HTTPS test also shows that RRAS/NAT on DC1 was forwarding client traffic at the time of testing.

## 8. Troubleshooting

| Symptom | Checks |
|---|---|
| CLIENT1 does not receive an IPv4 lease | Confirm the DHCP Server service is running, the scope is active, DC1 is authorized, and the Internal binding is enabled |
| CLIENT1 receives an address outside the expected range | Inspect the active lease and scope configuration; confirm CLIENT1 is connected to the intended VirtualBox Internal Network |
| Default gateway is incorrect | Inspect Option 003  and confirm it is `172.16.0.1` |
| DNS resolution fails | Confirm Option 006 is `172.16.0.1`, then test DNS directly against DC1 |
| Client can reach DC1 but not the internet | Check DC1's External default route and RRAS/NAT configuration |
| DHCP warnings appear in Event Viewer | Review the DHCP Server event log and check authorization, interface binding, and service state |

Two ticket-based DHCP troubleshooting scenarios in this environment, a stopped DHCP Server service and a workstation with an APIPA address, are documented in my [IT Support and Ticketing Lab](https://github.com/DigiBanham/IT-Support-and-Ticketing/blob/main/Documentation/02-DHCP-Network-Connectivity-Tickets.md).

## 9. Outcome and Next Validation

I configured a DHCP IPv4 scope for the lab's internal `172.16.0.0/24` network. The scope uses the address range `172.16.0.100`–`172.16.0.200`, an eight-day lease duration, no exclusions, and scope options that direct clients to DC1 for gateway and DNS services.

I corrected the DHCP router option to `172.16.0.1` and recaptured the gateway screenshot. The post-installation workflow creates the DHCP Administrators and DHCP Users security groups.

The authorization, binding, scope and option checks, client lease and client connectivity tests are documented in Sections 5–7, and CLIENT1 passed all recorded tests. The [RRAS/NAT module](03-Routing-and-Remote-Access.md) documents the routing configuration.

## References

- [Microsoft Learn: Install and configure DHCP Server on Windows Server](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server)
- [Microsoft Learn: What is DHCP Server in Windows Server?](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-top)
- [Microsoft Learn: DHCP scopes](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-scopes)
- [Microsoft Learn: DHCP server binding to static IP addresses](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/ee941100(v=ws.10))
- [Microsoft Learn: Deploy DHCP using Windows PowerShell](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-deploy-wps)
- [Microsoft Learn: Active Directory security groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)
