# `## Detailed design` 示例

gsw-plan 第 8 步的参照。两条横线之间是一份填好的 `## Detailed design`，照这个深度写，
不照这个内容写。示例项目是示意用的"设备日志离线分析工具"（命令行，Python）；版本号
都是示意，真实的计划里写核实过的版本和实测结果。锚点（`### Tech stack` 等）不随计划
语言变，表格和图里的文字用计划的 `language`。

---

## Detailed design

### Tech stack

| 层面 | 选型 | 版本 | 用途 | 理由 |
|---|---|---|---|---|
| 运行时 | Python | 3.12（本机已有 3.12.4） | 整个工具 | 本机已装，不用另配环境 |
| 配置 | TOML 文件，用标准库 `tomllib` 读 | 随 Python | 让使用者指定分析哪些通道、时间窗 | Python 3.11 起内置，不加依赖 |
| 日志解析 | 标准库 `re`、`datetime` | 随 Python | 把一行日志变成一条记录 | 行格式固定，不值得引入解析库。备选 pyparsing：多一个依赖，换来的灵活性用不上 |
| 图表 | Matplotlib | 3.9（需安装） | 把统计结果画成趋势图 | 备选 Plotly：要多带一大包前端脚本，离线看图用不上 |
| 测试 | pytest | 8.2（需安装） | 单元测试 | 断言失败时的输出最直白 |
| 安装 | 不打包，`python -m devlog` 运行 | — | — | 只在这台机器上用，不值得维护打包配置 |

给没接触过的人：Matplotlib 是 Python 的画图库；pytest 是 Python 最常用的测试框架；
TOML 是一种"键 = 值"写法的配置文件格式。

### Architecture

组件与数据流向。实线是函数调用（箭头上的字是传过去的东西），虚线是读写文件：

```mermaid
flowchart LR
    User([使用者]) -->|"命令行参数"| CLI["cli<br/>解析参数，串起流程"]
    CLI --> CFG["config<br/>读取并校验配置"]
    Config[(config.toml)] -.-> CFG
    CLI --> Loader["loader<br/>逐行读日志"]
    Raw[(原始日志 .log)] -.-> Loader
    Loader -->|"文本行"| Parser["parser<br/>一行变成一条记录"]
    Parser -->|"记录列表"| Agg["aggregator<br/>按通道与时间窗统计"]
    CLI -->|"通道、时间窗"| Agg
    Agg -->|"统计结果"| Reporter["reporter<br/>写出 CSV 与图"]
    CLI --> Reporter
    Reporter -.-> Out[(output/)]
```

主流程：

```mermaid
sequenceDiagram
    participant U as 使用者
    participant C as cli
    participant F as config
    participant L as loader
    participant P as parser
    participant A as aggregator
    participant R as reporter
    U->>C: devlog run --config config.toml 设备.log
    C->>F: load(config.toml)
    alt 配置不合法
        F-->>C: 报错，列出出错的字段
        C-->>U: 打印错误，退出码 2
    else 配置合法
        C->>L: 打开日志
        loop 每一行
            L->>P: 文本行
            P->>P: 解析成记录；解析不了的行计数
        end
        P->>A: 记录列表
        A->>R: 统计结果
        R-->>U: 写出的文件清单、解析失败的行数
    end
```

### Directory structure

```
devlog/
  pyproject.toml         依赖与运行入口
  config.example.toml    配置样例，使用者复制一份再改
  src/devlog/            源码，一个模块一个文件（见模块表）
  tests/                 pytest，每个模块一个 test_<模块名>.py
  examples/              一份脱敏的小日志，测试与演示用
  output/                生成物，不进 git
```

### Modules and data

| 模块 | 职责 | 对外接口 | 依赖谁 |
|---|---|---|---|
| cli | 解析参数、调 config、串起流程、汇报结果 | `main(argv) -> int` | config、loader、parser、aggregator、reporter |
| config | 读 TOML、校验字段、补默认值 | `load(path) -> Config` | — |
| loader | 逐行读日志，处理编码 | `iter_lines(path) -> Iterator[str]` | — |
| parser | 一行文本变成一条记录，或判定解析失败 | `parse(line) -> LogRecord \| None` | — |
| aggregator | 按通道和时间窗统计 | `aggregate(records, config) -> Stats` | — |
| reporter | 统计结果写成 CSV 和 PNG | `write(stats, out_dir) -> list[Path]` | — |

parser、aggregator、reporter 不依赖 cli，也不读写全局状态，所以能单独测试。

关键数据结构：

- `LogRecord`（只在内存里）：时间戳、通道名、数值、行号。行号是这条记录在日志文件
  里的位置，日志重新采集后会变，所以输出里不引用行号，只引用时间戳和通道名。
- 配置文件：`[input] encoding`；`[[channel]] name`、`window_s`、`max_skipped_ratio`。
- 输出 CSV：列固定为 `channel, window_start, min, max, mean, count`，UTF-8 带 BOM，
  Excel 可以直接打开。

---

## 对照检查

写完后拿这四条对照自己的 `## Detailed design`：

1. 技术栈表里每一行都能回答"这是什么、为什么是它"；新引入的写了备选，表下面用一两句
   话解释了这个人可能没听过的名词。
2. 架构图里每个方框，在模块表里有一行、在目录结构里有一个位置；时序图把主流程里
   "出错怎么办"的分支也画了。
3. 目录结构只列关键目录，每个都有一句职责，生成物标了不进 git。
4. 数据结构写明了标识从哪里来、什么时候会失效。
