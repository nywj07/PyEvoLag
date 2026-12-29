# PyEvoLag

PyEvoLag 从 Git 历史中追踪 Python 函数的演化，分析函数复杂度如何变化，以及源码变更时测试是否同步更新。它沿第一父链读取提交，将函数事件与月末快照写入 SQLite，并导出 CSV 表格和 SVG、PNG 图表。

[查看三库对比](docs/checkpoints/A07/comparison.csv) · [Requests 实验包](docs/checkpoints/requests-v2/) · [Flask 和 Click 实验包](docs/checkpoints/A07/) · [实验核验脚本](experiments/validation/)

## 实验结果

研究窗口覆盖 2023 年 1 月至 2025 年 12 月（UTC）。三个仓库各有 36 个月末快照。下表保留分子和分母，方便对照样本量。

| 仓库 | 源码与测试同步变更 | 后续三步内命中对应测试（Lag-3） |
| --- | ---: | ---: |
| [Requests](docs/checkpoints/requests-v2/cochange.csv) | 13/46（28.3%） | 2/33（6.1%） |
| [Flask](docs/checkpoints/A07/flask/cochange.csv) | 32/81（39.5%） | 1/48（2.1%） |
| [Click](docs/checkpoints/A07/click/cochange.csv) | 54/72（75.0%） | 1/18（5.6%） |

**同步率**统计修改源码的提交中，有多少次同时修改了测试。**Lag-3** 从只改源码、未改测试的提交出发，检查后续三个提交内是否有测试变更能映射到相同模块。后续不足三步的样本单独记录，无法判定映射的样本也不进入命中率分母。

例如，Flask 有 49 次源码变更未同步修改测试，其中 1 次位于窗口末尾，后续不足三步，所以 Lag-3 的分母为 48。命中反映提交顺序和模块关联，不能据此断定作者为某次变更补写了测试。

## 快速开始

以下命令适用于 Windows x64、PowerShell、Git 和 CPython 3.12。请使用 Git 克隆项目，部分测试需要读取仓库的 Git 元数据。

~~~powershell
git clone https://github.com/nywj07/PyEvoLag.git
Set-Location PyEvoLag
py -3.12 -m venv .venv
$python = (Resolve-Path .venv/Scripts/python.exe).Path
& $python -m pip install --only-binary=:all: -r requirements.lock
& $python -m pip install --no-index --no-build-isolation -c requirements.lock -e ".[dev]"
& $python -m pip check
& $python -m pyevolag --help
~~~

在项目根目录运行测试。第一条命令用临时小仓库验证分析流程，无需下载三个研究仓库。第二条运行完整测试集。

~~~powershell
& $python -m unittest tests.acceptance.test_micro_repo -v
& $python -m unittest discover -s tests -v
~~~

## 分析 Requests

如果只想查看已有结果，可以直接打开[月度指标](docs/checkpoints/requests-v2/monthly_metrics.csv)、[函数事件](docs/checkpoints/requests-v2/function_events.csv)和[图表](docs/checkpoints/requests-v2/figures/)。

自行运行时需要完整的上游 Git 历史。以下示例在首次运行时使用，已有完整副本可跳过克隆，注册时指定实际目录。

~~~powershell
git clone https://github.com/psf/requests.git repos/requests
& $python -m pyevolag register requests repos/requests
& $python -m pyevolag preflight --config configs/study.toml --repo requests
~~~

预检成功后运行分析并导出。导出目标目录必须尚未存在。

~~~powershell
& $python -m pyevolag run --config configs/study.toml --repo requests
& $python -m pyevolag export --study python-evolution-2023-2025-v2 --repo requests --out results/requests
~~~

本地数据库和运行配置保存在 `.pyevolag/`。默认配置读取上游 `HEAD`，重新克隆时它可能已经变化。要复现表中的结果，请在预检前按[冻结记录](docs/checkpoints/requests-v2/freeze.json)固定上游提交，并按照[复现说明](docs/checkpoints/requests-v2/README.md)核对配置和提交序列。

Flask 和 Click 分别使用 [study-flask.toml](configs/study-flask.toml) 和 [study-click.toml](configs/study-click.toml)。[双库复现说明](docs/checkpoints/A07/README.md)列出了运行命令和数据库下载位置。

## 项目结构

| 目录 | 内容 |
| --- | --- |
| [src/pyevolag/](src/pyevolag/) | 命令行、Git 采集、函数分析与追踪、存储、统计和报表 |
| [configs/](configs/) | 研究窗口、分析阈值、源码与测试路径及模块映射 |
| [tests/](tests/) | 单元测试、集成测试、验收测试与测试数据 |
| [experiments/](experiments/) | 性能测量、提交抽查和实验结果核验 |
| [docs/checkpoints/](docs/checkpoints/) | 已发布的实验表格、图表、配置、校验摘要和复现说明 |
