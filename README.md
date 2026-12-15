# ReActor

简体中文 · [English](README.en.md)

## 简介

用 ReActor 对人像进行面部替换与修复。

**主要功能**

- 可从多张参考图构建并保存人脸模型
- 分别指定源图和目标图的人脸索引
- 相似度结果同时提供数值和文本

<details>
<summary>常用参数的可选值</summary>

- [Build Blended Face Model 🌌 ReActor](docs-cn/ports-01.md#node-1) · `compute_method`  
  `Mean` · `Median` · `Mode`

</details>

<a name="catalog"></a>

[查看全部 17 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>替换目标人脸并检查相似度</summary>

从参考人像提取面部特征并保存，后续处理多张照片时可以复用。指定目标人脸后，用遮罩限定合成范围，再检查边缘和面部相似度。

相关节点　[Build Blended Face Model 🌌 ReActor](docs-cn/ports-01.md#node-1) · [ReActor 🌌 Fast Face Swap](docs-cn/ports-01.md#node-9) · [Face Similarity 🌌 ReActor](docs-cn/ports-01.md#node-4)

![替换目标人脸并检查相似度](docs-cn/art/workflow.svg)

![Build Blended Face Model 🌌 ReActor 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>复制单张图像</summary>

将一张纯色图作为输入，把 `count` 设为 `2` 以生成重复图像批次。

示例节点　[Image Dublicator (List) 🌌 ReActor](docs-cn/ports-01.md#node-5)

![复制单张图像](docs-cn/art/node-005.svg)

</details>

## ComfyUI 工作流

[复制单张图像 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/081-reactor-duplicate.json)

预览图尺寸应为 `64 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-reactor-node-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `ReActor 🌌 Fast Face Swap`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-reactor-node-offline

Offline-ready, memory-guarded repackaging of [comfyui-reactor-node](https://codeberg.org/Gourieff/comfyui-reactor-node.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`9` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `12` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
