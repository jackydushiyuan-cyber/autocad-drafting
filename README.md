# AutoCAD Drafting

面向 Codex 等智能体的 AutoCAD 绘图技能。用同一份毫米制 JSON 检查几何、选择天正专业，在已启动的 AutoCAD 2024 中新建独立 DWG，保存后重开核对。

**Python 3.11+ · MIT · 离线检查无需安装 CAD**

An agent skill and Python CLI for AutoCAD 2024 and Tianzheng T30 V1. Validate architectural and structural plans offline with the Python standard library. Creating a DWG requires Windows, a running, licensed CAD session and matching local templates. The preview never opens CAD.

## 先试一次离线预检

~~~sh
git clone https://github.com/jackydushiyuan-cyber/autocad-drafting.git
cd autocad-drafting
python -I -B -X utf8 scripts/t30.py preview examples/architecture.json
python -I -B -X utf8 scripts/t30.py preview examples/structure.json
~~~

[建筑示例](examples/architecture.json) 是一间 6000 × 4500 mm 的会议室，含 4 面墙、1 扇门和 2 扇窗。右墙的起点为 (6000, 0)，窗中心从起点沿墙量 2100 mm，预检给出的中心应为 (6000, 2100)。

[结构示例](examples/structure.json) 包含 4 根柱、4 根梁、1 块板和 1 个基础。第一跨柱轴距 6000 mm，两端柱沿 X 方向的截面尺寸分别为 500 和 600 mm，预检给出的梁边从 X=250 延伸至 X=5700。

输入错误时命令返回非零退出码和带有字段位置的 JSON 错误。查看两份完整输入可运行 `python scripts/t30.py schema`。

## 安装为技能

- **Codex**　将整个仓库作为 `~/.codex/skills/autocad-drafting` 目录安装，确保 [SKILL.md](SKILL.md) 在该目录的第一层。重新打开会话即可使用。
- **CC Switch**　将此仓库作为技能来源，或导入包含 SKILL.md 的本地目录，启用需要的客户端。已有同名本地技能时先比较版本，避免同时安装两份。
- **独立使用**　直接运行上面的命令即可。CLI 不依赖智能体、GitHub 账号或网络服务。

可以试着说 “检查这份房间平面，列出与墙角冲突的门窗，暂时不要打开 CAD”。已有 DWG 的查询和修改需要另外配置有相应能力的接口。本仓库只提供预检、专业状态和新建平面功能。

## 输入约定

坐标和长度均为毫米。最外层可以直接使用示例中的对象，也可以包含 `spec`、`discipline`、`mode` 三个字段。CLI 包装示例如下。

~~~json
{
  "discipline": "auto",
  "mode": "strict",
  "spec": {
    "walls": [
      {"start": [0, 0], "end": [6000, 0], "thickness": 200, "height": 3300}
    ],
    "dimensions": true
  }
}
~~~

| 输入 | 几何含义 |
| --- | --- |
| walls | 水平或竖直墙的中心线起终点、墙厚和墙高 |
| openings | wall 从 0 编号。offset 从指定墙的起点沿墙量至洞口中心。窗须有 sill 窗台高 |
| notes / dimensions | 文字中心点、内容、字高。dimensions 为 true 时生成总尺寸及有足够空间的外墙洞口分段尺寸 |
| columns / footings | x、y 为截面中心，b、h 分别沿平面 X、Y 方向 |
| beams | 起终点定位梁轴，b 为宽度，h 为梁高。跨中有柱时按跨拆分 |
| slabs | 矩形中心与平面尺寸同基础，t 为板厚 |

discipline 可选 auto、architecture、structure。混合输入可拆分预检，实际出图每次只接受一个专业。

| mode | 门窗 | 梁 |
| --- | --- | --- |
| auto | 有本地样板时使用原生门窗，缺少时只画定位示意 | 预设截面匹配时用原生梁，斜梁或预设不匹配时画裁切至柱面的双线 |
| strict | 需要原生开洞，缺少样板会停止 | 无法创建匹配的原生梁时停止 |
| detail | 只画定位示意，**不会开洞** | 采用双线和截面标注 |

三种模式均用天正原生正交墙和矩形柱。板与基础均为带标注的普通 CAD 轮廓。绘图参数由使用者提供，此工具不执行结构计算、配筋设计或规范审查。

## 在 Windows 中新建 DWG

1. 自备 AutoCAD 2024、天正 T30 V1 建筑或结构版和对应的空白 DWT 模板。当前实现识别 TArch30V1 和 TAsd30V1 配置。中文注记需要本机可用的 gbenor.shx、gbcbig.shx 字体。
2. 通过相应天正专业启动 CAD，打开空白图，关闭启动提示，保持命令行空闲。建议只开一个 CAD 实例，先保存其他工作。
3. 在仓库根目录执行以下 PowerShell 命令。把示例中的模板路径替换为本机的可信文件。只使用一个专业时可只设置相应模板。

~~~powershell
python -m venv .venv
$py = ".\.venv\Scripts\python.exe"
& $py -m pip install pywin32
$env:T30_ARCH_TEMPLATE = "C:\CAD-Templates\arch.dwt"
$env:T30_STRUCT_TEMPLATE = "C:\CAD-Templates\structure.dwt"
$env:T30_OUTPUT = "$HOME\AutoCAD-Drafts"
& $py -I -B -X utf8 scripts\t30.py status
~~~

如果模板位于默认的专业目录层次，可用 T30_ROOT 指向包含 TArchT30V1 和 TAsdT30V1 或 TAsdT30V2 的父目录。工具在相应目录的 sys24x64 下查找 acad.dwt。显式指定 DWT 路径优先。

**原生门窗样板**　用天正建筑新建一张毫米制 DWG。插入基点为 (0, 0, 0)，模型空间只保留一面从左向右、中心线位于 Y=0 且底标高为零的水平居中墙，以及墙上一扇普通门和一扇普通窗。用天正原生命令放置，保留独立图元。将 T30_OPENINGS 设为这张可信 DWG 的绝对路径。门扇铰链及开启方向取决于样板和墙方向，出图后应复核。已指定的样板若内容不符合要求，绘图会停止。

以下命令会新建文件。先确认 status 中 ready 为 true，mode 为 architecture，再执行建筑示例。

~~~powershell
& $py -I -B -X utf8 scripts\t30.py draw examples\architecture.json
~~~

每次生成独立目录。默认位置是用户主目录下的 AutoCAD-Drafts，其中包含输入、成图和核验记录。查看 native、warnings 和 reopened 确认原生对象数量、降级情况及重开结果。成功时仅清理本次未被修改、未被占用的阶段图。失败时保留已有阶段图，超时后先查看 CAD 窗口再决定是否重试。

## 可选的 MCP 接口

使用同一 Python 环境安装 `python -m pip install "mcp>=2.3,<3"`，将 [scripts/server_t30.py](scripts/server_t30.py) 注册为 stdio 服务。也可只用 CLI。下面是示例 TOML，路径按实际安装位置调整。

~~~toml
[mcp_servers.tianzheng]
command = 'C:\Skills\autocad-drafting\.venv\Scripts\python.exe'
args = ['-I', '-B', '-X', 'utf8', 'C:\Skills\autocad-drafting\scripts\server_t30.py']
tool_timeout_sec = 310
env = { T30_ROOT = 'C:\Tangent' }
~~~

- t30_preview 接收 spec 和可选的 discipline、mode。它返回推荐工具与计算几何。提交绘图时使用原始 spec。
- t30_status 只读取正在运行的 CAD 状态。
- t30_draw_architecture 和 t30_draw_structure 各自接收 spec 和可选的 mode。两者都会新建 DWG。若需要原生门窗，另给服务进程配置 T30_OPENINGS。

## 测试和许可

~~~sh
python -B -m unittest discover -s scripts -v
~~~

自动化测试覆盖离线几何、CLI、样板条件和文件保留逻辑。真实绘图依赖本地版本、模板、语言和命令预设。请先用独立样图检查，不要在命令运行中切换文档。

本项目是独立开发的社区工具，采用 [MIT 许可](LICENSE)。感谢 [TianZheng-ai-plugin](https://github.com/Yzm889/TianZheng-ai-plugin) 提供的早期工作流参考。公开版不依赖该项目运行，不附带 Autodesk 或天正软件、字体、图纸和专有模板。
