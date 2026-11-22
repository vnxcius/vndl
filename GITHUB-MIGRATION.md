# TODO: move CI/CD from GitLab to GitHub

GitLab is gone from this server (2026-11-21): the `home-server` GitLab Runner was uninstalled, so **pushing to `main`
no longer deploys anything**. The repo itself is already on GitHub (`origin` = github.com/vnxcius/vndl).

## Where production lives now
The runner used to deploy from its own checkout in `/home/gitlab-runner/builds/...`. That checkout, with its `.env`
and `logs/`, was moved to **`/opt/vndl`** and the stack was brought up from there (same compose project `vndl`, same
containers, same `127.0.0.1:8081`). Until CI is back, deploy by hand:

```sh
cd /opt/vndl && git pull && docker compose up -d --build && curl -f http://127.0.0.1:8081/api/health
```

## What to convert
- [ ] Replace `.gitlab-ci.yml` with `.github/workflows/deploy.yml`: on push to `main`, `runs-on: [self-hosted, home-server]`,
      same steps (load the env file, `docker compose up -d --build`, `docker image prune -f`, health check with retries).
      Keep `concurrency: home-server-deploy` (replaces `resource_group`) and don't wipe `.env`/`logs/` on checkout
      (use `actions/checkout` with `clean: false`, or deploy with `git pull` in `/opt/vndl` instead of a fresh checkout).
- [ ] Install a GitHub Actions self-hosted runner on the box (repo → Settings → Actions → Runners), label `home-server`,
      as a non-root user in the `docker` group. `VNDL_ENV_FILE` becomes a repo variable or a fixed path like `/opt/vndl/.env`.
- [ ] Update docs: README "Deploy" section (lines ~143-161, the gitlab-runner setup), CLAUDE.md line 13 (`origin` is
      still described as gitlab.com) and lines 73-77 (runner checkout path), CHANGELOG mentions if needed.
- [ ] Frontend: `src/components/page-shell.tsx` links to `https://gitlab.com/vncius/vndl` with `GitlabLogoIcon`;
      switch to the GitHub URL and `GithubLogoIcon`.
- [ ] Delete this file.
