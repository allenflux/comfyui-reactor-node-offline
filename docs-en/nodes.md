# ReActor · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### 🌌 ReActor

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Build Blended Face Model 🌌 ReActor](ports-01.md#node-1) | `ReActorBuildFaceModel` | 4 / 2 | `FACE_MODEL` |
| [Convert RGBA to RGB 🌌 ReActor](ports-01.md#node-2) | `ImageRGBA2RGB` | 1 / 0 | `IMAGE` |
| [DLSS5 Frame Enhancer 🌌 ReActor](ports-01.md#node-3) | `DLSS5FrameEnhancer` | 12 / 1 | `IMAGE` |
| [Face Similarity 🌌 ReActor](ports-01.md#node-4) | `ReActorFaceSimilarity` | 2 / 0 | `FLOAT` · `STRING` |
| [Image Dublicator (List) 🌌 ReActor](ports-01.md#node-5) | `ReActorImageDublicator` | 2 / 0 | `IMAGE` |
| [Load Face Model 🌌 ReActor](ports-01.md#node-6) | `ReActorLoadFaceModel` | 1 / 0 | `FACE_MODEL` · `STRING` |
| [Make Face Model Batch 🌌 ReActor](ports-01.md#node-7) | `ReActorMakeFaceModelBatch` | 1 / 9 | `FACE_MODEL` |
| [ReActor 🌌 Face Booster](ports-01.md#node-8) | `ReActorFaceBoost` | 6 / 0 | `FACE_BOOST` |
| [ReActor 🌌 Fast Face Swap](ports-01.md#node-9) | `ReActorFaceSwap` | 12 / 3 | `IMAGE` · `FACE_MODEL` |
| [ReActor 🌌 Fast Face Swap \[OPTIONS\]](ports-01.md#node-10) | `ReActorFaceSwapOpt` | 7 / 4 | `IMAGE` · `FACE_MODEL` |
| [ReActor 🌌 Masking Helper](ports-02.md#node-11) | `ReActorMaskHelper` | 17 / 1 | `IMAGE` · `MASK` |
| [ReActor 🌌 Options](ports-02.md#node-12) | `ReActorOptions` | 8 / 0 | `OPTIONS` |
| [ReActor 🌌 Set Face Swap Weight](ports-02.md#node-13) | `ReActorSetWeight` | 2 / 2 | `IMAGE` · `FACE_MODEL` |
| [Restore Face Advanced 🌌 ReActor](ports-02.md#node-14) | `ReActorRestoreFaceAdvanced` | 6 / 4 | `IMAGE` |
| [Restore Face 🌌 ReActor](ports-02.md#node-15) | `ReActorRestoreFace` | 5 / 0 | `IMAGE` |
| [Save Face Model 🌌 ReActor](ports-02.md#node-16) | `ReActorSaveFaceModel` | 3 / 2 | Output node |
| [Unload ReActor Models 🌌 ReActor](ports-02.md#node-17) | `ReActorUnload` | 1 / 0 | `IMAGE` |
