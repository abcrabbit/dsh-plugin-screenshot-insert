# 截屏标注插入

在输入框的提示词增强按钮旁增加一个浅绿色截屏按钮：可跨屏幕区域截图（截图时自动隐藏 DSH）或从窗口列表选择任意窗口截图，加矩形/箭头标注后点“确定”才插入输入框。

Adds a light-green screenshot button beside the composer's prompt Enhance button. Capture cross-screen regions (hiding DSH during the shot) or pick any open window, mark it with rectangles and arrows, and confirm to insert the annotated image into the composer.

## 安装

**方式一（推荐）**：在 DSH 插件的「发现」页添加索引源

```
https://raw.githubusercontent.com/abcrabbit/dsh-plugin-index/main/index.json
```

然后搜索并安装本插件。

**方式二（手动）**：下载本仓库，在 DSH「设置 → 插件 → 添加插件 → 本地目录」中选择本目录。

## 兼容性

- DSH 0.4.1 系列（在 `0.4.1-alpha.1` 上验证；插件声明 `engines.dsh: ^0.4.1-alpha.1`）；DSH 0.4.0 及更早版本请使用整包 v1.6.0
- 许可证：MIT
## 注意事项

macOS 首次使用需在「系统设置 → 隐私与安全性 → 屏幕录制」中授权 DSH。