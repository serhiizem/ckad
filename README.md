# CKAD Prep — Command Bank

Personal notes from Killercoda CKAD scenarios: what I ran, what it did, and why.

## Domains

| # | Domain | Notes | Status |
|---|--------|-------|--------|
| 1 | Application Design and Build | [01-application-design-build.md](01-application-design-build.md) | 🟨 |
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

0. (Optional) At the start, log each command with its exit code (0 = worked):
   `export PROMPT_COMMAND='echo "$? $(history 1)" >> ~/session.txt'`
   Type `# note: ...` lines in the terminal to leave notes in the log. Bash ignores them.
1. Do the scenario on Killercoda. Mistakes are fine.
2. Open `~/session.txt` in the **Editor** tab and copy it
   (if you skipped step 0: `history | tail -60 > ~/session.txt` first).
3. Save it as `sessions/YYYY-MM-DD-<topic>.txt`.
4. Turn the useful commands into entries in the domain file (see TEMPLATE.md).
5. Commit: `git add -A && git commit -m "<domain>: <topic>"`.
