# ansible-playbooks

[![CI](https://github.com/GiulioSavini/ansible-playbooks/actions/workflows/ci.yml/badge.svg)](https://github.com/GiulioSavini/ansible-playbooks/actions/workflows/ci.yml)

Small, reusable Ansible roles and playbooks for Linux fleets. No site-specific values:
everything is a variable with a safe default, and nothing runs unless you name a `target`.

| What | Where | Does |
|---|---|---|
| Role `zabbix_agent2` | `roles/zabbix_agent2` | Installs Zabbix Agent 2 from the official repo (EL 8/9, Debian, Ubuntu, SLES 15), writes the config, optional PSK, opens firewalld |
| Role `service_account` | `roles/service_account` | Creates or removes an automation account with SSH keys and validated passwordless sudo |
| Role `ssh_hardening` | `roles/ssh_hardening` | Hardens sshd with a validated drop-in (no password login, no X11, limited auth tries); refuses to lock you out when no key exists |
| Playbook `rotate_root_password` | `playbooks/` | Rotates root with a per-host salted SHA-512 hash, backs up `/etc/shadow`, skips locked root |
| Playbook `komodo_periphery_update` | `playbooks/` | Updates the Komodo Periphery container, rebuilds a lost compose file, supports rollback |

## Quick start

```bash
ansible-galaxy collection install -r requirements.yml
cp inventory/hosts.example.yml inventory/hosts.yml   # edit

# Zabbix Agent 2, dry run first
ansible-playbook -i inventory/hosts.yml playbooks/zabbix_agent2.yml --check \
  -e target=linux -e '{"zabbix_agent2_server": ["192.0.2.10"]}'

# Automation account
ansible-playbook -i inventory/hosts.yml playbooks/service_account.yml \
  -e target=linux -e '{"service_account_authorized_keys": ["ssh-ed25519 AAAA... ansible"]}' \
  --ask-become-pass

# Root rotation (secret comes from your store, never from this repo)
ansible-playbook -i inventory/hosts.yml playbooks/rotate_root_password.yml \
  -e target=linux -e rotate_root_password="$(pass show infra/root)"

# Komodo Periphery update, 5 hosts at a time
ansible-playbook -i inventory/hosts.yml playbooks/komodo_periphery_update.yml -e target=docker
```

Variables are documented in `roles/*/defaults/main.yml` and at the top of each playbook.

## Notes

- `rotate_root_password` needs the `passlib` Python package on the controller.
- Run it with `--check` first. Roll back one host with `cp -p /etc/shadow.pre-rotate /etc/shadow`.
- `service_account` refuses to remove the account Ansible is connected with.

## Testing

CI runs `yamllint`, `ansible-lint` (production profile) and a syntax check on every playbook.
It then applies `service_account`, `zabbix_agent2` and `ssh_hardening` to the runner itself (Ubuntu), applies
them a second time and fails if anything changes, verifies the result, and removes the account.
The EL and SLES paths are not exercised in CI.

## License

MIT
