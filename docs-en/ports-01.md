# ReActor · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `ReActorBuildFaceModel` · Menu `🌌 ReActor`

![Build Blended Face Model 🌌 ReActor · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `compute_method` | `COMBO` | Dropdown |
| Required | `face_model_name` | `STRING` | Text |
| Required | `save_mode` | `BOOLEAN` | Boolean |
| Required | `send_only` | `BOOLEAN` | Boolean |
| Optional | `face_models` | `FACE_MODEL` | — |
| Optional | `images` | `IMAGE` | Image batch |
| Output 1 | `FACE_MODEL` | `FACE_MODEL` | — |

This node can serve as a workflow output.

<a name="node-2"></a>

### Convert RGBA to RGB 🌌 ReActor

Workflow ID `ImageRGBA2RGB` · Menu `🌌 ReActor`

![Convert RGBA to RGB 🌌 ReActor · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-3"></a>

### DLSS5 Frame Enhancer 🌌 ReActor

Workflow ID `DLSS5FrameEnhancer` · Menu `🌌 ReActor`

![DLSS5 Frame Enhancer 🌌 ReActor · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `auto_mask` | `BOOLEAN` | Boolean |
| Required | `color_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `face_skin_protection` | `FLOAT` | 0.0 to 1.0 |
| Required | `grain_preservation` | `FLOAT` | 0.0 to 1.0 |
| Required | `image` | `IMAGE` | Image batch |
| Required | `intensity` | `FLOAT` | 0.0 to 2.0 |
| Required | `local_structure` | `FLOAT` | 0.0 to 2.0 |
| Required | `local_tone` | `FLOAT` | 0.0 to 2.0 |
| Required | `nr_passes` | `INT` | 1 to 4 |
| Required | `skin_structure` | `FLOAT` | -1.0 to 2.0 |
| Required | `style` | `COMBO` | Dropdown |
| Required | `tone_preservation` | `FLOAT` | 0.0 to 1.0 |
| Optional | `mask` | `MASK` | Mask |
| Output 1 | `enhanced_image` | `IMAGE` | Image batch |

<a name="node-4"></a>

### Face Similarity 🌌 ReActor

Workflow ID `ReActorFaceSimilarity` · Menu `🌌 ReActor`

![Face Similarity 🌌 ReActor · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image1` | `IMAGE` | Image batch |
| Required | `image2` | `IMAGE` | Image batch |
| Output 1 | `similarity_float` | `FLOAT` | Float |
| Output 2 | `similarity_text` | `STRING` | Text |

<a name="node-5"></a>

### Image Dublicator (List) 🌌 ReActor

Workflow ID `ReActorImageDublicator` · Menu `🌌 ReActor`

![Image Dublicator (List) 🌌 ReActor · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `count` | `INT` | Integer |
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `IMAGES` | `IMAGE` | List |

<a name="node-6"></a>

### Load Face Model 🌌 ReActor

Workflow ID `ReActorLoadFaceModel` · Menu `🌌 ReActor`

![Load Face Model 🌌 ReActor · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `face_model` | `COMBO` | Dropdown |
| Output 1 | `FACE_MODEL` | `FACE_MODEL` | — |
| Output 2 | `FACE_MODEL_NAME` | `STRING` | Text |

<a name="node-7"></a>

### Make Face Model Batch 🌌 ReActor

Workflow ID `ReActorMakeFaceModelBatch` · Menu `🌌 ReActor`

![Make Face Model Batch 🌌 ReActor · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `face_model1` | `FACE_MODEL` | — |
| Optional | `face_model10` | `FACE_MODEL` | — |
| Optional | `face_model2` | `FACE_MODEL` | — |
| Optional | `face_model3` | `FACE_MODEL` | — |
| Optional | `face_model4` | `FACE_MODEL` | — |
| Optional | `face_model5` | `FACE_MODEL` | — |
| Optional | `face_model6` | `FACE_MODEL` | — |
| Optional | `face_model7` | `FACE_MODEL` | — |
| Optional | `face_model8` | `FACE_MODEL` | — |
| Optional | `face_model9` | `FACE_MODEL` | — |
| Output 1 | `FACE_MODELS` | `FACE_MODEL` | — |

<a name="node-8"></a>

### ReActor 🌌 Face Booster

Workflow ID `ReActorFaceBoost` · Menu `🌌 ReActor`

![ReActor 🌌 Face Booster · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `boost_model` | `COMBO` | Dropdown |
| Required | `codeformer_weight` | `FLOAT` | 0.0 to 1 |
| Required | `enabled` | `BOOLEAN` | Boolean |
| Required | `interpolation` | `COMBO` | `Nearest` / `Bilinear` / `Bicubic` / `Lanczos` |
| Required | `restore_with_main_after` | `BOOLEAN` | Boolean |
| Required | `visibility` | `FLOAT` | 0.1 to 1 |
| Output 1 | `FACE_BOOST` | `FACE_BOOST` | — |

<a name="node-9"></a>

### ReActor 🌌 Fast Face Swap

Workflow ID `ReActorFaceSwap` · Menu `🌌 ReActor`

![ReActor 🌌 Fast Face Swap · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `codeformer_weight` | `FLOAT` | 0.0 to 1 |
| Required | `console_log_level` | `COMBO` | Dropdown |
| Required | `detect_gender_input` | `COMBO` | Dropdown |
| Required | `detect_gender_source` | `COMBO` | Dropdown |
| Required | `enabled` | `BOOLEAN` | Boolean |
| Required | `face_restore_model` | `COMBO` | Dropdown |
| Required | `face_restore_visibility` | `FLOAT` | 0.1 to 1 |
| Required | `facedetection` | `COMBO` | Dropdown |
| Required | `input_faces_index` | `STRING` | Text |
| Required | `input_image` | `IMAGE` | Image batch |
| Required | `source_faces_index` | `STRING` | Text |
| Required | `swap_model` | `COMBO` | Dropdown |
| Optional | `face_boost` | `FACE_BOOST` | — |
| Optional | `face_model` | `FACE_MODEL` | — |
| Optional | `source_image` | `IMAGE` | Image batch |
| Output 1 | `SWAPPED_IMAGE` | `IMAGE` | Image batch |
| Output 2 | `FACE_MODEL` | `FACE_MODEL` | — |
| Output 3 | `ORIGINAL_IMAGE` | `IMAGE` | Image batch |

<a name="node-10"></a>

### ReActor 🌌 Fast Face Swap \[OPTIONS\]

Workflow ID `ReActorFaceSwapOpt` · Menu `🌌 ReActor`

![ReActor 🌌 Fast Face Swap (OPTIONS) · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `codeformer_weight` | `FLOAT` | 0.0 to 1 |
| Required | `enabled` | `BOOLEAN` | Boolean |
| Required | `face_restore_model` | `COMBO` | Dropdown |
| Required | `face_restore_visibility` | `FLOAT` | 0.1 to 1 |
| Required | `facedetection` | `COMBO` | Dropdown |
| Required | `input_image` | `IMAGE` | Image batch |
| Required | `swap_model` | `COMBO` | Dropdown |
| Optional | `face_boost` | `FACE_BOOST` | — |
| Optional | `face_model` | `FACE_MODEL` | — |
| Optional | `options` | `OPTIONS` | — |
| Optional | `source_image` | `IMAGE` | Image batch |
| Output 1 | `SWAPPED_IMAGE` | `IMAGE` | Image batch |
| Output 2 | `FACE_MODEL` | `FACE_MODEL` | — |
| Output 3 | `ORIGINAL_IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Next](ports-02.md)
