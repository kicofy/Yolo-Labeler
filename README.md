<div align="center">
  <h1>YOLO Dataset Label Tool</h1>
  <p>A lightweight Flask web app for drawing bounding boxes and exporting YOLO-ready object-detection datasets.</p>

  <p>
    <a href="README.zh-CN.md">Chinese</a>
    &middot;
    <a href="#quickstart">Quickstart</a>
    &middot;
    <a href="#features">Features</a>
    &middot;
    <a href="#tech-stack">Tech Stack</a>
  </p>

  <p>
    <img alt="Python: Flask" src="https://img.shields.io/badge/Python-Flask-3776AB?style=for-the-badge&logo=python&logoColor=white" />
    <img alt="YOLO: labels" src="https://img.shields.io/badge/YOLO-labels-287866?style=for-the-badge" />
    <img alt="Frontend: vanilla JS" src="https://img.shields.io/badge/Frontend-vanilla%20JS-7d73b7?style=for-the-badge" />
  </p>
</div>

<p align="center">
  <img src=".github/assets/readme-hero.svg" alt="YOLO Dataset Label Tool overview image" width="100%" />
</p>

## Overview

Small object-detection projects need a fast local labeler without a heavy platform setup.

This tool keeps upload, drawing, autosave, class management, and YOLO export in one simple Flask app.

## Features

- Upload individual images or ZIP archives.
- Create labels and draw/move/resize/delete bounding boxes in the browser.
- Autosave per-image annotations as local JSON.
- Preview thumbnails and annotation status.
- Export a YOLO dataset ZIP with labels, classes, and `data.yaml`.

## How It Works

1. Upload images or a ZIP archive.
2. Create or select the active class label.
3. Draw boxes on each image and rely on autosave.
4. Export the dataset when labeling is complete.

## Quickstart

Run the project locally with the commands below.

```bash
git clone https://github.com/Ha22yX/Yolo-Dataset-Label-Tool.git
cd Yolo-Dataset-Label-Tool
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5001` and upload images or a ZIP archive.

## Configuration

| Item | Purpose |
| --- | --- |
| Storage folders | `uploads/`, `annotations/`, `exports/`, and `data/` are runtime project data. |
| Labels | `data/labels.json` stores the class list. |
| Export format | YOLO normalized coordinates are generated from saved box JSON. |
| Cleanup | Remove local sample uploads/exports when preparing a clean repo or deployment. |

## Tech Stack

| Layer | Technology | Role |
| --- | --- | --- |
| Backend | Flask | Upload, annotation APIs, and export ZIP. |
| Images | Pillow | Image metadata and validation. |
| Frontend | HTML, CSS, vanilla JavaScript | Canvas-style labeling interactions. |
| Format | YOLO normalized boxes | Ready for Ultralytics-style training. |

## Project Layout

```text
app.py              Flask API and export logic
static/             browser UI, styles, and client code
uploads/            local uploaded images during development
annotations/        local annotation JSON files
data/labels.json    class-label list
exports/            generated dataset ZIP files
```

## Status

Local labeling utility. Runtime data folders are part of the working dataset, not source code.

## License

No project-wide open-source license has been declared yet.
