# HeSimpl Fonts (合简黑体 & 合简宋体)

HeSimpl Fonts 是一套基于[思源黑体](https://github.com/adobe-fonts/source-han-sans)与[思源宋体](https://github.com/adobe-fonts/source-han-serif)（简体版）开发的繁简转换字体。

该字体能够将繁体内容自动转换为简体，并深度利用 OpenType 技术特性，实现了基于上下文的“一繁多简”动态匹配功能，显著提升了繁简转换的精准度。

## 🛠 字体特性

### 1. 包含字族
*   **HeSimpl Sans (合简黑体)**
*   **HeSimpl Serif (合简宋体)**

### 2. 优势
*   **动态化匹配**：借助 OpenType 特性，字体能够自动在多个简体候选字中选择最准确的一个（如“乾坤”对应“乾坤”、“乾燥”对应“干燥”）。
*   **CJK 大字库**：继承了思源系列极广的字符覆盖率，确保在处理复杂 CJK 文本时几乎无缺字困扰。

### 3. 多格式支持
为适配不同的技术环境与应用场景，本字体同步提供以下字体格式：
*   **静态字体：** TTF (TrueType)、OTF (CFF)
*   **可变字体：** TTF (TrueType)、OTF (CFF2)

## 🖼 效果预览

以下对比图展示了繁体文本的呈现效果：

> **对比说明：** 下图中左侧为 **思源黑体/思源宋体 TC Regular**，右侧为 **合简黑体/合简宋体 Regular**。<br />
> 预览文本全部为繁体，取自[《水滸全傳》第三回](http://open-lit.com/html/lit/19/875.html)，重点展示了本字体对繁转简的自动转换效果。

![image](./pictures/Pic001.png)  
![image](./pictures/Pic002.png)  

## 📥 获取字体

您可以前往本项目的 [Releases 页面](https://github.com/GuiWonder/HeSimplFonts/releases) 下载预编译好的成品字体包。

## ⚖️ 开源授权

本字体项目遵循 [SIL Open Font License 1.1 (OFL-1.1)](./LICENSE.txt) 开源协议。您可以自由地商用、研究、修改及分发，详情请参阅项目中的 [LICENSE 文件](./LICENSE.txt)。

## 🤝 致谢

本项目的开发离不开以下开源项目的杰出贡献
* [Adobe](https://github.com/adobe-fonts) 和 [Google](https://fonts.google.com/noto/fonts) 联合开发的[思源黑体](https://github.com/adobe-fonts/source-han-sans)与[思源宋体](https://github.com/adobe-fonts/source-han-serif)
* [FontTools](https://github.com/fonttools/fonttools)
* [AFDKO](https://github.com/adobe-type-tools/afdko/)
* [Open Chinese Convert](https://github.com/BYVoid/OpenCC) 

## 👤 联系我

如有任何建议或反馈，欢迎通过以下方式联系：
*   **Email**: chunfengfly@outlook.com
