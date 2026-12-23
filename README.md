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
5. Deploys an authorization policy (`@fixed` read-only tools on `localhost` with `action: local`) and a systemd unit with explicit CLI args plus `LINUX_MCP_POLICY_PATH` (required for Streamable HTTP tool authorization):
   `/usr/bin/linux-mcp-server --transport streamable_http --host 0.0.0.0 --port 8000 --path /mcp --host-mode LOCAL_ONLY`
6. Opens firewalld TCP/8000, daemon-reloads, restarts/enables the service.
7. Verifies the unit is active, `0.0.0.0:8000` is listening, MCP `initialize` succeeds, and `get_system_information` is authorized (dumps journalctl on failure).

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

- HTTP/Streamable HTTP without `LINUX_MCP_POLICY_PATH` denies all tool calls (initialize still works). This repo sets the env on the unit and ships `policy.yaml` granting `@fixed` (read-only) tools for `host: localhost` / `action: local`. It does not enable remote host management or disable authorization.
- OpenShift already has Service `ido/rhel-mcp` → VM port 8000 and Route `rhel-mcp-ido.apps...`.
