# Plan: forgejo-runner job container memory fix — merge & redeploy

**Goal:** Make the git-tracked `forgejo-runner/config.yml` (PR #41) the actual
system of record on the Orange Pi, replacing the manual live patch applied
during the 2026-07-27 OOM freeze incident.

**Background:** `.forgejo/workflows/validate.yml` runs 4 jobs per PR trigger
with no memory limit on the spawned job containers. On a 968MB-RAM SBC, this
froze the whole host (SSH included) and required a physical power cycle.
Fixed live with `container.options: "--memory=384m"` in `config.yml` — but
that file lived only in a Docker-managed named volume, invisible to git.
PR #41 converts it to a tracked file, bind-mounted via `deploy_docker_env`'s
existing generic mechanism. Full incident writeup in
`.claude/progress-logs/2026-07-27.md`.

**Status:** Live fix active and working. PR #41 open, not yet merged.

---

## Task List

- [ ] **Task 1:** Kolin reviews and merges PR #41 (`fix/forgejo-runner-job-memory-limit`)

- [ ] **Task 2:** Redeploy forgejo-runner from `master`
  ```bash
  cd ~/code_base/ansible_projects
  ansible-playbook playbooks/deploy_docker/deploy_docker.yml -l forgejo-runner
  ```
  Expected: no functional change (container already running with the same
  `--memory=384m` cap via the live patch) — this just switches the config
  source from the manual patch to the git-tracked file.

- [ ] **Task 3:** Verify after redeploy
  - `docker exec forgejo-runner cat /etc/forgejo-runner/config.yml | grep options` shows `--memory=384m`
  - Confirm the mount is a bind mount, not a named volume: `docker inspect forgejo-runner --format '{{json .Mounts}}'` should show `/home/dax/docker_data/forgejo-runner/config.yml` as `Type: bind`
  - Runner still shows connected/idle in Forgejo web UI (Site Admin → Actions → Runners)
  - Open a throwaway PR (or push a no-op commit to an existing PR) to confirm `validate.yml` jobs still run and the runner survives 4 back-to-back jobs without issue

- [ ] **Task 4 (not scheduled, optional):** Consider switching this host's `journald` to persistent storage (small `SystemMaxUse`, already capped at 20M) so a repeat freeze leaves an actual forensic trail instead of nothing.

- [ ] **Task 5 (not scheduled, optional):** Consider whether 384M is the right number long-term — tight but workable today. If jobs start failing with OOM inside their own container (visible failure, not a host freeze — the intended degradation), bump it. If the daemon's own 512M limit turns out to be more than it needs, shrinking that frees more headroom for job containers instead.

---

## Notes

- This only affects the Orange Pi (`forgejo-runner`, 192.168.9.101) — the sole CI runner for all Forgejo repos, not just `docker_projects`.
- Root cause was `scc` (full-repo code stats scan) plus `checkov`/`gitleaks` running back-to-back with zero memory ceiling — not a parallel-job pileup (`runner.capacity: 1` is sequential).
- `config.yml` in this repo is now the source of truth for runner behavior going forward — no more `docker exec`/`docker cp` patches.
