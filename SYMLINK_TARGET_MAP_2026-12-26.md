# `wanchuang` 软连接与真实目标映射（2026-12-26）

本文档以硬盘上已经发布的压缩包为依据，不依赖当前工作目录中的软连接是否仍然有效。合并基线包与增量包后，共发现 19 个软连接：13 个绝对路径链接、6 个相对路径链接。逐项检查目标成员及其目录内容后，19 个软连接的目标均已上传，缺失项为 0，因此不需要补充数据压缩包。

## 归档与还原顺序

1. [2026-12-25 基线 Release](https://github.com/JJDX-103/arc3d-data/releases/tag/data-2026-12-25) 中的 `wanchuang.tar.zst.part-000`、`wanchuang.tar.zst.part-001`。
2. [2026-12-26 增量 Release](https://github.com/JJDX-103/arc3d-data/releases/tag/wanchuang-incremental-2026-12-26) 中的 `wanchuang-incremental-20261225-to-20261226.tar.zst`。

增量包覆盖基线包中的同名路径。例如 `Checkpoint_b_input/checksums.sha256` 在基线中指向 `checksums_v013.sha256`，应用增量后指向 `checksums_v014.sha256`。

## 路径别名

下表使用以下别名减少重复。`$W` 是解压根目录下的 `wanchuang` 目录：

```text
$W       = wanchuang
$B       = $W/Checkpoint_b_input
$A       = $W/checkpoint_a_input
$DATA    = $A/datasets/ground_17_raw_mathes15
$INPUTS  = $A/runtime/inputs
$INGEST  = $A/runtime/projects/ingest/ground_17_raw_mathes15_20261225
$GROUND  = $B/runtime/projects/lead_ground/ground_17_raw_mathes15_20261225
$PREVIEW = $B/runtime/projects/lead_preview/ground_17_raw_mathes15_20261225
```

## 完整映射表

`原始目标` 中的 `absolute-archive` 在归档中保存为 `/root/autodl-tmp/mzf/` 加“真实目标”的完整归档路径。`F/D/L` 分别表示目标树中的普通文件、目录和符号链接数量，包含目标根目录本身。

| ID | 软连接路径 | 原始目标 | 真实目标（归档内） | 内容 F/D/L | 提供包 | 完整 |
| --- | --- | --- | --- | ---: | --- | --- |
| L01 | `$B/checksums.sha256` | checksums_v014.sha256 | `$B/checksums_v014.sha256` | 1 / 1/0/0 | 增量包 | 是 |
| L02 | `$B/datasets/ground_17_raw_mathes15` | `absolute-archive` | `$DATA` | 51 / 46/5/0 | 基线包 | 是 |
| L03 | `$B/inputs` | ../checkpoint_a_input/runtime/inputs | `$INPUTS` | 1696 / 1493/203/0 | 基线包 | 是 |
| L04 | `$B/preview00` | `absolute-archive` | `$PREVIEW/outputs/preview00` | 2 / 1/1/0 | 基线包 | 是 |
| L05 | `$B/preview01` | `absolute-archive` | `$PREVIEW/outputs/preview01` | 2 / 1/1/0 | 基线包 | 是 |
| L06 | `$B/preview02` | `absolute-archive` | `$PREVIEW/outputs/preview02` | 2 / 1/1/0 | 原包 1，增量 0，覆盖 1 | 是 |
| L07 | `$B/preview03` | `absolute-archive` | `$PREVIEW/outputs/preview03` | 2 / 1/1/0 | 增量包 | 是 |
| L08 | `$B/preview04` | `absolute-archive` | `$PREVIEW/outputs/preview04` | 2 / 1/1/0 | 增量包 | 是 |
| L09 | `$B/preview05` | `absolute-archive` | `$PREVIEW/outputs/preview05` | 2 / 1/1/0 | 增量包 | 是 |
| L10 | `$B/project` | runtime/projects/lead_ground/ground_17_raw_mathes15_20261225 | `$GROUND` | 895 / 823/71/1 | 原包 699，增量 195，覆盖 1 | 是 |
| L11 | `$GROUND/data` | `absolute-archive` | `$DATA` | 51 / 46/5/0 | 基线包 | 是 |
| L12 | `$PREVIEW/data` | `absolute-archive` | `$DATA` | 51 / 46/5/0 | 基线包 | 是 |
| L13 | `$PREVIEW/derived/cameras/camera_specs_v001.json` | camera_specs_v002.json | `$PREVIEW/derived/cameras/camera_specs_v002.json` | 1 / 1/0/0 | 基线包 | 是 |
| L14 | `$B/runtime/workspaces/lead_ground/lead_ground/ground_17_raw_mathes15_20261225` | `absolute-archive` | `$GROUND` | 895 / 823/71/1 | 原包 699，增量 195，覆盖 1 | 是 |
| L15 | `$B/runtime/workspaces/lead_preview/lead_preview/ground_17_raw_mathes15_20261225` | `absolute-archive` | `$PREVIEW` | 926 / 841/83/2 | 原包 664，增量 258，覆盖 4 | 是 |
| L16 | `$B/verification.json` | verification_v002.json | `$B/verification_v002.json` | 1 / 1/0/0 | 基线包 | 是 |
| L17 | `$B/workspace` | runtime/workspaces/lead_ground/lead_ground | `$B/runtime/workspaces/lead_ground/lead_ground` | 32 / 14/17/1 | 基线包 | 是 |
| L18 | `$A/ingest/ground_17_raw_mathes15_20261225` | `absolute-archive` | `$INGEST` | 26 / 15/10/1 | 基线包 | 是 |
| L19 | `$INGEST/data` | `absolute-archive` | `$DATA` | 51 / 46/5/0 | 基线包 | 是 |

说明：内容数量列的整数是目标树条目总数，后面的三元组是 `F/D/L`。例如 `2 / 1/1/0` 表示 1 个文件、1 个目录、0 个软连接。

## 绝对链接的可移植处理

原目录中的 13 个绝对链接都指向 `/root/autodl-tmp/mzf/wanchuang/...`。在相同路径恢复时可以直接使用；如果恢复到其他目录或机器，目标仍存在，但绝对链接会断。可在解压根目录运行以下命令，把绝对链接改成相对链接：

```bash
python - <<'PY'
import csv, os
from pathlib import Path

with open('SYMLINK_TARGET_MAP_2026-12-26.tsv', newline='') as f:
    rows = list(csv.DictReader(f, delimiter='\t'))

for row in rows:
    if not row['link_kind'].startswith('absolute'):
        continue
    link = Path(row['link_path'])
    if not link.is_symlink():
        raise RuntimeError(f'Not a symlink: {link}')
    link.unlink()
    os.symlink(row['portable_relative_target'], link)
PY
```

该命令只替换 `link_kind=absolute-archive` 的符号链接，不复制或删除任何真实目标文件。

## 机器可读文件

- `SYMLINK_TARGET_MAP_2026-12-26.tsv`：19 个软连接的完整原始目标、归档内规范目标、相对目标、目标类型及内容覆盖情况。
- `symlink-audit-2026-12-26.json`：从两个压缩包成员表计算出的原始审计结果。
