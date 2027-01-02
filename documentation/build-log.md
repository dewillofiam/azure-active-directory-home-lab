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

On December 19, 2026, the user connected from the Windows workstation to `FNT-DC01` using Remote Desktop. The Windows Server desktop loaded and the Server Manager Dashboard was visible. This confirms that remote administration access is working through the restricted inbound RDP rule. The original screenshot shows the public IP in the floating RDP toolbar and must be redacted before it is published. The screenshot is now present at [Server Manager dashboard](../screenshots/azure-infrastructure/09%20fnt-dc01%20server%20manager%20dashboard%20.png). Published redaction has not been independently re-inspected.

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

The verification screenshot shows Active Directory Users and Computers with `fntbank.local` expanded. The screenshot was redacted and uploaded successfully to GitHub as `screenshots/active-directory/01 fntbank domain verified.png`. The GitHub folder listing was checked on December 19, 2026, and showed the file in the correct location.

### Next tasks

1. Complete Part 2: build and connect Client-1, including DNS and connectivity verification and domain join.
2. Then create departmental organizational units, the separate administrative account, and planned employee accounts.
3. Continue with account-security and network-activity exercises in the original checklist.

**Progress note:** This section records the later, verified AD DS installation and domain-promotion progress. It supersedes the earlier build-log statements that AD DS installation and domain creation were still pending. The earlier Azure infrastructure and networking records remain as historical evidence.

## Part 2: Windows client deployment and network configuration

**Status:** Client-1 deployed and running at verification; static IP and custom DNS configured in Azure. Guest DNS adoption, connectivity and domain membership verified on December 31, 2026.

| Setting | Value |
|---|---|
| VM | Client-1 |
| OS | Windows 11 Pro |
| Region | Central US |
| Resource group | FNTBANK-RG |
| VNet / subnet | FNTBANK-VNET / default (10.0.0.0/24) |
| Private IP | 10.0.0.5 (Static) |
| Public IP | None |
| Custom NIC DNS | 10.0.0.4 (FNT-DC01) |

### Evidence verified in GitHub on December 31, 2026

- [Client-1 running](../screenshots/azure-infrastructure/10%20client-1%20overview%20running.png)
- [Client-1 static private IP](../screenshots/networking-dns/client%201%20static%20private%20ip%20redacted.png)
- [Client-1 custom DNS](../screenshots/networking-dns/11%20client-1%20custom%20dns%20redacted%20%281%29.png)

File presence was verified, not the published image redactions. The Azure DNS page showed the custom setting; subsequent guest verification confirmed DNS adoption and name resolution. The VM agent was Not Ready at initial overview verification and needs rechecking.

### Client connectivity and DNS verification (December 31, 2026)

| Test | Observed result |
|---|---|
| hostname | Client-1 |
| ping 10.0.0.4 | 4 sent, 4 received, 0% loss, average 4 ms |
| ipconfig /all | IPv4 10.0.0.5; mask 255.255.255.0; gateway 10.0.0.1; DNS 10.0.0.4; DHCP enabled |
| nslookup fntbank.local | DNS server fnt-dc01.internal.cloudapp.net (10.0.0.4); domain resolved to 10.0.0.4 |

Azure delivers the reserved private IP through DHCP. Remote Desktop access was observed after the reported restart, but its connection path and current public exposure were not independently verified. The earlier no-public-IP setting describes deployment, not necessarily current configuration.

- [Client-1 connectivity test](../screenshots/network-testing/Windows%2011%20Network%20Connectivity%20Test.png)
- [Client-1 DNS configuration verification](../screenshots/networking-dns/14%20client-1%20dns%20verification.png)
- [Client-1 DNS resolution verification](../screenshots/networking-dns/15%20client-1%20dns%20resolution%20verification.png)

The three screenshot files were verified in the repository; their published redactions were not independently re-inspected.

### Next steps

1. Domain join and post-restart membership verification completed (see below).
2. Recheck current remote access exposure and VM agent status; see the January 2 domain controller DNS verification below for guest DNS results.

### Domain join and post-restart verification (December 31, 2026)

Client-1 was joined to `fntbank.local` using System Properties and authorized domain credentials. Windows displayed the welcome message confirming the join. Following the reported restart, the command `systeminfo | findstr /B /C:"Domain"` returned `Domain: fntbank.local`, confirming membership. No credentials are recorded.

- [Successful Client-1 domain join](../screenshots/client-domain-join/01%20client-1%20domain%20join%20successful.png)
- [Client-1 domain membership after restart](../screenshots/client-domain-join/02%20client-1%20domain%20membership%20verified.png)

Both evidence files were verified present on the main branch; published redactions were not independently re-inspected. Part 2 technical tasks are complete. Domain user sign-in and secure-channel testing have not been separately verified. Next planned stage: Part 3, organizational units and identity administration, preserving the existing checklist and fictional departments.


## Part 3: Organizational units and identity administration

**Verification completed:** January 2, 2027  
**Status:** Technical checklist complete; effective access testing remains unverified.

### Part 3 verification results

The IT, Finance and Management organizational units (OUs) and separate `IAMADMIN` account were created. The Delegation of Control Wizard was used to select user and group management tasks for IAMADMIN in each departmental OU, including password resets, reading user information and modifying group membership. PowerShell `Get-Acl` showed Allow entries for IAMADMIN in all three OUs, including GenericAll and CreateChild/DeleteChild. The displayed ACL output does not establish object-type or inheritance scope, and effective delegated access has not been functionally tested.

| Department | Employee | Username | Security group | Scope | Category |
|---|---|---|---|---|---|
| Finance | Michael Johnson | `mjohnson` | Finance Users | Global | Security |
| IT | John Smith | `jsmith` | IT Support | Global | Security |
| Management | Sarah Williams | `swilliams` | Management Users | Global | Security |

`Get-ADUser` confirmed all three employee accounts were enabled. Group membership was checked in Active Directory Users and Computers and verified with `Get-ADGroup` and `Get-ADGroupMember`. These checks confirm the configured group assignments, not effective resource access. All 18 Active Directory screenshot files are present on main; published image redactions were not independently inspected.

### Screenshot evidence

- [departmental organizational units created](../screenshots/active-directory/02%20departmental%20organizational%20units%20created.png)
- [iam admin account created](../screenshots/active-directory/03%20iam%20admin%20account%20created.png)
- [iam admin IT delegation](../screenshots/active-directory/04%20iam%20admin%20IT%20delegation.png)
- [iam admin management delegation](../screenshots/active-directory/05%20iam%20admin%20management%20delegation.png)
- [iam admin finance delegation](../screenshots/active-directory/06%20iam%20admin%20finance%20delegation.png)
- [iam admin delegation verification](../screenshots/active-directory/07%20iam%20admin%20delegation%20verification.png)
- [michael johnson finance account created](../screenshots/active-directory/08%20michael%20johnson%20finance%20account%20created.png)
- [john smith IT account created](../screenshots/active-directory/09%20john%20smith%20IT%20account%20created.png)
- [sarah williams management account created](../screenshots/active-directory/10%20sarah%20williams%20management%20account%20created.png)
- [employee accounts powershell verification](../screenshots/active-directory/11%20employee%20accounts%20powershell%20verification.png)
- [management security group created](../screenshots/active-directory/12%20management%20security%20group%20created.png)
- [IT support security group created](../screenshots/active-directory/13%20IT%20support%20security%20group%20created.png)
- [finance security group created](../screenshots/active-directory/14%20finance%20security%20group%20created.png)
- [finance group membership verified](../screenshots/active-directory/15%20finance%20group%20membership%20verified.png)
- [IT support group membership verified](../screenshots/active-directory/16%20IT%20support%20group%20membership%20verified.png)
- [management users group membership verified](../screenshots/active-directory/17%20management%20users%20group%20membership%20verified.png)
- [security groups powershell verification](../screenshots/active-directory/18%20security%20groups%20powershell%20verification.png)

### Next stage

Account security administration: configure account lockout policy, test lockout and unlock, practice password resets, disable and re-enable accounts, and inspect relevant event logs in checklist order. Current Azure NIC DNS mode, remote access exposure and Client-1 VM agent status remain separately unverified.

## Part 1 follow-up: Domain controller DNS verification

**Date:** January 2, 2027  
**Status:** Guest DNS configuration and diagnostic verification complete; Part 1 DNS checklist item closed.

On January 2, 2027, `ipconfig /all` on FNT-DC01 showed IPv4 `10.0.0.4`, DNS suffix `fntbank.local`, and local DNS resolvers `::1` and `127.0.0.1`. The domain controller diagnostic reported successful Connectivity and DNS tests for FNT-DC01 and a DNS pass for fntbank.local. The Basic DNS test warned that the adapter uses a dynamic IP. Azure had previously verified static private IP allocation at the NIC; Windows receives that reserved address through DHCP, which explains the warning. No guest static IP change is required on that evidence. The current Azure NIC DNS mode was not independently rechecked. Screenshot presence was verified; published redactions were not independently inspected.

- [Domain controller DNS configuration](../screenshots/networking-dns/16%20fnt-dc01%20dns%20configuration%20verified.png)
- [Domain controller DNS diagnostics](../screenshots/networking-dns/17%20fnt-dc01%20dns%20diagnostic%20verification.png)

