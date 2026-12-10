# Set Up Homelab

All commands are run from the root of the `homelab-iac` repository unless otherwise specified.

## Prerequisites

- A running Proxmox VE host.
- VM templates built with Packer.
- OpenTofu configured to access the Proxmox API.
- Ansible inventory and credentials configured.

For GPU-accelerated workloads, follow the [GPU passthrough configuration](proxmox/gpu-passthrough.md) before provisioning the LLM server.

## Create the VMs with OpenTofu

```sh
pushd opentofu/
./init-validate-plan.sh
tofu apply "plan.out"
popd
```

## Configure them with Ansible

Install the required Ansible collections:

```sh
ansible-galaxy install -r ansible/requirements.yml
```

Run the bootstrap playbook:

```sh
export ANSIBLE_CONFIG="./ansible/ansible.cfg"
ansible-playbook ./ansible/playbooks/bootstrap.yml
```

## Configure the LLM server

```sh
pushd ansible/
ansible-playbook playbooks/llm.yml --limit tag_llm
popd
```

The playbook installs the NVIDIA driver, NVIDIA Container Toolkit, Docker, Ollama, Open WebUI and the configured LLM models.

See [Local LLM deployment](llm/deployment.md).

## Validate

Check for infrastructure drift:

```sh
pushd opentofu/
tofu validate
tofu plan
popd
```

Check Ansible connectivity:

```sh
ansible-inventory --graph
ansible all -m ping
```

See also [Testing Ansible playbooks](ansible/testing-playbooks.md).

## Destroy

Review the destruction plan before proceeding.

```sh
pushd opentofu/
tofu plan -destroy
tofu destroy
popd
```

Back up persistent application data before destroying virtual machines.
