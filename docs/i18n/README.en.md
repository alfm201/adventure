# La Tale Adventures Helper | AI Dice & Card Strategy Recommendations

[한국어](../../README.md) · **English** · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

A web app that helps you choose your next dice or card action in La Tale Adventures. **Assist** reads the game screen you share, **Manual** lets you enter the game state yourself, and **Automatic** simulates the dice rolls and card actions you choose. You still control the actual game yourself.

Assist mode offers **voice guidance** in Korean, English, Japanese and Chinese, with female and male voices. You can check a voice pack's size before downloading it, then choose whether to keep it in browser storage. Saved packs can be deleted at any time. The prerecorded AI voices were generated with Gemini 3.8 Flash TTS.

## Choose a model

- **LYRA · v2:** Evaluates actions with a neural network and 1-step search on CPU or GPU. Automatic device selection tries the GPU first and falls back to CPU.
- **VELA · v5.1:** Evaluates future states on CPU and searches deeper in close decisions. It uses the same value model as v5 with an improved search.
- **X36 · G3:** Compares actions through repeated simulations on CPU or GPU.

<table>
<thead>
<tr><th nowrap>Model</th><th nowrap align="right">Average score</th><th nowrap>Mean type</th></tr>
</thead>
<tbody>
<tr><td nowrap><b>LYRA · v2</b></td><td nowrap align="right">About 1,880.1</td><td nowrap>Adjusted mean</td></tr>
<tr><td nowrap><b>LYRA · v2</b> Deep search</td><td nowrap align="right">About 1,881.0</td><td nowrap>Adjusted mean</td></tr>
<tr><td nowrap><b>VELA · v5.1</b></td><td nowrap align="right">About 1,881.0</td><td nowrap>Adjusted mean</td></tr>
<tr><td nowrap><b>X36 · G3</b></td><td nowrap align="right">About 1,860.0</td><td nowrap>Raw mean</td></tr>
</tbody>
</table>

- **Average scores:** Reference figures from different evaluations. Adjusted means use a martingale control variate (Martingale CV) to reduce error caused by dice and card luck.
- **Deep search:** An option for LYRA that can take several seconds or more per decision. The other scores use default settings.
- **First use:** The model file is about **70 MB** for VELA and **68 MB** for LYRA. On the hosted site, you can let your browser save it for later visits.
- **Recommended free memory:** About 1.5 GB for VELA, 1 GB for LYRA on CPU, and 2 GB of RAM plus 500 MB of VRAM for LYRA on GPU. LYRA figures are for Medium usage; Deep search or High usage may need more.
- **Expected final score:** A prediction of your result if you follow the selected model's recommendations to the end.
- **Without recommendations:** Cancel model selection to use the app on its own.

## Run on your PC

With **Node.js 22 or later**, no package installation or build is required.

1. Download and extract the project.
2. Download your chosen model from **GitHub Releases** and place it at the following path **without extracting it**. Skip this step if you only use X36 · G3.
   - **[VELA v5.1](https://github.com/alfm201/adventure/releases/tag/vela-v5):** `vela-v5.bin.gz` → `public/models/vela-v5/vela-v5.bin.gz`
   - **[LYRA v2](https://github.com/alfm201/adventure/releases/tag/lyra-v2):** `lyra-v2.bin.gz` → `public/models/lyra-v2/lyra-v2.bin.gz`
3. Open a terminal in the project folder and run:

   ```sh
   node scripts/serve.mjs
   ```

4. Open **[http://127.0.0.1:4173/](http://127.0.0.1:4173/)** in your browser. You can set a different port with the `PORT` environment variable.

You can also use `npm start`. Keep the terminal open while using the app; press `Ctrl+C` to stop it. Opening `index.html` directly with `file://` is not supported.

## Download and reuse models

Our VELA and LYRA models may be freely used in other services. See [Licensing and permissions](../../LICENSING.md) for terms covering third-party components included in the packages.

Model files are available from [GitHub Releases](https://github.com/alfm201/adventure/releases) and Cloudflare. For Cloudflare, send a `GET` request to one of these addresses:

- **VELA v5.1:** [/models/vela-v5/vela-v5.bin.gz](https://adventure.alfm201.workers.dev/models/vela-v5/vela-v5.bin.gz)
- **LYRA v2:** [/models/lyra-v2/lyra-v2.bin.gz](https://adventure.alfm201.workers.dev/models/lyra-v2/lyra-v2.bin.gz)

The LYRA package includes third-party runtime notices in `LICENSES.txt`. Keep this file when redistributing the package.

If a single service generates several thousand or more model download requests per day, we would appreciate it if you hosted the model files yourself.

## Help

Open **Help** in the app for controls and keyboard shortcuts. If something goes wrong, choose **Save diagnostics → Save file** at the bottom of Help, then share the file along with a description of the problem. Diagnostic files are not sent automatically.

Your browser caches the images automatically and downloads only the ones that change in an update. If you edit the images, see the [image cache guide](../../src/content/IMAGE_CACHE.md) (Korean).

## Model research and builds

- **[Research overview](../../research/README.md):** The path from X36 to VELA and LYRA, with evaluation results
- **[Reproduction guide](../../research/reproduction/README.md):** Model generation, training and conversion
- **[Environment and computational cost](../../research/topics/environment.md) (Korean):** The game as a finite-resource MDP, its state space, search branching and Oracle experiments
- **Reports (Korean):** VELA [v5.1](../../research/vela-v5.1/report-ko.md) · [v5](../../research/vela-v5/report-ko.md) · [v4.3](../../research/vela-v4.3/report-ko.md) · [v4.2](../../research/vela-v4.2/report-ko.md); LYRA [v2](../../research/lyra-v2/report-ko.md) · [v1](../../research/lyra-v1/report-ko.md)
- **[Build guide](../../src/policies/vela/native/README.md) (Korean):** Building the VELA WASM runtime

[AI play strategy analysis (PDF)](../reports/Adventure_AI_Play_Strategy_Analysis_en.pdf): A report that answers "Why did the AI recommend this move?" with a post-hoc analysis of real game records, and measures how far those recommendations can be trusted.

## License

Code and documentation in this repository are licensed under [0BSD](../../LICENSE), except for identified third-party components and portions carrying separate license or copyright notices, which retain their applicable terms. The author's AI models and original images `81.png` and `82.png` may also be used, modified and redistributed commercially without attribution or additional permission. Gemini-generated voice recordings have a separate permission grant limited to rights held by the author.

Other game images and recognition templates extracted from game screens are excluded from these grants. Third-party libraries retain their respective licenses and notices. See [Licensing and permissions](../../LICENSING.md) for the scope and the conditions for voices and bundled model packages.
