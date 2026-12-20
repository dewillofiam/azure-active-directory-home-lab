# Azure Lab Build Log

## Fresh rebuild: first server deployed and private IP configured

**Date:** December 19, 2026  
**Stage:** Preparing AD infrastructure in Azure  
**Status:** The first Windows Server VM is deployed and running. Its private IPv4 address is configured as Static. DNS on the network interface is set to Virtual network inherited. Domain DNS setup and Active Directory installation are still pending.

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
| Network interface DNS mode | Virtual network inherited |
| Custom DNS server on NIC | Not configured |
| DNS name | Not configured |

### Deployment verification

Azure displayed **Your deployment is complete** for deployment `CreateVirtualMachine-FNT-DC01`. The VM Overview page showed `FNT-DC01` with status **Running** and operating system Windows Server 2022 Datacenter.

### Static private IP verification

In the network interface's **IP configurations** page, the primary IPv4 configuration `ipconfig1` was verified as:

- Virtual network: `FNTBANK-VNET`
- Subnet: `default` (`10.0.0.0/24`)
- Private IP address: `10.0.0.4`
- Allocation: **Static**

### Screenshot evidence uploaded

The following files were visible in the GitHub folder `screenshots/azure-infrastructure/` on December 19, 2026:

| File | Evidence |
|---|---|
| `01 resource group created.png` | Azure resource group creation |
| `02 virtual network configuration screenshot.png` | Virtual network configuration |
| `03 network deployed.png` | Successful virtual network deployment |
| `04 fnt dc01 deployment complete.png` | Successful VM deployment |
| `05 fnt dc01 overview running.png` | VM Overview showing Running status |
| `06 fnt dc01 static private ip.png` | IP configuration showing `10.0.0.4 (Static)` |

The GitHub folder listing was checked after upload and showed all six files. The intermediate screenshot showing the private address as Dynamic was not retained as final evidence because the Static configuration is the verified end state.

### Network interface DNS setting

On December 19, 2026, the DNS servers page for network interface `fnt-dc01447` was checked. **Virtual network inherited** was selected, and the custom DNS option was not selected. The applied DNS servers display showed `None` at the time of review. This is the intended temporary configuration before AD DS and DNS are installed on `FNT-DC01`. After the domain controller DNS service is configured, the lab will point the appropriate network interfaces/clients to `10.0.0.4` and verify name resolution.

### Remaining work in this infrastructure stage

1. Configure DNS for the Active Directory domain controller.
2. Verify server connectivity and secure remote administration access.
3. Continue with AD DS installation and domain creation only after network configuration is verified.

### Security and cost notes

- Before publishing screenshots, hide personal account information, subscription identifiers, and public IP details where practical.
- Do not include passwords, keys, or other secrets.
- Deleting the VM later does not automatically guarantee that separately managed disks, public IP resources, or other billable resources are deleted. Review the resource group at project cleanup.
