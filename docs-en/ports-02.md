# ReActor · Node reference

[Node index](nodes.md) · [Previous](ports-01.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [ReActor 🌌 Masking Helper](#node-11) | `ReActorMaskHelper` | 17 / 1 | `IMAGE` · `MASK` |
| [ReActor 🌌 Options](#node-12) | `ReActorOptions` | 8 / 0 | `OPTIONS` |
| [ReActor 🌌 Set Face Swap Weight](#node-13) | `ReActorSetWeight` | 2 / 2 | `IMAGE` · `FACE_MODEL` |
| [Restore Face Advanced 🌌 ReActor](#node-14) | `ReActorRestoreFaceAdvanced` | 6 / 4 | `IMAGE` |
| [Restore Face 🌌 ReActor](#node-15) | `ReActorRestoreFace` | 5 / 0 | `IMAGE` |
| [Save Face Model 🌌 ReActor](#node-16) | `ReActorSaveFaceModel` | 3 / 2 | Output node |
| [Unload ReActor Models 🌌 ReActor](#node-17) | `ReActorUnload` | 1 / 0 | `IMAGE` |

<a name="node-11"></a>

### ReActor 🌌 Masking Helper

Workflow ID `ReActorMaskHelper` · Menu `🌌 ReActor`

![ReActor 🌌 Masking Helper · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `bbox_crop_factor` | `FLOAT` | 1.0 to 100 |
| Required | `bbox_dilation` | `INT` | -512 to 512 |
| Required | `bbox_drop_size` | `INT` | 1 to 8192 |
| Required | `bbox_expansion` | `INT` | 0 to 1000 |
| Required | `bbox_model_name` | `COMBO` | Dropdown |
| Required | `bbox_threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `blur_radius` | `INT` | 0 to 48 |
| Required | `image` | `IMAGE` | Image batch |
| Required | `mask_hint_threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `mask_hint_use_negative` | `COMBO` | Dropdown |
| Required | `morphology_distance` | `INT` | 0 to 128 |
| Required | `morphology_operation` | `COMBO` | Dropdown |
| Required | `sam_dilation` | `INT` | -512 to 512 |
| Required | `sam_model_name` | `COMBO` | Dropdown |
| Required | `sam_threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `sigma_factor` | `FLOAT` | 0.01 to 3.0 |
| Required | `swapped_image` | `IMAGE` | Image batch |
| Optional | `mask_optional` | `MASK` | Mask |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `MASK_PREVIEW` | `IMAGE` | Image batch |
| Output 4 | `SWAPPED_FACE` | `IMAGE` | Image batch |

<a name="node-12"></a>

### ReActor 🌌 Options

Workflow ID `ReActorOptions` · Menu `🌌 ReActor`

![ReActor 🌌 Options · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `console_log_level` | `COMBO` | Dropdown |
| Required | `detect_gender_input` | `COMBO` | Dropdown |
| Required | `detect_gender_source` | `COMBO` | Dropdown |
| Required | `input_faces_index` | `STRING` | Text |
| Required | `input_faces_order` | `COMBO` | Dropdown |
| Required | `restore_swapped_only` | `BOOLEAN` | Boolean |
| Required | `source_faces_index` | `STRING` | Text |
| Required | `source_faces_order` | `COMBO` | Dropdown |
| Output 1 | `OPTIONS` | `OPTIONS` | — |

<a name="node-13"></a>

### ReActor 🌌 Set Face Swap Weight

Workflow ID `ReActorSetWeight` · Menu `🌌 ReActor`

![ReActor 🌌 Set Face Swap Weight · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `faceswap_weight` | `COMBO` | Dropdown |
| Required | `input_image` | `IMAGE` | Image batch |
| Optional | `face_model` | `FACE_MODEL` | — |
| Optional | `source_image` | `IMAGE` | Image batch |
| Output 1 | `INPUT_IMAGE` | `IMAGE` | Image batch |
| Output 2 | `FACE_MODEL` | `FACE_MODEL` | — |

This node can serve as a workflow output.

<a name="node-14"></a>

### Restore Face Advanced 🌌 ReActor

Workflow ID `ReActorRestoreFaceAdvanced` · Menu `🌌 ReActor`

![Restore Face Advanced 🌌 ReActor · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `codeformer_weight` | `FLOAT` | 0.0 to 1 |
| Required | `face_selection` | `COMBO` | Dropdown |
| Required | `facedetection` | `COMBO` | Dropdown |
| Required | `image` | `IMAGE` | Image batch |
| Required | `model` | `COMBO` | Dropdown |
| Required | `visibility` | `FLOAT` | 0.0 to 1 |
| Optional | `reverse_order` | `BOOLEAN` | Boolean |
| Optional | `sort_by` | `COMBO` | Dropdown |
| Optional | `take_count` | `INT` | 1 to 100 |
| Optional | `take_start` | `INT` | 0 to 100 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-15"></a>

### Restore Face 🌌 ReActor

Workflow ID `ReActorRestoreFace` · Menu `🌌 ReActor`

![Restore Face 🌌 ReActor · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `codeformer_weight` | `FLOAT` | 0.0 to 1 |
| Required | `facedetection` | `COMBO` | Dropdown |
| Required | `image` | `IMAGE` | Image batch |
| Required | `model` | `COMBO` | Dropdown |
| Required | `visibility` | `FLOAT` | 0.0 to 1 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-16"></a>

### Save Face Model 🌌 ReActor

Workflow ID `ReActorSaveFaceModel` · Menu `🌌 ReActor`

![Save Face Model 🌌 ReActor · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `face_model_name` | `STRING` | Text |
| Required | `save_mode` | `BOOLEAN` | Boolean |
| Required | `select_face_index` | `INT` | Integer |
| Optional | `face_model` | `FACE_MODEL` | — |
| Optional | `image` | `IMAGE` | Image batch |

This node can serve as a workflow output.

<a name="node-17"></a>

### Unload ReActor Models 🌌 ReActor

Workflow ID `ReActorUnload` · Menu `🌌 ReActor`

![Unload ReActor Models 🌌 ReActor · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `trigger` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-01.md)
