<div align="center">

<a href="https://www.zhipuai.cn/zh/news/164?utm_source=github&utm_medium=banner&utm_campaign=awesome-glm-5-4-use-cases&utm_content=readme_banner"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/banner/glm-5-4-use-cases-banner.png" alt="GLM-5.4 활용 사례 모음" width="760"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE) [![ZCode에서 GLM-5.4 체험](https://img.shields.io/badge/ZCode%EC%97%90%EC%84%9C_GLM--5.4_%EC%B2%B4%ED%97%98-2563EB)](https://zcode.z.ai/en?utm_source=github&utm_medium=badge&utm_campaign=awesome-glm-5-4-use-cases&utm_content=model_try)

[![English](https://img.shields.io/badge/English-111111)](README.md) [![Español](https://img.shields.io/badge/Espa%C3%B1ol-ffb703)](README_es.md) [![Português](https://img.shields.io/badge/Portugu%C3%AAs-2a9d8f)](README_pt.md) [![日本語](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-52b788)](README_ja.md) [![한국어](https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-4ea8de)](README_ko.md) [![Deutsch](https://img.shields.io/badge/Deutsch-f4a261)](README_de.md) [![Français](https://img.shields.io/badge/Fran%C3%A7ais-e76f51)](README_fr.md) [![Türkçe](https://img.shields.io/badge/T%C3%BCrk%C3%A7e-d62828)](README_tr.md) [![繁體中文](https://img.shields.io/badge/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-8338ec)](README_zh-TW.md) [![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-ef476f)](README_zh-CN.md) [![Русский](https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-577590)](README_ru.md)

</div>

## 🍌 소개

창의적인 코딩, 대화형 데모 및 모델 평가를 탐색하는 개발자를 위한 엄선된 GLM-5.4 사용 사례 컬렉션입니다.

작업별로 프로젝트를 찾아보고, 원본 게시물을 따라 맥락을 파악하고, 비교를 통해 다음 실험을 선택하세요.

## 📊 개요

- **선택된 GLM-5.4 케이스 96개** · 57가지 모델 비교와 3D 장면, 애니메이션, 게임 프로토타입, 사이클링 챌린지 및 연구에 대한 내용을 포함합니다.
- 각 항목에는 원본 게시물, 게시 계정, 날짜, 실용적인 내용 및 시각적 증거가 포함됩니다.

> [!NOTE]
> 결과와 런타임은 작성자가 직접 테스트한 결과입니다. 작성자가 다른 도구나 미리 보기 빌드를 사용한 경우 항목은 해당 컨텍스트를 식별합니다.

<a id="quick-start"></a>
## ⚡ 빠른 시작

[ZCode에서 GLM-5.4 체험](https://zcode.z.ai/en?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-glm-5-4-use-cases&utm_content=browser_try). ZCode에서 GLM Coding Plan로 로그인하고 GLM-5.4를 선택한 후 이 컬렉션의 작업을 시작합니다. 실행을 비교하려면 프롬프트, 도구, 추론 설정 및 경과 시간을 기록하십시오.

## 📑 목차

| 사례 | 분류 | 보여 주는 내용 | 유형 |
| --- | --- | --- | --- |
| [주야간 제어가 가능한 소나무 오두막](#case-1) | 3D, 애니메이션 및 영상 | 대화형 조명과 날씨를 사용하여 작은 장면을 생성합니다. | Demo |
| [호주 아웃백 디오라마](#case-2) | 3D, 애니메이션 및 영상 | 애니메이션 동물과 일몰 조명을 사용하여 풍경의 기본 레이아웃을 만듭니다. | Demo |
| [블렌더 달 탐사 애니메이션](#case-3) | 3D, 애니메이션 및 영상 | 코드 기반 애니메이션이 달 탐사 임무를 어떻게 진행하는지 알아보세요. | Demo |
| [용의 관점에서 본 날아다니는 탑](#case-4) | 3D, 애니메이션 및 영상 | 카메라 시점을 중심으로 장면을 생성합니다. | Demo |
| [기계식 시계의 3D 모델](#case-5) | 3D, 애니메이션 및 영상 | 두 번째 모델을 테스트하기 전에 생성된 기계 개체를 검사합니다. | Demo |
| [자카란다 나무가 있는 집 주변의 낮과 밤](#case-6) | 3D, 애니메이션 및 영상 | 조명이 바뀌어도 장면이 일관성을 유지하는지 확인하세요. | Demo |
| [미완성 3D 로켓 발사](#case-7) | 3D, 애니메이션 및 영상 | 복잡한 3D 생성 작업에 대한 시간 제한을 설정합니다. | Limit |
| [플로팅 복셀 타워](#case-8) | 3D, 애니메이션 및 영상 | 다중 객체 복셀 장면에서 다양성을 검사합니다. | Demo |
| [비트 동기화된 입자 애니메이션](#case-9) | 3D, 애니메이션 및 영상 | 생성된 애니메이션이 성능 목표를 충족하는지 확인합니다. | Limit |
| [와이어프레임 토글이 있는 등대](#case-10) | 3D, 애니메이션 및 영상 | 시청자에게 생성된 Three.js 장면의 와이어프레임에 대한 조명 제어 및 토글 기능을 제공합니다. | Demo |
| [원시 WebGL2의 광자 추적 렌더러](#case-11) | 3D, 애니메이션 및 영상 | 외부 라이브러리 없이 그래픽 구현을 요청하세요. | Demo |
| [우주에서 지구로의 비행](#case-12) | 3D, 애니메이션 및 영상 | 행성을 향해 지속적으로 이동하는 카메라로 프로토타입을 만듭니다. | Demo |
| [비오는 편의점 데모](#case-13) | 3D, 애니메이션 및 영상 | 짧은 도시 장면에서 비, 조명, 색상을 검사합니다. | Demo |
| [일본 여행 팝업북](#case-14) | 3D, 애니메이션 및 영상 | 페이지 넘기기 동작을 종이 디오라마로 만들어보세요. | Demo |
| [대화형 3D 조류 관찰](#case-15) | 3D, 애니메이션 및 영상 | 수학적 기하학과 셰이더를 사용하여 클로즈업 3D 야생 동물 장면을 만듭니다. | Demo |
| [해안 도로의 ASCII 애니메이션](#case-16) | 3D, 애니메이션 및 영상 | 긴 생성을 시작하기 전에 모델이 오타를 어떻게 해석하는지 확인하세요. | Limit |
| [Terra Cubus 복셀 행성](#case-17) | 3D, 애니메이션 및 영상 | 6개의 서로 다른 환경을 하나의 대화형 장면에 맞추세요. | Demo |
| [성 참조 이미지 재시도](#case-18) | 3D, 애니메이션 및 영상 | 결과를 판단하기 전에 참조 이미지를 읽었는지 확인하십시오. | Limit |
| [복셀 장면에서 밤에 말을 타고 있는 저승사자](#case-19) | 3D, 애니메이션 및 영상 | 소리와 모션이 포함된 스타일화된 복셀 장면을 생성합니다. | Demo |
| [단일 파일 Li River 및 FPS 프로토타입](#case-20) | 3D, 애니메이션 및 영상 | 대화형 프로토타입을 공유 가능한 HTML 파일로 패키징합니다. | Demo |
| [도쿄 거리를 디지털 방식으로 재현](#case-21) | 3D, 애니메이션 및 영상 | 레이아웃, 조명 및 깊이에 대해 도시 장면을 검토합니다. | Demo |
| [파리 거리 재건](#case-22) | 3D, 애니메이션 및 영상 | 생성된 도시 장면이 의도한 도시로 인식 가능한지 확인합니다. | Demo |
| [Hello! Hello!의 뮤직 비디오 애니메이션](#case-23) | 3D, 애니메이션 및 영상 | 비디오 워크플로의 별도 부분으로 영상과 음악을 조율합니다. | Demo |
| [설경 생성 실패](#case-24) | 3D, 애니메이션 및 영상 | 후속 메시지를 보내면 모델의 첫 번째 시도에서 오류가 해결되는지 확인합니다. | Limit |
| [붉은 도리이가 이어지는 산 정상의 신사](#case-77) | 3D, 애니메이션 및 영상 | 단일 프롬프트에서 대화형 상승을 프로토타입합니다. | Demo |
| [Blender를 활용한 유리 키보드 프로젝트](#case-82) | 3D, 애니메이션 및 영상 | 여러 모델 에이전트와 함께 복잡한 3D 작업을 계획한다. | Demo |
| [점토 질감의 해안 디오라마](#case-87) | 3D, 애니메이션 및 영상 | 한 번의 3D 생성으로 스톱 모션 질감을 구현해 본다. | Demo |
| [복셀 탑 정원](#case-94) | 3D, 애니메이션 및 영상 | 오래 걸린 생성에서도 장면의 세부 표현을 확인한다. | Demo |
| [빠른 펠리칸 사이클링 테스트](#case-25) | 자전거 테스트 | 작은 시각적 작업을 사용하여 첫 번째 결과를 검사합니다. | Demo |
| [펠리칸 애니메이션의 뒤로 페달링](#case-26) | 자전거 테스트 | 애니메이션에서 순환 동작의 방향을 검사합니다. | Limit |
| [4번의 반복 후 자전거를 타는 펠리컨](#case-27) | 자전거 테스트 | 반복되는 생성이 배송 시간에 어떤 영향을 미치는지 추적합니다. | Demo |
| [중국 북동부에서 남극까지 펠리컨 사이클링](#case-28) | 자전거 테스트 | 캐릭터가 경로를 따라 진행됨에 따라 여러 사용자 인터페이스 표시기를 함께 업데이트합니다. | Demo |
| [Brickworld 게임 프로토타입](#case-29) | 게임 시제품 | 명확한 결승선이 있는 짧은 게임을 만드세요. | Demo |
| [볼링 공포 게임](#case-30) | 게임 시제품 | Blender와 Godot를 사용하여 게임의 프로토타입을 만들어 보세요. | Demo |
| [택배 라이더 게임 프로토타입](#case-31) | 게임 시제품 | 게임플레이 중에 카메라 시점을 변경해 보세요. | Demo |
| [코드로 생성된 사자춤 게임](#case-32) | 게임 시제품 | 코드로 생성된 아트와 사운드로 3D 게임을 제작해 보세요. | Demo |
| [새벽에 트레일 러닝 비디오 게임](#case-33) | 게임 시제품 | 트레일 러닝 게임의 모양과 움직임을 프로토타입해 보세요. | Demo |
| [미완성 복셀 샌드박스 프로토타입](#case-34) | 게임 시제품 | 빌드가 일찍 중지되면 중간 영상을 검토하세요. | Limit |
| [연구 논문을 설명하는 2분짜리 동영상](#case-35) | 업무 및 연구 | 짧은 설명 동영상으로 연구 논문을 요약합니다. | Integration |
| [크리스마스 파크 아이스링크](#case-36) | 모델 비교 | 모델이 단일 요청으로 복잡한 아이소메트릭 장면을 생성하는 방법을 비교해 보세요. | Evaluation |
| [3D 모델링 품질 및 런타임](#case-37) | 모델 비교 | 시각적 품질과 경과 시간을 함께 비교하세요. | Evaluation |
| [화물선 전복 시뮬레이션](#case-38) | 모델 비교 | 파도, 배에 범람하는 물, 다양한 무작위 시드에서의 충돌을 평가합니다. | Benchmark |
| [대나무 숲과 팬더 디오라마](#case-39) | 모델 비교 | 안개, 지형 경사 및 물체의 가시성을 비교하려면 동일한 프롬프트를 사용하십시오. | Evaluation |
| [일본 마을의 벚꽃](#case-40) | 모델 비교 | 동일한 아이소메트릭 구성에 대한 두 가지 해석을 비교합니다. | Evaluation |
| [Opus 5.5와 자전거를 타는 펠리칸 비교](#case-41) | 모델 비교 | 두 모델 모두 동일한 프롬프트를 수신할 때 두 모델의 생성 비용을 추적합니다. | Evaluation |
| [컨셉카 모델링 챌린지](#case-42) | 모델 비교 | 같은 내용으로 분위기와 세계 건설을 비교해 보세요. | Evaluation |
| [동일한 프롬프트에서 HungerG와 GLM](#case-43) | 모델 비교 | 각 모델이 제공하는 가장 높은 추론 설정에서 경과 시간과 소비된 토큰 수를 비교합니다. | Evaluation |
| [Winterlicht 크리스마스 디오라마](#case-44) | 모델 비교 | 시각적 개체를 비교할 때 후속 수정 사항과 대기 시간을 고려하세요. | Evaluation |
| [로켓 구동 Tesla SVG](#case-45) | 모델 비교 | 피사계 심도, 로켓 배기가스 및 구성을 비교해 보세요. | Evaluation |
| [동일한 프롬프트로 물 렌더링 비교](#case-46) | 모델 비교 | 하나의 요청으로 생성된 수면의 재질과 반사를 비교합니다. | Evaluation |
| [네 가지 GLM 버전에서 자전거를 타는 펠리칸](#case-47) | 모델 비교 | 동일한 그리기 과제를 사용하여 릴리스 간 변경 사항을 찾아보세요. | Evaluation |
| [ZCode에서 생성된 도면 모음](#case-48) | 모델 비교 | 경과 시간과 토큰 사용량을 추적하면서 다양한 개체의 그림을 비교하세요. | Evaluation |
| [유리잔을 넘어뜨리는 복셀 고양이](#case-49) | 모델 비교 | 여러 모델 세대에 걸쳐 동일한 장면을 사용하여 동작을 평가합니다. | Evaluation |
| [두 가지 모델의 게임 플레이 가능성](#case-50) | 모델 비교 | 게임의 각 버전을 플레이하고, 개체가 어떻게 작동하는지 테스트하고, 각 빌드를 생성하는 데 걸리는 시간을 비교하세요. | Evaluation |
| [던전 게임 프로토타입](#case-51) | 모델 비교 | 동일한 던전 컨셉의 두 모델을 비교해보세요. | Evaluation |
| [해바라기 위의 벌](#case-52) | 모델 비교 | 작은 자연 장면에서 두 모델 출력을 비교합니다. | Evaluation |
| [Tiger Reef 복셀 장면](#case-53) | 모델 비교 | 기하학적 정확성과 복셀 디테일의 균형을 맞추세요. | Evaluation |
| [깨진 어항의 시뮬레이션](#case-54) | 모델 비교 | 시뮬레이션된 동작을 비교하기 전에 생성된 각 시뮬레이션 페이지가 열리는지 확인하세요. | Limit |
| [소형 미래형 레이싱 게임 프로토타입](#case-55) | 모델 비교 | 두 모델이 어떻게 소규모 레이싱 게임을 진행하는지 비교해 보세요. | Evaluation |
| [벚꽃농구장](#case-56) | 모델 비교 | 그림으로 그린 야경을 비교하고 제작 시간을 기록해 보세요. | Evaluation |
| [세 모델이 애니메이션으로 제작한 자전거를 타는 펠리칸](#case-57) | 모델 비교 | 세 가지 모델의 애니메이션 출력을 하나의 요약으로 비교해 보세요. | Evaluation |
| [GLM과 DeepSeek 프런트엔드 비교](#case-58) | 모델 비교 | 새 모델을 설정된 프런트엔드 기준과 비교합니다. | Evaluation |
| [단일 HTML 파일에 자전거를 타고 있는 공작](#case-59) | 모델 비교 | 깃털 디테일, 자전거 기하학, 시각적 구성을 비교해 보세요. | Evaluation |
| [두 가지 GLM 버전의 게임 Frogger](#case-60) | 모델 비교 | 동일한 게임플레이 프롬프트에서 생성된 캐릭터 스프라이트와 애니메이션을 비교해 보세요. | Evaluation |
| [Gaussian Splat로 렌더링한 눈 덮인 마을](#case-61) | 모델 비교 | 같은 눈 덮인 마을의 시각적 처리를 비교해 보세요. | Evaluation |
| [ZCode의 비오는 편의점](#case-62) | 모델 비교 | 다양한 설정에서 젖은 표면 반사와 조명을 비교해 보세요. | Evaluation |
| [한 번의 요청으로 생성된 떠다니는 섬과 물](#case-63) | 모델 비교 | 한번의 요청에 모델이 구조를 완성하고 자연스럽게 물을 연결하는지 비교해보세요. | Evaluation |
| [4개 모델의 3D 장면 품질](#case-64) | 모델 비교 | 각 모델에서 사용되는 추론 설정과 함께 렌더링된 장면을 평가합니다. | Evaluation |
| [유리 기계식 공작 애니메이션](#case-65) | 모델 비교 | 동일한 SVG 작업에서 머티리얼 렌더링과 런타임을 비교해 보세요. | Evaluation |
| [두 가지 GLM 버전으로 애니메이션된 문워크 댄스](#case-66) | 모델 비교 | 작업 설정을 동일하게 유지하면서 경과 시간과 생성 비용을 비교하세요. | Evaluation |
| [ZCode에서 자전거를 타는 펠리칸과 Gemini 비교](#case-67) | 모델 비교 | 환경 구성을 캐릭터 및 자전거 세부 사항과 비교해보세요. | Evaluation |
| [GLM-5.3 및 5.4에서 자전거를 타는 펠리칸](#case-68) | 모델 비교 | 두 릴리스가 동일한 시각적 테스트에 어떻게 접근하는지 확인하세요. | Evaluation |
| [대성당, 이중 나선 도서관 및 터빈](#case-69) | 모델 비교 | 건축과 기계 분야의 기하학을 비교해보세요. | Evaluation |
| [레몬 나무 아래 SVG 피아노 애니메이션](#case-70) | 모델 비교 | 하나의 개요로 평면 일러스트레이션과 입체적 스테이징을 비교해 보세요. | Evaluation |
| [자전거를 타고 있는 호주 캥거루의 SVG](#case-71) | 모델 비교 | 자전거를 타는 캐릭터의 애니메이션에 대한 두 가지 GLM 모델 버전을 비교합니다. | Evaluation |
| [달 풍력 터빈 애니메이션](#case-72) | 모델 비교 | 생성된 설계가 물리적 전제를 충족하는지 확인합니다. | Evaluation |
| [실내 경주장 비교](#case-73) | 모델 비교 | 트랙 레이아웃, 환경 조명, 장면 구성을 비교해 보세요. | Evaluation |
| [밤에는 빛나는 버섯](#case-74) | 모델 비교 | 동일한 프롬프트를 사용하여 야간 장면에서 두 모델을 비교합니다. | Evaluation |
| [실패한 기준선이 있는 3개 모델 장면](#case-75) | 모델 비교 | 가시적 비교와 함께 사용 가능한 결과를 생성하지 못한 문서 모델 실행. | Evaluation |
| [수상 비행기 렌더링 비교](#case-76) | 모델 비교 | 생성된 장면에서 물, 항공기 형태 및 프레임을 비교합니다. | Evaluation |
| [Terminal-Bench 4.0 모델 비교](#case-78) | 모델 비교 | 서로 다른 세대의 모델이 터미널 작업에서 얻은 점수를 비교합니다. | Benchmark |
| [세 가지 작업에 걸친 KernelBench-CUDA 최적화](#case-79) | 모델 비교 | 정확성과 시간 경과에 따른 최적화 진행 방식을 비교하세요. | Benchmark |
| [KernelBench-Mega 최적화 궤적](#case-80) | 모델 비교 | 첫 점수가 나오기까지 걸린 시간과 최종 속도 향상 배율을 비교합니다. | Benchmark |
| [눈 덮인 온실 디오라마 비교](#case-81) | 모델 비교 | 같은 3D 과제에서 장면의 세부 표현과 출력 토큰 수를 비교한다. | Evaluation |
| [두 모델로 만든 픽셀 아트 디오라마](#case-83) | 모델 비교 | 같은 3D 과제에서 장면 배치와 조작 방식을 비교한다. | Evaluation |
| [네 모델의 공장 시뮬레이션 벤치마크](#case-84) | 모델 비교 | 오프라인 HTML 시뮬레이션에서 작업 스케줄링과 로봇 간 협업을 평가한다. | Benchmark |
| [픽셀 아트 언덕 신사 비교](#case-85) | 모델 비교 | 같은 3D 과제에서 픽셀 아트의 세부 표현과 야간 조명을 비교한다. | Evaluation |
| [Ascend 910C에서의 학습 최적화 벤치마크](#case-86) | 모델 비교 | 에이전트가 학습을 최적화할 때 속도 향상과 모델 FLOPs 활용률을 측정한다. | Benchmark |
| [Qoder 산길 드리프트 비교](#case-88) | 모델 비교 | 생성 시간과 차량 및 지형의 세부 표현을 살핀다. | Evaluation |
| [구슬과 도미노 연쇄 반응](#case-89) | 모델 비교 | 움직임을 평가할 때 중력과 충돌을 확인한다. | Evaluation |
| [오픈 월드 행글라이더 게임](#case-90) | 모델 비교 | 두 결과에서 비행 조작과 랜드마크 탐색을 시험한다. | Evaluation |
| [섬과 석호 디오라마 비교](#case-91) | 모델 비교 | 요청한 지형과 출력 토큰 수를 확인한다. | Evaluation |
| [두 GLM 버전으로 스키 게임 비교](#case-92) | 모델 비교 | 캐릭터의 형태와 표지판 방향을 확인한다. | Evaluation |
| [한 번에 생성한 3D 치타 비교](#case-93) | 모델 비교 | 캐릭터가 움직일 때 신체 부위가 연결돼 있는지 본다. | Evaluation |
| [Three.js 강물 속 악어 장면](#case-95) | 모델 비교 | 모델 버전을 비교할 때 에이전트 실행 환경을 기록한다. | Evaluation |
| [Code Arena WebDev 점수](#case-96) | 모델 비교 | 같은 순위표 시점에서 세대별 모델을 비교한다. | Benchmark |

| 섹션 | 용도 |
| --- | --- |
| [관련 저장소](#related-repositories) | 공식 ZCode 소스 저장소 찾기 |
| [빠른 시작](#quick-start) | GLM-5.4 작업을 위한 공식 도구를 엽니다. |
| [감사의 말](#acknowledge) | 크레딧 찾기 및 수정 요청 |

## 🎨 3D, 애니메이션 및 영상

<a id="case-1"></a>
### 사례 1: [주야간 제어가 가능한 소나무 오두막](https://x.com/ItsmeAjayKV/status/2125615300825796878) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**대화형 조명과 날씨를 사용하여 작은 장면을 생성합니다.**

저자는 오두막이 있는 원샷 아이소메트릭 소나무 숲을 보여주고 오두막이 너무 작아 보인다고 지적합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.webp" width="520" alt="비디오 1 · 주야간 제어가 가능한 소나무 오두막"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-2"></a>
### 사례 2: [호주 아웃백 디오라마](https://x.com/ItsmeAjayKV/status/2125488015292383643) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**애니메이션 동물과 일몰 조명을 사용하여 풍경의 기본 레이아웃을 만듭니다.**

이 장면에서는 점프하는 캥거루, 에뮤, 마른 개울 바닥을 보여줍니다. 작성자는 모델이 소비한 토큰 수를 보고합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.webp" width="520" alt="비디오 1 · 호주 아웃백 디오라마"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-3"></a>
### 사례 3: [블렌더 달 탐사 애니메이션](https://x.com/NFT_Chen/status/2125277324954505223) (제작자 [@NFT_Chen](https://x.com/NFT_Chen))

**코드 기반 애니메이션이 달 탐사 임무를 어떻게 진행하는지 알아보세요.**

재게시물에서는 발사, 도킹, 문워크 및 로버 장면을 Blender를 사용하는 GLM-5.4에 기인합니다. 게시 계정은 공유 영상의 출처입니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.webp" width="520" alt="비디오 1 · 블렌더 달 탐사 애니메이션"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-4"></a>
### 사례 4: [용의 관점에서 본 날아다니는 탑](https://x.com/ItsmeAjayKV/status/2125185061159137375) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**카메라 시점을 중심으로 장면을 생성합니다.**

저자는 ZCode 장면을 공유하고 이를 생성하는 데 외부 도구가 사용되지 않았다고 말합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.webp" width="520" alt="비디오 1 · 용의 관점에서 본 날아다니는 탑"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-5"></a>
### 사례 5: [기계식 시계의 3D 모델](https://x.com/ivanfioravanti/status/2125159992542335190) (제작자 [@ivanfioravanti](https://x.com/ivanfioravanti))

**두 번째 모델을 테스트하기 전에 생성된 기계 개체를 검사합니다.**

제작자는 두 개의 미디어 첨부 파일에서 GLM-5.4 시계를 보여주며 당시 비교 작업이 진행 중이었다고 말했습니다.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.webp" width="520" alt="비디오 1 · 기계식 시계의 3D 모델"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4">비디오 재생</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-02-fcfdadcbcfd3.webp" width="520" alt="소스 이미지 2 · 기계식 시계의 3D 모델"></td></tr>
</table>

Type: Demo | Date: 2026-11-24

---

<a id="case-6"></a>
### 사례 6: [자카란다 나무가 있는 집 주변의 낮과 밤](https://x.com/NFT_Chen/status/2125138973614088267) (제작자 [@NFT_Chen](https://x.com/NFT_Chen))

**조명이 바뀌어도 장면이 일관성을 유지하는지 확인하세요.**

영상에는 조명이 낮부터 저녁, 밤까지 이동하면서 흰색 외관과 자카란다 나무가 담겨 있습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.webp" width="520" alt="비디오 1 · 자카란다 나무가 있는 집 주변의 낮과 밤"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-7"></a>
### 사례 7: [미완성 3D 로켓 발사](https://x.com/heRiverYY/status/2125114693505400843) (제작자 [@heRiverYY](https://x.com/heRiverYY))

**복잡한 3D 생성 작업에 대한 시간 제한을 설정합니다.**

작가는 약 3시간 12분 만에 멈춰서 미완성된 발사 장면을 스크린샷과 영상으로 공개했다.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.webp" width="520" alt="비디오 1 · 미완성 3D 로켓 발사"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4">비디오 재생</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-02-ae4f04a44a46.webp" width="520" alt="소스 이미지 2 · 미완성 3D 로켓 발사"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-03-bd132f696e2b.webp" width="520" alt="소스 이미지 3 · 미완성 3D 로켓 발사"></td></tr>
</table>

Type: Limit | Date: 2026-11-24

---

<a id="case-8"></a>
### 사례 8: [플로팅 복셀 타워](https://x.com/leo114119/status/2125016798190027262) (제작자 [@leo114119](https://x.com/leo114119))

**다중 객체 복셀 장면에서 다양성을 검사합니다.**

결과 장면에는 7개의 떠 있는 건물과 새가 포함됩니다. 창조자는 오랜 세대의 시간을 외친다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.webp" width="520" alt="비디오 1 · 플로팅 복셀 타워"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-9"></a>
### 사례 9: [비트 동기화된 입자 애니메이션](https://x.com/cfenghub/status/2125011513195082204) (제작자 [@cfenghub](https://x.com/cfenghub))

**생성된 애니메이션이 성능 목표를 충족하는지 확인합니다.**

저자는 Three.js 및 GLSL를 사용하여 300만 개의 동기화된 입자를 목표로 했으며 기록된 데모가 100만 개로 실행되었다고 보고합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.webp" width="520" alt="비디오 1 · 비트 동기화된 입자 애니메이션"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4">비디오 재생</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-10"></a>
### 사례 10: [와이어프레임 토글이 있는 등대](https://x.com/ItsmeAjayKV/status/2124978706586477050) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**시청자에게 생성된 Three.js 장면의 와이어프레임에 대한 조명 제어 및 토글 기능을 제공합니다.**

제작자는 등대와 다양한 조명 설정을 갖춘 작은 집이 포함된 단일 장면을 공유합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.webp" width="520" alt="비디오 1 · 와이어프레임 토글이 있는 등대"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-11"></a>
### 사례 11: [원시 WebGL2의 광자 추적 렌더러](https://x.com/superalesha/status/2124930242972156027) (제작자 [@superalesha](https://x.com/superalesha))

**외부 라이브러리 없이 그래픽 구현을 요청하세요.**

저자는 GLM-5.4가 처음부터 OpenCode에 두 개의 원시 WebGL2 장면을 구축하고 시각적 출력을 공유한다고 보고합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.webp" width="520" alt="비디오 1 · 원시 WebGL2의 광자 추적 렌더러"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-12"></a>
### 사례 12: [우주에서 지구로의 비행](https://x.com/kepochnik/status/2124911437772669313) (제작자 [@kepochnik](https://x.com/kepochnik))

**행성을 향해 지속적으로 이동하는 카메라로 프로토타입을 만듭니다.**

작성자는 결과 플라이인을 게시하고 44분 실행을 보고합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.webp" width="520" alt="비디오 1 · 우주에서 지구로의 비행"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-13"></a>
### 사례 13: [비오는 편의점 데모](https://x.com/dragono64v/status/2124819635828887944) (제작자 [@dragono64v](https://x.com/dragono64v))

**짧은 도시 장면에서 비, 조명, 색상을 검사합니다.**

여러 게시물이 동일한 데모를 공유하고 GLM-5.4에 귀속됩니다. 한 계정은 추론 설정이 가장 높은 긴 생성 시간을 보고합니다.

관련 소스 게시물 · [@BilalGreyrat](https://x.com/BilalGreyrat/status/2124884777501172045), [@itsfazley](https://x.com/itsfazley/status/2124885765528453299)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.webp" width="520" alt="비디오 1 · 비오는 편의점 데모"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-14"></a>
### 사례 14: [일본 여행 팝업북](https://x.com/ivanfioravanti/status/2124884426072916153) (제작자 [@ivanfioravanti](https://x.com/ivanfioravanti))

**페이지 넘기기 동작을 종이 디오라마로 만들어보세요.**

제작자는 가능한 최고의 추론 설정을 사용하여 일본 여행에 대한 애니메이션 팝업북을 만들었습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.webp" width="520" alt="비디오 1 · 일본 여행 팝업북"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-15"></a>
### 사례 15: [대화형 3D 조류 관찰](https://x.com/Mr_Salio/status/2124838731345453467) (제작자 [@Mr_Salio](https://x.com/Mr_Salio))

**수학적 기하학과 셰이더를 사용하여 클로즈업 3D 야생 동물 장면을 만듭니다.**

Z.ai는 夜神不说话의 작업을 인정합니다. 출시 데모는 수학적 기하학과 사용자 정의 GLSL 셰이더를 사용하며 링크된 X 게시물은 데모를 공유합니다.

관련 소스 게시물 · [@chetaslua](https://x.com/chetaslua/status/2124830505413829082), [@ai_for_success](https://x.com/ai_for_success/status/2124820522873786512)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.webp" width="520" alt="비디오 1 · 대화형 3D 조류 관찰"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4">비디오 재생</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.webp" width="520" alt="비디오 2 · 대화형 3D 조류 관찰"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4">비디오 재생</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.webp" width="520" alt="비디오 3 · 대화형 3D 조류 관찰"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4">비디오 재생</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-16"></a>
### 사례 16: [해안 도로의 ASCII 애니메이션](https://x.com/qwjcool/status/2124823187016020441) (제작자 [@qwjcool](https://x.com/qwjcool))

**긴 생성을 시작하기 전에 모델이 오타를 어떻게 해석하는지 확인하세요.**

제작자는 6시간 이상 후에 GLM-5.4가 자동차만 포함된 장면을 생성하고 경과 시간을 이전 Gemini 실행과 비교한다고 보고합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.webp" width="520" alt="비디오 1 · 해안 도로의 ASCII 애니메이션"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4">비디오 재생</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-17"></a>
### 사례 17: [Terra Cubus 복셀 행성](https://x.com/niklaslenz_ai/status/2124813394129633627) (제작자 [@niklaslenz_ai](https://x.com/niklaslenz_ai))

**6개의 서로 다른 환경을 하나의 대화형 장면에 맞추세요.**

제작자는 하나의 프롬프트에서 6면 행성을 생성하고 카메라 컨트롤을 별도로 조정한다고 보고합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.webp" width="520" alt="비디오 1 · Terra Cubus 복셀 행성"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-18"></a>
### 사례 18: [성 참조 이미지 재시도](https://x.com/nemumusitocha/status/2124803805342826658) (제작자 [@nemumusitocha](https://x.com/nemumusitocha))

**결과를 판단하기 전에 참조 이미지를 읽었는지 확인하십시오.**

작성자는 이미지가 읽히지 않았다는 것을 확인한 후 작업을 다시 실행했습니다. 그들은 두 가지 시도를 모두 보여주고 게이트 위에 남아 있는 문제를 지적합니다.

관련 소스 게시물 · [@nemumusitocha](https://x.com/nemumusitocha/status/2124752890611040543)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.webp" width="520" alt="비디오 1 · 성 참조 이미지 재시도"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4">비디오 재생</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-02-7e290f4805a6.webp" width="520" alt="소스 이미지 2 · 성 참조 이미지 재시도"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-03-e8db5a779bda.webp" width="520" alt="소스 이미지 3 · 성 참조 이미지 재시도"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-04-6b1f1c365372.webp" width="520" alt="소스 이미지 4 · 성 참조 이미지 재시도"></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.webp" width="520" alt="비디오 5 · 성 참조 이미지 재시도"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4">비디오 재생</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-06-b6c89ea90bf4.webp" width="520" alt="소스 이미지 6 · 성 참조 이미지 재시도"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-07-c3a371cdc197.webp" width="520" alt="소스 이미지 7 · 성 참조 이미지 재시도"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-08-4ba7d5625ac5.webp" width="520" alt="소스 이미지 8 · 성 참조 이미지 재시도"></td></tr>
</table>

Type: Limit | Date: 2026-11-23

---

<a id="case-19"></a>
### 사례 19: [복셀 장면에서 밤에 말을 타고 있는 저승사자](https://x.com/ivanfioravanti/status/2124793951546691814) (제작자 [@ivanfioravanti](https://x.com/ivanfioravanti))

**소리와 모션이 포함된 스타일화된 복셀 장면을 생성합니다.**

제작자는 해당 장면에 달빛, 긴 그림자, 캐릭터 애니메이션을 위한 완전한 설정 및 사운드트랙이 포함되었다고 말했습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.webp" width="520" alt="비디오 1 · 복셀 장면에서 밤에 말을 타고 있는 저승사자"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-20"></a>
### 사례 20: [단일 파일 Li River 및 FPS 프로토타입](https://x.com/Kmno4Z62942/status/2124760751843991771) (제작자 [@Kmno4Z62942](https://x.com/Kmno4Z62942))

**대화형 프로토타입을 공유 가능한 HTML 파일로 패키징합니다.**

제작자는 형식 제약 조건으로 단일 파일 HTML을 사용하여 미리 보기 빌드에서 Li River 장면과 1인칭 게임을 테스트했다고 보고합니다.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-01-404783abaef7.webp" width="520" alt="소스 이미지 1 · 단일 파일 Li River 및 FPS 프로토타입"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-02-bc2f2feee4b3.webp" width="520" alt="소스 이미지 2 · 단일 파일 Li River 및 FPS 프로토타입"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-03-af66ca84178a.webp" width="520" alt="소스 이미지 3 · 단일 파일 Li River 및 FPS 프로토타입"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-04-54aa8e842fd4.webp" width="520" alt="소스 이미지 4 · 단일 파일 Li River 및 FPS 프로토타입"></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-21"></a>
### 사례 21: [도쿄 거리를 디지털 방식으로 재현](https://x.com/RezAIT00/status/2124755397034578258) (제작자 [@RezAIT00](https://x.com/RezAIT00))

**레이아웃, 조명 및 깊이에 대해 도시 장면을 검토합니다.**

제작자는 도쿄 거리의 GLM-5.4 영상을 공유하고 소스 게시물에서 빌드에 대해 논의합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.webp" width="520" alt="비디오 1 · 도쿄 거리를 디지털 방식으로 재현"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-22"></a>
### 사례 22: [파리 거리 재건](https://x.com/RezAIT00/status/2124754993353719994) (제작자 [@RezAIT00](https://x.com/RezAIT00))

**생성된 도시 장면이 의도한 도시로 인식 가능한지 확인합니다.**

크리에이터는 GLM-5.4로 생성된 파리 장면의 영상을 게시합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.webp" width="520" alt="비디오 1 · 파리 거리 재건"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-23"></a>
### 사례 23: [Hello! Hello!의 뮤직 비디오 애니메이션](https://x.com/mikeluan123/status/2124727805409980521) (제작자 [@mikeluan123](https://x.com/mikeluan123))

**비디오 워크플로의 별도 부분으로 영상과 음악을 조율합니다.**

Mike Luan는 제작에 GLM-5.4를 사용하고 HTML과 Canvas로 비주얼을 렌더링했으며 사운드트랙에는 별도의 음악 생성 모델을 사용했습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.webp" width="520" alt="비디오 1 · Hello! Hello!의 뮤직 비디오 애니메이션"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-24"></a>
### 사례 24: [설경 생성 실패](https://x.com/loktar00/status/2124765267066491329) (제작자 [@loktar00](https://x.com/loktar00))

**후속 메시지를 보내면 모델의 첫 번째 시도에서 오류가 해결되는지 확인합니다.**

저자는 첫 번째 시도 오류를 공유하고 후속 시도에 대해 설명합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.webp" width="520" alt="비디오 1 · 설경 생성 실패"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4">비디오 재생</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-77"></a>
### 사례 77: [붉은 도리이가 이어지는 산 정상의 신사](https://x.com/ItsmeAjayKV/status/2125926039800943087) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**단일 프롬프트에서 대화형 상승을 프로토타입합니다.**

작성자에 따르면 GLM-5.4는 시각 입력, 에이전트 실행 환경, 도구 호출 없이 프롬프트 하나로 이 장면을 만들었습니다. 영상에는 붉은 도리이가 산 정상의 신사까지 이어집니다. 작성자는 오르는 동작의 애니메이션과 효과음도 생성됐다고 보고했습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.jpg" width="520" alt="비디오 1 · 붉은 도리이가 이어지는 산 정상의 신사"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-26

---

<a id="case-82"></a>
### 사례 82: [Blender를 활용한 유리 키보드 프로젝트](https://x.com/dragono64v/status/2126722064455451050) (제작자 [@dragono64v](https://x.com/dragono64v))

**여러 모델 에이전트와 함께 복잡한 3D 작업을 계획한다.**

제작자에 따르면 GLM-5.4가 프로젝트를 계획하고 다른 GLM-5.4 에이전트에 작업을 나눠 맡겼으며, 키보드의 일부를 Blender로 모델링했다. 제작자는 렌더링을 포함해 18시간 31분이 걸렸고 토큰 5억 3,000만 개를 사용했다고 밝혔다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.jpg" width="520" alt="비디오 1 · Blender를 활용한 유리 키보드 프로젝트"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-28

---

<a id="case-87"></a>
### 사례 87: [점토 질감의 해안 디오라마](https://x.com/ItsmeAjayKV/status/2127603348488822803) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**한 번의 3D 생성으로 스톱 모션 질감을 구현해 본다.**

제작자는 시각 입력, 도구 호출, 에이전트 실행 환경 없이 GLM-5.4로 한 번에 생성했으며 87,861토큰을 썼다고 밝혔다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.jpg" width="520" alt="비디오 1 · 점토 질감의 해안 디오라마"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.mp4">비디오 재생</a>

Type: Demo | Date: 2026-12-01

---

<a id="case-94"></a>
### 사례 94: [복셀 탑 정원](https://x.com/notjazii/status/2128071462351479277) (제작자 [@notjazii](https://x.com/notjazii))

**오래 걸린 생성에서도 장면의 세부 표현을 확인한다.**

제작자는 GLM-5.4로 정원을 만드는 데 약 90분이 걸렸고 결과가 의도에 미치지 못했다고 밝혔다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.jpg" width="520" alt="비디오 1 · 복셀 탑 정원"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.mp4">비디오 재생</a>

Type: Demo | Date: 2026-12-02

---

## 🚲 자전거 테스트

<a id="case-25"></a>
### 사례 25: [빠른 펠리칸 사이클링 테스트](https://x.com/kiteciyuan48037/status/2125475044331839732) (제작자 [@kiteciyuan48037](https://x.com/kiteciyuan48037))

**작은 시각적 작업을 사용하여 첫 번째 결과를 검사합니다.**

작성자는 스크린샷을 GLM-5.4 펠리칸 테스트로 식별합니다.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-25-01-e41f81c4dac1.webp" width="520" alt="소스 이미지 1 · 빠른 펠리칸 사이클링 테스트">

Type: Demo | Date: 2026-11-25

---

<a id="case-26"></a>
### 사례 26: [펠리칸 애니메이션의 뒤로 페달링](https://x.com/j4kcdq/status/2124777153984381252) (제작자 [@j4kcdq](https://x.com/j4kcdq))

**애니메이션에서 순환 동작의 방향을 검사합니다.**

저자는 달리 인식할 수 있는 자전거 장면에서 다리가 뒤로 페달을 밟고 있다는 점을 지적합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.webp" width="520" alt="비디오 1 · 펠리칸 애니메이션의 뒤로 페달링"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4">비디오 재생</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-27"></a>
### 사례 27: [4번의 반복 후 자전거를 타는 펠리컨](https://x.com/xiangning0/status/2124763740713435563) (제작자 [@xiangning0](https://x.com/xiangning0))

**반복되는 생성이 배송 시간에 어떤 영향을 미치는지 추적합니다.**

저자는 모델이 네 가지 버전을 반복했으며 최종 애니메이션을 반환하는 데 1시간 이상이 걸렸다고 보고합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.webp" width="520" alt="비디오 1 · 4번의 반복 후 자전거를 타는 펠리컨"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-28"></a>
### 사례 28: [중국 북동부에서 남극까지 펠리컨 사이클링](https://x.com/NFT_Chen/status/2124740212744192088) (제작자 [@NFT_Chen](https://x.com/NFT_Chen))

**캐릭터가 경로를 따라 진행됨에 따라 여러 사용자 인터페이스 표시기를 함께 업데이트합니다.**

제작자는 장면이 변경됨에 따라 거리, 온도, 경로 지도 및 진행률 표시줄을 업데이트하는 대화형 페이지를 표시합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.webp" width="520" alt="비디오 1 · 중국 북동부에서 남극까지 펠리컨 사이클링"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-23

---

## 🎮 게임 시제품

<a id="case-29"></a>
### 사례 29: [Brickworld 게임 프로토타입](https://x.com/louszbd/status/2124763783805694457) (제작자 [@louszbd](https://x.com/louszbd))

**명확한 결승선이 있는 짧은 게임을 만드세요.**

제작자는 플레이어가 로켓 발사대에 도달하면 종료되는 게임을 설명합니다. 영상에는 지도, 지점, 목표가 나와 있습니다.

관련 소스 게시물 · [@testingcatalog](https://x.com/testingcatalog/status/2124825630852194638), [@karanC_12](https://x.com/karanC_12/status/2124772516401168823)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.webp" width="520" alt="비디오 1 · Brickworld 게임 프로토타입"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4">비디오 재생</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.webp" width="520" alt="비디오 2 · Brickworld 게임 프로토타입"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4">비디오 재생</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-30"></a>
### 사례 30: [볼링 공포 게임](https://x.com/bijanbowen/status/2125460689015980038) (제작자 [@bijanbowen](https://x.com/bijanbowen))

**Blender와 Godot를 사용하여 게임의 프로토타입을 만들어 보세요.**

제작자는 두 도구의 이름을 모두 지정하고 GLM-5.4 지원 빌드의 게임 플레이 장면을 공유합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.webp" width="520" alt="비디오 1 · 볼링 공포 게임"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-31"></a>
### 사례 31: [택배 라이더 게임 프로토타입](https://x.com/loktar00/status/2125102425824710670) (제작자 [@loktar00](https://x.com/loktar00))

**게임플레이 중에 카메라 시점을 변경해 보세요.**

게임 제작자는 예상치 못한 관점 변화를 언급하고 실행 중인 프로토타입에서 이를 보여줍니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.webp" width="520" alt="비디오 1 · 택배 라이더 게임 프로토타입"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-32"></a>
### 사례 32: [코드로 생성된 사자춤 게임](https://x.com/leo114119/status/2125022416787415452) (제작자 [@leo114119](https://x.com/leo114119))

**코드로 생성된 아트와 사운드로 3D 게임을 제작해 보세요.**

저자는 기존 이미지나 오디오 파일 없이 장면, 캐릭터 동작 및 타악기를 만들고 게임을 1MB 미만으로 유지한다고 보고합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.webp" width="520" alt="비디오 1 · 코드로 생성된 사자춤 게임"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-33"></a>
### 사례 33: [새벽에 트레일 러닝 비디오 게임](https://x.com/izag82161/status/2124926484565647535) (제작자 [@izag82161](https://x.com/izag82161))

**트레일 러닝 게임의 모양과 움직임을 프로토타입해 보세요.**

제작자는 일출 시 산 능선에서 트레일 러닝 프로토타입의 영상을 게시합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.webp" width="520" alt="비디오 1 · 새벽에 트레일 러닝 비디오 게임"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4">비디오 재생</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-34"></a>
### 사례 34: [미완성 복셀 샌드박스 프로토타입](https://x.com/RezAIT00/status/2124891677362200902) (제작자 [@RezAIT00](https://x.com/RezAIT00))

**빌드가 일찍 중지되면 중간 영상을 검토하세요.**

제작자는 샌드박스 프로젝트가 완료되기 전에 중지했으며 빌드에서 이미 표시할 수 있는 내용을 공유한다고 말했습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.webp" width="520" alt="비디오 1 · 미완성 복셀 샌드박스 프로토타입"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4">비디오 재생</a>

Type: Limit | Date: 2026-11-23

---

## 📚 업무 및 연구

<a id="case-35"></a>
### 사례 35: [연구 논문을 설명하는 2분짜리 동영상](https://x.com/askalphaxiv/status/2124901790193967187) (제작자 [@askalphaxiv](https://x.com/askalphaxiv))

**짧은 설명 동영상으로 연구 논문을 요약합니다.**

alphaXiv는 종이에서 비디오로의 작업 흐름을 보여주며 인기 있는 논문에 대한 비디오를 홈페이지에서 볼 수 있다고 말합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.webp" width="520" alt="비디오 1 · 연구 논문을 설명하는 2분짜리 동영상"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4">비디오 재생</a>

Type: Integration | Date: 2026-11-23

---

## ⚖️ 모델 비교

<a id="case-36"></a>
### 사례 36: [크리스마스 파크 아이스링크](https://x.com/ItsmeAjayKV/status/2125745097430216940) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**모델이 단일 요청으로 복잡한 아이소메트릭 장면을 생성하는 방법을 비교해 보세요.**

저자는 GLM-5.4와 DeepSeek에서 동일한 프롬프트를 실행하고 스케이터의 움직임, 장면 규모 및 토큰 사용을 비교했습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.webp" width="520" alt="비디오 1 · 크리스마스 파크 아이스링크"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-37"></a>
### 사례 37: [3D 모델링 품질 및 런타임](https://x.com/gmi_cloud/status/2125744736598409255) (제작자 [@gmi_cloud](https://x.com/gmi_cloud))

**시각적 품질과 경과 시간을 함께 비교하세요.**

GMI Cloud는 Kimi K3.1와 함께 GLM-5.4를 제공하며 이 테스트에서 GLM 실행 시간이 약 10배 더 오래 걸렸다고 보고합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.webp" width="520" alt="비디오 1 · 3D 모델링 품질 및 런타임"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-38"></a>
### 사례 38: [화물선 전복 시뮬레이션](https://x.com/AlicanKiraz0/status/2125643741616861346) (제작자 [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**파도, 배에 범람하는 물, 다양한 무작위 시드에서의 충돌을 평가합니다.**

저자는 정적 및 동적 시험에서 4개의 무작위 시드를 사용하여 선박 물리학 작업의 GLM-5.4 및 DeepSeek 구현을 비교했습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.webp" width="520" alt="비디오 1 · 화물선 전복 시뮬레이션"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4">비디오 재생</a>

Type: Benchmark | Date: 2026-11-25

---

<a id="case-39"></a>
### 사례 39: [대나무 숲과 팬더 디오라마](https://x.com/ItsmeAjayKV/status/2125544058680651964) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**안개, 지형 경사 및 물체의 가시성을 비교하려면 동일한 프롬프트를 사용하십시오.**

GLM-5.4 및 DeepSeek에서도 동일한 작업이 실행되었습니다. 제작자는 지형, 안개, 팬더 가시성 및 장면 밀도에 대해 논의합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.webp" width="520" alt="비디오 1 · 대나무 숲과 팬더 디오라마"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-40"></a>
### 사례 40: [일본 마을의 벚꽃](https://x.com/ItsmeAjayKV/status/2125433632076837024) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**동일한 아이소메트릭 구성에 대한 두 가지 해석을 비교합니다.**

저자는 GLM-5.4와 DeepSeek에게 산간 마을을 건설해 달라고 요청하고 구성과 모델링의 차이를 강조했습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.webp" width="520" alt="비디오 1 · 일본 마을의 벚꽃"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-41"></a>
### 사례 41: [Opus 5.5와 자전거를 타는 펠리칸 비교](https://x.com/filicroval/status/2125300216257749281) (제작자 [@filicroval](https://x.com/filicroval))

**두 모델 모두 동일한 프롬프트를 수신할 때 두 모델의 생성 비용을 추적합니다.**

저자는 두 모델 모두에 동일한 프롬프트가 사용되었으며 GLM 실행 비용이 더 저렴하다고 보고했습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.webp" width="520" alt="비디오 1 · Opus 5.5와 자전거를 타는 펠리칸 비교"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-42"></a>
### 사례 42: [컨셉카 모델링 챌린지](https://x.com/sfxnz/status/2125239988623200754) (제작자 [@sfxnz](https://x.com/sfxnz))

**같은 내용으로 분위기와 세계 건설을 비교해 보세요.**

저자는 GLM-5.4와 DeepSeek에 대해 각각의 하네스와 결과 장면에 대한 설명에 동일한 프롬프트를 사용했습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.webp" width="520" alt="비디오 1 · 컨셉카 모델링 챌린지"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-43"></a>
### 사례 43: [동일한 프롬프트에서 HungerG와 GLM](https://x.com/notjazii/status/2125209375782601108) (제작자 [@notjazii](https://x.com/notjazii))

**각 모델이 제공하는 가장 높은 추론 설정에서 경과 시간과 소비된 토큰 수를 비교합니다.**

작성자는 공유 프롬프트를 사용하여 보고하고 자체 설정에 따라 다양한 런타임 및 토큰 소비를 기록합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.webp" width="520" alt="비디오 1 · 동일한 프롬프트에서 HungerG와 GLM"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-44"></a>
### 사례 44: [Winterlicht 크리스마스 디오라마](https://x.com/ivanfioravanti/status/2124937274148499896) (제작자 [@ivanfioravanti](https://x.com/ivanfioravanti))

**시각적 개체를 비교할 때 후속 수정 사항과 대기 시간을 고려하세요.**

작성자는 GLM-5.4 및 Gemini 4 Neon 버전을 모두 게시했으며 다양한 런타임과 GLM 워크플로의 후속 수정이 필요하다고 보고했습니다.

관련 소스 게시물 · [@ivanfioravanti](https://x.com/ivanfioravanti/status/2125171316151951692)

<table>
<tr><td valign="top"><strong>GLM-5.4</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.webp" width="520" alt="비디오 1 · Winterlicht 크리스마스 디오라마"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4">비디오 재생</a></td><td valign="top"><strong>Gemini 4 Neon</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.webp" width="520" alt="비디오 2 · Winterlicht 크리스마스 디오라마"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4">비디오 재생</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-45"></a>
### 사례 45: [로켓 구동 Tesla SVG](https://x.com/leo114119/status/2125039198117749127) (제작자 [@leo114119](https://x.com/leo114119))

**피사계 심도, 로켓 배기가스 및 구성을 비교해 보세요.**

병렬 SVG 테스트는 GLM-5.4 및 Gemini 4 Neon의 깊이 처리와 조명을 대조합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.webp" width="520" alt="비디오 1 · 로켓 구동 Tesla SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-46"></a>
### 사례 46: [동일한 프롬프트로 물 렌더링 비교](https://x.com/ItsmeAjayKV/status/2125019064225468475) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**하나의 요청으로 생성된 수면의 재질과 반사를 비교합니다.**

제작자는 GLM-5.4와 DeepSeek가 도구 호출 없이 동일한 프롬프트를 사용하고 물 처리를 비교했다고 말합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.webp" width="520" alt="비디오 1 · 동일한 프롬프트로 물 렌더링 비교"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-47"></a>
### 사례 47: [네 가지 GLM 버전에서 자전거를 타는 펠리칸](https://x.com/simonw/status/2125017693917155424) (제작자 [@simonw](https://x.com/simonw))

**동일한 그리기 과제를 사용하여 릴리스 간 변경 사항을 찾아보세요.**

Simon Willison은 버전 5.1부터 5.4까지를 비교하고 5.2와 5.3 사이의 시각적 스타일 변화를 강조합니다.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-47-01-96266cfde9b0.webp" width="520" alt="소스 이미지 1 · 네 가지 GLM 버전에서 자전거를 타는 펠리칸">

Type: Evaluation | Date: 2026-11-24

---

<a id="case-48"></a>
### 사례 48: [ZCode에서 생성된 도면 모음](https://x.com/leo114119/status/2125007234971164783) (제작자 [@leo114119](https://x.com/leo114119))

**경과 시간과 토큰 사용량을 추적하면서 다양한 개체의 그림을 비교하세요.**

게시물에는 GLM-5.4 및 Gemini 4 Neon에 대한 스크린샷이 포함되어 있으며 ZCode 실행의 시간과 토큰 사용을 기록합니다.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-01-8714a6340e24.webp" width="520" alt="소스 이미지 1 · ZCode에서 생성된 도면 모음"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-02-31db5ae02082.webp" width="520" alt="소스 이미지 2 · ZCode에서 생성된 도면 모음"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-49"></a>
### 사례 49: [유리잔을 넘어뜨리는 복셀 고양이](https://x.com/filicroval/status/2124968635122721202) (제작자 [@filicroval](https://x.com/filicroval))

**여러 모델 세대에 걸쳐 동일한 장면을 사용하여 동작을 평가합니다.**

작성자는 GLM-5.4를 사용하여 고양이 애니메이션을 생성하고 GLM-5.3에서 동일한 프롬프트를 실행했습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.webp" width="520" alt="비디오 1 · 유리잔을 넘어뜨리는 복셀 고양이"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-50"></a>
### 사례 50: [두 가지 모델의 게임 플레이 가능성](https://x.com/JustinGorya/status/2124968064529662244) (제작자 [@JustinGorya](https://x.com/JustinGorya))

**게임의 각 버전을 플레이하고, 개체가 어떻게 작동하는지 테스트하고, 각 빌드를 생성하는 데 걸리는 시간을 비교하세요.**

테스터는 두 빌드 모두의 버그와 대화형 동작을 설명합니다. Gemini 4 Neon는 Devin에서 실행되었으므로 도구가 달랐습니다.

수집 당시 작성자의 X 프로필에는 Devin AI 및 인지 홍보대사로 설명되어 있었습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.webp" width="520" alt="비디오 1 · 두 가지 모델의 게임 플레이 가능성"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-51"></a>
### 사례 51: [던전 게임 프로토타입](https://x.com/loktar00/status/2124956400304398741) (제작자 [@loktar00](https://x.com/loktar00))

**동일한 던전 컨셉의 두 모델을 비교해보세요.**

제작자는 GLM-5.4 및 DeepSeek Flash의 실행 예제를 공유하고 던전 프롬프트가 공유된 위치를 식별합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.webp" width="520" alt="비디오 1 · 던전 게임 프로토타입"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-52"></a>
### 사례 52: [해바라기 위의 벌](https://x.com/loktar00/status/2124931575372509439) (제작자 [@loktar00](https://x.com/loktar00))

**작은 자연 장면에서 두 모델 출력을 비교합니다.**

제작자는 벌과 해바라기 작업에 대해 GLM-5.4와 DeepSeek의 결과를 나란히 게시합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.webp" width="520" alt="비디오 1 · 해바라기 위의 벌"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-53"></a>
### 사례 53: [Tiger Reef 복셀 장면](https://x.com/ivanfioravanti/status/2124919049008112119) (제작자 [@ivanfioravanti](https://x.com/ivanfioravanti))

**기하학적 정확성과 복셀 디테일의 균형을 맞추세요.**

작성자는 GLM-5.4를 DeepSeek과 비교하고 GLM 결과의 일부 형상 오류와 함께 더 풍부한 세부 정보를 보고합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.webp" width="520" alt="비디오 1 · Tiger Reef 복셀 장면"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-54"></a>
### 사례 54: [깨진 어항의 시뮬레이션](https://x.com/plotarmordev/status/2124896438295638375) (제작자 [@plotarmordev](https://x.com/plotarmordev))

**시뮬레이션된 동작을 비교하기 전에 생성된 각 시뮬레이션 페이지가 열리는지 확인하세요.**

저자는 초기 GLM-5.4 페이지가 로드되지 않았고 Opus 5.5 버전에서는 수위가 떨어지는 것으로 보고했습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.webp" width="520" alt="비디오 1 · 깨진 어항의 시뮬레이션"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4">비디오 재생</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-55"></a>
### 사례 55: [소형 미래형 레이싱 게임 프로토타입](https://x.com/loktar00/status/2124887319161590107) (제작자 [@loktar00](https://x.com/loktar00))

**두 모델이 어떻게 소규모 레이싱 게임을 진행하는지 비교해 보세요.**

크리에이터는 하나의 영상에서 GLM-5.4와 DeepSeek Flash 버전을 나란히 선보입니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.webp" width="520" alt="비디오 1 · 소형 미래형 레이싱 게임 프로토타입"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-56"></a>
### 사례 56: [벚꽃농구장](https://x.com/mhgd3250905/status/2124884267436228885) (제작자 [@mhgd3250905](https://x.com/mhgd3250905))

**그림으로 그린 야경을 비교하고 제작 시간을 기록해 보세요.**

제작자는 이 길거리 농구 장면이 Gemini 4 Neon에서는 11분, GLM-5.4에서는 약 108분이 걸렸다고 보고합니다.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.webp" width="520" alt="비디오 1 · 벚꽃농구장"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4">비디오 재생</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.webp" width="520" alt="비디오 2 · 벚꽃농구장"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4">비디오 재생</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-57"></a>
### 사례 57: [세 모델이 애니메이션으로 제작한 자전거를 타는 펠리칸](https://x.com/bebuu_ai/status/2124827231025537347) (제작자 [@bebuu_ai](https://x.com/bebuu_ai))

**세 가지 모델의 애니메이션 출력을 하나의 요약으로 비교해 보세요.**

저자는 사이클링 펠리칸 챌린지에 대한 GPT-6.2 Astra, GLM-5.4 및 Gemini 4 Neon의 결과를 보여줍니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.webp" width="520" alt="비디오 1 · 세 모델이 애니메이션으로 제작한 자전거를 타는 펠리칸"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-58"></a>
### 사례 58: [GLM과 DeepSeek 프런트엔드 비교](https://x.com/ItsmeAjayKV/status/2124801100918448547) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**새 모델을 설정된 프런트엔드 기준과 비교합니다.**

제작자는 일반 DeepSeek 모델을 참조로 사용하고 출력을 나란히 공유합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.webp" width="520" alt="비디오 1 · GLM과 DeepSeek 프런트엔드 비교"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-59"></a>
### 사례 59: [단일 HTML 파일에 자전거를 타고 있는 공작](https://x.com/SahilPanhotra/status/2124798575809077306) (제작자 [@SahilPanhotra](https://x.com/SahilPanhotra))

**깃털 디테일, 자전거 기하학, 시각적 구성을 비교해 보세요.**

제작자는 단일 파일 SVG 챌린지를 사용하고 Opus 5.5와의 비교를 포함하여 GLM-5.4 결과와 병렬 변형을 공유합니다.

관련 소스 게시물 · [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124781320182374732), [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124773787006840914), [@xingzengji](https://x.com/xingzengji/status/2124793567260639395)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.webp" width="520" alt="비디오 1 · 단일 HTML 파일에 자전거를 타고 있는 공작"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4">비디오 재생</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.webp" width="520" alt="비디오 2 · 단일 HTML 파일에 자전거를 타고 있는 공작"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4">비디오 재생</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.webp" width="520" alt="비디오 3 · 단일 HTML 파일에 자전거를 타고 있는 공작"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4">비디오 재생</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-60"></a>
### 사례 60: [두 가지 GLM 버전의 게임 Frogger](https://x.com/ivanfioravanti/status/2124785920683520487) (제작자 [@ivanfioravanti](https://x.com/ivanfioravanti))

**동일한 게임플레이 프롬프트에서 생성된 캐릭터 스프라이트와 애니메이션을 비교해 보세요.**

제작자는 GLM-5.4 및 GLM-5.2에서 동일한 프롬프트를 실행하고 최신 버전의 스프라이트와 캐릭터 애니메이션을 지적했습니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.webp" width="520" alt="비디오 1 · 두 가지 GLM 버전의 게임 Frogger"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-61"></a>
### 사례 61: [Gaussian Splat로 렌더링한 눈 덮인 마을](https://x.com/loktar00/status/2124775277482086796) (제작자 [@loktar00](https://x.com/loktar00))

**같은 눈 덮인 마을의 시각적 처리를 비교해 보세요.**

저자는 먼저 GLM-5.4를 DeepSeek Flash와 비교하고 GPT-6.2 Astra에 대한 두 번째 비교를 추가합니다.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.webp" width="520" alt="비디오 1 · Gaussian Splat로 렌더링한 눈 덮인 마을"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4">비디오 재생</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.webp" width="520" alt="비디오 2 · Gaussian Splat로 렌더링한 눈 덮인 마을"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4">비디오 재생</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-62"></a>
### 사례 62: [ZCode의 비오는 편의점](https://x.com/leo114119/status/2124764112353992929) (제작자 [@leo114119](https://x.com/leo114119))

**다양한 설정에서 젖은 표면 반사와 조명을 비교해 보세요.**

작성자는 GLM-5.3 및 Gemini 4 Hydrogen와 비교하여 높고 최대 추론 설정에서 GLM-5.4 결과를 게시했습니다.

관련 소스 게시물 · [@leo114119](https://x.com/leo114119/status/2124758230543093796), [@leo114119](https://x.com/leo114119/status/2124755743056535781)

<table>
<tr><td valign="top"><strong>GLM-5.4 vs. GLM-5.3</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.webp" width="520" alt="비디오 1 · ZCode의 비오는 편의점"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4">비디오 재생</a></td><td valign="top"><strong>GLM-5.4 vs. Gemini 4 Hydrogen</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.webp" width="520" alt="비디오 2 · ZCode의 비오는 편의점"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4">비디오 재생</a></td></tr>
<tr><td valign="top"><strong>GLM-5.4 Max</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.webp" width="520" alt="비디오 3 · ZCode의 비오는 편의점"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4">비디오 재생</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-63"></a>
### 사례 63: [한 번의 요청으로 생성된 떠다니는 섬과 물](https://x.com/ItsmeAjayKV/status/2124763173526094324) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**한번의 요청에 모델이 구조를 완성하고 자연스럽게 물을 연결하는지 비교해보세요.**

저자는 GLM-5.4 및 Qwen4-max 결과를 공유하고 장면 구조와 물과의 연결에 대해 논의합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.webp" width="520" alt="비디오 1 · 한 번의 요청으로 생성된 떠다니는 섬과 물"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-64"></a>
### 사례 64: [4개 모델의 3D 장면 품질](https://x.com/SPAC89/status/2124760560445030409) (제작자 [@SPAC89](https://x.com/SPAC89))

**각 모델에서 사용되는 추론 설정과 함께 렌더링된 장면을 평가합니다.**

저자는 GLM-5.4, Gemini, Opus 및 Fable과 관련된 3D 비교를 공유하고 최대 추론 설정에서 얼마나 많은 시간이 소요되었는지 논의합니다.

관련 소스 게시물 · [@SPAC89](https://x.com/SPAC89/status/2124828293505409471)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.webp" width="520" alt="비디오 1 · 4개 모델의 3D 장면 품질"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4">비디오 재생</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.webp" width="520" alt="비디오 2 · 4개 모델의 3D 장면 품질"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4">비디오 재생</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-65"></a>
### 사례 65: [유리 기계식 공작 애니메이션](https://x.com/leo114119/status/2124746198141849605) (제작자 [@leo114119](https://x.com/leo114119))

**동일한 SVG 작업에서 머티리얼 렌더링과 런타임을 비교해 보세요.**

원본 작성자는 GLM-5.4 및 Gemini 4 Hydrogen 결과를 공유하며 GLM 실행이 1시간 이상 걸렸다고 말합니다.

관련 소스 게시물 · [@AnikaCodes](https://x.com/AnikaCodes/status/2124758818349527508), [@leo114119](https://x.com/leo114119/status/2124745667696619877)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.webp" width="520" alt="비디오 1 · 유리 기계식 공작 애니메이션"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4">비디오 재생</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.webp" width="520" alt="비디오 2 · 유리 기계식 공작 애니메이션"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4">비디오 재생</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-66"></a>
### 사례 66: [두 가지 GLM 버전으로 애니메이션된 문워크 댄스](https://x.com/LatentOperatorX/status/2124757545701269827) (제작자 [@LatentOperatorX](https://x.com/LatentOperatorX))

**작업 설정을 동일하게 유지하면서 경과 시간과 생성 비용을 비교하세요.**

작성자는 동일한 프롬프트와 설정으로 GLM-5.3 및 GLM-5.4를 실행했다고 보고하고 두 출력을 게시합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.webp" width="520" alt="비디오 1 · 두 가지 GLM 버전으로 애니메이션된 문워크 댄스"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-67"></a>
### 사례 67: [ZCode에서 자전거를 타는 펠리칸과 Gemini 비교](https://x.com/leo114119/status/2124730925233885656) (제작자 [@leo114119](https://x.com/leo114119))

**환경 구성을 캐릭터 및 자전거 세부 사항과 비교해보세요.**

제작자는 초기 테스트, 해안 사이클링 SVG 및 Gemini 4 Hydrogen와의 병렬 비교를 공유합니다.

관련 소스 게시물 · [@leo114119](https://x.com/leo114119/status/2124730278992367846), [@leo114119](https://x.com/leo114119/status/2124723789133213993), [@wanxubo](https://x.com/wanxubo/status/2124731136744260033)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.webp" width="520" alt="비디오 1 · ZCode에서 자전거를 타는 펠리칸과 Gemini 비교"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4">비디오 재생</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.webp" width="520" alt="비디오 2 · ZCode에서 자전거를 타는 펠리칸과 Gemini 비교"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4">비디오 재생</a></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-03-b549bca4479e.webp" width="520" alt="소스 이미지 3 · ZCode에서 자전거를 타는 펠리칸과 Gemini 비교"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-68"></a>
### 사례 68: [GLM-5.3 및 5.4에서 자전거를 타는 펠리칸](https://x.com/aiislove666/status/2124729233750815033) (제작자 [@aiislove666](https://x.com/aiislove666))

**두 릴리스가 동일한 시각적 테스트에 어떻게 접근하는지 확인하세요.**

제작자는 사이클링 펠리컨 결과를 나란히 게시합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.webp" width="520" alt="비디오 1 · GLM-5.3 및 5.4에서 자전거를 타는 펠리칸"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-69"></a>
### 사례 69: [대성당, 이중 나선 도서관 및 터빈](https://x.com/dragono64v/status/2124488983451410486) (제작자 [@dragono64v](https://x.com/dragono64v))

**건축과 기계 분야의 기하학을 비교해보세요.**

게시물은 GPT-6 Astra에 대한 하나의 미리보기 빌드 데모를 공유하고 세 가지 작업의 구조와 조명의 차이점을 설명합니다.

관련 소스 게시물 · [@NFT_Chen](https://x.com/NFT_Chen/status/2124479514080399700)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.webp" width="520" alt="비디오 1 · 대성당, 이중 나선 도서관 및 터빈"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-70"></a>
### 사례 70: [레몬 나무 아래 SVG 피아노 애니메이션](https://x.com/xiax0603/status/2124413596696535508) (제작자 [@xiax0603](https://x.com/xiax0603))

**하나의 개요로 평면 일러스트레이션과 입체적 스테이징을 비교해 보세요.**

게시물에는 빛과 깊이에 대한 다양한 접근 방식으로 동일한 피아노 장면을 해석하는 GLM-5.4 미리보기와 Gemini 4 Neon가 나와 있습니다.

관련 소스 게시물 · [@leo114119](https://x.com/leo114119/status/2124402515877982464), [@leo114119](https://x.com/leo114119/status/2124391456987288009)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.webp" width="520" alt="비디오 1 · 레몬 나무 아래 SVG 피아노 애니메이션"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4">비디오 재생</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.webp" width="520" alt="비디오 2 · 레몬 나무 아래 SVG 피아노 애니메이션"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4">비디오 재생</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.webp" width="520" alt="비디오 3 · 레몬 나무 아래 SVG 피아노 애니메이션"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4">비디오 재생</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-71"></a>
### 사례 71: [자전거를 타고 있는 호주 캥거루의 SVG](https://x.com/leo114119/status/2124409905046261784) (제작자 [@leo114119](https://x.com/leo114119))

**자전거를 타는 캐릭터의 애니메이션에 대한 두 가지 GLM 모델 버전을 비교합니다.**

작성자는 GLM-5.3에 대한 GLM-5.4 미리보기 출력을 공유합니다. 두 번째 게시물은 원본 작성자의 이름을 표시합니다.

관련 소스 게시물 · [@ItsmeAjayKV](https://x.com/ItsmeAjayKV/status/2124447380158509143)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.webp" width="520" alt="비디오 1 · 자전거를 타고 있는 호주 캥거루의 SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-72"></a>
### 사례 72: [달 풍력 터빈 애니메이션](https://x.com/leo114119/status/2124407526037078461) (제작자 [@leo114119](https://x.com/leo114119))

**생성된 설계가 물리적 전제를 충족하는지 확인합니다.**

Gemini 4 Neon와의 미리보기 비교는 달에 바람이 부족하다는 것을 제약으로 식별합니다.

관련 소스 게시물 · [@leo114119](https://x.com/leo114119/status/2124391946756231313)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.webp" width="520" alt="비디오 1 · 달 풍력 터빈 애니메이션"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4">비디오 재생</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.webp" width="520" alt="비디오 2 · 달 풍력 터빈 애니메이션"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4">비디오 재생</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-73"></a>
### 사례 73: [실내 경주장 비교](https://x.com/loktar00/status/2125386096213446760) (제작자 [@loktar00](https://x.com/loktar00))

**트랙 레이아웃, 환경 조명, 장면 구성을 비교해 보세요.**

제작자는 하나의 게시물에 GLM-5.4 및 DeepSeek 영상을 표시합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.webp" width="520" alt="비디오 1 · 실내 경주장 비교"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-74"></a>
### 사례 74: [밤에는 빛나는 버섯](https://x.com/filicroval/status/2125346218565914723) (제작자 [@filicroval](https://x.com/filicroval))

**동일한 프롬프트를 사용하여 야간 장면에서 두 모델을 비교합니다.**

저자는 이 테스트에서 GLM-5.4 및 Opus 5.5 출력이 유사해 보였다고 말합니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.webp" width="520" alt="비디오 1 · 밤에는 빛나는 버섯"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-75"></a>
### 사례 75: [실패한 기준선이 있는 3개 모델 장면](https://x.com/loktar00/status/2124968349020930400) (제작자 [@loktar00](https://x.com/loktar00))

**가시적 비교와 함께 사용 가능한 결과를 생성하지 못한 문서 모델 실행.**

저자는 원래 Inkling Mini 실행이 사용 가능한 결과를 생성하지 못한 후 GLM-5.4, DeepSeek Flash 및 GPT-6.2 Astra를 보여줍니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.webp" width="520" alt="비디오 1 · 실패한 기준선이 있는 3개 모델 장면"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-76"></a>
### 사례 76: [수상 비행기 렌더링 비교](https://x.com/Mr_Salio/status/2124792127422959781) (제작자 [@Mr_Salio](https://x.com/Mr_Salio))

**생성된 장면에서 물, 항공기 형태 및 프레임을 비교합니다.**

소스는 하나의 비디오 내에서 GLM-5.4 및 Gemini 4 Neon 버전을 보여줍니다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.webp" width="520" alt="비디오 1 · 수상 비행기 렌더링 비교"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-78"></a>
### 사례 78: [Terminal-Bench 4.0 모델 비교](https://x.com/gosrum/status/2125929544439713793) (제작자 [@gosrum](https://x.com/gosrum))

**서로 다른 세대의 모델이 터미널 작업에서 얻은 점수를 비교합니다.**

평가자는 두 개의 Terminal-Bench 4.0 차트를 공유하고 GLM-5.4가 실행에서 GLM-5.3보다 높은 점수를 얻었다고 보고합니다. 구성은 모델마다 다릅니다. 비용 차트의 경우 평가자는 이전 GLM 버전의 가격을 추정치로 사용했습니다.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-01-85bbd5ef21a3.jpg" width="520" alt="소스 이미지 1 · Terminal-Bench 4.0 모델 비교"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-02-45920d7a004c.jpg" width="520" alt="소스 이미지 2 · Terminal-Bench 4.0 모델 비교"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-26

---

<a id="case-79"></a>
### 사례 79: [세 가지 작업에 걸친 KernelBench-CUDA 최적화](https://x.com/elliotarledge/status/2126014403237830883) (제작자 [@elliotarledge](https://x.com/elliotarledge))

**정확성과 시간 경과에 따른 최적화 진행 방식을 비교하세요.**

작성자에 따르면 RTX PRO 6000에서 GLM-5.4는 CUDA 작업 3개를 모두 통과했고, GLM-5.3은 1개를 통과했습니다. 차트는 디코딩, 융합 MoE, 희소 어텐션의 진행 양상을 다른 모델과 비교합니다.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-79-01-f8758415bb2f.jpg" width="520" alt="소스 이미지 1 · 세 가지 작업에 걸친 KernelBench-CUDA 최적화">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-80"></a>
### 사례 80: [KernelBench-Mega 최적화 궤적](https://x.com/elliotarledge/status/2126014667281793521) (제작자 [@elliotarledge](https://x.com/elliotarledge))

**첫 점수가 나오기까지 걸린 시간과 최종 속도 향상 배율을 비교합니다.**

저자는 GLM-5.4가 점수가 매겨진 실행 전에 프로토타입을 만드는 데 5시간 이상을 소비했고 약 14시간 후에 24.5배 속도 향상에 도달했다고 보고합니다. 차트는 해당 실행을 다른 세 가지 모델과 비교합니다.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-80-01-33e87e439438.jpg" width="520" alt="소스 이미지 1 · KernelBench-Mega 최적화 궤적">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-81"></a>
### 사례 81: [눈 덮인 온실 디오라마 비교](https://x.com/ItsmeAjayKV/status/2126653175168176234) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**같은 3D 과제에서 장면의 세부 표현과 출력 토큰 수를 비교한다.**

제작자는 시각 입력 없이 GLM-5.4와 DeepSeek V4.1 Flash 1017에 원예용 작업 오두막과 유리 온실을 만들도록 요청했다. 이번 작업에서는 DeepSeek의 눈과 온실 표현을 더 높게 평가했으며, 출력 토큰은 GLM-5.4가 81,945개, DeepSeek가 184,139개였다고 밝혔다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.jpg" width="520" alt="비디오 1 · 눈 덮인 온실 디오라마 비교"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-28

---

<a id="case-83"></a>
### 사례 83: [두 모델로 만든 픽셀 아트 디오라마](https://x.com/ItsmeAjayKV/status/2126896181951291868) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**같은 3D 과제에서 장면 배치와 조작 방식을 비교한다.**

제작자는 3D 픽셀 아트 디오라마를 만들며 GLM-5.4와 DeepSeek V4.1 Flash 1017을 비교했다. 시각 입력, 에이전트 실행 프레임워크, 도구 호출 없이 진행했으며 실행 오류를 수정할 수 있도록 재시도를 허용했다. 제작자는 토큰 사용량이 비슷했고 공간 배치, 장면의 세부 요소, 조작 방식은 GLM-5.4 쪽이 더 좋았다고 밝혔다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.jpg" width="520" alt="비디오 1 · 두 모델로 만든 픽셀 아트 디오라마"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-29

---

<a id="case-84"></a>
### 사례 84: [네 모델의 공장 시뮬레이션 벤치마크](https://x.com/AlicanKiraz0/status/2127096004721696994) (제작자 [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**오프라인 HTML 시뮬레이션에서 작업 스케줄링과 로봇 간 협업을 평가한다.**

작성자는 네 모델에 기계 6대, 자율 운반 로봇 2대, 작업 24개를 갖춘 60초짜리 공장 시뮬레이션을 오프라인에서 실행되는 단일 HTML 파일로 만들도록 했다. 작성자의 채점에서 GLM-5.4는 86/100, Gemini 4 Neon은 92, GPT-6.2 Sol은 90, DeepSeek V4.1 Flash 1017은 85를 받았다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.jpg" width="520" alt="비디오 1 · 네 모델의 공장 시뮬레이션 벤치마크"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4">비디오 재생</a>

Type: Benchmark | Date: 2026-11-29

---

<a id="case-85"></a>
### 사례 85: [픽셀 아트 언덕 신사 비교](https://x.com/ItsmeAjayKV/status/2127265388920799315) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**같은 3D 과제에서 픽셀 아트의 세부 표현과 야간 조명을 비교한다.**

제작자는 GLM-5.4와 DeepSeek V4.1 Flash 1017에 픽셀 아트와 3D 디오라마를 결합하는 같은 과제를 줬다. 전체 장면은 GLM-5.4를, 야간 조명은 DeepSeek를 더 높게 평가했다. 토큰 사용량은 GLM-5.4가 101,916개, DeepSeek가 206,686개였다고 밝혔다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.jpg" width="520" alt="비디오 1 · 픽셀 아트 언덕 신사 비교"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-11-30

---

<a id="case-86"></a>
### 사례 86: [Ascend 910C에서의 학습 최적화 벤치마크](https://x.com/purshow04/status/2127461327383958006) (제작자 [@purshow04](https://x.com/purshow04))

**에이전트가 학습을 최적화할 때 속도 향상과 모델 FLOPs 활용률을 측정한다.**

ResearchBoost 팀은 Ascend 910C 가속기 8대에서 LLaVA-1.5-7B의 BF16 학습을 최적화하는 에이전트를 평가했다. 10시간 비교에서 모델 FLOPs 활용률(MFU)은 GLM-5.4가 51.9%, Gemini 4 Neon이 56.5%였다. 팀은 ascend-opt를 사용한 별도 실험에서 GLM-5.4가 MFU 59.25%와 기준 대비 6.84배의 속도 향상을 달성했다고 보고했다.

관련 소스 게시물 · [@XuHuang1031](https://x.com/XuHuang1031/status/2127410116060402098)

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-01-e1f86fd40d9a.jpg" width="520" alt="소스 이미지 1 · Ascend 910C에서의 학습 최적화 벤치마크"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-02-36aa506b0542.jpg" width="520" alt="소스 이미지 2 · Ascend 910C에서의 학습 최적화 벤치마크"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-03-6717ba38d4f9.jpg" width="520" alt="소스 이미지 3 · Ascend 910C에서의 학습 최적화 벤치마크"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-04-b0fc64d06a32.jpg" width="520" alt="소스 이미지 4 · Ascend 910C에서의 학습 최적화 벤치마크"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-05-acc0cd7415e2.jpg" width="520" alt="소스 이미지 5 · Ascend 910C에서의 학습 최적화 벤치마크"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-06-3ab6561f52d0.jpg" width="520" alt="소스 이미지 6 · Ascend 910C에서의 학습 최적화 벤치마크"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-30

---

<a id="case-88"></a>
### 사례 88: [Qoder 산길 드리프트 비교](https://x.com/sashikantsingh_/status/2127606233133883691) (제작자 [@sashikantsingh_](https://x.com/sashikantsingh_))

**생성 시간과 차량 및 지형의 세부 표현을 살핀다.**

제작자는 Qoder에서 같은 프롬프트를 사용했다. Step 5는 19분, GLM-5.4는 28분이 걸렸다. 제작자는 Step 5의 차량 표현을 선호했고 GLM-5.4의 타이어 연기와 산비탈 질감을 언급했다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.jpg" width="520" alt="비디오 1 · Qoder 산길 드리프트 비교"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-89"></a>
### 사례 89: [구슬과 도미노 연쇄 반응](https://x.com/mikenevermiss/status/2127653511156342824) (제작자 [@mikenevermiss](https://x.com/mikenevermiss))

**움직임을 평가할 때 중력과 충돌을 확인한다.**

제작자는 Step 5와 GLM-5.4에 같은 과제를 줬다. GLM-5.4 결과에서는 구슬이 경사로에서 떠올랐고 도미노가 미끄러지며 서로 겹쳤다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.jpg" width="520" alt="비디오 1 · 구슬과 도미노 연쇄 반응"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-90"></a>
### 사례 90: [오픈 월드 행글라이더 게임](https://x.com/Mr_Buzzoni/status/2127722538943840301) (제작자 [@Mr_Buzzoni](https://x.com/Mr_Buzzoni))

**두 결과에서 비행 조작과 랜드마크 탐색을 시험한다.**

제작자는 같은 단일 파일 Three.js 게임을 요청했다. GLM-5.4는 15분, Step 5는 19분이 걸렸으며 Step 5 결과는 첫 시도에 작동했다고 보고했다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.jpg" width="520" alt="비디오 1 · 오픈 월드 행글라이더 게임"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-91"></a>
### 사례 91: [섬과 석호 디오라마 비교](https://x.com/ItsmeAjayKV/status/2127943011049095610) (제작자 [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**요청한 지형과 출력 토큰 수를 확인한다.**

제작자는 시각 입력, 도구 호출, 에이전트 실행 환경 없이 한 번씩 생성했다. GLM-5.4는 섬을 해변에 배치했고 84,038토큰, Step 5는 35,074토큰을 출력했다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.jpg" width="520" alt="비디오 1 · 섬과 석호 디오라마 비교"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-92"></a>
### 사례 92: [두 GLM 버전으로 스키 게임 비교](https://x.com/Intelligence_ai/status/2128012416877199705) (제작자 [@Intelligence_ai](https://x.com/Intelligence_ai))

**캐릭터의 형태와 표지판 방향을 확인한다.**

DesignArena는 GLM-5.4와 GLM-5.3에 같은 과제를 줬다. GLM-5.4는 스키어 전체를 그렸지만 표지 방향을 뒤집었다. 시간은 1.2배, 비용은 1.3배였다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.jpg" width="520" alt="비디오 1 · 두 GLM 버전으로 스키 게임 비교"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-93"></a>
### 사례 93: [한 번에 생성한 3D 치타 비교](https://x.com/AIMind_Ai/status/2128012653297651752) (제작자 [@AIMind_Ai](https://x.com/AIMind_Ai))

**캐릭터가 움직일 때 신체 부위가 연결돼 있는지 본다.**

같은 과제에서 Step 5는 약 2분 만에 달리는 치타를 만들었다. GLM-5.4는 14분이 걸렸고 치타의 머리가 떨어져 있고 다리가 늘어졌다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.jpg" width="520" alt="비디오 1 · 한 번에 생성한 3D 치타 비교"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-95"></a>
### 사례 95: [Three.js 강물 속 악어 장면](https://x.com/LatentOperatorX/status/2128088963038789942) (제작자 [@LatentOperatorX](https://x.com/LatentOperatorX))

**모델 버전을 비교할 때 에이전트 실행 환경을 기록한다.**

제작자는 같은 과제를 높은 추론 설정으로 실행했다. Pi에서 GLM-5.4는 28분 17초에 1.64달러, OpenCode에서 GLM-5.3은 57분 02초에 3.75달러가 들었다.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.jpg" width="520" alt="비디오 1 · Three.js 강물 속 악어 장면"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.mp4">비디오 재생</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-96"></a>
### 사례 96: [Code Arena WebDev 점수](https://x.com/arena/status/2128166903113978057) (제작자 [@arena](https://x.com/arena))

**같은 순위표 시점에서 세대별 모델을 비교한다.**

Arena WebDev에서 GLM-5.4(Max)는 1,692점, GLM-5.3(Max)는 1,623점이었다. 과제당 비용 중앙값은 두 모델 모두 1.41달러였다.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-96-01-8a1c8bb69441.png" width="520" alt="소스 이미지 1 · Code Arena WebDev 점수">

Type: Benchmark | Date: 2026-12-02

---

<a id="related-repositories"></a>
## 관련 저장소

- [공식 ZCode 저장소 살펴보기](https://github.com/zai-org/ZCode) · 데스크톱, 브라우저 및 터미널 인터페이스를 갖춘 Z.ai의 오픈 소스 코딩 작업 공간입니다.

<a id="acknowledge"></a>
## 🙏 감사의 말

여기에 수집된 실험을 게시한 제작자와 커뮤니티에 감사드립니다.

[@ItsmeAjayKV](https://x.com/ItsmeAjayKV), [@NFT_Chen](https://x.com/NFT_Chen), [@ivanfioravanti](https://x.com/ivanfioravanti), [@heRiverYY](https://x.com/heRiverYY), [@leo114119](https://x.com/leo114119), [@cfenghub](https://x.com/cfenghub), [@superalesha](https://x.com/superalesha), [@kepochnik](https://x.com/kepochnik), [@dragono64v](https://x.com/dragono64v), [@Mr_Salio](https://x.com/Mr_Salio), [@qwjcool](https://x.com/qwjcool), [@niklaslenz_ai](https://x.com/niklaslenz_ai), [@nemumusitocha](https://x.com/nemumusitocha), [@Kmno4Z62942](https://x.com/Kmno4Z62942), [@RezAIT00](https://x.com/RezAIT00), [@mikeluan123](https://x.com/mikeluan123), [@loktar00](https://x.com/loktar00), [@kiteciyuan48037](https://x.com/kiteciyuan48037), [@j4kcdq](https://x.com/j4kcdq), [@xiangning0](https://x.com/xiangning0), [@louszbd](https://x.com/louszbd), [@bijanbowen](https://x.com/bijanbowen), [@izag82161](https://x.com/izag82161), [@askalphaxiv](https://x.com/askalphaxiv), [@gmi_cloud](https://x.com/gmi_cloud), [@AlicanKiraz0](https://x.com/AlicanKiraz0), [@filicroval](https://x.com/filicroval), [@sfxnz](https://x.com/sfxnz), [@notjazii](https://x.com/notjazii), [@simonw](https://x.com/simonw), [@JustinGorya](https://x.com/JustinGorya), [@plotarmordev](https://x.com/plotarmordev), [@mhgd3250905](https://x.com/mhgd3250905), [@bebuu_ai](https://x.com/bebuu_ai), [@SahilPanhotra](https://x.com/SahilPanhotra), [@SPAC89](https://x.com/SPAC89), [@LatentOperatorX](https://x.com/LatentOperatorX), [@aiislove666](https://x.com/aiislove666), [@xiax0603](https://x.com/xiax0603), [@gosrum](https://x.com/gosrum), [@elliotarledge](https://x.com/elliotarledge), [@purshow04](https://x.com/purshow04), [@sashikantsingh_](https://x.com/sashikantsingh_), [@mikenevermiss](https://x.com/mikenevermiss), [@Mr_Buzzoni](https://x.com/Mr_Buzzoni), [@Intelligence_ai](https://x.com/Intelligence_ai), [@AIMind_Ai](https://x.com/AIMind_Ai), [@arena](https://x.com/arena)

사례에 신용 수정 또는 삭제가 필요한 경우 소스 링크를 사용하여 문제를 열어주세요.
