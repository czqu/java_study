# docs/_assets · 全库图片资源

本目录集中存放 `docs/` 下各主题文档引用的图片：

- 图片按内容 SHA-256 去重、以内容哈希命名（`<hash>.<ext>`），由 `docs/_assets/manifest.tsv` 记录“图片文件 → 原始 URL → 最终字节数”。
- 为控制体积，位图（PNG/JPG/WebP/BMP）统一转成 WebP（最大宽度 1600px、质量 75；二次压缩对大图进一步限制为 1280px / 质量 62；若转换后反而更大则保留原图）；GIF 动图转为动画 WebP（最大宽度 640px、10fps、质量 42）或保留原 GIF；SVG 保留原文件。
- 文档正文中的图片链接已改写为相对本目录的本地路径（如 `../../../_assets/xxxxxxxx.webp`），离线即可正常预览。
- 未能下载的图片（上游原仓库 404/403/防盗链/非图片响应，以及 shields.io 等动态徽章）保留原外链，详见各目录 `SOURCES.md` 与根目录 `SOURCES.md`。
- 图片版权归各原仓库作者所有，许可证随原文档（见各主题目录 `licenses/` 与 `SOURCES.md`）。
