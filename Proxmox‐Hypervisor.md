# Hypervisor Configuration: Proxmox VE

I am utilizing **Proxmox Virtual Environment** as a Type-1 Hypervisor to manage both Linux Containers (LXC) for low-overhead services and Virtual Machines (VMs) for full OS isolation.

## 🗄️ Storage Layout
* **Local-LVM:** Reserved for OS boot and ISO storage.
* **ZFS Pool:** Main storage for VM disks and LXC root filesystems, providing high-performance read/write speeds.

## 🛠️ Management Workflow
* **Headless Administration:** All management is performed via the Proxmox Web UI or SSH via the `th3c0mp1l3r` hostname.
* **Templates:** Custom Ubuntu 22.04 cloud-init images are used for rapid deployment of new services.