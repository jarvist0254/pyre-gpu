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
