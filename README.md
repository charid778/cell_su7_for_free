# cell_su7_for_free — 科学图示矢量化工具

`cell_su7_for_free` 可以将示意图和科学插图转换为可编辑的 PowerPoint 与矢量格式。程序会从光栅图像中提取轮廓，并保留边缘、文本和可编辑对象，以便在常见图形软件中继续修改。

也可以使用可选的本地或外部 AI 服务来辅助文字识别、版面分析和图像清理；默认流程不依赖网络服务。

## 安装

需要 Python 3.10 或更高版本。请在项目目录中执行：

```sh
python -m pip install .
```

不带参数运行命令行入口或执行 `python app.py` 即可启动图形界面。已安装桌面环境时可使用：

```sh
python app.py
```

## 第一次导出

将 `input.png` 替换为需要处理的图片路径：

```sh
cell_su7_for_free input.png -o figure.pptx --svg-out figure.svg
```

导出的 `figure.pptx` 可在 PowerPoint 中编辑各个图形，`figure.svg` 可在矢量编辑器中打开。可以通过 `-o` 指定 PNG、SVG 或 PDF 格式。其他参数请运行：

```sh
cell_su7_for_free --help
```

## 可选功能

| 功能 | 安装方式 |
| --- | --- |
| 本地文字识别（OCR） | `python -m pip install ".[ocr]"` |
| 矢量 PDF、SVG 预览和质量报告 | `python -m pip install ".[preview]"` |
| VTracer 高级矢量追踪 | `python -m pip install ".[trace]"` |
| 外部 AI 服务识别 | `python -m pip install ".[ai]"` |

本地 OCR 还需要安装 Tesseract 和相应语言包：

```sh
cell_su7_for_free input.png -o figure.pptx --ocr --ocr-lang eng
```

识别中文等文字时，请安装对应语言包并传入相应的 `--ocr-lang` 值。发布前务必检查识别文字与版面位置。

## 项目文件

| 文件或目录 | 用途 |
| --- | --- |
| `pyproject.toml` | 安装配置、依赖和 `cell_su7_for_free` 命令入口 |
| `app.py`、`studio_ui.py` | 命令行入口与图形界面 |
| `engine.py`、`precision_trace.py`、`visual_editor.py` | 场景构建、矢量追踪与对象编辑 |
| `server.py`、`doctor.py` | 本地 HTTP API 与环境检查 |
| `tools/` | 向量化测试、性能比较和诊断工具 |

## 许可证

本项目代码采用 MIT 许可证。[查看许可证文本](LICENSE)
