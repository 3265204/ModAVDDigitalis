# Digitalis ARM64 基准 v1 · 2026-12-30 实测归档

[查看实测结果](issue.md) · [预览表格](preview.png) · [下载含基准的复测包](Digitalis-rerun-v1.zip) · [Excel 及各批摘要](Digitalis-tables-v1.zip)

使用仓库的 Download ZIP 下载这份快照，解压后在本机打开 report.html。实测覆盖 Google 官方转译、九个 ModAVD 正式版和两份原始 Digitalis。另列客体内原生 x86_64，作为转译效率的参考。仅列正式发布版本与上游对照。

![Google 官转、两份上游和九个正式版的结果](preview.png)

## 怎么读

主批次 M1 中，v1.2.5 的综合速度为官转的 **141.09%**，占同轮原生吞吐的 **58.38%**，CoreMark 为 **41,604 次/秒**。上游公开发布包为官转的 76.15%，同源未打补丁版为 108.70%。19 项中，v1.2.5 有 17 项高于官转。

| 批次 | v1.2.4 对官转 | v1.2.5 对官转 | v1.2.5 对 v1.2.4 的变化 | v1.2.5 绝对吞吐对 M1 | 记录包 |
|:--|--:|--:|--:|--:|:--|
| M1 | 140.68% | 141.09% | +0.30% | 100.00% | [fedf0183](Digitalis-v1-20261230-001615-fedf0183.zip) |
| M2 | 141.19% | 141.44% | +0.17% | 100.64% | [8cd395eb](Digitalis-v1-20261230-010941-8cd395eb.zip) |
| M3 | 141.01% | 140.95% | -0.04% | 97.93% | [cd8d59d8](Digitalis-v1-20261230-013628-cd8d59d8.zip) |
| M4 | 141.39% | 141.25% | -0.10% | 100.16% | [66d5807a](Digitalis-v1-20261230-022553-66d5807a.zip) |

M1 和 M2 在 32 MiB 三级缓存对应的核心组测试，M3 切换到 96 MiB 组，M4 由系统默认调度。全在同一台 9950X3D 上运行。M1 和 M3 包含完整版本。M2 和 M4 由脚本自动选取最近两版。各批的官转速度设为 100%，不能把两批百分比之比当作不同机器的绝对性能差距。

v1.2.5 的主套件结果位一致率为 97.26%，含 FPSR 的严格一致率从 v1.2.4 的 77.85% 升至 86.15%。独立 FMA 套件 65,536 组全部严格匹配。结论适用于该 CPU 测试集和 QEMU 软件参考，不代表游戏帧率或实际应用的错误概率。

## 在十代 i7 上复测

需要 Python 3.11 或更新版，以及有 Next 引擎、KernelSU、ADB 和 Android 17 Google Play x86_64 镜像的 ModAVD。十代 i7 与 Windows 还没有实机测试。

解压 `Digitalis-rerun-v1.zip`，打开解压后的脚本目录。已放好 M1 参考文件，无需另行复制。用实际安装路径替换示例路径。命令只在本机生成文件。

```powershell
python -B bench.py run --root "D:\ModAVD" --reference M1-summary.json
```

- 脚本会重新采集本机 Google 官转、最近两个正式版及配对原生数据。固定版本可追加 `--versions v1.2.4 v1.2.5`。对比新组件与最近正式版时改用 `--new "<组件.zip>"`。
- 打开 `comparison/report.html` 查看绝对吞吐。审查后可把 `comparison/update.md` 贴为新评论，并带上本次生成的记录包。无需跨机比较时省略 `--reference M1-summary.json`，用 `comment.md` 追加。
- 离线复核时运行 `python -B bench.py verify "<记录包路径>" --out "<新目录>"`。四个记录包均已独立复算。测试程序、固定参考、源码及重建说明在测试脚本包内。

## 文件对应关系

| 文件 | 内容 |
|:--|:--|
| [report.html](report.html) | 四批合并的本地报告，含按负载比较、正确率、轮次波动、导入及环境 |
| [preview.png](preview.png) | 主批次概览图片 |
| [summary.csv](summary.csv) 和 [summary.json](summary.json) | M1 的表格及新机器可读的历史基准 |
| [comparison.csv](comparison.csv) | 跨批次数据，百分比用 100 表示 100% |
| [Digitalis-tables-v1.zip](Digitalis-tables-v1.zip) | Excel、离线表格、预览和四份 JSON 摘要 |
| [Digitalis-bench-v1.zip](Digitalis-bench-v1.zip) | 含源码、预编译 Android 程序、参考和说明的可运行工具 |
| [Digitalis-rerun-v1.zip](Digitalis-rerun-v1.zip) | 同一套工具附带 M1 摘要及快速说明，跨机测试只需这个包 |
| [同源未修改上游包](digitalis-prebuilts-android17-2026-12-30-29380704.tar.gz) | 复现 29380704 原始对照时给 `--pinned` 使用，平时复测不需要 |
| [SHA256SUMS](SHA256SUMS) | 此目录所有其他文件的 SHA-256 |

每个记录包包含该批次的结果。四批合并的文字版见 [issue.md](issue.md)。SHA256SUMS 校验本目录文件，各记录包的 raw.sha256 可用于逐项复核原始数据。
