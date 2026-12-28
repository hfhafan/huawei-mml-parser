# Huawei MML Parser

Windows app that turns Huawei MML output (MAE task results and MML logs) into clean tables: one file per command, with SITE_ID, date and NE name in
every row.

> The source code is private. This page shows what the app does and how it works.

![Main window](docs/parse.png)

## The problem it solves

An MML task over thousands of NEs gives one long text file: every NE, every command and every error mixed together. To use it, someone has to pull each
command apart, line up the columns and find out which NEs failed.

## What it does

- Reads many files at once: `.txt`, `.log`, `.zip`, or a whole folder
- One table per command, as `.txt` and, when chosen, `.xlsx`
- One result for all files, or one folder per file to compare before and after
- Collects the failed NEs, ready to search and copy for a rerun
- Takes only the commands you name, for example `LST CELL, LST NR*`
- Keeps earlier results instead of overwriting them
- Works on your own PC: the MML files are not sent anywhere

## Version 4.0 against 3.1

Version 4.0 has a new parser written in Rust. The output files are the same as those of 3.1, byte for byte.

| MML file | 3.1: time, memory | 4.0: time, memory |
| --- | --- | --- |
| 4G, 58 MB | 9.7 s, 321 MB | **0.7 s, 14 MB** |
| 5G, 196 MB | 70 s, 908 MB | **2.0 s, 18 MB** |
| 5G, 2.13 GB | not measured | **22 s, 33 MB** |
| Installer | 20.4 MB | **13.6 MB** |

Measured on one laptop (AMD Ryzen 7 5700U, 32 GB) with text output. Memory is the highest amount the parser itself used, without the window.

![Settings](docs/settings.png)

## How it works

```mermaid
flowchart LR
    A[MML text files, ZIP or folder] --> B[Read command by command]
    B --> C[One table per command]
    B --> D[Failed NE list]
    E[Site list] --> C
    C --> F[TXT and Excel]
```

## Status

Version 4.0 is out: **[Download Huawei MML Parser](https://drive.google.com/drive/folders/1odvr5y3vjop8uLqyiTMMma6X9Z547Jxv)** (installer, no Python needed). The pictures show this version.

## Built with

Rust for the parser, Python and Tkinter for the window.

## Licence

All rights reserved. This is not open source: the source code is private, and the app and this page are not free to copy. See [LICENSE](LICENSE).

Huawei is a trademark of its owner. This app is not made or approved by Huawei.

## Author

**Hadi Fauzan Hanif**, RF and network optimisation tools
- Portfolio: [hadproject.my.id](https://hadproject.my.id)
- Email: [hadifauzanhanif@gmail.com](mailto:hadifauzanhanif@gmail.com)
- LinkedIn: [Hadi Fauzan Hanif](https://www.linkedin.com/in/hadi-fauzan-hanif-0b407b174/)
- Coffee: [saweria.co/HDfauzan](https://saweria.co/HDfauzan)
