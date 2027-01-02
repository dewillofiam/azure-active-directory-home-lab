# First National Bank Azure Active Directory Home Lab

## Project Status

**Status: Part 3 complete: departmental OUs, delegated administration, employee accounts and security groups configured and verified; account security next**

This repository documents a new Azure Active Directory home lab for a fictional financial institution, First National Bank (FNTBANK). The environment is being rebuilt from scratch, beginning with Azure infrastructure and the first Windows Server virtual machine.

## Project Goals

- Build the Azure network and Windows Server infrastructure.
- Configure Windows Server as an Active Directory Domain Services (AD DS) domain controller.
- Create and manage fictional employee accounts and department security groups.
- Deploy a Windows client and join it to the domain.
- Practice account security administration and network troubleshooting.
- Capture screenshots and document each completed stage.

## Lab Scenario

The environment represents a small bank with three fictional departments:

- **IT:** John Smith (`jsmith`)
- **Finance:** Michael Johnson (`mjohnson`)
- **Management:** Sarah Williams (`swilliams`)

These fictional test accounts have been created and verified as enabled in Active Directory.

## Progress Tracker

### Part 1: Build the domain controller

- [x] Create Azure resource group (`FNTBANK-RG`).
- [x] Create virtual network (`FNTBANK-VNET`) and subnet (`default`, `10.0.0.0/24`).
- [x] Deploy Windows Server 2022 virtual machine (`FNT-DC01`).
- [x] Configure the server's private IPv4 address as Static (`10.0.0.4`).
- [x] Set the FNT-DC01 network interface DNS mode to Virtual network inherited (temporary, before AD DS/DNS setup).
- [x] Add an inbound RDP rule restricted to the administrator's current public IP (`/32`) on TCP port `3389`.
- [x] Verify the RDP connection from the Windows workstation. (Successful sign-in verified; Server Manager dashboard opened.)
- [x] Configure DNS for the domain controller after installing AD DS (guest configuration and DNS diagnostics verified).

- [x] Install AD DS and DNS Server roles on `FNT-DC01`.
- [x] Create the `fntbank.local` domain and promote `FNT-DC01` to a domain controller.
### Part 2: Build and connect the Windows client

- [x] Deploy Windows 11 Pro VM `Client-1` in Central US, `FNTBANK-VNET`, subnet `default`, without a public IP.
- [x] Configure static private IPv4 address `10.0.0.5` in Azure.
- [x] Configure custom NIC DNS server `10.0.0.4` (Windows adoption verified).
- [x] Restart Client-1 and verify Remote Desktop access (connection path and exposure not independently verified).
- [x] Test connectivity with `ping` and verify DNS using `ipconfig /all` and name resolution.
- [x] Join Client-1 to `fntbank.local`.
- [x] Restart Client-1 and verify domain membership using `systeminfo`.

### Part 3: Organizational units and identity administration

- [x] Create organizational units and a separate administrative account.
- [x] Configure departmental administrative delegation and inspect permission entries.
- [x] Create employee accounts and department groups.
- [x] Assign employees to their departmental security groups and verify group scope, category and membership.

### Account security

- [ ] Configure account lockout policy.
- [ ] Test account lockout and unlock.
- [ ] Practice password resets.
- [ ] Disable and re-enable accounts.
- [ ] Inspect relevant Windows event logs.

### Network activities

- [ ] Inspect ICMP, SSH, DHCP, DNS, and RDP traffic with Wireshark.
- [ ] Test the effect of Azure network security group rules on connectivity.

## Screenshot and Documentation Structure

Screenshots and supporting notes are organized by stage:

- `screenshots/azure-infrastructure/`
- `screenshots/networking-dns/`
- `screenshots/active-directory/` (includes `01 fntbank domain verified.png`)
- `screenshots/client-domain-join/`
- `screenshots/account-security/`
- `screenshots/network-testing/`
- `documentation/`

The verified Azure deployment, static private IP, restricted RDP access, AD DS/DNS role installation, and `fntbank.local` domain verification are recorded in the [build log](documentation/build-log.md).

### Azure infrastructure evidence

The following screenshots are visible in `screenshots/azure-infrastructure/`:

1. `01 resource group created.png`
2. `02 virtual network configuration screenshot.png`
3. `03 network deployed.png`
4. `04 fnt dc01 deployment complete.png`
5. `05 fnt dc01 overview running.png`
6. `06 fnt dc01 static private ip.png`
7. `07 fnt-dc01 dns inherited.png`
8. `08 fnt-dc01 rdp rule.png`

The screenshots show the resource group and network, successful VM deployment, the VM running, its private IPv4 address configured as Static (`10.0.0.4`), the NIC DNS mode set to Virtual network inherited, and the restricted inbound RDP rule. A successful RDP session was then verified by signing in to `FNT-DC01` and opening Server Manager. The corresponding screenshot is now present: [Server Manager dashboard](screenshots/azure-infrastructure/09%20fnt-dc01%20server%20manager%20dashboard%20.png).

Only screenshots that support the current rebuild should be included. Hide personal account information, subscription identifiers, public IP details, and source IP addresses before publishing. The Server Manager screenshot's floating RDP toolbar must be redacted before upload. Never commit passwords, keys, or secrets.

### Domain controller DNS verification

On January 2, 2027, `ipconfig /all` on FNT-DC01 showed IPv4 `10.0.0.4`, DNS suffix `fntbank.local`, and local DNS resolvers `::1` and `127.0.0.1`. The domain controller diagnostic reported successful Connectivity and DNS tests for FNT-DC01 and a DNS pass for fntbank.local. The Basic DNS test warned that the adapter uses a dynamic IP. Azure had previously verified static private IP allocation at the NIC; Windows receives that reserved address through DHCP, which explains the warning. No guest static IP change is required on that evidence. The current Azure NIC DNS mode was not independently rechecked. Screenshot presence was verified; published redactions were not independently inspected.

- [Domain controller DNS configuration](screenshots/networking-dns/16%20fnt-dc01%20dns%20configuration%20verified.png)
- [Domain controller DNS diagnostics](screenshots/networking-dns/17%20fnt-dc01%20dns%20diagnostic%20verification.png)

### Client-1 screenshot evidence

- [Client-1 running](screenshots/azure-infrastructure/10%20client-1%20overview%20running.png)
- [Client-1 static private IP](screenshots/networking-dns/client%201%20static%20private%20ip%20redacted.png)
- [Client-1 custom DNS](screenshots/networking-dns/11%20client-1%20custom%20dns%20redacted%20%281%29.png)

- [Client-1 connectivity test](screenshots/network-testing/Windows%2011%20Network%20Connectivity%20Test.png)
- [Client-1 DNS configuration verification](screenshots/networking-dns/14%20client-1%20dns%20verification.png)
- [Client-1 DNS resolution verification](screenshots/networking-dns/15%20client-1%20dns%20resolution%20verification.png)

Client-1 successfully pinged 10.0.0.4 (4 replies, 0% loss, 4 ms average). Windows reports IPv4 10.0.0.5, subnet mask 255.255.255.0, gateway 10.0.0.1 and DNS server 10.0.0.4. The query `nslookup fntbank.local` returned 10.0.0.4. Screenshot file presence was verified; published redactions were not independently re-inspected. Windows displayed the domain welcome message. After the reported restart, `systeminfo | findstr /B /C:"Domain"` returned `fntbank.local`, confirming domain membership.

- [Successful Client-1 domain join](screenshots/client-domain-join/01%20client-1%20domain%20join%20successful.png)
- [Client-1 domain membership after restart](screenshots/client-domain-join/02%20client-1%20domain%20membership%20verified.png)

### Part 3 verification results

The IT, Finance and Management organizational units (OUs) and separate `IAMADMIN` account were created. The Delegation of Control Wizard was used to select user and group management tasks for IAMADMIN in each departmental OU, including password resets, reading user information and modifying group membership. PowerShell `Get-Acl` showed Allow entries for IAMADMIN in all three OUs, including GenericAll and CreateChild/DeleteChild. The displayed ACL output does not establish object-type or inheritance scope, and effective delegated access has not been functionally tested.

| Department | Employee | Username | Security group | Scope | Category |
|---|---|---|---|---|---|
| Finance | Michael Johnson | `mjohnson` | Finance Users | Global | Security |
| IT | John Smith | `jsmith` | IT Support | Global | Security |
| Management | Sarah Williams | `swilliams` | Management Users | Global | Security |

`Get-ADUser` confirmed all three employee accounts were enabled. Group membership was checked in Active Directory Users and Computers and verified with `Get-ADGroup` and `Get-ADGroupMember`. These checks confirm the configured group assignments, not effective resource access. All 18 Active Directory screenshot files are present on main; published image redactions were not independently inspected.

### Part 3 screenshot evidence

- [departmental organizational units created](screenshots/active-directory/02%20departmental%20organizational%20units%20created.png)
- [iam admin account created](screenshots/active-directory/03%20iam%20admin%20account%20created.png)
- [iam admin IT delegation](screenshots/active-directory/04%20iam%20admin%20IT%20delegation.png)
- [iam admin management delegation](screenshots/active-directory/05%20iam%20admin%20management%20delegation.png)
- [iam admin finance delegation](screenshots/active-directory/06%20iam%20admin%20finance%20delegation.png)
- [iam admin delegation verification](screenshots/active-directory/07%20iam%20admin%20delegation%20verification.png)
- [michael johnson finance account created](screenshots/active-directory/08%20michael%20johnson%20finance%20account%20created.png)
- [john smith IT account created](screenshots/active-directory/09%20john%20smith%20IT%20account%20created.png)
- [sarah williams management account created](screenshots/active-directory/10%20sarah%20williams%20management%20account%20created.png)
- [employee accounts powershell verification](screenshots/active-directory/11%20employee%20accounts%20powershell%20verification.png)
- [management security group created](screenshots/active-directory/12%20management%20security%20group%20created.png)
- [IT support security group created](screenshots/active-directory/13%20IT%20support%20security%20group%20created.png)
- [finance security group created](screenshots/active-directory/14%20finance%20security%20group%20created.png)
- [finance group membership verified](screenshots/active-directory/15%20finance%20group%20membership%20verified.png)
- [IT support group membership verified](screenshots/active-directory/16%20IT%20support%20group%20membership%20verified.png)
- [management users group membership verified](screenshots/active-directory/17%20management%20users%20group%20membership%20verified.png)
- [security groups powershell verification](screenshots/active-directory/18%20security%20groups%20powershell%20verification.png)

## Working Method

Each stage will be completed and verified against the original lab checklist before moving to the next one. Screenshots will be reviewed and documented as the work progresses. This README reflects verified progress only.

## Security and Cost Notes

- Restrict remote administration access to trusted sources. The current RDP rule is limited to one public source IP using a `/32` CIDR.
- A changing home/office public IP may require updating that rule before a later RDP session.
- Stop and deallocate Azure virtual machines when they are not in use.
- Check attached disks, public IPs, and other resources for ongoing charges after deallocation.
- At the end of the project, review and delete all unneeded lab resources.
