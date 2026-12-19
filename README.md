# First National Bank Azure Active Directory Home Lab

## Project Overview

This project builds a small Azure-based Active Directory environment for a fictional financial institution, First National Bank (FNTBANK). The goal is to practice Azure infrastructure, Windows Server administration, Active Directory Domain Services (AD DS), DNS, domain-joined client management, account administration, and network troubleshooting.

All employee names and accounts used in this environment are fictional test data.

## Current Environment

| Component | Configuration |
|---|---|
| Azure resource group | `FNTBANK-RG` |
| Azure region | Central US |
| Domain controller VM | `FNT-DC01` |
| Operating system | Windows Server 2022 |
| Active Directory domain | `fntbank.local` |
| Virtual network | `vnet-centralus-1` |
| Subnet | `snet-centralus-1` |
| Subnet address range | `172.16.0.0/24` |
| Domain controller private IP | `172.16.0.4` (static) |
| Domain controller NIC DNS | Custom DNS set to `172.16.0.4` |

> **Security note:** Public IP addresses, credentials, passwords, connection details, and other secrets are intentionally excluded from this public repository.

## Progress

### Completed

- [x] Created the Azure resource group `FNTBANK-RG`.
- [x] Deployed the Windows Server 2022 virtual machine `FNT-DC01` in Central US.
- [x] Created the Azure virtual network and subnet.
- [x] Assigned the domain controller a static private IP address (`172.16.0.4`).
- [x] Installed Active Directory Domain Services and promoted the server to a domain controller.
- [x] Created the Active Directory domain `fntbank.local`.
- [x] Configured the domain controller network interface to use custom DNS pointing to its own private IP address (`172.16.0.4`).
- [x] Verified that the custom DNS setting (`172.16.0.4`) was saved on the Azure network interface.

### In Progress / Next Steps

- [ ] Deploy a Windows client virtual machine in the same virtual network.
- [ ] Configure the client to use the domain controller for DNS.
- [ ] Test network connectivity and DNS name resolution between the client and domain controller.
- [ ] Join the client to `fntbank.local`.
- [ ] Review or configure the Azure network security group (NSG) rules required for the lab.
- [ ] Create department organizational units and fictional employee accounts.
- [ ] Create department security groups and configure access to shared folders.
- [ ] Test account lockout, unlock, password reset, and account enable/disable procedures.
- [ ] Capture and document network traffic and troubleshooting exercises.
- [ ] Add screenshots and detailed documentation as each stage is completed.

## Planned Bank Scenario

The lab will use three fictional departments:

- **IT:** John Smith (`jsmith`)
- **Finance:** Michael Johnson (`mjohnson`)
- **Management:** Sarah Williams (`swilliams`)

Department-based security groups and access permissions will be tested so that each employee can access only the resources authorized for their department.

## Documentation

Screenshots, configuration notes, test results, and step-by-step documentation will be added to this repository as the lab progresses.

## Cost and Security Practices

- Stop and deallocate Azure virtual machines when they are not being used.
- Remember that managed disks and some other attached resources can continue to incur charges after a VM is deallocated.
- Avoid exposing Remote Desktop (RDP) to the entire Internet. Restrict access to a trusted source or use an appropriate secure access option.
- Do not commit passwords, private keys, secrets, or public IP connection details.
