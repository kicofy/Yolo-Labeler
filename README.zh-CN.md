<div align="center">
  <h1>YOLO Dataset Label Tool</h1>
  <p>一个轻量级 Flask 标注工具，用于绘制边界框并导出 YOLO 目标检测数据集。</p>

  <p>
    <a href="README.md">English</a>
    &middot;
    <a href="#快速开始">快速开始</a>
    &middot;
    <a href="#核心能力">核心能力</a>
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

## 项目概览

小型目标检测项目需要一个不用复杂平台就能跑起来的本地标注工具。

这个工具把上传、绘框、自动保存、类别管理和 YOLO 导出放在一个简单 Flask 应用中。

## 核心能力

- 上传单张图片或 ZIP 压缩包。
- 在浏览器中创建类别并绘制/移动/缩放/删除边界框。
- 按图片自动保存本地 JSON 标注。
- 预览缩略图和标注状态。
- 导出包含标签、类别和 `data.yaml` 的 YOLO 数据集 ZIP。

## 工作方式

1. 上传图片或 ZIP。
2. 创建或选择当前类别。
3. 在每张图上绘制边界框，并依赖自动保存。
4. 标注完成后导出数据集。

## 快速开始

可以用下面的命令在本地运行项目。

```bash
git clone https://github.com/Ha22yX/Yolo-Dataset-Label-Tool.git
cd Yolo-Dataset-Label-Tool
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

打开 `http://127.0.0.1:5001`，上传图片或 ZIP 压缩包。

## 配置项

| 项目 | 作用 |
| --- | --- |
| 存储目录 | `uploads/`、`annotations/`、`exports/` 和 `data/` 都是运行时数据。 |
| 类别 | `data/labels.json` 保存类别列表。 |
| 导出格式 | 根据保存的框 JSON 生成 YOLO 归一化坐标。 |
| 清理 | 准备干净仓库或部署时应清理本地样例上传/导出。 |

## 技术栈

| 层级 | 技术 | 作用 |
| --- | --- | --- |
| 后端 | Flask | 上传、标注 API 和 ZIP 导出。 |
| 图片 | Pillow | 图片元数据和校验。 |
| 前端 | HTML, CSS, vanilla JavaScript | 类似画布的标注交互。 |
| 格式 | YOLO normalized boxes | 可用于 Ultralytics 风格训练。 |

## 项目结构

```text
app.py              Flask API 和导出逻辑
static/             浏览器 UI、样式和客户端代码
uploads/            本地开发上传图片
annotations/        本地标注 JSON 文件
data/labels.json    类别列表
exports/            生成的数据集 ZIP
```

## 项目状态

本地标注工具。运行时数据目录属于工作数据集，不是源码。

## 许可证

当前仓库尚未声明项目级开源许可证；公开复用或分发前建议先补充 License。
