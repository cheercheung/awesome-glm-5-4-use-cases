<div align="center">

<a href="https://www.zhipuai.cn/zh/news/164?utm_source=github&utm_medium=banner&utm_campaign=awesome-glm-5-4-use-cases&utm_content=readme_banner"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/banner/glm-5-4-use-cases-banner.png" alt="GLM-5.4 用例库" width="760"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE)
[![在 ZCode 试用 GLM-5.4](https://img.shields.io/badge/%E5%9C%A8_ZCode_%E8%AF%95%E7%94%A8_GLM--5.4-2563EB)](https://zcode.z.ai/en?utm_source=github&utm_medium=badge&utm_campaign=awesome-glm-5-4-use-cases&utm_content=model_try)

[![English](https://img.shields.io/badge/English-111111)](README.md)
[![Español](https://img.shields.io/badge/Espa%C3%B1ol-ffb703)](README_es.md)
[![Português](https://img.shields.io/badge/Portugu%C3%AAs-2a9d8f)](README_pt.md)
[![日本語](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-52b788)](README_ja.md)
[![한국어](https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-4ea8de)](README_ko.md)
[![Deutsch](https://img.shields.io/badge/Deutsch-f4a261)](README_de.md)
[![Français](https://img.shields.io/badge/Fran%C3%A7ais-e76f51)](README_fr.md)
[![Türkçe](https://img.shields.io/badge/T%C3%BCrk%C3%A7e-d62828)](README_tr.md)
[![繁體中文](https://img.shields.io/badge/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-8338ec)](README_zh-TW.md)
[![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-ef476f)](README_zh-CN.md)
[![Русский](https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-577590)](README_ru.md)

</div>

## 🍌 简介

面向开发者的 GLM-5.4 案例集，涵盖创意编程、交互演示和模型评测。

可按任务浏览案例，查看原帖了解实现背景，或参考同题对比来设计自己的实验。

## 📊 概述

- **76 精选 GLM-5.4 案例** · 包括 41 个模型比较以及 3D 场景、动画、游戏原型、骑行挑战和研究的覆盖范围。
- 每个条目都包含来源帖子、发布帐户、日期、一个实用要点和视觉证据。

> [!NOTE]
> 结果和运行时间来自作者自己的测试。当作者使用不同的工具或预览版本时，该条目会标识该上下文。

<a id="quick-start"></a>
## ⚡ 快速开始

[在 ZCode 试用 GLM-5.4](https://zcode.z.ai/en?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-glm-5-4-use-cases&utm_content=browser_try). 使用 ZCode 中的 GLM Coding Plan 登录，选择 GLM-5.4，然后开始执行此集合中的任务。要比较运行，请记录提示、工具、推理设置和经过的时间。

## 📑 目录

| 案例 | 类别 | 展示内容 | 类型 |
| --- | --- | --- | --- |
| [带昼夜控制的松木小屋](#case-1) | 3D、动画与视频 | 生成一个具有交互式照明和天气的小场景。 | Demo |
| [澳大利亚内陆立体模型](#case-2) | 3D、动画与视频 | 用移动的动物和日落灯光来遮挡风景。 | Demo |
| [Blender 月球任务动画](#case-3) | 3D、动画与视频 | 了解代码驱动的动画如何上演月球任务。 | Demo |
| [从龙的角度看飞塔](#case-4) | 3D、动画与视频 | 围绕定向相机视点生成场景。 | Demo |
| [机械表型号](#case-5) | 3D、动画与视频 | 在测试第二个模型之前检查生成的机械对象。 | Demo |
| [蓝花楹屋全天](#case-6) | 3D、动画与视频 | 检查场景在变化的光线下是否保持连贯。 | Demo |
| [未完成的 3D 火箭发射](#case-7) | 3D、动画与视频 | 为复杂的 3D 生成任务设置时间限制。 | Limit |
| [浮动体素塔](#case-8) | 3D、动画与视频 | 检查多对象体素场景中的多样性。 | Demo |
| [节拍同步的粒子动画](#case-9) | 3D、动画与视频 | 检查生成的动画是否满足其性能目标。 | Limit |
| [带有线框切换的灯塔](#case-10) | 3D、动画与视频 | 在生成的 Three.js 场景中公开照明和线框控件。 | Demo |
| [WebGL2光子示踪剂](#case-11) | 3D、动画与视频 | 要求无需外部库的图形实现。 | Demo |
| [从太空飞往地球的飞行](#case-12) | 3D、动画与视频 | 制作连续摄像机向行星移动的原型。 | Demo |
| [雨天便利店演示](#case-13) | 3D、动画与视频 | 检查简短的城市场景中的雨水、照明和颜色。 | Demo |
| [日本旅游立体书](#case-14) | 3D、动画与视频 | 将翻页动作构建成纸质立体模型。 | Demo |
| [互动3D观鸟](#case-15) | 3D、动画与视频 | 使用数学几何和着色器来拍摄野生动物的特写。 | Demo |
| [沿海公路上的 ASCII 动画](#case-16) | 3D、动画与视频 | 在进行长期投资之前，请检查拼写错误的字面处理。 | Limit |
| [Terra Cubus体素星球](#case-17) | 3D、动画与视频 | 将六种不同的环境融入一个交互式场景。 | Demo |
| [城堡参考图像重试](#case-18) | 3D、动画与视频 | 在判断结果之前验证是否读取了参考图像。 | Limit |
| [收割者的体素夜间骑行](#case-19) | 3D、动画与视频 | 生成带有声音和运动的风格化体素场景。 | Demo |
| [单文件漓江和 FPS 原型](#case-20) | 3D、动画与视频 | 将交互式原型打包为可共享的 HTML 文件。 | Demo |
| [东京街道重建](#case-21) | 3D、动画与视频 | 检查城市场景的布局、照明和深度。 | Demo |
| [巴黎街道重建](#case-22) | 3D、动画与视频 | 检查生成的城市场景是否读作其预期位置。 | Demo |
| [你好你好音乐动画](#case-23) | 3D、动画与视频 | 将视觉效果和音乐编排为视频工作流程的独立部分。 | Demo |
| [雪景生成失败](#case-24) | 3D、动画与视频 | 检查额外的匝数是否从初始错误中恢复。 | Limit |
| [快速鹈鹕骑行测试](#case-25) | 自行车测试 | 使用一个小的视觉任务来检查第一个结果。 | Demo |
| [鹈鹕动画中的向后踩踏](#case-26) | 自行车测试 | 检查动画中循环运动的方向。 | Limit |
| [四次迭代后骑行鹈鹕](#case-27) | 自行车测试 | 跟踪重复生成如何影响交付时间。 | Demo |
| [鹈鹕骑行从中国东北到南极洲](#case-28) | 自行车测试 | 将路由进度链接到多个接口指示器。 | Demo |
| [Brickworld游戏样机](#case-29) | 游戏原型 | 构建一个具有定义端点的小游戏。 | Demo |
| [保龄球恐怖游戏](#case-30) | 游戏原型 | 使用 Blender 和 Godot 制作游戏原型。 | Demo |
| [派遣骑手游戏](#case-31) | 游戏原型 | 探索游戏过程中相机的变化。 | Demo |
| [代码生成的舞狮游戏](#case-32) | 游戏原型 | 使用代码生成的艺术和声音构建 3D 游戏。 | Demo |
| [黎明时分的越野跑比赛](#case-33) | 游戏原型 | 制作越野跑游戏的外观和动作原型。 | Demo |
| [未完成的体素沙盒原型](#case-34) | 游戏原型 | 当构建提前停止时查看中间片段。 | Limit |
| [两分钟的论文解释](#case-35) | 办公与研究 | 将研究论文变成读者可以观看的简短解释。 | Integration |
| [圣诞公园溜冰场](#case-36) | 模型对比 | 比较拥挤的等距场景的一次性生成。 | Evaluation |
| [3D 建模质量和运行时间](#case-37) | 模型对比 | 一起比较视觉质量和经过的时间。 | Evaluation |
| [货船倾覆模拟](#case-38) | 模型对比 | 评估种子之间的波浪、洪水和碰撞行为。 | Benchmark |
| [竹林和熊猫立体模型](#case-39) | 模型对比 | 在共享提示上比较雾、坡度和物体的可见性。 | Evaluation |
| [日本村庄的樱花](#case-40) | 模型对比 | 比较同一等距构图的两种解释。 | Evaluation |
| [Pelican 针对 Opus 5.5 的测试](#case-41) | 模型对比 | 跟踪匹配提示视觉运行的成本。 | Evaluation |
| [概念车建模挑战](#case-42) | 模型对比 | 在同一简报下比较氛围和世界建设。 | Evaluation |
| [HungerG 和 GLM 一次提示](#case-43) | 模型对比 | 比较每个模型的最高可用工作量的经过时间和令牌。 | Evaluation |
| [Winterlicht 圣诞立体模型](#case-44) | 模型对比 | 比较视觉效果时考虑后续修复和延迟。 | Evaluation |
| [火箭动力特斯拉 SVG](#case-45) | 模型对比 | 比较景深、排气和视觉构图。 | Evaluation |
| [一次提示即可渲染水](#case-46) | 模型对比 | 一次性评估水面。 | Evaluation |
| [Pelican 跨越四个 GLM 版本](#case-47) | 模型对比 | 使用相同的绘图挑战来发现版本之间的变化。 | Evaluation |
| [ZCode绘图取样器](#case-48) | 模型对比 | 比较多个绘制的对象，同时跟踪运行时间和标记。 | Evaluation |
| [体素猫打翻玻璃杯](#case-49) | 模型对比 | 使用跨模型代中的相同场景评估运动。 | Evaluation |
| [两种模型的游戏可玩性](#case-50) | 模型对比 | 播放每个构建并检查对象逻辑以及交付时间。 | Evaluation |
| [地下城游戏原型](#case-51) | 模型对比 | 比较同一地下城概念的两个模型。 | Evaluation |
| [向日葵上的蜜蜂](#case-52) | 模型对比 | 比较小型自然场景中的两个模型输出。 | Evaluation |
| [Tiger Reef体素场景](#case-53) | 模型对比 | 平衡体素细节与几何精度。 | Evaluation |
| [水族馆破裂模拟](#case-54) | 模型对比 | 在比较动态之前验证模拟是否构建了负载。 | Limit |
| [微型吊舱赛车原型](#case-55) | 模型对比 | 比较两个模型如何上演小型赛车游戏。 | Evaluation |
| [樱花篮球场](#case-56) | 模型对比 | 比较带插图的夜景并记录其构建时间。 | Evaluation |
| [三个模型为骑自行车的鹈鹕制作动画](#case-57) | 模型对比 | 比较一份简报中三个模型的动画输出。 | Evaluation |
| [GLM 和 DeepSeek 前端比较](#case-58) | 模型对比 | 将新模型与已建立的前端基线进行比较。 | Evaluation |
| [在单个 HTML 文件中循环孔雀](#case-59) | 模型对比 | 比较羽毛细节、自行车几何形状和构成。 | Evaluation |
| [跨越 GLM 各代的青蛙者](#case-60) | 模型对比 | 在未更改的游戏提示上比较精灵和动画选择。 | Evaluation |
| [高斯斯普拉特雪村](#case-61) | 模型对比 | 对比同一个冰雪覆盖的村庄的视觉处理。 | Evaluation |
| [ZCode雨天便利店](#case-62) | 模型对比 | 比较不同设置下的湿表面反射和照明。 | Evaluation |
| [浮岛、水一通](#case-63) | 模型对比 | 一次性比较结构完整性和水一体化。 | Evaluation |
| [四种模型的 3D 场景质量](#case-64) | 模型对比 | 评估视觉输出以及模型工作设置。 | Evaluation |
| [玻璃机械孔雀动画](#case-65) | 模型对比 | 比较同一 SVG 任务的材质渲染和运行时。 | Evaluation |
| [跨越两个 GLM 版本的月球漫步动画](#case-66) | 模型对比 | 将经过的时间和运行成本与固定任务设置进行比较。 | Evaluation |
| [ZCode 骑行鹈鹕对阵双子座](#case-67) | 模型对比 | 将环境构成与人物和自行车细节进行比较。 | Evaluation |
| [GLM-5.3 和 5.4 上的鹈鹕动画](#case-68) | 模型对比 | 了解两个版本如何进行相同的视觉测试。 | Evaluation |
| [大教堂、双螺旋图书馆和涡轮机](#case-69) | 模型对比 | 比较建筑和机械学科的几何形状。 | Evaluation |
| [柠檬树下的SVG钢琴动画](#case-70) | 模型对比 | 在一份简报中比较平面插图和立体舞台。 | Evaluation |
| [澳大利亚 袋鼠 骑自行车 SVG](#case-71) | 模型对比 | 比较两代车型在相关自行车挑战中的表现。 | Evaluation |
| [月球风力涡轮机动画](#case-72) | 模型对比 | 检查生成的设计是否满足其物理前提。 | Evaluation |
| [室内赛道对比](#case-73) | 模型对比 | 比较轨道布局、环境照明和场景构成。 | Evaluation |
| [晚上发光的蘑菇](#case-74) | 模型对比 | 比较低光场景的两种匹配提示方法。 | Evaluation |
| [基线失败的三模型场景](#case-75) | 模型对比 | 选择比较证据时，保持不成功的运行可见。 | Evaluation |
| [水上飞机渲染对比](#case-76) | 模型对比 | 比较生成场景中的水、飞机形状和取景。 | Evaluation |

| 章节 | 用途 |
| --- | --- |
| [相关仓库](#related-repositories) | 查找官方 ZCode 源代码存储库 |
| [快速开始](#quick-start) | 打开使用GLM-5.4的官方工具 |
| [致谢](#acknowledge) | 查找制作人员并请求更正 |

## 🎨 3D、动画与视频

<a id="case-1"></a>
### 案例 1: [带昼夜控制的松木小屋](https://x.com/ItsmeAjayKV/status/2125615300825796878) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**生成一个具有交互式照明和天气的小场景。**

作者展示了一片带有小屋的等距松树林，并指出小屋看起来尺寸较小。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.webp" width="520" alt="视频 1 · 带昼夜控制的松木小屋"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4">播放视频</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-2"></a>
### 案例 2: [澳大利亚内陆立体模型](https://x.com/ItsmeAjayKV/status/2125488015292383643) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**用移动的动物和日落灯光来遮挡风景。**

公布的场景包括跳跃的袋鼠、鸸鹋和干涸的河床。创建者共享本次运行的代币使用情况。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.webp" width="520" alt="视频 1 · 澳大利亚内陆立体模型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4">播放视频</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-3"></a>
### 案例 3: [Blender 月球任务动画](https://x.com/NFT_Chen/status/2125277324954505223) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**了解代码驱动的动画如何上演月球任务。**

转发将发射、对接、月球漫步和漫游车场景归因于 GLM-5.4 和 Blender。发布帐户是共享视频的来源。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.webp" width="520" alt="视频 1 · Blender 月球任务动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4">播放视频</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-4"></a>
### 案例 4: [从龙的角度看飞塔](https://x.com/ItsmeAjayKV/status/2125185061159137375) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**围绕定向相机视点生成场景。**

作者分享了一个 ZCode 场景，并表示他们在这一代中没有使用任何外部工具。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.webp" width="520" alt="视频 1 · 从龙的角度看飞塔"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4">播放视频</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-5"></a>
### 案例 5: [机械表型号](https://x.com/ivanfioravanti/status/2125159992542335190) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**在测试第二个模型之前检查生成的机械对象。**

创建者展示了两个媒体附件中的 GLM-5.4 手表，并表示当时正在进行比较运行。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.webp" width="520" alt="视频 1 · 机械表型号"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4">播放视频</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-02-fcfdadcbcfd3.webp" width="520" alt="源图片 2 · 机械表型号"></td></tr>
</table>

Type: Demo | Date: 2026-11-24

---

<a id="case-6"></a>
### 案例 6: [蓝花楹屋全天](https://x.com/NFT_Chen/status/2125138973614088267) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**检查场景在变化的光线下是否保持连贯。**

镜头显示了白色的立面和蓝花楹树，灯光从白天到傍晚再到夜晚。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.webp" width="520" alt="视频 1 · 蓝花楹屋全天"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4">播放视频</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-7"></a>
### 案例 7: [未完成的 3D 火箭发射](https://x.com/heRiverYY/status/2125114693505400843) (作者 [@heRiverYY](https://x.com/heRiverYY))

**为复杂的 3D 生成任务设置时间限制。**

作者在大约3小时12分钟后停下来，发布了未完成的发射场景的截图和镜头。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.webp" width="520" alt="视频 1 · 未完成的 3D 火箭发射"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4">播放视频</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-02-ae4f04a44a46.webp" width="520" alt="源图片 2 · 未完成的 3D 火箭发射"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-03-bd132f696e2b.webp" width="520" alt="源图片 3 · 未完成的 3D 火箭发射"></td></tr>
</table>

Type: Limit | Date: 2026-11-24

---

<a id="case-8"></a>
### 案例 8: [浮动体素塔](https://x.com/leo114119/status/2125016798190027262) (作者 [@leo114119](https://x.com/leo114119))

**检查多对象体素场景中的多样性。**

最终的场景包含七座漂浮的建筑物和鸟类。创作者直呼生成时间太长。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.webp" width="520" alt="视频 1 · 浮动体素塔"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4">播放视频</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-9"></a>
### 案例 9: [节拍同步的粒子动画](https://x.com/cfenghub/status/2125011513195082204) (作者 [@cfenghub](https://x.com/cfenghub))

**检查生成的动画是否满足其性能目标。**

作者的目标是使用 Three.js 和 GLSL 实现 300 万个同步粒子，并报告称录制的演示运行了 100 万个粒子。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.webp" width="520" alt="视频 1 · 节拍同步的粒子动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4">播放视频</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-10"></a>
### 案例 10: [带有线框切换的灯塔](https://x.com/ItsmeAjayKV/status/2124978706586477050) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**在生成的 Three.js 场景中公开照明和线框控件。**

作者分享了一个包含灯塔和具有多种照明设置的小房子的一次性场景。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.webp" width="520" alt="视频 1 · 带有线框切换的灯塔"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-11"></a>
### 案例 11: [WebGL2光子示踪剂](https://x.com/superalesha/status/2124930242972156027) (作者 [@superalesha](https://x.com/superalesha))

**要求无需外部库的图形实现。**

作者报告称，GLM-5.4 从头开始在 OpenCode 中构建了两个原始 WebGL2 场景，并分享了它们的视觉输出。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.webp" width="520" alt="视频 1 · WebGL2光子示踪剂"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-12"></a>
### 案例 12: [从太空飞往地球的飞行](https://x.com/kepochnik/status/2124911437772669313) (作者 [@kepochnik](https://x.com/kepochnik))

**制作连续摄像机向行星移动的原型。**

创建者发布了飞入结果并报告了 44 分钟的运行情况。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.webp" width="520" alt="视频 1 · 从太空飞往地球的飞行"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-13"></a>
### 案例 13: [雨天便利店演示](https://x.com/dragono64v/status/2124819635828887944) (作者 [@dragono64v](https://x.com/dragono64v))

**检查简短的城市场景中的雨水、照明和颜色。**

有几个帖子传播了相同的演示并将其归因于 GLM-5.4。一个帐户报告了以最大推理努力进行的长期运行。

相关来源帖子 · [@BilalGreyrat](https://x.com/BilalGreyrat/status/2124884777501172045), [@itsfazley](https://x.com/itsfazley/status/2124885765528453299)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.webp" width="520" alt="视频 1 · 雨天便利店演示"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-14"></a>
### 案例 14: [日本旅游立体书](https://x.com/ivanfioravanti/status/2124884426072916153) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**将翻页动作构建成纸质立体模型。**

创作者尽最大努力创作了一本以日本旅行场景为背景的动画书。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.webp" width="520" alt="视频 1 · 日本旅游立体书"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-15"></a>
### 案例 15: [互动3D观鸟](https://x.com/Mr_Salio/status/2124838731345453467) (作者 [@Mr_Salio](https://x.com/Mr_Salio))

**使用数学几何和着色器来拍摄野生动物的特写。**

智谱官方公告将这个作品署名为夜神不说话。演示用数学几何与自定义 GLSL 着色器实现，相关 X 帖子转载了演示画面。

相关来源帖子 · [@chetaslua](https://x.com/chetaslua/status/2124830505413829082), [@ai_for_success](https://x.com/ai_for_success/status/2124820522873786512)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.webp" width="520" alt="视频 1 · 互动3D观鸟"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.webp" width="520" alt="视频 2 · 互动3D观鸟"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4">播放视频</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.webp" width="520" alt="视频 3 · 互动3D观鸟"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4">播放视频</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-16"></a>
### 案例 16: [沿海公路上的 ASCII 动画](https://x.com/qwjcool/status/2124823187016020441) (作者 [@qwjcool](https://x.com/qwjcool))

**在进行长期投资之前，请检查拼写错误的字面处理。**

创建者表示，GLM-5.4 在六个多小时后产生了仅用于汽车的结果，并将运行时间与之前的 Gemini 运行进行了比较。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.webp" width="520" alt="视频 1 · 沿海公路上的 ASCII 动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4">播放视频</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-17"></a>
### 案例 17: [Terra Cubus体素星球](https://x.com/niklaslenz_ai/status/2124813394129633627) (作者 [@niklaslenz_ai](https://x.com/niklaslenz_ai))

**将六种不同的环境融入一个交互式场景。**

创建者报告说，通过一个提示并单独调整相机控制即可生成一颗六面行星。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.webp" width="520" alt="视频 1 · Terra Cubus体素星球"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-18"></a>
### 案例 18: [城堡参考图像重试](https://x.com/nemumusitocha/status/2124803805342826658) (作者 [@nemumusitocha](https://x.com/nemumusitocha))

**在判断结果之前验证是否读取了参考图像。**

作者在注意到图像未被读取后重新执行任务。他们展示了这两种尝试，并指出了大门上方的剩余问题。

相关来源帖子 · [@nemumusitocha](https://x.com/nemumusitocha/status/2124752890611040543)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.webp" width="520" alt="视频 1 · 城堡参考图像重试"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4">播放视频</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-02-7e290f4805a6.webp" width="520" alt="源图片 2 · 城堡参考图像重试"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-03-e8db5a779bda.webp" width="520" alt="源图片 3 · 城堡参考图像重试"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-04-6b1f1c365372.webp" width="520" alt="源图片 4 · 城堡参考图像重试"></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.webp" width="520" alt="视频 5 · 城堡参考图像重试"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4">播放视频</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-06-b6c89ea90bf4.webp" width="520" alt="源图片 6 · 城堡参考图像重试"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-07-c3a371cdc197.webp" width="520" alt="源图片 7 · 城堡参考图像重试"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-08-4ba7d5625ac5.webp" width="520" alt="源图片 8 · 城堡参考图像重试"></td></tr>
</table>

Type: Limit | Date: 2026-11-23

---

<a id="case-19"></a>
### 案例 19: [收割者的体素夜间骑行](https://x.com/ivanfioravanti/status/2124793951546691814) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**生成带有声音和运动的风格化体素场景。**

创作者表示，响应包括月光、长长的影子、完整的动画装置和配乐。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.webp" width="520" alt="视频 1 · 收割者的体素夜间骑行"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-20"></a>
### 案例 20: [单文件漓江和 FPS 原型](https://x.com/Kmno4Z62942/status/2124760751843991771) (作者 [@Kmno4Z62942](https://x.com/Kmno4Z62942))

**将交互式原型打包为可共享的 HTML 文件。**

创建者报告在预览版本中测试了漓江场景和第一人称游戏，并使用单文件 HTML 作为格式约束。

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-01-404783abaef7.webp" width="520" alt="源图片 1 · 单文件漓江和 FPS 原型"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-02-bc2f2feee4b3.webp" width="520" alt="源图片 2 · 单文件漓江和 FPS 原型"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-03-af66ca84178a.webp" width="520" alt="源图片 3 · 单文件漓江和 FPS 原型"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-04-54aa8e842fd4.webp" width="520" alt="源图片 4 · 单文件漓江和 FPS 原型"></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-21"></a>
### 案例 21: [东京街道重建](https://x.com/RezAIT00/status/2124755397034578258) (作者 [@RezAIT00](https://x.com/RezAIT00))

**检查城市场景的布局、照明和深度。**

创建者分享了东京街道的 GLM-5.4 镜头，并在源帖子中讨论了构建过程。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.webp" width="520" alt="视频 1 · 东京街道重建"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-22"></a>
### 案例 22: [巴黎街道重建](https://x.com/RezAIT00/status/2124754993353719994) (作者 [@RezAIT00](https://x.com/RezAIT00))

**检查生成的城市场景是否读作其预期位置。**

创作者发布了使用 GLM-5.4 生成的巴黎场景的片段。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.webp" width="520" alt="视频 1 · 巴黎街道重建"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-23"></a>
### 案例 23: [你好你好音乐动画](https://x.com/mikeluan123/status/2124727805409980521) (作者 [@mikeluan123](https://x.com/mikeluan123))

**将视觉效果和音乐编排为视频工作流程的独立部分。**

Mike Luan 在制作中使用了 GLM-5.4，使用 HTML 和 Canvas 渲染视觉效果，并为配乐使用单独的音乐生成模型。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.webp" width="520" alt="视频 1 · 你好你好音乐动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-24"></a>
### 案例 24: [雪景生成失败](https://x.com/loktar00/status/2124765267066491329) (作者 [@loktar00](https://x.com/loktar00))

**检查额外的匝数是否从初始错误中恢复。**

作者分享了第一次尝试的错误并描述了他们的后续尝试。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.webp" width="520" alt="视频 1 · 雪景生成失败"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4">播放视频</a>

Type: Limit | Date: 2026-11-23

---

## 🚲 自行车测试

<a id="case-25"></a>
### 案例 25: [快速鹈鹕骑行测试](https://x.com/kiteciyuan48037/status/2125475044331839732) (作者 [@kiteciyuan48037](https://x.com/kiteciyuan48037))

**使用一个小的视觉任务来检查第一个结果。**

作者确定该屏幕截图是他们的 GLM-5.4 鹈鹕测试。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-25-01-e41f81c4dac1.webp" width="520" alt="源图片 1 · 快速鹈鹕骑行测试">

Type: Demo | Date: 2026-11-25

---

<a id="case-26"></a>
### 案例 26: [鹈鹕动画中的向后踩踏](https://x.com/j4kcdq/status/2124777153984381252) (作者 [@j4kcdq](https://x.com/j4kcdq))

**检查动画中循环运动的方向。**

作者指出，在一个可识别的骑行场景中，双腿向后蹬踏。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.webp" width="520" alt="视频 1 · 鹈鹕动画中的向后踩踏"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4">播放视频</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-27"></a>
### 案例 27: [四次迭代后骑行鹈鹕](https://x.com/xiangning0/status/2124763740713435563) (作者 [@xiangning0](https://x.com/xiangning0))

**跟踪重复生成如何影响交付时间。**

作者报告说，该模型迭代了四个版本，花了一个多小时才返回最终的动画。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.webp" width="520" alt="视频 1 · 四次迭代后骑行鹈鹕"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-28"></a>
### 案例 28: [鹈鹕骑行从中国东北到南极洲](https://x.com/NFT_Chen/status/2124740212744192088) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**将路由进度链接到多个接口指示器。**

创建器显示一个交互式页面，该页面会随着场景的变化而更新距离、温度、路线图和进度条。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.webp" width="520" alt="视频 1 · 鹈鹕骑行从中国东北到南极洲"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

## 🎮 游戏原型

<a id="case-29"></a>
### 案例 29: [Brickworld游戏样机](https://x.com/louszbd/status/2124763783805694457) (作者 [@louszbd](https://x.com/louszbd))

**构建一个具有定义端点的小游戏。**

创建者描述了一款在启动台上结束的游戏。发布的视频显示了地图、得分和目标。

相关来源帖子 · [@testingcatalog](https://x.com/testingcatalog/status/2124825630852194638), [@karanC_12](https://x.com/karanC_12/status/2124772516401168823)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.webp" width="520" alt="视频 1 · Brickworld游戏样机"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.webp" width="520" alt="视频 2 · Brickworld游戏样机"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4">播放视频</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-30"></a>
### 案例 30: [保龄球恐怖游戏](https://x.com/bijanbowen/status/2125460689015980038) (作者 [@bijanbowen](https://x.com/bijanbowen))

**使用 Blender 和 Godot 制作游戏原型。**

创建者命名了这两种工具，并分享了 GLM-5.4 辅助构建的游戏片段。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.webp" width="520" alt="视频 1 · 保龄球恐怖游戏"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4">播放视频</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-31"></a>
### 案例 31: [派遣骑手游戏](https://x.com/loktar00/status/2125102425824710670) (作者 [@loktar00](https://x.com/loktar00))

**探索游戏过程中相机的变化。**

游戏的创作者提出了一个意想不到的视角变化，并在运行的原型中展示了它。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.webp" width="520" alt="视频 1 · 派遣骑手游戏"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4">播放视频</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-32"></a>
### 案例 32: [代码生成的舞狮游戏](https://x.com/leo114119/status/2125022416787415452) (作者 [@leo114119](https://x.com/leo114119))

**使用代码生成的艺术和声音构建 3D 游戏。**

作者报告说，在没有预先存在的图像或音频文件的情况下创建场景、角色动作和打击乐，并将游戏保持在 1 MB 以下。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.webp" width="520" alt="视频 1 · 代码生成的舞狮游戏"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4">播放视频</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-33"></a>
### 案例 33: [黎明时分的越野跑比赛](https://x.com/izag82161/status/2124926484565647535) (作者 [@izag82161](https://x.com/izag82161))

**制作越野跑游戏的外观和动作原型。**

创作者分享了一段可玩的原型视频，背景是黎明时分的山脊。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.webp" width="520" alt="视频 1 · 黎明时分的越野跑比赛"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4">播放视频</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-34"></a>
### 案例 34: [未完成的体素沙盒原型](https://x.com/RezAIT00/status/2124891677362200902) (作者 [@RezAIT00](https://x.com/RezAIT00))

**当构建提前停止时查看中间片段。**

创建者表示，他们在沙箱项目完成之前就停止了该项目，并分享了该构建已经可以显示的内容。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.webp" width="520" alt="视频 1 · 未完成的体素沙盒原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4">播放视频</a>

Type: Limit | Date: 2026-11-23

---

## 📚 办公与研究

<a id="case-35"></a>
### 案例 35: [两分钟的论文解释](https://x.com/askalphaxiv/status/2124901790193967187) (作者 [@askalphaxiv](https://x.com/askalphaxiv))

**将研究论文变成读者可以观看的简短解释。**

alphaXiv展示了论文到视频的工作流程，并表示可以在其主页上查看热门论文的视频。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.webp" width="520" alt="视频 1 · 两分钟的论文解释"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4">播放视频</a>

Type: Integration | Date: 2026-11-23

---

## ⚖️ 模型对比

<a id="case-36"></a>
### 案例 36: [圣诞公园溜冰场](https://x.com/ItsmeAjayKV/status/2125745097430216940) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**比较拥挤的等距场景的一次性生成。**

作者在 GLM-5.4 和 DeepSeek 上运行了相同的提示，并比较了溜冰者的动作、场景规模和令牌使用情况。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.webp" width="520" alt="视频 1 · 圣诞公园溜冰场"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-37"></a>
### 案例 37: [3D 建模质量和运行时间](https://x.com/gmi_cloud/status/2125744736598409255) (作者 [@gmi_cloud](https://x.com/gmi_cloud))

**一起比较视觉质量和经过的时间。**

GMI Cloud 并排展示 GLM-5.4 和 Kimi K3.1 的结果，并称这次 GLM 的耗时约为 Kimi K3.1 的十倍。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.webp" width="520" alt="视频 1 · 3D 建模质量和运行时间"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-38"></a>
### 案例 38: [货船倾覆模拟](https://x.com/AlicanKiraz0/status/2125643741616861346) (作者 [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**评估种子之间的波浪、洪水和碰撞行为。**

作者比较了 GLM-5.4 和 DeepSeek 在四个种子中实现船舶物理任务的情况，包括静态和动态试验。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.webp" width="520" alt="视频 1 · 货船倾覆模拟"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4">播放视频</a>

Type: Benchmark | Date: 2026-11-25

---

<a id="case-39"></a>
### 案例 39: [竹林和熊猫立体模型](https://x.com/ItsmeAjayKV/status/2125544058680651964) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**在共享提示上比较雾、坡度和物体的可见性。**

在 GLM-5.4 和 DeepSeek 上运行相同的任务。创建者讨论了地形、雾、熊猫可见度和场景密度。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.webp" width="520" alt="视频 1 · 竹林和熊猫立体模型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-40"></a>
### 案例 40: [日本村庄的樱花](https://x.com/ItsmeAjayKV/status/2125433632076837024) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**比较同一等距构图的两种解释。**

作者要求GLM-5.4和DeepSeek搭建一个山村，并突出构图和建模上的差异。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.webp" width="520" alt="视频 1 · 日本村庄的樱花"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-41"></a>
### 案例 41: [Pelican 针对 Opus 5.5 的测试](https://x.com/filicroval/status/2125300216257749281) (作者 [@filicroval](https://x.com/filicroval))

**跟踪匹配提示视觉运行的成本。**

作者表示，两个模型都使用了相同的提示，并且报告称 GLM 运行的成本较低。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.webp" width="520" alt="视频 1 · Pelican 针对 Opus 5.5 的测试"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-42"></a>
### 案例 42: [概念车建模挑战](https://x.com/sfxnz/status/2125239988623200754) (作者 [@sfxnz](https://x.com/sfxnz))

**在同一简报下比较氛围和世界建设。**

作者在 GLM-5.4 和 DeepSeek 各自的工具中使用了相同的提示，并对生成的场景进行了评论。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.webp" width="520" alt="视频 1 · 概念车建模挑战"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-43"></a>
### 案例 43: [HungerG 和 GLM 一次提示](https://x.com/notjazii/status/2125209375782601108) (作者 [@notjazii](https://x.com/notjazii))

**比较每个模型的最高可用工作量的经过时间和令牌。**

作者使用共享提示进行报告，并在自己的设置下记录不同的运行时和令牌消耗。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.webp" width="520" alt="视频 1 · HungerG 和 GLM 一次提示"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-44"></a>
### 案例 44: [Winterlicht 圣诞立体模型](https://x.com/ivanfioravanti/status/2124937274148499896) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**比较视觉效果时考虑后续修复和延迟。**

创建者发布了 GLM-5.4 和 Gemini 4 Neon 版本，并报告了不同的运行时以及 GLM 工作流程中后续修复的需要。

相关来源帖子 · [@ivanfioravanti](https://x.com/ivanfioravanti/status/2125171316151951692)

<table>
<tr><td valign="top"><strong>GLM-5.4</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.webp" width="520" alt="视频 1 · Winterlicht 圣诞立体模型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4">播放视频</a></td><td valign="top"><strong>Gemini 4 Neon</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.webp" width="520" alt="视频 2 · Winterlicht 圣诞立体模型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-45"></a>
### 案例 45: [火箭动力特斯拉 SVG](https://x.com/leo114119/status/2125039198117749127) (作者 [@leo114119](https://x.com/leo114119))

**比较景深、排气和视觉构图。**

并排 SVG 测试对比了 GLM-5.4 和 Gemini 4 Neon 中的深度处理和照明。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.webp" width="520" alt="视频 1 · 火箭动力特斯拉 SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-46"></a>
### 案例 46: [一次提示即可渲染水](https://x.com/ItsmeAjayKV/status/2125019064225468475) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**一次性评估水面。**

创建者表示，GLM-5.4 和 DeepSeek 使用相同的提示而没有调用工具，并比较了它们对水的处理。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.webp" width="520" alt="视频 1 · 一次提示即可渲染水"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-47"></a>
### 案例 47: [Pelican 跨越四个 GLM 版本](https://x.com/simonw/status/2125017693917155424) (作者 [@simonw](https://x.com/simonw))

**使用相同的绘图挑战来发现版本之间的变化。**

Simon Willison 比较了 5.1 到 5.4 版本，并强调了 5.2 和 5.3 之间视觉风格的转变。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-47-01-96266cfde9b0.webp" width="520" alt="源图片 1 · Pelican 跨越四个 GLM 版本">

Type: Evaluation | Date: 2026-11-24

---

<a id="case-48"></a>
### 案例 48: [ZCode绘图取样器](https://x.com/leo114119/status/2125007234971164783) (作者 [@leo114119](https://x.com/leo114119))

**比较多个绘制的对象，同时跟踪运行时间和标记。**

该帖子包含 GLM-5.4 和 Gemini 4 Neon 的屏幕截图，并记录 ZCode 运行的时间和令牌使用情况。

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-01-8714a6340e24.webp" width="520" alt="源图片 1 · ZCode绘图取样器"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-02-31db5ae02082.webp" width="520" alt="源图片 2 · ZCode绘图取样器"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-49"></a>
### 案例 49: [体素猫打翻玻璃杯](https://x.com/filicroval/status/2124968635122721202) (作者 [@filicroval](https://x.com/filicroval))

**使用跨模型代中的相同场景评估运动。**

作者使用 GLM-5.4 生成猫动画，并在 GLM-5.3 上运行相同的提示。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.webp" width="520" alt="视频 1 · 体素猫打翻玻璃杯"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-50"></a>
### 案例 50: [两种模型的游戏可玩性](https://x.com/JustinGorya/status/2124968064529662244) (作者 [@JustinGorya](https://x.com/JustinGorya))

**播放每个构建并检查对象逻辑以及交付时间。**

测试人员描述了两个版本中的错误和交互行为。 Gemini 4 Neon 在 Devin 中运行，因此工具有所不同。

在收集时，作者的 X 个人资料将它们描述为 Devin 人工智能和认知大使。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.webp" width="520" alt="视频 1 · 两种模型的游戏可玩性"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-51"></a>
### 案例 51: [地下城游戏原型](https://x.com/loktar00/status/2124956400304398741) (作者 [@loktar00](https://x.com/loktar00))

**比较同一地下城概念的两个模型。**

创建者共享 GLM-5.4 和 DeepSeek Flash 的运行示例，并标识共享地下城提示的位置。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.webp" width="520" alt="视频 1 · 地下城游戏原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-52"></a>
### 案例 52: [向日葵上的蜜蜂](https://x.com/loktar00/status/2124931575372509439) (作者 [@loktar00](https://x.com/loktar00))

**比较小型自然场景中的两个模型输出。**

创建者发布了 GLM-5.4 和 DeepSeek 对于蜜蜂和向日葵任务的并行结果。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.webp" width="520" alt="视频 1 · 向日葵上的蜜蜂"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-53"></a>
### 案例 53: [Tiger Reef体素场景](https://x.com/ivanfioravanti/status/2124919049008112119) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**平衡体素细节与几何精度。**

创建者将 GLM-5.4 与 DeepSeek 进行比较，并报告 GLM 结果中更丰富的细节以及一些几何错误。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.webp" width="520" alt="视频 1 · Tiger Reef体素场景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-54"></a>
### 案例 54: [水族馆破裂模拟](https://x.com/plotarmordev/status/2124896438295638375) (作者 [@plotarmordev](https://x.com/plotarmordev))

**在比较动态之前验证模拟是否构建了负载。**

作者报告说，最初的 GLM-5.4 页面无法加载，而 Opus 5.5 版本显示水位下降。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.webp" width="520" alt="视频 1 · 水族馆破裂模拟"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4">播放视频</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-55"></a>
### 案例 55: [微型吊舱赛车原型](https://x.com/loktar00/status/2124887319161590107) (作者 [@loktar00](https://x.com/loktar00))

**比较两个模型如何上演小型赛车游戏。**

创建者在一个视频中并排展示了 GLM-5.4 和 DeepSeek Flash 版本。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.webp" width="520" alt="视频 1 · 微型吊舱赛车原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-56"></a>
### 案例 56: [樱花篮球场](https://x.com/mhgd3250905/status/2124884267436228885) (作者 [@mhgd3250905](https://x.com/mhgd3250905))

**比较带插图的夜景并记录其构建时间。**

创建者在这份街头法庭简报中报告了 Gemini 4 Neon 的时长为 11 分钟，GLM-5.4 的时长约为 108 分钟。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.webp" width="520" alt="视频 1 · 樱花篮球场"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.webp" width="520" alt="视频 2 · 樱花篮球场"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-57"></a>
### 案例 57: [三个模型为骑自行车的鹈鹕制作动画](https://x.com/bebuu_ai/status/2124827231025537347) (作者 [@bebuu_ai](https://x.com/bebuu_ai))

**比较一份简报中三个模型的动画输出。**

作者展示了 GPT-6.2 Astra、GLM-5.4 和 Gemini 4 Neon 自行车鹈鹕挑战赛的结果。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.webp" width="520" alt="视频 1 · 三个模型为骑自行车的鹈鹕制作动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-58"></a>
### 案例 58: [GLM 和 DeepSeek 前端比较](https://x.com/ItsmeAjayKV/status/2124801100918448547) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**将新模型与已建立的前端基线进行比较。**

创建者使用他们的常规 DeepSeek 模型作为参考并共享并行输出。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.webp" width="520" alt="视频 1 · GLM 和 DeepSeek 前端比较"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-59"></a>
### 案例 59: [在单个 HTML 文件中循环孔雀](https://x.com/SahilPanhotra/status/2124798575809077306) (作者 [@SahilPanhotra](https://x.com/SahilPanhotra))

**比较羽毛细节、自行车几何形状和构成。**

创建者使用单文件 SVG 挑战并分享 GLM-5.4 结果和并排变体，包括与 Opus 5.5 的比较。

相关来源帖子 · [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124781320182374732), [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124773787006840914), [@xingzengji](https://x.com/xingzengji/status/2124793567260639395)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.webp" width="520" alt="视频 1 · 在单个 HTML 文件中循环孔雀"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.webp" width="520" alt="视频 2 · 在单个 HTML 文件中循环孔雀"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4">播放视频</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.webp" width="520" alt="视频 3 · 在单个 HTML 文件中循环孔雀"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-60"></a>
### 案例 60: [跨越 GLM 各代的青蛙者](https://x.com/ivanfioravanti/status/2124785920683520487) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**在未更改的游戏提示上比较精灵和动画选择。**

创建者在 GLM-5.4 和 GLM-5.2 上运行相同的提示，并调用新版本的精灵和动画创意。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.webp" width="520" alt="视频 1 · 跨越 GLM 各代的青蛙者"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-61"></a>
### 案例 61: [高斯斯普拉特雪村](https://x.com/loktar00/status/2124775277482086796) (作者 [@loktar00](https://x.com/loktar00))

**对比同一个冰雪覆盖的村庄的视觉处理。**

作者首先将GLM-5.4与DeepSeek Flash进行了比较，并添加了与GPT-6.2 Astra的第二次比较。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.webp" width="520" alt="视频 1 · 高斯斯普拉特雪村"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.webp" width="520" alt="视频 2 · 高斯斯普拉特雪村"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-62"></a>
### 案例 62: [ZCode雨天便利店](https://x.com/leo114119/status/2124764112353992929) (作者 [@leo114119](https://x.com/leo114119))

**比较不同设置下的湿表面反射和照明。**

创建者以最高的推理努力发布了 GLM-5.4，并与 GLM-5.3 和 Gemini 4 Hydrogen 进行了比较。

相关来源帖子 · [@leo114119](https://x.com/leo114119/status/2124758230543093796), [@leo114119](https://x.com/leo114119/status/2124755743056535781)

<table>
<tr><td valign="top"><strong>GLM-5.4 vs. GLM-5.3</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.webp" width="520" alt="视频 1 · ZCode雨天便利店"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4">播放视频</a></td><td valign="top"><strong>GLM-5.4 vs. Gemini 4 Hydrogen</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.webp" width="520" alt="视频 2 · ZCode雨天便利店"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4">播放视频</a></td></tr>
<tr><td valign="top"><strong>GLM-5.4 Max</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.webp" width="520" alt="视频 3 · ZCode雨天便利店"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-63"></a>
### 案例 63: [浮岛、水一通](https://x.com/ItsmeAjayKV/status/2124763173526094324) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**一次性比较结构完整性和水一体化。**

作者分享了GLM-5.4和Qwen4-max的结果，并讨论了场景结构以及与水的连接。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.webp" width="520" alt="视频 1 · 浮岛、水一通"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-64"></a>
### 案例 64: [四种模型的 3D 场景质量](https://x.com/SPAC89/status/2124760560445030409) (作者 [@SPAC89](https://x.com/SPAC89))

**评估视觉输出以及模型工作设置。**

作者分享了 GLM-5.4、Gemini、Opus 和 Fable 的 3D 比较，并讨论了最大努力所花费的时间。

相关来源帖子 · [@SPAC89](https://x.com/SPAC89/status/2124828293505409471)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.webp" width="520" alt="视频 1 · 四种模型的 3D 场景质量"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.webp" width="520" alt="视频 2 · 四种模型的 3D 场景质量"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-65"></a>
### 案例 65: [玻璃机械孔雀动画](https://x.com/leo114119/status/2124746198141849605) (作者 [@leo114119](https://x.com/leo114119))

**比较同一 SVG 任务的材质渲染和运行时。**

原始创建者分享了 GLM-5.4 和 Gemini 4 Hydrogen 结果，并表示 GLM 运行花费了一个多小时。

相关来源帖子 · [@AnikaCodes](https://x.com/AnikaCodes/status/2124758818349527508), [@leo114119](https://x.com/leo114119/status/2124745667696619877)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.webp" width="520" alt="视频 1 · 玻璃机械孔雀动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.webp" width="520" alt="视频 2 · 玻璃机械孔雀动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-66"></a>
### 案例 66: [跨越两个 GLM 版本的月球漫步动画](https://x.com/LatentOperatorX/status/2124757545701269827) (作者 [@LatentOperatorX](https://x.com/LatentOperatorX))

**将经过的时间和运行成本与固定任务设置进行比较。**

作者报告使用相同的提示和设置运行 GLM-5.3 和 GLM-5.4，并发布两个输出。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.webp" width="520" alt="视频 1 · 跨越两个 GLM 版本的月球漫步动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-67"></a>
### 案例 67: [ZCode 骑行鹈鹕对阵双子座](https://x.com/leo114119/status/2124730925233885656) (作者 [@leo114119](https://x.com/leo114119))

**将环境构成与人物和自行车细节进行比较。**

创建者分享了早期测试、沿海骑行 SVG 以及与 Gemini 4 Hydrogen 的并排比较。

相关来源帖子 · [@leo114119](https://x.com/leo114119/status/2124730278992367846), [@leo114119](https://x.com/leo114119/status/2124723789133213993), [@wanxubo](https://x.com/wanxubo/status/2124731136744260033)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.webp" width="520" alt="视频 1 · ZCode 骑行鹈鹕对阵双子座"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.webp" width="520" alt="视频 2 · ZCode 骑行鹈鹕对阵双子座"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4">播放视频</a></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-03-b549bca4479e.webp" width="520" alt="源图片 3 · ZCode 骑行鹈鹕对阵双子座"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-68"></a>
### 案例 68: [GLM-5.3 和 5.4 上的鹈鹕动画](https://x.com/aiislove666/status/2124729233750815033) (作者 [@aiislove666](https://x.com/aiislove666))

**了解两个版本如何进行相同的视觉测试。**

创建者并排发布了两个鹈鹕骑行结果。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.webp" width="520" alt="视频 1 · GLM-5.3 和 5.4 上的鹈鹕动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-69"></a>
### 案例 69: [大教堂、双螺旋图书馆和涡轮机](https://x.com/dragono64v/status/2124488983451410486) (作者 [@dragono64v](https://x.com/dragono64v))

**比较建筑和机械学科的几何形状。**

这些帖子分享了一个针对 GPT-6 Astra 的预览构建演示，并描述了三项任务的结构和照明方面的差异。

相关来源帖子 · [@NFT_Chen](https://x.com/NFT_Chen/status/2124479514080399700)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.webp" width="520" alt="视频 1 · 大教堂、双螺旋图书馆和涡轮机"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-70"></a>
### 案例 70: [柠檬树下的SVG钢琴动画](https://x.com/xiax0603/status/2124413596696535508) (作者 [@xiax0603](https://x.com/xiax0603))

**在一份简报中比较平面插图和立体舞台。**

这些帖子展示了 GLM-5.4 预览和 Gemini 4 Neon 以不同的光线和深度方法诠释同一钢琴场景。

相关来源帖子 · [@leo114119](https://x.com/leo114119/status/2124402515877982464), [@leo114119](https://x.com/leo114119/status/2124391456987288009)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.webp" width="520" alt="视频 1 · 柠檬树下的SVG钢琴动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.webp" width="520" alt="视频 2 · 柠檬树下的SVG钢琴动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4">播放视频</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.webp" width="520" alt="视频 3 · 柠檬树下的SVG钢琴动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-71"></a>
### 案例 71: [澳大利亚 袋鼠 骑自行车 SVG](https://x.com/leo114119/status/2124409905046261784) (作者 [@leo114119](https://x.com/leo114119))

**比较两代车型在相关自行车挑战中的表现。**

创建者与 GLM-5.3 共享 GLM-5.4 预览输出。第二篇文章归功于原作者。

相关来源帖子 · [@ItsmeAjayKV](https://x.com/ItsmeAjayKV/status/2124447380158509143)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.webp" width="520" alt="视频 1 · 澳大利亚 袋鼠 骑自行车 SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-72"></a>
### 案例 72: [月球风力涡轮机动画](https://x.com/leo114119/status/2124407526037078461) (作者 [@leo114119](https://x.com/leo114119))

**检查生成的设计是否满足其物理前提。**

与 Gemini 4 Neon 的预览比较表明月球上没有风。

相关来源帖子 · [@leo114119](https://x.com/leo114119/status/2124391946756231313)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.webp" width="520" alt="视频 1 · 月球风力涡轮机动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4">播放视频</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.webp" width="520" alt="视频 2 · 月球风力涡轮机动画"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4">播放视频</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-73"></a>
### 案例 73: [室内赛道对比](https://x.com/loktar00/status/2125386096213446760) (作者 [@loktar00](https://x.com/loktar00))

**比较轨道布局、环境照明和场景构成。**

创建者在一篇文章中展示了 GLM-5.4 和 DeepSeek 镜头。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.webp" width="520" alt="视频 1 · 室内赛道对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-74"></a>
### 案例 74: [晚上发光的蘑菇](https://x.com/filicroval/status/2125346218565914723) (作者 [@filicroval](https://x.com/filicroval))

**比较低光场景的两种匹配提示方法。**

作者表示，GLM-5.4 和 Opus 5.5 的输出在本次测试中看起来很相似。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.webp" width="520" alt="视频 1 · 晚上发光的蘑菇"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-75"></a>
### 案例 75: [基线失败的三模型场景](https://x.com/loktar00/status/2124968349020930400) (作者 [@loktar00](https://x.com/loktar00))

**选择比较证据时，保持不成功的运行可见。**

作者在原始 Inkling Mini 运行未能产生可用结果后展示了 GLM-5.4、DeepSeek Flash 和 GPT-6.2 Astra。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.webp" width="520" alt="视频 1 · 基线失败的三模型场景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-76"></a>
### 案例 76: [水上飞机渲染对比](https://x.com/Mr_Salio/status/2124792127422959781) (作者 [@Mr_Salio](https://x.com/Mr_Salio))

**比较生成场景中的水、飞机形状和取景。**

来源在一个视频中显示了 GLM-5.4 和 Gemini 4 Neon 版本。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.webp" width="520" alt="视频 1 · 水上飞机渲染对比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4">播放视频</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="related-repositories"></a>
## 相关仓库

- [探索官方 ZCode 存储库](https://github.com/zai-org/ZCode) · Z.ai 的开源编码工作区，包含桌面、浏览器和终端界面。

<a id="acknowledge"></a>
## 🙏 致谢

感谢发布此处收集的实验的创作者和社区。

[@ItsmeAjayKV](https://x.com/ItsmeAjayKV), [@NFT_Chen](https://x.com/NFT_Chen), [@ivanfioravanti](https://x.com/ivanfioravanti), [@heRiverYY](https://x.com/heRiverYY), [@leo114119](https://x.com/leo114119), [@cfenghub](https://x.com/cfenghub), [@superalesha](https://x.com/superalesha), [@kepochnik](https://x.com/kepochnik), [@dragono64v](https://x.com/dragono64v), [@Mr_Salio](https://x.com/Mr_Salio), [@qwjcool](https://x.com/qwjcool), [@niklaslenz_ai](https://x.com/niklaslenz_ai), [@nemumusitocha](https://x.com/nemumusitocha), [@Kmno4Z62942](https://x.com/Kmno4Z62942), [@RezAIT00](https://x.com/RezAIT00), [@mikeluan123](https://x.com/mikeluan123), [@loktar00](https://x.com/loktar00), [@kiteciyuan48037](https://x.com/kiteciyuan48037), [@j4kcdq](https://x.com/j4kcdq), [@xiangning0](https://x.com/xiangning0), [@louszbd](https://x.com/louszbd), [@bijanbowen](https://x.com/bijanbowen), [@izag82161](https://x.com/izag82161), [@askalphaxiv](https://x.com/askalphaxiv), [@gmi_cloud](https://x.com/gmi_cloud), [@AlicanKiraz0](https://x.com/AlicanKiraz0), [@filicroval](https://x.com/filicroval), [@sfxnz](https://x.com/sfxnz), [@notjazii](https://x.com/notjazii), [@simonw](https://x.com/simonw), [@JustinGorya](https://x.com/JustinGorya), [@plotarmordev](https://x.com/plotarmordev), [@mhgd3250905](https://x.com/mhgd3250905), [@bebuu_ai](https://x.com/bebuu_ai), [@SahilPanhotra](https://x.com/SahilPanhotra), [@SPAC89](https://x.com/SPAC89), [@LatentOperatorX](https://x.com/LatentOperatorX), [@aiislove666](https://x.com/aiislove666), [@xiax0603](https://x.com/xiax0603)

如果案例需要信用更正或删除，请使用其源链接打开问题。
