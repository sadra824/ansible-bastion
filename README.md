# ansible-bastion

Ansible project that turns one Ubuntu 24.04 server into a hardened SSH bastion
and a ready-to-use workstation for Kubernetes and DevOps administrators.

- [Features](#features)
- [Repository structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [Installing Ansible](#installing-ansible)
- [Inventory](#inventory)
- [SSH users](#ssh-users)
- [Public keys](#public-keys)
- [SSH settings and changing the port](#ssh-settings-and-changing-the-port)
- [Firewall](#firewall)
- [Tool versions](#tool-versions)
- [Docker](#docker)
- [Kubeconfig files](#kubeconfig-files)
- [Running the playbook](#running-the-playbook)
- [Running individual roles](#running-individual-roles)
- [Check mode and validation](#check-mode-and-validation)
- [Troubleshooting](#troubleshooting)
- [Security considerations](#security-considerations)

## Features

| Area | What you get |
| --- | --- |
| SSH | Public keys only, no root login, authentication limits, modern ciphers, configurable port. A change is checked with `sshd -t`, tested with a new login, and rolled back if that login fails. |
| Users | Any number of users, several keys per user, sudo per user. Accounts are never deleted automatically, and system accounts are never touched. |
| Firewall | UFW denies incoming and allows outgoing traffic. SSH is reachable only from the addresses you list. |
| Docker | Docker Engine, CLI, Buildx and Compose from Docker's APT repository. |
| Kubernetes | kubectl, Helm, Helmfile, Cilium CLI, Argo CD CLI, k9s, stern, kubectx, kubens |
| Utilities | Git, jq, yq, SOPS, age, tmux, Bash completion |
| Kubeconfigs | Copies your files with mode `0600` and never overwrites existing ones unless asked. |

Release binaries come from their official sources and are installed only if
their SHA-256 checksum matches. No remote install scripts are executed.

## Repository structure

```text
.
├── ansible.cfg
├── requirements.yml               Ansible collections
├── requirements.txt               Python packages for the control node
├── inventory/production/
│   ├── hosts.yml                  address and login user of the bastion
│   └── group_vars/bastion.yml     central configuration
├── playbooks/site.yml
├── files/kubeconfigs/             put your kubeconfigs here (ignored by Git)
└── roles/
    ├── common                     platform check, base packages
    ├── users                      accounts, public keys, sudo
    ├── firewall                   UFW
    ├── ssh                        OpenSSH hardening with rollback
    ├── docker                     Docker Engine and Compose
    ├── kubernetes_tools           kubectl, Helm, k9s, ...
    ├── devops_tools               Git, jq, yq, SOPS, age
    ├── binary_tools               shared installer used by the two roles above
    ├── terminal                   tmux and Bash
    └── kubeconfig                 kubeconfig deployment
```

Each role documents and validates its variables in `meta/argument_specs.yml`.

## Prerequisites

**Bastion**

- Ubuntu 24.04 LTS on amd64 or arm64
- A login with an SSH key and sudo rights, such as `ubuntu` on cloud images
- Outgoing HTTPS to the Ubuntu archive, `download.docker.com`, `github.com`,
  `api.github.com`, `release-assets.githubusercontent.com`, `dl.k8s.io` (which
  redirects to a CDN) and `get.helm.sh`
- Console access from your provider as a safety net

**Control node** (your computer): Linux, macOS or WSL with Python 3.11 or newer.

## Quick start

```bash
git clone https://github.com/sadra824/ansible-bastion.git
cd ansible-bastion

python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml
```

Then edit two files:

1. `inventory/production/hosts.yml`: set `ansible_host` and `ansible_user`.
2. `inventory/production/group_vars/bastion.yml`: replace the example public
   keys in `bastion_users`, and set `bastion_ssh_allowed_ips` to include the
   address you connect from.

Connect once to confirm the host key, preview, then apply:

```bash
ssh ubuntu@203.0.113.10
ansible-playbook playbooks/site.yml --check --diff
ansible-playbook playbooks/site.yml
```

The playbook stops before changing SSH or the firewall if a key is still an
example, or if your own address is missing from `bastion_ssh_allowed_ips`.

## Installing Ansible

`requirements.txt` installs `ansible-core`, `ansible-lint` and `yamllint`; pip
picks the newest `ansible-core` your Python version supports.
`ansible-galaxy` installs the collections into `.ansible/collections`, inside
this repository. Run all commands from the repository root, because `ansible.cfg`
is read from there.

```bash
ansible --version
ansible-galaxy collection list
```

## Inventory

`inventory/production/hosts.yml` describes the server:

```yaml
all:
  children:
    bastion:
      hosts:
        bastion-01:
          ansible_host: 203.0.113.10
          ansible_user: ubuntu
          ansible_port: "{{ bastion_ssh_connection_port | default(bastion_ssh_port) }}"
```

Leave `ansible_port` as it is, so that it follows `bastion_ssh_port`. Everything
else is set in `inventory/production/group_vars/bastion.yml`.

```bash
ansible bastion -m ansible.builtin.ping
```

After the first run, switch `ansible_user` to one of your own sudo users and
remove `ubuntu` from `bastion_ssh_extra_allowed_users`.

If your provider only offers a root login, create your users first. Then set
`ansible_user` to one of the sudo users and run the full playbook:

```bash
ansible-playbook playbooks/site.yml --tags common,users -e ansible_user=root
```

## SSH users

```yaml
bastion_users:
  - username: admin
    groups: [sudo, docker]
    ssh_public_keys:
      - "ssh-ed25519 AAAA... admin-laptop"
      - "ssh-ed25519 AAAA... admin-desktop"
    sudo: true

  - username: devops
    ssh_public_keys:
      - "ssh-ed25519 AAAA... devops"
    sudo: false
```

- `groups` is the complete list of supplementary groups; others are removed.
  A group must exist or be listed in `bastion_groups`.
- `sudo: true` writes `/etc/sudoers.d/90-bastion-<user>`; `false` removes it.
- Removing a user from the list keeps the account and its files. With
  `bastion_ssh_restrict_users: true` the user can no longer log in over SSH.
  Existing sessions stay open.

```bash
# Apply user changes, including who may log in
ansible-playbook playbooks/site.yml --tags users,ssh

# Delete an account for good (manual on purpose)
ssh admin@203.0.113.10 'sudo deluser --remove-home olduser'
ssh admin@203.0.113.10 'sudo rm -f /etc/sudoers.d/90-bastion-olduser'
```

**Sudo passwords.** Accounts have no usable password, so sudo is passwordless by
default. To require one, create a hash, encrypt it, and add it to the user:

```bash
openssl passwd -6
# Paste the hash without a trailing newline, then press Ctrl-D twice
ansible-vault encrypt_string --ask-vault-pass --stdin-name password_hash
```

```yaml
    sudo: true
    sudo_nopasswd: false
    password_hash: !vault |
      $ANSIBLE_VAULT;1.1;AES256
      ...
```

Then run the playbook with `--ask-vault-pass`, plus `--ask-become-pass` if
Ansible logs in as that user. SSH still accepts keys only.

## Public keys

Create a key on the user's own computer and share only the `.pub` file:

```bash
ssh-keygen -t ed25519 -C "admin-laptop"
cat ~/.ssh/id_ed25519.pub
```

`ssh_public_keys` is authoritative: **keys that are not listed are removed** from
`~/.ssh/authorized_keys`. To rotate a key, add the new one, run `--tags users`,
test it, then remove the old one and run again. Private keys are rejected.

## SSH settings and changing the port

The settings are written to `/etc/ssh/sshd_config.d/00-bastion-hardening.conf`.
Conflicting lines in `sshd_config` and other drop-ins are commented out, with a
backup next to the file. TCP forwarding is limited to `local`, so `ProxyJump` and
`ssh -L` work and remote forwarding does not.

To change the port, set `bastion_ssh_port` and tell Ansible the **old** port for
that one run:

```yaml
bastion_ssh_port: 2222
```

```bash
ansible-playbook playbooks/site.yml --tags ssh -e bastion_ssh_connection_port=22
```

The new port is opened in UFW first, sshd moves, a new login is tested, and only
then is the old port closed. Later runs need no extra option. Do not use
`-e ansible_port=...`; it would prevent the test on the new port. If your provider
has its own firewall or security group, open the new port there first.

## Firewall

```yaml
bastion_ssh_allowed_ips:
  - "192.168.1.0/24"
  - "10.10.0.15/32"
  - "2001:db8:10::/48"
```

```bash
ansible-playbook playbooks/site.yml --tags firewall
ssh admin@203.0.113.10 'sudo ufw status verbose'
```

- List addresses **as the bastion sees them**. Behind NAT that is your public
  address, which `echo $SSH_CLIENT` on the bastion shows.
- Rules for addresses you remove from the list are deleted.
- Existing rules that open SSH to everyone, such as `ufw allow OpenSSH`, are
  removed. Your other rules are left alone.
- If a new SSH connection fails after UFW is switched on, it is switched off again.

## Tool versions

Every tool has a `bastion_<tool>_version` variable:

```yaml
bastion_kubectl_version: "1.38.0"
bastion_helm_version: latest
```

- `latest` installs the newest stable release once. Later runs keep it, so
  nothing is upgraded by surprise.
- A fixed version installs exactly that release, also as a downgrade. Use fixed
  versions when builds must be reproducible.

```bash
# Upgrade every tool set to "latest"
ansible-playbook playbooks/site.yml --tags kubernetes_tools,devops_tools \
  -e bastion_upgrade_tools=true
```

Keep kubectl within one minor version of your clusters, and the Argo CD CLI close
to your server version. `latest` Helm is version 4; pin a 3.x release if your
charts or plugins still need it.

Tools live in `/opt/bastion-tools/<tool>/<version>/` and are linked into
`/usr/local/bin`. Old versions are kept; delete their directories when you no
longer need them.

You can also pin checksums, which then replace the published ones:

```yaml
bastion_tool_checksums:
  kubectl: "<64 hex characters>"
```

Git, tmux and Bash come from the Ubuntu archive and are updated with it.

## Docker

```yaml
bastion_docker_version: latest
bastion_docker_compose_version: latest
```

```bash
ansible-playbook playbooks/site.yml --tags docker
ssh admin@203.0.113.10 'docker version && docker compose version'
```

> **The `docker` group is equivalent to root.** A member can mount the host's
> file system in a container and change anything, even with `sudo: false`. Only
> users with `docker` in their `groups` are added. The two example users have it;
> remove it from anyone who should not have root access.

**Published ports bypass UFW.** Docker writes its own firewall rules, so
`docker run -p 8080:80` would normally be open to the internet. This project binds
published ports to `127.0.0.1` by default. An explicit `-p 0.0.0.0:8080:80`
still exposes the port; filter such traffic in the `DOCKER-USER` chain.

`bastion_docker_daemon_options` is the full content of `/etc/docker/daemon.json`
and replaces an existing file, keeping a backup. Conflicting packages such as
`docker.io` are removed; data in `/var/lib/docker` is kept.

## Kubeconfig files

```bash
cp ~/.kube/production.yaml files/kubeconfigs/production.yaml
chmod 600 files/kubeconfigs/production.yaml
```

```yaml
bastion_kubeconfigs:
  - src: "./files/kubeconfigs/production.yaml"
    dest: "/home/admin/.kube/config"
    owner: "admin"
    group: "admin"
    mode: "0600"

  - src: "./files/kubeconfigs/staging.yaml"
    dest: "/home/admin/.kube/clusters/staging"
    owner: "admin"
```

```bash
ansible-playbook playbooks/site.yml --tags kubeconfig
```

Relative `src` paths start at the repository root. Files encrypted with
`ansible-vault encrypt` are decrypted while copying. The clusters do not need to be
reachable.

An existing file with different contents is reported and left alone. To replace it,
set `overwrite: true` on the entry, or for one run:

```bash
ansible-playbook playbooks/site.yml --tags kubeconfig -e bastion_kubeconfig_overwrite=true
```

The previous version is kept as a backup in the same directory, and it still
contains credentials.

To use several files at once:

```bash
export KUBECONFIG=~/.kube/config:~/.kube/clusters/staging
kubectx
```

## Running the playbook

```bash
ansible-playbook playbooks/site.yml
```

A second run should report `changed=0`. To skip a feature permanently, set its
toggle to `false`, for example `bastion_docker_enabled: false`. This does not
uninstall anything.

## Running individual roles

```bash
ansible-playbook playbooks/site.yml --tags ssh
ansible-playbook playbooks/site.yml --tags docker
ansible-playbook playbooks/site.yml --tags kubernetes_tools,devops_tools
ansible-playbook playbooks/site.yml --skip-tags docker
```

Tags: `common`, `users`, `firewall`, `ssh`, `docker`, `kubernetes_tools`,
`devops_tools`, `terminal`, `kubeconfig`. The platform check always runs.

`--tags ssh` also updates the SSH rules in UFW, so both stay on the same port.
It does not install or enable UFW.

## Check mode and validation

```bash
ansible-playbook playbooks/site.yml --syntax-check
ansible-playbook playbooks/site.yml --check --diff
yamllint .
ansible-lint
```

Check mode changes nothing on the server, but on a new server some steps cannot be
previewed. Examples are packages from a repository that is not configured yet, and
files of users that do not exist yet. These steps are skipped.

## Troubleshooting

**"Permission denied (publickey)"**
Check that your key is in `ssh_public_keys` and that the user is in
`bastion_users` or `bastion_ssh_extra_allowed_users`. The server log has the reason:
`sudo journalctl -u ssh -n 50`.

**The connection times out**
Your address is probably not in `bastion_ssh_allowed_ips`, or it has changed. A
provider firewall can also be the cause.

**Locked out**
Use your provider's console. These commands switch the firewall off and replace the
hardening with a minimal key-only configuration:

```bash
sudo ufw disable
printf '%s\n' 'UsePAM yes' 'PasswordAuthentication no' 'KbdInteractiveAuthentication no' |
  sudo tee /etc/ssh/sshd_config.d/00-bastion-hardening.conf
sudo sshd -t && sudo systemctl daemon-reload
sudo systemctl stop ssh.service && sudo systemctl restart ssh.socket
```

SSH then listens on port 22 and is open to every address, for any user with a valid
key. Fix the variables and run the playbook again soon. If `bastion_ssh_port` is not
22, add `-e bastion_ssh_connection_port=22` to that run. The original lines of other
files are in the `*~` backups in `/etc/ssh`.

**"The new SSH configuration failed ... has been restored"**
The rollback worked. The message contains the reason. After a port change, look
at a provider firewall first.

**sshd ignores a port change made by hand**
Ubuntu 24.04 starts SSH through `ssh.socket`. Use `bastion_ssh_port` instead of
editing files, and inspect the result with:

```bash
sudo sshd -T | grep -i '^port'
systemctl status ssh.socket ssh.service
```

**"No SHA-256 checksum ... found"**
The release has no published checksum. Choose another version, or verify the file
yourself and add it to `bastion_tool_checksums`.

**Downloads fail or are blocked**
Point `bastion_github_url`, `bastion_github_api_url`,
`bastion_kubernetes_release_url` and `bastion_helm_release_url` to an internal
mirror with the same paths.

**`docker` says permission denied**
Group changes apply to new logins only. Log out and back in.

More detail: add `-vv` to any `ansible-playbook` command.

## Security considerations

- **Never commit secrets.** `.gitignore` covers kubeconfigs, private keys and
  common secret files, but it cannot recognise every file name. Encrypt sensitive
  variables with Ansible Vault.
- **Kubeconfigs are credentials.** Anyone with root on the bastion can read all
  of them, and that includes every member of the `docker` group. Prefer
  short-lived or OIDC credentials and one kubeconfig per person.
- **Passwordless sudo** means a stolen SSH key gives root. Use a vaulted
  `password_hash` with `sudo_nopasswd: false` where that risk is too high, and
  protect keys with a passphrase or hardware token.
- **Checksums come from the same place as the files.** They detect damaged or
  swapped downloads, not a compromised project. Pin `bastion_tool_checksums` for
  protection against that.
- **Docker's signing key** is stored in `roles/docker/files/docker.asc`. Compare
  its fingerprint with Docker's documentation:
  `9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88`.
- **Updates.** This project does not manage system updates. Ubuntu Server normally
  installs security updates automatically, but not Docker or the release binaries;
  update those regularly.
- **Backups of configuration files** (`*~`) stay on the server. Remove old ones
  when you no longer need them.
- **SSH logs** use level `VERBOSE`, which records the key used for each login.
  Forward them to another system if you need a tamper-resistant audit trail.
