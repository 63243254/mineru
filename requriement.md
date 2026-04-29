下面是 **Windows 本地从 0 部署最简单 MinerU** 的做法。目标是先跑通：

```text
PDF → MinerU → Markdown / JSON / assets
```


## 1. 创建环境：

```bash
conda create -n mineru python=3.11 -y
conda activate mineru
```

确认版本：

```bash
python --version
pip --version
```

---

## 2. 升级 pip，并安装 uv

MinerU 官方推荐用 `uv` 安装。([OpenDataLab][1])

```bash
python -m pip install --upgrade pip
pip install uv
```

---

## 3. 安装 MinerU

最简单完整安装：

```bash
uv pip install -U "mineru[all]"
```

官方文档说明，`mineru[all]` 包含核心功能，适合大多数用户，兼容 Windows/Linux/macOS。([GitHub][2])

安装完成后检查：

```bash
mineru --help
```

能显示帮助信息就说明安装成功。

---

## 4. 准备一个测试 PDF

建议目录简单一点，路径不要有中文和空格，避免一开始踩坑：

```text
D:\mineru_test\
  input.pdf
  output\
```

在 Anaconda Prompt 中执行：

```bash
cd /d D:\mineru_test
mkdir output
```

---

## 5. 第一次运行：CPU pipeline 模式

这是最稳的命令：

```bash
mineru -p input.pdf -o output -b pipeline
```

官方文档也说明，如果设备不满足 GPU 加速要求，可以指定 `-b pipeline` 在纯 CPU 环境运行。([OpenDataLab][1])

第一次运行会比较慢，因为它可能需要下载模型文件。你只要等它跑完。

---

## 6. 查看输出结果

成功后，`output` 目录里一般会有类似文件：

```text
output/
  input/
    auto/
      input.md
      input_content_list.json
      input_middle.json
      images/
      layout.pdf
      spans.pdf
```

你重点看：

```text
*.md               # Markdown 正文
*_middle.json      # 中间结构化结果
*_content_list.json # 内容列表
images/            # 抽取出来的图片资源
```

MinerU 官方 GitHub 说明它可以把 PDF、图片、Office 文件转换为 Markdown/JSON，并支持公式转 LaTeX、表格转 HTML、扫描 PDF OCR、多栏布局和阅读顺序恢复。([GitHub][2])

---

## 7. 如果你有 NVIDIA 显卡

先确认显卡驱动：

```bash
nvidia-smi
```

如果能看到显卡信息，再试默认命令：

```bash
mineru -p input.pdf -o output
```

如果报 CUDA / torch / 显存相关错误，就先退回 CPU pipeline：

```bash
mineru -p input.pdf -o output -b pipeline
```

**第一阶段建议先跑通，不要急着折腾 GPU。**

---

## 8. 指定页数测试，避免一上来跑整本书

如果 PDF 很大，先测试前几页：

```bash
mineru -p input.pdf -o output -b pipeline -s 0 -e 5
```

一般页码从 0 开始：

```text
-s 0 表示从第 1 页开始
-e 5 表示到第 5 页附近
```

这样更适合排错。

---

## 9. 指定语言，提高 OCR 效果

如果是英文论文：

```bash
mineru -p input.pdf -o output -b pipeline -l en
```

如果是中文：

```bash
mineru -p input.pdf -o output -b pipeline -l ch
```

如果是中英混排，可以先不指定语言，让它自动处理。

---

## 10. 常见错误处理

### 问题 1：`mineru` 不是内部或外部命令

先确认环境已激活：

```bash
conda activate mineru
```

然后：

```bash
python -m pip show mineru
```

再试：

```bash
mineru --help
```

不行的话，重新安装：

```bash
uv pip install -U "mineru[all]"
```

---

### 问题 2：下载模型很慢

可以换国内网络环境，或者多试几次。第一次下载模型可能很大，后续就不用重复下载。

---

### 问题 3：内存不够 / 卡死

先只跑几页：

```bash
mineru -p input.pdf -o output -b pipeline -s 0 -e 3
```

并关闭其他占内存程序。

---

### 问题 4：GPU 报错

先不要处理 CUDA，直接用 CPU：

```bash
mineru -p input.pdf -o output -b pipeline
```

等你确认 MinerU 能稳定输出 Markdown，再考虑 GPU 加速。

---

### 问题 5：路径报错

不要用这种路径：

```text
C:\Users\你的名字\桌面\测试 文件.pdf
```

先用这种：

```text
D:\mineru_test\input.pdf
```

---

## 11. 最小完整命令清单

你可以直接按这个从头执行：

```bash
conda create -n mineru python=3.11 -y
conda activate mineru

python -m pip install --upgrade pip
pip install uv

uv pip install -U "mineru[all]"

mkdir D:\mineru_test
cd /d D:\mineru_test

mkdir output

mineru --help

mineru -p input.pdf -o output -b pipeline
```

其中 `input.pdf` 需要你提前放到：

```text
D:\mineru_test\input.pdf
```

---

## 12. 跑通后的下一步

跑通最简单版以后，你可以再加这几个能力：

```text
1. 批量处理文件夹
2. 做一个 FastAPI 本地网页
3. 接 GROBID 处理参考文献
4. 用 GPT 修复坏表格/坏公式
5. 用 PyInstaller 打包成 exe
```

现在你的第一目标就是看到这个文件：

```text
output\...\*.md
```

只要 Markdown 成功生成，MinerU 本地最小部署就已经完成。

[1]: https://opendatalab.github.io/MinerU/quick_start/ "Quick Start - MinerU"
[2]: https://github.com/opendatalab/MinerU "GitHub - opendatalab/MinerU: Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows. · GitHub"
