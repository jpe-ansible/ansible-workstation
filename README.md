# ansible-workstation

Ansible configuration for homelab workstations. This repository holds the playbooks and a thin inventory. The roles come from collections.

## What it deploys

| What | Role | Tag |
| --- | --- | --- |
| The connection profile the workstations read from OpenBao | `jacobpevans.platform.workstation_connections` | `workstation_connections` |

## Layout

- `playbooks/site.yml`: every play of the group. One play: `--tags <tag>`.
- `playbooks/workstation-recovery.yml`: started only on demand, never by `site.yml`.
- `inventory/`: the loader of the published inventory. It comes from `homelab-contracts`.
- `requirements.yml`: the collections and their versions.

## Installation

Install the pinned collections in the Nix development shell:

```sh
nix develop --command ansible-galaxy collection install -r requirements.yml -p .ansible/collections
```

## Usage

Semaphore runs this repository with the template `workstation-connections`. For a dry run, start it with `--check --diff`.

The template `workstation-recovery` runs `playbooks/workstation-recovery.yml`.
It recovers the always-on workstation when it starts no new programs and changes nothing on a healthy one.

A run reads these environment variables: `BAO_ADDR`, `BAO_CACERT`, `BAO_TOKEN`, `TOFU_INVENTORY_PATH` and `TOFU_INVENTORY_S3_URI`.
The token needs read and create or update on the profile's document; the role stops when it lacks them.

## Change it

Open a pull request against `main`. A change to a role belongs in its collection, a change to a value belongs here.

## Validate

```sh
nix develop --command env TOFU_INVENTORY_PATH="$PWD/tests/fixtures/inventory.json" ansible-playbook tests/verify_inventory.yml
nix develop --command ansible-lint
nix develop --command pre-commit run --all-files
```
