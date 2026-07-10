<div align="center">
  <h1>YOLO Dataset Label Tool</h1>
  <p>一个轻量 Flask 标注工具，用于绘制边界框并导出 YOLO 格式目标检测数据集。</p>

  <p>
    <a href="README.md">English</a>
    &middot;
    <a href="#快速开始">快速开始</a>
    &middot;
    <a href="#技术栈">技术栈</a>
  </p>

  <p>
    <img alt="Python: Flask" src="https://img.shields.io/badge/Python-Flask-3776AB?style=for-the-badge&logo=python&logoColor=white" />
    <img alt="YOLO: labels" src="https://img.shields.io/badge/YOLO-labels-287866?style=for-the-badge" />
    <img alt="Frontend: vanilla JS" src="https://img.shields.io/badge/Frontend-vanilla%20JS-7d73b7?style=for-the-badge" />
  </p>
</div>

<p align="center">
  <img src=".github/assets/readme-hero.svg" alt="YOLO Dataset Label Tool 项目概览图" width="100%" />
</p>

## 项目价值

小型目标检测项目需要一个无需复杂平台的本地标注工具。本工具把上传、绘框、自动保存和导出集中在一个简单 Flask Web 应用中。

## 工作流

- 上传图片或 ZIP 压缩包。
- 创建类别标签并选择当前标签。
- 在浏览器中绘制、移动、缩放、聚焦和删除边界框。
- 按图片把标注自动保存为本地 JSON。
- 导出包含 images、labels、classes.txt 和 data.yaml 的 YOLO 数据集 ZIP。

## 核心功能

- 多图片和 ZIP 上传。
- 浏览器内绘制、移动、缩放和删除标注框。
- 自动保存标注并在缩略图中预览。
- 导出 Ultralytics 风格 YOLO 数据集包。

## 快速开始

```bash
git clone https://github.com/Ha22yX/Yolo-Dataset-Label-Tool.git
cd Yolo-Dataset-Label-Tool
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

打开 `http://127.0.0.1:5001`，上传图片或 ZIP 压缩包。

## 技术栈

| 层级 | 技术 | 作用 |
| --- | --- | --- |
| 后端 | Flask | 上传、标注 API 和 ZIP 导出。 |
| 图片 | Pillow | 图像信息和格式校验。 |
| 前端 | HTML, CSS, vanilla JavaScript | 画布式标注交互。 |
| 格式 | YOLO normalized boxes | 可用于 Ultralytics 风格训练。 |

## 项目结构

```text
app.py              Flask API and export logic
static/             browser UI, styles, and client code
uploads/            local uploaded images during development
annotations/        local annotation JSON files
data/labels.json    class-label list
exports/            generated dataset ZIP files
```

## 项目说明

本地 `uploads/`、`annotations/` 和 `exports/` 是开发存储目录。生产使用前请清理或迁移。
