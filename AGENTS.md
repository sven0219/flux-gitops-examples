# AGENTS.md

## Repo Shape

- Treat this as a manifests-only Flux GitOps repo.
- Use `components/`, `environments/`, and `bootstrap/` as the only top-level domain folders.
- The canonical example workload is `workload01`; do not reintroduce `component01`, `app`, or `cluster` in new paths or docs.

## Source Of Truth

- Read `README.md` for the English overview and `README.zh.md` for the Chinese version.
- Trust the YAML manifests and `.sops.yaml` over prose when they differ.
- There is no `opencode.json` in this repo.

## Key Layout Rules

- `components/workload01/` is the reusable base.
- `environments/dev|stage|prod/workload01/` are the environment overlays.
- `bootstrap/dev|stage|prod/flux/` are the Flux reconciliation entrypoints.
- `dev` is the only environment that uses `ImageUpdateAutomation`; `stage` and `prod` do not.

## Secrets / SOPS

- `.sops.yaml` is placeholder-only; replace `age1placeholder...` before using real secrets.
- SOPS-encrypted files belong under `environments/<env>/<workload>/secrets/*.enc.yaml`.
- `gitops-repo-auth` is the placeholder Flux Git secret name used by all environments.
- Create it with `flux create secret git gitops-repo-auth --namespace=flux-system --url=ssh://git@example.invalid/org/workload01-gitops.git`.

## Validation

- Use `kubectl kustomize environments/dev`, `environments/stage`, `environments/prod` to validate overlays.
- Use `kubectl kustomize bootstrap/dev/flux`, `bootstrap/stage/flux`, `bootstrap/prod/flux` to validate Flux entrypoints.
- Run `git diff --check` before finishing edits.

## Editing Conventions

- Keep placeholder names generic and consistent with the existing repo.
- Keep README changes aligned across both files when behavior or paths change.
- Prefer minimal, verified changes; do not add extra workflow text unless it is repo-specific.
