# `wanchuang` 增量更新（2026-12-26）

本增量以 [Data snapshot 2026-12-25](https://github.com/JJDX-103/arc3d-data/releases/tag/data-2026-12-25)
中的 `wanchuang.tar.zst` 为基线，对比了 2026-12-26 的当前 `wanchuang` 目录。
原压缩包和原 Release 均未改动。

## 变化统计

| 项目 | 数量 |
| --- | ---: |
| 新增普通文件 | 435 |
| 新增符号链接 | 3 |
| 新增目录 | 38 |
| 修改普通文件 | 11 |
| 修改符号链接 | 1 |
| 删除项目 | 0 |
| 类型变化 | 0 |
| 仅修改时间戳、内容未变（不打包） | 1 |

增量压缩包包含 488 个条目：446 个普通文件、4 个符号链接和 38 个目录。
普通文件合计 1,637,225,953 字节（约 1.525 GiB），压缩后为
1,248,363,543 字节（约 1.163 GiB）。

增量压缩包：

- 文件：`wanchuang-incremental-20261225-to-20261226.tar.zst`
- SHA-256：`ee3ca3b282b2b8b80663bedbf7926735e0510722f18fe4a3e313a71ec20fe67d`
- Release：[wanchuang-incremental-2026-12-26](https://github.com/JJDX-103/arc3d-data/releases/tag/wanchuang-incremental-2026-12-26)

完整的 488 项清单见 `CHANGE_MANIFEST.tsv`。其中 `change` 列区分 `added` 和
`modified`，`sha256` 列为当前文件哈希或符号链接目标；修改项的最后一列还记录了
基线哈希或旧链接目标。

## 修改项目

内容被修改的 11 个普通文件为：

- `ARC3D/docs/spec_formats.md`
- `ARC3D/toolkit/__pycache__/specs.cpython-312.pyc`
- `ARC3D/toolkit/blender_modules/__pycache__/apply_static_v003.cpython-313.pyc`
- `ARC3D/toolkit/blender_modules/apply_static_v003.py`
- `ARC3D/toolkit/specs.py`
- `Checkpoint_b_input/GROUND_MARKINGS_SPEC.md`
- `Checkpoint_b_input/runtime/projects/lead_ground/ground_17_raw_mathes15_20261225/logs/main_logs.txt`
- `Checkpoint_b_input/runtime/projects/lead_preview/ground_17_raw_mathes15_20261225/logs/audit_render_preview02_gpu0.stdout`
- `Checkpoint_b_input/runtime/projects/lead_preview/ground_17_raw_mathes15_20261225/logs/bypasses.json`
- `Checkpoint_b_input/runtime/projects/lead_preview/ground_17_raw_mathes15_20261225/logs/main_logs.txt`
- `Checkpoint_b_input/runtime/projects/lead_preview/ground_17_raw_mathes15_20261225/outputs/preview02/overview_15views.jpg`

这里的前 11 项是普通文件；此外还有第 12 个修改项，即符号链接
`Checkpoint_b_input/checksums.sha256`，其目标从 `checksums_v013.sha256` 改为
`checksums_v014.sha256`。

## 下载与校验

从增量 Release 下载全部附件到同一目录，然后运行：

```bash
sha256sum -c SHA256SUMS.txt
```

## 恢复方法

如果尚未恢复 2026-12-25 的基线，需要先从原 Release 下载
`wanchuang.tar.zst.part-000` 和 `wanchuang.tar.zst.part-001`，放入一个空工作目录，
恢复基线：

```bash
cat wanchuang.tar.zst.part-000 wanchuang.tar.zst.part-001 \
  | zstd -d --long=31 -c \
  | tar -xf -
```

如果已经恢复过 2026-12-25 基线，可以从上一步开始。随后在同一工作目录应用增量：

```bash
zstd -d wanchuang-incremental-20261225-to-20261226.tar.zst -c | tar -xf -
```

增量包只含新增和修改条目，归档成员仍使用 `wanchuang/...` 路径，因此可以直接
覆盖旧基线。本次比较没有删除项或类型变化，应用后即可得到 2026-12-26 的完整目录，
不需要额外删除文件。

查看修改项：

```bash
awk -F '\t' 'NR > 1 && $1 == "modified" { print $3 }' CHANGE_MANIFEST.tsv
```

查看新增项：

```bash
awk -F '\t' 'NR > 1 && $1 == "added" { print $3 }' CHANGE_MANIFEST.tsv
```
