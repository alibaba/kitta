<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kitta-logo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/kitta-logo.png">
  <img src="assets/kitta-logo.png" alt="Kitta" width="520">
</picture>

<sub>Expert Code Review for Your Code Repositories</sub>

**代码不出域，专家请进门 —— 为用户代码仓库提供领域专家级 Code Review 服务。**

[使用文档](DOCUMENTATION.md) · [快速开始](#快速开始) ·
[命令与审查范围](DOCUMENTATION.md#命令与审查范围) · [许可证](LICENSE) ·
[GitHub 仓库](https://github.com/alibaba/kitta) ·
[Releases](https://github.com/alibaba/kitta/releases)

[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS-lightgrey.svg)](DOCUMENTATION.md#环境要求)
[![Integration](https://img.shields.io/badge/Integration-Qoder%20%7C%20QoderIDE%20%7C%20Qoder%20CLI-blue.svg)](DOCUMENTATION.md#安装与升级)

</div>

## 什么是 Kitta

Kitta 是一款在保证代码不出域的前提下，为代码仓库提供专家级 Code Review 的工具。它会对已提交的 Git 改动做全面审查，给出问题说明、代码证据、触发条件、影响与修改建议。

- **支持平台**：Qoder、QoderIDE、Qoder CLI。
- **支持语言**：Linux 内核、C/C++、Go、Java、Python、Rust、TypeScript 语言的各类仓库。
- **审查范围**：基于已提交的 Commit 进行审查，用户可指定具体审查范围。
- **审查能力**：按项目语言、领域与改动特征动态组合专家审查知识；高风险问题交由独立复核取证检验。

---

## 快速开始

### Qoder

- **推荐**：在 [Qoder 扩展商城](https://qoder.com/zh/marketplace/plugin?id=7b5851b2-1959-40bb-8f33-6fe82de71ccc) 点击安装，或在 Qoder 客户端扩展搜索 Kitta 安装。
- **离线安装**：从 [Release](https://github.com/alibaba/kitta/releases) 下载 `kitta-review-<版本>.zip`，通过扩展 → 右上角添加插件 → 导入插件 安装。

### Qoder CLI

方式一：直接将本仓库 clone 到本地，然后对仓库路径执行安装：

```bash
git clone https://github.com/alibaba/kitta.git
qodercli plugin install path/to/kitta
```

方式二：从 [Release](https://github.com/alibaba/kitta/releases) 下载 `kitta-review-<版本>.zip` 并解压，然后对解压后的文件夹执行安装：

```bash
qodercli plugin install path/to/kitta-review-<版本>   # 解压后的文件夹路径
```

### QoderIDE

从 [Release](https://github.com/alibaba/kitta/releases) 下载 `kitta-review-<版本>.zip`，通过 面板右上角 → 用户设置 → QoderIDE 设置 → 插件 → 导入 安装；SSH 远程工作区先用 Qoder CLI 安装，或先用 QoderIDE 打开一次远程工作区后再用 `qoder` 命令安装。

### 调用方式

在目标 Git 仓库中打开会话后，在对话框中输入 `/` 即可唤起 Kitta 插件。Kitta 支持如下调用方式，执行基于 commit 的审查：

```text
/kitta:kitta-review                        # 审查最新提交 HEAD
/kitta:kitta-review <commit>               # 审查指定提交
/kitta:kitta-review <base>..<head>         # 审查提交区间，不包含 base
/kitta:kitta-review 帮我审查最近三次提交      # 自然语言描述审查范围
```

命令参数与范围见[命令与审查范围](DOCUMENTATION.md#命令与审查范围)，各入口详细步骤见[安装与升级](DOCUMENTATION.md#安装与升级)。审查完成后在会话中查看总结。

---

## 为什么选择 Kitta

### 全量增量双模扫描

支持全量与增量两种扫描模式，灵活适配不同审查环节与需求。

![全量/增量双模式扫描：按需切换范围，覆盖不同审查场景](assets/highlights/two-scan-mode.gif)

### 专家经验赋能审查

按项目语言、所属领域与改动特征动态组合审查知识，让专家经验参与具体代码分析。

![专家审查知识按需编排：识别改动、匹配知识、按需下发](assets/highlights/knowledge-orchestration.gif)

### 代码隐私保护

代码读取、审查取证与报告保存均在本地完成，远程服务只下发审查知识、不上传源码，确保用户数据不出域。

![用户数据始终留在本地，不出域：本地代码取证、规则知识返回](assets/highlights/local-code-privacy.gif)

### 独立复核去伪存真

高风险问题交由独立复核重复验证，减少误报，持续校正问题描述与严重程度。

![独立专家复核：提出候选、独立取证、校正结论](assets/highlights/independent-verification.gif)

---

## 文档

| 章节 | 内容 |
| --- | --- |
| [使用文档](DOCUMENTATION.md) | 环境要求、安装与升级、审查命令、结果与报告、使用边界、卸载 |
| [环境要求](DOCUMENTATION.md#环境要求) | 支持平台、宿主与网络依赖 |
| [安装与升级](DOCUMENTATION.md#安装与升级) | 各入口安装步骤与公开归档范围 |
| [命令与审查范围](DOCUMENTATION.md#命令与审查范围) | CLI 命令、区间规则与并发行为 |
| [查看结果](DOCUMENTATION.md#查看结果) | 会话内摘要、报告保存与 `report.json` |
| [隐私与使用边界](DOCUMENTATION.md#隐私与使用边界) | 模型额度、时限与报告留存 |
| [卸载](DOCUMENTATION.md#卸载) | 插件与 Sidebar 的卸载 |
| [许可证](LICENSE) | Apache-2.0 标准条款 |

---

## 许可证

Kitta 采用 [Apache-2.0](LICENSE) 许可证。

---

## 反馈与交流

欢迎使用 **钉钉** 扫码加入 Kitta 支持群，交流使用体验、反馈问题与建议。

<img src="assets/dingtalk-qr.png" alt="Kitta 钉钉群二维码" width="240">
