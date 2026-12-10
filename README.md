# Protocol Specs

独立维护 `spec-engine` 使用的 YAML 协议字典。这里的 YAML 是配置源；GitHub Actions 会校验配置、编译二进制字典，并将产物部署到 GitHub Pages、同步到 `artifacts` 分支和 GitHub Release。仓库内的 `compiler/` 包含用于验证和编译的 Rust 工具，因此流水线不需要访问私有的 `spec-engine` 仓库。

## 协议配置

| 协议 | 源文件 | Viewer 配置 URL |
| --- | --- | --- |
| CSG 1.3 | `schema/csg13/csg13.yaml` | `https://zerojacks.github.io/protocol-specs/csg13/csg13.yaml` |
| CSG 1.6 | `schema/csg16/csg16.yaml` | `https://zerojacks.github.io/protocol-specs/csg16/csg16.yaml` |
| DL/T 645-2007 | `schema/dlt645-2007/dlt645.yaml` | `https://zerojacks.github.io/protocol-specs/dlt645-2007/dlt645.yaml` |
| MS Task | `schema/ms/task_ms.yaml` | `https://zerojacks.github.io/protocol-specs/ms/task_ms.yaml` |

Viewer 当前需要 YAML 配置 URL。以 CSG 1.3 为例，将上述 URL 填入“Engine 配置 YAML 地址”，默认协议填 `csg13`。这些地址由 GitHub Pages 部署。Viewer 页面和配置站点都位于 `zerojacks.github.io`，浏览器按同源请求加载配置，无需依赖 Gitee 下载站的 CORS 响应头。

编译后的二进制字典也会发布为：

`https://zerojacks.github.io/protocol-specs/protocol-dictionary.bin`

另外，GitHub Release 也提供便于下载的资产。Viewer 网页入口目前接收 YAML，不接收二进制文件。Pages 首页列出全部 YAML 配置和编译字典。

## 发布流程

修改 `schema/` 下的配置并推送到 `main` 后，GitHub Actions 会：

1. 使用仓库内的 `spec` 工具验证 YAML。
2. 将全部协议配置编译为 `protocol-dictionary.bin`。
3. 把 YAML、Schema 和编译二进制发布到 GitHub Pages。
4. 同步更新 `artifacts` 分支，供直接使用 `raw.githubusercontent.com` 的客户端读取。
5. 更新 `latest` Release 中便于下载的 YAML 和二进制资产。

Pull request 会运行验证与编译，但不会发布产物。`main` 分支推送会部署 GitHub Pages，并更新 `artifacts` 分支和固定的 `latest` Release。部署地址为 [https://zerojacks.github.io/protocol-specs/](https://zerojacks.github.io/protocol-specs/)。

Gitee 仓库 `zerokit/protocol-specs` 的 `master` 是代码镜像。Gitee Go 的流水线需要在 Gitee 网页端新建和编排；仅向仓库推送 `.gitee/workflows/*.yml` 不会自动创建流水线。请进入仓库“流水线”页，点击“新建流水线”，选择 `master` 作为代码源并配置提交触发，然后添加 Rust 构建任务运行上面的验证和编译命令。Gitee 流水线的具体任务插件、变量和制品发布目标需在该 UI 中配置。

Gitee 的 Release 适合人工下载，但其下载/CDN 响应不适合直接作为浏览器 fetch 的配置源。网页 Viewer 应使用上方 GitHub Pages URL；非浏览器客户端仍可选择 Gitee Release 或 GitHub `artifacts` 分支。

## 本地验证和编译

在此仓库根目录运行：

```powershell
cargo run --manifest-path compiler\spec-tools\Cargo.toml --release -- validate --input schema
cargo run --manifest-path compiler\spec-tools\Cargo.toml --release -- compile --input schema --output protocol-dictionary.bin
```

`compiler/spec-tools` 通过 workspace 中的 Git Cargo 依赖直接使用 `spec-engine` 仓库的 `spec-compiler` 包，不再复制或维护编译器源码快照。Cargo 会根据 `compiler/Cargo.lock` 固定 Git 依赖的提交；因此 `spec-engine` 的 `main` 更新后，不会自动切换到新提交。需要更新编译器时，在本仓库根目录运行 `cargo update --manifest-path compiler/Cargo.toml -p spec-compiler`，并提交更新后的 `compiler/Cargo.lock`。这样编译器始终从 TOML 声明的 Git 依赖获取，不需要使用本地源码路径；协议 YAML 仍可从本地 `schema` 目录读取。`spec-engine/schema` 保留为现有 `embedded-schema` 构建的兼容副本；后续协议配置以本仓库为发布源。
