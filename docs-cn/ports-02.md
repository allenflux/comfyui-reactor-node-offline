# comfyui-reactor-node · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [ReActor 🌌 Masking Helper](#node-11) | `ReActorMaskHelper` | 17 / 1 | `IMAGE` · `MASK` |
| [ReActor 🌌 Options](#node-12) | `ReActorOptions` | 8 / 0 | `OPTIONS` |
| [ReActor 🌌 Set Face Swap Weight](#node-13) | `ReActorSetWeight` | 2 / 2 | `IMAGE` · `FACE_MODEL` |
| [Restore Face Advanced 🌌 ReActor](#node-14) | `ReActorRestoreFaceAdvanced` | 6 / 4 | `IMAGE` |
| [Restore Face 🌌 ReActor](#node-15) | `ReActorRestoreFace` | 5 / 0 | `IMAGE` |
| [Save Face Model 🌌 ReActor](#node-16) | `ReActorSaveFaceModel` | 3 / 2 | 执行终点 |
| [Unload ReActor Models 🌌 ReActor](#node-17) | `ReActorUnload` | 1 / 0 | `IMAGE` |

<a name="node-11"></a>

### ReActor 🌌 Masking Helper

工作流标识 `ReActorMaskHelper`　·　菜单 `🌌 ReActor`

```mermaid
flowchart LR
    N["ReActor   Masking Helper"]
    A["bbox_crop_factor · FLOAT<br/>bbox_dilation · INT<br/>bbox_drop_size · INT<br/>bbox_expansion · INT<br/>另有 13 项"] -->|必填| N
    B["mask_optional · MASK"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>MASK_PREVIEW · IMAGE<br/>SWAPPED_FACE · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `bbox_crop_factor` | `FLOAT` | 1.0 ～ 100 |
| 必填 | `bbox_dilation` | `INT` | -512 ～ 512 |
| 必填 | `bbox_drop_size` | `INT` | 1 ～ 8192 |
| 必填 | `bbox_expansion` | `INT` | 0 ～ 1000 |
| 必填 | `bbox_model_name` | `COMBO` | 下拉选项 |
| 必填 | `bbox_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `blur_radius` | `INT` | 0 ～ 48 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `mask_hint_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `mask_hint_use_negative` | `COMBO` | 下拉选项 |
| 必填 | `morphology_distance` | `INT` | 0 ～ 128 |
| 必填 | `morphology_operation` | `COMBO` | 下拉选项 |
| 必填 | `sam_dilation` | `INT` | -512 ～ 512 |
| 必填 | `sam_model_name` | `COMBO` | 下拉选项 |
| 必填 | `sam_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `sigma_factor` | `FLOAT` | 0.01 ～ 3.0 |
| 必填 | `swapped_image` | `IMAGE` | 图像批次 |
| 可选 | `mask_optional` | `MASK` | 遮罩 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `MASK_PREVIEW` | `IMAGE` | 图像批次 |
| 输出 4 | `SWAPPED_FACE` | `IMAGE` | 图像批次 |

<a name="node-12"></a>

### ReActor 🌌 Options

工作流标识 `ReActorOptions`　·　菜单 `🌌 ReActor`

```mermaid
flowchart LR
    N["ReActor   Options"]
    A["console_log_level · COMBO<br/>detect_gender_input · COMBO<br/>detect_gender_source · COMBO<br/>input_faces_index · STRING<br/>另有 4 项"] -->|必填| N
    N -->|输出| Z["OPTIONS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `console_log_level` | `COMBO` | 下拉选项 |
| 必填 | `detect_gender_input` | `COMBO` | 下拉选项 |
| 必填 | `detect_gender_source` | `COMBO` | 下拉选项 |
| 必填 | `input_faces_index` | `STRING` | 文本 |
| 必填 | `input_faces_order` | `COMBO` | 下拉选项 |
| 必填 | `restore_swapped_only` | `BOOLEAN` | 布尔值 |
| 必填 | `source_faces_index` | `STRING` | 文本 |
| 必填 | `source_faces_order` | `COMBO` | 下拉选项 |
| 输出 1 | `OPTIONS` | `OPTIONS` | — |

<a name="node-13"></a>

### ReActor 🌌 Set Face Swap Weight

工作流标识 `ReActorSetWeight`　·　菜单 `🌌 ReActor`

```mermaid
flowchart LR
    N["ReActor   Set Face Swap Weight"]
    A["faceswap_weight · COMBO<br/>input_image · IMAGE"] -->|必填| N
    B["face_model · FACE_MODEL<br/>source_image · IMAGE"] -->|可选| N
    N -->|输出| Z["INPUT_IMAGE · IMAGE<br/>FACE_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `faceswap_weight` | `COMBO` | 下拉选项 |
| 必填 | `input_image` | `IMAGE` | 图像批次 |
| 可选 | `face_model` | `FACE_MODEL` | — |
| 可选 | `source_image` | `IMAGE` | 图像批次 |
| 输出 1 | `INPUT_IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `FACE_MODEL` | `FACE_MODEL` | — |

可作为工作流执行终点。

<a name="node-14"></a>

### Restore Face Advanced 🌌 ReActor

工作流标识 `ReActorRestoreFaceAdvanced`　·　菜单 `🌌 ReActor`

```mermaid
flowchart LR
    N["Restore Face Advanced   ReActor"]
    A["codeformer_weight · FLOAT<br/>face_selection · COMBO<br/>facedetection · COMBO<br/>image · IMAGE<br/>另有 2 项"] -->|必填| N
    B["reverse_order · BOOLEAN<br/>sort_by · COMBO<br/>take_count · INT<br/>take_start · INT"] -->|可选| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `codeformer_weight` | `FLOAT` | 0.0 ～ 1 |
| 必填 | `face_selection` | `COMBO` | 下拉选项 |
| 必填 | `facedetection` | `COMBO` | 下拉选项 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `visibility` | `FLOAT` | 0.0 ～ 1 |
| 可选 | `reverse_order` | `BOOLEAN` | 布尔值 |
| 可选 | `sort_by` | `COMBO` | 下拉选项 |
| 可选 | `take_count` | `INT` | 1 ～ 100 |
| 可选 | `take_start` | `INT` | 0 ～ 100 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-15"></a>

### Restore Face 🌌 ReActor

工作流标识 `ReActorRestoreFace`　·　菜单 `🌌 ReActor`

```mermaid
flowchart LR
    N["Restore Face   ReActor"]
    A["codeformer_weight · FLOAT<br/>facedetection · COMBO<br/>image · IMAGE<br/>model · COMBO<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `codeformer_weight` | `FLOAT` | 0.0 ～ 1 |
| 必填 | `facedetection` | `COMBO` | 下拉选项 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `visibility` | `FLOAT` | 0.0 ～ 1 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-16"></a>

### Save Face Model 🌌 ReActor

工作流标识 `ReActorSaveFaceModel`　·　菜单 `🌌 ReActor`

```mermaid
flowchart LR
    N["Save Face Model   ReActor"]
    A["face_model_name · STRING<br/>save_mode · BOOLEAN<br/>select_face_index · INT"] -->|必填| N
    B["face_model · FACE_MODEL<br/>image · IMAGE"] -->|可选| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `face_model_name` | `STRING` | 文本 |
| 必填 | `save_mode` | `BOOLEAN` | 布尔值 |
| 必填 | `select_face_index` | `INT` | 整数 |
| 可选 | `face_model` | `FACE_MODEL` | — |
| 可选 | `image` | `IMAGE` | 图像批次 |

可作为工作流执行终点。

<a name="node-17"></a>

### Unload ReActor Models 🌌 ReActor

工作流标识 `ReActorUnload`　·　菜单 `🌌 ReActor`

```mermaid
flowchart LR
    N["Unload ReActor Models   ReActor"]
    A["trigger · IMAGE"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `trigger` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)
