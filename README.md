# belalquamar.com

<div align="center">

**A focused portfolio for embedded software, FPGA systems, and connected products.**

[![Live site](https://img.shields.io/badge/live-belalquamar.com-5eead4?style=for-the-badge&labelColor=07111f)](https://belalquamar.com)
[![GitHub Pages](https://img.shields.io/badge/host-GitHub_Pages-f3f6f5?style=for-the-badge&logo=github&logoColor=07111f)](https://pages.github.com/)
[![No build step](https://img.shields.io/badge/build-none-a7f3d0?style=for-the-badge&labelColor=07111f)](#architecture)

</div>

## Overview

This repository serves [belalquamar.com](https://belalquamar.com), the personal portfolio of **Belal Quamar**, an embedded software and FPGA engineer based in Toronto.

The site is intentionally lightweight: one dependency-free HTML document contains the responsive layout, styling, structured metadata, and interactive read-only portfolio terminal. It is designed to work directly on GitHub Pages without a build pipeline.

## Highlights

- Professional, responsive single-page portfolio
- Selected embedded, FPGA, and IoT projects
- Keyboard-accessible, read-only terminal with a `help` command
- Direct downloads for the latest CV and public key
- No third-party JavaScript, tracking, web fonts, or runtime dependencies
- Reduced-motion and mobile layouts included

## Architecture

```mermaid
flowchart LR
    A[GitHub Pages] --> B[index.html]
    B --> C[Portfolio UI]
    B --> D[Read-only terminal]
    E[Private cvs repository] -->|GitHub Actions| F[resume/Belal Quamar CV.pdf]
    F --> B
    G[CNAME] --> A
    H[key/belal-key.pub] --> B
```

## Repository map

```text
.
├── index.html                    # Complete website
├── CNAME                        # belalquamar.com mapping
├── README.md                    # Project documentation
├── key/
│   └── belal-key.pub            # Downloadable public key
├── resume/
│   └── Belal Quamar CV.pdf      # Automatically published latest CV
└── marki_record.html            # Compatibility health-check endpoint
```

## CV automation

The latest public CV is owned by the private `BelalQuamar/cvs` repository. When `belalquamar_cv.pdf` changes on its `main` branch, its `sync-public-cv.yml` workflow copies the PDF here as:

```text
resume/Belal Quamar CV.pdf
```

Keep this path stable. The website links to the encoded URL `resume/Belal%20Quamar%20CV.pdf`.

## Local preview

No installation is required. From the repository root:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Terminal commands

| Command | Result |
| --- | --- |
| `help` | Lists all supported commands |
| `about`, `skills`, `experience` | Shows profile information |
| `projects`, `education`, `contact` | Explores work and background |
| `cv`, `key` | Offers the relevant download |
| `whoami`, `pwd`, `ls`, `date` | Familiar shell-style utilities |
| `clear` | Clears terminal history |

The terminal is deliberately a browser-based profile interface. It does not execute system commands or send input to a server.

## Deployment

GitHub Pages publishes the `master` branch and uses [`CNAME`](./CNAME) for the custom domain. Changes pushed to `master` become the live site through GitHub Pages.
