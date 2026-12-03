<div align="center">

<a href="https://www.zhipuai.cn/zh/news/164?utm_source=github&utm_medium=banner&utm_campaign=awesome-glm-5-4-use-cases&utm_content=readme_banner"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/banner/glm-5-4-use-cases-banner.png" alt="GLM-5.4 の活用事例集" width="760"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE) [![ZCode で GLM-5.4 を試す](https://img.shields.io/badge/ZCode_%E3%81%A7_GLM--5.4_%E3%82%92%E8%A9%A6%E3%81%99-2563EB)](https://zcode.z.ai/en?utm_source=github&utm_medium=badge&utm_campaign=awesome-glm-5-4-use-cases&utm_content=model_try)

[![English](https://img.shields.io/badge/English-111111)](README.md) [![Español](https://img.shields.io/badge/Espa%C3%B1ol-ffb703)](README_es.md) [![Português](https://img.shields.io/badge/Portugu%C3%AAs-2a9d8f)](README_pt.md) [![日本語](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-52b788)](README_ja.md) [![한국어](https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-4ea8de)](README_ko.md) [![Deutsch](https://img.shields.io/badge/Deutsch-f4a261)](README_de.md) [![Français](https://img.shields.io/badge/Fran%C3%A7ais-e76f51)](README_fr.md) [![Türkçe](https://img.shields.io/badge/T%C3%BCrk%C3%A7e-d62828)](README_tr.md) [![繁體中文](https://img.shields.io/badge/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-8338ec)](README_zh-TW.md) [![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-ef476f)](README_zh-CN.md) [![Русский](https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-577590)](README_ru.md)

</div>

## 🍌 はじめに

クリエイティブなコーディング、インタラクティブなデモ、モデルの評価を検討する開発者向けの GLM-5.4 ユースケースの厳選されたコレクション。

タスクごとにプロジェクトを参照し、元の投稿に従ってコンテキストを確認し、比較を使用して次の実験を選択します。

## 📊 概要

- **GLM-5.4ケース厳選96選** · 57 のモデルの比較と、3D シーン、アニメーション、ゲームのプロトタイプ、サイクリングの課題と研究のカバレッジが含まれます。
- 各エントリには、ソース投稿、投稿アカウント、日付、実用的なポイント、および視覚的証拠が含まれます。

> [!NOTE]
> 結果と実行時間は、作成者自身のテストに基づいています。作成者が別のツールまたはプレビュー ビルドを使用した場合、エントリはそのコンテキストを識別します。

<a id="quick-start"></a>
## ⚡ クイックスタート

[ZCode で GLM-5.4 を試す](https://zcode.z.ai/en?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-glm-5-4-use-cases&utm_content=browser_try). ZCode の GLM Coding Plan でサインインし、GLM-5.4 を選択して、このコレクションからタスクを開始します。実行を比較するには、プロンプト、ツール、推論設定、経過時間を記録します。

## 📑 目次

| 事例 | カテゴリ | 内容 | 種類 |
| --- | --- | --- | --- |
| [昼夜制御付きパインキャビン](#case-1) | 3D・アニメーション・動画 | インタラクティブな照明と天気を使用して小さなシーンを生成します。 | Demo |
| [オーストラリアのアウトバックのジオラマ](#case-2) | 3D・アニメーション・動画 | 動物のアニメーションと夕日の照明を使用して、風景の基本的なレイアウトを作成します。 | Demo |
| [Blender の月面ミッションのアニメーション](#case-3) | 3D・アニメーション・動画 | コード駆動のアニメーションが月面ミッションをどのように演出するかをご覧ください。 | Demo |
| [龍の視点から見た飛行塔](#case-4) | 3D・アニメーション・動画 | 指示されたカメラ視点の周囲にシーンを生成します。 | Demo |
| [機械式時計の3Dモデル](#case-5) | 3D・アニメーション・動画 | 2 番目のモデルをテストする前に、生成された機械オブジェクトを検査します。 | Demo |
| [昼も夜もジャカランダの木のある家の周り](#case-6) | 3D・アニメーション・動画 | 光が変化してもシーンの一貫性が保たれているかどうかを確認します。 | Demo |
| [未完成の 3D ロケット打ち上げ](#case-7) | 3D・アニメーション・動画 | 複雑な 3D 生成タスクに制限時間を設定します。 | Limit |
| [浮遊ボクセルタワー](#case-8) | 3D・アニメーション・動画 | マルチオブジェクトボクセルシーンの多様性を検査します。 | Demo |
| [ビート同期したパーティクルアニメーション](#case-9) | 3D・アニメーション・動画 | 生成されたアニメーションがパフォーマンス目標を満たしているかどうかを確認します。 | Limit |
| [ワイヤーフレーム切り替えのある灯台](#case-10) | 3D・アニメーション・動画 | 生成された Three.js シーンで視聴者に照明コントロールとワイヤーフレームの切り替えを提供します。 | Demo |
| [生の WebGL2 のフォトン トレーシング レンダラー](#case-11) | 3D・アニメーション・動画 | 外部ライブラリを使用しないグラフィック実装を依頼してください。 | Demo |
| [宇宙から地球への飛行](#case-12) | 3D・アニメーション・動画 | 惑星に向かって連続的に移動するカメラを備えたプロトタイプを作成します。 | Demo |
| [雨のコンビニデモ](#case-13) | 3D・アニメーション・動画 | 都市の短いシーンで雨、照明、色を調べます。 | Demo |
| [日本旅行ポップアップブック](#case-14) | 3D・アニメーション・動画 | ページをめくる動作を紙のジオラマに組み込みます。 | Demo |
| [インタラクティブな 3D バードウォッチング](#case-15) | 3D・アニメーション・動画 | 数学的ジオメトリとシェーダーを使用して、野生動物のクローズアップ 3D シーンを作成します。 | Demo |
| [海岸道路上の ASCII アニメーション](#case-16) | 3D・アニメーション・動画 | 長い世代を開始する前に、モデルがタイプミスをどのように解釈するかを確認してください。 | Limit |
| [Terra Cubus ボクセル惑星](#case-17) | 3D・アニメーション・動画 | 6 つの異なる環境を 1 つのインタラクティブなシーンに収めます。 | Demo |
| [城参考画像リトライ](#case-18) | 3D・アニメーション・動画 | 結果を判断する前に、参照画像が読み取られたことを確認してください。 | Limit |
| [ボクセルシーンで夜に乗る死神](#case-19) | 3D・アニメーション・動画 | サウンドとモーションを備えた様式化されたボクセル シーンを生成します。 | Demo |
| [単一ファイルの Li River と FPS プロトタイプ](#case-20) | 3D・アニメーション・動画 | インタラクティブなプロトタイプを共有可能な HTML ファイルとしてパッケージ化します。 | Demo |
| [東京の街並みをデジタルで再現](#case-21) | 3D・アニメーション・動画 | 都市のシーンのレイアウト、照明、奥行きを確認します。 | Demo |
| [パリの街路再建](#case-22) | 3D・アニメーション・動画 | 生成された都市シーンが目的の都市として認識できるかどうかを確認します。 | Demo |
| [Hello! Hello! ミュージックビデオアニメーション](#case-23) | 3D・アニメーション・動画 | ビジュアルと音楽をビデオ ワークフローの別個の部分として調整します。 | Demo |
| [雪景色の生成に失敗しました](#case-24) | 3D・アニメーション・動画 | フォローアップ メッセージを送信すると、モデルの最初の試行でエラーが解決されるかどうかを確認します。 | Limit |
| [赤い鳥居が連なる山頂の神社](#case-77) | 3D・アニメーション・動画 | 単一のプロンプトからインタラクティブな上昇のプロトタイプを作成します。 | Demo |
| [Blenderを使ったガラス製キーボードの制作](#case-82) | 3D・アニメーション・動画 | 複雑な3D制作を複数のモデルエージェントで計画する。 | Demo |
| [粘土風の海岸ジオラマ](#case-87) | 3D・アニメーション・動画 | ワンショットの3Dシーンにコマ撮り風の質感を加える。 | Demo |
| [ボクセルで作った塔の庭園](#case-94) | 3D・アニメーション・動画 | 長い生成の後にもシーンの細部を確認する。 | Demo |
| [ペリカンの簡単なサイクリングテスト](#case-25) | 自転車の描画テスト | 小さな視覚的なタスクを使用して、最初の結果を検査します。 | Demo |
| [ペリカンのアニメーションで後ろ向きにペダリングする](#case-26) | 自転車の描画テスト | アニメーション内の周期的な動きの方向を検査します。 | Limit |
| [4 回の反復を経て自転車に乗るペリカン](#case-27) | 自転車の描画テスト | 繰り返し生成が配信までの時間にどのような影響を与えるかを追跡します。 | Demo |
| [中国東北部から南極までサイクリングするペリカン](#case-28) | 自転車の描画テスト | キャラクターがルートに沿って進むにつれて、いくつかのユーザー インターフェイス インジケーターをまとめて更新します。 | Demo |
| [Brickworld ゲームプロトタイプ](#case-29) | ゲームの試作 | 明確なフィニッシュラインを持つショートゲームを作成します。 | Demo |
| [ボウリングホラーゲーム](#case-30) | ゲームの試作 | Blender と Godot を使用してゲームのプロトタイプを作成します。 | Demo |
| [宅配便ライダー ゲーム プロトタイプ](#case-31) | ゲームの試作 | ゲームプレイ中にカメラの視点を変更してみてください。 | Demo |
| [コード生成された獅子舞ゲーム](#case-32) | ゲームの試作 | コードで生成されたアートとサウンドを使用して 3D ゲームを構築します。 | Demo |
| [夜明けのトレイル ランニング ビデオ ゲーム](#case-33) | ゲームの試作 | トレイルランニング ゲームの外観と動きをプロトタイプ化します。 | Demo |
| [未完成のボクセル サンドボックス プロトタイプ](#case-34) | ゲームの試作 | ビルドが早期に停止した場合は、中間映像を確認します。 | Limit |
| [研究論文を説明する 2 分間のビデオ](#case-35) | 業務と研究 | 研究論文を短い説明ビデオに要約します。 | Integration |
| [クリスマスパークのアイスリンク](#case-36) | モデル比較 | モデルが単一のリクエストからビジーなアイソメトリック シーンを生成する方法を比較します。 | Evaluation |
| [3D モデリングの品質と実行時間](#case-37) | モデル比較 | ビジュアル品質と経過時間を一緒に比較します。 | Evaluation |
| [貨物船転覆シミュレーション](#case-38) | モデル比較 | さまざまなランダム シードの下で、波、船への浸水、衝突を評価します。 | Benchmark |
| [竹林とパンダのジオラマ](#case-39) | モデル比較 | 同じプロンプトを使用して、霧、地形の傾斜、オブジェクトの可視性を比較します。 | Evaluation |
| [日本の村の桜](#case-40) | モデル比較 | 同じアイソメトリック構図の 2 つの解釈を比較します。 | Evaluation |
| [自転車に乗るペリカンとOpus 5.5の比較](#case-41) | モデル比較 | 2 つのモデルが同じプロンプトを受け取った場合の 2 つのモデルの生成コストを追跡します。 | Evaluation |
| [コンセプトカーモデリングチャレンジ](#case-42) | モデル比較 | 同じ概要で雰囲気と世界構築を比較します。 | Evaluation |
| [同じプロンプト上の HungerG と GLM](#case-43) | モデル比較 | 各モデルが提供する最高の推論設定での経過時間と消費されたトークンの数を比較します。 | Evaluation |
| [Winterlicht クリスマスジオラマ](#case-44) | モデル比較 | ビジュアルを比較するときは、フォローアップの修正と遅延を考慮してください。 | Evaluation |
| [ロケット動力のテスラ SVG](#case-45) | モデル比較 | 被写界深度、ロケット排気、構図を比較します。 | Evaluation |
| [同じプロンプトによる水のレンダリングの比較](#case-46) | モデル比較 | 1つのリクエストから生成されたマテリアルと水面の反射を比較します。 | Evaluation |
| [4 つの GLM バージョンで自転車に乗るペリカン](#case-47) | モデル比較 | 同じ描画チャレンジを使用して、リリース間の変更を見つけます。 | Evaluation |
| [ZCodeで作成した図面集](#case-48) | モデル比較 | 経過時間とトークンの使用状況を追跡しながら、さまざまなオブジェクトの描画を比較します。 | Evaluation |
| [ガラスをひっくり返すボクセル猫](#case-49) | モデル比較 | モデルの世代間で同じシーンを使用してモーションを評価します。 | Evaluation |
| [2 つのモデルにわたるゲームのプレイアビリティ](#case-50) | モデル比較 | ゲームの各バージョンをプレイし、オブジェクトがどのように動作するかをテストし、各ビルドの生成にかかる時間を比較します。 | Evaluation |
| [ダンジョンゲームのプロトタイプ](#case-51) | モデル比較 | 同じダンジョンコンセプトの 2 つのモデルを比較します。 | Evaluation |
| [ヒマワリにとまるミツバチ](#case-52) | モデル比較 | 小さな自然のシーンで 2 つのモデルの出力を比較します。 | Evaluation |
| [Tiger Reef ボクセル シーン](#case-53) | モデル比較 | ボクセルの詳細と幾何学的精度のバランスをとります。 | Evaluation |
| [壊れた水槽のシミュレーション](#case-54) | モデル比較 | シミュレートされたモーションを比較する前に、生成された各シミュレーション ページが開くことを確認します。 | Limit |
| [ミニチュアの未来的なレーシング ゲームのプロトタイプ](#case-55) | モデル比較 | 2 つのモデルが小規模なレーシング ゲームをどのように演出するかを比較します。 | Evaluation |
| [桜のバスケットボールコート](#case-56) | モデル比較 | イラストの夜景を比較し、その構築時間を記録します。 | Evaluation |
| [3 つのモデルによるアニメーションで自転車に乗るペリカン](#case-57) | モデル比較 | 1 つのブリーフで 3 つのモデルからのアニメーション出力を比較します。 | Evaluation |
| [GLM と DeepSeek フロントエンドの比較](#case-58) | モデル比較 | 新しいモデルを確立されたフロントエンドのベースラインと比較します。 | Evaluation |
| [単一の HTML ファイルで自転車に乗るクジャク](#case-59) | モデル比較 | 羽根のディテール、自転車の形状、視覚的な構成を比較します。 | Evaluation |
| [2 つの GLM バージョンにわたるゲーム Frogger](#case-60) | モデル比較 | 同じゲームプレイ プロンプトから生成されたキャラクター スプライトとアニメーションを比較します。 | Evaluation |
| [Gaussian Splat でレンダリングされた雪の村](#case-61) | モデル比較 | 同じ雪に覆われた村の視覚的な扱いを比較してください。 | Evaluation |
| [ZCodeの雨のコンビニ](#case-62) | モデル比較 | さまざまな設定で濡れた表面の反射と照明を比較します。 | Evaluation |
| [ひとつのリクエストから生まれる浮島と水](#case-63) | モデル比較 | モデルが 1 つの要求に対して構造を完成し、自然に水を接続するかどうかを比較します。 | Evaluation |
| [4 つのモデルにわたる 3D シーンの品質](#case-64) | モデル比較 | レンダリングされたシーンを、各モデルで使用される推論設定とともに評価します。 | Evaluation |
| [ガラスの機械的な孔雀のアニメーション](#case-65) | モデル比較 | 同じ SVG タスクでマテリアルのレンダリングとランタイムを比較します。 | Evaluation |
| [2 つの GLM バージョンによるムーンウォーク ダンスのアニメーション](#case-66) | モデル比較 | タスク設定を同じにして、経過時間と生成コストを比較します。 | Evaluation |
| [ZCodeで自転車に乗るペリカンとGeminiの比較](#case-67) | モデル比較 | 環境構成をキャラクターや自転車の詳細と比較します。 | Evaluation |
| [GLM-5.3と5.4で自転車に乗るペリカン](#case-68) | モデル比較 | 2 つのリリースが同じビジュアル テストにどのように取り組んでいるかをご覧ください。 | Evaluation |
| [大聖堂、二重らせん図書館、タービン](#case-69) | モデル比較 | 建築および機械の主題全体でジオメトリを比較します。 | Evaluation |
| [レモンの木の下でのSVGピアノアニメーション](#case-70) | モデル比較 | 1 つの概要で平面的なイラストと立体的なステージングを比較します。 | Evaluation |
| [自転車に乗るオーストラリアのカンガルーの SVG](#case-71) | モデル比較 | 自転車に乗っているキャラクターのアニメーションで 2 つの GLM モデル バージョンを比較します。 | Evaluation |
| [月風力タービンのアニメーション](#case-72) | モデル比較 | 生成された設計がその物理的な前提に対処しているかどうかを確認します。 | Evaluation |
| [屋内競馬場の比較](#case-73) | モデル比較 | トラックのレイアウト、環境照明、シーンの構成を比較します。 | Evaluation |
| [夜に光るキノコ](#case-74) | モデル比較 | 同じプロンプトを使用して、夜間のシーンで 2 つのモデルを比較します。 | Evaluation |
| [ベースラインが失敗した 3 つのモデルのシーン](#case-75) | モデル比較 | 目に見える比較とともに使用可能な結果を生成しなかったドキュメント モデルの実行。 | Evaluation |
| [水上飛行機のレンダリング比較](#case-76) | モデル比較 | 生成されたシーンで水、航空機の形状、フレーミングを比較します。 | Evaluation |
| [Terminal-Bench 4.0 モデル比較](#case-78) | モデル比較 | 世代の異なるモデルがターミナル上の課題で得たスコアを比較します。 | Benchmark |
| [3 つのタスクにわたる KernelBench-CUDA の最適化](#case-79) | モデル比較 | 正確さと、最適化が時間の経過とともにどのように進行するかを比較します。 | Benchmark |
| [KernelBench-Mega最適化の軌跡](#case-80) | モデル比較 | 初回のスコア計測までの時間と、最終的な高速化倍率を比較します。 | Benchmark |
| [雪の温室を描くジオラマの比較](#case-81) | モデル比較 | 同じ3D課題で、シーンの細部と出力トークン数を比べる。 | Evaluation |
| [2モデルで作ったピクセルアートのジオラマ](#case-83) | モデル比較 | 同じ3D課題で、シーンの配置と操作性を比べる。 | Evaluation |
| [4モデルによる工場シミュレーションのベンチマーク](#case-84) | モデル比較 | オフラインのHTMLシミュレーションで、作業の割り当てとロボット同士の連携を評価する。 | Benchmark |
| [ピクセルアートで描いた丘の神社の比較](#case-85) | モデル比較 | 同じ3D課題で、ピクセルアートの細部と夜間照明を比べる。 | Evaluation |
| [Ascend 910Cでの学習最適化ベンチマーク](#case-86) | モデル比較 | エージェントが学習を最適化する際の高速化率とモデルのFLOPs利用率を計測する。 | Benchmark |
| [Qoderで山道のドリフトを比較](#case-88) | モデル比較 | 所要時間を測り、車体や地形の細部も確認する。 | Evaluation |
| [ビー玉とドミノの連鎖反応](#case-89) | モデル比較 | 動きの再現では重力と衝突を確認する。 | Evaluation |
| [オープンワールドのハンググライダーゲーム](#case-90) | モデル比較 | 両方の飛行操作と名所探索を試す。 | Evaluation |
| [島のラグーンを再現するジオラマ](#case-91) | モデル比較 | 地形が指示どおりか確認し、出力トークン数を記録する。 | Evaluation |
| [新旧GLMでスキーゲームを比較](#case-92) | モデル比較 | 人物の描画と標識の向きを確認する。 | Evaluation |
| [ワンショットで作る3Dチーター](#case-93) | モデル比較 | 動物の動きで各部位がつながっているか確認する。 | Evaluation |
| [Three.jsで作る川のワニ](#case-95) | モデル比較 | モデルの世代比較では実行環境を記録する。 | Evaluation |
| [Code Arena WebDevの得点](#case-96) | モデル比較 | 同じ時点のランキングでモデルの世代を比較する。 | Benchmark |

| 項目 | 内容 |
| --- | --- |
| [関連リポジトリ](#related-repositories) | 公式 ZCode ソース リポジトリを見つける |
| [クイックスタート](#quick-start) | GLM-5.4を操作するための公式ツールを開きます |
| [謝辞](#acknowledge) | 出典の確認と訂正依頼 |

## 🎨 3D・アニメーション・動画

<a id="case-1"></a>
### 事例 1: [昼夜制御付きパインキャビン](https://x.com/ItsmeAjayKV/status/2125615300825796878) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**インタラクティブな照明と天気を使用して小さなシーンを生成します。**

著者は、小屋のあるワンショットのアイソメ松林を示し、小屋が小さく見えると指摘しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.webp" width="520" alt="ビデオ 1 · 昼夜制御付きパインキャビン"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-2"></a>
### 事例 2: [オーストラリアのアウトバックのジオラマ](https://x.com/ItsmeAjayKV/status/2125488015292383643) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**動物のアニメーションと夕日の照明を使用して、風景の基本的なレイアウトを作成します。**

このシーンには、飛び跳ねるカンガルー、エミュー、乾いた川底が映っています。作成者は、モデルによって消費されたトークンの数を報告します。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.webp" width="520" alt="ビデオ 1 · オーストラリアのアウトバックのジオラマ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-3"></a>
### 事例 3: [Blender の月面ミッションのアニメーション](https://x.com/NFT_Chen/status/2125277324954505223) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**コード駆動のアニメーションが月面ミッションをどのように演出するかをご覧ください。**

再投稿では、打ち上げ、ドッキング、ムーンウォーク、探査車のシーンは、Blender を使用した GLM-5.4 によるものだとしています。投稿アカウントが共有映像のソースとなります。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.webp" width="520" alt="ビデオ 1 · Blender の月面ミッションのアニメーション"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-4"></a>
### 事例 4: [龍の視点から見た飛行塔](https://x.com/ItsmeAjayKV/status/2125185061159137375) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**指示されたカメラ視点の周囲にシーンを生成します。**

作者は ZCode シーンを共有しており、その生成に外部ツールは使用していないと述べています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.webp" width="520" alt="ビデオ 1 · 龍の視点から見た飛行塔"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-5"></a>
### 事例 5: [機械式時計の3Dモデル](https://x.com/ivanfioravanti/status/2125159992542335190) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**2 番目のモデルをテストする前に、生成された機械オブジェクトを検査します。**

作成者は 2 つのメディア添付ファイルから GLM-5.4 ウォッチを示し、当時比較実験が進行中だったと述べています。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.webp" width="520" alt="ビデオ 1 · 機械式時計の3Dモデル"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4">ビデオを再生する</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-02-fcfdadcbcfd3.webp" width="520" alt="ソース画像 2 · 機械式時計の3Dモデル"></td></tr>
</table>

Type: Demo | Date: 2026-11-24

---

<a id="case-6"></a>
### 事例 6: [昼も夜もジャカランダの木のある家の周り](https://x.com/NFT_Chen/status/2125138973614088267) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**光が変化してもシーンの一貫性が保たれているかどうかを確認します。**

映像には、照明が昼から夕方、そして夜に移るにつれて、白いファサードとジャカランダの木が映っています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.webp" width="520" alt="ビデオ 1 · 昼も夜もジャカランダの木のある家の周り"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-7"></a>
### 事例 7: [未完成の 3D ロケット打ち上げ](https://x.com/heRiverYY/status/2125114693505400843) (作者 [@heRiverYY](https://x.com/heRiverYY))

**複雑な 3D 生成タスクに制限時間を設定します。**

著者は約3時間12分後に停止し、未完成の発射シーンのスクリーンショットと映像を公開した。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.webp" width="520" alt="ビデオ 1 · 未完成の 3D ロケット打ち上げ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4">ビデオを再生する</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-02-ae4f04a44a46.webp" width="520" alt="ソース画像 2 · 未完成の 3D ロケット打ち上げ"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-03-bd132f696e2b.webp" width="520" alt="ソース画像 3 · 未完成の 3D ロケット打ち上げ"></td></tr>
</table>

Type: Limit | Date: 2026-11-24

---

<a id="case-8"></a>
### 事例 8: [浮遊ボクセルタワー](https://x.com/leo114119/status/2125016798190027262) (作者 [@leo114119](https://x.com/leo114119))

**マルチオブジェクトボクセルシーンの多様性を検査します。**

結果として得られるシーンには、7 つの浮遊する建物と鳥が含まれます。創造者は長い世代時間を呼び掛けます。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.webp" width="520" alt="ビデオ 1 · 浮遊ボクセルタワー"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-9"></a>
### 事例 9: [ビート同期したパーティクルアニメーション](https://x.com/cfenghub/status/2125011513195082204) (作者 [@cfenghub](https://x.com/cfenghub))

**生成されたアニメーションがパフォーマンス目標を満たしているかどうかを確認します。**

著者は Three.js と GLSL で 300 万の同期パーティクルを目標としており、記録されたデモでは 100 万で実行されたと報告しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.webp" width="520" alt="ビデオ 1 · ビート同期したパーティクルアニメーション"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4">ビデオを再生する</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-10"></a>
### 事例 10: [ワイヤーフレーム切り替えのある灯台](https://x.com/ItsmeAjayKV/status/2124978706586477050) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**生成された Three.js シーンで視聴者に照明コントロールとワイヤーフレームの切り替えを提供します。**

作成者は、複数の照明設定を備えた灯台と小さな家を含むワンショット シーンを共有しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.webp" width="520" alt="ビデオ 1 · ワイヤーフレーム切り替えのある灯台"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-11"></a>
### 事例 11: [生の WebGL2 のフォトン トレーシング レンダラー](https://x.com/superalesha/status/2124930242972156027) (作者 [@superalesha](https://x.com/superalesha))

**外部ライブラリを使用しないグラフィック実装を依頼してください。**

著者は、GLM-5.4 が OpenCode で 2 つの生の WebGL2 シーンをゼロから構築し、そのビジュアル出力を共有したと報告しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.webp" width="520" alt="ビデオ 1 · 生の WebGL2 のフォトン トレーシング レンダラー"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-12"></a>
### 事例 12: [宇宙から地球への飛行](https://x.com/kepochnik/status/2124911437772669313) (作者 [@kepochnik](https://x.com/kepochnik))

**惑星に向かって連続的に移動するカメラを備えたプロトタイプを作成します。**

作成者は結果のフライインを公開し、44 分間の実行をレポートします。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.webp" width="520" alt="ビデオ 1 · 宇宙から地球への飛行"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-13"></a>
### 事例 13: [雨のコンビニデモ](https://x.com/dragono64v/status/2124819635828887944) (作者 [@dragono64v](https://x.com/dragono64v))

**都市の短いシーンで雨、照明、色を調べます。**

いくつかの投稿が同じデモを共有しており、それは GLM-5.4 によるものだとされています。 1 つのアカウントは、最高の推論設定で長い生成時間を報告します。

関連ソースの投稿 · [@BilalGreyrat](https://x.com/BilalGreyrat/status/2124884777501172045), [@itsfazley](https://x.com/itsfazley/status/2124885765528453299)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.webp" width="520" alt="ビデオ 1 · 雨のコンビニデモ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-14"></a>
### 事例 14: [日本旅行ポップアップブック](https://x.com/ivanfioravanti/status/2124884426072916153) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**ページをめくる動作を紙のジオラマに組み込みます。**

作成者は、利用可能な最高の推論設定を使用して、日本旅行に関するポップアップ アニメーション ブックを作成しました。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.webp" width="520" alt="ビデオ 1 · 日本旅行ポップアップブック"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-15"></a>
### 事例 15: [インタラクティブな 3D バードウォッチング](https://x.com/Mr_Salio/status/2124838731345453467) (作者 [@Mr_Salio](https://x.com/Mr_Salio))

**数学的ジオメトリとシェーダーを使用して、野生動物のクローズアップ 3D シーンを作成します。**

Z.ai は、この作品の功績を 夜神不说话 と認めています。起動デモでは数学的ジオメトリとカスタム GLSL シェーダが使用されており、リンクされた X ポストがデモを共有しています。

関連ソースの投稿 · [@chetaslua](https://x.com/chetaslua/status/2124830505413829082), [@ai_for_success](https://x.com/ai_for_success/status/2124820522873786512)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.webp" width="520" alt="ビデオ 1 · インタラクティブな 3D バードウォッチング"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4">ビデオを再生する</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.webp" width="520" alt="ビデオ 2 · インタラクティブな 3D バードウォッチング"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4">ビデオを再生する</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.webp" width="520" alt="ビデオ 3 · インタラクティブな 3D バードウォッチング"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4">ビデオを再生する</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-16"></a>
### 事例 16: [海岸道路上の ASCII アニメーション](https://x.com/qwjcool/status/2124823187016020441) (作者 [@qwjcool](https://x.com/qwjcool))

**長い世代を開始する前に、モデルがタイプミスをどのように解釈するかを確認してください。**

作成者は、6 時間以上後に GLM-5.4 が車のみを含むシーンを生成し、経過時間を以前の Gemini の実行と比較したと報告しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.webp" width="520" alt="ビデオ 1 · 海岸道路上の ASCII アニメーション"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4">ビデオを再生する</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-17"></a>
### 事例 17: [Terra Cubus ボクセル惑星](https://x.com/niklaslenz_ai/status/2124813394129633627) (作者 [@niklaslenz_ai](https://x.com/niklaslenz_ai))

**6 つの異なる環境を 1 つのインタラクティブなシーンに収めます。**

作成者は、1 つのプロンプトから 6 面の惑星を生成し、カメラ コントロールを個別に調整したと報告しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.webp" width="520" alt="ビデオ 1 · Terra Cubus ボクセル惑星"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-18"></a>
### 事例 18: [城参考画像リトライ](https://x.com/nemumusitocha/status/2124803805342826658) (作者 [@nemumusitocha](https://x.com/nemumusitocha))

**結果を判断する前に、参照画像が読み取られたことを確認してください。**

作成者は、画像が読み込まれていないことに気づき、タスクを再実行しました。これらは両方の試みを示し、ゲートの上に残っている問題を指摘しています。

関連ソースの投稿 · [@nemumusitocha](https://x.com/nemumusitocha/status/2124752890611040543)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.webp" width="520" alt="ビデオ 1 · 城参考画像リトライ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4">ビデオを再生する</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-02-7e290f4805a6.webp" width="520" alt="ソース画像 2 · 城参考画像リトライ"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-03-e8db5a779bda.webp" width="520" alt="ソース画像 3 · 城参考画像リトライ"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-04-6b1f1c365372.webp" width="520" alt="ソース画像 4 · 城参考画像リトライ"></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.webp" width="520" alt="ビデオ 5 · 城参考画像リトライ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4">ビデオを再生する</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-06-b6c89ea90bf4.webp" width="520" alt="ソース画像 6 · 城参考画像リトライ"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-07-c3a371cdc197.webp" width="520" alt="ソース画像 7 · 城参考画像リトライ"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-08-4ba7d5625ac5.webp" width="520" alt="ソース画像 8 · 城参考画像リトライ"></td></tr>
</table>

Type: Limit | Date: 2026-11-23

---

<a id="case-19"></a>
### 事例 19: [ボクセルシーンで夜に乗る死神](https://x.com/ivanfioravanti/status/2124793951546691814) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**サウンドとモーションを備えた様式化されたボクセル シーンを生成します。**

制作者によると、このシーンには月明かり、長い影、キャラクターをアニメーション化するための完全なセットアップ、サウンドトラックが含まれていたという。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.webp" width="520" alt="ビデオ 1 · ボクセルシーンで夜に乗る死神"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-20"></a>
### 事例 20: [単一ファイルの Li River と FPS プロトタイプ](https://x.com/Kmno4Z62942/status/2124760751843991771) (作者 [@Kmno4Z62942](https://x.com/Kmno4Z62942))

**インタラクティブなプロトタイプを共有可能な HTML ファイルとしてパッケージ化します。**

作成者は、形式制約として単一ファイルの HTML を使用して、プレビュー ビルドで漓江シーンと一人称ゲームをテストしたと報告しています。

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-01-404783abaef7.webp" width="520" alt="ソース画像 1 · 単一ファイルの Li River と FPS プロトタイプ"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-02-bc2f2feee4b3.webp" width="520" alt="ソース画像 2 · 単一ファイルの Li River と FPS プロトタイプ"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-03-af66ca84178a.webp" width="520" alt="ソース画像 3 · 単一ファイルの Li River と FPS プロトタイプ"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-04-54aa8e842fd4.webp" width="520" alt="ソース画像 4 · 単一ファイルの Li River と FPS プロトタイプ"></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-21"></a>
### 事例 21: [東京の街並みをデジタルで再現](https://x.com/RezAIT00/status/2124755397034578258) (作者 [@RezAIT00](https://x.com/RezAIT00))

**都市のシーンのレイアウト、照明、奥行きを確認します。**

クリエイターは東京のストリートの GLM-5.4 映像を共有し、ソース投稿でビルドについて説明しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.webp" width="520" alt="ビデオ 1 · 東京の街並みをデジタルで再現"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-22"></a>
### 事例 22: [パリの街路再建](https://x.com/RezAIT00/status/2124754993353719994) (作者 [@RezAIT00](https://x.com/RezAIT00))

**生成された都市シーンが目的の都市として認識できるかどうかを確認します。**

クリエイターはGLM-5.4で生成したパリのシーンの映像を投稿しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.webp" width="520" alt="ビデオ 1 · パリの街路再建"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-23"></a>
### 事例 23: [Hello! Hello! ミュージックビデオアニメーション](https://x.com/mikeluan123/status/2124727805409980521) (作者 [@mikeluan123](https://x.com/mikeluan123))

**ビジュアルと音楽をビデオ ワークフローの別個の部分として調整します。**

Mike Luan は制作に GLM-5.4 を使用し、HTML と Canvas でビジュアルをレンダリングし、サウンドトラックには別の音楽生成モデルを使用しました。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.webp" width="520" alt="ビデオ 1 · Hello! Hello! ミュージックビデオアニメーション"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-24"></a>
### 事例 24: [雪景色の生成に失敗しました](https://x.com/loktar00/status/2124765267066491329) (作者 [@loktar00](https://x.com/loktar00))

**フォローアップ メッセージを送信すると、モデルの最初の試行でエラーが解決されるかどうかを確認します。**

著者は最初の試みのエラーを共有し、その後の試みについて説明しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.webp" width="520" alt="ビデオ 1 · 雪景色の生成に失敗しました"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4">ビデオを再生する</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-77"></a>
### 事例 77: [赤い鳥居が連なる山頂の神社](https://x.com/ItsmeAjayKV/status/2125926039800943087) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**単一のプロンプトからインタラクティブな上昇のプロトタイプを作成します。**

著者によると、GLM-5.4 は画像入力、エージェントの実行環境、ツール呼び出しを使わず、1 回の指示でこのシーンを生成しました。映像では、赤い鳥居が山頂の神社へと続いています。著者は登る動きのアニメーションと効果音も生成されたと報告しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.jpg" width="520" alt="ビデオ 1 · 赤い鳥居が連なる山頂の神社"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-26

---

<a id="case-82"></a>
### 事例 82: [Blenderを使ったガラス製キーボードの制作](https://x.com/dragono64v/status/2126722064455451050) (作者 [@dragono64v](https://x.com/dragono64v))

**複雑な3D制作を複数のモデルエージェントで計画する。**

制作者によると、GLM-5.4が制作計画を立て、ほかのGLM-5.4エージェントに作業を割り振り、キーボードの一部をBlenderでモデリングした。レンダリングを含めて18時間31分かかり、5億3,000万トークンを使用したという。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.jpg" width="520" alt="ビデオ 1 · Blenderを使ったガラス製キーボードの制作"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-28

---

<a id="case-87"></a>
### 事例 87: [粘土風の海岸ジオラマ](https://x.com/ItsmeAjayKV/status/2127603348488822803) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**ワンショットの3Dシーンにコマ撮り風の質感を加える。**

作者によると、画像入力、ツール呼び出し、エージェント基盤を使わず、GLM-5.4のワンショット生成に87,861トークンを要した。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.jpg" width="520" alt="ビデオ 1 · 粘土風の海岸ジオラマ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-12-01

---

<a id="case-94"></a>
### 事例 94: [ボクセルで作った塔の庭園](https://x.com/notjazii/status/2128071462351479277) (作者 [@notjazii](https://x.com/notjazii))

**長い生成の後にもシーンの細部を確認する。**

作者によると、GLM-5.4による庭園の生成には約90分かかり、仕上がりは要求に届かなかった。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.jpg" width="520" alt="ビデオ 1 · ボクセルで作った塔の庭園"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-12-02

---

## 🚲 自転車の描画テスト

<a id="case-25"></a>
### 事例 25: [ペリカンの簡単なサイクリングテスト](https://x.com/kiteciyuan48037/status/2125475044331839732) (作者 [@kiteciyuan48037](https://x.com/kiteciyuan48037))

**小さな視覚的なタスクを使用して、最初の結果を検査します。**

著者は、スクリーンショットが GLM-5.4 ペリカン テストのものであると特定しています。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-25-01-e41f81c4dac1.webp" width="520" alt="ソース画像 1 · ペリカンの簡単なサイクリングテスト">

Type: Demo | Date: 2026-11-25

---

<a id="case-26"></a>
### 事例 26: [ペリカンのアニメーションで後ろ向きにペダリングする](https://x.com/j4kcdq/status/2124777153984381252) (作者 [@j4kcdq](https://x.com/j4kcdq))

**アニメーション内の周期的な動きの方向を検査します。**

著者は、それ以外の点では認識できる自転車のシーンで、脚が後ろ向きにペダルを踏んでいることを指摘します。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.webp" width="520" alt="ビデオ 1 · ペリカンのアニメーションで後ろ向きにペダリングする"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4">ビデオを再生する</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-27"></a>
### 事例 27: [4 回の反復を経て自転車に乗るペリカン](https://x.com/xiangning0/status/2124763740713435563) (作者 [@xiangning0](https://x.com/xiangning0))

**繰り返し生成が配信までの時間にどのような影響を与えるかを追跡します。**

著者は、モデルが 4 つのバージョンを反復し、最終的なアニメーションを返すまでに 1 時間以上かかったと報告しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.webp" width="520" alt="ビデオ 1 · 4 回の反復を経て自転車に乗るペリカン"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-28"></a>
### 事例 28: [中国東北部から南極までサイクリングするペリカン](https://x.com/NFT_Chen/status/2124740212744192088) (作者 [@NFT_Chen](https://x.com/NFT_Chen))

**キャラクターがルートに沿って進むにつれて、いくつかのユーザー インターフェイス インジケーターをまとめて更新します。**

作成者は、シーンの変化に応じて距離、温度、ルート マップ、進行状況バーを更新するインタラクティブ ページを表示します。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.webp" width="520" alt="ビデオ 1 · 中国東北部から南極までサイクリングするペリカン"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-23

---

## 🎮 ゲームの試作

<a id="case-29"></a>
### 事例 29: [Brickworld ゲームプロトタイプ](https://x.com/louszbd/status/2124763783805694457) (作者 [@louszbd](https://x.com/louszbd))

**明確なフィニッシュラインを持つショートゲームを作成します。**

作成者は、プレイヤーがロケット発射台に到達すると終了するゲームについて説明しています。ビデオでは、マップ、ポイント、目標が示されています。

関連ソースの投稿 · [@testingcatalog](https://x.com/testingcatalog/status/2124825630852194638), [@karanC_12](https://x.com/karanC_12/status/2124772516401168823)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.webp" width="520" alt="ビデオ 1 · Brickworld ゲームプロトタイプ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4">ビデオを再生する</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.webp" width="520" alt="ビデオ 2 · Brickworld ゲームプロトタイプ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4">ビデオを再生する</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-30"></a>
### 事例 30: [ボウリングホラーゲーム](https://x.com/bijanbowen/status/2125460689015980038) (作者 [@bijanbowen](https://x.com/bijanbowen))

**Blender と Godot を使用してゲームのプロトタイプを作成します。**

作成者は両方のツールに名前を付け、GLM-5.4 支援ビルドのゲームプレイ映像を共有しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.webp" width="520" alt="ビデオ 1 · ボウリングホラーゲーム"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-31"></a>
### 事例 31: [宅配便ライダー ゲーム プロトタイプ](https://x.com/loktar00/status/2125102425824710670) (作者 [@loktar00](https://x.com/loktar00))

**ゲームプレイ中にカメラの視点を変更してみてください。**

ゲームの作成者は、予期しない視点の変更を呼び出し、実行中のプロトタイプでそれを示しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.webp" width="520" alt="ビデオ 1 · 宅配便ライダー ゲーム プロトタイプ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-32"></a>
### 事例 32: [コード生成された獅子舞ゲーム](https://x.com/leo114119/status/2125022416787415452) (作者 [@leo114119](https://x.com/leo114119))

**コードで生成されたアートとサウンドを使用して 3D ゲームを構築します。**

著者は、既存の画像ファイルや音声ファイルを使用せずにシーン、キャラクターのモーション、パーカッションを作成し、ゲームを 1 MB 未満に抑えたと報告しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.webp" width="520" alt="ビデオ 1 · コード生成された獅子舞ゲーム"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-33"></a>
### 事例 33: [夜明けのトレイル ランニング ビデオ ゲーム](https://x.com/izag82161/status/2124926484565647535) (作者 [@izag82161](https://x.com/izag82161))

**トレイルランニング ゲームの外観と動きをプロトタイプ化します。**

作成者は、日の出時に山の尾根でトレイルランニングのプロトタイプを撮影したビデオを投稿します。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.webp" width="520" alt="ビデオ 1 · 夜明けのトレイル ランニング ビデオ ゲーム"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4">ビデオを再生する</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-34"></a>
### 事例 34: [未完成のボクセル サンドボックス プロトタイプ](https://x.com/RezAIT00/status/2124891677362200902) (作者 [@RezAIT00](https://x.com/RezAIT00))

**ビルドが早期に停止した場合は、中間映像を確認します。**

作成者は、サンドボックス プロジェクトが完了する前に停止したと述べ、ビルドですでに表示される可能性のあるものを共有しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.webp" width="520" alt="ビデオ 1 · 未完成のボクセル サンドボックス プロトタイプ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4">ビデオを再生する</a>

Type: Limit | Date: 2026-11-23

---

## 📚 業務と研究

<a id="case-35"></a>
### 事例 35: [研究論文を説明する 2 分間のビデオ](https://x.com/askalphaxiv/status/2124901790193967187) (作者 [@askalphaxiv](https://x.com/askalphaxiv))

**研究論文を短い説明ビデオに要約します。**

alphaXiv は論文からビデオへのワークフローを示しており、トレンド論文のビデオがホームページで視聴できると述べています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.webp" width="520" alt="ビデオ 1 · 研究論文を説明する 2 分間のビデオ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4">ビデオを再生する</a>

Type: Integration | Date: 2026-11-23

---

## ⚖️ モデル比較

<a id="case-36"></a>
### 事例 36: [クリスマスパークのアイスリンク](https://x.com/ItsmeAjayKV/status/2125745097430216940) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**モデルが単一のリクエストからビジーなアイソメトリック シーンを生成する方法を比較します。**

著者は、GLM-5.4 と DeepSeek で同じプロンプトを実行し、スケーターの動き、シーンのスケール、トークンの使用状況を比較しました。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.webp" width="520" alt="ビデオ 1 · クリスマスパークのアイスリンク"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-37"></a>
### 事例 37: [3D モデリングの品質と実行時間](https://x.com/gmi_cloud/status/2125744736598409255) (作者 [@gmi_cloud](https://x.com/gmi_cloud))

**ビジュアル品質と経過時間を一緒に比較します。**

GMI Cloud は GLM-5.4 を Kimi K3.1 と並べて提示し、このテストでは GLM の実行に約 10 倍の時間がかかったと報告しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.webp" width="520" alt="ビデオ 1 · 3D モデリングの品質と実行時間"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-38"></a>
### 事例 38: [貨物船転覆シミュレーション](https://x.com/AlicanKiraz0/status/2125643741616861346) (作者 [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**さまざまなランダム シードの下で、波、船への浸水、衝突を評価します。**

著者は、静的および動的トライアルで 4 つのランダム シードを使用した船舶物理タスクの GLM-5.4 と DeepSeek の実装を比較しました。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.webp" width="520" alt="ビデオ 1 · 貨物船転覆シミュレーション"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4">ビデオを再生する</a>

Type: Benchmark | Date: 2026-11-25

---

<a id="case-39"></a>
### 事例 39: [竹林とパンダのジオラマ](https://x.com/ItsmeAjayKV/status/2125544058680651964) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**同じプロンプトを使用して、霧、地形の傾斜、オブジェクトの可視性を比較します。**

同じタスクを GLM-5.4 と DeepSeek で実行しました。作成者は、地形、霧、パンダの可視性、シーンの密度について説明します。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.webp" width="520" alt="ビデオ 1 · 竹林とパンダのジオラマ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-40"></a>
### 事例 40: [日本の村の桜](https://x.com/ItsmeAjayKV/status/2125433632076837024) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**同じアイソメトリック構図の 2 つの解釈を比較します。**

著者は GLM-5.4 と DeepSeek に山村の建設を依頼し、構成とモデリングの違いを強調しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.webp" width="520" alt="ビデオ 1 · 日本の村の桜"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-41"></a>
### 事例 41: [自転車に乗るペリカンとOpus 5.5の比較](https://x.com/filicroval/status/2125300216257749281) (作者 [@filicroval](https://x.com/filicroval))

**2 つのモデルが同じプロンプトを受け取った場合の 2 つのモデルの生成コストを追跡します。**

著者は、同じプロンプトが両方のモデルに使用されたと述べ、GLM の実行コストが低くなったと報告しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.webp" width="520" alt="ビデオ 1 · 自転車に乗るペリカンとOpus 5.5の比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-42"></a>
### 事例 42: [コンセプトカーモデリングチャレンジ](https://x.com/sfxnz/status/2125239988623200754) (作者 [@sfxnz](https://x.com/sfxnz))

**同じ概要で雰囲気と世界構築を比較します。**

作成者は、それぞれのハーネスで GLM-5.4 と DeepSeek に同じプロンプトを使用し、結果のシーンについてコメントしました。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.webp" width="520" alt="ビデオ 1 · コンセプトカーモデリングチャレンジ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-43"></a>
### 事例 43: [同じプロンプト上の HungerG と GLM](https://x.com/notjazii/status/2125209375782601108) (作者 [@notjazii](https://x.com/notjazii))

**各モデルが提供する最高の推論設定での経過時間と消費されたトークンの数を比較します。**

作成者は共有プロンプトを使用してレポートを作成し、独自の設定でさまざまなランタイムとトークン消費を記録します。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.webp" width="520" alt="ビデオ 1 · 同じプロンプト上の HungerG と GLM"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-44"></a>
### 事例 44: [Winterlicht クリスマスジオラマ](https://x.com/ivanfioravanti/status/2124937274148499896) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**ビジュアルを比較するときは、フォローアップの修正と遅延を考慮してください。**

作成者は GLM-5.4 と Gemini 4 Neon の両方のバージョンを投稿し、異なるランタイムと GLM ワークフローでのフォローアップ修正の必要性を報告しています。

関連ソースの投稿 · [@ivanfioravanti](https://x.com/ivanfioravanti/status/2125171316151951692)

<table>
<tr><td valign="top"><strong>GLM-5.4</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.webp" width="520" alt="ビデオ 1 · Winterlicht クリスマスジオラマ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4">ビデオを再生する</a></td><td valign="top"><strong>Gemini 4 Neon</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.webp" width="520" alt="ビデオ 2 · Winterlicht クリスマスジオラマ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4">ビデオを再生する</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-45"></a>
### 事例 45: [ロケット動力のテスラ SVG](https://x.com/leo114119/status/2125039198117749127) (作者 [@leo114119](https://x.com/leo114119))

**被写界深度、ロケット排気、構図を比較します。**

SVG テストを並べて、GLM-5.4 と Gemini 4 Neon の深度処理とライティングを比較します。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.webp" width="520" alt="ビデオ 1 · ロケット動力のテスラ SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-46"></a>
### 事例 46: [同じプロンプトによる水のレンダリングの比較](https://x.com/ItsmeAjayKV/status/2125019064225468475) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**1つのリクエストから生成されたマテリアルと水面の反射を比較します。**

作成者は、GLM-5.4 と DeepSeek がツール呼び出しなしで同じプロンプトを使用し、水の処理を比較したと述べています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.webp" width="520" alt="ビデオ 1 · 同じプロンプトによる水のレンダリングの比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-47"></a>
### 事例 47: [4 つの GLM バージョンで自転車に乗るペリカン](https://x.com/simonw/status/2125017693917155424) (作者 [@simonw](https://x.com/simonw))

**同じ描画チャレンジを使用して、リリース間の変更を見つけます。**

Simon Willison はバージョン 5.1 から 5.4 を比較し、5.2 と 5.3 の間のビジュアル スタイルの変化を強調しています。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-47-01-96266cfde9b0.webp" width="520" alt="ソース画像 1 · 4 つの GLM バージョンで自転車に乗るペリカン">

Type: Evaluation | Date: 2026-11-24

---

<a id="case-48"></a>
### 事例 48: [ZCodeで作成した図面集](https://x.com/leo114119/status/2125007234971164783) (作者 [@leo114119](https://x.com/leo114119))

**経過時間とトークンの使用状況を追跡しながら、さまざまなオブジェクトの描画を比較します。**

この投稿には GLM-5.4 と Gemini 4 Neon のスクリーンショットが含まれており、ZCode の実行時間とトークンの使用状況が記録されています。

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-01-8714a6340e24.webp" width="520" alt="ソース画像 1 · ZCodeで作成した図面集"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-02-31db5ae02082.webp" width="520" alt="ソース画像 2 · ZCodeで作成した図面集"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-49"></a>
### 事例 49: [ガラスをひっくり返すボクセル猫](https://x.com/filicroval/status/2124968635122721202) (作者 [@filicroval](https://x.com/filicroval))

**モデルの世代間で同じシーンを使用してモーションを評価します。**

著者は GLM-5.4 で猫のアニメーションを生成し、GLM-5.3 で同じプロンプトを実行しました。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.webp" width="520" alt="ビデオ 1 · ガラスをひっくり返すボクセル猫"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-50"></a>
### 事例 50: [2 つのモデルにわたるゲームのプレイアビリティ](https://x.com/JustinGorya/status/2124968064529662244) (作者 [@JustinGorya](https://x.com/JustinGorya))

**ゲームの各バージョンをプレイし、オブジェクトがどのように動作するかをテストし、各ビルドの生成にかかる時間を比較します。**

テスターは両方のビルドのバグとインタラクティブな動作について説明します。 Gemini 4 NeonはDevinで動作したため、ツールが異なります。

収集時の著者の X プロフィールには、彼らが Devin AI および認知アンバサダーとして記載されていました。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.webp" width="520" alt="ビデオ 1 · 2 つのモデルにわたるゲームのプレイアビリティ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-51"></a>
### 事例 51: [ダンジョンゲームのプロトタイプ](https://x.com/loktar00/status/2124956400304398741) (作者 [@loktar00](https://x.com/loktar00))

**同じダンジョンコンセプトの 2 つのモデルを比較します。**

作成者は GLM-5.4 と DeepSeek Flash の実行例を共有し、ダンジョン プロンプトが共有された場所を特定します。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.webp" width="520" alt="ビデオ 1 · ダンジョンゲームのプロトタイプ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-52"></a>
### 事例 52: [ヒマワリにとまるミツバチ](https://x.com/loktar00/status/2124931575372509439) (作者 [@loktar00](https://x.com/loktar00))

**小さな自然のシーンで 2 つのモデルの出力を比較します。**

作成者は、ミツバチとヒマワリのタスクに関する GLM-5.4 と DeepSeek の結果を並べて公開しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.webp" width="520" alt="ビデオ 1 · ヒマワリにとまるミツバチ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-53"></a>
### 事例 53: [Tiger Reef ボクセル シーン](https://x.com/ivanfioravanti/status/2124919049008112119) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**ボクセルの詳細と幾何学的精度のバランスをとります。**

作成者は GLM-5.4 と DeepSeek を比較し、GLM 結果のいくつかのジオメトリ エラーとともにより詳細な情報をレポートします。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.webp" width="520" alt="ビデオ 1 · Tiger Reef ボクセル シーン"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-54"></a>
### 事例 54: [壊れた水槽のシミュレーション](https://x.com/plotarmordev/status/2124896438295638375) (作者 [@plotarmordev](https://x.com/plotarmordev))

**シミュレートされたモーションを比較する前に、生成された各シミュレーション ページが開くことを確認します。**

著者は、最初の GLM-5.4 ページの読み込みに失敗し、Opus 5.5 バージョンでは水位の低下が示されたと報告しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.webp" width="520" alt="ビデオ 1 · 壊れた水槽のシミュレーション"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4">ビデオを再生する</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-55"></a>
### 事例 55: [ミニチュアの未来的なレーシング ゲームのプロトタイプ](https://x.com/loktar00/status/2124887319161590107) (作者 [@loktar00](https://x.com/loktar00))

**2 つのモデルが小規模なレーシング ゲームをどのように演出するかを比較します。**

作成者は、GLM-5.4 と DeepSeek Flash のバージョンを 1 つのビデオで並べて紹介しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.webp" width="520" alt="ビデオ 1 · ミニチュアの未来的なレーシング ゲームのプロトタイプ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-56"></a>
### 事例 56: [桜のバスケットボールコート](https://x.com/mhgd3250905/status/2124884267436228885) (作者 [@mhgd3250905](https://x.com/mhgd3250905))

**イラストの夜景を比較し、その構築時間を記録します。**

制作者によると、このストリートバスケットボールのシーンはGemini 4 Neonでは11分、GLM-5.4では約108分かかったそうです。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.webp" width="520" alt="ビデオ 1 · 桜のバスケットボールコート"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4">ビデオを再生する</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.webp" width="520" alt="ビデオ 2 · 桜のバスケットボールコート"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4">ビデオを再生する</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-57"></a>
### 事例 57: [3 つのモデルによるアニメーションで自転車に乗るペリカン](https://x.com/bebuu_ai/status/2124827231025537347) (作者 [@bebuu_ai](https://x.com/bebuu_ai))

**1 つのブリーフで 3 つのモデルからのアニメーション出力を比較します。**

著者は、サイクリング ペリカン チャレンジにおける GPT-6.2 Astra、GLM-5.4、Gemini 4 Neon の結果を示しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.webp" width="520" alt="ビデオ 1 · 3 つのモデルによるアニメーションで自転車に乗るペリカン"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-58"></a>
### 事例 58: [GLM と DeepSeek フロントエンドの比較](https://x.com/ItsmeAjayKV/status/2124801100918448547) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**新しいモデルを確立されたフロントエンドのベースラインと比較します。**

作成者は通常の DeepSeek モデルを参照として使用し、出力を並べて共有します。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.webp" width="520" alt="ビデオ 1 · GLM と DeepSeek フロントエンドの比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-59"></a>
### 事例 59: [単一の HTML ファイルで自転車に乗るクジャク](https://x.com/SahilPanhotra/status/2124798575809077306) (作者 [@SahilPanhotra](https://x.com/SahilPanhotra))

**羽根のディテール、自転車の形状、視覚的な構成を比較します。**

作成者は単一ファイルの SVG チャレンジを使用し、Opus 5.5 との比較を含む、GLM-5.4 の結果と並列バリアントを共有します。

関連ソースの投稿 · [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124781320182374732), [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124773787006840914), [@xingzengji](https://x.com/xingzengji/status/2124793567260639395)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.webp" width="520" alt="ビデオ 1 · 単一の HTML ファイルで自転車に乗るクジャク"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4">ビデオを再生する</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.webp" width="520" alt="ビデオ 2 · 単一の HTML ファイルで自転車に乗るクジャク"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4">ビデオを再生する</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.webp" width="520" alt="ビデオ 3 · 単一の HTML ファイルで自転車に乗るクジャク"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4">ビデオを再生する</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-60"></a>
### 事例 60: [2 つの GLM バージョンにわたるゲーム Frogger](https://x.com/ivanfioravanti/status/2124785920683520487) (作者 [@ivanfioravanti](https://x.com/ivanfioravanti))

**同じゲームプレイ プロンプトから生成されたキャラクター スプライトとアニメーションを比較します。**

作成者は GLM-5.4 と GLM-5.2 で同じプロンプトを実行し、新しいバージョンのスプライトとキャラクター アニメーションを指摘しました。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.webp" width="520" alt="ビデオ 1 · 2 つの GLM バージョンにわたるゲーム Frogger"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-61"></a>
### 事例 61: [Gaussian Splat でレンダリングされた雪の村](https://x.com/loktar00/status/2124775277482086796) (作者 [@loktar00](https://x.com/loktar00))

**同じ雪に覆われた村の視覚的な扱いを比較してください。**

著者はまず GLM-5.4 と DeepSeek Flash を比較し、GPT-6.2 Astra との 2 番目の比較を追加します。

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.webp" width="520" alt="ビデオ 1 · Gaussian Splat でレンダリングされた雪の村"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4">ビデオを再生する</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.webp" width="520" alt="ビデオ 2 · Gaussian Splat でレンダリングされた雪の村"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4">ビデオを再生する</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-62"></a>
### 事例 62: [ZCodeの雨のコンビニ](https://x.com/leo114119/status/2124764112353992929) (作者 [@leo114119](https://x.com/leo114119))

**さまざまな設定で濡れた表面の反射と照明を比較します。**

作成者は、GLM-5.3 および Gemini 4 Hydrogen との比較とともに、高および最大推論設定での GLM-5.4 の結果を投稿しました。

関連ソースの投稿 · [@leo114119](https://x.com/leo114119/status/2124758230543093796), [@leo114119](https://x.com/leo114119/status/2124755743056535781)

<table>
<tr><td valign="top"><strong>GLM-5.4 vs. GLM-5.3</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.webp" width="520" alt="ビデオ 1 · ZCodeの雨のコンビニ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4">ビデオを再生する</a></td><td valign="top"><strong>GLM-5.4 vs. Gemini 4 Hydrogen</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.webp" width="520" alt="ビデオ 2 · ZCodeの雨のコンビニ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4">ビデオを再生する</a></td></tr>
<tr><td valign="top"><strong>GLM-5.4 Max</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.webp" width="520" alt="ビデオ 3 · ZCodeの雨のコンビニ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4">ビデオを再生する</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-63"></a>
### 事例 63: [ひとつのリクエストから生まれる浮島と水](https://x.com/ItsmeAjayKV/status/2124763173526094324) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**モデルが 1 つの要求に対して構造を完成し、自然に水を接続するかどうかを比較します。**

著者は GLM-5.4 と Qwen4-max の結果を共有し、シーンの構造と水との関係について説明します。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.webp" width="520" alt="ビデオ 1 · ひとつのリクエストから生まれる浮島と水"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-64"></a>
### 事例 64: [4 つのモデルにわたる 3D シーンの品質](https://x.com/SPAC89/status/2124760560445030409) (作者 [@SPAC89](https://x.com/SPAC89))

**レンダリングされたシーンを、各モデルで使用される推論設定とともに評価します。**

著者は、GLM-5.4、Gemini、Opus、Fable を含む 3D 比較を共有し、最大推論設定で費やした時間について説明します。

関連ソースの投稿 · [@SPAC89](https://x.com/SPAC89/status/2124828293505409471)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.webp" width="520" alt="ビデオ 1 · 4 つのモデルにわたる 3D シーンの品質"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4">ビデオを再生する</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.webp" width="520" alt="ビデオ 2 · 4 つのモデルにわたる 3D シーンの品質"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4">ビデオを再生する</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-65"></a>
### 事例 65: [ガラスの機械的な孔雀のアニメーション](https://x.com/leo114119/status/2124746198141849605) (作者 [@leo114119](https://x.com/leo114119))

**同じ SVG タスクでマテリアルのレンダリングとランタイムを比較します。**

オリジナルの作成者は GLM-5.4 と Gemini 4 Hydrogen の結果を共有しており、GLM の実行には 1 時間以上かかったと言っています。

関連ソースの投稿 · [@AnikaCodes](https://x.com/AnikaCodes/status/2124758818349527508), [@leo114119](https://x.com/leo114119/status/2124745667696619877)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.webp" width="520" alt="ビデオ 1 · ガラスの機械的な孔雀のアニメーション"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4">ビデオを再生する</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.webp" width="520" alt="ビデオ 2 · ガラスの機械的な孔雀のアニメーション"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4">ビデオを再生する</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-66"></a>
### 事例 66: [2 つの GLM バージョンによるムーンウォーク ダンスのアニメーション](https://x.com/LatentOperatorX/status/2124757545701269827) (作者 [@LatentOperatorX](https://x.com/LatentOperatorX))

**タスク設定を同じにして、経過時間と生成コストを比較します。**

著者は、同じプロンプトと設定で GLM-5.3 と GLM-5.4 を実行したことを報告し、2 つの出力を公開しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.webp" width="520" alt="ビデオ 1 · 2 つの GLM バージョンによるムーンウォーク ダンスのアニメーション"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-67"></a>
### 事例 67: [ZCodeで自転車に乗るペリカンとGeminiの比較](https://x.com/leo114119/status/2124730925233885656) (作者 [@leo114119](https://x.com/leo114119))

**環境構成をキャラクターや自転車の詳細と比較します。**

作成者は、初期のテスト、海岸沿いのサイクリング SVG、および Gemini 4 Hydrogen との比較を共有しています。

関連ソースの投稿 · [@leo114119](https://x.com/leo114119/status/2124730278992367846), [@leo114119](https://x.com/leo114119/status/2124723789133213993), [@wanxubo](https://x.com/wanxubo/status/2124731136744260033)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.webp" width="520" alt="ビデオ 1 · ZCodeで自転車に乗るペリカンとGeminiの比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4">ビデオを再生する</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.webp" width="520" alt="ビデオ 2 · ZCodeで自転車に乗るペリカンとGeminiの比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4">ビデオを再生する</a></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-03-b549bca4479e.webp" width="520" alt="ソース画像 3 · ZCodeで自転車に乗るペリカンとGeminiの比較"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-68"></a>
### 事例 68: [GLM-5.3と5.4で自転車に乗るペリカン](https://x.com/aiislove666/status/2124729233750815033) (作者 [@aiislove666](https://x.com/aiislove666))

**2 つのリリースが同じビジュアル テストにどのように取り組んでいるかをご覧ください。**

作成者は両方のサイクリング ペリカンの結果を並べて公開しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.webp" width="520" alt="ビデオ 1 · GLM-5.3と5.4で自転車に乗るペリカン"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-69"></a>
### 事例 69: [大聖堂、二重らせん図書館、タービン](https://x.com/dragono64v/status/2124488983451410486) (作者 [@dragono64v](https://x.com/dragono64v))

**建築および機械の主題全体でジオメトリを比較します。**

これらの投稿では、GPT-6 Astra に対する 1 つのプレビュー ビルド デモを共有し、3 つのタスクの構造と照明の違いについて説明しています。

関連ソースの投稿 · [@NFT_Chen](https://x.com/NFT_Chen/status/2124479514080399700)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.webp" width="520" alt="ビデオ 1 · 大聖堂、二重らせん図書館、タービン"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-70"></a>
### 事例 70: [レモンの木の下でのSVGピアノアニメーション](https://x.com/xiax0603/status/2124413596696535508) (作者 [@xiax0603](https://x.com/xiax0603))

**1 つの概要で平面的なイラストと立体的なステージングを比較します。**

投稿では、GLM-5.4 のプレビューと Gemini 4 Neon が、同じピアノのシーンを光と深さに対する異なるアプローチで解釈していることを示しています。

関連ソースの投稿 · [@leo114119](https://x.com/leo114119/status/2124402515877982464), [@leo114119](https://x.com/leo114119/status/2124391456987288009)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.webp" width="520" alt="ビデオ 1 · レモンの木の下でのSVGピアノアニメーション"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4">ビデオを再生する</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.webp" width="520" alt="ビデオ 2 · レモンの木の下でのSVGピアノアニメーション"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4">ビデオを再生する</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.webp" width="520" alt="ビデオ 3 · レモンの木の下でのSVGピアノアニメーション"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4">ビデオを再生する</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-71"></a>
### 事例 71: [自転車に乗るオーストラリアのカンガルーの SVG](https://x.com/leo114119/status/2124409905046261784) (作者 [@leo114119](https://x.com/leo114119))

**自転車に乗っているキャラクターのアニメーションで 2 つの GLM モデル バージョンを比較します。**

作成者は GLM-5.4 のプレビュー版と GLM-5.3 の出力を比較しています。2 件目の投稿には、元の作者の名前が記載されています。

関連ソースの投稿 · [@ItsmeAjayKV](https://x.com/ItsmeAjayKV/status/2124447380158509143)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.webp" width="520" alt="ビデオ 1 · 自転車に乗るオーストラリアのカンガルーの SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-72"></a>
### 事例 72: [月風力タービンのアニメーション](https://x.com/leo114119/status/2124407526037078461) (作者 [@leo114119](https://x.com/leo114119))

**生成された設計がその物理的な前提に対処しているかどうかを確認します。**

Gemini 4 Neon とのプレビュー比較により、月の風の欠如が制約として特定されます。

関連ソースの投稿 · [@leo114119](https://x.com/leo114119/status/2124391946756231313)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.webp" width="520" alt="ビデオ 1 · 月風力タービンのアニメーション"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4">ビデオを再生する</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.webp" width="520" alt="ビデオ 2 · 月風力タービンのアニメーション"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4">ビデオを再生する</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-73"></a>
### 事例 73: [屋内競馬場の比較](https://x.com/loktar00/status/2125386096213446760) (作者 [@loktar00](https://x.com/loktar00))

**トラックのレイアウト、環境照明、シーンの構成を比較します。**

作成者は GLM-5.4 と DeepSeek の映像を 1 つの投稿にまとめています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.webp" width="520" alt="ビデオ 1 · 屋内競馬場の比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-74"></a>
### 事例 74: [夜に光るキノコ](https://x.com/filicroval/status/2125346218565914723) (作者 [@filicroval](https://x.com/filicroval))

**同じプロンプトを使用して、夜間のシーンで 2 つのモデルを比較します。**

著者は、このテストでは GLM-5.4 と Opus 5.5 の出力が似ているように見えたと述べています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.webp" width="520" alt="ビデオ 1 · 夜に光るキノコ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-75"></a>
### 事例 75: [ベースラインが失敗した 3 つのモデルのシーン](https://x.com/loktar00/status/2124968349020930400) (作者 [@loktar00](https://x.com/loktar00))

**目に見える比較とともに使用可能な結果を生成しなかったドキュメント モデルの実行。**

著者は、最初の Inkling Mini の実行が使用可能な結果を生成できなかった後の GLM-5.4、DeepSeek Flash、および GPT-6.2 Astra を示しています。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.webp" width="520" alt="ビデオ 1 · ベースラインが失敗した 3 つのモデルのシーン"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-76"></a>
### 事例 76: [水上飛行機のレンダリング比較](https://x.com/Mr_Salio/status/2124792127422959781) (作者 [@Mr_Salio](https://x.com/Mr_Salio))

**生成されたシーンで水、航空機の形状、フレーミングを比較します。**

ソースでは、1 つのビデオ内に GLM-5.4 と Gemini 4 Neon のバージョンが表示されます。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.webp" width="520" alt="ビデオ 1 · 水上飛行機のレンダリング比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-78"></a>
### 事例 78: [Terminal-Bench 4.0 モデル比較](https://x.com/gosrum/status/2125929544439713793) (作者 [@gosrum](https://x.com/gosrum))

**世代の異なるモデルがターミナル上の課題で得たスコアを比較します。**

評価者は 2 つの Terminal-Bench 4.0 チャートを共有し、実行時に GLM-5.4 のスコアが GLM-5.3 よりも高かったと報告しています。構成はモデルによって異なります。コスト表については、評価者は以前の GLM バージョンの価格を見積もりとして使用しました。

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-01-85bbd5ef21a3.jpg" width="520" alt="ソース画像 1 · Terminal-Bench 4.0 モデル比較"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-02-45920d7a004c.jpg" width="520" alt="ソース画像 2 · Terminal-Bench 4.0 モデル比較"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-26

---

<a id="case-79"></a>
### 事例 79: [3 つのタスクにわたる KernelBench-CUDA の最適化](https://x.com/elliotarledge/status/2126014403237830883) (作者 [@elliotarledge](https://x.com/elliotarledge))

**正確さと、最適化が時間の経過とともにどのように進行するかを比較します。**

著者によると、RTX PRO 6000 で GLM-5.4 は 3 つの CUDA タスクをすべてクリアし、GLM-5.3 は 1 つだけクリアしました。図では、デコード、fused MoE、sparse attention の進捗を他のモデルと比較しています。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-79-01-f8758415bb2f.jpg" width="520" alt="ソース画像 1 · 3 つのタスクにわたる KernelBench-CUDA の最適化">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-80"></a>
### 事例 80: [KernelBench-Mega最適化の軌跡](https://x.com/elliotarledge/status/2126014667281793521) (作者 [@elliotarledge](https://x.com/elliotarledge))

**初回のスコア計測までの時間と、最終的な高速化倍率を比較します。**

著者の報告によると、GLM-5.4 はスコアを付ける前にプロトタイピングに 5 時間以上費やし、約 14 時間後には 24.5 倍の高速化に達しました。グラフは、その実行を他の 3 つのモデルと比較しています。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-80-01-33e87e439438.jpg" width="520" alt="ソース画像 1 · KernelBench-Mega最適化の軌跡">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-81"></a>
### 事例 81: [雪の温室を描くジオラマの比較](https://x.com/ItsmeAjayKV/status/2126653175168176234) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**同じ3D課題で、シーンの細部と出力トークン数を比べる。**

制作者はGLM-5.4とDeepSeek V4.1 Flash 1017に、画像入力なしで園芸用の作業小屋とガラス温室を作らせた。今回の雪と温室はDeepSeekのほうが好みだったと述べ、出力トークン数はGLM-5.4が81,945、DeepSeekが184,139だったと報告した。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.jpg" width="520" alt="ビデオ 1 · 雪の温室を描くジオラマの比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-28

---

<a id="case-83"></a>
### 事例 83: [2モデルで作ったピクセルアートのジオラマ](https://x.com/ItsmeAjayKV/status/2126896181951291868) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**同じ3D課題で、シーンの配置と操作性を比べる。**

制作者は、ピクセルアート風の3DジオラマでGLM-5.4とDeepSeek V4.1 Flash 1017を比較した。画像入力、エージェント用の実行基盤、ツール呼び出しは使わず、実行時エラーの修正には再試行を認めた。消費トークン数は同程度だったと報告し、空間配置、細部、操作性ではGLM-5.4を好んだ。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.jpg" width="520" alt="ビデオ 1 · 2モデルで作ったピクセルアートのジオラマ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-29

---

<a id="case-84"></a>
### 事例 84: [4モデルによる工場シミュレーションのベンチマーク](https://x.com/AlicanKiraz0/status/2127096004721696994) (作者 [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**オフラインのHTMLシミュレーションで、作業の割り当てとロボット同士の連携を評価する。**

投稿者は4モデルに、機械6台、自律搬送ロボット2台、作業24件を備えた60秒の工場シミュレーションを、オフラインで動く単一のHTMLファイルに実装させた。投稿者の採点では、GLM-5.4が86/100、Gemini 4 Neonが92、GPT-6.2 Solが90、DeepSeek V4.1 Flash 1017が85だった。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.jpg" width="520" alt="ビデオ 1 · 4モデルによる工場シミュレーションのベンチマーク"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4">ビデオを再生する</a>

Type: Benchmark | Date: 2026-11-29

---

<a id="case-85"></a>
### 事例 85: [ピクセルアートで描いた丘の神社の比較](https://x.com/ItsmeAjayKV/status/2127265388920799315) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**同じ3D課題で、ピクセルアートの細部と夜間照明を比べる。**

制作者はGLM-5.4とDeepSeek V4.1 Flash 1017に、ピクセルアートと3Dジオラマを組み合わせる同じ課題を与えた。シーン全体ではGLM-5.4を、夜間照明ではDeepSeekを好んだ。消費トークン数はGLM-5.4が101,916、DeepSeekが206,686だったと報告した。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.jpg" width="520" alt="ビデオ 1 · ピクセルアートで描いた丘の神社の比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-11-30

---

<a id="case-86"></a>
### 事例 86: [Ascend 910Cでの学習最適化ベンチマーク](https://x.com/purshow04/status/2127461327383958006) (作者 [@purshow04](https://x.com/purshow04))

**エージェントが学習を最適化する際の高速化率とモデルのFLOPs利用率を計測する。**

ResearchBoostチームは、Ascend 910Cアクセラレーター8基でLLaVA-1.5-7BのBF16学習を最適化するエージェントを評価した。10時間の比較ではモデルFLOPs利用率（MFU）がGLM-5.4で51.9%、Gemini 4 Neonで56.5%だった。ascend-optを使った別の試行では、GLM-5.4がMFU 59.25%とベースライン比6.84倍の高速化を達成したと報告している。

関連ソースの投稿 · [@XuHuang1031](https://x.com/XuHuang1031/status/2127410116060402098)

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-01-e1f86fd40d9a.jpg" width="520" alt="ソース画像 1 · Ascend 910Cでの学習最適化ベンチマーク"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-02-36aa506b0542.jpg" width="520" alt="ソース画像 2 · Ascend 910Cでの学習最適化ベンチマーク"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-03-6717ba38d4f9.jpg" width="520" alt="ソース画像 3 · Ascend 910Cでの学習最適化ベンチマーク"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-04-b0fc64d06a32.jpg" width="520" alt="ソース画像 4 · Ascend 910Cでの学習最適化ベンチマーク"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-05-acc0cd7415e2.jpg" width="520" alt="ソース画像 5 · Ascend 910Cでの学習最適化ベンチマーク"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-06-3ab6561f52d0.jpg" width="520" alt="ソース画像 6 · Ascend 910Cでの学習最適化ベンチマーク"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-30

---

<a id="case-88"></a>
### 事例 88: [Qoderで山道のドリフトを比較](https://x.com/sashikantsingh_/status/2127606233133883691) (作者 [@sashikantsingh_](https://x.com/sashikantsingh_))

**所要時間を測り、車体や地形の細部も確認する。**

作者はQoderで同じ指示を与えた。Step 5は19分、GLM-5.4は28分だった。作者はStep 5の車体を好み、GLM-5.4のタイヤの煙と斜面の質感も評価した。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.jpg" width="520" alt="ビデオ 1 · Qoderで山道のドリフトを比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-89"></a>
### 事例 89: [ビー玉とドミノの連鎖反応](https://x.com/mikenevermiss/status/2127653511156342824) (作者 [@mikenevermiss](https://x.com/mikenevermiss))

**動きの再現では重力と衝突を確認する。**

作者はStep 5とGLM-5.4に同じ課題を出した。GLM-5.4ではビー玉が坂から浮き、ドミノが滑って互いにめり込んだ。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.jpg" width="520" alt="ビデオ 1 · ビー玉とドミノの連鎖反応"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-90"></a>
### 事例 90: [オープンワールドのハンググライダーゲーム](https://x.com/Mr_Buzzoni/status/2127722538943840301) (作者 [@Mr_Buzzoni](https://x.com/Mr_Buzzoni))

**両方の飛行操作と名所探索を試す。**

作者は両モデルに同じ単一ファイルのThree.jsゲームを求めた。GLM-5.4は15分、Step 5は19分で、Step 5版は最初の試行で動作したと報告した。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.jpg" width="520" alt="ビデオ 1 · オープンワールドのハンググライダーゲーム"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-91"></a>
### 事例 91: [島のラグーンを再現するジオラマ](https://x.com/ItsmeAjayKV/status/2127943011049095610) (作者 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**地形が指示どおりか確認し、出力トークン数を記録する。**

どちらも画像入力、ツール呼び出し、エージェント基盤なしの一回生成。GLM-5.4は島を岸辺に置き、出力は84,038トークン。Step 5は35,074だった。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.jpg" width="520" alt="ビデオ 1 · 島のラグーンを再現するジオラマ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-92"></a>
### 事例 92: [新旧GLMでスキーゲームを比較](https://x.com/Intelligence_ai/status/2128012416877199705) (作者 [@Intelligence_ai](https://x.com/Intelligence_ai))

**人物の描画と標識の向きを確認する。**

DesignArenaがGLM-5.4とGLM-5.3に同じ課題を提示した。GLM-5.4はスキー選手の全身を描いたが、標識を逆向きにした。実行時間は1.2倍、費用は1.3倍だった。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.jpg" width="520" alt="ビデオ 1 · 新旧GLMでスキーゲームを比較"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-93"></a>
### 事例 93: [ワンショットで作る3Dチーター](https://x.com/AIMind_Ai/status/2128012653297651752) (作者 [@AIMind_Ai](https://x.com/AIMind_Ai))

**動物の動きで各部位がつながっているか確認する。**

作者は両モデルに同じ課題を出した。Step 5は約2分で疾走するチーターを作った。GLM-5.4では14分かかり、頭が胴体から離れ、脚が垂れ下がっていた。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.jpg" width="520" alt="ビデオ 1 · ワンショットで作る3Dチーター"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-95"></a>
### 事例 95: [Three.jsで作る川のワニ](https://x.com/LatentOperatorX/status/2128088963038789942) (作者 [@LatentOperatorX](https://x.com/LatentOperatorX))

**モデルの世代比較では実行環境を記録する。**

作者は同じ課題を高推論設定で実行した。Piで動かしたGLM-5.4は28分17秒で1.64ドル、OpenCodeのGLM-5.3は57分02秒で3.75ドルだった。

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.jpg" width="520" alt="ビデオ 1 · Three.jsで作る川のワニ"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.mp4">ビデオを再生する</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-96"></a>
### 事例 96: [Code Arena WebDevの得点](https://x.com/arena/status/2128166903113978057) (作者 [@arena](https://x.com/arena))

**同じ時点のランキングでモデルの世代を比較する。**

ArenaのWebDevでGLM-5.4（Max）は1,692点、GLM-5.3（Max）は1,623点。課題あたりの費用中央値はいずれも1.41ドルだった。

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-96-01-8a1c8bb69441.png" width="520" alt="ソース画像 1 · Code Arena WebDevの得点">

Type: Benchmark | Date: 2026-12-02

---

<a id="related-repositories"></a>
## 関連リポジトリ

- [公式 ZCode リポジトリを探索する](https://github.com/zai-org/ZCode) · デスクトップ、ブラウザ、ターミナル インターフェイスを備えた Z.ai のオープンソース コーディング ワークスペース。

<a id="acknowledge"></a>
## 🙏 謝辞

ここに集められた実験を公開したクリエイターとコミュニティに感謝します。

[@ItsmeAjayKV](https://x.com/ItsmeAjayKV), [@NFT_Chen](https://x.com/NFT_Chen), [@ivanfioravanti](https://x.com/ivanfioravanti), [@heRiverYY](https://x.com/heRiverYY), [@leo114119](https://x.com/leo114119), [@cfenghub](https://x.com/cfenghub), [@superalesha](https://x.com/superalesha), [@kepochnik](https://x.com/kepochnik), [@dragono64v](https://x.com/dragono64v), [@Mr_Salio](https://x.com/Mr_Salio), [@qwjcool](https://x.com/qwjcool), [@niklaslenz_ai](https://x.com/niklaslenz_ai), [@nemumusitocha](https://x.com/nemumusitocha), [@Kmno4Z62942](https://x.com/Kmno4Z62942), [@RezAIT00](https://x.com/RezAIT00), [@mikeluan123](https://x.com/mikeluan123), [@loktar00](https://x.com/loktar00), [@kiteciyuan48037](https://x.com/kiteciyuan48037), [@j4kcdq](https://x.com/j4kcdq), [@xiangning0](https://x.com/xiangning0), [@louszbd](https://x.com/louszbd), [@bijanbowen](https://x.com/bijanbowen), [@izag82161](https://x.com/izag82161), [@askalphaxiv](https://x.com/askalphaxiv), [@gmi_cloud](https://x.com/gmi_cloud), [@AlicanKiraz0](https://x.com/AlicanKiraz0), [@filicroval](https://x.com/filicroval), [@sfxnz](https://x.com/sfxnz), [@notjazii](https://x.com/notjazii), [@simonw](https://x.com/simonw), [@JustinGorya](https://x.com/JustinGorya), [@plotarmordev](https://x.com/plotarmordev), [@mhgd3250905](https://x.com/mhgd3250905), [@bebuu_ai](https://x.com/bebuu_ai), [@SahilPanhotra](https://x.com/SahilPanhotra), [@SPAC89](https://x.com/SPAC89), [@LatentOperatorX](https://x.com/LatentOperatorX), [@aiislove666](https://x.com/aiislove666), [@xiax0603](https://x.com/xiax0603), [@gosrum](https://x.com/gosrum), [@elliotarledge](https://x.com/elliotarledge), [@purshow04](https://x.com/purshow04), [@sashikantsingh_](https://x.com/sashikantsingh_), [@mikenevermiss](https://x.com/mikenevermiss), [@Mr_Buzzoni](https://x.com/Mr_Buzzoni), [@Intelligence_ai](https://x.com/Intelligence_ai), [@AIMind_Ai](https://x.com/AIMind_Ai), [@arena](https://x.com/arena)

出典の訂正や掲載の取り下げをご希望の場合は、元の投稿へのリンクを添えて Issue を作成してください。
