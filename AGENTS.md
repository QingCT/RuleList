# AGENTS.md

本文件为 AI 编程助手提供本仓库（RuleList）的结构说明、核心实现逻辑、开发约定与安全注意事项。

## 1. 项目概述

RuleList 是一个自动化的网络规则集构建仓库，定期从多个上游开源规则源拉取域名与 IP/CIDR 列表，经过预处理、语义去重/合并及自定义清洗后，输出以下三种格式并发布到独立的 `release` 分支：

- `.txt`：清洗后的纯文本规则
- `.mrs`：Mihomo 二进制规则集
- `.srs`：sing-box 二进制规则集（rule-set source JSON `version: 3` 编译产物）

仓库使用 **GPL-3.0** 许可证，文档、注释与脚本日志均使用**简体中文**。

## 2. 目录结构与文件职责

```text
.
├── .github/workflows/mrs.yml  # GitHub Actions 自动化工作流（定时/手动/push 触发）
├── .gitattributes             # 强制所有文本与脚本文件统一使用 LF 换行符
├── .gitignore                 # 忽略临时目录 tmp/ 与构建产物目录 out/
├── ChinaAPP.list              # 本地维护的国内应用进程规则列表（合并入 applications.txt）
├── config.yaml                # 核心配置：工具源、Git 发布策略、规则任务与内联清洗脚本
├── start.sh                   # 主构建与发布脚本（Bash + 内嵌 Python 3）
├── README.md                  # 项目说明、规则集列表、上游源致谢与许可证说明
└── LICENSE                    # GPL-3.0 许可证
```

分支职责：
- `main`：源码与配置分支。
- `release`：仅存放构建生成的规则产物（`.txt` / `.mrs` / `.srs`），由 `start.sh` 自动维护并定期重置历史，**不要手动在 `release` 分支提交源码改动**。

## 3. 核心处理管线（`start.sh`）

`start.sh` 启用了 `set -e`，按以下阶段顺序执行：

### 3.1 环境与工具准备
- 检查必需命令：`yq`、`jq`、`curl`、`wget`、`gunzip`、`sha256sum`（同时脚本依赖 `python3`、`tar`、`sed`、`awk`、`git`）。
- 依赖 `yq`（mikefarah/yq 语法，如 `.tasks | keys | .[]`、`//` 默认值操作符）。
- 从 GitHub Releases 拉取最新 `linux-amd64` 版 **Mihomo** 并校验 SHA-256。
- 若 `config.yaml` 中任一任务的 `format` 包含 `srs`，按需下载 **sing-box**（支持通过环境变量 `SING_BOX_PATH` 指定本地可执行文件以跳过下载）。
- 若设置了 `GITHUB_TOKEN`，会用于 GitHub API 鉴权（避免速率限制）以及后续 Git 推送。

### 3.2 规则下载与格式预处理
遍历 `config.yaml` 中的每个 `tasks.<name>`：
1. 依次读取 `src` 中的每一项到 `$work_dir/$clean_filename`（`http://` / `https://` 通过 `wget` 下载，其余路径按本地文件复制），确保末尾有换行符后追加至 `$work_dir/tmp.txt`。
2. **文件名/内容特殊处理**（先剥离 URL 查询参数与锚点得到 `clean_filename`）：
   - `*.json`：按 RIPEstat `announced-prefixes` JSON 格式使用 `jq` 提取 `.data.prefixes[].prefix` 列表（为空时报错退出）。
   - `pihole.txt`：自动为所有以字母或数字开头的行添加 `+.` 前缀。
   - `*.yaml` 或包含 `payload:` 行的文件（如 Loyalsoldier 的 `applications.txt`）：提取 `payload:` 之后的 `- ...` 列表项并去除首尾引号。
   - 其它文件：原样拼接。
3. 清理 `#` 注释行、空行与行首尾空白。

### 3.3 类型推断与语义处理
支持在任务中显式指定 `behavior: "classical"`；未指定时通过检查合并后 `tmp.txt` 的**第一行**自动判定任务类型：

- **`behavior: "classical"`**：
  - 去除注释与空行，精确去重后按大小写不敏感顺序稳定排序。
  - 当 `format` 包含 `yaml` 时，以 Clash YAML 格式（`payload:\n  - ...`，含 YAML 特殊字符时自动单引号转义）写入 `${task}.txt`；否则输出纯文本。
- **包含 `:` 或 `/`** → 判定为 `behavior="ipcidr"`：
  - 使用 Python `ipaddress.ip_network(..., strict=False)` 解析 IPv4/IPv6，忽略非法行。
  - 调用 `ipaddress.collapse_addresses()` 去除包含关系并合并相邻网段，排序输出。
  - **注意**：IP 模式**不会**执行 `custom_script`。
- **其它情况** → 判定为 `behavior="domain"`：
  - 提取纯域名（去除行首 `+`、`*`、`.`）并按长度升序排序，执行父子域名智能去重（若父域名已存在，则剔除其子域名）。
  - 通过环境变量 `CUSTOM_SCRIPT` 执行该任务在 `config.yaml` 中定义的 Python `custom_script`：
    - 注入局部变量：`domains`（`list[str]`）和 `re` 模块。
    - 脚本通过修改或重新绑定 `domains` 返回结果；执行异常仅打印 `[警告]`，不中断整体构建。
  - 泛滥子域检测：统计层级 `>= 4` 的域名父级后缀，数量 `>= 17` 时输出警告，辅助维护者决定是否在 `custom_script` 中收拢为泛域名。

### 3.4 格式编译
按 `tasks.<name>.format`（空格分隔，默认 `mrs`）依次生成产物：
- `mrs`：调用 `mihomo convert-ruleset <behavior> text <txt> <mrs>`。
- `srs`：先由内嵌 Python 转为 sing-box source JSON（`version: 3`），再调用 `sing-box rule-set compile` 编译：
  - `domain` 模式：跳过纯 IP 行；`+.x` 与 `*.x` 均转为 `domain_suffix`（单级通配 `*.` 放宽为任意层级后缀），其余合法域名转为 `domain`；支持单标签域名。
  - `ipcidr` 模式：使用 `ipaddress.ip_network(..., strict=False)` 规范化为 `ip_cidr`。

### 3.5 发布到 `release` 分支
- 在 `$work_dir/temp_repo` 中使用 `--filter=blob:none` 单独克隆 `git.release_branch`（不存在则初始化新分支），清空除 `.git` 外的旧文件并拷入 `output_dir` 产物。
- 若暂存区无变化则跳过提交并正常退出。
- 提交数超过 `git.max_history`（当前为 `7`）时，通过 `git checkout --orphan` 重置为单条提交并以 `--force` 推送。

## 4. 配置与扩展约定（`config.yaml`）

当前配置的任务：`ad`（广告域名）、`adobe`（Adobe 域名拦截，源为 `a-dove-is-dumb`）、`cn`（中国大陆域名）、`cnIP`（中国大陆 IP 段）、`steamIP`（Steam / Valve AS32590 IP 段，源为 RIPEstat JSON），均输出 `mrs srs`（加默认 `.txt`）；以及 `applications`（`behavior: "classical"`、`format: "yaml"`，合并 Loyalsoldier `applications.txt` 与本地 `ChinaAPP.list`，仅输出 Clash YAML 格式的 `applications.txt`）。

修改或新增任务时需遵守：
- **单一类型原则**：同一个任务的 `src` 不可混放域名与 IP/CIDR（受限于首行类型推断）。
- **自定义清洗脚本**：仅对域名任务生效；编写 `custom_script` 时只使用 Python 标准库（已内置 `re`，其它模块需显式 `import`），并确保最终结果赋给 `domains`。
- **文档同步**：增删任务或变更上游规则源时，应同步更新 `README.md` 中的“当前配置的规则集”表格与“规则源说明”。

## 5. CI/CD 工作流（`.github/workflows/mrs.yml`）

- **运行环境**：`ubuntu-slim`，时区 `Asia/Shanghai`。
- **触发条件**：
  - 定时：每天 UTC `19:45`（北京时间 `03:45`）。
  - 手动：`workflow_dispatch`。
  - 推送：修改 `.github/workflows/mrs.yml`、`start.sh`、`config.yaml`、`ChinaAPP.list` 时自动触发。
- **清理策略**：使用 `igorjs/gh-actions-clean-workflow@v8`，仅保留最近 3 次工作流运行记录。

## 6. 开发与验证注意事项

1. **严格保持 LF 换行符**：`.gitattributes` 强制所有文本与脚本使用 LF。在 Windows 下编辑 `start.sh`、`config.yaml` 或 workflow 文件时，切勿引入 CRLF，否则会导致 Linux Runner 上 Bash 执行异常。
2. **本地运行 `start.sh` 的副作用警示**：
   - `start.sh` 面向 Linux (`linux-amd64`)，无法在原生 Windows 环境下直接完成下载与编译。
   - **高风险副作用**：当环境变量 `GITHUB_TOKEN` 非空时，`start.sh` 会修改 `git config --global user.name/email`；且脚本末尾会直接向远端 `origin` 的 `release` 分支执行 `git push`（甚至 `--force`）。本地调试构建逻辑时，务必先隔离或跳过部署段，避免污染全局 Git 配置或误推远端分支。
3. **验证方式**：
   - 修改 `start.sh` 后，至少进行 Bash 语法检查（如 `bash -n start.sh`）并核对内嵌 Python 代码语法（注意 heredoc 使用 `<<-'EOF'`，内部不做 shell 变量展开）。
   - 修改 `config.yaml` 后，检查 YAML 语法合法性以及 `custom_script` 的 Python 逻辑（可针对样例域名列表单独运行验证）。
   - 完整端到端验证应在 Linux/WSL 环境（隔离推送步骤，必要时配合 `SING_BOX_PATH`）或通过 GitHub Actions `workflow_dispatch` 进行。
