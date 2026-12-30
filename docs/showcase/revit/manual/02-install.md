# 2. Installation

[Manual](README.md) · Previous: [Overview](01-overview.md) · Next: [License](03-license.md)

**Early access has ended:** the Revit add-in is not available for download at the moment. The installation steps — requirements, `Install.cmd`, the first start — are in [INSTALL.md](../INSTALL.md). For a local model on the GPU, also install the **NVIDIA CUDA Toolkit 13** ([how](../INSTALL.md#local-models-on-the-gpu-install-the-nvidia-cuda-toolkit-13)) — the add-in does not include NVIDIA's CUDA libraries. After installing:

1. Start Revit 2027 and open a model. If Revit asks whether to load the add-in, choose **Always Load**.
2. Open the pane with **Add-Ins → Coding Agent → kudos**.

![The Add-Ins tab with the Coding Agent panel](images/ribbon-addins.png)

Without a license the pane says **No valid license** — continue with [License](03-license.md).

> **Built with the SDK** — the add-in is an ordinary Revit add-in: an Autodesk application bundle with a `.addin` manifest. The SDK packages ship inside it as DLLs; nothing is installed system-wide.
