<div align="center">

<a href="https://www.zhipuai.cn/zh/news/164?utm_source=github&utm_medium=banner&utm_campaign=awesome-glm-5-4-use-cases&utm_content=readme_banner"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/banner/glm-5-4-use-cases-banner.png" alt="GLM-5.4 用例库" width="760"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE) [![在 ZCode 试用 GLM-5.4](https://img.shields.io/badge/%E5%9C%A8_ZCode_%E8%AF%95%E7%94%A8_GLM--5.4-2563EB)](https://zcode.z.ai/en?utm_source=github&utm_medium=badge&utm_campaign=awesome-glm-5-4-use-cases&utm_content=model_try)

[![English](https://img.shields.io/badge/English-111111)](README.md) [![Español](https://img.shields.io/badge/Espa%C3%B1ol-ffb703)](README_es.md) [![Português](https://img.shields.io/badge/Portugu%C3%AAs-2a9d8f)](README_pt.md) [![日本語](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-52b788)](README_ja.md) [![한국어](https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-4ea8de)](README_ko.md) [![Deutsch](https://img.shields.io/badge/Deutsch-f4a261)](README_de.md) [![Français](https://img.shields.io/badge/Fran%C3%A7ais-e76f51)](README_fr.md) [![Türkçe](https://img.shields.io/badge/T%C3%BCrk%C3%A7e-d62828)](README_tr.md) [![繁體中文](https://img.shields.io/badge/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-8338ec)](README_zh-TW.md) [![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-ef476f)](README_zh-CN.md) [![Русский](https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-577590)](README_ru.md)

</div>

## 🍌 简介

面向开发者的 GLM-5.4 案例集，涵盖创意编程、交互演示和模型评测。

可按任务浏览案例，查看原帖了解实现背景，或参考同题对比来设计自己的实验。

## 📊 概述

- **96 精选 GLM-5.4 案例** · 包括 57 个模型比较以及 3D 场景、动画、游戏原型、骑行挑战和研究的覆盖范围。
- 每个条目都包含来源帖子、发布帐户、日期、一个实用要点和视觉证据。

> [!NOTE]
> 结果和运行时间来自作者自己的测试。当作者使用不同的工具或预览版本时，该条目会标识该上下文。

<a id="quick-start"></a>
## ⚡ 快速开始

[在 ZCode 试用 GLM-5.4](https://zcode.z.ai/en?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-glm-5-4-use-cases&utm_content=browser_try). 使用 ZCode 中的 GLM Coding Plan 登录，选择 GLM-5.4，然后开始执行此集合中的任务。要比较运行，请记录提示、工具、推理设置和经过的时间。

## 📑 目录

| 案例 | 类别 | 展示内容 | 类型 |
| --- | --- | --- | --- |
| [松林小屋与昼夜切换](#case-1) | 3D、动画与视频 | 在小型等距场景里加入可交互的光照和天气。 | Demo |
| [澳洲内陆动物箱景](#case-2) | 3D、动画与视频 | 先搭出有活动动物和日落光照的地形。 | Demo |
| [Blender 探月工程动画](#case-3) | 3D、动画与视频 | 观察代码生成的动画如何组织一场探月任务。 | Demo |
| [龙视角下的飞行宝塔](#case-4) | 3D、动画与视频 | 用指定的摄像机视角来组织场景。 | Demo |
| [机械腕表 3D 建模](#case-5) | 3D、动画与视频 | 先检查机械物件的生成结果，再安排另一模型跑同题。 | Demo |
| [洋房与蓝花楹的昼夜光照](#case-6) | 3D、动画与视频 | 检查光线变化时，同一个场景能否保持一致。 | Demo |
| [未完成的 3D 火箭发射场景](#case-7) | 3D、动画与视频 | 为复杂的 3D 生成任务预先设定耗时上限。 | Limit |
| [3D 体素浮空塔群](#case-8) | 3D、动画与视频 | 检查一个体素场景能否生成多种不同造型。 | Demo |
| [节拍同步粒子动画](#case-9) | 3D、动画与视频 | 检验生成的动画是否达到性能目标。 | Limit |
| [带线框切换的灯塔](#case-10) | 3D、动画与视频 | 在生成的 Three.js 场景中加入光照选项和线框切换。 | Demo |
| [原生 WebGL2 光子追踪器](#case-11) | 3D、动画与视频 | 测试不用外部库也能完成的图形实现。 | Demo |
| [从太空飞向地球](#case-12) | 3D、动画与视频 | 制作一个镜头持续飞向行星的原型。 | Demo |
| [雨夜便利店演示](#case-13) | 3D、动画与视频 | 观察短场景里的雨滴、夜间光照和用色。 | Demo |
| [日本旅行纸艺立体书](#case-14) | 3D、动画与视频 | 让纸艺立体场景随翻页展开。 | Demo |
| [交互式 3D 微距观鸟](#case-15) | 3D、动画与视频 | 用数学几何和着色器制作野生动物的 3D 特写。 | Demo |
| [海边公路 ASCII 动画](#case-16) | 3D、动画与视频 | 在长时间生成前，先核对模型如何理解提示词里的错字。 | Limit |
| [Terra Cubus 六面体素星球](#case-17) | 3D、动画与视频 | 在一个可交互场景中放入六种不同地形。 | Demo |
| [城堡参考图的两轮生成](#case-18) | 3D、动画与视频 | 判断结果前，先确认模型读取了参考图。 | Limit |
| [死神夜骑体素动画](#case-19) | 3D、动画与视频 | 给风格化体素场景加入角色动作和声音。 | Demo |
| [单 HTML 的漓江与 FPS 原型](#case-20) | 3D、动画与视频 | 用单个 HTML 文件交付便于分享的交互原型。 | Demo |
| [东京街景重建](#case-21) | 3D、动画与视频 | 检查生成街景的布局、光照和空间纵深。 | Demo |
| [巴黎街景重建](#case-22) | 3D、动画与视频 | 检查生成的街景能否让人辨认出目标城市。 | Demo |
| [音乐动画《Hello! Hello!》](#case-23) | 3D、动画与视频 | 在视频工作流里分别组织视觉和音乐。 | Demo |
| [雪景首次生成报错](#case-24) | 3D、动画与视频 | 检查后续对话能否修复首次生成的错误。 | Limit |
| [赤色鸟居通往山顶神社](#case-77) | 3D、动画与视频 | 用一条提示词构建可交互的登山场景。 | Demo |
| [借助 Blender 制作玻璃键盘](#case-82) | 3D、动画与视频 | 组织多个模型智能体，规划复杂的 3D 制作。 | Demo |
| [黏土风海岸微缩场景](#case-87) | 3D、动画与视频 | 尝试一次生成带定格动画质感的 3D 场景。 | Demo |
| [体素宝塔花园](#case-94) | 3D、动画与视频 | 生成耗时较长时，仍要检查场景细节。 | Demo |
| [鹈鹕骑车快速测试](#case-25) | 自行车测试 | 用一个小型视觉任务检查初次输出。 | Demo |
| [骑车鹈鹕反向踩踏](#case-26) | 自行车测试 | 检查动画里循环动作的方向。 | Limit |
| [四轮迭代的鹈鹕骑车动画](#case-27) | 自行车测试 | 记录多轮生成对交付耗时的影响。 | Demo |
| [鹈鹕从中国东北骑到南极](#case-28) | 自行车测试 | 让多个界面指标随骑行路线进度同步更新。 | Demo |
| [Brickworld 积木世界游戏原型](#case-29) | 游戏原型 | 做一个有明确通关目标的小游戏。 | Demo |
| [保龄球恐怖游戏](#case-30) | 游戏原型 | 尝试用 Blender 和 Godot 做游戏原型。 | Demo |
| [快递骑手游戏原型](#case-31) | 游戏原型 | 在游玩过程中尝试切换镜头视角。 | Demo |
| [代码生成的醒狮游戏](#case-32) | 游戏原型 | 用代码生成 3D 游戏的画面、动作和音效。 | Demo |
| [山脊晨跑游戏原型](#case-33) | 游戏原型 | 验证越野跑游戏的画面和运动表现。 | Demo |
| [未完成的体素沙盒原型](#case-34) | 游戏原型 | 在项目提前停止时，保留中途结果用于复盘。 | Limit |
| [把论文转成两分钟讲解视频](#case-35) | 办公与研究 | 把研究论文概括成可观看的短视频。 | Integration |
| [圣诞公园滑冰场](#case-36) | 模型对比 | 对比两个模型一次生成复杂等距场景的能力。 | Evaluation |
| [同题 3D 建模质量与耗时](#case-37) | 模型对比 | 对比视觉效果时也记录实际等待时间。 | Evaluation |
| [货船倾覆物理模拟](#case-38) | 模型对比 | 在不同随机种子下检验海浪、船体进水和碰撞。 | Benchmark |
| [雾中竹林与熊猫箱景](#case-39) | 模型对比 | 用同一提示词对比雾气、坡度和物体可见度。 | Evaluation |
| [日本山村与樱花箱景](#case-40) | 模型对比 | 对比两个模型如何处理相同的等距构图题。 | Evaluation |
| [骑车鹈鹕与 Opus 5.5 成本对照](#case-41) | 模型对比 | 记录相同提示词下两个模型的单次生成花费。 | Evaluation |
| [概念车场景对比](#case-42) | 模型对比 | 对照相同任务下的氛围和场景营造。 | Evaluation |
| [HungerG 与 GLM 同题生成](#case-43) | 模型对比 | 对比两个模型在各自最高推理档下的耗时与 token 用量。 | Evaluation |
| [Winterlicht 圣诞箱景](#case-44) | 模型对比 | 对比画面时同时考虑耗时和后续修补。 | Evaluation |
| [火箭推进特斯拉的 SVG 动画](#case-45) | 模型对比 | 对比景深、火箭喷流和画面构图。 | Evaluation |
| [水面渲染同题对比](#case-46) | 模型对比 | 比较两个模型一次生成的水体表面。 | Evaluation |
| [四代 GLM 的鹈鹕骑车](#case-47) | 模型对比 | 用相同的绘画题观察模型版本之间的变化。 | Evaluation |
| [ZCode 绘图拼盘](#case-48) | 模型对比 | 对比不同物件的生成图，同时记录耗时和 token 用量。 | Evaluation |
| [体素猫推倒玻璃杯](#case-49) | 模型对比 | 用同一场景测试不同代模型的动作表现。 | Evaluation |
| [双模型游戏可玩性对比](#case-50) | 模型对比 | 实际游玩两个版本，比较物体行为和交付耗时。 | Evaluation |
| [地下城游戏原型](#case-51) | 模型对比 | 比较两个模型如何实现同一个地牢创意。 | Evaluation |
| [停在向日葵上的蜜蜂](#case-52) | 模型对比 | 用小型自然场景对比两个模型的输出。 | Evaluation |
| [Tiger Reef 体素场景](#case-53) | 模型对比 | 观察更丰富的体素细节是否伴随几何误差。 | Evaluation |
| [鱼缸破裂物理模拟](#case-54) | 模型对比 | 比较模拟效果前，先确认每个网页能打开。 | Limit |
| [迷你飞梭竞速游戏](#case-55) | 模型对比 | 对比两个模型如何实现同一个小型竞速任务。 | Evaluation |
| [樱花街边篮球场](#case-56) | 模型对比 | 对比插画风夜景，并记录生成耗时。 | Evaluation |
| [三模型鹈鹕骑车动画](#case-57) | 模型对比 | 用同一题目对比三个模型的动画输出。 | Evaluation |
| [GLM 与 DeepSeek 前端同题对照](#case-58) | 模型对比 | 用已经熟悉的前端模型作为对照基线。 | Evaluation |
| [单 HTML 文件的骑车孔雀 SVG](#case-59) | 模型对比 | 对比羽毛细节、自行车几何和整体构图。 | Evaluation |
| [Frogger 的跨代玩法对比](#case-60) | 模型对比 | 用同一个游戏提示词比较精灵素材和角色动画。 | Evaluation |
| [Gaussian Splat 雪村场景](#case-61) | 模型对比 | 比较模型如何表现同一个积雪村庄。 | Evaluation |
| [在 ZCode 生成雨夜便利店](#case-62) | 模型对比 | 比较不同推理档位下湿地反光及光照处理。 | Evaluation |
| [同题一次生成悬浮岛和水体](#case-63) | 模型对比 | 比较一次生成时，场景结构是否完整，水体能否自然衔接。 | Evaluation |
| [四模型 3D 场景质量对比](#case-64) | 模型对比 | 结合各模型的推理设置一起看画面。 | Evaluation |
| [琉璃机械孔雀开屏动画](#case-65) | 模型对比 | 在同一个 SVG 任务里对比材质表现和等待时间。 | Evaluation |
| [太空步动画的跨版本对照](#case-66) | 模型对比 | 固定同题设置，比较两次生成的耗时和费用。 | Evaluation |
| [ZCode 骑车鹈鹕与 Gemini 同题](#case-67) | 模型对比 | 分别比较环境构图、角色和自行车细节。 | Evaluation |
| [GLM-5.3 与 5.4 的骑车鹈鹕动画](#case-68) | 模型对比 | 观察两个版本如何处理同一个视觉任务。 | Evaluation |
| [教堂、双螺旋图书馆与涡轮机](#case-69) | 模型对比 | 对比建筑和机械模型在几何结构上的表现。 | Evaluation |
| [柠檬树下弹钢琴的 SVG 动画](#case-70) | 模型对比 | 用同一题目比较平面插画和立体场景。 | Evaluation |
| [澳洲袋鼠骑车 SVG](#case-71) | 模型对比 | 比较两代 GLM 模型如何完成骑车动画。 | Evaluation |
| [月球风力发电机动画](#case-72) | 模型对比 | 检验生成的设计是否考虑了任务的物理前提。 | Evaluation |
| [室内赛道同题对比](#case-73) | 模型对比 | 比较赛道布局、灯光和场景构图。 | Evaluation |
| [夜景里的发光蘑菇](#case-74) | 模型对比 | 用相同提示词对照两种模型的弱光场景。 | Evaluation |
| [含失败基线的三模型场景对照](#case-75) | 模型对比 | 比较能生成成品的模型时，同时记录未成功的测试。 | Evaluation |
| [水上飞机渲染对照](#case-76) | 模型对比 | 比较水体、机身造型和镜头取景。 | Evaluation |
| [Terminal-Bench 4.0 模型对比](#case-78) | 模型对比 | 对照不同代模型在终端任务中的得分。 | Benchmark |
| [KernelBench-CUDA 三项优化测试](#case-79) | 模型对比 | 同时检查结果正确性和优化随时间的变化。 | Benchmark |
| [KernelBench-Mega 优化轨迹](#case-80) | 模型对比 | 记录首次得分耗时和最终加速比。 | Benchmark |
| [雪景温室微缩场景对比](#case-81) | 模型对比 | 在同一个 3D 任务中比较场景细节和输出 token 数。 | Evaluation |
| [两款模型的像素风微缩场景对比](#case-83) | 模型对比 | 在同一个 3D 任务中比较场景布局和操作体验。 | Evaluation |
| [四款模型的工厂仿真评测](#case-84) | 模型对比 | 用离线 HTML 仿真评估任务调度和机器人协作。 | Benchmark |
| [像素风山坡神社对比](#case-85) | 模型对比 | 在同一个 3D 任务中比较像素风细节和夜景照明。 | Evaluation |
| [昇腾 910C 训练优化评测](#case-86) | 模型对比 | 衡量智能体优化训练时的加速效果和模型 FLOPs 利用率。 | Benchmark |
| [Qoder 山路漂移对照](#case-88) | 模型对比 | 记录生成耗时，同时检查车辆细节与地形。 | Evaluation |
| [弹珠与多米诺骨牌连锁反应](#case-89) | 模型对比 | 评估物体运动时，检查重力和碰撞表现。 | Evaluation |
| [开放世界悬挂式滑翔游戏](#case-90) | 模型对比 | 分别测试两个版本的飞行操控与地标探索。 | Evaluation |
| [海岛潟湖微缩场景对比](#case-91) | 模型对比 | 检查生成的地貌是否符合要求，并记录输出 token 数。 | Evaluation |
| [两代 GLM 的滑雪游戏对比](#case-92) | 模型对比 | 检查角色是否绘制完整，以及路牌方向是否正确。 | Evaluation |
| [一次生成 3D 猎豹对比](#case-93) | 模型对比 | 检查角色运动时各部位是否连在一起。 | Evaluation |
| [Three.js 河中鳄鱼场景](#case-95) | 模型对比 | 比较模型版本时，记录智能体运行框架。 | Evaluation |
| [Code Arena WebDev 得分对照](#case-96) | 模型对比 | 在同一次榜单更新中比较两代模型。 | Benchmark |

| 章节 | 用途 |
| --- | --- |
| [相关仓库](#related-repositories) | 查找官方 ZCode 源代码存储库 |
| [快速开始](#quick-start) | 打开使用GLM-5.4的官方工具 |
| [致谢](#acknowledge) | 查找制作人员并请求更正 |

## 🎨 3D、动画与视频

<a id="case-1"></a>
### 案例 1: [松林小屋与昼夜切换](https://x.com/ItsmeAjayKV/status/2125615300825796878) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**在小型等距场景里加入可交互的光照和天气。**

作者展示了一次生成的松林和小屋，并指出小屋比例偏小。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.webp" width="520" alt="视频 1 · 松林小屋与昼夜切换"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4">播放视频</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-2"></a>
### 案例 2: [澳洲内陆动物箱景](https://x.com/ItsmeAjayKV/status/2125488015292383643) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**先搭出有活动动物和日落光照的地形。**

画面有跳跃的袋鼠、鸸鹋和干涸的河床。作者还公开了这次生成的 token 用量。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.webp" width="520" alt="视频 1 · 澳洲内陆动物箱景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4">播放视频</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-3"></a>
### 案例 3: [Blender 探月工程动画](https://x.com/NFT_Chen/status/2125277324954505223) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**观察代码生成的动画如何组织一场探月任务。**

转发者将发射、对接、月面活动和月球车画面归因于 GLM-5.4 与 Blender。链接指向分享这些画面的帖子。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.webp" width="520" alt="视频 1 · Blender 探月工程动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4">播放视频</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-4"></a>
### 案例 4: [龙视角下的飞行宝塔](https://x.com/ItsmeAjayKV/status/2125185061159137375) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**用指定的摄像机视角来组织场景。**

作者在 ZCode 生成了这个场景，并表示没有使用外部工具。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.webp" width="520" alt="视频 1 · 龙视角下的飞行宝塔"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4">播放视频</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-5"></a>
### 案例 5: [机械腕表 3D 建模](https://x.com/ivanfioravanti/status/2125159992542335190) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**先检查机械物件的生成结果，再安排另一模型跑同题。**

作者用两份附件展示了 GLM-5.4 生成的腕表，并说另一模型的同题测试当时还在运行。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.webp" width="520" alt="视频 1 · 机械腕表 3D 建模"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4">播放视频</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-02-fcfdadcbcfd3.webp" width="520" alt="源图片 2 · 机械腕表 3D 建模"></td></tr>
</table>

Type: Demo | Date: 2026-11-24

---

<a id="case-6"></a>
### 案例 6: [洋房与蓝花楹的昼夜光照](https://x.com/NFT_Chen/status/2125138973614088267) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**检查光线变化时，同一个场景能否保持一致。**

视频展示白色洋房立面和蓝花楹，光照从白天过渡到傍晚与夜晚。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.webp" width="520" alt="视频 1 · 洋房与蓝花楹的昼夜光照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4">播放视频</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-7"></a>
### 案例 7: [未完成的 3D 火箭发射场景](https://x.com/heRiverYY/status/2125114693505400843) (作者 [@heRiverYY](https://x.com/heRiverYY))

**为复杂的 3D 生成任务预先设定耗时上限。**

作者在约 3 小时 12 分钟后停止任务，并发布了未完成场景的截图与视频。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.webp" width="520" alt="视频 1 · 未完成的 3D 火箭发射场景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4">播放视频</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-02-ae4f04a44a46.webp" width="520" alt="源图片 2 · 未完成的 3D 火箭发射场景"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-03-bd132f696e2b.webp" width="520" alt="源图片 3 · 未完成的 3D 火箭发射场景"></td></tr>
</table>

Type: Limit | Date: 2026-11-24

---

<a id="case-8"></a>
### 案例 8: [3D 体素浮空塔群](https://x.com/leo114119/status/2125016798190027262) (作者 [@leo114119](https://x.com/leo114119))

**检查一个体素场景能否生成多种不同造型。**

结果包含七座浮空建筑和飞鸟。作者指出生成耗时较长。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.webp" width="520" alt="视频 1 · 3D 体素浮空塔群"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4">播放视频</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-9"></a>
### 案例 9: [节拍同步粒子动画](https://x.com/cfenghub/status/2125011513195082204) (作者 [@cfenghub](https://x.com/cfenghub))

**检验生成的动画是否达到性能目标。**

作者希望在 Three.js 和 GLSL 中让 300 万个粒子跟上节拍，报告称录制演示实际运行了 100 万个粒子。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.webp" width="520" alt="视频 1 · 节拍同步粒子动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4">播放视频</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-10"></a>
### 案例 10: [带线框切换的灯塔](https://x.com/ItsmeAjayKV/status/2124978706586477050) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**在生成的 Three.js 场景中加入光照选项和线框切换。**

作者一次生成了灯塔及旁边的小屋，并提供多种光线设置。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.webp" width="520" alt="视频 1 · 带线框切换的灯塔"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-11"></a>
### 案例 11: [原生 WebGL2 光子追踪器](https://x.com/superalesha/status/2124930242972156027) (作者 [@superalesha](https://x.com/superalesha))

**测试不用外部库也能完成的图形实现。**

作者在 OpenCode 中让 GLM-5.4 从零生成两个原生 WebGL2 场景，并展示结果。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.webp" width="520" alt="视频 1 · 原生 WebGL2 光子追踪器"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-12"></a>
### 案例 12: [从太空飞向地球](https://x.com/kepochnik/status/2124911437772669313) (作者 [@kepochnik](https://x.com/kepochnik))

**制作一个镜头持续飞向行星的原型。**

作者发布飞向地球的镜头，报告本次生成耗时 44 分钟。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.webp" width="520" alt="视频 1 · 从太空飞向地球"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-13"></a>
### 案例 13: [雨夜便利店演示](https://x.com/dragono64v/status/2124819635828887944) (作者 [@dragono64v](https://x.com/dragono64v))

**观察短场景里的雨滴、夜间光照和用色。**

多条帖子转发了同一画面，将它归因于 GLM-5.4。其中一个账号报告称，最高推理档花了较长时间才生成。

相关来源帖子 · [@BilalGreyrat](https://x.com/BilalGreyrat/status/2124884777501172045), [@itsfazley](https://x.com/itsfazley/status/2124885765528453299)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.webp" width="520" alt="视频 1 · 雨夜便利店演示"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-14"></a>
### 案例 14: [日本旅行纸艺立体书](https://x.com/ivanfioravanti/status/2124884426072916153) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**让纸艺立体场景随翻页展开。**

作者使用最高推理档生成了以日本旅行场景为主题的翻页动画。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.webp" width="520" alt="视频 1 · 日本旅行纸艺立体书"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-15"></a>
### 案例 15: [交互式 3D 微距观鸟](https://x.com/Mr_Salio/status/2124838731345453467) (作者 [@Mr_Salio](https://x.com/Mr_Salio))

**用数学几何和着色器制作野生动物的 3D 特写。**

智谱官方公告将这个作品署名为夜神不说话。演示用数学几何和自定义 GLSL 着色器实现，相关 X 帖子分享了演示画面。

相关来源帖子 · [@chetaslua](https://x.com/chetaslua/status/2124830505413829082), [@ai_for_success](https://x.com/ai_for_success/status/2124820522873786512)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.webp" width="520" alt="视频 1 · 交互式 3D 微距观鸟"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.webp" width="520" alt="视频 2 · 交互式 3D 微距观鸟"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4">播放视频</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.webp" width="520" alt="视频 3 · 交互式 3D 微距观鸟"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4">播放视频</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-16"></a>
### 案例 16: [海边公路 ASCII 动画](https://x.com/qwjcool/status/2124823187016020441) (作者 [@qwjcool](https://x.com/qwjcool))

**在长时间生成前，先核对模型如何理解提示词里的错字。**

作者表示，GLM-5.4 跑了六个多小时，只生成了汽车版本，并与此前 Gemini 的耗时作了比较。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.webp" width="520" alt="视频 1 · 海边公路 ASCII 动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4">播放视频</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-17"></a>
### 案例 17: [Terra Cubus 六面体素星球](https://x.com/niklaslenz_ai/status/2124813394129633627) (作者 [@niklaslenz_ai](https://x.com/niklaslenz_ai))

**在一个可交互场景中放入六种不同地形。**

作者用一条提示词生成六面体星球，后来单独调整了摄像机控制。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.webp" width="520" alt="视频 1 · Terra Cubus 六面体素星球"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-18"></a>
### 案例 18: [城堡参考图的两轮生成](https://x.com/nemumusitocha/status/2124803805342826658) (作者 [@nemumusitocha](https://x.com/nemumusitocha))

**判断结果前，先确认模型读取了参考图。**

作者发现第一轮没有读到参考图后重试。帖子展示两轮结果，并指出新版的门上方仍有结构错误。

相关来源帖子 · [@nemumusitocha](https://x.com/nemumusitocha/status/2124752890611040543)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.webp" width="520" alt="视频 1 · 城堡参考图的两轮生成"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4">播放视频</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-02-7e290f4805a6.webp" width="520" alt="源图片 2 · 城堡参考图的两轮生成"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-03-e8db5a779bda.webp" width="520" alt="源图片 3 · 城堡参考图的两轮生成"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-04-6b1f1c365372.webp" width="520" alt="源图片 4 · 城堡参考图的两轮生成"></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.webp" width="520" alt="视频 5 · 城堡参考图的两轮生成"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4">播放视频</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-06-b6c89ea90bf4.webp" width="520" alt="源图片 6 · 城堡参考图的两轮生成"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-07-c3a371cdc197.webp" width="520" alt="源图片 7 · 城堡参考图的两轮生成"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-08-4ba7d5625ac5.webp" width="520" alt="源图片 8 · 城堡参考图的两轮生成"></td></tr>
</table>

Type: Limit | Date: 2026-11-23

---

<a id="case-19"></a>
### 案例 19: [死神夜骑体素动画](https://x.com/ivanfioravanti/status/2124793951546691814) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**给风格化体素场景加入角色动作和声音。**

作者说结果包含月光、长阴影、完整的角色动画绑定和配乐。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.webp" width="520" alt="视频 1 · 死神夜骑体素动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-20"></a>
### 案例 20: [单 HTML 的漓江与 FPS 原型](https://x.com/Kmno4Z62942/status/2124760751843991771) (作者 [@Kmno4Z62942](https://x.com/Kmno4Z62942))

**用单个 HTML 文件交付便于分享的交互原型。**

作者在预览版测试了漓江场景和第一人称游戏，限制每项成果只能使用一个 HTML 文件。

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-01-404783abaef7.webp" width="520" alt="源图片 1 · 单 HTML 的漓江与 FPS 原型"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-02-bc2f2feee4b3.webp" width="520" alt="源图片 2 · 单 HTML 的漓江与 FPS 原型"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-03-af66ca84178a.webp" width="520" alt="源图片 3 · 单 HTML 的漓江与 FPS 原型"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-04-54aa8e842fd4.webp" width="520" alt="源图片 4 · 单 HTML 的漓江与 FPS 原型"></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-21"></a>
### 案例 21: [东京街景重建](https://x.com/RezAIT00/status/2124755397034578258) (作者 [@RezAIT00](https://x.com/RezAIT00))

**检查生成街景的布局、光照和空间纵深。**

作者分享 GLM-5.4 生成的东京街景视频，并在原帖讨论生成过程。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.webp" width="520" alt="视频 1 · 东京街景重建"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-22"></a>
### 案例 22: [巴黎街景重建](https://x.com/RezAIT00/status/2124754993353719994) (作者 [@RezAIT00](https://x.com/RezAIT00))

**检查生成的街景能否让人辨认出目标城市。**

作者发布了用 GLM-5.4 生成的巴黎街景片段。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.webp" width="520" alt="视频 1 · 巴黎街景重建"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-23"></a>
### 案例 23: [音乐动画《Hello! Hello!》](https://x.com/mikeluan123/status/2124727805409980521) (作者 [@mikeluan123](https://x.com/mikeluan123))

**在视频工作流里分别组织视觉和音乐。**

Mike Luan 在制作中使用了 GLM-5.4，以 HTML 和 Canvas 渲染画面，并由独立的音乐生成模型制作配乐。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.webp" width="520" alt="视频 1 · 音乐动画《Hello! Hello!》"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-24"></a>
### 案例 24: [雪景首次生成报错](https://x.com/loktar00/status/2124765267066491329) (作者 [@loktar00](https://x.com/loktar00))

**检查后续对话能否修复首次生成的错误。**

作者保留第一次尝试的报错画面，并记录后续尝试。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.webp" width="520" alt="视频 1 · 雪景首次生成报错"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4">播放视频</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-77"></a>
### 案例 77: [赤色鸟居通往山顶神社](https://x.com/ItsmeAjayKV/status/2125926039800943087) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**用一条提示词构建可交互的登山场景。**

作者称 GLM-5.4 一次生成场景，未使用视觉输入、智能体框架或工具调用。画面展示红色鸟居沿山路通往神社。作者还报告成品包含攀登动画和音效。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.jpg" width="520" alt="视频 1 · 赤色鸟居通往山顶神社"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4">播放视频</a>

Type: Demo | Date: 2026-11-26

---

<a id="case-82"></a>
### 案例 82: [借助 Blender 制作玻璃键盘](https://x.com/dragono64v/status/2126722064455451050) (作者 [@dragono64v](https://x.com/dragono64v))

**组织多个模型智能体，规划复杂的 3D 制作。**

作者称 GLM-5.4 制订了项目方案，把任务分给其他 GLM-5.4 智能体，并用 Blender 为键盘的部分结构建模。据作者记录，全程耗时 18 小时 31 分钟，含渲染，共消耗 5.3 亿 token。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.jpg" width="520" alt="视频 1 · 借助 Blender 制作玻璃键盘"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4">播放视频</a>

Type: Demo | Date: 2026-11-28

---

<a id="case-87"></a>
### 案例 87: [黏土风海岸微缩场景](https://x.com/ItsmeAjayKV/status/2127603348488822803) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**尝试一次生成带定格动画质感的 3D 场景。**

作者未提供视觉输入、调用工具或使用智能体框架。按作者记录，GLM-5.4 这次生成用了 87,861 个 token。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.jpg" width="520" alt="视频 1 · 黏土风海岸微缩场景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.mp4">播放视频</a>

Type: Demo | Date: 2026-12-01

---

<a id="case-94"></a>
### 案例 94: [体素宝塔花园](https://x.com/notjazii/status/2128071462351479277) (作者 [@notjazii](https://x.com/notjazii))

**生成耗时较长时，仍要检查场景细节。**

作者记录 GLM-5.4 用了约 90 分钟生成花园，并认为结果与目标设计仍有差距。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.jpg" width="520" alt="视频 1 · 体素宝塔花园"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.mp4">播放视频</a>

Type: Demo | Date: 2026-12-02

---

## 🚲 自行车测试

<a id="case-25"></a>
### 案例 25: [鹈鹕骑车快速测试](https://x.com/kiteciyuan48037/status/2125475044331839732) (作者 [@kiteciyuan48037](https://x.com/kiteciyuan48037))

**用一个小型视觉任务检查初次输出。**

作者将截图标为自己的 GLM-5.4 鹈鹕骑车测试。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-25-01-e41f81c4dac1.webp" width="520" alt="源图片 1 · 鹈鹕骑车快速测试">

Type: Demo | Date: 2026-11-25

---

<a id="case-26"></a>
### 案例 26: [骑车鹈鹕反向踩踏](https://x.com/j4kcdq/status/2124777153984381252) (作者 [@j4kcdq](https://x.com/j4kcdq))

**检查动画里循环动作的方向。**

作者指出场景能看出是在骑车，但鹈鹕的腿在倒着蹬踏板。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.webp" width="520" alt="视频 1 · 骑车鹈鹕反向踩踏"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4">播放视频</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-27"></a>
### 案例 27: [四轮迭代的鹈鹕骑车动画](https://x.com/xiangning0/status/2124763740713435563) (作者 [@xiangning0](https://x.com/xiangning0))

**记录多轮生成对交付耗时的影响。**

作者报告模型生成了四版，过了一个多小时才返回最终动画。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.webp" width="520" alt="视频 1 · 四轮迭代的鹈鹕骑车动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-28"></a>
### 案例 28: [鹈鹕从中国东北骑到南极](https://x.com/NFT_Chen/status/2124740212744192088) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**让多个界面指标随骑行路线进度同步更新。**

演示中的场景变化会同步更新里程、温度、路线图和进度条。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.webp" width="520" alt="视频 1 · 鹈鹕从中国东北骑到南极"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

## 🎮 游戏原型

<a id="case-29"></a>
### 案例 29: [Brickworld 积木世界游戏原型](https://x.com/louszbd/status/2124763783805694457) (作者 [@louszbd](https://x.com/louszbd))

**做一个有明确通关目标的小游戏。**

作者说游戏以抵达火箭发射台为终点。公开视频展示了地图、计分和任务栏。

相关来源帖子 · [@testingcatalog](https://x.com/testingcatalog/status/2124825630852194638), [@karanC_12](https://x.com/karanC_12/status/2124772516401168823)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.webp" width="520" alt="视频 1 · Brickworld 积木世界游戏原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.webp" width="520" alt="视频 2 · Brickworld 积木世界游戏原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4">播放视频</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-30"></a>
### 案例 30: [保龄球恐怖游戏](https://x.com/bijanbowen/status/2125460689015980038) (作者 [@bijanbowen](https://x.com/bijanbowen))

**尝试用 Blender 和 Godot 做游戏原型。**

作者注明用了这两个工具，并播放了 GLM-5.4 辅助制作的游戏画面。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.webp" width="520" alt="视频 1 · 保龄球恐怖游戏"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4">播放视频</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-31"></a>
### 案例 31: [快递骑手游戏原型](https://x.com/loktar00/status/2125102425824710670) (作者 [@loktar00](https://x.com/loktar00))

**在游玩过程中尝试切换镜头视角。**

作者提到原型加入了意料之外的视角切换，视频展示了实际运行画面。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.webp" width="520" alt="视频 1 · 快递骑手游戏原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4">播放视频</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-32"></a>
### 案例 32: [代码生成的醒狮游戏](https://x.com/leo114119/status/2125022416787415452) (作者 [@leo114119](https://x.com/leo114119))

**用代码生成 3D 游戏的画面、动作和音效。**

作者称场景、角色动作和锣鼓音效均由代码生成，未使用现成图像或音频，游戏小于 1 MB。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.webp" width="520" alt="视频 1 · 代码生成的醒狮游戏"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4">播放视频</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-33"></a>
### 案例 33: [山脊晨跑游戏原型](https://x.com/izag82161/status/2124926484565647535) (作者 [@izag82161](https://x.com/izag82161))

**验证越野跑游戏的画面和运动表现。**

作者用视频展示了一个黎明时分沿山脊奔跑的原型。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.webp" width="520" alt="视频 1 · 山脊晨跑游戏原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-34"></a>
### 案例 34: [未完成的体素沙盒原型](https://x.com/RezAIT00/status/2124891677362200902) (作者 [@RezAIT00](https://x.com/RezAIT00))

**在项目提前停止时，保留中途结果用于复盘。**

作者说明游戏未做完，并发布了停止开发时已能展示的画面。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.webp" width="520" alt="视频 1 · 未完成的体素沙盒原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4">播放视频</a>

Type: Limit | Date: 2026-11-23

---

## 📚 办公与研究

<a id="case-35"></a>
### 案例 35: [把论文转成两分钟讲解视频](https://x.com/askalphaxiv/status/2124901790193967187) (作者 [@askalphaxiv](https://x.com/askalphaxiv))

**把研究论文概括成可观看的短视频。**

alphaXiv 展示了论文转视频的工作流，并表示主页可播放热门论文的讲解视频。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.webp" width="520" alt="视频 1 · 把论文转成两分钟讲解视频"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4">播放视频</a>

Type: Integration | Date: 2026-11-23

---

## ⚖️ 模型对比

<a id="case-36"></a>
### 案例 36: [圣诞公园滑冰场](https://x.com/ItsmeAjayKV/status/2125745097430216940) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**对比两个模型一次生成复杂等距场景的能力。**

作者对 GLM-5.4 和 DeepSeek 使用同一提示词，对照滑冰者动作、场景尺度和 token 用量。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.webp" width="520" alt="视频 1 · 圣诞公园滑冰场"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-37"></a>
### 案例 37: [同题 3D 建模质量与耗时](https://x.com/gmi_cloud/status/2125744736598409255) (作者 [@gmi_cloud](https://x.com/gmi_cloud))

**对比视觉效果时也记录实际等待时间。**

GMI Cloud 并排展示 GLM-5.4 与 Kimi K3.1 的结果，并称这次 GLM 的耗时约为 Kimi K3.1 的十倍。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.webp" width="520" alt="视频 1 · 同题 3D 建模质量与耗时"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-38"></a>
### 案例 38: [货船倾覆物理模拟](https://x.com/AlicanKiraz0/status/2125643741616861346) (作者 [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**在不同随机种子下检验海浪、船体进水和碰撞。**

作者用四个随机种子比较 GLM-5.4 和 DeepSeek 实现的船舶物理任务，包含静态和动态试验。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.webp" width="520" alt="视频 1 · 货船倾覆物理模拟"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4">播放视频</a>

Type: Benchmark | Date: 2026-11-25

---

<a id="case-39"></a>
### 案例 39: [雾中竹林与熊猫箱景](https://x.com/ItsmeAjayKV/status/2125544058680651964) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**用同一提示词对比雾气、坡度和物体可见度。**

作者用 GLM-5.4 和 DeepSeek 跑同题，讨论地形、雾气、熊猫的可见度以及场景密度。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.webp" width="520" alt="视频 1 · 雾中竹林与熊猫箱景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-40"></a>
### 案例 40: [日本山村与樱花箱景](https://x.com/ItsmeAjayKV/status/2125433632076837024) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**对比两个模型如何处理相同的等距构图题。**

作者请 GLM-5.4 和 DeepSeek 搭建日本山村，指出了两种成品在构图和建模上的差异。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.webp" width="520" alt="视频 1 · 日本山村与樱花箱景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-41"></a>
### 案例 41: [骑车鹈鹕与 Opus 5.5 成本对照](https://x.com/filicroval/status/2125300216257749281) (作者 [@filicroval](https://x.com/filicroval))

**记录相同提示词下两个模型的单次生成花费。**

作者说两个模型收到同一提示词，并报告该次 GLM 生成费用更低。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.webp" width="520" alt="视频 1 · 骑车鹈鹕与 Opus 5.5 成本对照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-42"></a>
### 案例 42: [概念车场景对比](https://x.com/sfxnz/status/2125239988623200754) (作者 [@sfxnz](https://x.com/sfxnz))

**对照相同任务下的氛围和场景营造。**

作者在各自的运行工具中为 GLM-5.4 和 DeepSeek 使用相同提示词，并评论了两边成品的画面。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.webp" width="520" alt="视频 1 · 概念车场景对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-43"></a>
### 案例 43: [HungerG 与 GLM 同题生成](https://x.com/notjazii/status/2125209375782601108) (作者 [@notjazii](https://x.com/notjazii))

**对比两个模型在各自最高推理档下的耗时与 token 用量。**

作者使用相同提示词，并记录了测试环境中的耗时和 token 消耗差异。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.webp" width="520" alt="视频 1 · HungerG 与 GLM 同题生成"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-44"></a>
### 案例 44: [Winterlicht 圣诞箱景](https://x.com/ivanfioravanti/status/2124937274148499896) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**对比画面时同时考虑耗时和后续修补。**

作者发布了 GLM-5.4 和 Gemini 4 Neon 版本，报告了两次耗时，并指出 GLM 结果需要后续修补。

相关来源帖子 · [@ivanfioravanti](https://x.com/ivanfioravanti/status/2125171316151951692)

<table>
<tr><td valign="top"><strong>GLM-5.4</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.webp" width="520" alt="视频 1 · Winterlicht 圣诞箱景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4">播放视频</a></td><td valign="top"><strong>Gemini 4 Neon</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.webp" width="520" alt="视频 2 · Winterlicht 圣诞箱景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-45"></a>
### 案例 45: [火箭推进特斯拉的 SVG 动画](https://x.com/leo114119/status/2125039198117749127) (作者 [@leo114119](https://x.com/leo114119))

**对比景深、火箭喷流和画面构图。**

并排的 SVG 测试展示 GLM-5.4 和 Gemini 4 Neon 在镜头景深和光照上的差异。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.webp" width="520" alt="视频 1 · 火箭推进特斯拉的 SVG 动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-46"></a>
### 案例 46: [水面渲染同题对比](https://x.com/ItsmeAjayKV/status/2125019064225468475) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**比较两个模型一次生成的水体表面。**

作者说 GLM-5.4 和 DeepSeek 接收同一提示词，未调用工具，并对比了两边如何处理水体。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.webp" width="520" alt="视频 1 · 水面渲染同题对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-47"></a>
### 案例 47: [四代 GLM 的鹈鹕骑车](https://x.com/simonw/status/2125017693917155424) (作者 [@simonw](https://x.com/simonw))

**用相同的绘画题观察模型版本之间的变化。**

Simon Willison 对比 5.1 至 5.4，指出 5.2 到 5.3 之间的画风变化。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-47-01-96266cfde9b0.webp" width="520" alt="源图片 1 · 四代 GLM 的鹈鹕骑车">

Type: Evaluation | Date: 2026-11-24

---

<a id="case-48"></a>
### 案例 48: [ZCode 绘图拼盘](https://x.com/leo114119/status/2125007234971164783) (作者 [@leo114119](https://x.com/leo114119))

**对比不同物件的生成图，同时记录耗时和 token 用量。**

原帖附 GLM-5.4 和 Gemini 4 Neon 的截图，并记录了这次 ZCode 绘图的耗时与 token 用量。

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-01-8714a6340e24.webp" width="520" alt="源图片 1 · ZCode 绘图拼盘"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-02-31db5ae02082.webp" width="520" alt="源图片 2 · ZCode 绘图拼盘"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-49"></a>
### 案例 49: [体素猫推倒玻璃杯](https://x.com/filicroval/status/2124968635122721202) (作者 [@filicroval](https://x.com/filicroval))

**用同一场景测试不同代模型的动作表现。**

作者用 GLM-5.4 生成猫的体素动画，再把相同提示词交给 GLM-5.3。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.webp" width="520" alt="视频 1 · 体素猫推倒玻璃杯"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-50"></a>
### 案例 50: [双模型游戏可玩性对比](https://x.com/JustinGorya/status/2124968064529662244) (作者 [@JustinGorya](https://x.com/JustinGorya))

**实际游玩两个版本，比较物体行为和交付耗时。**

测试者记录了两个版本的错误与交互。Gemini 4 Neon 在 Devin 中运行，两次测试所用的工具不同。

采集时，作者在 X 个人简介中自称是 Devin AI 和 Cognition 的大使。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.webp" width="520" alt="视频 1 · 双模型游戏可玩性对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-51"></a>
### 案例 51: [地下城游戏原型](https://x.com/loktar00/status/2124956400304398741) (作者 [@loktar00](https://x.com/loktar00))

**比较两个模型如何实现同一个地牢创意。**

作者展示 GLM-5.4 与 DeepSeek Flash 的运行画面，并指出原提示词的发布位置。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.webp" width="520" alt="视频 1 · 地下城游戏原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-52"></a>
### 案例 52: [停在向日葵上的蜜蜂](https://x.com/loktar00/status/2124931575372509439) (作者 [@loktar00](https://x.com/loktar00))

**用小型自然场景对比两个模型的输出。**

作者并排分享 GLM-5.4 和 DeepSeek 在蜜蜂与向日葵任务上的成品。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.webp" width="520" alt="视频 1 · 停在向日葵上的蜜蜂"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-53"></a>
### 案例 53: [Tiger Reef 体素场景](https://x.com/ivanfioravanti/status/2124919049008112119) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**观察更丰富的体素细节是否伴随几何误差。**

作者将 GLM-5.4 与 DeepSeek 对比，指出 GLM 结果的细节较多，也有局部几何错误。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.webp" width="520" alt="视频 1 · Tiger Reef 体素场景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-54"></a>
### 案例 54: [鱼缸破裂物理模拟](https://x.com/plotarmordev/status/2124896438295638375) (作者 [@plotarmordev](https://x.com/plotarmordev))

**比较模拟效果前，先确认每个网页能打开。**

作者称 GLM-5.4 首次交付的页面无法加载，Opus 5.5 版本则演示了水位下降。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.webp" width="520" alt="视频 1 · 鱼缸破裂物理模拟"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4">播放视频</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-55"></a>
### 案例 55: [迷你飞梭竞速游戏](https://x.com/loktar00/status/2124887319161590107) (作者 [@loktar00](https://x.com/loktar00))

**对比两个模型如何实现同一个小型竞速任务。**

作者在一个视频中并排展示 GLM-5.4 和 DeepSeek Flash 成品。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.webp" width="520" alt="视频 1 · 迷你飞梭竞速游戏"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-56"></a>
### 案例 56: [樱花街边篮球场](https://x.com/mhgd3250905/status/2124884267436228885) (作者 [@mhgd3250905](https://x.com/mhgd3250905))

**对比插画风夜景，并记录生成耗时。**

作者报告，这个街边篮球场用 Gemini 4 Neon 生成花了 11 分钟，用 GLM-5.4 花了约 108 分钟。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.webp" width="520" alt="视频 1 · 樱花街边篮球场"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.webp" width="520" alt="视频 2 · 樱花街边篮球场"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-57"></a>
### 案例 57: [三模型鹈鹕骑车动画](https://x.com/bebuu_ai/status/2124827231025537347) (作者 [@bebuu_ai](https://x.com/bebuu_ai))

**用同一题目对比三个模型的动画输出。**

作者展示 GPT-6.2 Astra、GLM-5.4 和 Gemini 4 Neon 制作的骑车鹈鹕画面。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.webp" width="520" alt="视频 1 · 三模型鹈鹕骑车动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-58"></a>
### 案例 58: [GLM 与 DeepSeek 前端同题对照](https://x.com/ItsmeAjayKV/status/2124801100918448547) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**用已经熟悉的前端模型作为对照基线。**

作者以日常使用的 DeepSeek 为参照，并排发布前端同题成品。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.webp" width="520" alt="视频 1 · GLM 与 DeepSeek 前端同题对照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-59"></a>
### 案例 59: [单 HTML 文件的骑车孔雀 SVG](https://x.com/SahilPanhotra/status/2124798575809077306) (作者 [@SahilPanhotra](https://x.com/SahilPanhotra))

**对比羽毛细节、自行车几何和整体构图。**

作者用单文件 SVG 挑战展示 GLM-5.4 的成品与多个对照版本，包括 Opus 5.5 的同题输出。

相关来源帖子 · [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124781320182374732), [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124773787006840914), [@xingzengji](https://x.com/xingzengji/status/2124793567260639395)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.webp" width="520" alt="视频 1 · 单 HTML 文件的骑车孔雀 SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.webp" width="520" alt="视频 2 · 单 HTML 文件的骑车孔雀 SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4">播放视频</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.webp" width="520" alt="视频 3 · 单 HTML 文件的骑车孔雀 SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-60"></a>
### 案例 60: [Frogger 的跨代玩法对比](https://x.com/ivanfioravanti/status/2124785920683520487) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**用同一个游戏提示词比较精灵素材和角色动画。**

作者用同一提示词测试 GLM-5.4 和 GLM-5.2，并指出新版的精灵素材与动画设计变化。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.webp" width="520" alt="视频 1 · Frogger 的跨代玩法对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-61"></a>
### 案例 61: [Gaussian Splat 雪村场景](https://x.com/loktar00/status/2124775277482086796) (作者 [@loktar00](https://x.com/loktar00))

**比较模型如何表现同一个积雪村庄。**

作者先对照 GLM-5.4 和 DeepSeek Flash，随后追加 GPT-6.2 Astra 的同题对比。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.webp" width="520" alt="视频 1 · Gaussian Splat 雪村场景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.webp" width="520" alt="视频 2 · Gaussian Splat 雪村场景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-62"></a>
### 案例 62: [在 ZCode 生成雨夜便利店](https://x.com/leo114119/status/2124764112353992929) (作者 [@leo114119](https://x.com/leo114119))

**比较不同推理档位下湿地反光及光照处理。**

作者发布了 GLM-5.4 的 High 和 Max 推理档结果，并对照 GLM-5.3 和 Gemini 4 Hydrogen。

相关来源帖子 · [@leo114119](https://x.com/leo114119/status/2124758230543093796), [@leo114119](https://x.com/leo114119/status/2124755743056535781)

<table>
<tr><td valign="top"><strong>GLM-5.4 vs. GLM-5.3</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.webp" width="520" alt="视频 1 · 在 ZCode 生成雨夜便利店"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4">播放视频</a></td><td valign="top"><strong>GLM-5.4 vs. Gemini 4 Hydrogen</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.webp" width="520" alt="视频 2 · 在 ZCode 生成雨夜便利店"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4">播放视频</a></td></tr>
<tr><td valign="top"><strong>GLM-5.4 Max</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.webp" width="520" alt="视频 3 · 在 ZCode 生成雨夜便利店"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-63"></a>
### 案例 63: [同题一次生成悬浮岛和水体](https://x.com/ItsmeAjayKV/status/2124763173526094324) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**比较一次生成时，场景结构是否完整，水体能否自然衔接。**

作者分享了 GLM-5.4 和 Qwen4-max 的结果，并讨论了场景结构及与水体的连接。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.webp" width="520" alt="视频 1 · 同题一次生成悬浮岛和水体"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-64"></a>
### 案例 64: [四模型 3D 场景质量对比](https://x.com/SPAC89/status/2124760560445030409) (作者 [@SPAC89](https://x.com/SPAC89))

**结合各模型的推理设置一起看画面。**

作者分享 GLM-5.4、Gemini、Opus 和 Fable 的 3D 对照，并讨论最高推理档的耗时。

相关来源帖子 · [@SPAC89](https://x.com/SPAC89/status/2124828293505409471)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.webp" width="520" alt="视频 1 · 四模型 3D 场景质量对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.webp" width="520" alt="视频 2 · 四模型 3D 场景质量对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-65"></a>
### 案例 65: [琉璃机械孔雀开屏动画](https://x.com/leo114119/status/2124746198141849605) (作者 [@leo114119](https://x.com/leo114119))

**在同一个 SVG 任务里对比材质表现和等待时间。**

原作者分享 GLM-5.4 和 Gemini 4 Hydrogen 的结果，并说 GLM 的运行花了一个多小时。

相关来源帖子 · [@AnikaCodes](https://x.com/AnikaCodes/status/2124758818349527508), [@leo114119](https://x.com/leo114119/status/2124745667696619877)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.webp" width="520" alt="视频 1 · 琉璃机械孔雀开屏动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.webp" width="520" alt="视频 2 · 琉璃机械孔雀开屏动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-66"></a>
### 案例 66: [太空步动画的跨版本对照](https://x.com/LatentOperatorX/status/2124757545701269827) (作者 [@LatentOperatorX](https://x.com/LatentOperatorX))

**固定同题设置，比较两次生成的耗时和费用。**

作者对 GLM-5.3 和 GLM-5.4 使用相同提示词与设置，并发布了两份成品。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.webp" width="520" alt="视频 1 · 太空步动画的跨版本对照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-67"></a>
### 案例 67: [ZCode 骑车鹈鹕与 Gemini 同题](https://x.com/leo114119/status/2124730925233885656) (作者 [@leo114119](https://x.com/leo114119))

**分别比较环境构图、角色和自行车细节。**

作者分享了最初测试、海边骑行 SVG 以及与 Gemini 4 Hydrogen 的并排对照。

相关来源帖子 · [@leo114119](https://x.com/leo114119/status/2124730278992367846), [@leo114119](https://x.com/leo114119/status/2124723789133213993), [@wanxubo](https://x.com/wanxubo/status/2124731136744260033)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.webp" width="520" alt="视频 1 · ZCode 骑车鹈鹕与 Gemini 同题"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.webp" width="520" alt="视频 2 · ZCode 骑车鹈鹕与 Gemini 同题"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4">播放视频</a></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-03-b549bca4479e.webp" width="520" alt="源图片 3 · ZCode 骑车鹈鹕与 Gemini 同题"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-68"></a>
### 案例 68: [GLM-5.3 与 5.4 的骑车鹈鹕动画](https://x.com/aiislove666/status/2124729233750815033) (作者 [@aiislove666](https://x.com/aiislove666))

**观察两个版本如何处理同一个视觉任务。**

作者并排发布两个版本的骑车鹈鹕结果。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.webp" width="520" alt="视频 1 · GLM-5.3 与 5.4 的骑车鹈鹕动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-69"></a>
### 案例 69: [教堂、双螺旋图书馆与涡轮机](https://x.com/dragono64v/status/2124488983451410486) (作者 [@dragono64v](https://x.com/dragono64v))

**对比建筑和机械模型在几何结构上的表现。**

两条帖文共享一个预览版与 GPT-6 Astra 的演示，对比三道任务的结构与光照差异。

相关来源帖子 · [@NFT_Chen](https://x.com/NFT_Chen/status/2124479514080399700)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.webp" width="520" alt="视频 1 · 教堂、双螺旋图书馆与涡轮机"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-70"></a>
### 案例 70: [柠檬树下弹钢琴的 SVG 动画](https://x.com/xiax0603/status/2124413596696535508) (作者 [@xiax0603](https://x.com/xiax0603))

**用同一题目比较平面插画和立体场景。**

帖文展示 GLM-5.4 预览版与 Gemini 4 Neon 如何用不同的光照和空间纵深表现同一钢琴场景。

相关来源帖子 · [@leo114119](https://x.com/leo114119/status/2124402515877982464), [@leo114119](https://x.com/leo114119/status/2124391456987288009)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.webp" width="520" alt="视频 1 · 柠檬树下弹钢琴的 SVG 动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.webp" width="520" alt="视频 2 · 柠檬树下弹钢琴的 SVG 动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4">播放视频</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.webp" width="520" alt="视频 3 · 柠檬树下弹钢琴的 SVG 动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-71"></a>
### 案例 71: [澳洲袋鼠骑车 SVG](https://x.com/leo114119/status/2124409905046261784) (作者 [@leo114119](https://x.com/leo114119))

**比较两代 GLM 模型如何完成骑车动画。**

作者将 GLM-5.4 预览版结果与 GLM-5.3 对比。另一篇帖子注明了原作者。

相关来源帖子 · [@ItsmeAjayKV](https://x.com/ItsmeAjayKV/status/2124447380158509143)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.webp" width="520" alt="视频 1 · 澳洲袋鼠骑车 SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-72"></a>
### 案例 72: [月球风力发电机动画](https://x.com/leo114119/status/2124407526037078461) (作者 [@leo114119](https://x.com/leo114119))

**检验生成的设计是否考虑了任务的物理前提。**

与 Gemini 4 Neon 的预览版对照提到了月球无风这个约束条件。

相关来源帖子 · [@leo114119](https://x.com/leo114119/status/2124391946756231313)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.webp" width="520" alt="视频 1 · 月球风力发电机动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.webp" width="520" alt="视频 2 · 月球风力发电机动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-73"></a>
### 案例 73: [室内赛道同题对比](https://x.com/loktar00/status/2125386096213446760) (作者 [@loktar00](https://x.com/loktar00))

**比较赛道布局、灯光和场景构图。**

作者在同一帖中展示 GLM-5.4 与 DeepSeek 的赛道画面。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.webp" width="520" alt="视频 1 · 室内赛道同题对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-74"></a>
### 案例 74: [夜景里的发光蘑菇](https://x.com/filicroval/status/2125346218565914723) (作者 [@filicroval](https://x.com/filicroval))

**用相同提示词对照两种模型的弱光场景。**

作者表示，在这次测试里，GLM-5.4 和 Opus 5.5 的成品观感接近。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.webp" width="520" alt="视频 1 · 夜景里的发光蘑菇"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-75"></a>
### 案例 75: [含失败基线的三模型场景对照](https://x.com/loktar00/status/2124968349020930400) (作者 [@loktar00](https://x.com/loktar00))

**比较能生成成品的模型时，同时记录未成功的测试。**

初始 Inkling Mini 未能交付可用结果后，作者展示了 GLM-5.4、DeepSeek Flash 和 GPT-6.2 Astra 的画面。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.webp" width="520" alt="视频 1 · 含失败基线的三模型场景对照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-76"></a>
### 案例 76: [水上飞机渲染对照](https://x.com/Mr_Salio/status/2124792127422959781) (作者 [@Mr_Salio](https://x.com/Mr_Salio))

**比较水体、机身造型和镜头取景。**

原帖在同一个视频中展示 GLM-5.4 与 Gemini 4 Neon 两个版本。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.webp" width="520" alt="视频 1 · 水上飞机渲染对照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-78"></a>
### 案例 78: [Terminal-Bench 4.0 模型对比](https://x.com/gosrum/status/2125929544439713793) (作者 [@gosrum](https://x.com/gosrum))

**对照不同代模型在终端任务中的得分。**

评测者发布两张 Terminal-Bench 4.0 图表，并报告这次 GLM-5.4 的分数高于 GLM-5.3。各模型的测试配置有所不同。费用图采用上一代 GLM 的价格作估算。

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-01-85bbd5ef21a3.jpg" width="520" alt="源图片 1 · Terminal-Bench 4.0 模型对比"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-02-45920d7a004c.jpg" width="520" alt="源图片 2 · Terminal-Bench 4.0 模型对比"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-26

---

<a id="case-79"></a>
### 案例 79: [KernelBench-CUDA 三项优化测试](https://x.com/elliotarledge/status/2126014403237830883) (作者 [@elliotarledge](https://x.com/elliotarledge))

**同时检查结果正确性和优化随时间的变化。**

作者报告，GLM-5.4 在 RTX PRO 6000 上通过全部三项 CUDA 任务，GLM-5.3 则通过一项。图表记录解码、融合 MoE 和稀疏注意力的进展，并与其他模型的结果对照。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-79-01-f8758415bb2f.jpg" width="520" alt="源图片 1 · KernelBench-CUDA 三项优化测试">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-80"></a>
### 案例 80: [KernelBench-Mega 优化轨迹](https://x.com/elliotarledge/status/2126014667281793521) (作者 [@elliotarledge](https://x.com/elliotarledge))

**记录首次得分耗时和最终加速比。**

作者称 GLM-5.4 在首次得分前花了超过五小时做原型，整轮约 14 小时后达到 24.5 倍加速。图表同时列出其他三个模型的对照结果。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-80-01-33e87e439438.jpg" width="520" alt="源图片 1 · KernelBench-Mega 优化轨迹">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-81"></a>
### 案例 81: [雪景温室微缩场景对比](https://x.com/ItsmeAjayKV/status/2126653175168176234) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**在同一个 3D 任务中比较场景细节和输出 token 数。**

作者让 GLM-5.4 和 DeepSeek V4.1 Flash 1017 在没有视觉输入的情况下建造园艺小屋和玻璃温室。作者更喜欢这次 DeepSeek 的积雪和温室效果，并报告 GLM-5.4 输出 81,945 个 token，DeepSeek 输出 184,139 个。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.jpg" width="520" alt="视频 1 · 雪景温室微缩场景对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-28

---

<a id="case-83"></a>
### 案例 83: [两款模型的像素风微缩场景对比](https://x.com/ItsmeAjayKV/status/2126896181951291868) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**在同一个 3D 任务中比较场景布局和操作体验。**

作者对比了 GLM-5.4 和 DeepSeek V4.1 Flash 1017 制作 3D 像素风微缩场景的结果。测试未使用视觉输入、智能体运行框架或工具调用，允许重试以修复运行时错误。作者报告两者的 token 用量相近，更喜欢 GLM-5.4 的空间布局、场景细节和操作设计。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.jpg" width="520" alt="视频 1 · 两款模型的像素风微缩场景对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-29

---

<a id="case-84"></a>
### 案例 84: [四款模型的工厂仿真评测](https://x.com/AlicanKiraz0/status/2127096004721696994) (作者 [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**用离线 HTML 仿真评估任务调度和机器人协作。**

作者要求四款模型在一个离线 HTML 文件中实现 60 秒工厂仿真，包含 6 台机器、2 台自主搬运机器人和 24 个作业。按作者的评分，GLM-5.4 得 86/100，Gemini 4 Neon 得 92 分，GPT-6.2 Sol 得 90 分，DeepSeek V4.1 Flash 1017 得 85 分。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.jpg" width="520" alt="视频 1 · 四款模型的工厂仿真评测"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4">播放视频</a>

Type: Benchmark | Date: 2026-11-29

---

<a id="case-85"></a>
### 案例 85: [像素风山坡神社对比](https://x.com/ItsmeAjayKV/status/2127265388920799315) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**在同一个 3D 任务中比较像素风细节和夜景照明。**

作者用同一个任务对比 GLM-5.4 和 DeepSeek V4.1 Flash 1017，让两者结合像素艺术和 3D 微缩场景。作者更喜欢 GLM-5.4 的整体场景和 DeepSeek 的夜景照明，并报告 GLM-5.4 用了 101,916 个 token，DeepSeek 用了 206,686 个。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.jpg" width="520" alt="视频 1 · 像素风山坡神社对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-30

---

<a id="case-86"></a>
### 案例 86: [昇腾 910C 训练优化评测](https://x.com/purshow04/status/2127461327383958006) (作者 [@purshow04](https://x.com/purshow04))

**衡量智能体优化训练时的加速效果和模型 FLOPs 利用率。**

ResearchBoost 团队测试了智能体在 8 个昇腾 910C 加速器上优化 LLaVA-1.5-7B 的 BF16 训练。10 小时对比中，GLM-5.4 的模型 FLOPs 利用率（MFU）为 51.9%，Gemini 4 Neon 为 56.5%。团队另行使用 ascend-opt 测试，报告 GLM-5.4 达到 59.25% MFU，较基准加速 6.84 倍。

相关来源帖子 · [@XuHuang1031](https://x.com/XuHuang1031/status/2127410116060402098)

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-01-e1f86fd40d9a.jpg" width="520" alt="源图片 1 · 昇腾 910C 训练优化评测"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-02-36aa506b0542.jpg" width="520" alt="源图片 2 · 昇腾 910C 训练优化评测"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-03-6717ba38d4f9.jpg" width="520" alt="源图片 3 · 昇腾 910C 训练优化评测"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-04-b0fc64d06a32.jpg" width="520" alt="源图片 4 · 昇腾 910C 训练优化评测"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-05-acc0cd7415e2.jpg" width="520" alt="源图片 5 · 昇腾 910C 训练优化评测"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-06-3ab6561f52d0.jpg" width="520" alt="源图片 6 · 昇腾 910C 训练优化评测"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-30

---

<a id="case-88"></a>
### 案例 88: [Qoder 山路漂移对照](https://x.com/sashikantsingh_/status/2127606233133883691) (作者 [@sashikantsingh_](https://x.com/sashikantsingh_))

**记录生成耗时，同时检查车辆细节与地形。**

作者在 Qoder 中用同一提示测试。Step 5 用时 19 分钟，GLM-5.4 用时 28 分钟。作者更喜欢 Step 5 的车辆细节，也留意到 GLM-5.4 的轮胎烟雾和山坡纹理。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.jpg" width="520" alt="视频 1 · Qoder 山路漂移对照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.mp4">播放视频</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-89"></a>
### 案例 89: [弹珠与多米诺骨牌连锁反应](https://x.com/mikenevermiss/status/2127653511156342824) (作者 [@mikenevermiss](https://x.com/mikenevermiss))

**评估物体运动时，检查重力和碰撞表现。**

作者为 Step 5 和 GLM-5.4 布置了同一个任务。GLM-5.4 的弹珠浮离了坡道，多米诺骨牌出现滑动和穿模。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.jpg" width="520" alt="视频 1 · 弹珠与多米诺骨牌连锁反应"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.mp4">播放视频</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-90"></a>
### 案例 90: [开放世界悬挂式滑翔游戏](https://x.com/Mr_Buzzoni/status/2127722538943840301) (作者 [@Mr_Buzzoni](https://x.com/Mr_Buzzoni))

**分别测试两个版本的飞行操控与地标探索。**

作者让两款模型完成同一个单文件 Three.js 游戏。作者记录 GLM-5.4 用时 15 分钟，Step 5 用时 19 分钟，后者首次运行即成功。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.jpg" width="520" alt="视频 1 · 开放世界悬挂式滑翔游戏"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.mp4">播放视频</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-91"></a>
### 案例 91: [海岛潟湖微缩场景对比](https://x.com/ItsmeAjayKV/status/2127943011049095610) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**检查生成的地貌是否符合要求，并记录输出 token 数。**

两次测试均为一次生成，未使用视觉输入、工具调用或智能体框架。GLM-5.4 把岛放在岸边，输出了 84,038 个 token。Step 5 输出了 35,074 个。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.jpg" width="520" alt="视频 1 · 海岛潟湖微缩场景对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.mp4">播放视频</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-92"></a>
### 案例 92: [两代 GLM 的滑雪游戏对比](https://x.com/Intelligence_ai/status/2128012416877199705) (作者 [@Intelligence_ai](https://x.com/Intelligence_ai))

**检查角色是否绘制完整，以及路牌方向是否正确。**

DesignArena 用同一个任务测试 GLM-5.4 和 GLM-5.3。GLM-5.4 绘制了完整的滑雪者，但把路牌方向做反了。本次用时和成本分别是 5.3 的 1.2 倍和 1.3 倍。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.jpg" width="520" alt="视频 1 · 两代 GLM 的滑雪游戏对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.mp4">播放视频</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-93"></a>
### 案例 93: [一次生成 3D 猎豹对比](https://x.com/AIMind_Ai/status/2128012653297651752) (作者 [@AIMind_Ai](https://x.com/AIMind_Ai))

**检查角色运动时各部位是否连在一起。**

作者给两款模型相同的任务。Step 5 约两分钟生成了奔跑的猎豹。GLM-5.4 用时 14 分钟，猎豹的头部脱离身体，腿部悬垂。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.jpg" width="520" alt="视频 1 · 一次生成 3D 猎豹对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.mp4">播放视频</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-95"></a>
### 案例 95: [Three.js 河中鳄鱼场景](https://x.com/LatentOperatorX/status/2128088963038789942) (作者 [@LatentOperatorX](https://x.com/LatentOperatorX))

**比较模型版本时，记录智能体运行框架。**

作者用高推理档执行同一个任务。Pi 中的 GLM-5.4 用时 28 分 17 秒，花费 1.64 美元。OpenCode 中的 GLM-5.3 用时 57 分 02 秒，花费 3.75 美元。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.jpg" width="520" alt="视频 1 · Three.js 河中鳄鱼场景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.mp4">播放视频</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-96"></a>
### 案例 96: [Code Arena WebDev 得分对照](https://x.com/arena/status/2128166903113978057) (作者 [@arena](https://x.com/arena))

**在同一次榜单更新中比较两代模型。**

Arena 公布 GLM-5.4（Max）的 WebDev 得分为 1,692，GLM-5.3（Max）为 1,623。榜单显示两者的任务成本中位数均为 1.41 美元。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-96-01-8a1c8bb69441.png" width="520" alt="源图片 1 · Code Arena WebDev 得分对照">

Type: Benchmark | Date: 2026-12-02

---

<a id="related-repositories"></a>
## 相关仓库

- [探索官方 ZCode 存储库](https://github.com/zai-org/ZCode) · Z.ai 的开源编码工作区，包含桌面、浏览器和终端界面。

<a id="acknowledge"></a>
## 🙏 致谢

感谢发布此处收集的实验的创作者和社区。

[@ItsmeAjayKV](https://x.com/ItsmeAjayKV), [@NFT_Chen](https://x.com/NFT_Chen), [@ivanfioravanti](https://x.com/ivanfioravanti), [@heRiverYY](https://x.com/heRiverYY), [@leo114119](https://x.com/leo114119), [@cfenghub](https://x.com/cfenghub), [@superalesha](https://x.com/superalesha), [@kepochnik](https://x.com/kepochnik), [@dragono64v](https://x.com/dragono64v), [@Mr_Salio](https://x.com/Mr_Salio), [@qwjcool](https://x.com/qwjcool), [@niklaslenz_ai](https://x.com/niklaslenz_ai), [@nemumusitocha](https://x.com/nemumusitocha), [@Kmno4Z62942](https://x.com/Kmno4Z62942), [@RezAIT00](https://x.com/RezAIT00), [@mikeluan123](https://x.com/mikeluan123), [@loktar00](https://x.com/loktar00), [@kiteciyuan48037](https://x.com/kiteciyuan48037), [@j4kcdq](https://x.com/j4kcdq), [@xiangning0](https://x.com/xiangning0), [@louszbd](https://x.com/louszbd), [@bijanbowen](https://x.com/bijanbowen), [@izag82161](https://x.com/izag82161), [@askalphaxiv](https://x.com/askalphaxiv), [@gmi_cloud](https://x.com/gmi_cloud), [@AlicanKiraz0](https://x.com/AlicanKiraz0), [@filicroval](https://x.com/filicroval), [@sfxnz](https://x.com/sfxnz), [@notjazii](https://x.com/notjazii), [@simonw](https://x.com/simonw), [@JustinGorya](https://x.com/JustinGorya), [@plotarmordev](https://x.com/plotarmordev), [@mhgd3250905](https://x.com/mhgd3250905), [@bebuu_ai](https://x.com/bebuu_ai), [@SahilPanhotra](https://x.com/SahilPanhotra), [@SPAC89](https://x.com/SPAC89), [@LatentOperatorX](https://x.com/LatentOperatorX), [@aiislove666](https://x.com/aiislove666), [@xiax0603](https://x.com/xiax0603), [@gosrum](https://x.com/gosrum), [@elliotarledge](https://x.com/elliotarledge), [@purshow04](https://x.com/purshow04), [@sashikantsingh_](https://x.com/sashikantsingh_), [@mikenevermiss](https://x.com/mikenevermiss), [@Mr_Buzzoni](https://x.com/Mr_Buzzoni), [@Intelligence_ai](https://x.com/Intelligence_ai), [@AIMind_Ai](https://x.com/AIMind_Ai), [@arena](https://x.com/arena)

如果案例需要信用更正或删除，请使用其源链接打开问题。
