# wmp-ansible-v3

Ansible roles for the Wealth Management Platform (WMP). One entry playbook applies **one role per run**, chosen with the **`COMPONENT`** extra variable.

## Layout

- **`main.yml`** — playbook with `roles: ["{{ COMPONENT }}"]`, `hosts: all`, `become: yes`.
- **`roles/<name>/`** — one role per component (tasks, templates, files).

Available **`COMPONENT`** values (must match a directory under `roles/` that includes `tasks/main.yml`):

| `COMPONENT`       | Role folder          |
| ----------------- | -------------------- |
| `postgresql`      | `roles/postgresql`   |
| `auth-service`    | `roles/auth-service` |
| `portfolio-service` | `roles/portfolio-service` |
| `frontend`        | `roles/frontend`     |
| `analytics-service` | `roles/analytics-service` |

The **`common`** role holds shared task fragments (`pre-reqs.yml`, `systemd.yml`); it is meant to be included from other roles, not selected as **`COMPONENT`** unless you extend **`main.yml`**.

Target hosts follow the same naming pattern as v1: **`${COMPONENT}-dev.devmonkey.online`** (comma inventory, single host).

## Prerequisites

- [GNU Make](https://www.gnu.org/software/make/) (`make`)
- [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html) — **`ansible-playbook`** on your `PATH`
- [Git](https://git-scm.com/) — the Makefile runs **`git pull`** before each run
- SSH key **`wmp-ansible-v3.pem`** in the **same directory as the Makefile** when you run **`make`** (path is passed as `ansible_ssh_private_key_file=wmp-ansible-v3.pem`)
- Network reachability from your control machine to **`*-dev.devmonkey.online`**

## Makefile behavior

The **`default`** target runs, in order:

1. **`git pull`** — updates the current branch from **`origin`**.
2. **`ansible-playbook`** against **`main.yml`**, with:
   - inventory: **`${COMPONENT}-dev.devmonkey.online,`**
   - **`ansible_user=ec2-user`**
   - **`ansible_ssh_private_key_file=wmp-ansible-v3.pem`**
   - extra var: **`COMPONENT=${COMPONENT}`**

You **must** set environment variable **`COMPONENT`** to one of the role names above.

### Equivalent command (without Make)

Run from this directory so the PEM path resolves:

```bash
ansible-playbook \
  -i "${COMPONENT}-dev.devmonkey.online," \
  -e ansible_user=ec2-user \
  -e ansible_ssh_private_key_file=wmp-ansible-v3.pem \
  main.yml \
  -e "COMPONENT=${COMPONENT}"
```

## How to run

```bash
cd Ansible/wmp-ansible-v3
```

### Linux / macOS (bash)

```bash
export COMPONENT=frontend
make
```

Other examples:

```bash
export COMPONENT=postgresql && make
export COMPONENT=auth-service && make
export COMPONENT=portfolio-service && make
export COMPONENT=analytics-service && make
```

### Windows (PowerShell)

```powershell
cd Ansible\wmp-ansible-v3
$env:COMPONENT = "frontend"
make
```

### Windows (Command Prompt)

```cmd
cd Ansible\wmp-ansible-v3
set COMPONENT=frontend
make
```

### One line (bash)

```bash
cd Ansible/wmp-ansible-v3 && COMPONENT=frontend make
```

If **`COMPONENT`** is unset, Ansible still runs **`main.yml`** but the role name **`{{ COMPONENT }}`** is empty or wrong and the play will fail — always set **`COMPONENT`** first.

## Point `origin` at your fork (SSH)

If **`origin` already exists**, use **`git remote set-url`** instead of **`git remote add`**:

```bash
git remote -v
git remote set-url origin git@github.com:YOUR_USER/wmp-ansible-v3.git
git remote -v
```

To keep the existing **`origin`** and add another remote:

```bash
git remote add upstream git@github.com:YOUR_USER/wmp-ansible-v3.git
```

## Remote control host (`ec2-user`): `git pull` on every login

The Makefile already runs **`git pull`** before **`ansible-playbook`** whenever you **`make`** from this repo.

To also **`git pull --ff-only`** when you open an **interactive** SSH session (optional), append something like this to **`~/.bashrc`** (adjust the clone path if needed):

```bash
if [[ $- == *i* ]] && [[ -d "$HOME/wmp-ansible-v3/.git" ]]; then
  (cd "$HOME/wmp-ansible-v3" && git pull --ff-only >/dev/null 2>&1) || true
fi
```

You can mirror the **`setup-remote-home-pull.sh`** pattern from **`wmp-ansible-v1`** but point **`REPO`** at **`~/wmp-ansible-v3`**.

## Notes

- **Inventory**: single-host comma form **`hostname,`** so **`hosts: all`** maps to that one EC2 instance.
- **Secrets**: keep **`wmp-ansible-v3.pem`** out of Git; prefer **`chmod 400`** on the key file. For production, consider Ansible Vault or **`ssh-agent`** instead of embedding key paths.
- **Differences from v1**: v1 uses one playbook file per component (**`postgresql.yml`**, …); v3 uses **`main.yml`** plus **`COMPONENT`** to pick **`roles/<COMPONENT>`**.
