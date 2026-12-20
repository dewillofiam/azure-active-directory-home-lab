# First National Bank Azure Active Directory Home Lab

## Project Status

**Status: Fresh rebuild in progress**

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

### Preparing AD infrastructure in Azure

- [x] Create Azure resource group (`FNTBANK-RG`).
- [x] Create virtual network (`FNTBANK-VNET`) and subnet (`default`, `10.0.0.0/24`).
- [x] Deploy Windows Server 2022 virtual machine (`FNT-DC01`).
- [x] Configure the server's private IPv4 address as Static (`10.0.0.4`).
- [x] Set the FNT-DC01 network interface DNS mode to Virtual network inherited (temporary, before AD DS/DNS setup).
- [ ] Configure DNS for the domain controller after installing AD DS.
- [ ] Verify server connectivity and secure remote administration access.

### Deploying Active Directory

- [ ] Install AD DS.
- [ ] Create the domain and promote `FNT-DC01` to a domain controller.
- [ ] Create organizational units and a separate administrative account.
- [ ] Deploy a Windows client and join it to the domain.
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
- `screenshots/active-directory/`
- `screenshots/client-domain-join/`
- `screenshots/account-security/`
- `screenshots/network-testing/`
- `documentation/`

The verified deployment and static private IP details are recorded in the [Azure build log](documentation/build-log.md).

### Azure infrastructure evidence

The following screenshots are visible in `screenshots/azure-infrastructure/`:

1. `01 resource group created.png`
2. `02 virtual network configuration screenshot.png`
3. `03 network deployed.png`
4. `04 fnt dc01 deployment complete.png`
5. `05 fnt dc01 overview running.png`
6. `06 fnt dc01 static private ip.png`

The last two screenshots show the VM running and its private IPv4 address configured as Static (`10.0.0.4`). The earlier dynamic-IP intermediate state is not needed as final evidence.

Only screenshots that support the current rebuild should be included. Hide personal account information, subscription identifiers, and public IP details before publishing. Never commit passwords, keys, or secrets.

## Working Method

Each stage will be completed and verified against the original lab checklist before moving to the next one. Screenshots will be reviewed and documented as the work progresses. This README reflects verified progress only.

## Security and Cost Notes

- Restrict remote administration access to trusted sources.
- Stop and deallocate Azure virtual machines when they are not in use.
- Check attached disks, public IPs, and other resources for ongoing charges after deallocation.
- At the end of the project, review and delete all unneeded lab resources.
