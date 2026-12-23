# Bootstrap RHEL MCP

Ansible content to register a RHEL host with RHSM and run **linux-mcp-server** over HTTP on port **8000**, matching an OpenShift Service/Route that selects the VM (for example `ido/rhel-mcp`).

## Contents

| Path | Purpose |
|---|---|
| `bootstrap-rhel-mcp.yml` | Main playbook |
| `templates/linux-mcp-server.service.j2` | systemd unit |
| `templates/linux-mcp-server.env.j2` | Environment / MCP config |
| `collections/requirements.yml` | Galaxy collections |

## What the playbook does

1. Asserts `rhsm_username` / `rhsm_password` are present (from AAP credential injectors).
2. Registers the host with Red Hat Subscription Management (`auto_attach`).
3. Enables BaseOS, AppStream, and Extensions repos.
4. Installs `linux-mcp-server` via `dnf`, with a `pip` fallback for RHEL 9 when the RPM is unavailable.
5. Deploys a lab-friendly authorization policy and systemd service.
6. Opens firewalld TCP/8000 and starts the service.
7. Waits until `127.0.0.1:8000` is listening.

## AAP setup (after you push this repo)

1. **Projects** → add a Git project pointing at this repository; sync it.
2. Confirm playbook list includes `bootstrap-rhel-mcp.yml`.
3. **Credentials**
   - Machine credential for SSH to the VM (`cloud-user` / key or password).
   - Credential of type **Red Hat Subscription** (injects `rhsm_username` / `rhsm_password`).
4. **Job template**: name `Bootstrap RHEL MCP`
   - Project: this Git project  
   - Playbook: `bootstrap-rhel-mcp.yml`  
   - Inventory: Demo Inventory  
   - Limit: `agentic-rhel-demo`  
   - Credentials: Machine + Red Hat Subscription  
5. Launch when ready.

## Local smoke test (optional)

```bash
ansible-galaxy collection install -r collections/requirements.yml
ansible-playbook bootstrap-rhel-mcp.yml -i inventory.ini \
  -e rhsm_username=YOUR_USER -e rhsm_password=YOUR_PASS
```

Do **not** commit real RHSM passwords.

## Notes

- HTTP transport without a policy denies all access; this repo ships a demo `policy.yaml` that allows local tool use for all users. Tighten before production.
- OpenShift already has Service `ido/rhel-mcp` → VM port 8000 and Route `rhel-mcp-ido.apps...`.
