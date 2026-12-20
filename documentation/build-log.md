# Azure Lab Build Log

## Fresh rebuild: first server deployed and private IP configured

**Date:** December 19, 2026  
**Stage:** Preparing AD infrastructure in Azure  
**Status:** The first Windows Server VM is deployed and running. Its private IPv4 address is configured as Static. DNS on the network interface is set to Virtual network inherited. A restricted inbound RDP rule has been added, and a successful RDP sign-in to the server has been verified by opening Server Manager. Domain DNS setup and Active Directory installation are still pending.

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

### Network interface DNS setting

On December 19, 2026, the DNS servers page for network interface `fnt-dc01447` was checked. **Virtual network inherited** was selected, and the custom DNS option was not selected. The applied DNS servers display showed `None` at the time of review. This is the intended temporary configuration before AD DS and DNS are installed on `FNT-DC01`. After the domain controller DNS service is configured, the lab will point the appropriate network interfaces/clients to `10.0.0.4` and verify name resolution.

### Restricted RDP inbound rule

On December 19, 2026, an inbound security rule was added to network security group `FNT-DC01-nsg`, attached to the VM's network interface.

| Setting | Configured value |
|---|---|
| Rule name | `Allow-RDP-MyIP` |
| Priority | `300` |
| Source | IP Addresses |
| Source address | Administrator's current public IP, restricted with `/32` |
| Source port ranges | `*` |
| Destination | Any |
| Service | RDP |
| Destination port | `3389` |
| Protocol | TCP |
| Action | Allow |

The Azure Network settings page subsequently displayed the rule under **Inbound port rules** with port `3389`, protocol TCP, the restricted `/32` source, and action Allow. This verifies that the rule was added. A later RDP sign-in succeeded, confirming that the rule permits the trusted workstation to reach the server. The source IP may change, in which case the rule must be updated to the current trusted public IP before connecting.

The screenshot should be stored as `screenshots/azure-infrastructure/08 fnt-dc01 rdp rule.png` after sensitive IP information is redacted. The original capture includes public IP values and should not be published unredacted.

### Screenshot evidence uploaded

The following files were visible in the GitHub folder `screenshots/azure-infrastructure/` after the RDP evidence upload:

| File | Evidence |
|---|---|
| `01 resource group created.png` | Azure resource group creation |
| `02 virtual network configuration screenshot.png` | Virtual network configuration |
| `03 network deployed.png` | Successful virtual network deployment |
| `04 fnt dc01 deployment complete.png` | Successful VM deployment |
| `05 fnt dc01 overview running.png` | VM Overview showing Running status |
| `06 fnt dc01 static private ip.png` | IP configuration showing `10.0.0.4 (Static)` |
| `07 fnt-dc01 dns inherited.png` | NIC DNS mode set to Virtual network inherited |
| `08 fnt-dc01 rdp rule.png` | Restricted inbound RDP rule (`Allow-RDP-MyIP`) visible in the NSG rules list |

The screenshot `08 fnt-dc01 rdp rule.png` has now been uploaded and was verified in the GitHub folder listing on December 19, 2026. The screenshot shows the inbound rule in the NSG rules list. A successful RDP session was subsequently verified on December 19, 2026. The Windows Server desktop loaded and Server Manager opened. The floating RDP connection toolbar in the original screenshot displays the public IP, so that region must be blurred or cropped before the screenshot is uploaded to this public repository.

### Successful RDP sign-in verification

On December 19, 2026, the user connected from the Windows workstation to `FNT-DC01` using Remote Desktop. The Windows Server desktop loaded and the Server Manager Dashboard was visible. This confirms that remote administration access is working through the restricted inbound RDP rule. The original screenshot shows the public IP in the floating RDP toolbar and must be redacted before it is published. Planned evidence filename after redaction: `screenshots/azure-infrastructure/09 fnt-dc01 server manager dashboard.webp`. The image has not yet been uploaded to GitHub.

### Remaining work in this infrastructure stage

1. Configure DNS for the Active Directory domain controller after AD DS installation.
2. Verify server connectivity and name resolution.
3. Continue with AD DS installation and domain creation only after network configuration is verified.

### Security and cost notes

- Before publishing screenshots, hide personal account information, subscription identifiers, public IP details, and source IP addresses.
- Do not include passwords, keys, or other secrets.
- Deleting the VM later does not automatically guarantee that separately managed disks, public IP resources, or other billable resources are deleted. Review the resource group at project cleanup.


## Active Directory domain controller setup

**Stage:** Deploying Active Directory  
**Status:** AD DS and DNS role installation succeeded on `FNT-DC01`. The server was promoted to a domain controller, restarted, and signed in again. Active Directory Users and Computers now displays the domain `fntbank.local`. This confirms that the domain is present in the directory management console.

### Roles installed

- **Active Directory Domain Services (AD DS):** Installation completed successfully.
- **DNS Server:** Selected and installed alongside AD DS for domain name resolution.

### Domain promotion and verification

- Target server: `FNT-DC01`
- DNS domain name shown in Active Directory Users and Computers: `fntbank.local`
- NetBIOS domain name used during promotion: `FNTBANK`
- Verification: Active Directory Users and Computers opened successfully and displayed the `fntbank.local` domain with the default containers, including Builtin, Computers, Domain Controllers, Managed Service Accounts, and Users.

### Current screenshot evidence

The latest verification screenshot shows Active Directory Users and Computers with `fntbank.local` expanded. The screenshot was reviewed in the conversation but has **not yet been uploaded to GitHub**. Before publishing it, redact the public IP displayed in the Remote Desktop connection toolbar.

Suggested filename: `screenshots/active-directory/01 fntbank domain verified.webp`

### Next tasks

1. Create the departmental organizational units: IT, Finance, and Management.
2. Verify the OU structure.
3. Create the planned employee accounts and assign them to the appropriate departments.
4. Continue with the account-security and network-activity exercises in the original lab checklist.

**Progress note:** This section records the later, verified AD DS installation and domain-promotion progress. It supersedes the earlier build-log statements that AD DS installation and domain creation were still pending. The earlier Azure infrastructure and networking records remain as historical evidence.
