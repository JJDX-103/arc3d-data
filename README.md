# ARC3D data

## `ds-learn` 提示词（2026-12-26）

当前 [`ds-learn/prompt`](ds-learn/prompt) 目录直接保存在仓库中，共 34 个文本提示词。
其中 27 个 `*2.txt` 文件是「从原始观测构建第一版 Spec」的通用提示词，可从
[`index2.txt`](ds-learn/prompt/index2.txt) 进入；原有 7 个专题提示词如下：

- [`curb.txt`](ds-learn/prompt/curb.txt)：路缘与便道第一版 Spec 构建提示词
- [`facility.txt`](ds-learn/prompt/facility.txt)：路边公共设施与街道家具第一版 Spec 构建提示词
- [`guide-board.txt`](ds-learn/prompt/guide-board.txt)：道路标牌、街道名称牌与步行指引牌第一版 Spec 构建提示词
- [`lamp.txt`](ds-learn/prompt/lamp.txt)：路灯、交通信号灯与行人过街信号设施第一版 Spec 构建提示词
- [`traffic-marking.txt`](ds-learn/prompt/traffic-marking.txt)：地面标线 Spec 构建流程
- [`tree.txt`](ds-learn/prompt/tree.txt)：树木第一版 Spec 构建提示词
- [`vegetation.txt`](ds-learn/prompt/vegetation.txt)：地被、草地、灌木与绿篱第一版 Spec 构建提示词

## 2026-12-26 `wanchuang` 增量更新

相对于 2026-12-25 基线，本次检测到 435 个新增普通文件、3 个新增符号链接、
38 个新增目录，以及 11 个修改文件和 1 个修改符号链接；没有删除项。相关文件已打包到
[wanchuang-incremental-2026-12-26](https://github.com/JJDX-103/arc3d-data/releases/tag/wanchuang-incremental-2026-12-26)，
原压缩包和原 Release 均未修改。

- [增量压缩包](https://github.com/JJDX-103/arc3d-data/releases/download/wanchuang-incremental-2026-12-26/wanchuang-incremental-20261225-to-20261226.tar.zst)
- [完整使用与恢复指南](INCREMENTAL_UPDATE_2026-12-26.md)
- [488 项完整变更清单](https://github.com/JJDX-103/arc3d-data/releases/download/wanchuang-incremental-2026-12-26/CHANGE_MANIFEST.tsv)
- [SHA-256 校验文件](https://github.com/JJDX-103/arc3d-data/releases/download/wanchuang-incremental-2026-12-26/SHA256SUMS.txt)
- [19 个软连接的真实目标映射](SYMLINK_TARGET_MAP_2026-12-26.md)
- [机器可读映射 TSV](SYMLINK_TARGET_MAP_2026-12-26.tsv)

软连接审计合并了基线包和增量包：19 个软连接的目标均已上传，没有缺失原件，因此
不需要额外数据压缩包。13 个绝对链接在其他恢复位置会失效，映射文档提供了目标路径和
一键改为相对链接的方法。

在已经恢复的 2026-12-25 基线上应用增量：

```bash
zstd -d wanchuang-incremental-20261225-to-20261226.tar.zst -c | tar -xf -
```

## 2026-12-25 数据快照

`ds-learn` 和 `wanchuang` 两个目录的压缩归档发布在
[Data snapshot 2026-12-25](https://github.com/JJDX-103/arc3d-data/releases/tag/data-2026-12-25)。

大型附件由 GitHub Release 托管：

- [`ds-learn.tar.zst`](https://github.com/JJDX-103/arc3d-data/releases/download/data-2026-12-25/ds-learn.tar.zst)（约 34 MB）
- [`wanchuang.tar.zst.part-000`](https://github.com/JJDX-103/arc3d-data/releases/download/data-2026-12-25/wanchuang.tar.zst.part-000)（约 1.76 GiB）
- [`wanchuang.tar.zst.part-001`](https://github.com/JJDX-103/arc3d-data/releases/download/data-2026-12-25/wanchuang.tar.zst.part-001)（约 928 MiB）
- [`SHA256SUMS.txt`](https://github.com/JJDX-103/arc3d-data/releases/download/data-2026-12-25/SHA256SUMS.txt)
- [`RESTORE.md`](https://github.com/JJDX-103/arc3d-data/releases/download/data-2026-12-25/RESTORE.md)

下载后先校验：

```bash
sha256sum -c SHA256SUMS.txt
```

恢复目录：

```bash
zstd -d ds-learn.tar.zst -c | tar -xf -
cat wanchuang.tar.zst.part-000 wanchuang.tar.zst.part-001 \
  | zstd -d --long=31 -c \
  | tar -xf -
```

归档保留文件时间戳、权限、符号链接和嵌套的 `ARC3D/.git` 目录。
