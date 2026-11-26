<div align="center">

<a href="https://www.zhipuai.cn/zh/news/164?utm_source=github&utm_medium=banner&utm_campaign=awesome-glm-5-4-use-cases&utm_content=readme_banner"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/banner/glm-5-4-use-cases-banner.png" alt="GLM-5.4 用例庫" width="760"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE)
[![在 ZCode 試用 GLM-5.4](https://img.shields.io/badge/%E5%9C%A8_ZCode_%E8%A9%A6%E7%94%A8_GLM--5.4-2563EB)](https://zcode.z.ai/en?utm_source=github&utm_medium=badge&utm_campaign=awesome-glm-5-4-use-cases&utm_content=model_try)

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

## 🍌 簡介

為開發者整理的 GLM-5.4 案例集，涵蓋創意程式設計、互動展示與模型評測。

可依任務瀏覽案例，查看原始貼文了解實作背景，或參考同題比較來設計自己的實驗。

## 📊 概述

- **76 精選 GLM-5.4 案例** · 包括 41 個模型比較以及 3D 場景、動畫、遊戲原型、騎行挑戰和研究的覆蓋範圍。
- 每個條目都包含來源貼文、發布帳戶、日期、一個實用要點和視覺證據。

> [!NOTE]
> 結果和運行時間來自作者自己的測試。當作者使用不同的工具或預覽版本時，該條目會標識該上下文。

<a id="quick-start"></a>
## ⚡ 快速開始

[在 ZCode 試用 GLM-5.4](https://zcode.z.ai/en?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-glm-5-4-use-cases&utm_content=browser_try). 使用 ZCode 中的 GLM Coding Plan 登錄，選擇 GLM-5.4，然後開始執行此集合中的任務。若要比較運行，請記錄提示、工具、推理設定和經過的時間。

## 📑 目錄

| 案例 | 類別 | 展示內容 | 類型 |
| --- | --- | --- | --- |
| [帶有晝夜控制的松木小屋](#case-1) | 3D、動畫與影片 | 產生一個具有互動式照明和天氣的小場景。 | Demo |
| [澳洲內陸立體模型](#case-2) | 3D、動畫與影片 | 用移動的動物和日落燈光來遮擋風景。 | Demo |
| [Blender 月球任務動畫](#case-3) | 3D、動畫與影片 | 了解程式碼驅動的動畫如何上演月球任務。 | Demo |
| [從龍的角度看飛塔](#case-4) | 3D、動畫與影片 | 圍繞定向相機視點生成場景。 | Demo |
| [機械錶型號](#case-5) | 3D、動畫與影片 | 在測試第二個模型之前檢查產生的機械物件。 | Demo |
| [藍花楹屋全天](#case-6) | 3D、動畫與影片 | 檢查場景在變化的光線下是否保持連貫。 | Demo |
| [未完成的 3D 火箭發射](#case-7) | 3D、動畫與影片 | 為複雜的 3D 產生任務設定時間限制。 | Limit |
| [浮動體素塔](#case-8) | 3D、動畫與影片 | 檢查多對象體素場景中的多樣性。 | Demo |
| [節拍同步的粒子動畫](#case-9) | 3D、動畫與影片 | 檢查生成的動畫是否滿足其效能目標。 | Limit |
| [有線框切換的燈塔](#case-10) | 3D、動畫與影片 | 在產生的 Three.js 場景中公開照明和線框控制。 | Demo |
| [WebGL2光子示蹤劑](#case-11) | 3D、動畫與影片 | 要求無需外部庫的圖形實作。 | Demo |
| [從太空飛往地球的飛行](#case-12) | 3D、動畫與影片 | 製作連續攝影機向行星移動的原型。 | Demo |
| [雨天便利商店演示](#case-13) | 3D、動畫與影片 | 檢查簡短的城市場景中的雨水、照明和顏色。 | Demo |
| [日本旅遊立體書](#case-14) | 3D、動畫與影片 | 將翻頁動作建構成紙質立體模型。 | Demo |
| [互動3D觀鳥](#case-15) | 3D、動畫與影片 | 使用數學幾何和著色器來拍攝野生動物的特寫。 | Demo |
| [海岸公路上的 ASCII 動畫](#case-16) | 3D、動畫與影片 | 在進行長期投資之前，請檢查拼字錯誤的字面處理。 | Limit |
| [Terra Cubus體素星球](#case-17) | 3D、動畫與影片 | 將六種不同的環境融入一個互動式場景。 | Demo |
| [城堡參考圖像重試](#case-18) | 3D、動畫與影片 | 在判斷結果之前驗證是否讀取了參考影像。 | Limit |
| [收割者的體素夜間騎行](#case-19) | 3D、動畫與影片 | 產生帶有聲音和運動的風格化體素場景。 | Demo |
| [單文件漓江和 FPS 原型](#case-20) | 3D、動畫與影片 | 將互動式原型打包為可共享的 HTML 檔案。 | Demo |
| [東京街道重建](#case-21) | 3D、動畫與影片 | 檢查城市場景的佈局、照明和深度。 | Demo |
| [巴黎街道重建](#case-22) | 3D、動畫與影片 | 檢查生成的城市場景是否讀作其預期位置。 | Demo |
| [你好你好音樂動畫](#case-23) | 3D、動畫與影片 | 將視覺效果和音樂編排為影片工作流程的獨立部分。 | Demo |
| [雪景生成失敗](#case-24) | 3D、動畫與影片 | 檢查額外的匝數是否從初始錯誤中恢復。 | Limit |
| [快速鵜鶘騎行測試](#case-25) | 自行車測試 | 使用一個小的視覺任務來檢查第一個結果。 | Demo |
| [鵜鶘動畫中的向後踩踏](#case-26) | 自行車測試 | 檢查動畫中循環運動的方向。 | Limit |
| [四次迭代後騎鵜鶘](#case-27) | 自行車測試 | 追蹤重複產生如何影響交付時間。 | Demo |
| [鵜鶘騎行從中國東北到南極洲](#case-28) | 自行車測試 | 將路由進度連結到多個介面指示器。 | Demo |
| [Brickworld遊戲樣機](#case-29) | 遊戲原型 | 建立一個具有定義端點的小遊戲。 | Demo |
| [保齡球恐怖遊戲](#case-30) | 遊戲原型 | 使用 Blender 和 Godot 製作遊戲原型。 | Demo |
| [派遣騎士遊戲](#case-31) | 遊戲原型 | 探索遊戲過程中相機的變化。 | Demo |
| [代碼生成的舞獅遊戲](#case-32) | 遊戲原型 | 使用程式碼生成的藝術和聲音來建立 3D 遊戲。 | Demo |
| [黎明時分的越野跑比賽](#case-33) | 遊戲原型 | 製作越野跑遊戲的外觀和動作原型。 | Demo |
| [未完成的體素沙盒原型](#case-34) | 遊戲原型 | 當建置提前停止時查看中間片段。 | Limit |
| [兩分鐘的論文解釋](#case-35) | 辦公與研究 | 將研究論文變成讀者可以觀看的簡短解釋。 | Integration |
| [聖誕公園溜冰場](#case-36) | 模型比較 | 比較擁擠的等距場景的一次性生成。 | Evaluation |
| [3D 建模品質和運行時間](#case-37) | 模型比較 | 一起比較視覺品質和經過的時間。 | Evaluation |
| [貨船傾覆模擬](#case-38) | 模型比較 | 評估種子之間的波浪、洪水和碰撞行為。 | Benchmark |
| [竹林與熊貓立體模型](#case-39) | 模型比較 | 在共享提示上比較霧、坡度和物體的可見度。 | Evaluation |
| [日本村莊的櫻花](#case-40) | 模型比較 | 比較同一等距構圖的兩種解釋。 | Evaluation |
| [Pelican 針對 Opus 5.5 的測試](#case-41) | 模型比較 | 追蹤匹配提示視覺運行的成本。 | Evaluation |
| [概念車建模挑戰](#case-42) | 模型比較 | 在同一簡報下比較氛圍和世界建設。 | Evaluation |
| [HungerG 和 GLM 一次提示](#case-43) | 模型比較 | 比較每個模型的最高可用工作量的經過時間和令牌。 | Evaluation |
| [Winterlicht 聖誕節立體模型](#case-44) | 模型比較 | 比較視覺效果時考慮後續修復和延遲。 | Evaluation |
| [火箭動力特斯拉 SVG](#case-45) | 模型比較 | 比較景深、排氣和視覺構圖。 | Evaluation |
| [一次提示即可渲染水](#case-46) | 模型比較 | 一次性評估水面。 | Evaluation |
| [Pelican 跨越四個 GLM 版本](#case-47) | 模型比較 | 使用相同的繪圖挑戰來發現版本之間的變化。 | Evaluation |
| [ZCode繪圖取樣器](#case-48) | 模型比較 | 比較多個繪製的對象，同時追蹤運行時間和標記。 | Evaluation |
| [體素貓打翻玻璃杯](#case-49) | 模型比較 | 使用跨模型代中的相同場景評估運動。 | Evaluation |
| [兩種模型的遊戲可玩性](#case-50) | 模型比較 | 播放每個建置並檢查物件邏輯以及交付時間。 | Evaluation |
| [地下城遊戲原型](#case-51) | 模型比較 | 比較同一地下城概念的兩個模型。 | Evaluation |
| [向日葵上的蜜蜂](#case-52) | 模型比較 | 比較小型自然場景中的兩個模型輸出。 | Evaluation |
| [Tiger Reef體素場景](#case-53) | 模型比較 | 平衡體素細節與幾何精度。 | Evaluation |
| [水族箱破裂模擬](#case-54) | 模型比較 | 在比較動態之前驗證模擬是否建構了負載。 | Limit |
| [微型吊艙賽車原型](#case-55) | 模型比較 | 比較兩個模型如何上演小型賽車遊戲。 | Evaluation |
| [櫻花籃球場](#case-56) | 模型比較 | 比較插圖的夜景並記錄其建造時間。 | Evaluation |
| [三個模型為騎自行車的鵜鶘製作動畫](#case-57) | 模型比較 | 比較一份簡報中三個模型的動畫輸出。 | Evaluation |
| [GLM 和 DeepSeek 前端比較](#case-58) | 模型比較 | 將新模型與已建立的前端基準進行比較。 | Evaluation |
| [在單一 HTML 檔案中循環孔雀](#case-59) | 模型比較 | 比較羽毛細節、自行車幾何和組成。 | Evaluation |
| [跨越 GLM 各代的青蛙者](#case-60) | 模型比較 | 在未更改的遊戲提示上比較精靈和動畫選擇。 | Evaluation |
| [高斯斯普拉特雪村](#case-61) | 模型比較 | 對比同一個冰雪覆蓋的村莊的視覺處理。 | Evaluation |
| [ZCode雨天便利商店](#case-62) | 模型比較 | 比較不同設定下的濕表面反射和照明。 | Evaluation |
| [浮島、水一通](#case-63) | 模型比較 | 一次性比較結構完整性和水一體化。 | Evaluation |
| [四種模型的 3D 場景質量](#case-64) | 模型比較 | 評估視覺輸出以及模型工作設定。 | Evaluation |
| [玻璃機械孔雀動畫](#case-65) | 模型比較 | 比較相同 SVG 任務的材質渲染和執行時間。 | Evaluation |
| [跨越兩個 GLM 版本的月球漫步動畫](#case-66) | 模型比較 | 將經過的時間和運作成本與固定任務設定進行比較。 | Evaluation |
| [ZCode 騎行鵜鶘對陣雙子座](#case-67) | 模型比較 | 將環境組成與人物和自行車細節進行比較。 | Evaluation |
| [GLM-5.3 和 5.4 上的鵜鶘動畫](#case-68) | 模型比較 | 了解兩個版本如何進行相同的視覺測試。 | Evaluation |
| [大教堂、雙螺旋圖書館和渦輪機](#case-69) | 模型比較 | 比較建築和機械學科的幾何形狀。 | Evaluation |
| [檸檬樹下的SVG鋼琴動畫](#case-70) | 模型比較 | 在一份簡報中比較平面插圖和立體舞台。 | Evaluation |
| [澳洲 袋鼠 騎自行車 SVG](#case-71) | 模型比較 | 比較兩代車型在相關自行車挑戰的表現。 | Evaluation |
| [月球風力渦輪機動畫](#case-72) | 模型比較 | 檢查生成的設計是否滿足其物理前提。 | Evaluation |
| [室內賽道對比](#case-73) | 模型比較 | 比較軌道佈局、環境照明和場景構成。 | Evaluation |
| [晚上發光的蘑菇](#case-74) | 模型比較 | 比較低光場景的兩種匹配提示方法。 | Evaluation |
| [基線失敗的三模型場景](#case-75) | 模型比較 | 選擇比較證據時，保持不成功的運行可見。 | Evaluation |
| [水上飛機渲染對比](#case-76) | 模型比較 | 比較生成場景中的水、飛機形狀和取景。 | Evaluation |

| 章節 | 用途 |
| --- | --- |
| [相關儲存庫](#related-repositories) | 尋找官方 ZCode 原始碼儲存庫 |
| [快速開始](#quick-start) | 開啟使用GLM-5.4的官方工具 |
| [致謝](#acknowledge) | 尋找製作人員並請求更正 |

## 🎨 3D、動畫與影片

<a id="case-1"></a>
### 案例 1: [帶有晝夜控制的松木小屋](https://x.com/ItsmeAjayKV/status/2125615300825796878) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**產生一個具有互動式照明和天氣的小場景。**

作者展示了一片帶有小屋的等距松樹林，並指出小屋看起來尺寸較小。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.webp" width="520" alt="影片 1 · 帶有晝夜控制的松木小屋"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4">播放影片</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-2"></a>
### 案例 2: [澳洲內陸立體模型](https://x.com/ItsmeAjayKV/status/2125488015292383643) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**用移動的動物和日落燈光來遮擋風景。**

公佈的場景包括跳躍的袋鼠、鴯鶓和乾涸的河床。創建者共享本次運行的代幣使用情況。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.webp" width="520" alt="影片 1 · 澳洲內陸立體模型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4">播放影片</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-3"></a>
### 案例 3: [Blender 月球任務動畫](https://x.com/NFT_Chen/status/2125277324954505223) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**了解程式碼驅動的動畫如何上演月球任務。**

轉發將發射、對接、月球漫步和漫遊車場景歸因於 GLM-5.4 和 Blender。發布帳戶是共享影片的來源。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.webp" width="520" alt="影片 1 · Blender 月球任務動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4">播放影片</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-4"></a>
### 案例 4: [從龍的角度看飛塔](https://x.com/ItsmeAjayKV/status/2125185061159137375) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**圍繞定向相機視點生成場景。**

作者分享了一個 ZCode 場景，並表示他們在這一代中沒有使用任何外部工具。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.webp" width="520" alt="影片 1 · 從龍的角度看飛塔"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4">播放影片</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-5"></a>
### 案例 5: [機械錶型號](https://x.com/ivanfioravanti/status/2125159992542335190) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**在測試第二個模型之前檢查產生的機械物件。**

創作者展示了兩個媒體配件中的 GLM-5.4 手錶，並表示當時正在進行比較運行。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.webp" width="520" alt="影片 1 · 機械錶型號"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4">播放影片</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-02-fcfdadcbcfd3.webp" width="520" alt="來源圖片 2 · 機械錶型號"></td></tr>
</table>

Type: Demo | Date: 2026-11-24

---

<a id="case-6"></a>
### 案例 6: [藍花楹屋全天](https://x.com/NFT_Chen/status/2125138973614088267) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**檢查場景在變化的光線下是否保持連貫。**

鏡頭顯示了白色的立面和藍花楹樹，燈光從白天到傍晚再到夜晚。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.webp" width="520" alt="影片 1 · 藍花楹屋全天"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4">播放影片</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-7"></a>
### 案例 7: [未完成的 3D 火箭發射](https://x.com/heRiverYY/status/2125114693505400843) (作者 [@heRiverYY](https://x.com/heRiverYY))

**為複雜的 3D 產生任務設定時間限制。**

作者在大約3小時12分鐘後停下來，發布了未完成的發射場景的截圖和鏡頭。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.webp" width="520" alt="影片 1 · 未完成的 3D 火箭發射"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4">播放影片</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-02-ae4f04a44a46.webp" width="520" alt="來源圖片 2 · 未完成的 3D 火箭發射"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-03-bd132f696e2b.webp" width="520" alt="來源圖片 3 · 未完成的 3D 火箭發射"></td></tr>
</table>

Type: Limit | Date: 2026-11-24

---

<a id="case-8"></a>
### 案例 8: [浮動體素塔](https://x.com/leo114119/status/2125016798190027262) (作者 [@leo114119](https://x.com/leo114119))

**檢查多對象體素場景中的多樣性。**

最終的場景包含七座漂浮的建築物和鳥類。創作者直呼生成時間太長。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.webp" width="520" alt="影片 1 · 浮動體素塔"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4">播放影片</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-9"></a>
### 案例 9: [節拍同步的粒子動畫](https://x.com/cfenghub/status/2125011513195082204) (作者 [@cfenghub](https://x.com/cfenghub))

**檢查生成的動畫是否滿足其效能目標。**

作者的目標是使用 Three.js 和 GLSL 實現 300 萬個同步粒子，並報告錄製的演示運行了 100 萬個粒子。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.webp" width="520" alt="影片 1 · 節拍同步的粒子動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4">播放影片</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-10"></a>
### 案例 10: [有線框切換的燈塔](https://x.com/ItsmeAjayKV/status/2124978706586477050) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**在產生的 Three.js 場景中公開照明和線框控制。**

作者分享了一個包含燈塔和具有多種照明設置的小房子的一次性場景。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.webp" width="520" alt="影片 1 · 有線框切換的燈塔"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-11"></a>
### 案例 11: [WebGL2光子示蹤劑](https://x.com/superalesha/status/2124930242972156027) (作者 [@superalesha](https://x.com/superalesha))

**要求無需外部庫的圖形實作。**

作者報告稱，GLM-5.4 從頭開始在 OpenCode 中建立了兩個原始 WebGL2 場景，並分享了它們的視覺輸出。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.webp" width="520" alt="影片 1 · WebGL2光子示蹤劑"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-12"></a>
### 案例 12: [從太空飛往地球的飛行](https://x.com/kepochnik/status/2124911437772669313) (作者 [@kepochnik](https://x.com/kepochnik))

**製作連續攝影機向行星移動的原型。**

創建者發布了飛入結果並報告了 44 分鐘的運行情況。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.webp" width="520" alt="影片 1 · 從太空飛往地球的飛行"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-13"></a>
### 案例 13: [雨天便利商店演示](https://x.com/dragono64v/status/2124819635828887944) (作者 [@dragono64v](https://x.com/dragono64v))

**檢查簡短的城市場景中的雨水、照明和顏色。**

有幾個帖子傳播了相同的演示並將其歸因於 GLM-5.4。一個帳戶報告了以最大推理努力進行的長期運作。

相關來源貼文 · [@BilalGreyrat](https://x.com/BilalGreyrat/status/2124884777501172045), [@itsfazley](https://x.com/itsfazley/status/2124885765528453299)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.webp" width="520" alt="影片 1 · 雨天便利商店演示"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-14"></a>
### 案例 14: [日本旅遊立體書](https://x.com/ivanfioravanti/status/2124884426072916153) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**將翻頁動作建構成紙質立體模型。**

創作者盡最大努力創作了一本以日本旅行場景為背景的動畫書。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.webp" width="520" alt="影片 1 · 日本旅遊立體書"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-15"></a>
### 案例 15: [互動3D觀鳥](https://x.com/Mr_Salio/status/2124838731345453467) (作者 [@Mr_Salio](https://x.com/Mr_Salio))

**使用數學幾何和著色器來拍攝野生動物的特寫。**

智譜官方公告將這個作品署名為夜神不说话。展示以數學幾何與自訂 GLSL 著色器實作，相關 X 貼文轉載了展示畫面。

相關來源貼文 · [@chetaslua](https://x.com/chetaslua/status/2124830505413829082), [@ai_for_success](https://x.com/ai_for_success/status/2124820522873786512)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.webp" width="520" alt="影片 1 · 互動3D觀鳥"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.webp" width="520" alt="影片 2 · 互動3D觀鳥"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4">播放影片</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.webp" width="520" alt="影片 3 · 互動3D觀鳥"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4">播放影片</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-16"></a>
### 案例 16: [海岸公路上的 ASCII 動畫](https://x.com/qwjcool/status/2124823187016020441) (作者 [@qwjcool](https://x.com/qwjcool))

**在進行長期投資之前，請檢查拼字錯誤的字面處理。**

創作者表示，GLM-5.4 在六個多小時後產生了僅用於汽車的結果，並將運行時間與先前的 Gemini 運行進行了比較。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.webp" width="520" alt="影片 1 · 海岸公路上的 ASCII 動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4">播放影片</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-17"></a>
### 案例 17: [Terra Cubus體素星球](https://x.com/niklaslenz_ai/status/2124813394129633627) (作者 [@niklaslenz_ai](https://x.com/niklaslenz_ai))

**將六種不同的環境融入一個互動式場景。**

創建者報告說，透過一個提示並單獨調整相機控制即可生成一顆六面行星。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.webp" width="520" alt="影片 1 · Terra Cubus體素星球"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-18"></a>
### 案例 18: [城堡參考圖像重試](https://x.com/nemumusitocha/status/2124803805342826658) (作者 [@nemumusitocha](https://x.com/nemumusitocha))

**在判斷結果之前驗證是否讀取了參考影像。**

作者在註意到影像未被讀取後重新執行任務。他們展示了這兩種嘗試，並指出了大門上方的剩餘問題。

相關來源貼文 · [@nemumusitocha](https://x.com/nemumusitocha/status/2124752890611040543)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.webp" width="520" alt="影片 1 · 城堡參考圖像重試"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4">播放影片</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-02-7e290f4805a6.webp" width="520" alt="來源圖片 2 · 城堡參考圖像重試"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-03-e8db5a779bda.webp" width="520" alt="來源圖片 3 · 城堡參考圖像重試"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-04-6b1f1c365372.webp" width="520" alt="來源圖片 4 · 城堡參考圖像重試"></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.webp" width="520" alt="影片 5 · 城堡參考圖像重試"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4">播放影片</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-06-b6c89ea90bf4.webp" width="520" alt="來源圖片 6 · 城堡參考圖像重試"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-07-c3a371cdc197.webp" width="520" alt="來源圖片 7 · 城堡參考圖像重試"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-08-4ba7d5625ac5.webp" width="520" alt="來源圖片 8 · 城堡參考圖像重試"></td></tr>
</table>

Type: Limit | Date: 2026-11-23

---

<a id="case-19"></a>
### 案例 19: [收割者的體素夜間騎行](https://x.com/ivanfioravanti/status/2124793951546691814) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**產生帶有聲音和運動的風格化體素場景。**

創作者表示，響應包括月光、長長的影子、完整的動畫裝置和配樂。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.webp" width="520" alt="影片 1 · 收割者的體素夜間騎行"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-20"></a>
### 案例 20: [單文件漓江和 FPS 原型](https://x.com/Kmno4Z62942/status/2124760751843991771) (作者 [@Kmno4Z62942](https://x.com/Kmno4Z62942))

**將互動式原型打包為可共享的 HTML 檔案。**

創建者報告在預覽版本中測試了漓江場景和第一人稱遊戲，並使用單檔 HTML 作為格式約束。

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-01-404783abaef7.webp" width="520" alt="來源圖片 1 · 單文件漓江和 FPS 原型"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-02-bc2f2feee4b3.webp" width="520" alt="來源圖片 2 · 單文件漓江和 FPS 原型"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-03-af66ca84178a.webp" width="520" alt="來源圖片 3 · 單文件漓江和 FPS 原型"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-04-54aa8e842fd4.webp" width="520" alt="來源圖片 4 · 單文件漓江和 FPS 原型"></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-21"></a>
### 案例 21: [東京街道重建](https://x.com/RezAIT00/status/2124755397034578258) (作者 [@RezAIT00](https://x.com/RezAIT00))

**檢查城市場景的佈局、照明和深度。**

創作者分享了東京街道的 GLM-5.4 鏡頭，並在來源貼文中討論了建造過程。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.webp" width="520" alt="影片 1 · 東京街道重建"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-22"></a>
### 案例 22: [巴黎街道重建](https://x.com/RezAIT00/status/2124754993353719994) (作者 [@RezAIT00](https://x.com/RezAIT00))

**檢查生成的城市場景是否讀作其預期位置。**

創作者發布了使用 GLM-5.4 生成的巴黎場景的片段。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.webp" width="520" alt="影片 1 · 巴黎街道重建"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-23"></a>
### 案例 23: [你好你好音樂動畫](https://x.com/mikeluan123/status/2124727805409980521) (作者 [@mikeluan123](https://x.com/mikeluan123))

**將視覺效果和音樂編排為影片工作流程的獨立部分。**

Mike Luan 在製作中使用了 GLM-5.4，使用 HTML 和 Canvas 渲染視覺效果，並為配樂使用單獨的音樂產生模型。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.webp" width="520" alt="影片 1 · 你好你好音樂動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-24"></a>
### 案例 24: [雪景生成失敗](https://x.com/loktar00/status/2124765267066491329) (作者 [@loktar00](https://x.com/loktar00))

**檢查額外的匝數是否從初始錯誤中恢復。**

作者分享了第一次嘗試的錯誤並描述了他們的後續嘗試。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.webp" width="520" alt="影片 1 · 雪景生成失敗"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4">播放影片</a>

Type: Limit | Date: 2026-11-23

---

## 🚲 自行車測試

<a id="case-25"></a>
### 案例 25: [快速鵜鶘騎行測試](https://x.com/kiteciyuan48037/status/2125475044331839732) (作者 [@kiteciyuan48037](https://x.com/kiteciyuan48037))

**使用一個小的視覺任務來檢查第一個結果。**

作者確定該螢幕截圖是他們的 GLM-5.4 鵜鶘測試。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-25-01-e41f81c4dac1.webp" width="520" alt="來源圖片 1 · 快速鵜鶘騎行測試">

Type: Demo | Date: 2026-11-25

---

<a id="case-26"></a>
### 案例 26: [鵜鶘動畫中的向後踩踏](https://x.com/j4kcdq/status/2124777153984381252) (作者 [@j4kcdq](https://x.com/j4kcdq))

**檢查動畫中循環運動的方向。**

作者指出，在一個可辨識的騎乘場景中，雙腿向後蹬踏。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.webp" width="520" alt="影片 1 · 鵜鶘動畫中的向後踩踏"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4">播放影片</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-27"></a>
### 案例 27: [四次迭代後騎鵜鶘](https://x.com/xiangning0/status/2124763740713435563) (作者 [@xiangning0](https://x.com/xiangning0))

**追蹤重複產生如何影響交付時間。**

作者報告說，該模型迭代了四個版本，花了一個多小時才回到最終的動畫。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.webp" width="520" alt="影片 1 · 四次迭代後騎鵜鶘"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-28"></a>
### 案例 28: [鵜鶘騎行從中國東北到南極洲](https://x.com/NFT_Chen/status/2124740212744192088) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**將路由進度連結到多個介面指示器。**

創建器顯示一個互動式頁面，該頁面會隨著場景的變化而更新距離、溫度、路線圖和進度條。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.webp" width="520" alt="影片 1 · 鵜鶘騎行從中國東北到南極洲"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

## 🎮 遊戲原型

<a id="case-29"></a>
### 案例 29: [Brickworld遊戲樣機](https://x.com/louszbd/status/2124763783805694457) (作者 [@louszbd](https://x.com/louszbd))

**建立一個具有定義端點的小遊戲。**

創作者描述了一款在啟動台上結束的遊戲。發布的影片顯示了地圖、得分和目標。

相關來源貼文 · [@testingcatalog](https://x.com/testingcatalog/status/2124825630852194638), [@karanC_12](https://x.com/karanC_12/status/2124772516401168823)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.webp" width="520" alt="影片 1 · Brickworld遊戲樣機"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.webp" width="520" alt="影片 2 · Brickworld遊戲樣機"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4">播放影片</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-30"></a>
### 案例 30: [保齡球恐怖遊戲](https://x.com/bijanbowen/status/2125460689015980038) (作者 [@bijanbowen](https://x.com/bijanbowen))

**使用 Blender 和 Godot 製作遊戲原型。**

創作者命名了這兩種工具，並分享了 GLM-5.4 輔助建構的遊戲片段。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.webp" width="520" alt="影片 1 · 保齡球恐怖遊戲"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4">播放影片</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-31"></a>
### 案例 31: [派遣騎士遊戲](https://x.com/loktar00/status/2125102425824710670) (作者 [@loktar00](https://x.com/loktar00))

**探索遊戲過程中相機的變化。**

遊戲的創作者提出了一個意想不到的視角變化，並在運行的原型中展示了它。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.webp" width="520" alt="影片 1 · 派遣騎士遊戲"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4">播放影片</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-32"></a>
### 案例 32: [代碼生成的舞獅遊戲](https://x.com/leo114119/status/2125022416787415452) (作者 [@leo114119](https://x.com/leo114119))

**使用程式碼生成的藝術和聲音來建立 3D 遊戲。**

作者報告說，在沒有預先存在的圖像或音訊檔案的情況下創建場景、角色動作和打擊樂，並將遊戲保持在 1 MB 以下。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.webp" width="520" alt="影片 1 · 代碼生成的舞獅遊戲"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4">播放影片</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-33"></a>
### 案例 33: [黎明時分的越野跑比賽](https://x.com/izag82161/status/2124926484565647535) (作者 [@izag82161](https://x.com/izag82161))

**製作越野跑遊戲的外觀和動作原型。**

創作者分享了一段可玩的原型視頻，背景是黎明時分的山脊。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.webp" width="520" alt="影片 1 · 黎明時分的越野跑比賽"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-34"></a>
### 案例 34: [未完成的體素沙盒原型](https://x.com/RezAIT00/status/2124891677362200902) (作者 [@RezAIT00](https://x.com/RezAIT00))

**當建置提前停止時查看中間片段。**

創建者表示，他們在沙箱項目完成之前就停止了該項目，並分享了該構建已經可以顯示的內容。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.webp" width="520" alt="影片 1 · 未完成的體素沙盒原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4">播放影片</a>

Type: Limit | Date: 2026-11-23

---

## 📚 辦公與研究

<a id="case-35"></a>
### 案例 35: [兩分鐘的論文解釋](https://x.com/askalphaxiv/status/2124901790193967187) (作者 [@askalphaxiv](https://x.com/askalphaxiv))

**將研究論文變成讀者可以觀看的簡短解釋。**

alphaXiv展示了論文到影片的工作流程，並表示可以在其主頁上查看熱門論文的影片。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.webp" width="520" alt="影片 1 · 兩分鐘的論文解釋"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4">播放影片</a>

Type: Integration | Date: 2026-11-23

---

## ⚖️ 模型比較

<a id="case-36"></a>
### 案例 36: [聖誕公園溜冰場](https://x.com/ItsmeAjayKV/status/2125745097430216940) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**比較擁擠的等距場景的一次性生成。**

作者在 GLM-5.4 和 DeepSeek 上運行了相同的提示，並比較了溜冰者的動作、場景規模和令牌使用情況。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.webp" width="520" alt="影片 1 · 聖誕公園溜冰場"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-37"></a>
### 案例 37: [3D 建模品質和運行時間](https://x.com/gmi_cloud/status/2125744736598409255) (作者 [@gmi_cloud](https://x.com/gmi_cloud))

**一起比較視覺品質和經過的時間。**

GMI Cloud 並列展示 GLM-5.4 和 Kimi K3.1 的成果，並表示這次 GLM 的執行時間約為 Kimi K3.1 的十倍。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.webp" width="520" alt="影片 1 · 3D 建模品質和運行時間"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-38"></a>
### 案例 38: [貨船傾覆模擬](https://x.com/AlicanKiraz0/status/2125643741616861346) (作者 [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**評估種子之間的波浪、洪水和碰撞行為。**

作者比較了 GLM-5.4 和 DeepSeek 在四個種子中實現船舶物理任務的情況，包括靜態和動態試驗。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.webp" width="520" alt="影片 1 · 貨船傾覆模擬"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4">播放影片</a>

Type: Benchmark | Date: 2026-11-25

---

<a id="case-39"></a>
### 案例 39: [竹林與熊貓立體模型](https://x.com/ItsmeAjayKV/status/2125544058680651964) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**在共享提示上比較霧、坡度和物體的可見度。**

在 GLM-5.4 和 DeepSeek 上執行相同的任務。創作者討論了地形、霧、熊貓可見度和場景密度。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.webp" width="520" alt="影片 1 · 竹林與熊貓立體模型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-40"></a>
### 案例 40: [日本村莊的櫻花](https://x.com/ItsmeAjayKV/status/2125433632076837024) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**比較同一等距構圖的兩種解釋。**

作者要求GLM-5.4和DeepSeek搭建一個山村，並突顯構圖和建模上的差異。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.webp" width="520" alt="影片 1 · 日本村莊的櫻花"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-41"></a>
### 案例 41: [Pelican 針對 Opus 5.5 的測試](https://x.com/filicroval/status/2125300216257749281) (作者 [@filicroval](https://x.com/filicroval))

**追蹤匹配提示視覺運行的成本。**

作者表示，兩個模型都使用了相同的提示，並報告指出 GLM 運行的成本較低。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.webp" width="520" alt="影片 1 · Pelican 針對 Opus 5.5 的測試"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-42"></a>
### 案例 42: [概念車建模挑戰](https://x.com/sfxnz/status/2125239988623200754) (作者 [@sfxnz](https://x.com/sfxnz))

**在同一簡報下比較氛圍和世界建設。**

作者在 GLM-5.4 和 DeepSeek 各自的工具中使用了相同的提示，並對生成的場景進行了評論。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.webp" width="520" alt="影片 1 · 概念車建模挑戰"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-43"></a>
### 案例 43: [HungerG 和 GLM 一次提示](https://x.com/notjazii/status/2125209375782601108) (作者 [@notjazii](https://x.com/notjazii))

**比較每個模型的最高可用工作量的經過時間和令牌。**

作者使用共享提示進行報告，並在自己的設定下記錄不同的運行時和令牌消耗。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.webp" width="520" alt="影片 1 · HungerG 和 GLM 一次提示"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-44"></a>
### 案例 44: [Winterlicht 聖誕節立體模型](https://x.com/ivanfioravanti/status/2124937274148499896) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**比較視覺效果時考慮後續修復和延遲。**

創建者發布了 GLM-5.4 和 Gemini 4 Neon 版本，並報告了不同的運行時間以及 GLM 工作流程中後續修復的需要。

相關來源貼文 · [@ivanfioravanti](https://x.com/ivanfioravanti/status/2125171316151951692)

<table>
<tr><td valign="top"><strong>GLM-5.4</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.webp" width="520" alt="影片 1 · Winterlicht 聖誕節立體模型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4">播放影片</a></td><td valign="top"><strong>Gemini 4 Neon</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.webp" width="520" alt="影片 2 · Winterlicht 聖誕節立體模型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-45"></a>
### 案例 45: [火箭動力特斯拉 SVG](https://x.com/leo114119/status/2125039198117749127) (作者 [@leo114119](https://x.com/leo114119))

**比較景深、排氣和視覺構圖。**

並排 SVG 測試比較了 GLM-5.4 和 Gemini 4 Neon 中的深度處理和照明。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.webp" width="520" alt="影片 1 · 火箭動力特斯拉 SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-46"></a>
### 案例 46: [一次提示即可渲染水](https://x.com/ItsmeAjayKV/status/2125019064225468475) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**一次性評估水面。**

創作者表示，GLM-5.4 和 DeepSeek 使用相同的提示而沒有調用工具，並比較了它們對水的處理。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.webp" width="520" alt="影片 1 · 一次提示即可渲染水"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-47"></a>
### 案例 47: [Pelican 跨越四個 GLM 版本](https://x.com/simonw/status/2125017693917155424) (作者 [@simonw](https://x.com/simonw))

**使用相同的繪圖挑戰來發現版本之間的變化。**

Simon Willison 比較了 5.1 到 5.4 版本，並強調了 5.2 和 5.3 之間視覺風格的轉換。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-47-01-96266cfde9b0.webp" width="520" alt="來源圖片 1 · Pelican 跨越四個 GLM 版本">

Type: Evaluation | Date: 2026-11-24

---

<a id="case-48"></a>
### 案例 48: [ZCode繪圖取樣器](https://x.com/leo114119/status/2125007234971164783) (作者 [@leo114119](https://x.com/leo114119))

**比較多個繪製的對象，同時追蹤運行時間和標記。**

該貼文包含 GLM-5.4 和 Gemini 4 Neon 的螢幕截圖，並記錄 ZCode 運行的時間和令牌使用情況。

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-01-8714a6340e24.webp" width="520" alt="來源圖片 1 · ZCode繪圖取樣器"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-02-31db5ae02082.webp" width="520" alt="來源圖片 2 · ZCode繪圖取樣器"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-49"></a>
### 案例 49: [體素貓打翻玻璃杯](https://x.com/filicroval/status/2124968635122721202) (作者 [@filicroval](https://x.com/filicroval))

**使用跨模型代中的相同場景評估運動。**

作者使用 GLM-5.4 產生貓動畫，並在 GLM-5.3 上執行相同的提示。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.webp" width="520" alt="影片 1 · 體素貓打翻玻璃杯"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-50"></a>
### 案例 50: [兩種模型的遊戲可玩性](https://x.com/JustinGorya/status/2124968064529662244) (作者 [@JustinGorya](https://x.com/JustinGorya))

**播放每個建置並檢查物件邏輯以及交付時間。**

測試人員描述了兩個版本中的錯誤和互動行為。 Gemini 4 Neon 在 Devin 中運行，因此工具有所不同。

在收集時，作者的 X 個人資料將它們描述為 Devin 人工智慧和認知大使。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.webp" width="520" alt="影片 1 · 兩種模型的遊戲可玩性"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-51"></a>
### 案例 51: [地下城遊戲原型](https://x.com/loktar00/status/2124956400304398741) (作者 [@loktar00](https://x.com/loktar00))

**比較同一地下城概念的兩個模型。**

創建者共享 GLM-5.4 和 DeepSeek Flash 的運行範例，並標識共享地下城提示的位置。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.webp" width="520" alt="影片 1 · 地下城遊戲原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-52"></a>
### 案例 52: [向日葵上的蜜蜂](https://x.com/loktar00/status/2124931575372509439) (作者 [@loktar00](https://x.com/loktar00))

**比較小型自然場景中的兩個模型輸出。**

創作者發布了 GLM-5.4 和 DeepSeek 對於蜜蜂和向日葵任務的平行結果。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.webp" width="520" alt="影片 1 · 向日葵上的蜜蜂"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-53"></a>
### 案例 53: [Tiger Reef體素場景](https://x.com/ivanfioravanti/status/2124919049008112119) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**平衡體素細節與幾何精度。**

創作者將 GLM-5.4 與 DeepSeek 進行比較，並報告 GLM 結果中更豐富的細節以及一些幾何錯誤。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.webp" width="520" alt="影片 1 · Tiger Reef體素場景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-54"></a>
### 案例 54: [水族箱破裂模擬](https://x.com/plotarmordev/status/2124896438295638375) (作者 [@plotarmordev](https://x.com/plotarmordev))

**在比較動態之前驗證模擬是否建構了負載。**

作者報告說，最初的 GLM-5.4 頁面無法加載，而 Opus 5.5 版本顯示水位下降。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.webp" width="520" alt="影片 1 · 水族箱破裂模擬"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4">播放影片</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-55"></a>
### 案例 55: [微型吊艙賽車原型](https://x.com/loktar00/status/2124887319161590107) (作者 [@loktar00](https://x.com/loktar00))

**比較兩個模型如何上演小型賽車遊戲。**

創作者在一個影片中並排展示了 GLM-5.4 和 DeepSeek Flash 版本。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.webp" width="520" alt="影片 1 · 微型吊艙賽車原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-56"></a>
### 案例 56: [櫻花籃球場](https://x.com/mhgd3250905/status/2124884267436228885) (作者 [@mhgd3250905](https://x.com/mhgd3250905))

**比較插圖的夜景並記錄其建造時間。**

創作者在這份街頭法庭簡報中報告了 Gemini 4 Neon 的長度為 11 分鐘，GLM-5.4 的長度約為 108 分鐘。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.webp" width="520" alt="影片 1 · 櫻花籃球場"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.webp" width="520" alt="影片 2 · 櫻花籃球場"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-57"></a>
### 案例 57: [三個模型為騎自行車的鵜鶘製作動畫](https://x.com/bebuu_ai/status/2124827231025537347) (作者 [@bebuu_ai](https://x.com/bebuu_ai))

**比較一份簡報中三個模型的動畫輸出。**

作者展示了 GPT-6.2 Astra、GLM-5.4 和 Gemini 4 Neon 自行車鵜鶘挑戰賽的結果。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.webp" width="520" alt="影片 1 · 三個模型為騎自行車的鵜鶘製作動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-58"></a>
### 案例 58: [GLM 和 DeepSeek 前端比較](https://x.com/ItsmeAjayKV/status/2124801100918448547) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**將新模型與已建立的前端基準進行比較。**

創建者使用他們的常規 DeepSeek 模型作為參考並共享並行輸出。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.webp" width="520" alt="影片 1 · GLM 和 DeepSeek 前端比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-59"></a>
### 案例 59: [在單一 HTML 檔案中循環孔雀](https://x.com/SahilPanhotra/status/2124798575809077306) (作者 [@SahilPanhotra](https://x.com/SahilPanhotra))

**比較羽毛細節、自行車幾何和組成。**

創作者使用單一檔案 SVG 挑戰並分享 GLM-5.4 結果和並排變體，包括與 Opus 5.5 的比較。

相關來源貼文 · [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124781320182374732), [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124773787006840914), [@xingzengji](https://x.com/xingzengji/status/2124793567260639395)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.webp" width="520" alt="影片 1 · 在單一 HTML 檔案中循環孔雀"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.webp" width="520" alt="影片 2 · 在單一 HTML 檔案中循環孔雀"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4">播放影片</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.webp" width="520" alt="影片 3 · 在單一 HTML 檔案中循環孔雀"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-60"></a>
### 案例 60: [跨越 GLM 各代的青蛙者](https://x.com/ivanfioravanti/status/2124785920683520487) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**在未更改的遊戲提示上比較精靈和動畫選擇。**

創作者在 GLM-5.4 和 GLM-5.2 上執行相同的提示，並呼叫新版本的精靈和動畫創意。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.webp" width="520" alt="影片 1 · 跨越 GLM 各代的青蛙者"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-61"></a>
### 案例 61: [高斯斯普拉特雪村](https://x.com/loktar00/status/2124775277482086796) (作者 [@loktar00](https://x.com/loktar00))

**對比同一個冰雪覆蓋的村莊的視覺處理。**

作者首先將GLM-5.4與DeepSeek Flash進行了比較，並加入了與GPT-6.2 Astra的第二次比較。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.webp" width="520" alt="影片 1 · 高斯斯普拉特雪村"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.webp" width="520" alt="影片 2 · 高斯斯普拉特雪村"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-62"></a>
### 案例 62: [ZCode雨天便利商店](https://x.com/leo114119/status/2124764112353992929) (作者 [@leo114119](https://x.com/leo114119))

**比較不同設定下的濕表面反射和照明。**

創作者以最高的推理努力發布了 GLM-5.4，並與 GLM-5.3 和 Gemini 4 Hydrogen 進行了比較。

相關來源貼文 · [@leo114119](https://x.com/leo114119/status/2124758230543093796), [@leo114119](https://x.com/leo114119/status/2124755743056535781)

<table>
<tr><td valign="top"><strong>GLM-5.4 vs. GLM-5.3</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.webp" width="520" alt="影片 1 · ZCode雨天便利商店"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4">播放影片</a></td><td valign="top"><strong>GLM-5.4 vs. Gemini 4 Hydrogen</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.webp" width="520" alt="影片 2 · ZCode雨天便利商店"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4">播放影片</a></td></tr>
<tr><td valign="top"><strong>GLM-5.4 Max</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.webp" width="520" alt="影片 3 · ZCode雨天便利商店"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-63"></a>
### 案例 63: [浮島、水一通](https://x.com/ItsmeAjayKV/status/2124763173526094324) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**一次性比較結構完整性和水一體化。**

作者分享了GLM-5.4和Qwen4-max的結果，並討論了場景結構以及與水的連結。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.webp" width="520" alt="影片 1 · 浮島、水一通"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-64"></a>
### 案例 64: [四種模型的 3D 場景質量](https://x.com/SPAC89/status/2124760560445030409) (作者 [@SPAC89](https://x.com/SPAC89))

**評估視覺輸出以及模型工作設定。**

作者分享了 GLM-5.4、Gemini、Opus 和 Fable 的 3D 比較，並討論了最大努力所花費的時間。

相關來源貼文 · [@SPAC89](https://x.com/SPAC89/status/2124828293505409471)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.webp" width="520" alt="影片 1 · 四種模型的 3D 場景質量"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.webp" width="520" alt="影片 2 · 四種模型的 3D 場景質量"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-65"></a>
### 案例 65: [玻璃機械孔雀動畫](https://x.com/leo114119/status/2124746198141849605) (作者 [@leo114119](https://x.com/leo114119))

**比較相同 SVG 任務的材質渲染和執行時間。**

原始創建者分享了 GLM-5.4 和 Gemini 4 Hydrogen 結果，並表示 GLM 運行花費了一個多小時。

相關來源貼文 · [@AnikaCodes](https://x.com/AnikaCodes/status/2124758818349527508), [@leo114119](https://x.com/leo114119/status/2124745667696619877)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.webp" width="520" alt="影片 1 · 玻璃機械孔雀動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.webp" width="520" alt="影片 2 · 玻璃機械孔雀動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-66"></a>
### 案例 66: [跨越兩個 GLM 版本的月球漫步動畫](https://x.com/LatentOperatorX/status/2124757545701269827) (作者 [@LatentOperatorX](https://x.com/LatentOperatorX))

**將經過的時間和運作成本與固定任務設定進行比較。**

作者報告使用相同的提示和設定運行 GLM-5.3 和 GLM-5.4，並發布兩個輸出。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.webp" width="520" alt="影片 1 · 跨越兩個 GLM 版本的月球漫步動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-67"></a>
### 案例 67: [ZCode 騎行鵜鶘對陣雙子座](https://x.com/leo114119/status/2124730925233885656) (作者 [@leo114119](https://x.com/leo114119))

**將環境組成與人物和自行車細節進行比較。**

創作者分享了早期測試、沿海騎行 SVG 以及與 Gemini 4 Hydrogen 的並排比較。

相關來源貼文 · [@leo114119](https://x.com/leo114119/status/2124730278992367846), [@leo114119](https://x.com/leo114119/status/2124723789133213993), [@wanxubo](https://x.com/wanxubo/status/2124731136744260033)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.webp" width="520" alt="影片 1 · ZCode 騎行鵜鶘對陣雙子座"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.webp" width="520" alt="影片 2 · ZCode 騎行鵜鶘對陣雙子座"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4">播放影片</a></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-03-b549bca4479e.webp" width="520" alt="來源圖片 3 · ZCode 騎行鵜鶘對陣雙子座"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-68"></a>
### 案例 68: [GLM-5.3 和 5.4 上的鵜鶘動畫](https://x.com/aiislove666/status/2124729233750815033) (作者 [@aiislove666](https://x.com/aiislove666))

**了解兩個版本如何進行相同的視覺測試。**

創建者並排發布了兩個鵜鶘騎行結果。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.webp" width="520" alt="影片 1 · GLM-5.3 和 5.4 上的鵜鶘動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-69"></a>
### 案例 69: [大教堂、雙螺旋圖書館和渦輪機](https://x.com/dragono64v/status/2124488983451410486) (作者 [@dragono64v](https://x.com/dragono64v))

**比較建築和機械學科的幾何形狀。**

這些帖子分享了一個針對 GPT-6 Astra 的預覽構建演示，並描述了三個任務的結構和照明方面的差異。

相關來源貼文 · [@NFT_Chen](https://x.com/NFT_Chen/status/2124479514080399700)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.webp" width="520" alt="影片 1 · 大教堂、雙螺旋圖書館和渦輪機"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-70"></a>
### 案例 70: [檸檬樹下的SVG鋼琴動畫](https://x.com/xiax0603/status/2124413596696535508) (作者 [@xiax0603](https://x.com/xiax0603))

**在一份簡報中比較平面插圖和立體舞台。**

這些貼文展示了 GLM-5.4 預覽和 Gemini 4 Neon 以不同的光線和深度方法詮釋同一鋼琴場景。

相關來源貼文 · [@leo114119](https://x.com/leo114119/status/2124402515877982464), [@leo114119](https://x.com/leo114119/status/2124391456987288009)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.webp" width="520" alt="影片 1 · 檸檬樹下的SVG鋼琴動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.webp" width="520" alt="影片 2 · 檸檬樹下的SVG鋼琴動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4">播放影片</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.webp" width="520" alt="影片 3 · 檸檬樹下的SVG鋼琴動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-71"></a>
### 案例 71: [澳洲 袋鼠 騎自行車 SVG](https://x.com/leo114119/status/2124409905046261784) (作者 [@leo114119](https://x.com/leo114119))

**比較兩代車型在相關自行車挑戰的表現。**

創建者與 GLM-5.3 共享 GLM-5.4 預覽輸出。第二篇文章歸功於原作者。

相關來源貼文 · [@ItsmeAjayKV](https://x.com/ItsmeAjayKV/status/2124447380158509143)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.webp" width="520" alt="影片 1 · 澳洲 袋鼠 騎自行車 SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-72"></a>
### 案例 72: [月球風力渦輪機動畫](https://x.com/leo114119/status/2124407526037078461) (作者 [@leo114119](https://x.com/leo114119))

**檢查生成的設計是否滿足其物理前提。**

與 Gemini 4 Neon 的預覽比較顯示月球上沒有風。

相關來源貼文 · [@leo114119](https://x.com/leo114119/status/2124391946756231313)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.webp" width="520" alt="影片 1 · 月球風力渦輪機動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.webp" width="520" alt="影片 2 · 月球風力渦輪機動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-73"></a>
### 案例 73: [室內賽道對比](https://x.com/loktar00/status/2125386096213446760) (作者 [@loktar00](https://x.com/loktar00))

**比較軌道佈局、環境照明和場景構成。**

創作者在一篇文章中展示了 GLM-5.4 和 DeepSeek 鏡頭。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.webp" width="520" alt="影片 1 · 室內賽道對比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-74"></a>
### 案例 74: [晚上發光的蘑菇](https://x.com/filicroval/status/2125346218565914723) (作者 [@filicroval](https://x.com/filicroval))

**比較低光場景的兩種匹配提示方法。**

作者表示，GLM-5.4 和 Opus 5.5 的輸出在本次測試中看起來很相似。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.webp" width="520" alt="影片 1 · 晚上發光的蘑菇"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-75"></a>
### 案例 75: [基線失敗的三模型場景](https://x.com/loktar00/status/2124968349020930400) (作者 [@loktar00](https://x.com/loktar00))

**選擇比較證據時，保持不成功的運行可見。**

作者在原始 Inkling Mini 運行未能產生可用結果後展示了 GLM-5.4、DeepSeek Flash 和 GPT-6.2 Astra。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.webp" width="520" alt="影片 1 · 基線失敗的三模型場景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-76"></a>
### 案例 76: [水上飛機渲染對比](https://x.com/Mr_Salio/status/2124792127422959781) (作者 [@Mr_Salio](https://x.com/Mr_Salio))

**比較生成場景中的水、飛機形狀和取景。**

來源在一個影片中顯示了 GLM-5.4 和 Gemini 4 Neon 版本。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.webp" width="520" alt="影片 1 · 水上飛機渲染對比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="related-repositories"></a>
## 相關儲存庫

- [探索官方 ZCode 儲存庫](https://github.com/zai-org/ZCode) · Z.ai 的開源編碼工作區，包含桌面、瀏覽器和終端介面。

<a id="acknowledge"></a>
## 🙏 致謝

感謝發布此處收集的實驗的創作者和社群。

[@ItsmeAjayKV](https://x.com/ItsmeAjayKV), [@NFT_Chen](https://x.com/NFT_Chen), [@ivanfioravanti](https://x.com/ivanfioravanti), [@heRiverYY](https://x.com/heRiverYY), [@leo114119](https://x.com/leo114119), [@cfenghub](https://x.com/cfenghub), [@superalesha](https://x.com/superalesha), [@kepochnik](https://x.com/kepochnik), [@dragono64v](https://x.com/dragono64v), [@Mr_Salio](https://x.com/Mr_Salio), [@qwjcool](https://x.com/qwjcool), [@niklaslenz_ai](https://x.com/niklaslenz_ai), [@nemumusitocha](https://x.com/nemumusitocha), [@Kmno4Z62942](https://x.com/Kmno4Z62942), [@RezAIT00](https://x.com/RezAIT00), [@mikeluan123](https://x.com/mikeluan123), [@loktar00](https://x.com/loktar00), [@kiteciyuan48037](https://x.com/kiteciyuan48037), [@j4kcdq](https://x.com/j4kcdq), [@xiangning0](https://x.com/xiangning0), [@louszbd](https://x.com/louszbd), [@bijanbowen](https://x.com/bijanbowen), [@izag82161](https://x.com/izag82161), [@askalphaxiv](https://x.com/askalphaxiv), [@gmi_cloud](https://x.com/gmi_cloud), [@AlicanKiraz0](https://x.com/AlicanKiraz0), [@filicroval](https://x.com/filicroval), [@sfxnz](https://x.com/sfxnz), [@notjazii](https://x.com/notjazii), [@simonw](https://x.com/simonw), [@JustinGorya](https://x.com/JustinGorya), [@plotarmordev](https://x.com/plotarmordev), [@mhgd3250905](https://x.com/mhgd3250905), [@bebuu_ai](https://x.com/bebuu_ai), [@SahilPanhotra](https://x.com/SahilPanhotra), [@SPAC89](https://x.com/SPAC89), [@LatentOperatorX](https://x.com/LatentOperatorX), [@aiislove666](https://x.com/aiislove666), [@xiax0603](https://x.com/xiax0603)

如果案例需要信用更正或刪除，請使用其來源連結開啟問題。
