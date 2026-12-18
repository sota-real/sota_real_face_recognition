# sota_real_face_recognition — 人脸检测 / 识别 SOTA 实验台 创建于 2026-12-18

> `sota_real` 系列的 **face_recognition** 方向：在固定数据与统一评测口径下，本地实测各人脸检测 / 识别方案，
> 让 AI 按 [AGENTS.md](AGENTS.md) 持续维护「**当前时间点各维度最优**」的结论。
> 本项目由 `sota_real_template` 初始化，数据与方案尚待补充（TODO）；不要写未实测的结论。

- **根 `README.md` = 汇总报告**（结论 + 榜单 + 带图对比），当前为空模板；
- **`docs/overview.md` = 项目概况**（目标 / 数据 / 评测口径 / 复现 / 目录结构）；
- **`methods/<name>/` = 每个方案一个自包含文件夹**（`method.json + adapter.py + README.md + paper/ + results/ + data/`；
  运行产物 `outputs/`、权重 `weights/` 也在此目录内，均 gitignore）；
- **共享资产集中放**：`data/` 评测集、`docs/` 项目级文档与对比图、`scripts/` 数据/报告脚本、`src/` 公共代码；
- **`AGENTS.md` = AI 接手手册**：铁律、目录契约、接入/删除流程、评测契约与交付 checklist。

---

## 1 目录结构

```
sota_real_face_recognition/
├── README.md                 # 汇总报告（结论 / 榜单 / 带图对比）——最终交付的主文档
├── AGENTS.md                 # AI 接手手册
├── CITATION.cff  LICENSE  .gitignore  .python-version  pyproject.toml
├── methods/                  # 每个方案一个自包含文件夹（唯一事实来源）
│   ├── _template/            # 方案模板：method.json + adapter.py + README.md + paper/ + results/ + data/
│   └── <name>/               # snake_case 方案名
│       ├── method.json       # 元数据：name / display_name / stage / status / license / paper / adapter
│       ├── adapter.py        # 唯一入口 run(...) -> MethodResult
│       ├── README.md         # 方法 / 实测 / 优缺点 / 适用 / 复现
│       ├── paper/            # 论文 PDF 与出处（或 UPSTREAM.md）
│       ├── results/          # metrics.json 归档（入库，report 的唯一输入）
│       ├── data/             # 输入与产物路径说明
│       ├── outputs/          # 运行产物（gitignore）
│       └── weights/          # 权重（gitignore，可选）
├── docs/                     # 共享文档与跨方案证据
│   ├── overview.md  io_contract.md  README.md
│   ├── figures/              # 共享汇总图（data_* / compare_* / montage_*）
│   ├── metrics/raw/          # 跨方案汇总指标（summary.json）
│   ├── upstream/README.md    # 上游资料索引
│   ├── appendix/README.md    # 附录索引（status=appendix 的方案）
│   └── papers/               # 未归属单一方案的背景论文
├── data/
│   ├── raw/                  # 原始数据 + SOURCES.json（URL / SHA256 / 许可）
│   └── processed/            # 统一格式 + MANIFEST.json
├── outputs/                  # 跨方案共享缓存（gitignore；方案产物不写这里）
├── scripts/
│   ├── fetch_data.py         # 按 SOURCES.json 下载 / 校验
│   ├── build_dataset.py      # raw → processed（含 normalize 钩子）
│   └── make_figures.py       # 图件索引 + 链接自检
├── src/sota_real_face_recognition/
│   ├── paths.py              # 统一路径与环境变量
│   ├── registry.py           # 方案发现：扫描 methods/*/method.json、加载 adapter.py
│   ├── types.py              # MethodResult：所有方案的统一出口
│   └── cli/main.py           # sota-real-face-recognition {info,report}
└── tests/                    # 冒烟 + 方案契约测试
```

---

## 2 快速开始

```bash
# 1) 填数据：编辑 data/raw/SOURCES.json（先填任务定义与评测口径）
python scripts/fetch_data.py --check
python scripts/fetch_data.py --download

# 2) 构建统一格式（在 scripts/build_dataset.py::normalize 里实现转换）
python scripts/build_dataset.py

# 3) 接第一个方案：cp -r methods/_template methods/<method>，改 method.json 与 adapter.py
#    产物写 methods/<method>/outputs/，指标归档 methods/<method>/results/metrics.json
PYTHONPATH=src uv run python -m sota_real_face_recognition.cli.main report

# 4) 写报告：根 README.md（汇总）+ methods/<method>/README.md（单方案）+ docs/overview.md（概况）
python scripts/make_figures.py     # 图件索引 + 链接自检
```

## 3 模板自检

```bash
uv sync --extra dev
PYTHONPATH=src uv run pytest tests -q
PYTHONPATH=src uv run python -m sota_real_face_recognition.cli.main info
python scripts/make_figures.py
```

## 4 AI 使用方式

1. 把 [AGENTS.md](AGENTS.md) 作为接手说明（system prompt 或首条消息）；
2. 让 AI 先读 `README.md → docs/overview.md → docs/io_contract.md → AGENTS.md`；
3. 按 AGENTS.md §3 的五步工作流执行：**数据 → 方案 → 指标 → 图 → 报告**；
4. 每接入一个方案，按 §5 的交付 checklist 自检，再更新根 README 的榜单。

## 5 许可

代码 MIT（[LICENSE](LICENSE)）。数据与权重许可待补充。
