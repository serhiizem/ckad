# CKAD Prep — Command Bank

Personal notes from Killercoda CKAD scenarios: what I ran, what it did, and why.

## Domains

| # | Domain | Notes | Status |
|---|--------|-------|--------|
| 1 | Application Design and Build | [01-application-design-build.md](01-application-design-build.md) | ⬜ |
| 2 | Application Deployment | [02-application-deployment.md](02-application-deployment.md) | ⬜ |
| 3 | Application Observability and Maintenance | [03-observability-maintenance.md](03-observability-maintenance.md) | ⬜ |
| 4 | Application Environment, Configuration and Security | [04-environment-config-security.md](04-environment-config-security.md) | ⬜ |
| 5 | Services and Networking | [05-services-networking.md](05-services-networking.md) | ⬜ |

Status: ⬜ not started · 🟨 in progress · ✅ done

## Other files

- [cheatsheet.md](cheatsheet.md): the commands and aliases I want to be able to type from memory
- [TEMPLATE.md](TEMPLATE.md): copy this block for each new entry
- `manifests/<domain>/`: YAML worth keeping
- `sessions/`: raw `history` dumps from Killercoda (`YYYY-MM-DD-<topic>.txt`)

## Workflow per scenario

1. Do the scenario on Killercoda.
2. Run `history | tail -60 > ~/session.txt`, open it in the **Editor** tab and copy it.
3. Save it as `sessions/YYYY-MM-DD-<topic>.txt`.
4. Turn the useful commands into entries in the domain file (see TEMPLATE.md).
5. Commit: `git add -A && git commit -m "<domain>: <topic>"`.
