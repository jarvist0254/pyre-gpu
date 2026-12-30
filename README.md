<!-- jeh-hero -->
<div align="center">

# ⚡ PyRe GPU by JE Horizon

**Durable Windows Python Workload Planner & Supervisor — CPU Concurrency · RAM/VRAM Budgets · Exclusive NVIDIA CUDA Reservation**

[![Open in Microsoft Store](https://img.shields.io/badge/🪟_Open_in_Microsoft_Store-Launch_Store_App-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9MZPG0LSZS31?launch=true&mode=full)
[![Direct Store Installer](https://img.shields.io/badge/Get_from_Microsoft-Direct_Store_Installer-005A9E?style=for-the-badge&logo=microsoft&logoColor=white)](https://get.microsoft.com/installer/download/9MZPG0LSZS31)
[![Product Page](https://img.shields.io/badge/JE_Horizon-jehorizon.com%2Fpyre-0ea5e9?style=for-the-badge)](https://jehorizon.com/pyre/)
[![User Guide](https://img.shields.io/badge/Guide-jehorizon.com%2Fhelp%2Fpyre-10b981?style=for-the-badge)](https://jehorizon.com/help/pyre/)
![CUDA](https://img.shields.io/badge/Backend-CPython_3.10--3.13_%7C_NVIDIA_CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
[![Discord](https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/PtuHZDv5ju)

[**🪟 Open in Microsoft Store App**](https://apps.microsoft.com/detail/9MZPG0LSZS31?launch=true&mode=full) · [**⚡ Direct Store Launcher**](https://get.microsoft.com/installer/download/9MZPG0LSZS31) · [**Store Web Listing (`9MZPG0LSZS31`)**](https://apps.microsoft.com/detail/9MZPG0LSZS31) · [**Installation**](docs/installation.md) · [**Compatibility**](docs/compatibility.md) · [**Measured Benchmarks**](docs/benchmarks.md) · [**Support**](SUPPORT.md)

</div>

> **Quick Open on Windows:** Click **[🪟 Open in Microsoft Store App](https://apps.microsoft.com/detail/9MZPG0LSZS31?launch=true&mode=full)** to launch Microsoft Store directly, or run `Start-Process "ms-windows-store://pdp/?ProductId=9MZPG0LSZS31"` (`winget install --id 9MZPG0LSZS31 --source msstore`).

```mermaid
flowchart LR
    SCRIPT["Python Workload (CPython 3.10–3.13)"] --> GUARD["Resource Admission (RAM / Commit / VRAM / Disk / Thermal)"]
    GUARD -->|"CPU Lane"| CPU["Concurrent Admitted CPU Execution"]
    GUARD -->|"CUDA Lane"| GPU["Exclusive Per-GPU NVIDIA CUDA Reservation"]
    CPU --> REC["Durable Local Controller & Crash-Resilient Receipts"]
    GPU --> REC
```

---
<!-- /jeh-hero -->

# PyRe GPU by JE Horizon

PyRe plans and supervises Python workloads on CPU and NVIDIA CUDA in the current
packaged desktop. It does not convert arbitrary CPU code into GPU code.

**Community:** [Join the JE Horizon Discord][je-horizon-discord] for product questions and discussion.

[Download PyRe GPU from Microsoft Store](https://apps.microsoft.com/detail/9MZPG0LSZS31) · [Product details](https://jehorizon.com/pyre/) · [User guide](https://jehorizon.com/help/pyre/)

The Windows download is free. Check the Store listing and installed app for current requirements, trial limits and paid features. This repository contains public documentation and issue reporting only.

## Developer preview test history

These observations apply to the September 2026 preview. Protected Windows x64
CPython 3.10–3.13 installs, the PySide6 desktop, CPU concurrency, cancellation and
crash recovery passed on the test host. NVIDIA CUDA execution and output parity
passed on an RTX 5070 Ti. Intel XPU and AMD ROCm probes are reference paths for
future compatibility work; the current packaged desktop cannot schedule those
backends, and physical Intel and AMD hardware remains NOT_CHECKED.

## What PyRe does

- Queues scripts through a durable local controller and preserves job identities.
- Runs admitted CPU work concurrently and reserves each selected NVIDIA GPU
  for one active job at a time.
- Checks physical memory, commit, VRAM, disk and supported thermal observations.
- Shows actual backend selection, captured output, outcomes and receipts in a
  PySide6 desktop interface.
- Keeps admitted work running when the window disconnects, with recovery and
  cancellation evidence tracked by the controller.

See [installation](docs/installation.md), [compatibility](docs/compatibility.md)
and [support](SUPPORT.md). [Measured results](docs/benchmarks.md) identify the
workload, hardware, software and transfer-inclusive timings. They are not a
promise that all workloads become faster.

PyRe's compiled implementation raises the barrier to inspecting its core source.
It is not a guarantee against reverse engineering. Windows trust observations
and compatibility are specific to tested releases and environments.

Copyright JE Horizon. Application use is governed by the purchased license.

---

**More from JE Horizon:** [jehorizon.com](https://jehorizon.com) · [Hugging Face (`tjarvis91`)](https://huggingface.co/tjarvis91)

## Attribution

> Thomas D. Jarvis, JE Horizon LLC (https://jehorizon.com)

Credit applies to this public product documentation. See the repository license for applicable terms.

```bibtex
@misc{jarvis2026pyregpu,
  author = {Jarvis, Thomas D.},
  title = {{PyRe GPU by JE Horizon}},
  organization = {JE Horizon LLC},
  year = {2026},
  url = {https://github.com/jarvist0254/pyre-gpu}
}
```

Questions or feedback? [Join the JE Horizon Discord][je-horizon-discord].

[je-horizon-discord]: https://discord.gg/PtuHZDv5ju

<!-- jeh-ecosystem-nav -->
---

<div align="center">

### 🧭 Explore the JE Horizon Ecosystem & Open in Microsoft Store

| 🖥️ Multi-GPU & OS | 🪟 Microsoft Store Windows Apps *(Click `🪟 Open in Store` to Launch Store App)* | 🔬 Local-AI Research & Models |
|---|---|---|
| [**Pool Forge** *(Patent Pending)*](https://github.com/jarvist0254/poolforge) · [🪟 Open in Store](https://apps.microsoft.com/detail/9PD4M5KH2TQC?launch=true&mode=full) | [**Qovaryx**](https://jehorizon.com/qovaryx/) ([🪟 Open in Store](https://apps.microsoft.com/detail/9PM4GV91FGFC?launch=true&mode=full)) · [**PyRe GPU**](https://github.com/jarvist0254/pyre-gpu) ([🪟 Open in Store](https://apps.microsoft.com/detail/9MZPG0LSZS31?launch=true&mode=full)) | [**JE Horizon Research Hub**](https://github.com/jarvist0254/research) |
| [**Herizon Linux** *(Debian 13 + Offline AI)*](https://github.com/jarvist0254/herizon-linux) | [**OmniHorizon CRM**](https://github.com/jarvist0254/omnihorizon-crm) ([🪟 Open in Store](https://apps.microsoft.com/detail/9NJSG0QJ7WCF?launch=true&mode=full)) · [**ContractorDesk**](https://github.com/jarvist0254/contractordesk) ([🪟 Open in Store](https://apps.microsoft.com/detail/9NZQV4GSJTJH?launch=true&mode=full)) | [**Hugging Face (`tjarvis91`)**](https://huggingface.co/tjarvis91) |
| [**The Harness & J-Link** *(Patent Pending)*](https://github.com/jarvist0254/the-harness) | [**FilePerch**](https://github.com/jarvist0254/fileperch) ([🪟 Open in Store](https://apps.microsoft.com/detail/9NQXV7HD0MMX?launch=true&mode=full)) · [**CutoverCheck**](https://github.com/jarvist0254/cutovercheck) ([🪟 Open in Store](https://apps.microsoft.com/detail/9MWGM28H0KZC?launch=true&mode=full)) · [**RevLatch**](https://github.com/jarvist0254/revlatch) ([🪟 Open in Store](https://apps.microsoft.com/detail/9MTLXPDK0LLR?launch=true&mode=full)) · [**ScopeStamp**](https://github.com/jarvist0254/scopestamp) ([🪟 Open in Store](https://apps.microsoft.com/detail/9NGKPNG4KC03?launch=true&mode=full)) · [**Wittlet**](https://github.com/jarvist0254/wittlet) ([🪟 Open in Store](https://apps.microsoft.com/detail/9PD8F625136L?launch=true&mode=full)) | [**Qovaryx Archive (`Qovaryx`)**](https://huggingface.co/Qovaryx) · [**Portfolio**](https://jarvist0254.github.io) |

</div>
<!-- /jeh-ecosystem-nav -->
