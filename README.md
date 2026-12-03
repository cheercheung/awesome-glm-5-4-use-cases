<div align="center">

<a href="https://www.zhipuai.cn/zh/news/164?utm_source=github&utm_medium=banner&utm_campaign=awesome-glm-5-4-use-cases&utm_content=readme_banner"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/banner/glm-5-4-use-cases-banner.png" alt="Awesome GLM-5.4 Use Cases" width="760"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE) [![Try GLM-5.4 in ZCode](https://img.shields.io/badge/Try_GLM--5.4_in_ZCode-2563EB)](https://zcode.z.ai/en?utm_source=github&utm_medium=badge&utm_campaign=awesome-glm-5-4-use-cases&utm_content=model_try)

[![English](https://img.shields.io/badge/English-111111)](README.md) [![Español](https://img.shields.io/badge/Espa%C3%B1ol-ffb703)](README_es.md) [![Português](https://img.shields.io/badge/Portugu%C3%AAs-2a9d8f)](README_pt.md) [![日本語](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-52b788)](README_ja.md) [![한국어](https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-4ea8de)](README_ko.md) [![Deutsch](https://img.shields.io/badge/Deutsch-f4a261)](README_de.md) [![Français](https://img.shields.io/badge/Fran%C3%A7ais-e76f51)](README_fr.md) [![Türkçe](https://img.shields.io/badge/T%C3%BCrk%C3%A7e-d62828)](README_tr.md) [![繁體中文](https://img.shields.io/badge/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-8338ec)](README_zh-TW.md) [![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-ef476f)](README_zh-CN.md) [![Русский](https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-577590)](README_ru.md)

</div>

## 🍌 Introduction

A curated collection of GLM-5.4 use cases for developers exploring creative coding, interactive demos and model evaluation.

Browse the projects by task, follow the original posts for context, and use the comparisons to choose your next experiment.

## 📊 Overview

- **96 selected GLM-5.4 cases** · including 57 model comparisons and coverage of 3D scenes, animation, game prototypes, cycling challenges and research.
- Each entry includes a source post, posting account, date, one practical takeaway and visual evidence.

> [!NOTE]
> Results and runtimes come from the authors’ own tests. Where authors used different tools or preview builds, the entry identifies that context.

<a id="quick-start"></a>
## ⚡ Quick Start

[Try GLM-5.4 in ZCode](https://zcode.z.ai/en?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-glm-5-4-use-cases&utm_content=browser_try). Sign in with the GLM Coding Plan in ZCode, select GLM-5.4, and start with a task from this collection. To compare runs, record the prompt, tools, reasoning setting and elapsed time.

## 📑 Menu

| Case | Category | What it shows | Type |
| --- | --- | --- | --- |
| [Pine cabin with day-night controls](#case-1) | 3D, Animation and Video | Generate a small scene with interactive lighting and weather. | Demo |
| [Australian outback diorama](#case-2) | 3D, Animation and Video | Block out a landscape with moving animals and sunset lighting. | Demo |
| [Blender lunar mission animation](#case-3) | 3D, Animation and Video | See how a code-driven animation stages a lunar mission. | Demo |
| [Flying pagoda from a dragon's perspective](#case-4) | 3D, Animation and Video | Generate a scene around a directed camera viewpoint. | Demo |
| [Mechanical watch model](#case-5) | 3D, Animation and Video | Inspect a generated mechanical object before testing a second model. | Demo |
| [Jacaranda house through the day](#case-6) | 3D, Animation and Video | Check whether a scene stays coherent under changing light. | Demo |
| [Unfinished 3D rocket launch](#case-7) | 3D, Animation and Video | Set a time limit for a complex 3D generation task. | Limit |
| [Floating voxel towers](#case-8) | 3D, Animation and Video | Inspect variety in a multi-object voxel scene. | Demo |
| [Beat-synced particle animation](#case-9) | 3D, Animation and Video | Check whether a generated animation meets its performance target. | Limit |
| [Lighthouse with a wireframe toggle](#case-10) | 3D, Animation and Video | Expose lighting and wireframe controls in a generated Three.js scene. | Demo |
| [WebGL2 photon tracer](#case-11) | 3D, Animation and Video | Ask for a graphics implementation without external libraries. | Demo |
| [A flight from space to Earth](#case-12) | 3D, Animation and Video | Prototype a continuous camera move toward a planet. | Demo |
| [Rainy convenience store demo](#case-13) | 3D, Animation and Video | Inspect rain, lighting and color in a short urban scene. | Demo |
| [Japanese travel pop-up book](#case-14) | 3D, Animation and Video | Build page-turning motion into a paper diorama. | Demo |
| [Interactive 3D birdwatching](#case-15) | 3D, Animation and Video | Use mathematical geometry and shaders for close-up wildlife. | Demo |
| [ASCII animation on a coastal road](#case-16) | 3D, Animation and Video | Check for literal handling of a typo before investing in a long run. | Limit |
| [Terra Cubus voxel planet](#case-17) | 3D, Animation and Video | Fit six distinct environments into one interactive scene. | Demo |
| [Castle reference image retry](#case-18) | 3D, Animation and Video | Verify that the reference image was read before judging the result. | Limit |
| [The Reaper's voxel night ride](#case-19) | 3D, Animation and Video | Generate a stylized voxel scene with sound and motion. | Demo |
| [Single-file Li River and FPS prototypes](#case-20) | 3D, Animation and Video | Package interactive prototypes as shareable HTML files. | Demo |
| [Tokyo street reconstruction](#case-21) | 3D, Animation and Video | Review a city scene for layout, lighting and depth. | Demo |
| [Paris street reconstruction](#case-22) | 3D, Animation and Video | Check whether a generated city scene reads as its intended location. | Demo |
| [Hello Hello musical animation](#case-23) | 3D, Animation and Video | Orchestrate visuals and music as separate parts of a video workflow. | Demo |
| [Snow scene generation failure](#case-24) | 3D, Animation and Video | Check whether additional turns recover from an initial error. | Limit |
| [Mountain shrine with red torii gates](#case-77) | 3D, Animation and Video | Prototype an interactive ascent from a single prompt. | Demo |
| [Glass keyboard project with Blender](#case-82) | 3D, Animation and Video | Plan a complex 3D build with a team of model agents. | Demo |
| [Clay-style coastal diorama](#case-87) | 3D, Animation and Video | Try stop-motion styling in a one-shot 3D scene. | Demo |
| [Voxel pagoda garden](#case-94) | 3D, Animation and Video | Inspect fine scene details after a long generation. | Demo |
| [A quick pelican cycling test](#case-25) | Cycling Tests | Use a small visual task to inspect the first result. | Demo |
| [Backward pedaling in a pelican animation](#case-26) | Cycling Tests | Inspect the direction of cyclic motion in an animation. | Limit |
| [Cycling pelican after four iterations](#case-27) | Cycling Tests | Track how repeated generation affects time to delivery. | Demo |
| [Pelican cycling from northeast China to Antarctica](#case-28) | Cycling Tests | Link route progress to multiple interface indicators. | Demo |
| [Brickworld game prototype](#case-29) | Game Prototypes | Build a small game with a defined endpoint. | Demo |
| [Bowling horror game](#case-30) | Game Prototypes | Prototype a game with Blender and Godot. | Demo |
| [Dispatch rider game](#case-31) | Game Prototypes | Explore camera changes during gameplay. | Demo |
| [Code-generated lion dance game](#case-32) | Game Prototypes | Build a 3D game with code-generated art and sound. | Demo |
| [Trail-running game at dawn](#case-33) | Game Prototypes | Prototype the look and movement of a trail-running game. | Demo |
| [Unfinished voxel sandbox prototype](#case-34) | Game Prototypes | Review intermediate footage when a build stops early. | Limit |
| [Two-minute paper explainers](#case-35) | Work and Research | Turn a research paper into a short explainer readers can watch. | Integration |
| [Christmas park ice rink](#case-36) | Model Comparison | Compare one-shot generation of crowded isometric scenes. | Evaluation |
| [3D modeling quality and runtime](#case-37) | Model Comparison | Compare visual quality and elapsed time together. | Evaluation |
| [Cargo ship capsizing simulation](#case-38) | Model Comparison | Evaluate wave, flooding and collision behavior across seeds. | Benchmark |
| [Bamboo forest and panda diorama](#case-39) | Model Comparison | Compare fog, slope and object visibility on a shared prompt. | Evaluation |
| [Cherry blossoms in a Japanese village](#case-40) | Model Comparison | Compare two interpretations of the same isometric composition. | Evaluation |
| [Pelican test against Opus 5.5](#case-41) | Model Comparison | Track the cost of matched-prompt visual runs. | Evaluation |
| [Concept car modeling challenge](#case-42) | Model Comparison | Compare atmosphere and world-building under the same brief. | Evaluation |
| [HungerG and GLM on one prompt](#case-43) | Model Comparison | Compare elapsed time and tokens at each model's highest available effort. | Evaluation |
| [Winterlicht Christmas diorama](#case-44) | Model Comparison | Consider follow-up fixes and latency when comparing visuals. | Evaluation |
| [Rocket-powered Tesla SVG](#case-45) | Model Comparison | Compare depth of field, exhaust and visual composition. | Evaluation |
| [Water rendering on one prompt](#case-46) | Model Comparison | Evaluate water surfaces in a one-shot generation. | Evaluation |
| [Pelican cycling across four GLM releases](#case-47) | Model Comparison | Use the same drawing challenge to spot changes between releases. | Evaluation |
| [ZCode drawing sampler](#case-48) | Model Comparison | Compare several drawn objects while tracking runtime and tokens. | Evaluation |
| [Voxel cat knocking over a glass](#case-49) | Model Comparison | Evaluate motion using the same scene across model generations. | Evaluation |
| [Game playability across two models](#case-50) | Model Comparison | Play each build and check object logic alongside delivery time. | Evaluation |
| [Dungeon game prototypes](#case-51) | Model Comparison | Compare two models on the same dungeon concept. | Evaluation |
| [Bee on a sunflower](#case-52) | Model Comparison | Compare two model outputs on a small nature scene. | Evaluation |
| [Tiger Reef voxel scene](#case-53) | Model Comparison | Balance voxel detail against geometric accuracy. | Evaluation |
| [Aquarium breach simulation](#case-54) | Model Comparison | Verify that simulation builds load before comparing dynamics. | Limit |
| [Miniature pod racer prototypes](#case-55) | Model Comparison | Compare how two models stage a small racing game. | Evaluation |
| [Cherry blossom basketball court](#case-56) | Model Comparison | Compare an illustrated night scene and record its build time. | Evaluation |
| [Three models animate a cycling pelican](#case-57) | Model Comparison | Compare the animated outputs from three models on one brief. | Evaluation |
| [GLM and DeepSeek frontend comparison](#case-58) | Model Comparison | Compare a new model with an established frontend baseline. | Evaluation |
| [Cycling peacock in a single HTML file](#case-59) | Model Comparison | Compare feather detail, bicycle geometry and composition. | Evaluation |
| [Frogger across GLM generations](#case-60) | Model Comparison | Compare sprite and animation choices on an unchanged game prompt. | Evaluation |
| [Gaussian Splat snow village](#case-61) | Model Comparison | Compare the visual treatment of the same snow-covered village. | Evaluation |
| [Rainy convenience store in ZCode](#case-62) | Model Comparison | Compare wet-surface reflections and lighting under different settings. | Evaluation |
| [Floating island and water in one pass](#case-63) | Model Comparison | Compare structural completeness and water integration in one shot. | Evaluation |
| [3D scene quality across four models](#case-64) | Model Comparison | Assess visual output alongside model effort settings. | Evaluation |
| [Glass mechanical peacock animation](#case-65) | Model Comparison | Compare material rendering and runtime on the same SVG task. | Evaluation |
| [Moonwalk animation across two GLM versions](#case-66) | Model Comparison | Compare elapsed time and run cost with fixed task settings. | Evaluation |
| [ZCode cycling pelican against Gemini](#case-67) | Model Comparison | Compare environmental composition with character and bicycle detail. | Evaluation |
| [Pelican animation on GLM-5.3 and 5.4](#case-68) | Model Comparison | See how two releases approach the same visual test. | Evaluation |
| [Cathedral, double-helix library and turbine](#case-69) | Model Comparison | Compare geometry across architectural and mechanical subjects. | Evaluation |
| [SVG piano animation under a lemon tree](#case-70) | Model Comparison | Compare flat illustration and dimensional staging under one brief. | Evaluation |
| [Down Under kangaroo cycling SVG](#case-71) | Model Comparison | Compare two model generations on a related cycling challenge. | Evaluation |
| [Lunar wind turbine animation](#case-72) | Model Comparison | Check whether a generated design addresses its physical premise. | Evaluation |
| [Indoor race track comparison](#case-73) | Model Comparison | Compare track layout, environmental lighting and scene composition. | Evaluation |
| [Glowing mushrooms at night](#case-74) | Model Comparison | Compare two matched-prompt approaches to a low-light scene. | Evaluation |
| [Three-model scene with a failed baseline](#case-75) | Model Comparison | Keep unsuccessful runs visible when selecting comparison evidence. | Evaluation |
| [Seaplane rendering comparison](#case-76) | Model Comparison | Compare water, aircraft form and framing in generated scenes. | Evaluation |
| [Terminal-Bench 4.0 model comparison](#case-78) | Model Comparison | Compare terminal task scores across model generations. | Benchmark |
| [KernelBench-CUDA optimization across three tasks](#case-79) | Model Comparison | Compare correctness and how optimization progresses over time. | Benchmark |
| [KernelBench-Mega optimization trajectory](#case-80) | Model Comparison | Compare time to the first scored kernel and eventual speedup. | Benchmark |
| [Snowy greenhouse diorama comparison](#case-81) | Model Comparison | Compare scene details and output tokens on one 3D task. | Evaluation |
| [Pixel-art diorama on two models](#case-83) | Model Comparison | Compare scene layout and controls on the same 3D task. | Evaluation |
| [Four-model factory simulation benchmark](#case-84) | Model Comparison | Evaluate scheduling and robot coordination in an offline HTML simulation. | Benchmark |
| [Pixel-art hillside shrine comparison](#case-85) | Model Comparison | Compare pixel-art detail and night lighting on the same 3D task. | Evaluation |
| [Training optimization benchmark on Ascend 910C](#case-86) | Model Comparison | Track speedup and model FLOPs utilization when an agent tunes training. | Benchmark |
| [Mountain drift scene in Qoder](#case-88) | Model Comparison | Record elapsed time and inspect vehicle and terrain detail. | Evaluation |
| [Marble and domino chain reaction](#case-89) | Model Comparison | Check gravity and collision when evaluating simulated motion. | Evaluation |
| [Open-world hang glider game](#case-90) | Model Comparison | Test the flight controls and landmark discovery in each build. | Evaluation |
| [Island lagoon diorama comparison](#case-91) | Model Comparison | Check the requested landform and record output token counts. | Evaluation |
| [Skiing game across two GLM versions](#case-92) | Model Comparison | Check character rendering and whether signs point the right way. | Evaluation |
| [One-shot 3D cheetah comparison](#case-93) | Model Comparison | Check that animated body parts stay connected. | Evaluation |
| [Three.js crocodile river scene](#case-95) | Model Comparison | Record the harness when comparing model versions. | Evaluation |
| [Code Arena WebDev scores](#case-96) | Model Comparison | Compare versions in the same leaderboard snapshot. | Benchmark |

| Section | Purpose |
| --- | --- |
| [Related Repositories](#related-repositories) | Find the official ZCode source repository |
| [Quick Start](#quick-start) | Open the official tool for working with GLM-5.4 |
| [Acknowledge](#acknowledge) | Find credits and request corrections |

## 🎨 3D, Animation and Video

<a id="case-1"></a>
### Case 1: [Pine cabin with day-night controls](https://x.com/ItsmeAjayKV/status/2125615300825796878) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Generate a small scene with interactive lighting and weather.**

The author shows a one-shot isometric pine forest with a cabin and notes that the cabin looks undersized.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.webp" width="520" alt="Video 1 · Pine cabin with day-night controls"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4">Play video</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-2"></a>
### Case 2: [Australian outback diorama](https://x.com/ItsmeAjayKV/status/2125488015292383643) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Block out a landscape with moving animals and sunset lighting.**

The published scene includes jumping kangaroos, emus and a dry creek bed. The creator shares token usage for this run.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.webp" width="520" alt="Video 1 · Australian outback diorama"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4">Play video</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-3"></a>
### Case 3: [Blender lunar mission animation](https://x.com/NFT_Chen/status/2125277324954505223) (by [@NFT_Chen](https://x.com/NFT_Chen))

**See how a code-driven animation stages a lunar mission.**

A repost attributes the launch, docking, moonwalk and rover scenes to GLM-5.4 with Blender. The posting account is the source of the shared footage.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.webp" width="520" alt="Video 1 · Blender lunar mission animation"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4">Play video</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-4"></a>
### Case 4: [Flying pagoda from a dragon's perspective](https://x.com/ItsmeAjayKV/status/2125185061159137375) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Generate a scene around a directed camera viewpoint.**

The author shares a ZCode scene and says they used no external tools in the generation.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.webp" width="520" alt="Video 1 · Flying pagoda from a dragon&#x27;s perspective"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4">Play video</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-5"></a>
### Case 5: [Mechanical watch model](https://x.com/ivanfioravanti/status/2125159992542335190) (by [@ivanfioravanti](https://x.com/ivanfioravanti))

**Inspect a generated mechanical object before testing a second model.**

The creator shows the GLM-5.4 watch from two media attachments and says a comparison run was in progress at the time.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.webp" width="520" alt="Video 1 · Mechanical watch model"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4">Play video</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-02-fcfdadcbcfd3.webp" width="520" alt="Source image 2 · Mechanical watch model"></td></tr>
</table>

Type: Demo | Date: 2026-11-24

---

<a id="case-6"></a>
### Case 6: [Jacaranda house through the day](https://x.com/NFT_Chen/status/2125138973614088267) (by [@NFT_Chen](https://x.com/NFT_Chen))

**Check whether a scene stays coherent under changing light.**

The footage shows a white facade and jacaranda tree as the lighting moves from daylight through evening to night.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.webp" width="520" alt="Video 1 · Jacaranda house through the day"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4">Play video</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-7"></a>
### Case 7: [Unfinished 3D rocket launch](https://x.com/heRiverYY/status/2125114693505400843) (by [@heRiverYY](https://x.com/heRiverYY))

**Set a time limit for a complex 3D generation task.**

The author stopped after about 3 hours and 12 minutes and published screenshots and footage of the unfinished launch scene.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.webp" width="520" alt="Video 1 · Unfinished 3D rocket launch"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4">Play video</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-02-ae4f04a44a46.webp" width="520" alt="Source image 2 · Unfinished 3D rocket launch"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-03-bd132f696e2b.webp" width="520" alt="Source image 3 · Unfinished 3D rocket launch"></td></tr>
</table>

Type: Limit | Date: 2026-11-24

---

<a id="case-8"></a>
### Case 8: [Floating voxel towers](https://x.com/leo114119/status/2125016798190027262) (by [@leo114119](https://x.com/leo114119))

**Inspect variety in a multi-object voxel scene.**

The resulting scene contains seven floating buildings plus birds. The creator calls out the long generation time.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.webp" width="520" alt="Video 1 · Floating voxel towers"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4">Play video</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-9"></a>
### Case 9: [Beat-synced particle animation](https://x.com/cfenghub/status/2125011513195082204) (by [@cfenghub](https://x.com/cfenghub))

**Check whether a generated animation meets its performance target.**

The author aimed for three million synchronized particles with Three.js and GLSL and reports that the recorded demo ran with one million.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.webp" width="520" alt="Video 1 · Beat-synced particle animation"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4">Play video</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-10"></a>
### Case 10: [Lighthouse with a wireframe toggle](https://x.com/ItsmeAjayKV/status/2124978706586477050) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Expose lighting and wireframe controls in a generated Three.js scene.**

The creator shares a one-shot scene containing a lighthouse and a small house with multiple lighting settings.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.webp" width="520" alt="Video 1 · Lighthouse with a wireframe toggle"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4">Play video</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-11"></a>
### Case 11: [WebGL2 photon tracer](https://x.com/superalesha/status/2124930242972156027) (by [@superalesha](https://x.com/superalesha))

**Ask for a graphics implementation without external libraries.**

The author reports that GLM-5.4 built two raw WebGL2 scenes in OpenCode from scratch and shares their visual output.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.webp" width="520" alt="Video 1 · WebGL2 photon tracer"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4">Play video</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-12"></a>
### Case 12: [A flight from space to Earth](https://x.com/kepochnik/status/2124911437772669313) (by [@kepochnik](https://x.com/kepochnik))

**Prototype a continuous camera move toward a planet.**

The creator publishes the resulting fly-in and reports a 44-minute run.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.webp" width="520" alt="Video 1 · A flight from space to Earth"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4">Play video</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-13"></a>
### Case 13: [Rainy convenience store demo](https://x.com/dragono64v/status/2124819635828887944) (by [@dragono64v](https://x.com/dragono64v))

**Inspect rain, lighting and color in a short urban scene.**

Several posts circulate the same demo and attribute it to GLM-5.4. One account reports a long run at maximum reasoning effort.

Related source posts · [@BilalGreyrat](https://x.com/BilalGreyrat/status/2124884777501172045), [@itsfazley](https://x.com/itsfazley/status/2124885765528453299)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.webp" width="520" alt="Video 1 · Rainy convenience store demo"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4">Play video</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-14"></a>
### Case 14: [Japanese travel pop-up book](https://x.com/ivanfioravanti/status/2124884426072916153) (by [@ivanfioravanti](https://x.com/ivanfioravanti))

**Build page-turning motion into a paper diorama.**

The creator used maximum reasoning effort for an animated book built around travel scenes in Japan.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.webp" width="520" alt="Video 1 · Japanese travel pop-up book"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4">Play video</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-15"></a>
### Case 15: [Interactive 3D birdwatching](https://x.com/Mr_Salio/status/2124838731345453467) (by [@Mr_Salio](https://x.com/Mr_Salio))

**Use mathematical geometry and shaders for close-up wildlife.**

Z.ai credits the work to 夜神不说话. The launch demo uses mathematical geometry and custom GLSL shaders, and the linked X posts share the demonstration.

Related source posts · [@chetaslua](https://x.com/chetaslua/status/2124830505413829082), [@ai_for_success](https://x.com/ai_for_success/status/2124820522873786512)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.webp" width="520" alt="Video 1 · Interactive 3D birdwatching"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4">Play video</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.webp" width="520" alt="Video 2 · Interactive 3D birdwatching"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4">Play video</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.webp" width="520" alt="Video 3 · Interactive 3D birdwatching"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4">Play video</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-16"></a>
### Case 16: [ASCII animation on a coastal road](https://x.com/qwjcool/status/2124823187016020441) (by [@qwjcool](https://x.com/qwjcool))

**Check for literal handling of a typo before investing in a long run.**

The creator says GLM-5.4 produced a car-only result after more than six hours and compares the runtime with a previous Gemini run.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.webp" width="520" alt="Video 1 · ASCII animation on a coastal road"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4">Play video</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-17"></a>
### Case 17: [Terra Cubus voxel planet](https://x.com/niklaslenz_ai/status/2124813394129633627) (by [@niklaslenz_ai](https://x.com/niklaslenz_ai))

**Fit six distinct environments into one interactive scene.**

The creator reports generating a six-sided planet from one prompt and separately adjusting the camera controls.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.webp" width="520" alt="Video 1 · Terra Cubus voxel planet"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4">Play video</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-18"></a>
### Case 18: [Castle reference image retry](https://x.com/nemumusitocha/status/2124803805342826658) (by [@nemumusitocha](https://x.com/nemumusitocha))

**Verify that the reference image was read before judging the result.**

The author reran the task after noticing the image had not been read. They show both attempts and point to a remaining issue above the gate.

Related source posts · [@nemumusitocha](https://x.com/nemumusitocha/status/2124752890611040543)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.webp" width="520" alt="Video 1 · Castle reference image retry"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4">Play video</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-02-7e290f4805a6.webp" width="520" alt="Source image 2 · Castle reference image retry"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-03-e8db5a779bda.webp" width="520" alt="Source image 3 · Castle reference image retry"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-04-6b1f1c365372.webp" width="520" alt="Source image 4 · Castle reference image retry"></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.webp" width="520" alt="Video 5 · Castle reference image retry"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4">Play video</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-06-b6c89ea90bf4.webp" width="520" alt="Source image 6 · Castle reference image retry"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-07-c3a371cdc197.webp" width="520" alt="Source image 7 · Castle reference image retry"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-08-4ba7d5625ac5.webp" width="520" alt="Source image 8 · Castle reference image retry"></td></tr>
</table>

Type: Limit | Date: 2026-11-23

---

<a id="case-19"></a>
### Case 19: [The Reaper's voxel night ride](https://x.com/ivanfioravanti/status/2124793951546691814) (by [@ivanfioravanti](https://x.com/ivanfioravanti))

**Generate a stylized voxel scene with sound and motion.**

The creator says the response included moonlight, long shadows, a full animation rig and a soundtrack.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.webp" width="520" alt="Video 1 · The Reaper&#x27;s voxel night ride"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4">Play video</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-20"></a>
### Case 20: [Single-file Li River and FPS prototypes](https://x.com/Kmno4Z62942/status/2124760751843991771) (by [@Kmno4Z62942](https://x.com/Kmno4Z62942))

**Package interactive prototypes as shareable HTML files.**

The creator reports testing a Li River scene and a first-person game on a preview build, with single-file HTML as the format constraint.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-01-404783abaef7.webp" width="520" alt="Source image 1 · Single-file Li River and FPS prototypes"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-02-bc2f2feee4b3.webp" width="520" alt="Source image 2 · Single-file Li River and FPS prototypes"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-03-af66ca84178a.webp" width="520" alt="Source image 3 · Single-file Li River and FPS prototypes"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-04-54aa8e842fd4.webp" width="520" alt="Source image 4 · Single-file Li River and FPS prototypes"></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-21"></a>
### Case 21: [Tokyo street reconstruction](https://x.com/RezAIT00/status/2124755397034578258) (by [@RezAIT00](https://x.com/RezAIT00))

**Review a city scene for layout, lighting and depth.**

The creator shares GLM-5.4 footage of a Tokyo street and discusses the build in the source post.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.webp" width="520" alt="Video 1 · Tokyo street reconstruction"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4">Play video</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-22"></a>
### Case 22: [Paris street reconstruction](https://x.com/RezAIT00/status/2124754993353719994) (by [@RezAIT00](https://x.com/RezAIT00))

**Check whether a generated city scene reads as its intended location.**

The creator posts footage of the Paris scene generated with GLM-5.4.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.webp" width="520" alt="Video 1 · Paris street reconstruction"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4">Play video</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-23"></a>
### Case 23: [Hello Hello musical animation](https://x.com/mikeluan123/status/2124727805409980521) (by [@mikeluan123](https://x.com/mikeluan123))

**Orchestrate visuals and music as separate parts of a video workflow.**

Mike Luan used GLM-5.4 in the production, rendered visuals with HTML and Canvas, and used a separate music-generation model for the soundtrack.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.webp" width="520" alt="Video 1 · Hello Hello musical animation"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4">Play video</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-24"></a>
### Case 24: [Snow scene generation failure](https://x.com/loktar00/status/2124765267066491329) (by [@loktar00](https://x.com/loktar00))

**Check whether additional turns recover from an initial error.**

The author shares a first-attempt error and describes their follow-up attempts.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.webp" width="520" alt="Video 1 · Snow scene generation failure"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4">Play video</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-77"></a>
### Case 77: [Mountain shrine with red torii gates](https://x.com/ItsmeAjayKV/status/2125926039800943087) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Prototype an interactive ascent from a single prompt.**

The author reports a one-shot GLM-5.4 scene without vision, an agent harness, or tool calls. The recording shows red torii gates climbing a mountain to a shrine. The author also reports a climbing animation and sound effects.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.jpg" width="520" alt="Video 1 · Mountain shrine with red torii gates"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4">Play video</a>

Type: Demo | Date: 2026-11-26

---

<a id="case-82"></a>
### Case 82: [Glass keyboard project with Blender](https://x.com/dragono64v/status/2126722064455451050) (by [@dragono64v](https://x.com/dragono64v))

**Plan a complex 3D build with a team of model agents.**

The creator reports that GLM-5.4 planned the project, delegated to other GLM-5.4 agents, and used Blender for part of the keyboard model. According to the creator, the run took 18 hours and 31 minutes including rendering and used 530 million tokens.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.jpg" width="520" alt="Video 1 · Glass keyboard project with Blender"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4">Play video</a>

Type: Demo | Date: 2026-11-28

---

<a id="case-87"></a>
### Case 87: [Clay-style coastal diorama](https://x.com/ItsmeAjayKV/status/2127603348488822803) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Try stop-motion styling in a one-shot 3D scene.**

The creator reported 87,861 tokens for this one-shot GLM-5.4 result, using no vision input, tool calls, or agent harness.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.jpg" width="520" alt="Video 1 · Clay-style coastal diorama"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.mp4">Play video</a>

Type: Demo | Date: 2026-12-01

---

<a id="case-94"></a>
### Case 94: [Voxel pagoda garden](https://x.com/notjazii/status/2128071462351479277) (by [@notjazii](https://x.com/notjazii))

**Inspect fine scene details after a long generation.**

The creator reported about 90 minutes for the GLM-5.4 garden and felt the result still fell short of the requested design.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.jpg" width="520" alt="Video 1 · Voxel pagoda garden"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.mp4">Play video</a>

Type: Demo | Date: 2026-12-02

---

## 🚲 Cycling Tests

<a id="case-25"></a>
### Case 25: [A quick pelican cycling test](https://x.com/kiteciyuan48037/status/2125475044331839732) (by [@kiteciyuan48037](https://x.com/kiteciyuan48037))

**Use a small visual task to inspect the first result.**

The author identifies the screenshot as their GLM-5.4 pelican test.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-25-01-e41f81c4dac1.webp" width="520" alt="Source image 1 · A quick pelican cycling test">

Type: Demo | Date: 2026-11-25

---

<a id="case-26"></a>
### Case 26: [Backward pedaling in a pelican animation](https://x.com/j4kcdq/status/2124777153984381252) (by [@j4kcdq](https://x.com/j4kcdq))

**Inspect the direction of cyclic motion in an animation.**

The author points out that the legs are pedaling backward in an otherwise recognizable cycling scene.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.webp" width="520" alt="Video 1 · Backward pedaling in a pelican animation"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4">Play video</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-27"></a>
### Case 27: [Cycling pelican after four iterations](https://x.com/xiangning0/status/2124763740713435563) (by [@xiangning0](https://x.com/xiangning0))

**Track how repeated generation affects time to delivery.**

The author reports that the model iterated through four versions and took more than an hour to return the final animation.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.webp" width="520" alt="Video 1 · Cycling pelican after four iterations"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4">Play video</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-28"></a>
### Case 28: [Pelican cycling from northeast China to Antarctica](https://x.com/NFT_Chen/status/2124740212744192088) (by [@NFT_Chen](https://x.com/NFT_Chen))

**Link route progress to multiple interface indicators.**

The creator shows an interactive page that updates distance, temperature, the route map and the progress bar as scenes change.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.webp" width="520" alt="Video 1 · Pelican cycling from northeast China to Antarctica"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4">Play video</a>

Type: Demo | Date: 2026-11-23

---

## 🎮 Game Prototypes

<a id="case-29"></a>
### Case 29: [Brickworld game prototype](https://x.com/louszbd/status/2124763783805694457) (by [@louszbd](https://x.com/louszbd))

**Build a small game with a defined endpoint.**

The creator describes a game that ends on a launchpad. The published footage shows the map, scoring and objectives.

Related source posts · [@testingcatalog](https://x.com/testingcatalog/status/2124825630852194638), [@karanC_12](https://x.com/karanC_12/status/2124772516401168823)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.webp" width="520" alt="Video 1 · Brickworld game prototype"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4">Play video</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.webp" width="520" alt="Video 2 · Brickworld game prototype"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4">Play video</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-30"></a>
### Case 30: [Bowling horror game](https://x.com/bijanbowen/status/2125460689015980038) (by [@bijanbowen](https://x.com/bijanbowen))

**Prototype a game with Blender and Godot.**

The creator names both tools and shares gameplay footage from the GLM-5.4-assisted build.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.webp" width="520" alt="Video 1 · Bowling horror game"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4">Play video</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-31"></a>
### Case 31: [Dispatch rider game](https://x.com/loktar00/status/2125102425824710670) (by [@loktar00](https://x.com/loktar00))

**Explore camera changes during gameplay.**

The game's creator calls out an unexpected perspective change and shows it in the running prototype.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.webp" width="520" alt="Video 1 · Dispatch rider game"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4">Play video</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-32"></a>
### Case 32: [Code-generated lion dance game](https://x.com/leo114119/status/2125022416787415452) (by [@leo114119](https://x.com/leo114119))

**Build a 3D game with code-generated art and sound.**

The author reports creating the scene, character motion and percussion without pre-existing image or audio files and keeping the game under 1 MB.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.webp" width="520" alt="Video 1 · Code-generated lion dance game"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4">Play video</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-33"></a>
### Case 33: [Trail-running game at dawn](https://x.com/izag82161/status/2124926484565647535) (by [@izag82161](https://x.com/izag82161))

**Prototype the look and movement of a trail-running game.**

The creator shares a playable-looking prototype video set on a mountain ridge at first light.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.webp" width="520" alt="Video 1 · Trail-running game at dawn"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4">Play video</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-34"></a>
### Case 34: [Unfinished voxel sandbox prototype](https://x.com/RezAIT00/status/2124891677362200902) (by [@RezAIT00](https://x.com/RezAIT00))

**Review intermediate footage when a build stops early.**

The creator says they stopped the sandbox project before it was complete and shares what the build could already display.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.webp" width="520" alt="Video 1 · Unfinished voxel sandbox prototype"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4">Play video</a>

Type: Limit | Date: 2026-11-23

---

## 📚 Work and Research

<a id="case-35"></a>
### Case 35: [Two-minute paper explainers](https://x.com/askalphaxiv/status/2124901790193967187) (by [@askalphaxiv](https://x.com/askalphaxiv))

**Turn a research paper into a short explainer readers can watch.**

alphaXiv shows a paper-to-video workflow and says videos for trending papers can be viewed on its homepage.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.webp" width="520" alt="Video 1 · Two-minute paper explainers"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4">Play video</a>

Type: Integration | Date: 2026-11-23

---

## ⚖️ Model Comparison

<a id="case-36"></a>
### Case 36: [Christmas park ice rink](https://x.com/ItsmeAjayKV/status/2125745097430216940) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Compare one-shot generation of crowded isometric scenes.**

The author ran the same prompt on GLM-5.4 and DeepSeek and compared skater movement, scene scale and token usage.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.webp" width="520" alt="Video 1 · Christmas park ice rink"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-37"></a>
### Case 37: [3D modeling quality and runtime](https://x.com/gmi_cloud/status/2125744736598409255) (by [@gmi_cloud](https://x.com/gmi_cloud))

**Compare visual quality and elapsed time together.**

GMI Cloud presents GLM-5.4 alongside Kimi K3.1 and reports that the GLM run took about ten times as long in this test.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.webp" width="520" alt="Video 1 · 3D modeling quality and runtime"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-38"></a>
### Case 38: [Cargo ship capsizing simulation](https://x.com/AlicanKiraz0/status/2125643741616861346) (by [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**Evaluate wave, flooding and collision behavior across seeds.**

The author compared GLM-5.4 and DeepSeek implementations of a ship-physics task across four seeds and included static and dynamic trials.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.webp" width="520" alt="Video 1 · Cargo ship capsizing simulation"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4">Play video</a>

Type: Benchmark | Date: 2026-11-25

---

<a id="case-39"></a>
### Case 39: [Bamboo forest and panda diorama](https://x.com/ItsmeAjayKV/status/2125544058680651964) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Compare fog, slope and object visibility on a shared prompt.**

The same task was run on GLM-5.4 and DeepSeek. The creator discusses terrain, fog, panda visibility and scene density.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.webp" width="520" alt="Video 1 · Bamboo forest and panda diorama"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-40"></a>
### Case 40: [Cherry blossoms in a Japanese village](https://x.com/ItsmeAjayKV/status/2125433632076837024) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Compare two interpretations of the same isometric composition.**

The author asked GLM-5.4 and DeepSeek to build a mountain village and highlights differences in composition and modeling.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.webp" width="520" alt="Video 1 · Cherry blossoms in a Japanese village"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-41"></a>
### Case 41: [Pelican test against Opus 5.5](https://x.com/filicroval/status/2125300216257749281) (by [@filicroval](https://x.com/filicroval))

**Track the cost of matched-prompt visual runs.**

The author says the same prompt was used for both models and reports lower cost for their GLM run.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.webp" width="520" alt="Video 1 · Pelican test against Opus 5.5"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-42"></a>
### Case 42: [Concept car modeling challenge](https://x.com/sfxnz/status/2125239988623200754) (by [@sfxnz](https://x.com/sfxnz))

**Compare atmosphere and world-building under the same brief.**

The author used the same prompt for GLM-5.4 and DeepSeek in their respective harnesses and comments on the resulting scenes.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.webp" width="520" alt="Video 1 · Concept car modeling challenge"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-43"></a>
### Case 43: [HungerG and GLM on one prompt](https://x.com/notjazii/status/2125209375782601108) (by [@notjazii](https://x.com/notjazii))

**Compare elapsed time and tokens at each model's highest available effort.**

The author reports using a shared prompt and records different runtimes and token consumption under their own setup.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.webp" width="520" alt="Video 1 · HungerG and GLM on one prompt"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-44"></a>
### Case 44: [Winterlicht Christmas diorama](https://x.com/ivanfioravanti/status/2124937274148499896) (by [@ivanfioravanti](https://x.com/ivanfioravanti))

**Consider follow-up fixes and latency when comparing visuals.**

The creator posted both GLM-5.4 and Gemini 4 Neon versions and reports different runtimes and a need for follow-up fixes in the GLM workflow.

Related source posts · [@ivanfioravanti](https://x.com/ivanfioravanti/status/2125171316151951692)

<table>
<tr><td valign="top"><strong>GLM-5.4</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.webp" width="520" alt="Video 1 · Winterlicht Christmas diorama"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4">Play video</a></td><td valign="top"><strong>Gemini 4 Neon</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.webp" width="520" alt="Video 2 · Winterlicht Christmas diorama"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4">Play video</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-45"></a>
### Case 45: [Rocket-powered Tesla SVG](https://x.com/leo114119/status/2125039198117749127) (by [@leo114119](https://x.com/leo114119))

**Compare depth of field, exhaust and visual composition.**

A side-by-side SVG test contrasts the depth treatment and lighting in GLM-5.4 and Gemini 4 Neon.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.webp" width="520" alt="Video 1 · Rocket-powered Tesla SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-46"></a>
### Case 46: [Water rendering on one prompt](https://x.com/ItsmeAjayKV/status/2125019064225468475) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Evaluate water surfaces in a one-shot generation.**

The creator says GLM-5.4 and DeepSeek used the same prompt without tool calls and compares their handling of the water.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.webp" width="520" alt="Video 1 · Water rendering on one prompt"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-47"></a>
### Case 47: [Pelican cycling across four GLM releases](https://x.com/simonw/status/2125017693917155424) (by [@simonw](https://x.com/simonw))

**Use the same drawing challenge to spot changes between releases.**

Simon Willison compares versions 5.1 through 5.4 and highlights a visual style shift between 5.2 and 5.3.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-47-01-96266cfde9b0.webp" width="520" alt="Source image 1 · Pelican cycling across four GLM releases">

Type: Evaluation | Date: 2026-11-24

---

<a id="case-48"></a>
### Case 48: [ZCode drawing sampler](https://x.com/leo114119/status/2125007234971164783) (by [@leo114119](https://x.com/leo114119))

**Compare several drawn objects while tracking runtime and tokens.**

The post includes screenshots for GLM-5.4 and Gemini 4 Neon and records the time and token use of the ZCode run.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-01-8714a6340e24.webp" width="520" alt="Source image 1 · ZCode drawing sampler"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-02-31db5ae02082.webp" width="520" alt="Source image 2 · ZCode drawing sampler"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-49"></a>
### Case 49: [Voxel cat knocking over a glass](https://x.com/filicroval/status/2124968635122721202) (by [@filicroval](https://x.com/filicroval))

**Evaluate motion using the same scene across model generations.**

The author generated the cat animation with GLM-5.4 and ran the same prompt on GLM-5.3.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.webp" width="520" alt="Video 1 · Voxel cat knocking over a glass"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-50"></a>
### Case 50: [Game playability across two models](https://x.com/JustinGorya/status/2124968064529662244) (by [@JustinGorya](https://x.com/JustinGorya))

**Play each build and check object logic alongside delivery time.**

The tester describes bugs and interactive behavior in both builds. Gemini 4 Neon ran in Devin, so the tools differed.

At the time of collection, the author’s X profile described them as a Devin AI and Cognition ambassador.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.webp" width="520" alt="Video 1 · Game playability across two models"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-51"></a>
### Case 51: [Dungeon game prototypes](https://x.com/loktar00/status/2124956400304398741) (by [@loktar00](https://x.com/loktar00))

**Compare two models on the same dungeon concept.**

The creator shares running examples from GLM-5.4 and DeepSeek Flash and identifies where the dungeon prompt was shared.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.webp" width="520" alt="Video 1 · Dungeon game prototypes"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-52"></a>
### Case 52: [Bee on a sunflower](https://x.com/loktar00/status/2124931575372509439) (by [@loktar00](https://x.com/loktar00))

**Compare two model outputs on a small nature scene.**

The creator publishes side-by-side results from GLM-5.4 and DeepSeek for a bee-and-sunflower task.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.webp" width="520" alt="Video 1 · Bee on a sunflower"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-53"></a>
### Case 53: [Tiger Reef voxel scene](https://x.com/ivanfioravanti/status/2124919049008112119) (by [@ivanfioravanti](https://x.com/ivanfioravanti))

**Balance voxel detail against geometric accuracy.**

The creator compares GLM-5.4 with DeepSeek and reports richer detail alongside some geometry errors in the GLM result.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.webp" width="520" alt="Video 1 · Tiger Reef voxel scene"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-54"></a>
### Case 54: [Aquarium breach simulation](https://x.com/plotarmordev/status/2124896438295638375) (by [@plotarmordev](https://x.com/plotarmordev))

**Verify that simulation builds load before comparing dynamics.**

The author reports that the initial GLM-5.4 page failed to load, while the Opus 5.5 version showed a falling water level.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.webp" width="520" alt="Video 1 · Aquarium breach simulation"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4">Play video</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-55"></a>
### Case 55: [Miniature pod racer prototypes](https://x.com/loktar00/status/2124887319161590107) (by [@loktar00](https://x.com/loktar00))

**Compare how two models stage a small racing game.**

The creator presents GLM-5.4 and DeepSeek Flash versions side by side in a single video.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.webp" width="520" alt="Video 1 · Miniature pod racer prototypes"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-56"></a>
### Case 56: [Cherry blossom basketball court](https://x.com/mhgd3250905/status/2124884267436228885) (by [@mhgd3250905](https://x.com/mhgd3250905))

**Compare an illustrated night scene and record its build time.**

The creator reports 11 minutes for Gemini 4 Neon and about 108 minutes for GLM-5.4 on this street-court brief.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.webp" width="520" alt="Video 1 · Cherry blossom basketball court"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4">Play video</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.webp" width="520" alt="Video 2 · Cherry blossom basketball court"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4">Play video</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-57"></a>
### Case 57: [Three models animate a cycling pelican](https://x.com/bebuu_ai/status/2124827231025537347) (by [@bebuu_ai](https://x.com/bebuu_ai))

**Compare the animated outputs from three models on one brief.**

The author shows their results from GPT-6.2 Astra, GLM-5.4 and Gemini 4 Neon for the cycling pelican challenge.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.webp" width="520" alt="Video 1 · Three models animate a cycling pelican"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-58"></a>
### Case 58: [GLM and DeepSeek frontend comparison](https://x.com/ItsmeAjayKV/status/2124801100918448547) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Compare a new model with an established frontend baseline.**

The creator uses their regular DeepSeek model as the reference and shares side-by-side output.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.webp" width="520" alt="Video 1 · GLM and DeepSeek frontend comparison"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-59"></a>
### Case 59: [Cycling peacock in a single HTML file](https://x.com/SahilPanhotra/status/2124798575809077306) (by [@SahilPanhotra](https://x.com/SahilPanhotra))

**Compare feather detail, bicycle geometry and composition.**

The creator uses a single-file SVG challenge and shares GLM-5.4 results and side-by-side variants, including a comparison with Opus 5.5.

Related source posts · [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124781320182374732), [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124773787006840914), [@xingzengji](https://x.com/xingzengji/status/2124793567260639395)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.webp" width="520" alt="Video 1 · Cycling peacock in a single HTML file"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4">Play video</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.webp" width="520" alt="Video 2 · Cycling peacock in a single HTML file"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4">Play video</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.webp" width="520" alt="Video 3 · Cycling peacock in a single HTML file"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4">Play video</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-60"></a>
### Case 60: [Frogger across GLM generations](https://x.com/ivanfioravanti/status/2124785920683520487) (by [@ivanfioravanti](https://x.com/ivanfioravanti))

**Compare sprite and animation choices on an unchanged game prompt.**

The creator ran the same prompt on GLM-5.4 and GLM-5.2 and calls out the newer build's sprites and animation ideas.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.webp" width="520" alt="Video 1 · Frogger across GLM generations"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-61"></a>
### Case 61: [Gaussian Splat snow village](https://x.com/loktar00/status/2124775277482086796) (by [@loktar00](https://x.com/loktar00))

**Compare the visual treatment of the same snow-covered village.**

The author first compares GLM-5.4 with DeepSeek Flash and adds a second comparison against GPT-6.2 Astra.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.webp" width="520" alt="Video 1 · Gaussian Splat snow village"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4">Play video</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.webp" width="520" alt="Video 2 · Gaussian Splat snow village"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4">Play video</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-62"></a>
### Case 62: [Rainy convenience store in ZCode](https://x.com/leo114119/status/2124764112353992929) (by [@leo114119](https://x.com/leo114119))

**Compare wet-surface reflections and lighting under different settings.**

The creator posted GLM-5.4 at high and maximum reasoning effort, alongside comparisons with GLM-5.3 and Gemini 4 Hydrogen.

Related source posts · [@leo114119](https://x.com/leo114119/status/2124758230543093796), [@leo114119](https://x.com/leo114119/status/2124755743056535781)

<table>
<tr><td valign="top"><strong>GLM-5.4 vs. GLM-5.3</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.webp" width="520" alt="Video 1 · Rainy convenience store in ZCode"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4">Play video</a></td><td valign="top"><strong>GLM-5.4 vs. Gemini 4 Hydrogen</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.webp" width="520" alt="Video 2 · Rainy convenience store in ZCode"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4">Play video</a></td></tr>
<tr><td valign="top"><strong>GLM-5.4 Max</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.webp" width="520" alt="Video 3 · Rainy convenience store in ZCode"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4">Play video</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-63"></a>
### Case 63: [Floating island and water in one pass](https://x.com/ItsmeAjayKV/status/2124763173526094324) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Compare structural completeness and water integration in one shot.**

The author shares GLM-5.4 and Qwen4-max results and discusses the scene structure and the connection to the water.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.webp" width="520" alt="Video 1 · Floating island and water in one pass"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-64"></a>
### Case 64: [3D scene quality across four models](https://x.com/SPAC89/status/2124760560445030409) (by [@SPAC89](https://x.com/SPAC89))

**Assess visual output alongside model effort settings.**

The author shares a 3D comparison involving GLM-5.4, Gemini, Opus and Fable and discusses the time spent at maximum effort.

Related source posts · [@SPAC89](https://x.com/SPAC89/status/2124828293505409471)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.webp" width="520" alt="Video 1 · 3D scene quality across four models"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4">Play video</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.webp" width="520" alt="Video 2 · 3D scene quality across four models"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4">Play video</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-65"></a>
### Case 65: [Glass mechanical peacock animation](https://x.com/leo114119/status/2124746198141849605) (by [@leo114119](https://x.com/leo114119))

**Compare material rendering and runtime on the same SVG task.**

The original creator shares GLM-5.4 and Gemini 4 Hydrogen results and says the GLM run took more than an hour.

Related source posts · [@AnikaCodes](https://x.com/AnikaCodes/status/2124758818349527508), [@leo114119](https://x.com/leo114119/status/2124745667696619877)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.webp" width="520" alt="Video 1 · Glass mechanical peacock animation"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4">Play video</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.webp" width="520" alt="Video 2 · Glass mechanical peacock animation"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4">Play video</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-66"></a>
### Case 66: [Moonwalk animation across two GLM versions](https://x.com/LatentOperatorX/status/2124757545701269827) (by [@LatentOperatorX](https://x.com/LatentOperatorX))

**Compare elapsed time and run cost with fixed task settings.**

The author reports running GLM-5.3 and GLM-5.4 with the same prompt and settings and publishes the two outputs.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.webp" width="520" alt="Video 1 · Moonwalk animation across two GLM versions"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-67"></a>
### Case 67: [ZCode cycling pelican against Gemini](https://x.com/leo114119/status/2124730925233885656) (by [@leo114119](https://x.com/leo114119))

**Compare environmental composition with character and bicycle detail.**

The creator shares early tests, a coastal cycling SVG and a side-by-side comparison with Gemini 4 Hydrogen.

Related source posts · [@leo114119](https://x.com/leo114119/status/2124730278992367846), [@leo114119](https://x.com/leo114119/status/2124723789133213993), [@wanxubo](https://x.com/wanxubo/status/2124731136744260033)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.webp" width="520" alt="Video 1 · ZCode cycling pelican against Gemini"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4">Play video</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.webp" width="520" alt="Video 2 · ZCode cycling pelican against Gemini"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4">Play video</a></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-03-b549bca4479e.webp" width="520" alt="Source image 3 · ZCode cycling pelican against Gemini"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-68"></a>
### Case 68: [Pelican animation on GLM-5.3 and 5.4](https://x.com/aiislove666/status/2124729233750815033) (by [@aiislove666](https://x.com/aiislove666))

**See how two releases approach the same visual test.**

The creator publishes both cycling pelican results side by side.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.webp" width="520" alt="Video 1 · Pelican animation on GLM-5.3 and 5.4"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-69"></a>
### Case 69: [Cathedral, double-helix library and turbine](https://x.com/dragono64v/status/2124488983451410486) (by [@dragono64v](https://x.com/dragono64v))

**Compare geometry across architectural and mechanical subjects.**

The posts share one preview-build demo against GPT-6 Astra and describe differences in structure and lighting on three tasks.

Related source posts · [@NFT_Chen](https://x.com/NFT_Chen/status/2124479514080399700)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.webp" width="520" alt="Video 1 · Cathedral, double-helix library and turbine"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-70"></a>
### Case 70: [SVG piano animation under a lemon tree](https://x.com/xiax0603/status/2124413596696535508) (by [@xiax0603](https://x.com/xiax0603))

**Compare flat illustration and dimensional staging under one brief.**

The posts show the GLM-5.4 preview and Gemini 4 Neon interpreting the same piano scene with different approaches to light and depth.

Related source posts · [@leo114119](https://x.com/leo114119/status/2124402515877982464), [@leo114119](https://x.com/leo114119/status/2124391456987288009)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.webp" width="520" alt="Video 1 · SVG piano animation under a lemon tree"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4">Play video</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.webp" width="520" alt="Video 2 · SVG piano animation under a lemon tree"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4">Play video</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.webp" width="520" alt="Video 3 · SVG piano animation under a lemon tree"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4">Play video</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-71"></a>
### Case 71: [Down Under kangaroo cycling SVG](https://x.com/leo114119/status/2124409905046261784) (by [@leo114119](https://x.com/leo114119))

**Compare two model generations on a related cycling challenge.**

The creator shares a GLM-5.4 preview output against GLM-5.3. The second post credits the original creator.

Related source posts · [@ItsmeAjayKV](https://x.com/ItsmeAjayKV/status/2124447380158509143)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.webp" width="520" alt="Video 1 · Down Under kangaroo cycling SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-72"></a>
### Case 72: [Lunar wind turbine animation](https://x.com/leo114119/status/2124407526037078461) (by [@leo114119](https://x.com/leo114119))

**Check whether a generated design addresses its physical premise.**

The preview comparison with Gemini 4 Neon calls out the lack of wind on the Moon.

Related source posts · [@leo114119](https://x.com/leo114119/status/2124391946756231313)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.webp" width="520" alt="Video 1 · Lunar wind turbine animation"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4">Play video</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.webp" width="520" alt="Video 2 · Lunar wind turbine animation"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4">Play video</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-73"></a>
### Case 73: [Indoor race track comparison](https://x.com/loktar00/status/2125386096213446760) (by [@loktar00](https://x.com/loktar00))

**Compare track layout, environmental lighting and scene composition.**

The creator shows GLM-5.4 and DeepSeek footage in one post.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.webp" width="520" alt="Video 1 · Indoor race track comparison"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-74"></a>
### Case 74: [Glowing mushrooms at night](https://x.com/filicroval/status/2125346218565914723) (by [@filicroval](https://x.com/filicroval))

**Compare two matched-prompt approaches to a low-light scene.**

The author says the GLM-5.4 and Opus 5.5 outputs looked similar in this test.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.webp" width="520" alt="Video 1 · Glowing mushrooms at night"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-75"></a>
### Case 75: [Three-model scene with a failed baseline](https://x.com/loktar00/status/2124968349020930400) (by [@loktar00](https://x.com/loktar00))

**Keep unsuccessful runs visible when selecting comparison evidence.**

The author shows GLM-5.4, DeepSeek Flash and GPT-6.2 Astra after the original Inkling Mini run failed to produce a usable result.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.webp" width="520" alt="Video 1 · Three-model scene with a failed baseline"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-76"></a>
### Case 76: [Seaplane rendering comparison](https://x.com/Mr_Salio/status/2124792127422959781) (by [@Mr_Salio](https://x.com/Mr_Salio))

**Compare water, aircraft form and framing in generated scenes.**

The source shows GLM-5.4 and Gemini 4 Neon versions within one video.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.webp" width="520" alt="Video 1 · Seaplane rendering comparison"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-78"></a>
### Case 78: [Terminal-Bench 4.0 model comparison](https://x.com/gosrum/status/2125929544439713793) (by [@gosrum](https://x.com/gosrum))

**Compare terminal task scores across model generations.**

The evaluator shares two Terminal-Bench 4.0 charts and reports that GLM-5.4 scored higher than GLM-5.3 in their run. Configurations differ across models. For the cost chart, the evaluator used the earlier GLM version’s prices as an estimate.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-01-85bbd5ef21a3.jpg" width="520" alt="Source image 1 · Terminal-Bench 4.0 model comparison"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-02-45920d7a004c.jpg" width="520" alt="Source image 2 · Terminal-Bench 4.0 model comparison"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-26

---

<a id="case-79"></a>
### Case 79: [KernelBench-CUDA optimization across three tasks](https://x.com/elliotarledge/status/2126014403237830883) (by [@elliotarledge](https://x.com/elliotarledge))

**Compare correctness and how optimization progresses over time.**

The author reports that GLM-5.4 passed all three CUDA tasks on an RTX PRO 6000, versus one for GLM-5.3. The charts track results for decoding, fused MoE, and sparse attention and compare trajectories against other models.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-79-01-f8758415bb2f.jpg" width="520" alt="Source image 1 · KernelBench-CUDA optimization across three tasks">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-80"></a>
### Case 80: [KernelBench-Mega optimization trajectory](https://x.com/elliotarledge/status/2126014667281793521) (by [@elliotarledge](https://x.com/elliotarledge))

**Compare time to the first scored kernel and eventual speedup.**

The author reports that GLM-5.4 spent more than five hours prototyping before a scored run and reached a 24.5× speedup after about 14 hours. The chart compares that run with three other models.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-80-01-33e87e439438.jpg" width="520" alt="Source image 1 · KernelBench-Mega optimization trajectory">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-81"></a>
### Case 81: [Snowy greenhouse diorama comparison](https://x.com/ItsmeAjayKV/status/2126653175168176234) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Compare scene details and output tokens on one 3D task.**

The creator asked GLM-5.4 and DeepSeek V4.1 Flash 1017 to build a potting shed and a glass greenhouse without vision input. They preferred DeepSeek’s snow and greenhouse in this run and reported 81,945 output tokens for GLM-5.4 and 184,139 for DeepSeek.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.jpg" width="520" alt="Video 1 · Snowy greenhouse diorama comparison"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-28

---

<a id="case-83"></a>
### Case 83: [Pixel-art diorama on two models](https://x.com/ItsmeAjayKV/status/2126896181951291868) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Compare scene layout and controls on the same 3D task.**

The creator compared GLM-5.4 with DeepSeek V4.1 Flash 1017 on a pixel-art 3D diorama. They used no vision input, agent harness or tool calls, and allowed a retry to fix runtime errors. The creator reported similar token use and preferred GLM-5.4’s spatial layout, scene detail and controls.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.jpg" width="520" alt="Video 1 · Pixel-art diorama on two models"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-29

---

<a id="case-84"></a>
### Case 84: [Four-model factory simulation benchmark](https://x.com/AlicanKiraz0/status/2127096004721696994) (by [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**Evaluate scheduling and robot coordination in an offline HTML simulation.**

The author asked four models to build a 60-second factory simulation in one offline HTML file, with six machines, two autonomous transport robots and 24 jobs. In the author’s scoring, GLM-5.4 received 86/100, versus Gemini 4 Neon’s 92, GPT-6.2 Sol’s 90 and DeepSeek V4.1 Flash 1017’s 85.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.jpg" width="520" alt="Video 1 · Four-model factory simulation benchmark"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4">Play video</a>

Type: Benchmark | Date: 2026-11-29

---

<a id="case-85"></a>
### Case 85: [Pixel-art hillside shrine comparison](https://x.com/ItsmeAjayKV/status/2127265388920799315) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Compare pixel-art detail and night lighting on the same 3D task.**

The creator gave GLM-5.4 and DeepSeek V4.1 Flash 1017 the same brief combining pixel art and a 3D diorama. They preferred GLM-5.4’s overall scene and DeepSeek’s night lighting. They reported 101,916 tokens for GLM-5.4 and 206,686 for DeepSeek.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.jpg" width="520" alt="Video 1 · Pixel-art hillside shrine comparison"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4">Play video</a>

Type: Evaluation | Date: 2026-11-30

---

<a id="case-86"></a>
### Case 86: [Training optimization benchmark on Ascend 910C](https://x.com/purshow04/status/2127461327383958006) (by [@purshow04](https://x.com/purshow04))

**Track speedup and model FLOPs utilization when an agent tunes training.**

The ResearchBoost team tested agents optimizing LLaVA-1.5-7B BF16 training on eight Ascend 910C accelerators. Their 10-hour comparison shows 51.9% model FLOPs utilization (MFU) for GLM-5.4 and 56.5% for Gemini 4 Neon. In a separate run using ascend-opt, they report GLM-5.4 reached 59.25% MFU and a 6.84× speedup over their baseline.

Related source posts · [@XuHuang1031](https://x.com/XuHuang1031/status/2127410116060402098)

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-01-e1f86fd40d9a.jpg" width="520" alt="Source image 1 · Training optimization benchmark on Ascend 910C"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-02-36aa506b0542.jpg" width="520" alt="Source image 2 · Training optimization benchmark on Ascend 910C"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-03-6717ba38d4f9.jpg" width="520" alt="Source image 3 · Training optimization benchmark on Ascend 910C"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-04-b0fc64d06a32.jpg" width="520" alt="Source image 4 · Training optimization benchmark on Ascend 910C"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-05-acc0cd7415e2.jpg" width="520" alt="Source image 5 · Training optimization benchmark on Ascend 910C"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-06-3ab6561f52d0.jpg" width="520" alt="Source image 6 · Training optimization benchmark on Ascend 910C"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-30

---

<a id="case-88"></a>
### Case 88: [Mountain drift scene in Qoder](https://x.com/sashikantsingh_/status/2127606233133883691) (by [@sashikantsingh_](https://x.com/sashikantsingh_))

**Record elapsed time and inspect vehicle and terrain detail.**

The creator used the same prompt in Qoder. Step 5 took 19 minutes and GLM-5.4 took 28. They preferred Step 5's car detail and noted GLM-5.4's tire smoke and hillside textures.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.jpg" width="520" alt="Video 1 · Mountain drift scene in Qoder"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.mp4">Play video</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-89"></a>
### Case 89: [Marble and domino chain reaction](https://x.com/mikenevermiss/status/2127653511156342824) (by [@mikenevermiss](https://x.com/mikenevermiss))

**Check gravity and collision when evaluating simulated motion.**

The creator gave Step 5 and GLM-5.4 the same task. In the GLM-5.4 run the marble floated off the ramp and the dominoes slid and clipped through each other.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.jpg" width="520" alt="Video 1 · Marble and domino chain reaction"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.mp4">Play video</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-90"></a>
### Case 90: [Open-world hang glider game](https://x.com/Mr_Buzzoni/status/2127722538943840301) (by [@Mr_Buzzoni](https://x.com/Mr_Buzzoni))

**Test the flight controls and landmark discovery in each build.**

The creator asked both models for the same one-file Three.js game. The creator reported 15 minutes for GLM-5.4 and 19 for Step 5, whose build worked on the first try.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.jpg" width="520" alt="Video 1 · Open-world hang glider game"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.mp4">Play video</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-91"></a>
### Case 91: [Island lagoon diorama comparison](https://x.com/ItsmeAjayKV/status/2127943011049095610) (by [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Check the requested landform and record output token counts.**

The creator used the same one-shot settings with no vision input, tool calls, or harness. GLM-5.4 put the island on the shore and used 84,038 output tokens. Step 5 used 35,074.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.jpg" width="520" alt="Video 1 · Island lagoon diorama comparison"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.mp4">Play video</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-92"></a>
### Case 92: [Skiing game across two GLM versions](https://x.com/Intelligence_ai/status/2128012416877199705) (by [@Intelligence_ai](https://x.com/Intelligence_ai))

**Check character rendering and whether signs point the right way.**

DesignArena used the same task for GLM-5.4 and GLM-5.3. GLM-5.4 drew a whole skier but reversed the signs. Its run took 1.2× as long and cost 1.3× as much.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.jpg" width="520" alt="Video 1 · Skiing game across two GLM versions"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.mp4">Play video</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-93"></a>
### Case 93: [One-shot 3D cheetah comparison](https://x.com/AIMind_Ai/status/2128012653297651752) (by [@AIMind_Ai](https://x.com/AIMind_Ai))

**Check that animated body parts stay connected.**

The creator gave both models the same task. Step 5 produced a galloping cheetah in about 2 minutes. GLM-5.4 took 14 minutes and showed a detached head and dangling legs.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.jpg" width="520" alt="Video 1 · One-shot 3D cheetah comparison"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.mp4">Play video</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-95"></a>
### Case 95: [Three.js crocodile river scene](https://x.com/LatentOperatorX/status/2128088963038789942) (by [@LatentOperatorX](https://x.com/LatentOperatorX))

**Record the harness when comparing model versions.**

The creator used the same task at high effort. GLM-5.4 in Pi took 28m 17s and cost $1.64. GLM-5.3 in OpenCode took 57m 02s and cost $3.75.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.jpg" width="520" alt="Video 1 · Three.js crocodile river scene"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.mp4">Play video</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-96"></a>
### Case 96: [Code Arena WebDev scores](https://x.com/arena/status/2128166903113978057) (by [@arena](https://x.com/arena))

**Compare versions in the same leaderboard snapshot.**

Arena reported 1,692 points for GLM-5.4 (Max) and 1,623 for GLM-5.3 (Max) on Code Arena WebDev. Both had a reported median cost of $1.41 per task.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-96-01-8a1c8bb69441.png" width="520" alt="Source image 1 · Code Arena WebDev scores">

Type: Benchmark | Date: 2026-12-02

---

<a id="related-repositories"></a>
## Related Repositories

- [Explore the official ZCode repository](https://github.com/zai-org/ZCode) · Z.ai’s open-source coding workspace with desktop, browser and terminal interfaces.

<a id="acknowledge"></a>
## 🙏 Acknowledge

Thanks to the creators and communities who published the experiments collected here.

[@ItsmeAjayKV](https://x.com/ItsmeAjayKV), [@NFT_Chen](https://x.com/NFT_Chen), [@ivanfioravanti](https://x.com/ivanfioravanti), [@heRiverYY](https://x.com/heRiverYY), [@leo114119](https://x.com/leo114119), [@cfenghub](https://x.com/cfenghub), [@superalesha](https://x.com/superalesha), [@kepochnik](https://x.com/kepochnik), [@dragono64v](https://x.com/dragono64v), [@Mr_Salio](https://x.com/Mr_Salio), [@qwjcool](https://x.com/qwjcool), [@niklaslenz_ai](https://x.com/niklaslenz_ai), [@nemumusitocha](https://x.com/nemumusitocha), [@Kmno4Z62942](https://x.com/Kmno4Z62942), [@RezAIT00](https://x.com/RezAIT00), [@mikeluan123](https://x.com/mikeluan123), [@loktar00](https://x.com/loktar00), [@kiteciyuan48037](https://x.com/kiteciyuan48037), [@j4kcdq](https://x.com/j4kcdq), [@xiangning0](https://x.com/xiangning0), [@louszbd](https://x.com/louszbd), [@bijanbowen](https://x.com/bijanbowen), [@izag82161](https://x.com/izag82161), [@askalphaxiv](https://x.com/askalphaxiv), [@gmi_cloud](https://x.com/gmi_cloud), [@AlicanKiraz0](https://x.com/AlicanKiraz0), [@filicroval](https://x.com/filicroval), [@sfxnz](https://x.com/sfxnz), [@notjazii](https://x.com/notjazii), [@simonw](https://x.com/simonw), [@JustinGorya](https://x.com/JustinGorya), [@plotarmordev](https://x.com/plotarmordev), [@mhgd3250905](https://x.com/mhgd3250905), [@bebuu_ai](https://x.com/bebuu_ai), [@SahilPanhotra](https://x.com/SahilPanhotra), [@SPAC89](https://x.com/SPAC89), [@LatentOperatorX](https://x.com/LatentOperatorX), [@aiislove666](https://x.com/aiislove666), [@xiax0603](https://x.com/xiax0603), [@gosrum](https://x.com/gosrum), [@elliotarledge](https://x.com/elliotarledge), [@purshow04](https://x.com/purshow04), [@sashikantsingh_](https://x.com/sashikantsingh_), [@mikenevermiss](https://x.com/mikenevermiss), [@Mr_Buzzoni](https://x.com/Mr_Buzzoni), [@Intelligence_ai](https://x.com/Intelligence_ai), [@AIMind_Ai](https://x.com/AIMind_Ai), [@arena](https://x.com/arena)

If a case needs a credit correction or removal, please open an issue with its source link.
