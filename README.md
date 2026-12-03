# Protocol Specs

独立维护 `spec-engine` 使用的 YAML 协议字典。这里的 YAML 是配置源；GitHub Actions 会校验配置、编译二进制字典，并将 YAML 与二进制产物发布为 GitHub Release 资产。仓库内的 `compiler/` 包含用于验证和编译的 Rust 工具，因此流水线不需要访问私有的 `spec-engine` 仓库。

## 协议配置

| 协议 | 源文件 | Viewer 配置 URL |
| --- | --- | --- |
| CSG 1.3 | `schema/csg13/csg13.yaml` | `https://raw.githubusercontent.com/zerojacks/protocol-specs/artifacts/csg13/csg13.yaml` |
| CSG 1.6 | `schema/csg16/csg16.yaml` | `https://raw.githubusercontent.com/zerojacks/protocol-specs/artifacts/csg16/csg16.yaml` |
| DL/T 645-2007 | `schema/dlt645-2007/dlt645.yaml` | `https://raw.githubusercontent.com/zerojacks/protocol-specs/artifacts/dlt645-2007/dlt645.yaml` |
| MS Task | `schema/ms/task_ms.yaml` | `https://raw.githubusercontent.com/zerojacks/protocol-specs/artifacts/ms/task_ms.yaml` |

Viewer 当前需要 YAML 配置 URL。以 CSG 1.3 为例，将上述 URL 填入“Engine 配置 YAML 地址”，默认协议填 `csg13`。这些 URL 指向构建后 `artifacts` 分支上的 YAML；`raw.githubusercontent.com` 支持网页跨域读取。

编译后的二进制字典也会发布为：

`https://raw.githubusercontent.com/zerojacks/protocol-specs/artifacts/protocol-dictionary.bin`

另外，GitHub Release 也提供便于下载的资产。Viewer 网页入口目前接收 YAML，不接收二进制文件。

## 发布流程

修改 `schema/` 下的配置并推送到 `main` 后，GitHub Actions 会：

1. 使用仓库内的 `spec` 工具验证 YAML。
2. 将全部协议配置编译为 `protocol-dictionary.bin`。
3. 把 YAML、Schema 和编译二进制推送到 `artifacts` 分支，供浏览器跨域读取。
4. 更新 `latest` Release 中便于下载的 YAML 和二进制资产。

Pull request 会运行验证与编译，但不会发布产物。`main` 分支推送会更新 `artifacts` 分支和固定的 `latest` Release。

Gitee 仓库 `zerokit/protocol-specs` 以 `master` 为镜像分支，并使用 `.gitee/workflows/publish.yml` 执行相同的配置验证和字典编译。首次启用 Gitee Go 后，需要在仓库流水线变量中添加 `GITEE_USERNAME` 和有仓库写入权限的 `GITEE_TOKEN`，流水线会把 YAML 和编译字典推送到 Gitee 的 `artifacts` 分支。此流水线不会创建 Gitee Release。

Gitee 的 Raw 地址目前不支持本项目网页所需的跨域读取。因此网页 Viewer 继续使用上方 `raw.githubusercontent.com` 的配置 URL；Gitee `artifacts` 分支用于镜像和下载，不应作为浏览器中的 Engine 配置 URL。

## 本地验证和编译

在此仓库根目录运行：

```powershell
cargo run --manifest-path compiler\spec-tools\Cargo.toml --release -- validate --input schema
cargo run --manifest-path compiler\spec-tools\Cargo.toml --release -- compile --input schema --output protocol-dictionary.bin
```

`compiler/` 是从 `spec-engine` 同步的工具源码快照；编译器更新时应一并同步。`spec-engine/schema` 保留为现有 `embedded-schema` 构建的兼容副本；后续协议配置以本仓库为发布源。
