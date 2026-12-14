# ReActor · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Build Blended Face Model 🌌 ReActor](#node-1) | `ReActorBuildFaceModel` | 4 / 2 | `FACE_MODEL` |
| [Convert RGBA to RGB 🌌 ReActor](#node-2) | `ImageRGBA2RGB` | 1 / 0 | `IMAGE` |
| [DLSS5 Frame Enhancer 🌌 ReActor](#node-3) | `DLSS5FrameEnhancer` | 12 / 1 | `IMAGE` |
| [Face Similarity 🌌 ReActor](#node-4) | `ReActorFaceSimilarity` | 2 / 0 | `FLOAT` · `STRING` |
| [Image Dublicator (List) 🌌 ReActor](#node-5) | `ReActorImageDublicator` | 2 / 0 | `IMAGE` |
| [Load Face Model 🌌 ReActor](#node-6) | `ReActorLoadFaceModel` | 1 / 0 | `FACE_MODEL` · `STRING` |
| [Make Face Model Batch 🌌 ReActor](#node-7) | `ReActorMakeFaceModelBatch` | 1 / 9 | `FACE_MODEL` |
| [ReActor 🌌 Face Booster](#node-8) | `ReActorFaceBoost` | 6 / 0 | `FACE_BOOST` |
| [ReActor 🌌 Fast Face Swap](#node-9) | `ReActorFaceSwap` | 12 / 3 | `IMAGE` · `FACE_MODEL` |
| [ReActor 🌌 Fast Face Swap \[OPTIONS\]](#node-10) | `ReActorFaceSwapOpt` | 7 / 4 | `IMAGE` · `FACE_MODEL` |

<a name="node-1"></a>

### Build Blended Face Model 🌌 ReActor

工作流标识 `ReActorBuildFaceModel`　·　菜单 `🌌 ReActor`

![Build Blended Face Model 🌌 ReActor · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `compute_method` | `COMBO` | 下拉选项 |
| 必填 | `face_model_name` | `STRING` | 文本 |
| 必填 | `save_mode` | `BOOLEAN` | 布尔值 |
| 必填 | `send_only` | `BOOLEAN` | 布尔值 |
| 可选 | `face_models` | `FACE_MODEL` | — |
| 可选 | `images` | `IMAGE` | 图像批次 |
| 输出 1 | `FACE_MODEL` | `FACE_MODEL` | — |

可作为工作流执行终点。

<a name="node-2"></a>

### Convert RGBA to RGB 🌌 ReActor

工作流标识 `ImageRGBA2RGB`　·　菜单 `🌌 ReActor`

![Convert RGBA to RGB 🌌 ReActor · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### DLSS5 Frame Enhancer 🌌 ReActor

工作流标识 `DLSS5FrameEnhancer`　·　菜单 `🌌 ReActor`

![DLSS5 Frame Enhancer 🌌 ReActor · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `auto_mask` | `BOOLEAN` | 布尔值 |
| 必填 | `color_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `face_skin_protection` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `grain_preservation` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `intensity` | `FLOAT` | 0.0 ～ 2.0 |
| 必填 | `local_structure` | `FLOAT` | 0.0 ～ 2.0 |
| 必填 | `local_tone` | `FLOAT` | 0.0 ～ 2.0 |
| 必填 | `nr_passes` | `INT` | 1 ～ 4 |
| 必填 | `skin_structure` | `FLOAT` | -1.0 ～ 2.0 |
| 必填 | `style` | `COMBO` | 下拉选项 |
| 必填 | `tone_preservation` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `enhanced_image` | `IMAGE` | 图像批次 |

<a name="node-4"></a>

### Face Similarity 🌌 ReActor

工作流标识 `ReActorFaceSimilarity`　·　菜单 `🌌 ReActor`

![Face Similarity 🌌 ReActor · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image1` | `IMAGE` | 图像批次 |
| 必填 | `image2` | `IMAGE` | 图像批次 |
| 输出 1 | `similarity_float` | `FLOAT` | 浮点数 |
| 输出 2 | `similarity_text` | `STRING` | 文本 |

<a name="node-5"></a>

### Image Dublicator (List) 🌌 ReActor

工作流标识 `ReActorImageDublicator`　·　菜单 `🌌 ReActor`

![Image Dublicator (List) 🌌 ReActor · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `count` | `INT` | 整数 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGES` | `IMAGE` | 列表 |

<a name="node-6"></a>

### Load Face Model 🌌 ReActor

工作流标识 `ReActorLoadFaceModel`　·　菜单 `🌌 ReActor`

![Load Face Model 🌌 ReActor · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `face_model` | `COMBO` | 下拉选项 |
| 输出 1 | `FACE_MODEL` | `FACE_MODEL` | — |
| 输出 2 | `FACE_MODEL_NAME` | `STRING` | 文本 |

<a name="node-7"></a>

### Make Face Model Batch 🌌 ReActor

工作流标识 `ReActorMakeFaceModelBatch`　·　菜单 `🌌 ReActor`

![Make Face Model Batch 🌌 ReActor · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `face_model1` | `FACE_MODEL` | — |
| 可选 | `face_model10` | `FACE_MODEL` | — |
| 可选 | `face_model2` | `FACE_MODEL` | — |
| 可选 | `face_model3` | `FACE_MODEL` | — |
| 可选 | `face_model4` | `FACE_MODEL` | — |
| 可选 | `face_model5` | `FACE_MODEL` | — |
| 可选 | `face_model6` | `FACE_MODEL` | — |
| 可选 | `face_model7` | `FACE_MODEL` | — |
| 可选 | `face_model8` | `FACE_MODEL` | — |
| 可选 | `face_model9` | `FACE_MODEL` | — |
| 输出 1 | `FACE_MODELS` | `FACE_MODEL` | — |

<a name="node-8"></a>

### ReActor 🌌 Face Booster

工作流标识 `ReActorFaceBoost`　·　菜单 `🌌 ReActor`

![ReActor 🌌 Face Booster · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boost_model` | `COMBO` | 下拉选项 |
| 必填 | `codeformer_weight` | `FLOAT` | 0.0 ～ 1 |
| 必填 | `enabled` | `BOOLEAN` | 布尔值 |
| 必填 | `interpolation` | `COMBO` | `Nearest` / `Bilinear` / `Bicubic` / `Lanczos` |
| 必填 | `restore_with_main_after` | `BOOLEAN` | 布尔值 |
| 必填 | `visibility` | `FLOAT` | 0.1 ～ 1 |
| 输出 1 | `FACE_BOOST` | `FACE_BOOST` | — |

<a name="node-9"></a>

### ReActor 🌌 Fast Face Swap

工作流标识 `ReActorFaceSwap`　·　菜单 `🌌 ReActor`

![ReActor 🌌 Fast Face Swap · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `codeformer_weight` | `FLOAT` | 0.0 ～ 1 |
| 必填 | `console_log_level` | `COMBO` | 下拉选项 |
| 必填 | `detect_gender_input` | `COMBO` | 下拉选项 |
| 必填 | `detect_gender_source` | `COMBO` | 下拉选项 |
| 必填 | `enabled` | `BOOLEAN` | 布尔值 |
| 必填 | `face_restore_model` | `COMBO` | 下拉选项 |
| 必填 | `face_restore_visibility` | `FLOAT` | 0.1 ～ 1 |
| 必填 | `facedetection` | `COMBO` | 下拉选项 |
| 必填 | `input_faces_index` | `STRING` | 文本 |
| 必填 | `input_image` | `IMAGE` | 图像批次 |
| 必填 | `source_faces_index` | `STRING` | 文本 |
| 必填 | `swap_model` | `COMBO` | 下拉选项 |
| 可选 | `face_boost` | `FACE_BOOST` | — |
| 可选 | `face_model` | `FACE_MODEL` | — |
| 可选 | `source_image` | `IMAGE` | 图像批次 |
| 输出 1 | `SWAPPED_IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `FACE_MODEL` | `FACE_MODEL` | — |
| 输出 3 | `ORIGINAL_IMAGE` | `IMAGE` | 图像批次 |

<a name="node-10"></a>

### ReActor 🌌 Fast Face Swap \[OPTIONS\]

工作流标识 `ReActorFaceSwapOpt`　·　菜单 `🌌 ReActor`

![ReActor 🌌 Fast Face Swap (OPTIONS) · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `codeformer_weight` | `FLOAT` | 0.0 ～ 1 |
| 必填 | `enabled` | `BOOLEAN` | 布尔值 |
| 必填 | `face_restore_model` | `COMBO` | 下拉选项 |
| 必填 | `face_restore_visibility` | `FLOAT` | 0.1 ～ 1 |
| 必填 | `facedetection` | `COMBO` | 下拉选项 |
| 必填 | `input_image` | `IMAGE` | 图像批次 |
| 必填 | `swap_model` | `COMBO` | 下拉选项 |
| 可选 | `face_boost` | `FACE_BOOST` | — |
| 可选 | `face_model` | `FACE_MODEL` | — |
| 可选 | `options` | `OPTIONS` | — |
| 可选 | `source_image` | `IMAGE` | 图像批次 |
| 输出 1 | `SWAPPED_IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `FACE_MODEL` | `FACE_MODEL` | — |
| 输出 3 | `ORIGINAL_IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
