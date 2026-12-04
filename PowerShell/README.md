# PowerShell — Infrastructure Administration

The following completed command-line exercises are documented with their original context and evidence. No standalone infrastructure-only script has been published yet; the existing domain controller health report and user inventory scripts remain in the [AD DS portfolio](https://github.com/DigiBanham/Active-Directory-DS-Portfolio/blob/main/PowerShell/README.md), with standalone validation pending.

## Documented commands

- [Server and network configuration verification](../Documentation/01-Environment-and-Server-Configuration.md#network-configuration-verification)
- [DHCP scope and lease verification](../Documentation/04-DHCP-Server-Configuration.md#6-dhcp-server-and-scope-verification)
- [RRAS verification](../Documentation/03-Routing-and-Remote-Access.md#4-rras-and-network-configuration-verification-on-dc1)
- [DNS registration](../Troubleshooting/01-Multihomed-DNS-Registration.md) and [forwarder diagnostics](../Troubleshooting/02-DNS-Forwarder-Reachability.md)
- [Windows Time configuration and verification](../Troubleshooting/03-Domain-Controller-Health-and-Time.md)

## Deferred automation plans

| Planned script or exercise | Practical objective |
|---|---|
| `Test-DNSConfiguration.ps1` | Consolidate DNS registration, listening interface, forwarding, and resolution checks. |
| `Test-DHCPConfiguration.ps1` | Inspect DHCP service status, scope options, interface bindings, and leases. |

These are planned exercises, not implemented scripts. Use scoped operations and validate scripts before use; keep credentials out of source code.
