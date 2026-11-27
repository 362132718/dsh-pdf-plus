# Changelog

## 0.1.3 — 2026-11-27

- **解析失败回落 pdfjs**：`extractText()` 在自研解析器抛错（`no pages found (unsupported page tree)`，上游 issue #3）或取不到任何文字时改用 pdfjs；`renderPage()` 在 auto 模式下的 sysfont 渲染失败时同样回落 pdfjs。pdfTeX/LaTeX 这类未内嵌标准 14 字体的 PDF 由此可正常取字（实测 libtasn1.pdf 189 字符、shared-mime-info-spec.pdf 1401 字符）。
- 自研解析器仍是未内嵌字体 PDF 的首选路径，行为不变。

## 0.1.2 — 2026-11-27

社区维护分支的首个版本，基于上游 `@zhtx2026/dsh-pdf@0.1.1`。

### 修复

- **hoisted 布局加载失败**（上游 issue #5）：`lib/pdf-core.js` 不再拼接 `PKG_ROOT/node_modules/pdfjs-dist`，改为 `createRequire(import.meta.url).resolve('pdfjs-dist/legacy/build/pdf.mjs')`；cmaps / standard_fonts 目录由解析结果推导。pnpm hoisted、隔离、嵌套依赖三种布局均可用。
- **系统字体表恒为空**：`GlobalFonts.registerFromPath()` 返回 boolean，旧代码对其 `for..of` 必然抛 TypeError 并被 `catch` 吞掉。改为一律从 `GlobalFonts.families` 读取真实 family（含 `{family, styles}` 对象形态）。
- **Linux / macOS 无字体**：`FONT_FILES` 增加 Linux（Noto CJK、DejaVu、Liberation）与 macOS（PingFang、Songti、Arial）路径；候选缺失时按 `FONT_DIRS` 目录递归兜底（限 120 个文件、仅匹配常见字体名）。
- **中文 family 映射**：`pdfFontToFamily()` 候选加入 Noto Serif/Sans CJK SC 与 JP、Source Han、AR PL UMing/UKai、WenQuanYi 等；无任何已注册字体时回落到第一个可用 family 而不是写死 `Arial`。

### 验证

- `npm test`：6/6 通过（含双引擎渲染、未内嵌字体回归）。
- 模拟 hoisted 布局（插件目录下无 `node_modules`）导入成功，注册字体 234 个，其中含 `Noto Sans CJK JP` / `Noto Serif CJK JP` / `AR PL UMing CN` / `AR PL UKai CN` / `WenQuanYi Zen Hei`。

### 未改动

- 双引擎策略、工具签名、依赖版本（`pdfjs-dist@4.10.38`、`@napi-rs/canvas@0.1.68`）与上游一致。
- 上游 issue #7（WPS 导出 PDF 乱码）与 #3（部分 PDF 整篇空白）属解析逻辑问题，本版本未处理。
