# 彩虹岛「彩虹大冒险」助手 | AI 骰子与卡牌策略推荐

[한국어](../../README.md) · [English](README.en.md) · [日本語](README.ja.md) · **简体中文** · [繁體中文](README.zh-TW.md)

这是一款为《彩虹岛》的「彩虹大冒险」玩法提供骰子和卡牌行动建议的网页应用。支持三种模式：**辅助**模式读取你共享的游戏画面，**手动**模式由你填写游戏状态，**自动**模式在应用内模拟你选择的掷骰子或用牌操作。实际游戏仍需由你亲自操作。

辅助模式提供韩语、英语、日语和中文的**语音提示**，可选择女声或男声。下载前可以查看语音包的大小，也可以将其保存在浏览器中或删除已保存的语音包。提示音频均使用 Gemini 3.8 Flash TTS 提前合成。

## 选择模型

- **LYRA · v2：** 在 CPU 或 GPU 上结合神经网络与单步搜索评估行动。运行设备设为自动时优先使用 GPU，无法使用时切换到 CPU。
- **VELA · v5.1：** 在 CPU 上推演后续局面评估行动，局面接近时搜索更深。与 v5 使用相同的价值模型，并改进了搜索。
- **X36 · G3：** 在 CPU 或 GPU 上反复模拟，比较不同选择。

<table>
<thead>
<tr><th nowrap>模型</th><th nowrap align="right">平均得分</th><th nowrap>统计方式</th></tr>
</thead>
<tbody>
<tr><td nowrap><b>LYRA · v2</b></td><td nowrap align="right">约 1,880.1 分</td><td nowrap>调整后平均</td></tr>
<tr><td nowrap><b>LYRA · v2</b> 深度搜索</td><td nowrap align="right">约 1,881.0 分</td><td nowrap>调整后平均</td></tr>
<tr><td nowrap><b>VELA · v5.1</b></td><td nowrap align="right">约 1,881.0 分</td><td nowrap>调整后平均</td></tr>
<tr><td nowrap><b>X36 · G3</b></td><td nowrap align="right">约 1,860.0 分</td><td nowrap>原始平均</td></tr>
</tbody>
</table>

- **平均得分：** 来自不同评测，仅供参考。调整后平均是利用鞅控制变量（Martingale CV），减小骰子和卡牌运气造成的误差后得到的估计值。
- **深度搜索：** LYRA 的可选设置，每次判断可能需要数秒以上。其他得分均按默认设置计算。
- **首次使用：** 模型文件大小为 VELA 约 **70 MB**，LYRA 约 **68 MB**。访问在线网站时，如果同意保存在浏览器中，下次即可直接使用。
- **建议可用内存：** VELA 约 1.5 GB，LYRA（CPU）约 1 GB，LYRA（GPU）约 2 GB 内存和 500 MB 显存。LYRA 按“中等”用量计算，深度搜索或“高”用量可能需要更多。
- **预计最终得分：** 始终按照所选模型的建议行动时的预测得分。
- **不使用建议：** 取消模型选择即可。

## 在本机运行

安装 **Node.js 22 或更高版本**后，无需另行安装依赖包或构建项目即可运行。

1. 下载并解压项目。
2. 从下方的 **GitHub Releases** 下载所需模型，**不要解压模型文件**，直接放到对应路径。如果只使用 X36 · G3，可以跳过此步骤。
   - **[VELA v5.1](https://github.com/alfm201/adventure/releases/tag/vela-v5)：** `vela-v5.bin.gz` → `public/models/vela-v5/vela-v5.bin.gz`
   - **[LYRA v2](https://github.com/alfm201/adventure/releases/tag/lyra-v2)：** `lyra-v2.bin.gz` → `public/models/lyra-v2/lyra-v2.bin.gz`
3. 在项目文件夹中打开终端，运行以下命令：

   ```sh
   node scripts/serve.mjs
   ```

4. 在浏览器中打开 **[http://127.0.0.1:4173/](http://127.0.0.1:4173/)**。也可以通过 `PORT` 环境变量指定其他端口。

也可以使用 `npm start` 启动。使用期间请保持终端开启，退出时按 `Ctrl+C`。不支持双击 `index.html`、通过 `file://` 直接打开的方式。

## 模型下载与使用

本项目自有的 VELA、LYRA 模型可自由用于其他服务。模型包中第三方组件的使用与再分发条件，请参阅[许可证与使用许可说明](../../LICENSING.md)（英语）。

模型文件可从 [GitHub Releases](https://github.com/alfm201/adventure/releases) 或 Cloudflare 下载。使用 Cloudflare 时，请向以下地址发送 `GET` 请求。

- **VELA v5.1：** [/models/vela-v5/vela-v5.bin.gz](https://adventure.alfm201.workers.dev/models/vela-v5/vela-v5.bin.gz)
- **LYRA v2：** [/models/lyra-v2/lyra-v2.bin.gz](https://adventure.alfm201.workers.dev/models/lyra-v2/lyra-v2.bin.gz)

LYRA 模型包内的 `LICENSES.txt` 包含第三方运行时的许可证声明。再分发模型包时，请保留此文件。

如果单个服务每天产生数千次或更多模型下载请求，希望您能自行托管模型文件并向用户提供下载，感谢理解与支持。

## 使用帮助

操作方法和快捷键可以在应用的**帮助**中查看。遇到问题时，请点击帮助页面底部的**保存诊断信息 → 保存文件**，将保存的文件和问题发生时的情况一并提供。诊断文件不会自动发送。

浏览器会自动缓存页面图片，更新时只重新下载有变化的图片。如果要修改图片，请参阅[图片缓存说明](../../src/content/IMAGE_CACHE.md)（韩语）。

## 模型研究与构建

- **[研究概览](../../research/README.md)（英语）：** X36 → VELA → LYRA 的演进与评测结果
- **[复现指南](../../research/reproduction/README.md)（英语）：** 模型生成、训练与转换
- **[环境与计算量](../../research/topics/environment.md)（韩语）：** 游戏的数学模型（有限资源 MDP）、状态空间、搜索分支数及 Oracle 实验
- **各版本报告（韩语）：** VELA [v5.1](../../research/vela-v5.1/report-ko.md) · [v5](../../research/vela-v5/report-ko.md) · [v4.3](../../research/vela-v4.3/report-ko.md) · [v4.2](../../research/vela-v4.2/report-ko.md)；LYRA [v2](../../research/lyra-v2/report-ko.md) · [v1](../../research/lyra-v1/report-ko.md)
- **[构建指南](../../src/policies/vela/native/README.md)（韩语）：** 构建 VELA 的 WASM 运行文件

[AI 游戏策略分析报告（PDF，英文）](../reports/Adventure_AI_Play_Strategy_Analysis_en.pdf)：通过对实际对局记录的事后分析，回答“AI 为什么推荐这一步”，并用数据检验这些推荐的可信程度。

## 许可证

本仓库的代码和文档采用 [0BSD](../../LICENSE) 许可证。已明确列出的第三方组件，以及附有其他许可证或版权声明的部分，仍遵循各自的条款。作者的 AI 模型和原创图片 `81.png`、`82.png` 也允许商业使用、修改和再分发，无需署名或另行取得许可。对于 Gemini 合成的语音，作者仅在其拥有的权利范围内另行授予使用许可。

其他游戏图片和从游戏画面中提取的识别模板不在上述授权范围内。再分发外部库时，须保留相应的许可证和声明。具体授权范围，以及语音和模型包的相关条件，请参阅[许可证与使用许可说明](../../LICENSING.md)（英语）。
