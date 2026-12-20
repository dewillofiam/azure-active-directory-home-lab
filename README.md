# First National Bank Azure Active Directory Home Lab

## Project Status

**Status: Fresh rebuild in progress**

This repository documents a new Azure Active Directory home lab for a fictional financial institution, First National Bank (FNTBANK).

The environment is being rebuilt from scratch. No existing server or domain controller is being assumed. The first server being prepared is named `FNT-DC01`.

## Project Goals

- Build the Azure network and Windows Server infrastructure.
- Configure Windows Server as an Active Directory Domain Services (AD DS) domain controller.
- Create and manage fictional employee accounts and department security groups.
- Deploy a Windows client and join it to the domain.
- Practice account security administration and network troubleshooting.
- Capture screenshots and document each completed stage.

## Lab Scenario

The environment will represent a small bank with three fictional departments:

- **IT:** John Smith (`jsmith`)
- **Finance:** Michael Johnson (`mjohnson`)
- **Management:** Sarah Williams (`swilliams`)

These are planned test accounts. They will be documented as created only after that work is completed.

## Progress Tracker

### Preparing AD infrastructure in Azure

- [ ] Create Azure resource group.
- [ ] Create virtual network and subnet.
- [ ] Deploy the first Windows Server 2022 virtual machine (`FNT-DC01`).
- [ ] Configure and verify the server's private IP and DNS.
- [ ] Verify server connectivity.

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

- [ ] Add evidence and notes for each completed stage.

## Screenshot and Documentation Structure

Screenshots and supporting notes will be added as each stage is completed:

- `screenshots/azure-infrastructure/`
- `screenshots/networking-dns/`
- `screenshots/active-directory/`
- `screenshots/client-domain-join/`
- `screenshots/account-security/`
- `screenshots/network-testing/`
- `documentation/`

The first server's Review + create settings are recorded in [the build log](documentation/build-log.md). The VM has **not** yet been deployed. The corresponding screenshot should be saved as `screenshots/azure-infrastructure/02-fnt-dc01-review-create.webp` after sensitive details are hidden.

Only screenshots that support the current rebuild will be added. Passwords, credentials, public IP addresses, subscription identifiers, and personal connection details must be hidden before uploading.

## Working Method

Each stage will be completed and verified against the original lab checklist before moving to the next one. Screenshots will be reviewed, given descriptive filenames, and uploaded to the matching folder. This README will reflect verified progress only.

## Security and Cost Notes

- Do not commit passwords, private keys, secrets, or sensitive connection information.
- Restrict remote administration access to trusted sources.
- Stop and deallocate Azure virtual machines when they are not in use.
- Check attached disks, public IPs, and other resources for ongoing charges after deallocation.
