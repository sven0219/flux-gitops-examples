# flux-gitops-examples

Flux GitOps 模板仓库，只使用占位符命名。

## 这是什么

这个仓库展示了一个清晰的 Flux GitOps 分层结构：

- `components/` 放可复用基础清单
- `environments/` 放环境级 overlay
- `bootstrap/` 放 Flux 的调和入口

并且包含：

- 使用 age 占位符的 SOPS 密钥管理
- `dev` 环境的 Flux 镜像自动推进
- probes、HPA、PDB、NetworkPolicy 和基础加固

## 目录结构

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

## 环境职责

- `dev`：启用 `ImageUpdateAutomation`
- `stage`：保留相同结构，但不自动改写 Git
- `prod`：更保守，适合人工或 PR promotion

## 需要替换的占位符

- `workload01`
- `dev` / `stage` / `prod`
- `registry.example.invalid`
- `workload01.example.invalid`
- `git@example.invalid`
- `age1placeholder...`

## 包含的实践

相比最小化 Flux 示例，这里额外补了：

- `ImageRepository` / `ImagePolicy` / `ImageUpdateAutomation`
- `HorizontalPodAutoscaler`
- `PodDisruptionBudget`
- `NetworkPolicy`
- `ServiceAccount` + 默认关闭 token 挂载
- `readinessProbe` / `livenessProbe` / `startupProbe`
- `securityContext` 和资源 requests/limits

## Git 仓库访问

三个环境都使用同一个占位符 secret 名：`gitops-repo-auth`。

创建方式：

```bash
flux create secret git gitops-repo-auth \
  --namespace=flux-system \
  --url=ssh://git@example.invalid/org/workload01-gitops.git
```

执行后，Flux 会输出 SSH 公钥。把该公钥添加到你的 Git 仓库，只给只读权限即可。

检查方式：

```bash
kubectl -n flux-system get secret gitops-repo-auth
```

## SOPS

仓库中保留的是占位符示例。实际使用时，需要自行生成 age key 并重新加密文件。

### 1. 生成 age key

```bash
age-keygen -o ~/.config/sops/age/keys.txt
```

取输出中的 `age1...` 公钥，填入 `.sops.yaml`。

### 2. 更新 `.sops.yaml`

把 `age1placeholder...` 替换为真实公钥。

### 3. 编写明文 Secret

示例：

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

### 4. 用 SOPS 加密

```bash
sops -e --input-type yaml --output-type yaml \
  environments/dev/workload01/secrets/workload01.yaml \
  > environments/dev/workload01/secrets/workload01.enc.yaml
```

也可以原地编辑：

```bash
sops edit environments/dev/workload01/secrets/workload01.enc.yaml
```

### 5. 让 Kustomize/Flux 引用

`environments/dev/workload01/secrets/kustomization.yaml` 已经把 `workload01.enc.yaml` 加进去了。

## 发布流程

1. `dev` 可以通过 Flux image automation 自动更新镜像 tag。
2. `stage` 结构相同，但一般手动变更。
3. `prod` 结构相同，但流程更保守。

## 本地验证

```bash
kubectl kustomize environments/dev
kubectl kustomize environments/stage
kubectl kustomize environments/prod
kubectl kustomize bootstrap/dev/flux
kubectl kustomize bootstrap/stage/flux
kubectl kustomize bootstrap/prod/flux
```

## 快速开始

1. 替换占位符。
2. 创建或更新 age key，并修改 `.sops.yaml`。
3. 把 `bootstrap/<env>/flux/` 应用到对应集群。
4. 用 SOPS 加密后，把 secret 放到 `environments/<env>/<workload>/secrets/`。
