# First National Bank Azure Active Directory Home Lab

## Project Status

**Status: Part 2 complete: Windows client deployed, connectivity and DNS verified, and domain membership confirmed**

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

These are planned test accounts. They will be documented as created only after that work is completed.

## Progress Tracker

### Part 1: Build the domain controller

- [x] Create Azure resource group (`FNTBANK-RG`).
- [x] Create virtual network (`FNTBANK-VNET`) and subnet (`default`, `10.0.0.0/24`).
- [x] Deploy Windows Server 2022 virtual machine (`FNT-DC01`).
- [x] Configure the server's private IPv4 address as Static (`10.0.0.4`).
- [x] Set the FNT-DC01 network interface DNS mode to Virtual network inherited (temporary, before AD DS/DNS setup).
- [x] Add an inbound RDP rule restricted to the administrator's current public IP (`/32`) on TCP port `3389`.
- [x] Verify the RDP connection from the Windows workstation. (Successful sign-in verified; Server Manager dashboard opened.)
- [ ] Configure DNS for the domain controller after installing AD DS.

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

- [ ] Create organizational units and a separate administrative account.
- [ ] Create employee accounts and department groups.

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

## Working Method

Each stage will be completed and verified against the original lab checklist before moving to the next one. Screenshots will be reviewed and documented as the work progresses. This README reflects verified progress only.

## Security and Cost Notes

- Restrict remote administration access to trusted sources. The current RDP rule is limited to one public source IP using a `/32` CIDR.
- A changing home/office public IP may require updating that rule before a later RDP session.
- Stop and deallocate Azure virtual machines when they are not in use.
- Check attached disks, public IPs, and other resources for ongoing charges after deallocation.
- At the end of the project, review and delete all unneeded lab resources.
