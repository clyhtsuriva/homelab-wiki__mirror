# GPU passthrough on Proxmox

## Hardware

- CPU: Intel Core i7-10700K
- Motherboard: ASUS PRIME Z590M-PLUS
- Host GPU: Intel UHD Graphics 630
- Passthrough GPU: NVIDIA GeForce RTX 5070 (12 GB)

## BIOS configuration

- Enable Intel VT-d.
- Set CPU Graphics as the primary display.
- Enable iGPU Multi-Monitor.

The integrated GPU is used by the Proxmox host, leaving the dedicated GPU available for passthrough.

## Check IOMMU

```bash
dmesg | grep -Ei 'DMAR|IOMMU|remapping'
find /sys/kernel/iommu_groups/ -type l | sort -V
lspci -nnk
```

IOMMU and interrupt remapping were already enabled on this host. No GRUB modification was required.

## Configure VFIO

Identify the NVIDIA PCI devices:

```bash
lspci -nn -d 10de:
```

GPU PCI IDs:

- Graphics: `10de:2f04`
- Audio: `10de:2f80`

Create `/etc/modprobe.d/llm-vfio.conf`:

```conf
options vfio-pci ids=10de:2f04,10de:2f80
```

Create `/etc/modprobe.d/llm-gpu-blacklist.conf`:

```conf
blacklist nouveau
```

Ensure the following modules are listed in `/etc/initramfs-tools/modules`:

```text
vfio
vfio_pci
vfio_iommu_type1
```

Back up the existing configuration before modifying it.

Regenerate the initramfs and reboot:

```bash
sudo update-initramfs -u -k all
sudo reboot
```

## Validate VFIO

```bash
lspci -nnk -d 10de:
lspci -nnk -s 00:02.0
```

Both NVIDIA PCI functions should use `vfio-pci`.

The Intel integrated GPU should continue using `i915`.

## PCI resource mapping

In the Proxmox web interface, navigate to:

Datacenter > Resource Mappings > PCI Devices

Create a mapping named `rtx5070`, selecting the NVIDIA GPU with all functions.

Grant the OpenTofu provisioning account access to the mapping:

```bash
sudo pveum acl modify /mapping/pci/rtx5070 \
    --users opentofu-prov@pam \
    --roles PVEMappingUser
```

Using a PCI resource mapping avoids the root-only restriction encountered when assigning raw PCI addresses through the API.

## OpenTofu configuration

```hcl
machine = "q35"
bios    = "seabios"

cpu {
  cores   = 8
  sockets = 1
  type    = "host"
}

memory {
  dedicated = 16384
  floating  = 0
}

hostpci {
  device  = "hostpci0"
  mapping = "rtx5070"
  pcie    = true
  xvga    = false
}
```

## Guest validation

Inside the Ubuntu VM, after installing the NVIDIA driver:

```bash
lspci -nnk -d 10de:
nvidia-smi
lsmod | grep nvidia
```

After installing NVIDIA Container Toolkit:

```bash
sudo docker run --rm --gpus all ubuntu:24.04 nvidia-smi
```

## References

- https://pve.proxmox.com/wiki/PCI_Passthrough
- https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html

## Notes

- Tested with Proxmox VE 9.3.1.
- SeaBIOS works with the existing Ubuntu Packer template.
- Secure Boot was disabled on the Proxmox host.
- The GPU is dedicated to the VM while assigned through VFIO.
- PCI addresses and device IDs are hardware-specific.
