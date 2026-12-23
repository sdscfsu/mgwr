# MGWR 4.0

Multiscale GWR in a web portal on your own computer, on the CPU with
[`mgwr`](https://github.com/pysal/mgwr) or on the GPU with GPU-MGWR. It runs every model of MGWR
3.0: GWR or MGWR; Gaussian, Poisson (with an offset) or binomial; adaptive bisquare or fixed
Gaussian kernel; projected or great-circle distances; golden section, interval search or a given
bandwidth; AICc, AIC, BIC or CV.

> **Pre-release.** MGWR 4.0 is under the BSD 3-Clause licence: you may use, change and share it, as
> long as you keep the copyright notice and the licence text. See [LICENSE](LICENSE) and
> [AUTHORS](AUTHORS). Versions up to `b1.20261222.210838.676` were for the members of the group and
> carry no licence: please share a newer one.

This repository holds the releases only; the source code is not public yet.

## Download

Click the file for your computer in the newest version's row; no GitHub account is needed. Each
version's **release page** has all of its files, including the Python, C++ and R packages, and its
installation notes.

**Newest version: [b1.20261222.225958.699](https://github.com/sdscfsu/mgwr/releases/tag/b1.20261222.225958.699)**, published 2026-12-23.

| Version | Published | Windows | Linux | macOS | Everything |
|---|---|---|---|---|---|
| **b1.20261222.225958.699** (newest) | 2026-12-23 | [Download (.zip, 543 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261222.225958.699/mgwr-app-b1.20261222.225958.699-windows-x64.zip) | [Download (.tar.gz, 614 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261222.225958.699/mgwr-app-b1.20261222.225958.699-linux-x64.tar.gz) | [Download (.tar.gz, 134 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261222.225958.699/mgwr-app-b1.20261222.225958.699-macos-arm64.tar.gz) | [Release page](https://github.com/sdscfsu/mgwr/releases/tag/b1.20261222.225958.699) |
| b1.20261222.210838.676 | 2026-12-23 | [Download (.zip, 543 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261222.210838.676/mgwr-app-b1.20261222.210838.676-windows-x64.zip) | [Download (.tar.gz, 614 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261222.210838.676/mgwr-app-b1.20261222.210838.676-linux-x64.tar.gz) | [Download (.tar.gz, 134 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261222.210838.676/mgwr-app-b1.20261222.210838.676-macos-arm64.tar.gz) | [Release page](https://github.com/sdscfsu/mgwr/releases/tag/b1.20261222.210838.676) |
| b1.20261221.204841.655 | 2026-12-22 | [Download (.zip, 551 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261221.204841.655/mgwr-app-b1.20261221.204841.655-windows-x64.zip) | [Download (.tar.gz, 614 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261221.204841.655/mgwr-app-b1.20261221.204841.655-linux-x64.tar.gz) | [Download (.tar.gz, 134 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261221.204841.655/mgwr-app-b1.20261221.204841.655-macos-arm64.tar.gz) | [Release page](https://github.com/sdscfsu/mgwr/releases/tag/b1.20261221.204841.655) |
| b1.20261201.233625.498 | 2026-12-02 | [Download (.zip, 531 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261201.233625.498/mgwr-app-b1.20261201.233625.498-windows-x64.zip) | [Download (.tar.gz, 570 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261201.233625.498/mgwr-app-b1.20261201.233625.498-linux-x64.tar.gz) | [Download (.tar.gz, 119 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261201.233625.498/mgwr-app-b1.20261201.233625.498-macos-arm64.tar.gz) | [Release page](https://github.com/sdscfsu/mgwr/releases/tag/b1.20261201.233625.498) |
| b1.20261201.155323.490 | 2026-12-02 | [Download (.zip, 531 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261201.155323.490/mgwr-app-b1.20261201.155323.490-windows-x64.zip) | [Download (.tar.gz, 570 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261201.155323.490/mgwr-app-b1.20261201.155323.490-linux-x64.tar.gz) | [Download (.tar.gz, 118 MB)](https://github.com/sdscfsu/mgwr/releases/download/b1.20261201.155323.490/mgwr-app-b1.20261201.155323.490-macos-arm64.tar.gz) | [Release page](https://github.com/sdscfsu/mgwr/releases/tag/b1.20261201.155323.490) |

## Run

| Your computer | File | Unpack, then run |
|---|---|---|
| Windows 10 or 11, x64 | `mgwr-app-<version>-windows-x64.zip` | right-click → *Extract All*, then double-click `mgwr-app.exe` |
| Linux x64 (Ubuntu 22.04 or newer) | `mgwr-app-<version>-linux-x64.tar.gz` | `tar -xzf mgwr-app-*.tar.gz && ./mgwr-app` |
| macOS 14 or newer, Apple Silicon | `mgwr-app-<version>-macos-arm64.tar.gz` | double-click to unpack, then see *macOS* below |

On Windows the archive holds two files, `mgwr-app.exe` and `mgwr-app.data`. Keep them in the same folder
until the app has started once; after that the data file is not needed. (Releases up to `b1.20261221.204841.655`
have no data file.) On Linux and macOS the archive holds one file. The first start unpacks the program,
which takes about a minute on Windows. Keep `mgwr-app`: you start the app from it every time. Releases up to `b1.20261201.233625.498` were a folder instead: start the
`mgwr-app` inside it, and keep the folder whole. If a Mac says *Failed to load Python shared library*,
its copy of that folder is damaged: download the newest version.

Nothing is installed. The program opens the portal in your browser at `http://127.0.0.1:8765`;
stop it with **Quit** in the portal's header.

### A GPU is optional

| Your computer | What you need |
|---|---|
| Mac with Apple Silicon (M1 or newer) | nothing: Metal is part of macOS |
| Windows with an NVIDIA GPU | the NVIDIA driver 527.41 or newer |
| Linux with an NVIDIA GPU | the NVIDIA driver 525.60 or newer |
| no NVIDIA GPU, or an Intel Mac | nothing: the CPU engine works, the GPU engine shows "unavailable" |

The CUDA Toolkit is never needed: the CUDA runtime and cuBLAS are inside the program.

### If your computer refuses to open it

The builds are not yet code-signed (Windows) or notarized (macOS), so the operating system may
warn you. On a computer you manage yourself:

- **Windows**: at "Windows protected your PC", click *More info*, then *Run anyway*. If Smart App
  Control blocks the program or its GPU library, turn it off under *Windows Security → App & browser
  control → Smart App Control settings* (on an up-to-date Windows 11 it can be turned back on).
- **macOS**: in Terminal, in the folder where you unpacked it, run
  `xattr -d com.apple.quarantine mgwr-app`, then `./mgwr-app`. No admin rights needed.
- **Linux**: nothing to do.

On a computer that your institution manages, its IT policy decides; please do not work around it.

## The packages

Each version also has the GPU-MGWR packages for Python (`mgwr_gpu-…whl`), C++ (`mgwr_gpu-…`) and
R (`mgwrgpu_…`) for each platform, and `georgia.csv` to check an installation. Its release page
says how to install and test them. The packages are under the BSD 3-Clause licence too, and carry their
own licence and authors files.

## Licence

BSD 3-Clause. In the program, **Developer → Licence and authors** shows the licence, the authors and the
licences of the other software inside.

---

*This page is rewritten automatically each time a version is published.*
