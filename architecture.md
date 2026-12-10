# Architecture of the homelab (W.I.P.)

## Infrastructure

- Two VPS hosted by OVH, running Debian.
- A PC running Proxmox VE.

## Proxmox host

### Hardware

- CPU: Intel Core i7-10700K (8 cores, 16 threads)
- RAM: 32 GiB
- Motherboard: ASUS PRIME Z590M-PLUS
- Integrated GPU: Intel UHD Graphics 630
- Dedicated GPU: NVIDIA GeForce RTX 5070 (12 GB VRAM)

### Virtual machines

| VM ID | Name | vCPU | RAM | Purpose |
|---|---|---|---|---|
| 100 | docker-server | 2 | 2 GiB | Docker workloads |
| 101 | k3s-worker-0 | 2 | 2 GiB | Kubernetes worker |
| 102 | k3s-master-0 | 2 | 2 GiB | Kubernetes control plane |
| 103 | k3s-worker-1 | 2 | 2 GiB | Kubernetes worker |
| 104 | llm-server | 8 | 16 GiB | GPU-accelerated LLM inference |

The RTX 5070 is passed through to `llm-server`, while the Proxmox host uses the integrated GPU.

See [GPU passthrough](proxmox/gpu-passthrough.md).

## Local LLM infrastructure

- Ollama for local inference.
- Open WebUI as the user interface.
- NVIDIA Container Toolkit for GPU acceleration.
- Access through an SSH tunnel.

See [deployment](llm/deployment.md) and [benchmarks](llm/benchmarks.md).

## Infrastructure as Code

The infrastructure configuration is maintained in the `homelab-iac` repository:

- Packer for VM templates.
- OpenTofu for infrastructure provisioning.
- Ansible for system and application configuration.
- Docker Compose for containerized services.
- Kubernetes manifests for k3s workloads.

See [Set Up Homelab](set-up-homelab.md).
