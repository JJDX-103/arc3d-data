# ARC3D data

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
