# Azure Lab Build Log

## Rebuild checkpoint: first server deployment

**Date:** December 19, 2026  
**Stage:** Preparing the first Windows Server virtual machine  
**Status:** Configuration reviewed; deployment not yet submitted.

### VM configuration shown on the Azure Review + create page

| Setting | Value |
|---|---|
| Subscription | Azure subscription 1 |
| Resource group | `FNTBANK-RG` |
| Virtual machine name | `FNT-DC01` |
| Region | Central US |
| Availability option | Availability zone |
| Availability zone | 1 |
| Image | Windows Server 2022 Datacenter |
| VM size | Standard D2als_v6 |
| Estimated compute rate shown | $0.1830/hour |

### Network selection shown during VM setup

- Virtual network: `FNTBANK-VNET`
- Subnet: `default` (`10.0.0.0/24`)
- Public IP selection: a new public IP named `FNT-DC01-ip`
- NIC network security group: None selected in the visible portion of the form
- Public inbound ports: None

### Important status note

The screenshot shows the **Review + create** page only. The **Create** button had not yet been clicked, so this VM must not be described as deployed, running, or configured as a domain controller.

This is the first server in the fresh rebuild. After deployment, the next checklist steps are to verify the VM deployment, connect to the server, configure the required network settings, and then install AD DS and promote the server.

### Evidence filename

The review-page screenshot is being tracked as:

`screenshots/azure-infrastructure/02-fnt-dc01-review-create.webp`

Before publishing the image, verify that no account email, subscription identifier, public IP, or other sensitive details are visible.