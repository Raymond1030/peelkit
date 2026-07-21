# ✂ PeelKit

**把一张"图组"大图剥成一套透明背景 PNG 切件。**
Peel a multi-part image sheet into individual transparent PNGs — right in your browser.

**🔗 在线使用：<https://raymond1030.github.io/peelkit/>**

![PeelKit 界面截图](assets/screenshot.png)

AI 生成的宠物拆件图、角色部件表（character sheet）、贴纸组、表情包合集——经常是一张大图上平铺着几十个素材。PeelKit 自动检测每个素材的边界，抠掉背景，一键导出成 `part_01.png`、`part_02.png`… 的透明 PNG 压缩包。

![切件效果：透明背景 PNG](assets/cutout-demo.png)

## 特点

- **零安装、纯本地**：单个 HTML 文件，全部处理在浏览器里完成。图片不会上传到任何服务器，断网也能用。
- **自动检测**：估计背景色 → 前景连通域分析 → 自动框出每个部位；成对的小件（两只耳朵、两团腮红）自动合并成一框；图上的文字标签自动排除。
- **手动可控**：自动检测不可能 100% 准——所以框可以点选、多选、合并、排除、恢复，还能直接拖拽补画、调整大小，右侧实时预览所见即所得。
- **聪明的抠图**：从框边缘向内泛洪填充，只把与外部连通的背景变透明——白猫肚子这种颜色接近背景的**内部**区域不会被误抠；边缘保留抗锯齿软过渡。

## 使用

1. 打开 [在线页面](https://raymond1030.github.io/peelkit/)（或下载 `index.html` 双击打开）
2. 把图拖进页面，或点击选择文件，或直接 <kbd>⌘V</kbd> 粘贴截图
3. 检查检测框，必要时微调，点 **导出 ZIP**

### 参数

| 参数 | 作用 |
|---|---|
| 背景容差 | 颜色与背景差多少才算前景。背景有噪点/渐变时调大 |
| 合并距离 | 相距多近的碎块合成一个框。成对部位没合并时调大 |
| 最小面积 | 过滤小于此面积的杂点 |
| 自动排除文字标签 | 把细长、深色的文字行标成排除（虚线框） |

### 框操作

| 操作 | 方式 |
|---|---|
| 选中 / 多选 | 点击 / <kbd>Shift</kbd>+点击 |
| 合并所选 | 按钮或 <kbd>M</kbd> |
| 排除 / 删除所选 | 按钮或 <kbd>⌫</kbd> |
| 恢复被排除的框 | 点击虚线框（眉毛等细长深色部位偶尔会被误判成文字，点一下就回来） |
| 补画新框 | 在空白处拖拽 |
| 移动 / 调整大小 | 拖拽框内 / 拖拽框角 |
| 单独下载某一件 | 点击右侧预览缩略图 |

## 工作原理

1. 采样图片边框像素，取中位数估计背景色
2. 按颜色距离生成前景掩码，距离变换 + 阈值实现"膨胀合并"
3. 连通域标记得到候选框（包围盒按未膨胀的原始像素统计，保证紧致）
4. 启发式识别文字行（细长 + 深色 + 低高度）标记排除
5. 导出时对每个框从边缘泛洪标记外部背景 → 透明，边缘按颜色距离做 smoothstep 软 alpha

全部用原生 Canvas / TypedArray 实现，无任何依赖；ZIP 打包器也是内嵌实现（store 模式 + CRC32）。

## English

PeelKit splits a sheet of tiled image assets (AI-generated character part sheets, sticker packs, sprite sheets on a plain background) into individual transparent-background PNGs. Everything runs locally in your browser — no upload, no install, works offline. Auto-detection via background-color estimation + connected components, with full manual control (merge / exclude / redraw boxes) and one-click ZIP export.

**Try it: <https://raymond1030.github.io/peelkit/>**

## License

[MIT](LICENSE)
