# Azure Lab Build Log

## Fresh rebuild: first server deployed and private IP configured

**Date:** December 19, 2026  
**Stage:** Preparing AD infrastructure in Azure  
**Status:** The first Windows Server VM is deployed and running. Its private IPv4 address has been changed to Static. DNS configuration and Active Directory installation are still pending.

### VM configuration

| Setting | Verified value |
|---|---|
| Resource group | `FNTBANK-RG` |
| VM name | `FNT-DC01` |
| Region | Central US |
| Availability zone | 1 |
| Operating system | Windows Server 2022 Datacenter |
| VM size | Standard D2als_v6 |
| vCPUs / memory | 2 vCPUs / 4 GiB |
| Virtual network | `FNTBANK-VNET` |
| Subnet | `default` (`10.0.0.0/24`) |
| Network interface | `fnt-dc01447` |
| Private IPv4 address | `10.0.0.4` |
| Private IP allocation | Static |
| VM status at verification | Running |
| VM agent status | Ready |
| DNS name | Not configured |

### Deployment verification

Azure displayed **Your deployment is complete** for deployment `CreateVirtualMachine-FNT-DC01`. The VM Overview page then showed `FNT-DC01` with status **Running** and Windows Server 2022 Datacenter.

### Static private IP verification

In the network interface's **IP configurations** page, the primary IPv4 configuration `ipconfig1` was verified as:

- Virtual network: `FNTBANK-VNET`
- Subnet: `default` (`10.0.0.0/24`)
- Private IP address: `10.0.0.4`
- Allocation: **Static**

### Remaining work in this infrastructure stage

1. Configure DNS for the Active Directory domain controller.
2. Verify connectivity and remote administration access.
3. Continue with AD DS installation and domain creation only after the network configuration is verified.

### Screenshot evidence to add

Save the reviewed screenshots in `screenshots/azure-infrastructure/` with these filenames:

- `02-fnt-dc01-review-create.webp` — VM configuration review.
- `03-fnt-dc01-deployment-complete.webp` — Azure deployment completion.
- `04-fnt-dc01-overview-running.webp` — VM Overview showing Running status.
- `05-fnt-dc01-static-private-ip.webp` — IP configuration showing `10.0.0.4 (Static)`.

The intermediate screenshot showing the address as Dynamic is not needed in the portfolio evidence because the final Static state is the relevant result.

Before publishing screenshots, hide personal account information, subscription identifiers, and public IP details. Do not include passwords, keys, or other secrets.
