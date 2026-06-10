# flux-gitops-examples

Flux GitOps template repository using placeholder names only.

For the Chinese version, see `README.zh.md`.

## What Is This

This repository demonstrates a clean Flux GitOps layout with three layers:

- `components/` for reusable base manifests
- `environments/` for environment-specific overlays
- `bootstrap/` for Flux reconciliation entrypoints

It also includes:

- SOPS-managed secrets with age placeholders
- Flux image automation for `dev`
- probes, HPA, PDB, NetworkPolicy, and basic hardening

## Repository Layout

```text
.
├── components/workload01/
├── environments/
│   ├── dev/workload01/
│   ├── stage/workload01/
│   └── prod/workload01/
├── bootstrap/
│   ├── dev/flux/
│   ├── stage/flux/
│   └── prod/flux/
├── .sops.yaml
└── .gitignore
```

## Environments

- `dev`: enables `ImageUpdateAutomation`
- `stage`: uses the same layout, but no automatic Git rewrite
- `prod`: intended for conservative promotion

## Placeholders

- `workload01`
- `dev` / `stage` / `prod`
- `registry.example.invalid`
- `workload01.example.invalid`
- `git@example.invalid`
- `age1placeholder...`

## Included Practices

Compared to a minimal Flux setup, this template also includes:

- `ImageRepository`, `ImagePolicy`, `ImageUpdateAutomation`
- `HorizontalPodAutoscaler`
- `PodDisruptionBudget`
- `NetworkPolicy`
- `ServiceAccount` with token mount disabled
- `readinessProbe`, `livenessProbe`, `startupProbe`
- resource requests/limits and a basic `securityContext`

## Git Repository Access

All environments use the same placeholder secret name: `gitops-repo-auth`.

Create it with:

```bash
flux create secret git gitops-repo-auth \
  --namespace=flux-system \
  --url=ssh://git@example.invalid/org/workload01-gitops.git
```

Flux prints an SSH public key. Add that key to your Git repo as read-only access.

Check it with:

```bash
kubectl -n flux-system get secret gitops-repo-auth
```

## SOPS

This repo keeps SOPS examples as placeholders only. In real usage, generate your own age key and re-encrypt the files.

### 1. Generate an age key

```bash
age-keygen -o ~/.config/sops/age/keys.txt
```

Take the printed `age1...` public key and put it into `.sops.yaml`.

### 2. Update `.sops.yaml`

Replace `age1placeholder...` with your real public key.

### 3. Write a plain Secret

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: workload01-secret
type: Opaque
stringData:
  AUTH_SECRET: your-secret
  DATABASE_URL: postgres://...
```

### 4. Encrypt with SOPS

```bash
sops -e --input-type yaml --output-type yaml \
  environments/dev/workload01/secrets/workload01.yaml \
  > environments/dev/workload01/secrets/workload01.enc.yaml
```

Or edit in place:

```bash
sops edit environments/dev/workload01/secrets/workload01.enc.yaml
```

### 5. Reference it from Kustomize/Flux

`environments/dev/workload01/secrets/kustomization.yaml` already includes `workload01.enc.yaml`.

## Promotion Flow

1. `dev` can automatically update image tags through Flux image automation.
2. `stage` uses the same structure but typically changes manually.
3. `prod` follows the same layout with a more conservative promotion process.

## Local Validation

```bash
kubectl kustomize environments/dev
kubectl kustomize environments/stage
kubectl kustomize environments/prod
kubectl kustomize bootstrap/dev/flux
kubectl kustomize bootstrap/stage/flux
kubectl kustomize bootstrap/prod/flux
```

## Quick Start

1. Replace placeholder values.
2. Create or update your age keys and `.sops.yaml`.
3. Apply `bootstrap/<env>/flux/` to the target cluster.
4. Encrypt secrets with SOPS and place them under `environments/<env>/<workload>/secrets/`.

## Create A New Flux Project

If you want to start a new Flux GitOps repo from this template:

1. Copy or fork this repository into a new Git repo.
2. Rename `workload01` everywhere you need a different workload name, including paths, manifests, and README references.
3. Replace the placeholder domains, registry, and Git URL with your real values.
4. Generate your own age key and update `.sops.yaml`.
5. Create `gitops-repo-auth` for your new Git repo URL.
6. Run `kubectl kustomize environments/dev`, `environments/stage`, `environments/prod`, and the matching `bootstrap/<env>/flux` paths.
7. Apply the relevant `bootstrap/<env>/flux/` directory to each cluster.

If your project has multiple components:

1. Put each reusable base under its own directory in `components/`, for example `components/api/` and `components/web/`.
2. Put each environment overlay under the matching `environments/<env>/<component>/` path.
3. Keep shared environment settings at `environments/<env>/kustomization.yaml` and include all component overlays there.
4. Keep component-specific config, secrets, and ingress rules next to that component's overlay so promotion stays explicit.
5. Use the same bootstrap pattern for every environment; only the referenced component list changes.
