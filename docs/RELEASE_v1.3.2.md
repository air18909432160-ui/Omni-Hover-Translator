### 本次修复

- 网页和内置 PDF 阅读器里，划词后点气泡外即可收起译文和高亮。移开鼠标仍可继续阅读。点击“固定气泡”后，点空白处会保留气泡，按 Esc 或点 × 可关闭。
- 拖选过程中暂停悬停翻译，避免还没松开鼠标就请求整句。重新划词可以直接换内容，关闭划词翻译开关会收起当前划词气泡。
- 快捷面板修改原文、切换语言后清空旧译文。翻译过程中打开历史记录，旧请求不会覆盖刚选中的内容。

### 安装与升级

下载下方的 **Omni-Hover-Translator-1.3.2-Edge.zip** 并解压。需要 Edge 或 Chrome 150 及以上版本。

- **升级**时将解压出的文件覆盖到原扩展目录，保持 `manifest.json` 的路径不变。在 `edge://extensions` 或 `chrome://extensions` 重新加载扩展，再刷新网页或重新打开 PDF。无需卸载。
- **首次安装**时开启开发人员模式，点击“加载解压缩的扩展”，选择直接包含 `manifest.json` 的文件夹。打开完整设置，填写自己的 DeepL API Key 或配置 LibreTranslate。

[安装与使用说明](https://github.com/air18909432160-ui/Omni-Hover-Translator/blob/v1.3.2/docs/EDGE_INSTALL.md)
