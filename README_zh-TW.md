<div align="center">

<a href="https://www.zhipuai.cn/zh/news/164?utm_source=github&utm_medium=banner&utm_campaign=awesome-glm-5-4-use-cases&utm_content=readme_banner"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/banner/glm-5-4-use-cases-banner.png" alt="GLM-5.4 用例庫" width="760"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE) [![在 ZCode 試用 GLM-5.4](https://img.shields.io/badge/%E5%9C%A8_ZCode_%E8%A9%A6%E7%94%A8_GLM--5.4-2563EB)](https://zcode.z.ai/en?utm_source=github&utm_medium=badge&utm_campaign=awesome-glm-5-4-use-cases&utm_content=model_try)

[![English](https://img.shields.io/badge/English-111111)](README.md) [![Español](https://img.shields.io/badge/Espa%C3%B1ol-ffb703)](README_es.md) [![Português](https://img.shields.io/badge/Portugu%C3%AAs-2a9d8f)](README_pt.md) [![日本語](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-52b788)](README_ja.md) [![한국어](https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-4ea8de)](README_ko.md) [![Deutsch](https://img.shields.io/badge/Deutsch-f4a261)](README_de.md) [![Français](https://img.shields.io/badge/Fran%C3%A7ais-e76f51)](README_fr.md) [![Türkçe](https://img.shields.io/badge/T%C3%BCrk%C3%A7e-d62828)](README_tr.md) [![繁體中文](https://img.shields.io/badge/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-8338ec)](README_zh-TW.md) [![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-ef476f)](README_zh-CN.md) [![Русский](https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-577590)](README_ru.md)

</div>

## 🍌 簡介

為開發者整理的 GLM-5.4 案例集，涵蓋創意程式設計、互動展示與模型評測。

可依任務瀏覽案例，查看原始貼文了解實作背景，或參考同題比較來設計自己的實驗。

## 📊 概述

- **96 精選 GLM-5.4 案例** · 包括 57 個模型比較以及 3D 場景、動畫、遊戲原型、騎行挑戰和研究的覆蓋範圍。
- 每個條目都包含來源貼文、發布帳戶、日期、一個實用要點和視覺證據。

> [!NOTE]
> 結果和運行時間來自作者自己的測試。當作者使用不同的工具或預覽版本時，該條目會標識該上下文。

<a id="quick-start"></a>
## ⚡ 快速開始

[在 ZCode 試用 GLM-5.4](https://zcode.z.ai/en?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-glm-5-4-use-cases&utm_content=browser_try). 使用 ZCode 中的 GLM Coding Plan 登錄，選擇 GLM-5.4，然後開始執行此集合中的任務。若要比較運行，請記錄提示、工具、推理設定和經過的時間。

## 📑 目錄

| 案例 | 類別 | 展示內容 | 類型 |
| --- | --- | --- | --- |
| [松林小屋與晝夜切換](#case-1) | 3D、動畫與影片 | 在小型等距場景里加入可互動的光照和天氣。 | Demo |
| [澳洲內陸動物箱景](#case-2) | 3D、動畫與影片 | 先搭出有活動動物和日落光照的地形。 | Demo |
| [Blender 探月工程動畫](#case-3) | 3D、動畫與影片 | 觀察程式碼生成的動畫如何組織一場探月任務。 | Demo |
| [龍視角下的飛行寶塔](#case-4) | 3D、動畫與影片 | 用指定的攝像機視角來組織場景。 | Demo |
| [機械腕錶 3D 建模](#case-5) | 3D、動畫與影片 | 先檢查機械物件的生成結果，再安排另一模型跑同題。 | Demo |
| [洋房與藍花楹的晝夜光照](#case-6) | 3D、動畫與影片 | 檢查光線變化時，同一個場景能否保持一致。 | Demo |
| [未完成的 3D 火箭發射場景](#case-7) | 3D、動畫與影片 | 為複雜的 3D 生成任務預先設定耗時上限。 | Limit |
| [3D 體素浮空塔群](#case-8) | 3D、動畫與影片 | 檢查一個體素場景能否生成多種不同造型。 | Demo |
| [節拍同步粒子動畫](#case-9) | 3D、動畫與影片 | 檢驗生成的動畫是否達到效能目標。 | Limit |
| [帶線框切換的燈塔](#case-10) | 3D、動畫與影片 | 在生成的 Three.js 場景中加入光照選項和線框切換。 | Demo |
| [原生 WebGL2 光子追蹤器](#case-11) | 3D、動畫與影片 | 測試不用外部庫也能完成的圖形實現。 | Demo |
| [從太空飛向地球](#case-12) | 3D、動畫與影片 | 製作一個鏡頭持續飛向行星的原型。 | Demo |
| [雨夜便利店演示](#case-13) | 3D、動畫與影片 | 觀察短場景裡的雨滴、夜間光照和用色。 | Demo |
| [日本旅行紙藝立體書](#case-14) | 3D、動畫與影片 | 讓紙藝立體場景隨翻頁展開。 | Demo |
| [互動式 3D 微距觀鳥](#case-15) | 3D、動畫與影片 | 用數學幾何和著色器製作野生動物的 3D 特寫。 | Demo |
| [海邊公路 ASCII 動畫](#case-16) | 3D、動畫與影片 | 在長時間生成前，先核對模型如何理解提示詞裡的錯字。 | Limit |
| [Terra Cubus 六面體素星球](#case-17) | 3D、動畫與影片 | 在一個可互動場景中放入六種不同地形。 | Demo |
| [城堡參考圖的兩輪生成](#case-18) | 3D、動畫與影片 | 判斷結果前，先確認模型讀取了參考圖。 | Limit |
| [死神夜騎體素動畫](#case-19) | 3D、動畫與影片 | 給風格化體素場景加入角色動作和聲音。 | Demo |
| [單 HTML 的灕江與 FPS 原型](#case-20) | 3D、動畫與影片 | 用單個 HTML 檔案交付便於分享的互動原型。 | Demo |
| [東京街景重建](#case-21) | 3D、動畫與影片 | 檢查生成街景的佈局、光照和空間縱深。 | Demo |
| [巴黎街景重建](#case-22) | 3D、動畫與影片 | 檢查生成的街景能否讓人辨認出目標城市。 | Demo |
| [音樂動畫《Hello! Hello!》](#case-23) | 3D、動畫與影片 | 在影片工作流裡分別組織視覺和音樂。 | Demo |
| [雪景首次生成報錯](#case-24) | 3D、動畫與影片 | 檢查後續對話能否修復首次生成的錯誤。 | Limit |
| [赤色鳥居通往山頂神社](#case-77) | 3D、動畫與影片 | 用一條提示詞構建可互動的登山場景。 | Demo |
| [以 Blender 輔助製作玻璃鍵盤](#case-82) | 3D、動畫與影片 | 組織多個模型代理，規劃複雜的 3D 製作。 | Demo |
| [黏土風海岸微縮場景](#case-87) | 3D、動畫與影片 | 試著一次生成帶有停格動畫質感的 3D 場景。 | Demo |
| [體素寶塔花園](#case-94) | 3D、動畫與影片 | 長時間生成後，檢查場景細節。 | Demo |
| [鵜鶘騎車快速測試](#case-25) | 自行車測試 | 用一個小型視覺任務檢查初次輸出。 | Demo |
| [騎車鵜鶘反向踩踏](#case-26) | 自行車測試 | 檢查動畫裡迴圈動作的方向。 | Limit |
| [四輪迭代的鵜鶘騎車動畫](#case-27) | 自行車測試 | 記錄多輪生成對交付耗時的影響。 | Demo |
| [鵜鶘從中國東北騎到南極](#case-28) | 自行車測試 | 讓多個介面指標隨騎行路線進度同步更新。 | Demo |
| [Brickworld 積木世界遊戲原型](#case-29) | 遊戲原型 | 做一個有明確通關目標的小遊戲。 | Demo |
| [保齡球恐怖遊戲](#case-30) | 遊戲原型 | 嘗試用 Blender 和 Godot 做遊戲原型。 | Demo |
| [快遞騎手遊戲原型](#case-31) | 遊戲原型 | 在遊玩過程中嘗試切換鏡頭視角。 | Demo |
| [程式碼生成的醒獅遊戲](#case-32) | 遊戲原型 | 用程式碼生成 3D 遊戲的畫面、動作和音效。 | Demo |
| [山脊晨跑遊戲原型](#case-33) | 遊戲原型 | 驗證越野跑遊戲的畫面和運動表現。 | Demo |
| [未完成的體素沙盒原型](#case-34) | 遊戲原型 | 在專案提前停止時，保留中途結果用於覆盤。 | Limit |
| [把論文轉成兩分鐘講解影片](#case-35) | 辦公與研究 | 把研究論文概括成可觀看的短影片。 | Integration |
| [聖誕公園滑冰場](#case-36) | 模型比較 | 對比兩個模型一次生成複雜等距場景的能力。 | Evaluation |
| [同題 3D 建模質量與耗時](#case-37) | 模型比較 | 對比視覺效果時也記錄實際等待時間。 | Evaluation |
| [貨船傾覆物理模擬](#case-38) | 模型比較 | 在不同隨機種子下檢驗海浪、船體進水和碰撞。 | Benchmark |
| [霧中竹林與熊貓箱景](#case-39) | 模型比較 | 用同一提示詞對比霧氣、坡度和物體可見度。 | Evaluation |
| [日本山村與櫻花箱景](#case-40) | 模型比較 | 對比兩個模型如何處理相同的等距構圖題。 | Evaluation |
| [騎車鵜鶘與 Opus 5.5 成本對照](#case-41) | 模型比較 | 記錄相同提示詞下兩個模型的單次生成花費。 | Evaluation |
| [概念車場景對比](#case-42) | 模型比較 | 對照相同任務下的氛圍和場景營造。 | Evaluation |
| [HungerG 與 GLM 同題生成](#case-43) | 模型比較 | 對比兩個模型在各自最高推理檔下的耗時與 token 用量。 | Evaluation |
| [Winterlicht 聖誕箱景](#case-44) | 模型比較 | 對比畫面時同時考慮耗時和後續修補。 | Evaluation |
| [火箭推進特斯拉的 SVG 動畫](#case-45) | 模型比較 | 對比景深、火箭噴流和畫面構圖。 | Evaluation |
| [水面渲染同題對比](#case-46) | 模型比較 | 比較兩個模型一次生成的水體表面。 | Evaluation |
| [四代 GLM 的鵜鶘騎車](#case-47) | 模型比較 | 用相同的繪畫題觀察模型版本之間的變化。 | Evaluation |
| [ZCode 繪圖拼盤](#case-48) | 模型比較 | 對比不同物件的生成圖，同時記錄耗時和 token 用量。 | Evaluation |
| [體素貓推倒玻璃杯](#case-49) | 模型比較 | 用同一場景測試不同代模型的動作表現。 | Evaluation |
| [雙模型遊戲可玩性對比](#case-50) | 模型比較 | 實際遊玩兩個版本，比較物體行為和交付耗時。 | Evaluation |
| [地下城遊戲原型](#case-51) | 模型比較 | 比較兩個模型如何實現同一個地牢創意。 | Evaluation |
| [停在向日葵上的蜜蜂](#case-52) | 模型比較 | 用小型自然場景對比兩個模型的輸出。 | Evaluation |
| [Tiger Reef 體素場景](#case-53) | 模型比較 | 觀察更豐富的體素細節是否伴隨幾何誤差。 | Evaluation |
| [魚缸破裂物理模擬](#case-54) | 模型比較 | 比較模擬效果前，先確認每個網頁能開啟。 | Limit |
| [迷你飛梭競速遊戲](#case-55) | 模型比較 | 對比兩個模型如何實現同一個小型競速任務。 | Evaluation |
| [櫻花街邊籃球場](#case-56) | 模型比較 | 對比插畫風夜景，並記錄生成耗時。 | Evaluation |
| [三模型鵜鶘騎車動畫](#case-57) | 模型比較 | 用同一題目對比三個模型的動畫輸出。 | Evaluation |
| [GLM 與 DeepSeek 前端同題對照](#case-58) | 模型比較 | 用已經熟悉的前端模型作為對照基線。 | Evaluation |
| [單 HTML 檔案的騎車孔雀 SVG](#case-59) | 模型比較 | 對比羽毛細節、腳踏車幾何和整體構圖。 | Evaluation |
| [Frogger 的跨代玩法對比](#case-60) | 模型比較 | 用同一個遊戲提示詞比較精靈素材和角色動畫。 | Evaluation |
| [Gaussian Splat 雪村場景](#case-61) | 模型比較 | 比較模型如何表現同一個積雪村莊。 | Evaluation |
| [在 ZCode 生成雨夜便利店](#case-62) | 模型比較 | 比較不同推理檔位下溼地反光及光照處理。 | Evaluation |
| [同題一次生成懸浮島和水體](#case-63) | 模型比較 | 比較一次生成時，場景結構是否完整，水體能否自然銜接。 | Evaluation |
| [四模型 3D 場景質量對比](#case-64) | 模型比較 | 結合各模型的推理設定一起看畫面。 | Evaluation |
| [琉璃機械孔雀開屏動畫](#case-65) | 模型比較 | 在同一個 SVG 任務裡對比材質表現和等待時間。 | Evaluation |
| [太空步動畫的跨版本對照](#case-66) | 模型比較 | 固定同題設定，比較兩次生成的耗時和費用。 | Evaluation |
| [ZCode 騎車鵜鶘與 Gemini 同題](#case-67) | 模型比較 | 分別比較環境構圖、角色和腳踏車細節。 | Evaluation |
| [GLM-5.3 與 5.4 的騎車鵜鶘動畫](#case-68) | 模型比較 | 觀察兩個版本如何處理同一個視覺任務。 | Evaluation |
| [教堂、雙螺旋圖書館與渦輪機](#case-69) | 模型比較 | 對比建築和機械模型在幾何結構上的表現。 | Evaluation |
| [檸檬樹下彈鋼琴的 SVG 動畫](#case-70) | 模型比較 | 用同一題目比較平面插畫和立體場景。 | Evaluation |
| [澳洲袋鼠騎車 SVG](#case-71) | 模型比較 | 比較兩代 GLM 模型如何完成騎車動畫。 | Evaluation |
| [月球風力發電機動畫](#case-72) | 模型比較 | 檢驗生成的設計是否考慮了任務的物理前提。 | Evaluation |
| [室內賽道同題對比](#case-73) | 模型比較 | 比較賽道佈局、燈光和場景構圖。 | Evaluation |
| [夜景裡的發光蘑菇](#case-74) | 模型比較 | 用相同提示詞對照兩種模型的弱光場景。 | Evaluation |
| [含失敗基線的三模型場景對照](#case-75) | 模型比較 | 比較能生成成品的模型時，同時記錄未成功的測試。 | Evaluation |
| [水上飛機渲染對照](#case-76) | 模型比較 | 比較水體、機身造型和鏡頭取景。 | Evaluation |
| [Terminal-Bench 4.0 模型對比](#case-78) | 模型比較 | 對照不同代模型在終端任務中的得分。 | Benchmark |
| [KernelBench-CUDA 三項最佳化測試](#case-79) | 模型比較 | 同時檢查結果正確性和最佳化隨時間的變化。 | Benchmark |
| [KernelBench-Mega 最佳化軌跡](#case-80) | 模型比較 | 記錄首次得分耗時和最終加速比。 | Benchmark |
| [雪景溫室微縮場景比較](#case-81) | 模型比較 | 在同一個 3D 任務中比較場景細節和輸出 token 數量。 | Evaluation |
| [兩款模型的像素風微縮場景比較](#case-83) | 模型比較 | 在同一個 3D 任務中比較場景配置與操作方式。 | Evaluation |
| [四款模型的工廠模擬評測](#case-84) | 模型比較 | 用離線 HTML 模擬評估工作排程與機器人協作。 | Benchmark |
| [像素風山坡神社比較](#case-85) | 模型比較 | 在同一個 3D 任務中比較像素風細節和夜間照明。 | Evaluation |
| [Ascend 910C 訓練最佳化評測](#case-86) | 模型比較 | 衡量代理最佳化訓練時的加速效果與模型 FLOPs 使用率。 | Benchmark |
| [Qoder 山路甩尾比較](#case-88) | 模型比較 | 記錄生成時間，並檢查車輛和地形細節。 | Evaluation |
| [彈珠與骨牌連鎖反應](#case-89) | 模型比較 | 評估物體運動時，檢查重力和碰撞。 | Evaluation |
| [開放世界懸掛式滑翔翼遊戲](#case-90) | 模型比較 | 分別測試兩個版本的飛行操作和地標探索。 | Evaluation |
| [海島潟湖微縮場景對照](#case-91) | 模型比較 | 檢查地貌是否符合要求，並記下輸出的 token 數。 | Evaluation |
| [兩代 GLM 的滑雪遊戲對比](#case-92) | 模型比較 | 檢查人物是否完整，並確認路標指向。 | Evaluation |
| [單次生成 3D 獵豹對照](#case-93) | 模型比較 | 確認動畫中的各個身體部位保持連接。 | Evaluation |
| [Three.js 河中鱷魚場景](#case-95) | 模型比較 | 比較模型版本時，記下代理執行環境。 | Evaluation |
| [Code Arena WebDev 分數](#case-96) | 模型比較 | 在同一份排行榜快照中比較版本。 | Benchmark |

| 章節 | 用途 |
| --- | --- |
| [相關儲存庫](#related-repositories) | 尋找官方 ZCode 原始碼儲存庫 |
| [快速開始](#quick-start) | 開啟使用GLM-5.4的官方工具 |
| [致謝](#acknowledge) | 尋找製作人員並請求更正 |

## 🎨 3D、動畫與影片

<a id="case-1"></a>
### 案例 1: [松林小屋與晝夜切換](https://x.com/ItsmeAjayKV/status/2125615300825796878) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**在小型等距場景里加入可互動的光照和天氣。**

作者展示了一次生成的松林和小屋，並指出小屋比例偏小。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.webp" width="520" alt="影片 1 · 松林小屋與晝夜切換"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4">播放影片</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-2"></a>
### 案例 2: [澳洲內陸動物箱景](https://x.com/ItsmeAjayKV/status/2125488015292383643) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**先搭出有活動動物和日落光照的地形。**

畫面有跳躍的袋鼠、鴯鶓和乾涸的河床。作者還公開了這次生成的 token 用量。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.webp" width="520" alt="影片 1 · 澳洲內陸動物箱景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4">播放影片</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-3"></a>
### 案例 3: [Blender 探月工程動畫](https://x.com/NFT_Chen/status/2125277324954505223) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**觀察程式碼生成的動畫如何組織一場探月任務。**

轉發者將發射、對接、月面活動和月球車畫面歸因於 GLM-5.4 與 Blender。連結指向分享這些畫面的帖子。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.webp" width="520" alt="影片 1 · Blender 探月工程動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4">播放影片</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-4"></a>
### 案例 4: [龍視角下的飛行寶塔](https://x.com/ItsmeAjayKV/status/2125185061159137375) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**用指定的攝像機視角來組織場景。**

作者在 ZCode 生成了這個場景，並表示沒有使用外部工具。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.webp" width="520" alt="影片 1 · 龍視角下的飛行寶塔"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4">播放影片</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-5"></a>
### 案例 5: [機械腕錶 3D 建模](https://x.com/ivanfioravanti/status/2125159992542335190) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**先檢查機械物件的生成結果，再安排另一模型跑同題。**

作者用兩份附件展示了 GLM-5.4 生成的腕錶，並說另一模型的同題測試當時還在執行。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.webp" width="520" alt="影片 1 · 機械腕錶 3D 建模"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4">播放影片</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-02-fcfdadcbcfd3.webp" width="520" alt="來源圖片 2 · 機械腕錶 3D 建模"></td></tr>
</table>

Type: Demo | Date: 2026-11-24

---

<a id="case-6"></a>
### 案例 6: [洋房與藍花楹的晝夜光照](https://x.com/NFT_Chen/status/2125138973614088267) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**檢查光線變化時，同一個場景能否保持一致。**

影片展示白色洋房立面和藍花楹，光照從白天過渡到傍晚與夜晚。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.webp" width="520" alt="影片 1 · 洋房與藍花楹的晝夜光照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4">播放影片</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-7"></a>
### 案例 7: [未完成的 3D 火箭發射場景](https://x.com/heRiverYY/status/2125114693505400843) (作者 [@heRiverYY](https://x.com/heRiverYY))

**為複雜的 3D 生成任務預先設定耗時上限。**

作者在約 3 小時 12 分鐘後停止任務，併發布了未完成場景的截圖與影片。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.webp" width="520" alt="影片 1 · 未完成的 3D 火箭發射場景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4">播放影片</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-02-ae4f04a44a46.webp" width="520" alt="來源圖片 2 · 未完成的 3D 火箭發射場景"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-03-bd132f696e2b.webp" width="520" alt="來源圖片 3 · 未完成的 3D 火箭發射場景"></td></tr>
</table>

Type: Limit | Date: 2026-11-24

---

<a id="case-8"></a>
### 案例 8: [3D 體素浮空塔群](https://x.com/leo114119/status/2125016798190027262) (作者 [@leo114119](https://x.com/leo114119))

**檢查一個體素場景能否生成多種不同造型。**

結果包含七座浮空建築和飛鳥。作者指出生成耗時較長。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.webp" width="520" alt="影片 1 · 3D 體素浮空塔群"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4">播放影片</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-9"></a>
### 案例 9: [節拍同步粒子動畫](https://x.com/cfenghub/status/2125011513195082204) (作者 [@cfenghub](https://x.com/cfenghub))

**檢驗生成的動畫是否達到效能目標。**

作者希望在 Three.js 和 GLSL 中讓 300 萬個粒子跟上節拍，報告稱錄製演示實際運行了 100 萬個粒子。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.webp" width="520" alt="影片 1 · 節拍同步粒子動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4">播放影片</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-10"></a>
### 案例 10: [帶線框切換的燈塔](https://x.com/ItsmeAjayKV/status/2124978706586477050) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**在生成的 Three.js 場景中加入光照選項和線框切換。**

作者一次生成了燈塔及旁邊的小屋，並提供多種光線設定。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.webp" width="520" alt="影片 1 · 帶線框切換的燈塔"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-11"></a>
### 案例 11: [原生 WebGL2 光子追蹤器](https://x.com/superalesha/status/2124930242972156027) (作者 [@superalesha](https://x.com/superalesha))

**測試不用外部庫也能完成的圖形實現。**

作者在 OpenCode 中讓 GLM-5.4 從零生成兩個原生 WebGL2 場景，並展示結果。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.webp" width="520" alt="影片 1 · 原生 WebGL2 光子追蹤器"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-12"></a>
### 案例 12: [從太空飛向地球](https://x.com/kepochnik/status/2124911437772669313) (作者 [@kepochnik](https://x.com/kepochnik))

**製作一個鏡頭持續飛向行星的原型。**

作者釋出飛向地球的鏡頭，報告本次生成耗時 44 分鐘。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.webp" width="520" alt="影片 1 · 從太空飛向地球"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-13"></a>
### 案例 13: [雨夜便利店演示](https://x.com/dragono64v/status/2124819635828887944) (作者 [@dragono64v](https://x.com/dragono64v))

**觀察短場景裡的雨滴、夜間光照和用色。**

多條帖子轉發了同一畫面，將它歸因於 GLM-5.4。其中一個賬號報告稱，最高推理檔花了較長時間才生成。

相關來源貼文 · [@BilalGreyrat](https://x.com/BilalGreyrat/status/2124884777501172045), [@itsfazley](https://x.com/itsfazley/status/2124885765528453299)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.webp" width="520" alt="影片 1 · 雨夜便利店演示"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-14"></a>
### 案例 14: [日本旅行紙藝立體書](https://x.com/ivanfioravanti/status/2124884426072916153) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**讓紙藝立體場景隨翻頁展開。**

作者使用最高推理檔生成了以日本旅行場景為主題的翻頁動畫。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.webp" width="520" alt="影片 1 · 日本旅行紙藝立體書"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-15"></a>
### 案例 15: [互動式 3D 微距觀鳥](https://x.com/Mr_Salio/status/2124838731345453467) (作者 [@Mr_Salio](https://x.com/Mr_Salio))

**用數學幾何和著色器製作野生動物的 3D 特寫。**

智譜官方公告將這個作品署名為夜神不说话。演示用數學幾何和自定義 GLSL 著色器實現，相關 X 帖子分享了演示畫面。

相關來源貼文 · [@chetaslua](https://x.com/chetaslua/status/2124830505413829082), [@ai_for_success](https://x.com/ai_for_success/status/2124820522873786512)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.webp" width="520" alt="影片 1 · 互動式 3D 微距觀鳥"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.webp" width="520" alt="影片 2 · 互動式 3D 微距觀鳥"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4">播放影片</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.webp" width="520" alt="影片 3 · 互動式 3D 微距觀鳥"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4">播放影片</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-16"></a>
### 案例 16: [海邊公路 ASCII 動畫](https://x.com/qwjcool/status/2124823187016020441) (作者 [@qwjcool](https://x.com/qwjcool))

**在長時間生成前，先核對模型如何理解提示詞裡的錯字。**

作者表示，GLM-5.4 跑了六個多小時，只生成了汽車版本，並與此前 Gemini 的耗時作了比較。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.webp" width="520" alt="影片 1 · 海邊公路 ASCII 動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4">播放影片</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-17"></a>
### 案例 17: [Terra Cubus 六面體素星球](https://x.com/niklaslenz_ai/status/2124813394129633627) (作者 [@niklaslenz_ai](https://x.com/niklaslenz_ai))

**在一個可互動場景中放入六種不同地形。**

作者用一條提示詞生成六面體星球，後來單獨調整了攝像機控制。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.webp" width="520" alt="影片 1 · Terra Cubus 六面體素星球"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-18"></a>
### 案例 18: [城堡參考圖的兩輪生成](https://x.com/nemumusitocha/status/2124803805342826658) (作者 [@nemumusitocha](https://x.com/nemumusitocha))

**判斷結果前，先確認模型讀取了參考圖。**

作者發現第一輪沒有讀到參考圖後重試。帖子展示兩輪結果，並指出新版的門上方仍有結構錯誤。

相關來源貼文 · [@nemumusitocha](https://x.com/nemumusitocha/status/2124752890611040543)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.webp" width="520" alt="影片 1 · 城堡參考圖的兩輪生成"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4">播放影片</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-02-7e290f4805a6.webp" width="520" alt="來源圖片 2 · 城堡參考圖的兩輪生成"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-03-e8db5a779bda.webp" width="520" alt="來源圖片 3 · 城堡參考圖的兩輪生成"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-04-6b1f1c365372.webp" width="520" alt="來源圖片 4 · 城堡參考圖的兩輪生成"></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.webp" width="520" alt="影片 5 · 城堡參考圖的兩輪生成"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4">播放影片</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-06-b6c89ea90bf4.webp" width="520" alt="來源圖片 6 · 城堡參考圖的兩輪生成"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-07-c3a371cdc197.webp" width="520" alt="來源圖片 7 · 城堡參考圖的兩輪生成"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-08-4ba7d5625ac5.webp" width="520" alt="來源圖片 8 · 城堡參考圖的兩輪生成"></td></tr>
</table>

Type: Limit | Date: 2026-11-23

---

<a id="case-19"></a>
### 案例 19: [死神夜騎體素動畫](https://x.com/ivanfioravanti/status/2124793951546691814) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**給風格化體素場景加入角色動作和聲音。**

作者說結果包含月光、長陰影、完整的角色動畫繫結和配樂。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.webp" width="520" alt="影片 1 · 死神夜騎體素動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-20"></a>
### 案例 20: [單 HTML 的灕江與 FPS 原型](https://x.com/Kmno4Z62942/status/2124760751843991771) (作者 [@Kmno4Z62942](https://x.com/Kmno4Z62942))

**用單個 HTML 檔案交付便於分享的互動原型。**

作者在預覽版測試了灕江場景和第一人稱遊戲，限制每項成果只能使用一個 HTML 檔案。

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-01-404783abaef7.webp" width="520" alt="來源圖片 1 · 單 HTML 的灕江與 FPS 原型"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-02-bc2f2feee4b3.webp" width="520" alt="來源圖片 2 · 單 HTML 的灕江與 FPS 原型"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-03-af66ca84178a.webp" width="520" alt="來源圖片 3 · 單 HTML 的灕江與 FPS 原型"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-04-54aa8e842fd4.webp" width="520" alt="來源圖片 4 · 單 HTML 的灕江與 FPS 原型"></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-21"></a>
### 案例 21: [東京街景重建](https://x.com/RezAIT00/status/2124755397034578258) (作者 [@RezAIT00](https://x.com/RezAIT00))

**檢查生成街景的佈局、光照和空間縱深。**

作者分享 GLM-5.4 生成的東京街景影片，並在原帖討論生成過程。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.webp" width="520" alt="影片 1 · 東京街景重建"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-22"></a>
### 案例 22: [巴黎街景重建](https://x.com/RezAIT00/status/2124754993353719994) (作者 [@RezAIT00](https://x.com/RezAIT00))

**檢查生成的街景能否讓人辨認出目標城市。**

作者釋出了用 GLM-5.4 生成的巴黎街景片段。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.webp" width="520" alt="影片 1 · 巴黎街景重建"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-23"></a>
### 案例 23: [音樂動畫《Hello! Hello!》](https://x.com/mikeluan123/status/2124727805409980521) (作者 [@mikeluan123](https://x.com/mikeluan123))

**在影片工作流裡分別組織視覺和音樂。**

Mike Luan 在製作中使用了 GLM-5.4，以 HTML 和 Canvas 渲染畫面，並由獨立的音樂生成模型製作配樂。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.webp" width="520" alt="影片 1 · 音樂動畫《Hello! Hello!》"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-24"></a>
### 案例 24: [雪景首次生成報錯](https://x.com/loktar00/status/2124765267066491329) (作者 [@loktar00](https://x.com/loktar00))

**檢查後續對話能否修復首次生成的錯誤。**

作者保留第一次嘗試的報錯畫面，並記錄後續嘗試。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.webp" width="520" alt="影片 1 · 雪景首次生成報錯"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4">播放影片</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-77"></a>
### 案例 77: [赤色鳥居通往山頂神社](https://x.com/ItsmeAjayKV/status/2125926039800943087) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**用一條提示詞構建可互動的登山場景。**

作者稱 GLM-5.4 一次生成場景，未使用視覺輸入、智慧體框架或工具呼叫。畫面展示紅色鳥居沿山路通往神社。作者還報告成品包含攀登動畫和音效。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.jpg" width="520" alt="影片 1 · 赤色鳥居通往山頂神社"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4">播放影片</a>

Type: Demo | Date: 2026-11-26

---

<a id="case-82"></a>
### 案例 82: [以 Blender 輔助製作玻璃鍵盤](https://x.com/dragono64v/status/2126722064455451050) (作者 [@dragono64v](https://x.com/dragono64v))

**組織多個模型代理，規劃複雜的 3D 製作。**

作者表示，GLM-5.4 規劃了專案，把工作分配給其他 GLM-5.4 代理，並用 Blender 為鍵盤的部分結構建模。據作者記錄，含渲染共耗時 18 小時 31 分鐘，使用了 5.3 億個 token。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.jpg" width="520" alt="影片 1 · 以 Blender 輔助製作玻璃鍵盤"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4">播放影片</a>

Type: Demo | Date: 2026-11-28

---

<a id="case-87"></a>
### 案例 87: [黏土風海岸微縮場景](https://x.com/ItsmeAjayKV/status/2127603348488822803) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**試著一次生成帶有停格動畫質感的 3D 場景。**

創作者未提供視覺輸入、呼叫工具或使用代理框架，並記錄 GLM-5.4 一次生成使用了 87,861 個 token。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.jpg" width="520" alt="影片 1 · 黏土風海岸微縮場景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.mp4">播放影片</a>

Type: Demo | Date: 2026-12-01

---

<a id="case-94"></a>
### 案例 94: [體素寶塔花園](https://x.com/notjazii/status/2128071462351479277) (作者 [@notjazii](https://x.com/notjazii))

**長時間生成後，檢查場景細節。**

創作者表示 GLM-5.4 大約花了 90 分鐘生成花園，結果仍與要求的設計有差距。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.jpg" width="520" alt="影片 1 · 體素寶塔花園"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.mp4">播放影片</a>

Type: Demo | Date: 2026-12-02

---

## 🚲 自行車測試

<a id="case-25"></a>
### 案例 25: [鵜鶘騎車快速測試](https://x.com/kiteciyuan48037/status/2125475044331839732) (作者 [@kiteciyuan48037](https://x.com/kiteciyuan48037))

**用一個小型視覺任務檢查初次輸出。**

作者將截圖示為自己的 GLM-5.4 鵜鶘騎車測試。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-25-01-e41f81c4dac1.webp" width="520" alt="來源圖片 1 · 鵜鶘騎車快速測試">

Type: Demo | Date: 2026-11-25

---

<a id="case-26"></a>
### 案例 26: [騎車鵜鶘反向踩踏](https://x.com/j4kcdq/status/2124777153984381252) (作者 [@j4kcdq](https://x.com/j4kcdq))

**檢查動畫裡迴圈動作的方向。**

作者指出場景能看出是在騎車，但鵜鶘的腿在倒著蹬踏板。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.webp" width="520" alt="影片 1 · 騎車鵜鶘反向踩踏"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4">播放影片</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-27"></a>
### 案例 27: [四輪迭代的鵜鶘騎車動畫](https://x.com/xiangning0/status/2124763740713435563) (作者 [@xiangning0](https://x.com/xiangning0))

**記錄多輪生成對交付耗時的影響。**

作者報告模型生成了四版，過了一個多小時才返回最終動畫。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.webp" width="520" alt="影片 1 · 四輪迭代的鵜鶘騎車動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-28"></a>
### 案例 28: [鵜鶘從中國東北騎到南極](https://x.com/NFT_Chen/status/2124740212744192088) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**讓多個介面指標隨騎行路線進度同步更新。**

演示中的場景變化會同步更新里程、溫度、路線圖和進度條。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.webp" width="520" alt="影片 1 · 鵜鶘從中國東北騎到南極"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

## 🎮 遊戲原型

<a id="case-29"></a>
### 案例 29: [Brickworld 積木世界遊戲原型](https://x.com/louszbd/status/2124763783805694457) (作者 [@louszbd](https://x.com/louszbd))

**做一個有明確通關目標的小遊戲。**

作者說遊戲以抵達火箭發射臺為終點。公開影片展示了地圖、計分和工作列。

相關來源貼文 · [@testingcatalog](https://x.com/testingcatalog/status/2124825630852194638), [@karanC_12](https://x.com/karanC_12/status/2124772516401168823)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.webp" width="520" alt="影片 1 · Brickworld 積木世界遊戲原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.webp" width="520" alt="影片 2 · Brickworld 積木世界遊戲原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4">播放影片</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-30"></a>
### 案例 30: [保齡球恐怖遊戲](https://x.com/bijanbowen/status/2125460689015980038) (作者 [@bijanbowen](https://x.com/bijanbowen))

**嘗試用 Blender 和 Godot 做遊戲原型。**

作者註明用了這兩個工具，並播放了 GLM-5.4 輔助製作的遊戲畫面。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.webp" width="520" alt="影片 1 · 保齡球恐怖遊戲"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4">播放影片</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-31"></a>
### 案例 31: [快遞騎手遊戲原型](https://x.com/loktar00/status/2125102425824710670) (作者 [@loktar00](https://x.com/loktar00))

**在遊玩過程中嘗試切換鏡頭視角。**

作者提到原型加入了意料之外的視角切換，影片展示了實際執行畫面。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.webp" width="520" alt="影片 1 · 快遞騎手遊戲原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4">播放影片</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-32"></a>
### 案例 32: [程式碼生成的醒獅遊戲](https://x.com/leo114119/status/2125022416787415452) (作者 [@leo114119](https://x.com/leo114119))

**用程式碼生成 3D 遊戲的畫面、動作和音效。**

作者稱場景、角色動作和鑼鼓音效均由程式碼生成，未使用現成影像或音訊，遊戲小於 1 MB。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.webp" width="520" alt="影片 1 · 程式碼生成的醒獅遊戲"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4">播放影片</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-33"></a>
### 案例 33: [山脊晨跑遊戲原型](https://x.com/izag82161/status/2124926484565647535) (作者 [@izag82161](https://x.com/izag82161))

**驗證越野跑遊戲的畫面和運動表現。**

作者用影片展示了一個黎明時分沿山脊奔跑的原型。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.webp" width="520" alt="影片 1 · 山脊晨跑遊戲原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4">播放影片</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-34"></a>
### 案例 34: [未完成的體素沙盒原型](https://x.com/RezAIT00/status/2124891677362200902) (作者 [@RezAIT00](https://x.com/RezAIT00))

**在專案提前停止時，保留中途結果用於覆盤。**

作者說明遊戲未做完，併發布了停止開發時已能展示的畫面。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.webp" width="520" alt="影片 1 · 未完成的體素沙盒原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4">播放影片</a>

Type: Limit | Date: 2026-11-23

---

## 📚 辦公與研究

<a id="case-35"></a>
### 案例 35: [把論文轉成兩分鐘講解影片](https://x.com/askalphaxiv/status/2124901790193967187) (作者 [@askalphaxiv](https://x.com/askalphaxiv))

**把研究論文概括成可觀看的短影片。**

alphaXiv 展示了論文轉影片的工作流，並表示主頁可播放熱門論文的講解影片。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.webp" width="520" alt="影片 1 · 把論文轉成兩分鐘講解影片"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4">播放影片</a>

Type: Integration | Date: 2026-11-23

---

## ⚖️ 模型比較

<a id="case-36"></a>
### 案例 36: [聖誕公園滑冰場](https://x.com/ItsmeAjayKV/status/2125745097430216940) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**對比兩個模型一次生成複雜等距場景的能力。**

作者對 GLM-5.4 和 DeepSeek 使用同一提示詞，對照滑冰者動作、場景尺度和 token 用量。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.webp" width="520" alt="影片 1 · 聖誕公園滑冰場"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-37"></a>
### 案例 37: [同題 3D 建模質量與耗時](https://x.com/gmi_cloud/status/2125744736598409255) (作者 [@gmi_cloud](https://x.com/gmi_cloud))

**對比視覺效果時也記錄實際等待時間。**

GMI Cloud 並排展示 GLM-5.4 與 Kimi K3.1 的結果，並稱這次 GLM 的耗時約為 Kimi K3.1 的十倍。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.webp" width="520" alt="影片 1 · 同題 3D 建模質量與耗時"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-38"></a>
### 案例 38: [貨船傾覆物理模擬](https://x.com/AlicanKiraz0/status/2125643741616861346) (作者 [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**在不同隨機種子下檢驗海浪、船體進水和碰撞。**

作者用四個隨機種子比較 GLM-5.4 和 DeepSeek 實現的船舶物理任務，包含靜態和動態試驗。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.webp" width="520" alt="影片 1 · 貨船傾覆物理模擬"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4">播放影片</a>

Type: Benchmark | Date: 2026-11-25

---

<a id="case-39"></a>
### 案例 39: [霧中竹林與熊貓箱景](https://x.com/ItsmeAjayKV/status/2125544058680651964) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**用同一提示詞對比霧氣、坡度和物體可見度。**

作者用 GLM-5.4 和 DeepSeek 跑同題，討論地形、霧氣、熊貓的可見度以及場景密度。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.webp" width="520" alt="影片 1 · 霧中竹林與熊貓箱景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-40"></a>
### 案例 40: [日本山村與櫻花箱景](https://x.com/ItsmeAjayKV/status/2125433632076837024) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**對比兩個模型如何處理相同的等距構圖題。**

作者請 GLM-5.4 和 DeepSeek 搭建日本山村，指出了兩種成品在構圖和建模上的差異。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.webp" width="520" alt="影片 1 · 日本山村與櫻花箱景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-41"></a>
### 案例 41: [騎車鵜鶘與 Opus 5.5 成本對照](https://x.com/filicroval/status/2125300216257749281) (作者 [@filicroval](https://x.com/filicroval))

**記錄相同提示詞下兩個模型的單次生成花費。**

作者說兩個模型收到同一提示詞，並報告該次 GLM 生成費用更低。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.webp" width="520" alt="影片 1 · 騎車鵜鶘與 Opus 5.5 成本對照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-42"></a>
### 案例 42: [概念車場景對比](https://x.com/sfxnz/status/2125239988623200754) (作者 [@sfxnz](https://x.com/sfxnz))

**對照相同任務下的氛圍和場景營造。**

作者在各自的執行工具中為 GLM-5.4 和 DeepSeek 使用相同提示詞，並評論了兩邊成品的畫面。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.webp" width="520" alt="影片 1 · 概念車場景對比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-43"></a>
### 案例 43: [HungerG 與 GLM 同題生成](https://x.com/notjazii/status/2125209375782601108) (作者 [@notjazii](https://x.com/notjazii))

**對比兩個模型在各自最高推理檔下的耗時與 token 用量。**

作者使用相同提示詞，並記錄了測試環境中的耗時和 token 消耗差異。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.webp" width="520" alt="影片 1 · HungerG 與 GLM 同題生成"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-44"></a>
### 案例 44: [Winterlicht 聖誕箱景](https://x.com/ivanfioravanti/status/2124937274148499896) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**對比畫面時同時考慮耗時和後續修補。**

作者釋出了 GLM-5.4 和 Gemini 4 Neon 版本，報告了兩次耗時，並指出 GLM 結果需要後續修補。

相關來源貼文 · [@ivanfioravanti](https://x.com/ivanfioravanti/status/2125171316151951692)

<table>
<tr><td valign="top"><strong>GLM-5.4</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.webp" width="520" alt="影片 1 · Winterlicht 聖誕箱景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4">播放影片</a></td><td valign="top"><strong>Gemini 4 Neon</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.webp" width="520" alt="影片 2 · Winterlicht 聖誕箱景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-45"></a>
### 案例 45: [火箭推進特斯拉的 SVG 動畫](https://x.com/leo114119/status/2125039198117749127) (作者 [@leo114119](https://x.com/leo114119))

**對比景深、火箭噴流和畫面構圖。**

並排的 SVG 測試展示 GLM-5.4 和 Gemini 4 Neon 在鏡頭景深和光照上的差異。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.webp" width="520" alt="影片 1 · 火箭推進特斯拉的 SVG 動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-46"></a>
### 案例 46: [水面渲染同題對比](https://x.com/ItsmeAjayKV/status/2125019064225468475) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**比較兩個模型一次生成的水體表面。**

作者說 GLM-5.4 和 DeepSeek 接收同一提示詞，未呼叫工具，並對比了兩邊如何處理水體。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.webp" width="520" alt="影片 1 · 水面渲染同題對比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-47"></a>
### 案例 47: [四代 GLM 的鵜鶘騎車](https://x.com/simonw/status/2125017693917155424) (作者 [@simonw](https://x.com/simonw))

**用相同的繪畫題觀察模型版本之間的變化。**

Simon Willison 對比 5.1 至 5.4，指出 5.2 到 5.3 之間的畫風變化。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-47-01-96266cfde9b0.webp" width="520" alt="來源圖片 1 · 四代 GLM 的鵜鶘騎車">

Type: Evaluation | Date: 2026-11-24

---

<a id="case-48"></a>
### 案例 48: [ZCode 繪圖拼盤](https://x.com/leo114119/status/2125007234971164783) (作者 [@leo114119](https://x.com/leo114119))

**對比不同物件的生成圖，同時記錄耗時和 token 用量。**

原帖附 GLM-5.4 和 Gemini 4 Neon 的截圖，並記錄了這次 ZCode 繪圖的耗時與 token 用量。

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-01-8714a6340e24.webp" width="520" alt="來源圖片 1 · ZCode 繪圖拼盤"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-02-31db5ae02082.webp" width="520" alt="來源圖片 2 · ZCode 繪圖拼盤"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-49"></a>
### 案例 49: [體素貓推倒玻璃杯](https://x.com/filicroval/status/2124968635122721202) (作者 [@filicroval](https://x.com/filicroval))

**用同一場景測試不同代模型的動作表現。**

作者用 GLM-5.4 生成貓的體素動畫，再把相同提示詞交給 GLM-5.3。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.webp" width="520" alt="影片 1 · 體素貓推倒玻璃杯"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-50"></a>
### 案例 50: [雙模型遊戲可玩性對比](https://x.com/JustinGorya/status/2124968064529662244) (作者 [@JustinGorya](https://x.com/JustinGorya))

**實際遊玩兩個版本，比較物體行為和交付耗時。**

測試者記錄了兩個版本的錯誤與互動。Gemini 4 Neon 在 Devin 中執行，兩次測試所用的工具不同。

採集時，作者在 X 個人簡介中自稱是 Devin AI 和 Cognition 的大使。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.webp" width="520" alt="影片 1 · 雙模型遊戲可玩性對比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-51"></a>
### 案例 51: [地下城遊戲原型](https://x.com/loktar00/status/2124956400304398741) (作者 [@loktar00](https://x.com/loktar00))

**比較兩個模型如何實現同一個地牢創意。**

作者展示 GLM-5.4 與 DeepSeek Flash 的執行畫面，並指出原提示詞的釋出位置。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.webp" width="520" alt="影片 1 · 地下城遊戲原型"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-52"></a>
### 案例 52: [停在向日葵上的蜜蜂](https://x.com/loktar00/status/2124931575372509439) (作者 [@loktar00](https://x.com/loktar00))

**用小型自然場景對比兩個模型的輸出。**

作者並排分享 GLM-5.4 和 DeepSeek 在蜜蜂與向日葵任務上的成品。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.webp" width="520" alt="影片 1 · 停在向日葵上的蜜蜂"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-53"></a>
### 案例 53: [Tiger Reef 體素場景](https://x.com/ivanfioravanti/status/2124919049008112119) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**觀察更豐富的體素細節是否伴隨幾何誤差。**

作者將 GLM-5.4 與 DeepSeek 對比，指出 GLM 結果的細節較多，也有區域性幾何錯誤。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.webp" width="520" alt="影片 1 · Tiger Reef 體素場景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-54"></a>
### 案例 54: [魚缸破裂物理模擬](https://x.com/plotarmordev/status/2124896438295638375) (作者 [@plotarmordev](https://x.com/plotarmordev))

**比較模擬效果前，先確認每個網頁能開啟。**

作者稱 GLM-5.4 首次交付的頁面無法載入，Opus 5.5 版本則演示了水位下降。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.webp" width="520" alt="影片 1 · 魚缸破裂物理模擬"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4">播放影片</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-55"></a>
### 案例 55: [迷你飛梭競速遊戲](https://x.com/loktar00/status/2124887319161590107) (作者 [@loktar00](https://x.com/loktar00))

**對比兩個模型如何實現同一個小型競速任務。**

作者在一個影片中並排展示 GLM-5.4 和 DeepSeek Flash 成品。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.webp" width="520" alt="影片 1 · 迷你飛梭競速遊戲"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-56"></a>
### 案例 56: [櫻花街邊籃球場](https://x.com/mhgd3250905/status/2124884267436228885) (作者 [@mhgd3250905](https://x.com/mhgd3250905))

**對比插畫風夜景，並記錄生成耗時。**

作者報告，這個街邊籃球場用 Gemini 4 Neon 生成花了 11 分鐘，用 GLM-5.4 花了約 108 分鐘。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.webp" width="520" alt="影片 1 · 櫻花街邊籃球場"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.webp" width="520" alt="影片 2 · 櫻花街邊籃球場"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-57"></a>
### 案例 57: [三模型鵜鶘騎車動畫](https://x.com/bebuu_ai/status/2124827231025537347) (作者 [@bebuu_ai](https://x.com/bebuu_ai))

**用同一題目對比三個模型的動畫輸出。**

作者展示 GPT-6.2 Astra、GLM-5.4 和 Gemini 4 Neon 製作的騎車鵜鶘畫面。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.webp" width="520" alt="影片 1 · 三模型鵜鶘騎車動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-58"></a>
### 案例 58: [GLM 與 DeepSeek 前端同題對照](https://x.com/ItsmeAjayKV/status/2124801100918448547) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**用已經熟悉的前端模型作為對照基線。**

作者以日常使用的 DeepSeek 為參照，並排釋出前端同題成品。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.webp" width="520" alt="影片 1 · GLM 與 DeepSeek 前端同題對照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-59"></a>
### 案例 59: [單 HTML 檔案的騎車孔雀 SVG](https://x.com/SahilPanhotra/status/2124798575809077306) (作者 [@SahilPanhotra](https://x.com/SahilPanhotra))

**對比羽毛細節、腳踏車幾何和整體構圖。**

作者用單檔案 SVG 挑戰展示 GLM-5.4 的成品與多個對照版本，包括 Opus 5.5 的同題輸出。

相關來源貼文 · [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124781320182374732), [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124773787006840914), [@xingzengji](https://x.com/xingzengji/status/2124793567260639395)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.webp" width="520" alt="影片 1 · 單 HTML 檔案的騎車孔雀 SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.webp" width="520" alt="影片 2 · 單 HTML 檔案的騎車孔雀 SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4">播放影片</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.webp" width="520" alt="影片 3 · 單 HTML 檔案的騎車孔雀 SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-60"></a>
### 案例 60: [Frogger 的跨代玩法對比](https://x.com/ivanfioravanti/status/2124785920683520487) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**用同一個遊戲提示詞比較精靈素材和角色動畫。**

作者用同一提示詞測試 GLM-5.4 和 GLM-5.2，並指出新版的精靈素材與動畫設計變化。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.webp" width="520" alt="影片 1 · Frogger 的跨代玩法對比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-61"></a>
### 案例 61: [Gaussian Splat 雪村場景](https://x.com/loktar00/status/2124775277482086796) (作者 [@loktar00](https://x.com/loktar00))

**比較模型如何表現同一個積雪村莊。**

作者先對照 GLM-5.4 和 DeepSeek Flash，隨後追加 GPT-6.2 Astra 的同題對比。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.webp" width="520" alt="影片 1 · Gaussian Splat 雪村場景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.webp" width="520" alt="影片 2 · Gaussian Splat 雪村場景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-62"></a>
### 案例 62: [在 ZCode 生成雨夜便利店](https://x.com/leo114119/status/2124764112353992929) (作者 [@leo114119](https://x.com/leo114119))

**比較不同推理檔位下溼地反光及光照處理。**

作者釋出了 GLM-5.4 的 High 和 Max 推理檔結果，並對照 GLM-5.3 和 Gemini 4 Hydrogen。

相關來源貼文 · [@leo114119](https://x.com/leo114119/status/2124758230543093796), [@leo114119](https://x.com/leo114119/status/2124755743056535781)

<table>
<tr><td valign="top"><strong>GLM-5.4 vs. GLM-5.3</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.webp" width="520" alt="影片 1 · 在 ZCode 生成雨夜便利店"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4">播放影片</a></td><td valign="top"><strong>GLM-5.4 vs. Gemini 4 Hydrogen</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.webp" width="520" alt="影片 2 · 在 ZCode 生成雨夜便利店"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4">播放影片</a></td></tr>
<tr><td valign="top"><strong>GLM-5.4 Max</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.webp" width="520" alt="影片 3 · 在 ZCode 生成雨夜便利店"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-63"></a>
### 案例 63: [同題一次生成懸浮島和水體](https://x.com/ItsmeAjayKV/status/2124763173526094324) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**比較一次生成時，場景結構是否完整，水體能否自然銜接。**

作者分享了 GLM-5.4 和 Qwen4-max 的結果，並討論了場景結構及與水體的連線。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.webp" width="520" alt="影片 1 · 同題一次生成懸浮島和水體"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-64"></a>
### 案例 64: [四模型 3D 場景質量對比](https://x.com/SPAC89/status/2124760560445030409) (作者 [@SPAC89](https://x.com/SPAC89))

**結合各模型的推理設定一起看畫面。**

作者分享 GLM-5.4、Gemini、Opus 和 Fable 的 3D 對照，並討論最高推理檔的耗時。

相關來源貼文 · [@SPAC89](https://x.com/SPAC89/status/2124828293505409471)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.webp" width="520" alt="影片 1 · 四模型 3D 場景質量對比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.webp" width="520" alt="影片 2 · 四模型 3D 場景質量對比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-65"></a>
### 案例 65: [琉璃機械孔雀開屏動畫](https://x.com/leo114119/status/2124746198141849605) (作者 [@leo114119](https://x.com/leo114119))

**在同一個 SVG 任務裡對比材質表現和等待時間。**

原作者分享 GLM-5.4 和 Gemini 4 Hydrogen 的結果，並說 GLM 的執行花了一個多小時。

相關來源貼文 · [@AnikaCodes](https://x.com/AnikaCodes/status/2124758818349527508), [@leo114119](https://x.com/leo114119/status/2124745667696619877)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.webp" width="520" alt="影片 1 · 琉璃機械孔雀開屏動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.webp" width="520" alt="影片 2 · 琉璃機械孔雀開屏動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-66"></a>
### 案例 66: [太空步動畫的跨版本對照](https://x.com/LatentOperatorX/status/2124757545701269827) (作者 [@LatentOperatorX](https://x.com/LatentOperatorX))

**固定同題設定，比較兩次生成的耗時和費用。**

作者對 GLM-5.3 和 GLM-5.4 使用相同提示詞與設定，併發布了兩份成品。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.webp" width="520" alt="影片 1 · 太空步動畫的跨版本對照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-67"></a>
### 案例 67: [ZCode 騎車鵜鶘與 Gemini 同題](https://x.com/leo114119/status/2124730925233885656) (作者 [@leo114119](https://x.com/leo114119))

**分別比較環境構圖、角色和腳踏車細節。**

作者分享了最初測試、海邊騎行 SVG 以及與 Gemini 4 Hydrogen 的並排對照。

相關來源貼文 · [@leo114119](https://x.com/leo114119/status/2124730278992367846), [@leo114119](https://x.com/leo114119/status/2124723789133213993), [@wanxubo](https://x.com/wanxubo/status/2124731136744260033)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.webp" width="520" alt="影片 1 · ZCode 騎車鵜鶘與 Gemini 同題"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.webp" width="520" alt="影片 2 · ZCode 騎車鵜鶘與 Gemini 同題"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4">播放影片</a></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-03-b549bca4479e.webp" width="520" alt="來源圖片 3 · ZCode 騎車鵜鶘與 Gemini 同題"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-68"></a>
### 案例 68: [GLM-5.3 與 5.4 的騎車鵜鶘動畫](https://x.com/aiislove666/status/2124729233750815033) (作者 [@aiislove666](https://x.com/aiislove666))

**觀察兩個版本如何處理同一個視覺任務。**

作者並排釋出兩個版本的騎車鵜鶘結果。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.webp" width="520" alt="影片 1 · GLM-5.3 與 5.4 的騎車鵜鶘動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-69"></a>
### 案例 69: [教堂、雙螺旋圖書館與渦輪機](https://x.com/dragono64v/status/2124488983451410486) (作者 [@dragono64v](https://x.com/dragono64v))

**對比建築和機械模型在幾何結構上的表現。**

兩條帖文共享一個預覽版與 GPT-6 Astra 的演示，對比三道任務的結構與光照差異。

相關來源貼文 · [@NFT_Chen](https://x.com/NFT_Chen/status/2124479514080399700)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.webp" width="520" alt="影片 1 · 教堂、雙螺旋圖書館與渦輪機"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-70"></a>
### 案例 70: [檸檬樹下彈鋼琴的 SVG 動畫](https://x.com/xiax0603/status/2124413596696535508) (作者 [@xiax0603](https://x.com/xiax0603))

**用同一題目比較平面插畫和立體場景。**

帖文展示 GLM-5.4 預覽版與 Gemini 4 Neon 如何用不同的光照和空間縱深表現同一鋼琴場景。

相關來源貼文 · [@leo114119](https://x.com/leo114119/status/2124402515877982464), [@leo114119](https://x.com/leo114119/status/2124391456987288009)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.webp" width="520" alt="影片 1 · 檸檬樹下彈鋼琴的 SVG 動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.webp" width="520" alt="影片 2 · 檸檬樹下彈鋼琴的 SVG 動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4">播放影片</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.webp" width="520" alt="影片 3 · 檸檬樹下彈鋼琴的 SVG 動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-71"></a>
### 案例 71: [澳洲袋鼠騎車 SVG](https://x.com/leo114119/status/2124409905046261784) (作者 [@leo114119](https://x.com/leo114119))

**比較兩代 GLM 模型如何完成騎車動畫。**

作者將 GLM-5.4 預覽版結果與 GLM-5.3 對比。另一篇帖子註明了原作者。

相關來源貼文 · [@ItsmeAjayKV](https://x.com/ItsmeAjayKV/status/2124447380158509143)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.webp" width="520" alt="影片 1 · 澳洲袋鼠騎車 SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-72"></a>
### 案例 72: [月球風力發電機動畫](https://x.com/leo114119/status/2124407526037078461) (作者 [@leo114119](https://x.com/leo114119))

**檢驗生成的設計是否考慮了任務的物理前提。**

與 Gemini 4 Neon 的預覽版對照提到了月球無風這個約束條件。

相關來源貼文 · [@leo114119](https://x.com/leo114119/status/2124391946756231313)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.webp" width="520" alt="影片 1 · 月球風力發電機動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4">播放影片</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.webp" width="520" alt="影片 2 · 月球風力發電機動畫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4">播放影片</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-73"></a>
### 案例 73: [室內賽道同題對比](https://x.com/loktar00/status/2125386096213446760) (作者 [@loktar00](https://x.com/loktar00))

**比較賽道佈局、燈光和場景構圖。**

作者在同一帖中展示 GLM-5.4 與 DeepSeek 的賽道畫面。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.webp" width="520" alt="影片 1 · 室內賽道同題對比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-74"></a>
### 案例 74: [夜景裡的發光蘑菇](https://x.com/filicroval/status/2125346218565914723) (作者 [@filicroval](https://x.com/filicroval))

**用相同提示詞對照兩種模型的弱光場景。**

作者表示，在這次測試裡，GLM-5.4 和 Opus 5.5 的成品觀感接近。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.webp" width="520" alt="影片 1 · 夜景裡的發光蘑菇"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-75"></a>
### 案例 75: [含失敗基線的三模型場景對照](https://x.com/loktar00/status/2124968349020930400) (作者 [@loktar00](https://x.com/loktar00))

**比較能生成成品的模型時，同時記錄未成功的測試。**

初始 Inkling Mini 未能交付可用結果後，作者展示了 GLM-5.4、DeepSeek Flash 和 GPT-6.2 Astra 的畫面。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.webp" width="520" alt="影片 1 · 含失敗基線的三模型場景對照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-76"></a>
### 案例 76: [水上飛機渲染對照](https://x.com/Mr_Salio/status/2124792127422959781) (作者 [@Mr_Salio](https://x.com/Mr_Salio))

**比較水體、機身造型和鏡頭取景。**

原帖在同一個影片中展示 GLM-5.4 與 Gemini 4 Neon 兩個版本。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.webp" width="520" alt="影片 1 · 水上飛機渲染對照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-78"></a>
### 案例 78: [Terminal-Bench 4.0 模型對比](https://x.com/gosrum/status/2125929544439713793) (作者 [@gosrum](https://x.com/gosrum))

**對照不同代模型在終端任務中的得分。**

評測者釋出兩張 Terminal-Bench 4.0 圖表，並報告這次 GLM-5.4 的分數高於 GLM-5.3。各模型的測試配置有所不同。費用圖採用上一代 GLM 的價格作估算。

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-01-85bbd5ef21a3.jpg" width="520" alt="來源圖片 1 · Terminal-Bench 4.0 模型對比"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-02-45920d7a004c.jpg" width="520" alt="來源圖片 2 · Terminal-Bench 4.0 模型對比"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-26

---

<a id="case-79"></a>
### 案例 79: [KernelBench-CUDA 三項最佳化測試](https://x.com/elliotarledge/status/2126014403237830883) (作者 [@elliotarledge](https://x.com/elliotarledge))

**同時檢查結果正確性和最佳化隨時間的變化。**

作者報告，GLM-5.4 在 RTX PRO 6000 上透過全部三項 CUDA 任務，GLM-5.3 則透過一項。圖表記錄解碼、融合 MoE 和稀疏注意力的進展，並與其他模型的結果對照。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-79-01-f8758415bb2f.jpg" width="520" alt="來源圖片 1 · KernelBench-CUDA 三項最佳化測試">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-80"></a>
### 案例 80: [KernelBench-Mega 最佳化軌跡](https://x.com/elliotarledge/status/2126014667281793521) (作者 [@elliotarledge](https://x.com/elliotarledge))

**記錄首次得分耗時和最終加速比。**

作者稱 GLM-5.4 在首次得分前花了超過五小時做原型，整輪約 14 小時後達到 24.5 倍加速。圖表同時列出其他三個模型的對照結果。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-80-01-33e87e439438.jpg" width="520" alt="來源圖片 1 · KernelBench-Mega 最佳化軌跡">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-81"></a>
### 案例 81: [雪景溫室微縮場景比較](https://x.com/ItsmeAjayKV/status/2126653175168176234) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**在同一個 3D 任務中比較場景細節和輸出 token 數量。**

作者讓 GLM-5.4 和 DeepSeek V4.1 Flash 1017 在沒有視覺輸入的情況下建造園藝小屋和玻璃溫室。作者較喜歡這次 DeepSeek 的積雪與溫室效果，並回報 GLM-5.4 輸出 81,945 個 token，DeepSeek 輸出 184,139 個。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.jpg" width="520" alt="影片 1 · 雪景溫室微縮場景比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-28

---

<a id="case-83"></a>
### 案例 83: [兩款模型的像素風微縮場景比較](https://x.com/ItsmeAjayKV/status/2126896181951291868) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**在同一個 3D 任務中比較場景配置與操作方式。**

作者比較了 GLM-5.4 與 DeepSeek V4.1 Flash 1017 製作 3D 像素風微縮場景的結果。測試未使用視覺輸入、代理執行框架或工具呼叫，允許重試以修正執行階段錯誤。作者回報兩者的 token 用量相近，較喜歡 GLM-5.4 的空間配置、場景細節和操作設計。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.jpg" width="520" alt="影片 1 · 兩款模型的像素風微縮場景比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-29

---

<a id="case-84"></a>
### 案例 84: [四款模型的工廠模擬評測](https://x.com/AlicanKiraz0/status/2127096004721696994) (作者 [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**用離線 HTML 模擬評估工作排程與機器人協作。**

作者要求四款模型在單一離線 HTML 檔案中實作 60 秒的工廠模擬，包含 6 台機器、2 台自主搬運機器人及 24 個工作。依作者的評分，GLM-5.4 得 86/100，Gemini 4 Neon 得 92 分，GPT-6.2 Sol 得 90 分，DeepSeek V4.1 Flash 1017 得 85 分。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.jpg" width="520" alt="影片 1 · 四款模型的工廠模擬評測"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4">播放影片</a>

Type: Benchmark | Date: 2026-11-29

---

<a id="case-85"></a>
### 案例 85: [像素風山坡神社比較](https://x.com/ItsmeAjayKV/status/2127265388920799315) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**在同一個 3D 任務中比較像素風細節和夜間照明。**

作者比較 GLM-5.4 與 DeepSeek V4.1 Flash 1017 在同一項任務的成果，要求兩者結合像素藝術與 3D 微縮場景。作者較喜歡 GLM-5.4 的整體場景與 DeepSeek 的夜間照明，並回報 GLM-5.4 使用 101,916 個 token，DeepSeek 使用 206,686 個。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.jpg" width="520" alt="影片 1 · 像素風山坡神社比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4">播放影片</a>

Type: Evaluation | Date: 2026-11-30

---

<a id="case-86"></a>
### 案例 86: [Ascend 910C 訓練最佳化評測](https://x.com/purshow04/status/2127461327383958006) (作者 [@purshow04](https://x.com/purshow04))

**衡量代理最佳化訓練時的加速效果與模型 FLOPs 使用率。**

ResearchBoost 團隊在 8 個 Ascend 910C 加速器上測試代理如何最佳化 LLaVA-1.5-7B 的 BF16 訓練。在 10 小時的比較中，GLM-5.4 的模型 FLOPs 使用率（MFU）為 51.9%，Gemini 4 Neon 為 56.5%。團隊另以 ascend-opt 測試，回報 GLM-5.4 達到 59.25% MFU，相較基準加速 6.84 倍。

相關來源貼文 · [@XuHuang1031](https://x.com/XuHuang1031/status/2127410116060402098)

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-01-e1f86fd40d9a.jpg" width="520" alt="來源圖片 1 · Ascend 910C 訓練最佳化評測"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-02-36aa506b0542.jpg" width="520" alt="來源圖片 2 · Ascend 910C 訓練最佳化評測"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-03-6717ba38d4f9.jpg" width="520" alt="來源圖片 3 · Ascend 910C 訓練最佳化評測"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-04-b0fc64d06a32.jpg" width="520" alt="來源圖片 4 · Ascend 910C 訓練最佳化評測"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-05-acc0cd7415e2.jpg" width="520" alt="來源圖片 5 · Ascend 910C 訓練最佳化評測"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-06-3ab6561f52d0.jpg" width="520" alt="來源圖片 6 · Ascend 910C 訓練最佳化評測"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-30

---

<a id="case-88"></a>
### 案例 88: [Qoder 山路甩尾比較](https://x.com/sashikantsingh_/status/2127606233133883691) (作者 [@sashikantsingh_](https://x.com/sashikantsingh_))

**記錄生成時間，並檢查車輛和地形細節。**

創作者在 Qoder 使用相同提示。Step 5 花了 19 分鐘，GLM-5.4 花了 28 分鐘。創作者偏好 Step 5 的車輛細節，也留意到 GLM-5.4 的輪胎煙霧和山坡紋理。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.jpg" width="520" alt="影片 1 · Qoder 山路甩尾比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.mp4">播放影片</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-89"></a>
### 案例 89: [彈珠與骨牌連鎖反應](https://x.com/mikenevermiss/status/2127653511156342824) (作者 [@mikenevermiss](https://x.com/mikenevermiss))

**評估物體運動時，檢查重力和碰撞。**

創作者給 Step 5 和 GLM-5.4 同一項任務。GLM-5.4 生成的彈珠浮離斜坡，骨牌滑動且彼此穿透。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.jpg" width="520" alt="影片 1 · 彈珠與骨牌連鎖反應"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.mp4">播放影片</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-90"></a>
### 案例 90: [開放世界懸掛式滑翔翼遊戲](https://x.com/Mr_Buzzoni/status/2127722538943840301) (作者 [@Mr_Buzzoni](https://x.com/Mr_Buzzoni))

**分別測試兩個版本的飛行操作和地標探索。**

創作者要求兩款模型完成相同的單檔 Three.js 遊戲。GLM-5.4 花了 15 分鐘，Step 5 花了 19 分鐘，後者首次試跑即成功。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.jpg" width="520" alt="影片 1 · 開放世界懸掛式滑翔翼遊戲"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.mp4">播放影片</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-91"></a>
### 案例 91: [海島潟湖微縮場景對照](https://x.com/ItsmeAjayKV/status/2127943011049095610) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**檢查地貌是否符合要求，並記下輸出的 token 數。**

兩款模型各生成一次，未使用視覺輸入、工具呼叫或代理框架。GLM-5.4 把島放在岸邊並輸出 84,038 個 token。Step 5 輸出 35,074 個。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.jpg" width="520" alt="影片 1 · 海島潟湖微縮場景對照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.mp4">播放影片</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-92"></a>
### 案例 92: [兩代 GLM 的滑雪遊戲對比](https://x.com/Intelligence_ai/status/2128012416877199705) (作者 [@Intelligence_ai](https://x.com/Intelligence_ai))

**檢查人物是否完整，並確認路標指向。**

DesignArena 讓 GLM-5.4 和 GLM-5.3 執行相同任務。GLM-5.4 畫出完整的滑雪者，但路標方向相反。耗時和費用分別是 GLM-5.3 的 1.2 倍與 1.3 倍。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.jpg" width="520" alt="影片 1 · 兩代 GLM 的滑雪遊戲對比"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.mp4">播放影片</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-93"></a>
### 案例 93: [單次生成 3D 獵豹對照](https://x.com/AIMind_Ai/status/2128012653297651752) (作者 [@AIMind_Ai](https://x.com/AIMind_Ai))

**確認動畫中的各個身體部位保持連接。**

在相同任務中，Step 5 大約兩分鐘生成奔跑的獵豹。GLM-5.4 花了 14 分鐘，獵豹的頭脫離身體，腿部下垂。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.jpg" width="520" alt="影片 1 · 單次生成 3D 獵豹對照"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.mp4">播放影片</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-95"></a>
### 案例 95: [Three.js 河中鱷魚場景](https://x.com/LatentOperatorX/status/2128088963038789942) (作者 [@LatentOperatorX](https://x.com/LatentOperatorX))

**比較模型版本時，記下代理執行環境。**

創作者在高推理設定下執行同一項任務。Pi 上的 GLM-5.4 用了 28 分 17 秒，花費 1.64 美元。OpenCode 上的 GLM-5.3 用了 57 分 02 秒，花費 3.75 美元。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.jpg" width="520" alt="影片 1 · Three.js 河中鱷魚場景"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.mp4">播放影片</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-96"></a>
### 案例 96: [Code Arena WebDev 分數](https://x.com/arena/status/2128166903113978057) (作者 [@arena](https://x.com/arena))

**在同一份排行榜快照中比較版本。**

Arena 公布 GLM-5.4（Max）為 1,692 分，GLM-5.3（Max）為 1,623 分。兩者的每項任務成本中位數都是 1.41 美元。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-96-01-8a1c8bb69441.png" width="520" alt="來源圖片 1 · Code Arena WebDev 分數">

Type: Benchmark | Date: 2026-12-02

---

<a id="related-repositories"></a>
## 相關儲存庫

- [探索官方 ZCode 儲存庫](https://github.com/zai-org/ZCode) · Z.ai 的開源編碼工作區，包含桌面、瀏覽器和終端介面。

<a id="acknowledge"></a>
## 🙏 致謝

感謝發布此處收集的實驗的創作者和社群。

[@ItsmeAjayKV](https://x.com/ItsmeAjayKV), [@NFT_Chen](https://x.com/NFT_Chen), [@ivanfioravanti](https://x.com/ivanfioravanti), [@heRiverYY](https://x.com/heRiverYY), [@leo114119](https://x.com/leo114119), [@cfenghub](https://x.com/cfenghub), [@superalesha](https://x.com/superalesha), [@kepochnik](https://x.com/kepochnik), [@dragono64v](https://x.com/dragono64v), [@Mr_Salio](https://x.com/Mr_Salio), [@qwjcool](https://x.com/qwjcool), [@niklaslenz_ai](https://x.com/niklaslenz_ai), [@nemumusitocha](https://x.com/nemumusitocha), [@Kmno4Z62942](https://x.com/Kmno4Z62942), [@RezAIT00](https://x.com/RezAIT00), [@mikeluan123](https://x.com/mikeluan123), [@loktar00](https://x.com/loktar00), [@kiteciyuan48037](https://x.com/kiteciyuan48037), [@j4kcdq](https://x.com/j4kcdq), [@xiangning0](https://x.com/xiangning0), [@louszbd](https://x.com/louszbd), [@bijanbowen](https://x.com/bijanbowen), [@izag82161](https://x.com/izag82161), [@askalphaxiv](https://x.com/askalphaxiv), [@gmi_cloud](https://x.com/gmi_cloud), [@AlicanKiraz0](https://x.com/AlicanKiraz0), [@filicroval](https://x.com/filicroval), [@sfxnz](https://x.com/sfxnz), [@notjazii](https://x.com/notjazii), [@simonw](https://x.com/simonw), [@JustinGorya](https://x.com/JustinGorya), [@plotarmordev](https://x.com/plotarmordev), [@mhgd3250905](https://x.com/mhgd3250905), [@bebuu_ai](https://x.com/bebuu_ai), [@SahilPanhotra](https://x.com/SahilPanhotra), [@SPAC89](https://x.com/SPAC89), [@LatentOperatorX](https://x.com/LatentOperatorX), [@aiislove666](https://x.com/aiislove666), [@xiax0603](https://x.com/xiax0603), [@gosrum](https://x.com/gosrum), [@elliotarledge](https://x.com/elliotarledge), [@purshow04](https://x.com/purshow04), [@sashikantsingh_](https://x.com/sashikantsingh_), [@mikenevermiss](https://x.com/mikenevermiss), [@Mr_Buzzoni](https://x.com/Mr_Buzzoni), [@Intelligence_ai](https://x.com/Intelligence_ai), [@AIMind_Ai](https://x.com/AIMind_Ai), [@arena](https://x.com/arena)

如果案例需要信用更正或刪除，請使用其來源連結開啟問題。
