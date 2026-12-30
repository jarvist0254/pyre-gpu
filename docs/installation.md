<!-- jeh-ms-store -->
<div align="center">

[![Open in Microsoft Store](https://img.shields.io/badge/🪟_Open_in_Microsoft_Store-Launch_Store_App-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9MZPG0LSZS31?launch=true&mode=full)
[![Direct Store Installer](https://img.shields.io/badge/Get_from_Microsoft-Direct_Store_Installer-005A9E?style=for-the-badge&logo=microsoft&logoColor=white)](https://get.microsoft.com/installer/download/9MZPG0LSZS31)

[**🪟 Open in Microsoft Store App**](https://apps.microsoft.com/detail/9MZPG0LSZS31?launch=true&mode=full) · [**⚡ Direct Store Launcher (`.exe`)**](https://get.microsoft.com/installer/download/9MZPG0LSZS31) · [**Store Web Listing (`9MZPG0LSZS31`)**](https://apps.microsoft.com/detail/9MZPG0LSZS31)

</div>

> **Quick Launch on Windows 10/11:** Click **[🪟 Open in Microsoft Store App](https://apps.microsoft.com/detail/9MZPG0LSZS31?launch=true&mode=full)** above, or run in PowerShell / Windows Terminal:
> ```powershell
> Start-Process "ms-windows-store://pdp/?ProductId=9MZPG0LSZS31"
> # Or install directly via WinGet:
> winget install --id 9MZPG0LSZS31 --source msstore
> ```

---
<!-- /jeh-ms-store -->

# Install PyRe GPU on Windows

1. Open [PyRe GPU in Microsoft Store](https://apps.microsoft.com/detail/9MZPG0LSZS31) and check the system requirements for your PC.
2. Install the app through Microsoft Store. This repository does not distribute installers.
3. Open PyRe GPU and follow the [setup guide](https://jehorizon.com/help/pyre/) to try a small local Python script. Review the selected backend and output before running a larger job.

For installation problems, see [support](../SUPPORT.md). Keep Windows security protections enabled.

## Historical developer preview

The following notes describe the September 2026 preview package. They are not installation steps for the Microsoft Store edition.

The protected Windows package was tested with x86-64 CPython 3.10, 3.11, 3.12 and 3.13.
Python itself is a prerequisite. The installer checks the interpreter and
architecture before making a per-user installation; administrator access is not
part of the application installation.

The download includes the protected application wheels, base and GUI dependencies,
requirements, exact artifact hashes, an offline wheelhouse and third-party notices.
Follow the instructions supplied with the specific released package and compare
its SHA-256 with the value shown by the verified download flow.

Optional accelerator packages are separate from the base desktop installation.
Python package installation does not install GPU drivers or make unsupported
hardware compatible. Choose only a backend listed for the released application
and its documented interpreter and driver combination.

The desktop launcher uses the installed environment's `pythonw.exe`. This does
not transfer a signing identity to extension modules or guarantee that every
Windows security policy will accept a download. Do not disable normal protections
to install PyRe; report the exact warning and release version to support.
