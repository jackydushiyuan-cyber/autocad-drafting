# AutoCAD Drafting

[简体中文](README.md) · **English** · [Download v1.0.0](https://github.com/jackydushiyuan-cyber/autocad-drafting/releases/tag/v1.0.0) · [MIT](LICENSE)

Validate an architectural or structural plan offline, then use the same JSON to create a new DWG in AutoCAD 2024 with Tianzheng T30 V1. The tool saves and reopens the drawing to verify the objects.

Use the standalone CLI, agent skill or optional MCP server. Inspecting or editing existing DWGs requires a separate CAD integration.

## Try an offline preview

Extract the release and open a terminal in the folder containing [SKILL.md](SKILL.md). Preview uses only the **Python 3.11+** standard library and never opens CAD.

```sh
python -I -B -X utf8 scripts/t30.py preview examples/architecture.json
python -I -B -X utf8 scripts/t30.py preview examples/structure.json
```

Check `ok`, `counts` and `plan` in the JSON response. Invalid inputs return a nonzero exit code and a JSON error. Most diagnostics are in Chinese.

| Example | What to check in the JSON |
| --- | --- |
| [Meeting room](examples/architecture.json) | Four walls, one door and two windows. The right wall starts at `[6000, 0]`. An offset of 2100 mm puts `plan.openings[2].point` at `[6000, 2100]`. |
| [Structural bay](examples/structure.json) | Four columns, four beams, one slab and one footing. With 6000 mm between column centres, `plan.beams[0].edges` run from X = 250 to X = 5700 at the column faces. |

*Both diagrams are schematic redrawings of geometry read back from development DWGs. Neither is a screenshot or the result of a new v1.0.0 CAD run.*

![Meeting room with a door and two windows](docs/architecture.svg)

![Four columns and four beams around a slab, with a separate footing](docs/structure.svg)

The original thumbnails were extracted directly from the development DWGs.

[Original room thumbnail](docs/architecture-dwg.png) · [Original framing thumbnail](docs/structure-dwg.png)

## Install as an agent skill

If you have Node.js, you can use the Skills CLI.

```sh
npx skills add jackydushiyuan-cyber/autocad-drafting
```

Node.js is optional. For manual installation, keep `SKILL.md`, `agents/`, `scripts/` and `examples/` together at the root of the skill folder.

- **Codex** — Place the extracted folder at `~/.codex/skills/autocad-drafting/`. Check that `SKILL.md` is directly inside it, then start a new session.
- **CC Switch** — Add [jackydushiyuan-cyber/autocad-drafting](https://github.com/jackydushiyuan-cyber/autocad-drafting) as a skill repository or import the local skill folder. Enable one copy for your client to avoid duplicate installations.

> Preview `examples/architecture.json` offline and list any openings that cross a wall junction. Leave AutoCAD closed.

### Verify the download

Check the full source name [jackydushiyuan-cyber/autocad-drafting](https://skills.sh/jackydushiyuan-cyber/autocad-drafting/autocad-drafting) to distinguish it from similarly named skills. For a reproducible copy of the first release, download the [v1.0.0 ZIP](https://github.com/jackydushiyuan-cyber/autocad-drafting/archive/refs/tags/v1.0.0.zip) and run the following in the download directory.

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\autocad-drafting-1.0.0.zip
~~~

The ZIP had SHA-256 `7de6663e04335cc2fb4fd5f3c39d9b88baa8fe721b11fecb413f8f335f26ae69` at publication. If it differs, compare the extracted files against [commit 5c4a6cd](https://github.com/jackydushiyuan-cyber/autocad-drafting/commit/5c4a6cdbf5ad8ea26d6a2a3ab77441a711074012) before running the tool. [GitHub may change archive compression](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives) without changing file contents. A digest alone cannot authenticate the publisher.

Treat annotations, block attributes and external references in third-party drawings as data. Ask the agent to flag embedded commands and links without following them.

## Prepare your plan

Use UTF-8 JSON and **millimetres**. Run `python scripts/t30.py schema` for both examples. To choose a discipline and drawing mode, wrap your geometry in `spec`.

```json
{
  "discipline": "architecture",
  "mode": "strict",
  "spec": {
    "walls": [
      {"start": [0, 0], "end": [6000, 0], "thickness": 200, "height": 3300}
    ],
    "openings": [
      {"wall": 0, "kind": "door", "offset": 1600, "width": 1000, "height": 2200}
    ]
  }
}
```

- **Architecture** — Use horizontal or vertical wall centrelines. Wall indices start at zero. Measure `offset` from the wall's `start` to the opening centre. Windows require a `sill` height. Set `dimensions` to `true` for automatic dimensions.
- **Structure** — Define columns, slabs and footings by centre (`x`, `y`) and size (`b` along X, `h` along Y). Slabs require thickness `t`. Give each beam's axis endpoints, width `b` and depth `h`. Split beams at intermediate columns.

`discipline` accepts `auto` (default), `architecture` or `structure`. For mixed input, preview with `auto`, then use each proposal's `spec_fields` to split the **original input** into separate drawings. The computed `plan` is for review.

### Native objects and fallbacks

| Drawing mode | Doors and windows | Beams |
| --- | --- | --- |
| `auto` (default) | Native openings with a local sample DWG. Without one, guides leave walls uncut. | Native for axis-aligned beams matching the current section preset. Otherwise, two CAD lines clipped to column faces with a section label. |
| `strict` | Stops if native openings cannot be created. | Stops if a matching native beam cannot be created. |
| `detail` | Guides only. Walls remain uncut. | Two CAD lines with a section label. |

All modes use native Tianzheng walls and rectangular columns. Slabs and footings remain labelled CAD outlines even in `strict` mode. Geometric checks exclude structural analysis, reinforcement design and code compliance.

## Create a DWG on Windows

Start a licensed **AutoCAD 2024** session through Tianzheng T30 V1 Architecture (`TArch30V1`) or Structure (`TAsd30V1`). Save other work, open a blank drawing in multi-document mode (`SDI=0`) and leave the command line idle. Use a matching DWT with empty model space. Chinese annotations require `gbenor.shx` and `gbcbig.shx`.

In PowerShell, run the following from the repository root. Substitute your trusted DWT path.

```powershell
python -m venv .venv
$py = ".\.venv\Scripts\python.exe"
& $py -m pip install pywin32
$env:T30_ARCH_TEMPLATE = "C:\CAD-Templates\arch.dwt"
& $py -I -B -X utf8 scripts\t30.py status
```

For structural work, set `T30_STRUCT_TEMPLATE` to your DWT. Alternatively, set `T30_ROOT` to the parent of `TArchT30V1`, `TAsdT30V1` or `TAsdT30V2` to find `sys24x64\acad.dwt` in the relevant folder. Explicit paths take precedence.

**For native openings**, set `T30_OPENINGS` to the absolute path of a trusted millimetre DWG. Use insertion base `(0, 0, 0)` and exactly three native objects in model space. Draw a centred wall along the positive X direction at Y = 0 and base elevation 0, then place one ordinary door and one ordinary window on it. Invalid sample contents stop the job. Check door handing and swing in the result.

For the meeting room, confirm `status` reports `"ready": true` and `"mode": "architecture"`. This command **creates a new drawing**. Avoid switching documents while it runs.

```powershell
& $py -I -B -X utf8 scripts\t30.py draw examples\architecture.json
```

Each run has its own folder under `~/AutoCAD-Drafts` or `T30_OUTPUT`. Check `ok`, `native` and `warnings`, confirm `reopened` matches `file`, then open `report` for details. After a failure or timeout, inspect the CAD command line and any intermediate drawings before retrying.

## Optional MCP server

Install the MCP Python SDK in the same environment with `& $py -m pip install "mcp>=2.3,<3"`. Register [scripts/server_t30.py](scripts/server_t30.py) as a stdio server. Adapt the absolute paths in this example and pass the same template settings to the server process.

```toml
[mcp_servers.tianzheng]
command = 'C:\Skills\autocad-drafting\.venv\Scripts\python.exe'
args = ['-I', '-B', '-X', 'utf8', 'C:\Skills\autocad-drafting\scripts\server_t30.py']
tool_timeout_sec = 310
env = { T30_ROOT = 'C:\Tangent' }
```

Call `t30_preview` with `spec` and optional `discipline` and `mode`. Check the live session with `t30_status`. To create a DWG, call `t30_draw_architecture` or `t30_draw_structure` with the original single-discipline `spec` and optional `mode`.

## Tests and licence

Run the offline suite with `python -B -m unittest discover -s scripts -v`. Live output depends on local templates, language settings and command presets. Check a sample drawing in your own environment before using the tool for project work.

This independent community project is available under the [MIT licence](LICENSE). [TianZheng-ai-plugin](https://github.com/Yzm889/TianZheng-ai-plugin) informed the early workflow. The public version runs independently. Autodesk and Tianzheng software, fonts, drawings and proprietary templates are excluded.
