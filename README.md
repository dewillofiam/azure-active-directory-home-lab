# First National Bank Azure Active Directory Home Lab

## Project Status

<badge>Fresh rebuild starting</badge>

This repository documents a new Azure Active Directory home lab for a fictional financial institution, First National Bank (FNTBANK).

The previous Azure environment was deleted. This rebuild starts with no Azure lab resources currently documented as deployed. Only steps completed during this rebuild will be recorded here.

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

No Azure build steps have been completed or verified in this fresh rebuild yet.

- [ ] Create Azure resource group.
- [ ] Create virtual network and subnet.
- [ ] Deploy Windows Server 2022 virtual machine.
- [ ] Configure and verify the server's private IP and DNS.
- [ ] Install AD DS and promote the server to a domain controller.
- [ ] Create the domain, organizational units, users, and security groups.
- [ ] Deploy a Windows client in the lab network.
- [ ] Configure client DNS, test connectivity, and join the domain.
- [ ] Complete account lockout, unlock, password reset, and enable/disable exercises.
- [ ] Complete network traffic inspection and Azure network security group exercises.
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

Only screenshots that support the current rebuild will be added. Sensitive information such as passwords, credentials, public IP addresses, and personal connection details must be hidden before uploading.

## Working Method

Each stage will be completed and verified before moving to the next one. Screenshots will be reviewed, given descriptive filenames, and uploaded to the matching folder. This README will be updated to reflect verified progress only.

## Security and Cost Notes

- Do not commit passwords, private keys, secrets, or sensitive connection information.
- Restrict remote administration access to trusted sources.
- Stop and deallocate Azure virtual machines when they are not in use.
- Check attached disks, public IPs, and other resources for ongoing charges after deallocation.
