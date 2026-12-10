# Local LLM deployment

## Architecture

```text
Workstation
    |
 SSH tunnel
    |
Open WebUI
    |
  Ollama
    |
NVIDIA Container Toolkit
    |
 RTX 5070
```

## Virtual machine

| Property | Value |
|---|---|
| Name | llm-server |
| VM ID | 104 |
| OS | Ubuntu 24.04 LTS |
| CPU | 8 vCPU |
| RAM | 16 GiB |
| Disk | 80 GB |
| GPU | NVIDIA RTX 5070 |
| VRAM | 12 GB |
| IPv4 | 192.168.1.151 |
| Automatic startup | Enabled |

## Infrastructure as Code

The configuration is maintained in the `homelab-iac` repository.

```text
opentofu/llm.tf
ansible/playbooks/llm.yml
ansible/roles/nvidia/
ansible/roles/llm/
docker/compose/llm/
```

Host-side GPU configuration is documented in [GPU passthrough](../proxmox/gpu-passthrough.md).

## Provisioning

```bash
cd homelab-iac/opentofu
tofu plan
tofu apply
```

## Configuration

```bash
cd ../ansible
ansible-galaxy install -r requirements.yml
ansible-playbook playbooks/llm.yml --limit tag_llm
```

The playbook installs and configures:

- Docker Engine and Compose.
- NVIDIA open kernel driver.
- NVIDIA Container Toolkit.
- Ollama.
- Open WebUI.
- Base models and extended-context variants.

Docker images are pinned by digest.

## Access

Open WebUI listens on the VM's loopback interface.

From the workstation:

```bash
ssh -N \
    -o ExitOnForwardFailure=yes \
    -L 3000:127.0.0.1:3000 \
    mas@192.168.1.151
```

Open http://localhost:3000.

Ollama is accessible to Open WebUI through the internal Docker network and has no published host port.

## Operations

```bash
cd /opt/stacks/llm

sudo docker compose ps
sudo docker compose logs --tail=100
sudo docker exec ollama ollama list
sudo docker exec ollama ollama ps
nvidia-smi
```

## Models

| Model | Context |
|---|---:|
| qwen3:8b-32k | 32768 |
| qwen3:14b-16k | 16384 |
| qwen2.5-coder:14b-16k | 16384 |

Model variants reuse existing model weight blobs.

## Inference configuration

- Flash Attention enabled.
- Q8_0 KV cache quantization.
- One parallel request.
- One loaded model at a time.
- Ten-minute model keep-alive.
- Ollama cloud features disabled.

## Persistent data

Docker volumes:

- `llm_ollama`: model weights and manifests.
- `llm_open-webui`: accounts, conversations and application data.

Do not remove these volumes during routine container updates.

## Pending improvements

- Private DNS and WireGuard access.
- Authentik integration.
- Security hardening.
- Backup and restoration procedures.
- Evaluation of additional models.
