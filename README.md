<h1 align="center">tsdemux</h1>

<p align="center">
  <strong>MPEG-TS demuxer in pure C. Extract H.264/H.265/AAC without ffmpeg.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C99-blue?style=for-the-badge" alt="C99">
  <img src="https://img.shields.io/badge/Dependencies-Zero-brightgreen?style=for-the-badge" alt="0 deps">
  <img src="https://img.shields.io/badge/License-Commercial-orange?style=for-the-badge" alt="License">
</p>

---

## Overview

`tsdemux` is part of the **NVR Pipeline** — a complete embedded video surveillance stack written in pure C99 with zero external dependencies.

MPEG-TS demuxer in pure C. Extract H.264/H.265/AAC without ffmpeg.

## NVR Pipeline Architecture

```
Discovery    Control     Capture      Analysis     Recording    Playback
┌─────┐    ┌────────┐   ┌─────────┐  ┌──────────┐ ┌────────┐  ┌────────┐
│ wsd │───>│minisoap│──>│micrortsp│─>│framedelta│─>│minimux │─>│hlsserv │
└─────┘    └────────┘   │ tsdemux │  │ objtrack │  │ diskio │  └────────┘
                        └─────────┘  │ nalmeta  │  │ vstore │
                                     └──────────┘  └────────┘
```

## Download

> **[Download Latest Release →](https://github.com/bauratynov/tsdemux-releases/releases/latest)**

Available as static library (.a / .lib) and header files.

---

<p align="center">
  Part of <a href="https://github.com/bauratynov/nvr-stack-releases">NVR Pipeline</a> — Built in Kazakhstan 🇰🇿
</p>
