# SmartGrader-OCR-Tool（截图 OCR + 批量作业批改）

调用视觉大模型做截图文字识别与作业图片批量批改的 PyQt6 桌面工具集。

## 主要功能

- **截图 OCR**（`ocr_app.py`）：全屏框选截图后，调用视觉大模型识别图中文字，结果自动复制到剪贴板。
- **批量批改**（`batch_app.py`）：把作业图片或 PDF 放入 `input_images/`，批量调用大模型分析，在原图上绘制批改标记，成果输出到 `output_results/`。
- **单图 OCR 命令行**（`run_ocr.py`）：对单张图片做文字识别并打印结果。
- 通过 OpenAI 兼容接口调用视觉模型（代码默认模型为 ernie-5.0-thinking-preview），API Key 与接口地址在程序界面中配置。
- 附带 AI 内容编辑器教程页（`ai_content_editor.html`）及 `css/`、`js/` 前端资源。

## 运行方式

```bash
pip install -r requirements.txt
python ocr_app.py      # 截图 OCR
python batch_app.py    # 批量批改
python run_ocr.py      # 命令行单图 OCR
```

macOS 也可双击 `run.command`（启动 OCR）或 `auto_run.command`（启动批量批改），脚本会自动建虚拟环境并安装依赖。

## 文件说明

`ocr_app.py` 为截图 OCR 主程序，`batch_app.py` 为批量批改主程序，`run_ocr.py` 为命令行 OCR，待处理文件放 `input_images/`、结果出在 `output_results/`，其余为启动脚本与网页资源。
