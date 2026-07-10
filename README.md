<div align="center">
  <h1>YOLO Dataset Label Tool</h1>
  <p>A lightweight Flask web app for drawing bounding boxes and exporting YOLO-ready object-detection datasets.</p>

  <p>
    <a href="README.zh-CN.md">Chinese</a>
    &middot;
    <a href="#quickstart">Quickstart</a>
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

## Why This Exists

Small object-detection projects need a fast local labeler without a heavy platform setup. This tool keeps upload, drawing, autosave, and export in one simple web app.

## Quickstart

```bash
git clone https://github.com/Ha22yX/Yolo-Dataset-Label-Tool.git
cd Yolo-Dataset-Label-Tool
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5001` and upload images or a ZIP archive.

## Features

- Upload multiple images or a ZIP archive.
- Draw, move, resize, focus, and delete bounding boxes in the browser.
- Autosave annotations per image and preview boxes in thumbnails.
- Export images, labels, classes.txt, and data.yaml as a YOLO dataset ZIP.

## Tech Stack

| Layer | Technology | Role |
| --- | --- | --- |
| Backend | Flask | Upload, annotation APIs, and export ZIP. |
| Images | Pillow | Image metadata and validation. |
| Frontend | HTML, CSS, vanilla JavaScript | Canvas-style labeling interactions. |
| Format | YOLO normalized boxes | Ready for Ultralytics-style training. |


## Project Notes

This is a local labeling helper. It stores uploaded images, annotations, labels, and exports in repository-local folders during development.
