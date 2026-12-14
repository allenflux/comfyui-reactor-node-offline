<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="ReActor · 按遮罩替换人脸并检查合成结果相似度"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/081-reactor-duplicate.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

用 ReActor 对人像进行面部替换与修复。可构建并保存可复用的人脸特征模型，结合遮罩控制合成区域，再检查人脸相似度。

## 使用示例

![载入参考人像 → 构建人脸特征模型 → 选择目标人脸执行替换 → 检查合成结果相似度](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.5**　·　**17** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-reactor-node-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Build Blended Face Model 🌌 ReActor**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Build Blended Face Model 🌌 ReActor](docs-cn/ports-01.md#node-1) | `ReActorBuildFaceModel` | 4 / 2 | `FACE_MODEL` |
| [Convert RGBA to RGB 🌌 ReActor](docs-cn/ports-01.md#node-2) | `ImageRGBA2RGB` | 1 / 0 | `IMAGE` |
| [DLSS5 Frame Enhancer 🌌 ReActor](docs-cn/ports-01.md#node-3) | `DLSS5FrameEnhancer` | 12 / 1 | `IMAGE` |
| [Face Similarity 🌌 ReActor](docs-cn/ports-01.md#node-4) | `ReActorFaceSimilarity` | 2 / 0 | `FLOAT` · `STRING` |
| [Image Dublicator (List) 🌌 ReActor](docs-cn/ports-01.md#node-5) | `ReActorImageDublicator` | 2 / 0 | `IMAGE` |
| [Load Face Model 🌌 ReActor](docs-cn/ports-01.md#node-6) | `ReActorLoadFaceModel` | 1 / 0 | `FACE_MODEL` · `STRING` |
| [Make Face Model Batch 🌌 ReActor](docs-cn/ports-01.md#node-7) | `ReActorMakeFaceModelBatch` | 1 / 9 | `FACE_MODEL` |
| [ReActor 🌌 Face Booster](docs-cn/ports-01.md#node-8) | `ReActorFaceBoost` | 6 / 0 | `FACE_BOOST` |
| [ReActor 🌌 Fast Face Swap](docs-cn/ports-01.md#node-9) | `ReActorFaceSwap` | 12 / 3 | `IMAGE` · `FACE_MODEL` |
| [ReActor 🌌 Fast Face Swap \[OPTIONS\]](docs-cn/ports-01.md#node-10) | `ReActorFaceSwapOpt` | 7 / 4 | `IMAGE` · `FACE_MODEL` |
| [ReActor 🌌 Masking Helper](docs-cn/ports-02.md#node-11) | `ReActorMaskHelper` | 17 / 1 | `IMAGE` · `MASK` |
| [ReActor 🌌 Options](docs-cn/ports-02.md#node-12) | `ReActorOptions` | 8 / 0 | `OPTIONS` |
| [ReActor 🌌 Set Face Swap Weight](docs-cn/ports-02.md#node-13) | `ReActorSetWeight` | 2 / 2 | `IMAGE` · `FACE_MODEL` |
| [Restore Face Advanced 🌌 ReActor](docs-cn/ports-02.md#node-14) | `ReActorRestoreFaceAdvanced` | 6 / 4 | `IMAGE` |
| [Restore Face 🌌 ReActor](docs-cn/ports-02.md#node-15) | `ReActorRestoreFace` | 5 / 0 | `IMAGE` |
| [Save Face Model 🌌 ReActor](docs-cn/ports-02.md#node-16) | `ReActorSaveFaceModel` | 3 / 2 | 执行终点 |
| [Unload ReActor Models 🌌 ReActor](docs-cn/ports-02.md#node-17) | `ReActorUnload` | 1 / 0 | `IMAGE` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
