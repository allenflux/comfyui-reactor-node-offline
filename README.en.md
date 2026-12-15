# ReActor

[简体中文](README.md) · English

## About

Build reusable face models from reference portraits, swap or restore selected faces, and compare the result with the reference.

**Features**

- Build and save a face model from several references
- Choose source and target faces by index
- Read face similarity as a score or text

<details>
<summary>Supported options for common parameters</summary>

- [Build Blended Face Model 🌌 ReActor](docs-en/ports-01.md#node-1) · `compute_method`  
  `Mean` · `Median` · `Mode`

</details>

<a name="catalog"></a>

[Browse all 17 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Swap a selected face and check similarity</summary>

1. Load the reference portrait.
2. Build a face model.
3. Swap the selected target face.
4. Check similarity against the reference.

Nodes · [Build Blended Face Model 🌌 ReActor](docs-en/ports-01.md#node-1) · [ReActor 🌌 Fast Face Swap](docs-en/ports-01.md#node-9) · [Face Similarity 🌌 ReActor](docs-en/ports-01.md#node-4)

![Swap a selected face and check similarity (Chinese diagram)](docs-cn/art/workflow.svg)

![Build Blended Face Model 🌌 ReActor wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Duplicate a single image</summary>

Create a batch of repeated images from one solid frame with `count` set to `2`.

Example node · [Image Dublicator (List) 🌌 ReActor](docs-en/ports-01.md#node-5)

![Duplicate a single image](docs-cn/art/node-005.svg)

</details>

## ComfyUI workflow

[Duplicate a single image · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/081-reactor-duplicate.json)

The preview should measure `64 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-reactor-node-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `ReActor 🌌 Fast Face Swap`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
