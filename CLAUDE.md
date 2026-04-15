# Remote Admin Plugin for Claude Code

SSH bridge for managing remote hosts from Claude Code. Exposes paramiko SSH sessions over HTTP + WebSocket on port 8430, with skills for day-to-day remote access and full Hive Mind installation on new machines.

## Service

`services/remote_admin.py` — FastAPI + uvicorn on port 8430.

Auth: `Authorization: Bearer <REMOTE_ADMIN_TOKEN>` for HTTP, `?token=<token>` for WebSocket.

### Docker Compose block

Add to your `docker-compose.yml`:

```yaml
remote-admin:
  build: .
  container_name: hive-mind-remote-admin
  command: ["python3", "services/remote_admin.py"]
  ports:
    - "8430:8430"
  environment:
    - REMOTE_ADMIN_TOKEN=${REMOTE_ADMIN_TOKEN}
  networks:
    - hivemind
```

Set `REMOTE_ADMIN_TOKEN` in `.env`. Store it in the keyring too:
```bash
python3 tools/stateless/secrets/secrets.py set remote_admin_token <token>
```

## Skills

| Skill | Purpose |
|---|---|
| `/remote-admin` | Connect, exec, list, close SSH sessions; interactive WebSocket shell |
| `/setup-remote` | Full onboarding — SSH key enrollment, prerequisites, Docker install, Hive Mind deploy |

## Credential model

SSH keys are stored per-user in the keyring, keyed by `TELEGRAM_USER_ID`:
- `remote_admin_ssh_key_<TID>` — ed25519 private key (PEM)
- `remote_admin_bootstrap_<TID>` — one-time password, deleted after key enrollment
- `remote_admin_sudo_<host_underscored>` — sudo password per host (optional)

The bridge is reachable at `http://hive-mind-remote-admin:8430` from inside the Ada container. Use `localhost:8430` from the host.

## Install order for a new machine

See `docs/remote-install.md`. Short version:
1. OS up, SSH accessible
2. Enroll SSH key via `/setup-remote`
3. Install Claude Code interactively via WebSocket shell
4. Install plugin on remote
5. Run `/setup` or `/setup-remote`
