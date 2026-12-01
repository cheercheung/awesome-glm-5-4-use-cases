<div align="center">

<a href="https://www.zhipuai.cn/zh/news/164?utm_source=github&utm_medium=banner&utm_campaign=awesome-glm-5-4-use-cases&utm_content=readme_banner"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/banner/glm-5-4-use-cases-banner.png" alt="Примеры применения GLM-5.4" width="760"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE) [![Попробовать GLM-5.4 в ZCode](https://img.shields.io/badge/%D0%9F%D0%BE%D0%BF%D1%80%D0%BE%D0%B1%D0%BE%D0%B2%D0%B0%D1%82%D1%8C_GLM--5.4_%D0%B2_ZCode-2563EB)](https://zcode.z.ai/en?utm_source=github&utm_medium=badge&utm_campaign=awesome-glm-5-4-use-cases&utm_content=model_try)

[![English](https://img.shields.io/badge/English-111111)](README.md) [![Español](https://img.shields.io/badge/Espa%C3%B1ol-ffb703)](README_es.md) [![Português](https://img.shields.io/badge/Portugu%C3%AAs-2a9d8f)](README_pt.md) [![日本語](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-52b788)](README_ja.md) [![한국어](https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-4ea8de)](README_ko.md) [![Deutsch](https://img.shields.io/badge/Deutsch-f4a261)](README_de.md) [![Français](https://img.shields.io/badge/Fran%C3%A7ais-e76f51)](README_fr.md) [![Türkçe](https://img.shields.io/badge/T%C3%BCrk%C3%A7e-d62828)](README_tr.md) [![繁體中文](https://img.shields.io/badge/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-8338ec)](README_zh-TW.md) [![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-ef476f)](README_zh-CN.md) [![Русский](https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-577590)](README_ru.md)

</div>

## 🍌 Введение

Кураторская коллекция вариантов использования GLM-5.4 для разработчиков, изучающих творческое кодирование, интерактивные демонстрации и оценку моделей.

Просматривайте проекты по задачам, следите за контекстом исходных сообщений и используйте сравнения, чтобы выбрать следующий эксперимент.

## 📊 Обзор

- **86 избранных случаев GLM-5.4** · включая сравнение 49 модели и освещение 3D-сцен, анимации, прототипов игр, велосипедных задач и исследований.
- Каждая запись включает в себя исходную публикацию, учетную запись публикации, дату, один практический вывод и наглядные доказательства.

> [!NOTE]
> Результаты и время работы взяты из собственных тестов авторов. Если авторы использовали разные инструменты или предварительные версии, запись указывает этот контекст.

<a id="quick-start"></a>
## ⚡ Быстрый старт

[Попробовать GLM-5.4 в ZCode](https://zcode.z.ai/en?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-glm-5-4-use-cases&utm_content=browser_try). Войдите с помощью GLM Coding Plan в ZCode, выберите GLM-5.4 и начните с задачи из этой коллекции. Для сравнения прогонов запишите подсказку, инструменты, настройки рассуждения и затраченное время.

## 📑 Оглавление

| Пример | Категория | Что показано | Тип |
| --- | --- | --- | --- |
| [Сосновая хижина с контролем день-ночь](#case-1) | 3D, анимация и видео | Создайте небольшую сцену с интерактивным освещением и погодой. | Demo |
| [Диорама австралийской глубинки](#case-2) | 3D, анимация и видео | Создайте базовый макет ландшафта с анимированными животными и закатным освещением. | Demo |
| [Анимация лунной миссии Blender](#case-3) | 3D, анимация и видео | Посмотрите, как анимация на основе кода реализует лунную миссию. | Demo |
| [Летающая пагода с точки зрения дракона](#case-4) | 3D, анимация и видео | Создайте сцену вокруг направленной точки обзора камеры. | Demo |
| [3D модель механических часов.](#case-5) | 3D, анимация и видео | Осмотрите сгенерированный механический объект перед тестированием второй модели. | Demo |
| [День и ночь вокруг дома с джакарандовым деревом.](#case-6) | 3D, анимация и видео | Проверьте, остается ли сцена связной при меняющемся освещении. | Demo |
| [Незавершенный запуск ракеты в 3D](#case-7) | 3D, анимация и видео | Установите ограничение по времени для сложной задачи создания 3D-изображений. | Limit |
| [Плавающие воксельные башни](#case-8) | 3D, анимация и видео | Проверьте разнообразие в воксельной сцене с несколькими объектами. | Demo |
| [Анимация частиц с синхронизацией по ритму](#case-9) | 3D, анимация и видео | Проверьте, соответствует ли созданная анимация целевому показателю производительности. | Limit |
| [Маяк с каркасным переключателем](#case-10) | 3D, анимация и видео | Предоставьте зрителям элементы управления освещением и переключатель каркаса в сгенерированной сцене Three.js. | Demo |
| [Средство визуализации трассировки фотонов в формате RAW WebGL2](#case-11) | 3D, анимация и видео | Попросите графическую реализацию без внешних библиотек. | Demo |
| [Полет из космоса на Землю](#case-12) | 3D, анимация и видео | Создайте прототип с камерой, которая непрерывно движется к планете. | Demo |
| [Демонстрация дождливого круглосуточного магазина](#case-13) | 3D, анимация и видео | Осмотрите дождь, освещение и цвет короткой городской сцены. | Demo |
| [Всплывающая книга о путешествиях по Японии](#case-14) | 3D, анимация и видео | Превратите движение переворачивания страниц в бумажную диораму. | Demo |
| [Интерактивное 3D наблюдение за птицами](#case-15) | 3D, анимация и видео | Создайте 3D-сцену дикой природы крупным планом, используя математическую геометрию и шейдеры. | Demo |
| [ASCII-анимация на прибрежной дороге](#case-16) | 3D, анимация и видео | Прежде чем начинать длинную генерацию, проверьте, как модель интерпретирует опечатку. | Limit |
| [Воксельная планета Terra Cubus](#case-17) | 3D, анимация и видео | Объедините шесть различных сред в одну интерактивную сцену. | Demo |
| [Повторить эталонное изображение замка](#case-18) | 3D, анимация и видео | Прежде чем оценивать результат, убедитесь, что эталонное изображение было прочитано. | Limit |
| [Мрачный Жнец едет ночью в воксельной сцене](#case-19) | 3D, анимация и видео | Создайте стилизованную воксельную сцену со звуком и движением. | Demo |
| [Одногрядные прототипы Li River и FPS](#case-20) | 3D, анимация и видео | Упакуйте интерактивные прототипы в виде общедоступных HTML-файлов. | Demo |
| [Цифровое воссоздание улицы Токио](#case-21) | 3D, анимация и видео | Просмотрите сцену города на предмет расположения, освещения и глубины. | Demo |
| [Реконструкция улиц Парижа](#case-22) | 3D, анимация и видео | Проверьте, можно ли распознать созданную городскую сцену как предполагаемый город. | Demo |
| [Музыкальный клип-анимация для Hello! Hello!](#case-23) | 3D, анимация и видео | Организуйте визуальные эффекты и музыку как отдельные части рабочего процесса с видео. | Demo |
| [Ошибка создания снежной сцены](#case-24) | 3D, анимация и видео | Проверьте, устраняет ли отправка последующих сообщений ошибку при первой попытке модели. | Limit |
| [Горный храм с красными воротами тории](#case-77) | 3D, анимация и видео | Создайте прототип интерактивного восхождения с помощью одной подсказки. | Demo |
| [Проект стеклянной клавиатуры с Blender](#case-82) | 3D, анимация и видео | Спланируйте сложный 3D-проект, распределяя работу между агентами модели. | Demo |
| [Быстрый велосипедный тест на пеликанах](#case-25) | Велосипедные тесты | Используйте небольшую визуальную задачу, чтобы проверить первый результат. | Demo |
| [Вращение педалей назад в анимации пеликана](#case-26) | Велосипедные тесты | Проверьте направление циклического движения в анимации. | Limit |
| [Пеликан на велосипеде после четырех итераций](#case-27) | Велосипедные тесты | Отслеживайте, как повторная генерация влияет на время доставки. | Demo |
| [Пеликан на велосипеде от северо-востока Китая до Антарктиды](#case-28) | Велосипедные тесты | Обновляйте одновременно несколько индикаторов пользовательского интерфейса по мере продвижения персонажа по маршруту. | Demo |
| [Прототип игры Brickworld](#case-29) | Игровые прототипы | Создайте короткую игру с четкой финишной линией. | Demo |
| [Боулинг ужастик](#case-30) | Игровые прототипы | Создайте прототип игры с помощью Blender и Godot. | Demo |
| [Прототип игры «Курьер-райдер»](#case-31) | Игровые прототипы | Поэкспериментируйте с изменениями точки обзора камеры во время игры. | Demo |
| [Генерируемая кодом игра «Танец льва»](#case-32) | Игровые прототипы | Создайте 3D-игру с генерируемыми кодом изображениями и звуком. | Demo |
| [Видеоигра по бегу по тропе на рассвете](#case-33) | Игровые прототипы | Создайте прототип внешнего вида и движения игры, посвященной бегу по пересеченной местности. | Demo |
| [Незавершенный прототип воксельной песочницы](#case-34) | Игровые прототипы | Просмотрите промежуточные кадры, если сборка останавливается раньше времени. | Limit |
| [Двухминутные видеоролики, объясняющие научные статьи](#case-35) | Работа и исследования | Кратко изложите исследовательскую работу в коротком поясняющем видео. | Integration |
| [Рождественский парк, каток](#case-36) | Сравнение моделей | Сравните, как модели генерируют загруженные изометрические сцены по одному запросу. | Evaluation |
| [Качество и время выполнения 3D-моделирования](#case-37) | Сравнение моделей | Сравните качество изображения и затраченное время. | Evaluation |
| [Моделирование опрокидывания грузового корабля](#case-38) | Сравнение моделей | Оценивайте волны, воду, заливающую корабль, и столкновения при различных случайных начальных значениях. | Benchmark |
| [Бамбуковый лес и диорама панды](#case-39) | Сравнение моделей | Используйте ту же подсказку для сравнения тумана, уклона местности и видимости объектов. | Evaluation |
| [Цветущая вишня в японской деревне](#case-40) | Сравнение моделей | Сравните две интерпретации одной и той же изометрической композиции. | Evaluation |
| [Пеликан на велосипеде по сравнению с Opus 5.5](#case-41) | Сравнение моделей | Отслеживайте стоимость создания двух моделей, когда обе получают одно и то же приглашение. | Evaluation |
| [Задача по моделированию концепт-кара](#case-42) | Сравнение моделей | Сравните атмосферу и построение мира в одном задании. | Evaluation |
| [HungerG и GLM в одной строке](#case-43) | Сравнение моделей | Сравните затраченное время и количество израсходованных токенов при максимальной настройке рассуждения, предлагаемой каждой моделью. | Evaluation |
| [Winterlicht Рождественская диорама](#case-44) | Сравнение моделей | При сравнении визуальных эффектов учитывайте последующие исправления и задержку. | Evaluation |
| [Ракетный Tesla SVG](#case-45) | Сравнение моделей | Сравните глубину резкости, выхлоп ракеты и композицию. | Evaluation |
| [Сравнение рендеринга воды с той же подсказкой](#case-46) | Сравнение моделей | Сравните материалы и отражения на водных поверхностях, созданные по одному запросу. | Evaluation |
| [Пеликан едет на велосипеде в четырех версиях GLM](#case-47) | Сравнение моделей | Используйте одно и то же задание по рисованию, чтобы обнаружить изменения между выпусками. | Evaluation |
| [Коллекция рисунков, созданных в ZCode.](#case-48) | Сравнение моделей | Сравнивайте рисунки различных объектов, отслеживая прошедшее время и использование токенов. | Evaluation |
| [Воксельный кот опрокидывает стакан](#case-49) | Сравнение моделей | Оценивайте движение, используя одну и ту же сцену в разных поколениях модели. | Evaluation |
| [Играбельность на двух моделях](#case-50) | Сравнение моделей | Играйте в каждую версию игры, проверяйте, как ведут себя объекты, и сравнивайте, сколько времени потребовалось для создания каждой сборки. | Evaluation |
| [Прототипы игр о подземельях](#case-51) | Сравнение моделей | Сравните две модели одной и той же концепции подземелий. | Evaluation |
| [Пчела на подсолнухе](#case-52) | Сравнение моделей | Сравните результаты двух моделей на небольшой сцене природы. | Evaluation |
| [Воксельная сцена Tiger Reef](#case-53) | Сравнение моделей | Сбалансируйте детализацию вокселей и геометрическую точность. | Evaluation |
| [Моделирование сломанного аквариума](#case-54) | Сравнение моделей | Прежде чем сравнивать моделируемые движения, убедитесь, что открывается каждая сгенерированная страница моделирования. | Limit |
| [Миниатюрные прототипы футуристических гоночных игр](#case-55) | Сравнение моделей | Сравните, как две модели разыгрывают небольшую гоночную игру. | Evaluation |
| [Баскетбольная площадка вишневого цвета](#case-56) | Сравнение моделей | Сравните иллюстрированную ночную сцену и запишите время ее создания. | Evaluation |
| [Пеликан на велосипеде, анимированный тремя моделями](#case-57) | Сравнение моделей | Сравните анимированные результаты трех моделей в одном задании. | Evaluation |
| [Сравнение интерфейса GLM и DeepSeek](#case-58) | Сравнение моделей | Сравните новую модель с установленным базовым уровнем интерфейса. | Evaluation |
| [Павлин на велосипеде в одном HTML-файле](#case-59) | Сравнение моделей | Сравните детали перьев, геометрию велосипеда и визуальную композицию. | Evaluation |
| [Игра Frogger в двух версиях GLM](#case-60) | Сравнение моделей | Сравните спрайты персонажей и анимацию, созданные с помощью одной и той же подсказки игрового процесса. | Evaluation |
| [Снежная деревня, визуализированная с помощью Gaussian Splat](#case-61) | Сравнение моделей | Сравните визуальное оформление той же заснеженной деревни. | Evaluation |
| [Дождливый магазин в ZCode](#case-62) | Сравнение моделей | Сравните отражения от мокрой поверхности и освещение при различных настройках. | Evaluation |
| [Плавающий остров и вода, созданные по одному запросу](#case-63) | Сравнение моделей | Сравните, завершают ли модели структуру и естественным образом соединяют воду при одном запросе. | Evaluation |
| [Качество 3D-сцены в четырех моделях](#case-64) | Сравнение моделей | Оцените визуализированные сцены вместе с настройками рассуждения, используемыми каждой моделью. | Evaluation |
| [Стеклянный механический павлин, анимация](#case-65) | Сравнение моделей | Сравните рендеринг материала и время выполнения одной и той же задачи SVG. | Evaluation |
| [Танец лунной походки, анимированный в двух версиях GLM.](#case-66) | Сравнение моделей | Сравните затраченное время и стоимость генерации, сохраняя при этом настройки задачи. | Evaluation |
| [Пеликан на велосипеде в ZCode по сравнению с Gemini](#case-67) | Сравнение моделей | Сравните композицию окружающей среды с характером и деталями велосипеда. | Evaluation |
| [Пеликан на велосипеде в GLM-5.3 и 5.4.](#case-68) | Сравнение моделей | Посмотрите, как два релиза подходят к одному и тому же визуальному тесту. | Evaluation |
| [Собор, библиотека двойной спирали и турбина](#case-69) | Сравнение моделей | Сравните геометрию в архитектурных и механических предметах. | Evaluation |
| [SVG-анимация фортепиано под лимонным деревом](#case-70) | Сравнение моделей | Сравните плоскую иллюстрацию и объемную постановку в одном задании. | Evaluation |
| [SVG-изображение австралийского кенгуру на велосипеде.](#case-71) | Сравнение моделей | Сравните две версии модели GLM на анимации персонажа, едущего на велосипеде. | Evaluation |
| [Анимация лунной ветряной турбины](#case-72) | Сравнение моделей | Проверьте, соответствует ли созданный дизайн своей физической предпосылке. | Evaluation |
| [Сравнение крытой гоночной трассы](#case-73) | Сравнение моделей | Сравните расположение дорожек, окружающее освещение и композицию сцены. | Evaluation |
| [Светящиеся грибы ночью](#case-74) | Сравнение моделей | Сравните две модели в ночной сцене, используя одну и ту же подсказку. | Evaluation |
| [Сцена из трех моделей с неудачной базовой линией](#case-75) | Сравнение моделей | Прогоны модели документа, которые не дали полезного результата наряду с видимыми сравнениями. | Evaluation |
| [Сравнение рендеринга гидросамолета](#case-76) | Сравнение моделей | Сравните воду, форму самолета и кадрирование в сгенерированных сценах. | Evaluation |
| [Сравнение моделей Terminal-Bench 4.0](#case-78) | Сравнение моделей | Сравните оценки разных поколений моделей за выполнение заданий в терминале. | Benchmark |
| [Оптимизация KernelBench-CUDA по трем задачам](#case-79) | Сравнение моделей | Сравните правильность и то, как оптимизация прогрессирует с течением времени. | Benchmark |
| [Траектория оптимизации KernelBench-Mega](#case-80) | Сравнение моделей | Сравните время до первого результата с оценкой и итоговое ускорение. | Benchmark |
| [Сравнение диорам с заснеженной теплицей](#case-81) | Сравнение моделей | Сравните детали сцены и число выходных токенов в одной 3D-задаче. | Evaluation |
| [Сравнение пиксельных диорам двух моделей](#case-83) | Сравнение моделей | Сравните компоновку сцены и управление в одной 3D-задаче. | Evaluation |
| [Тест четырёх моделей на симуляции фабрики](#case-84) | Сравнение моделей | Оцените планирование задач и координацию роботов в HTML-симуляции без подключения к сети. | Benchmark |
| [Сравнение пиксельных диорам святилища на склоне](#case-85) | Сравнение моделей | Сравните детализацию пиксельной графики и ночное освещение в одной 3D-задаче. | Evaluation |
| [Оценка оптимизации обучения на Ascend 910C](#case-86) | Сравнение моделей | Измерьте ускорение обучения и использование FLOPs модели при оптимизации агентом. | Benchmark |

| Раздел | Назначение |
| --- | --- |
| [Связанные репозитории](#related-repositories) | Найдите официальный репозиторий исходного кода ZCode. |
| [Быстрый старт](#quick-start) | Откройте официальный инструмент для работы с GLM-5.4. |
| [Благодарности](#acknowledge) | Найдите кредиты и запросите исправления |

## 🎨 3D, анимация и видео

<a id="case-1"></a>
### Пример 1: [Сосновая хижина с контролем день-ночь](https://x.com/ItsmeAjayKV/status/2125615300825796878) (автор [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Создайте небольшую сцену с интерактивным освещением и погодой.**

Автор показывает одноразовый изометрический сосновый бор с хижиной и отмечает, что хижина выглядит низковатой.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.webp" width="520" alt="Видео 1 · Сосновая хижина с контролем день-ночь"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-2"></a>
### Пример 2: [Диорама австралийской глубинки](https://x.com/ItsmeAjayKV/status/2125488015292383643) (автор [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Создайте базовый макет ландшафта с анимированными животными и закатным освещением.**

В этой сцене показаны прыгающие кенгуру, эму и высохшее русло ручья. Создатель сообщает количество токенов, использованных моделью.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.webp" width="520" alt="Видео 1 · Диорама австралийской глубинки"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-3"></a>
### Пример 3: [Анимация лунной миссии Blender](https://x.com/NFT_Chen/status/2125277324954505223) (автор [@NFT_Chen](https://x.com/NFT_Chen))

**Посмотрите, как анимация на основе кода реализует лунную миссию.**

Репост приписывает сцены запуска, стыковки, лунной прогулки и марсохода GLM-5.4 с помощью Blender. Аккаунт публикации является источником общего материала.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.webp" width="520" alt="Видео 1 · Анимация лунной миссии Blender"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-4"></a>
### Пример 4: [Летающая пагода с точки зрения дракона](https://x.com/ItsmeAjayKV/status/2125185061159137375) (автор [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Создайте сцену вокруг направленной точки обзора камеры.**

Автор делится своей сценой ZCode и говорит, что для ее создания не использовались никакие внешние инструменты.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.webp" width="520" alt="Видео 1 · Летающая пагода с точки зрения дракона"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-5"></a>
### Пример 5: [3D модель механических часов.](https://x.com/ivanfioravanti/status/2125159992542335190) (автор [@ivanfioravanti](https://x.com/ivanfioravanti))

**Осмотрите сгенерированный механический объект перед тестированием второй модели.**

Создатель показывает часы GLM-5.4 из двух медиа-приложений и говорит, что в то время проводился сравнительный анализ.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.webp" width="520" alt="Видео 1 · 3D модель механических часов."></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4">Воспроизвести видео</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-02-fcfdadcbcfd3.webp" width="520" alt="Исходное изображение 2 · 3D модель механических часов."></td></tr>
</table>

Type: Demo | Date: 2026-11-24

---

<a id="case-6"></a>
### Пример 6: [День и ночь вокруг дома с джакарандовым деревом.](https://x.com/NFT_Chen/status/2125138973614088267) (автор [@NFT_Chen](https://x.com/NFT_Chen))

**Проверьте, остается ли сцена связной при меняющемся освещении.**

На кадрах виден белый фасад и дерево жакаранда, когда освещение меняется от дневного света к вечеру и ночи.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.webp" width="520" alt="Видео 1 · День и ночь вокруг дома с джакарандовым деревом."></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-7"></a>
### Пример 7: [Незавершенный запуск ракеты в 3D](https://x.com/heRiverYY/status/2125114693505400843) (автор [@heRiverYY](https://x.com/heRiverYY))

**Установите ограничение по времени для сложной задачи создания 3D-изображений.**

Автор остановился примерно через 3 часа 12 минут и опубликовал скриншоты и кадры незавершенной сцены запуска.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.webp" width="520" alt="Видео 1 · Незавершенный запуск ракеты в 3D"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4">Воспроизвести видео</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-02-ae4f04a44a46.webp" width="520" alt="Исходное изображение 2 · Незавершенный запуск ракеты в 3D"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-03-bd132f696e2b.webp" width="520" alt="Исходное изображение 3 · Незавершенный запуск ракеты в 3D"></td></tr>
</table>

Type: Limit | Date: 2026-11-24

---

<a id="case-8"></a>
### Пример 8: [Плавающие воксельные башни](https://x.com/leo114119/status/2125016798190027262) (автор [@leo114119](https://x.com/leo114119))

**Проверьте разнообразие в воксельной сцене с несколькими объектами.**

Получившаяся сцена содержит семь плавучих зданий и птиц. Создатель называет долгое время генерации.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.webp" width="520" alt="Видео 1 · Плавающие воксельные башни"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-9"></a>
### Пример 9: [Анимация частиц с синхронизацией по ритму](https://x.com/cfenghub/status/2125011513195082204) (автор [@cfenghub](https://x.com/cfenghub))

**Проверьте, соответствует ли созданная анимация целевому показателю производительности.**

Автор нацелился на три миллиона синхронизированных частиц с Three.js и GLSL и сообщает, что записанное демо было выполнено с одним миллионом.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.webp" width="520" alt="Видео 1 · Анимация частиц с синхронизацией по ритму"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4">Воспроизвести видео</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-10"></a>
### Пример 10: [Маяк с каркасным переключателем](https://x.com/ItsmeAjayKV/status/2124978706586477050) (автор [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Предоставьте зрителям элементы управления освещением и переключатель каркаса в сгенерированной сцене Three.js.**

Автор поделился одноразовой сценой, в которой есть маяк и небольшой дом с несколькими настройками освещения.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.webp" width="520" alt="Видео 1 · Маяк с каркасным переключателем"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-11"></a>
### Пример 11: [Средство визуализации трассировки фотонов в формате RAW WebGL2](https://x.com/superalesha/status/2124930242972156027) (автор [@superalesha](https://x.com/superalesha))

**Попросите графическую реализацию без внешних библиотек.**

Автор сообщает, что GLM-5.4 создал две необработанные сцены WebGL2 в OpenCode с нуля и делится их визуальными результатами.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.webp" width="520" alt="Видео 1 · Средство визуализации трассировки фотонов в формате RAW WebGL2"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-12"></a>
### Пример 12: [Полет из космоса на Землю](https://x.com/kepochnik/status/2124911437772669313) (автор [@kepochnik](https://x.com/kepochnik))

**Создайте прототип с камерой, которая непрерывно движется к планете.**

Создатель публикует полученный результат и сообщает о 44-минутном пробеге.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.webp" width="520" alt="Видео 1 · Полет из космоса на Землю"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-13"></a>
### Пример 13: [Демонстрация дождливого круглосуточного магазина](https://x.com/dragono64v/status/2124819635828887944) (автор [@dragono64v](https://x.com/dragono64v))

**Осмотрите дождь, освещение и цвет короткой городской сцены.**

В нескольких сообщениях используется одна и та же демо-версия и приписывается ее GLM-5.4. В одной учетной записи сообщается о длительном времени генерации с самой высокой настройкой рассуждения.

Связанные исходные сообщения · [@BilalGreyrat](https://x.com/BilalGreyrat/status/2124884777501172045), [@itsfazley](https://x.com/itsfazley/status/2124885765528453299)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.webp" width="520" alt="Видео 1 · Демонстрация дождливого круглосуточного магазина"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-14"></a>
### Пример 14: [Всплывающая книга о путешествиях по Японии](https://x.com/ivanfioravanti/status/2124884426072916153) (автор [@ivanfioravanti](https://x.com/ivanfioravanti))

**Превратите движение переворачивания страниц в бумажную диораму.**

Создатель использовал максимально доступные настройки рассуждения для создания анимированной всплывающей книги о путешествии по Японии.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.webp" width="520" alt="Видео 1 · Всплывающая книга о путешествиях по Японии"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-15"></a>
### Пример 15: [Интерактивное 3D наблюдение за птицами](https://x.com/Mr_Salio/status/2124838731345453467) (автор [@Mr_Salio](https://x.com/Mr_Salio))

**Создайте 3D-сцену дикой природы крупным планом, используя математическую геометрию и шейдеры.**

Z.ai приписывает работу 夜神不说话. В демонстрационной версии используется математическая геометрия и специальные шейдеры GLSL, а в связанных публикациях X представлена ​​демонстрация.

Связанные исходные сообщения · [@chetaslua](https://x.com/chetaslua/status/2124830505413829082), [@ai_for_success](https://x.com/ai_for_success/status/2124820522873786512)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.webp" width="520" alt="Видео 1 · Интерактивное 3D наблюдение за птицами"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4">Воспроизвести видео</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.webp" width="520" alt="Видео 2 · Интерактивное 3D наблюдение за птицами"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4">Воспроизвести видео</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.webp" width="520" alt="Видео 3 · Интерактивное 3D наблюдение за птицами"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4">Воспроизвести видео</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-16"></a>
### Пример 16: [ASCII-анимация на прибрежной дороге](https://x.com/qwjcool/status/2124823187016020441) (автор [@qwjcool](https://x.com/qwjcool))

**Прежде чем начинать длинную генерацию, проверьте, как модель интерпретирует опечатку.**

Создатель сообщает, что спустя более шести часов GLM-5.4 сгенерировал сцену, содержащую только автомобиль, и сравнивает затраченное время с предыдущим запуском Gemini.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.webp" width="520" alt="Видео 1 · ASCII-анимация на прибрежной дороге"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4">Воспроизвести видео</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-17"></a>
### Пример 17: [Воксельная планета Terra Cubus](https://x.com/niklaslenz_ai/status/2124813394129633627) (автор [@niklaslenz_ai](https://x.com/niklaslenz_ai))

**Объедините шесть различных сред в одну интерактивную сцену.**

Создатель сообщает о генерации шестигранной планеты из одной подсказки и отдельной настройке управления камерой.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.webp" width="520" alt="Видео 1 · Воксельная планета Terra Cubus"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-18"></a>
### Пример 18: [Повторить эталонное изображение замка](https://x.com/nemumusitocha/status/2124803805342826658) (автор [@nemumusitocha](https://x.com/nemumusitocha))

**Прежде чем оценивать результат, убедитесь, что эталонное изображение было прочитано.**

Автор повторно выполнил задачу, заметив, что изображение не было прочитано. Они показывают обе попытки и указывают на оставшуюся проблему над воротами.

Связанные исходные сообщения · [@nemumusitocha](https://x.com/nemumusitocha/status/2124752890611040543)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.webp" width="520" alt="Видео 1 · Повторить эталонное изображение замка"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4">Воспроизвести видео</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-02-7e290f4805a6.webp" width="520" alt="Исходное изображение 2 · Повторить эталонное изображение замка"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-03-e8db5a779bda.webp" width="520" alt="Исходное изображение 3 · Повторить эталонное изображение замка"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-04-6b1f1c365372.webp" width="520" alt="Исходное изображение 4 · Повторить эталонное изображение замка"></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.webp" width="520" alt="Видео 5 · Повторить эталонное изображение замка"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4">Воспроизвести видео</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-06-b6c89ea90bf4.webp" width="520" alt="Исходное изображение 6 · Повторить эталонное изображение замка"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-07-c3a371cdc197.webp" width="520" alt="Исходное изображение 7 · Повторить эталонное изображение замка"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-08-4ba7d5625ac5.webp" width="520" alt="Исходное изображение 8 · Повторить эталонное изображение замка"></td></tr>
</table>

Type: Limit | Date: 2026-11-23

---

<a id="case-19"></a>
### Пример 19: [Мрачный Жнец едет ночью в воксельной сцене](https://x.com/ivanfioravanti/status/2124793951546691814) (автор [@ivanfioravanti](https://x.com/ivanfioravanti))

**Создайте стилизованную воксельную сцену со звуком и движением.**

Создатель говорит, что сцена включала лунный свет, длинные тени, полную настройку для анимации персонажа и саундтрек.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.webp" width="520" alt="Видео 1 · Мрачный Жнец едет ночью в воксельной сцене"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-20"></a>
### Пример 20: [Одногрядные прототипы Li River и FPS](https://x.com/Kmno4Z62942/status/2124760751843991771) (автор [@Kmno4Z62942](https://x.com/Kmno4Z62942))

**Упакуйте интерактивные прототипы в виде общедоступных HTML-файлов.**

Создатель сообщает о тестировании сцены Ли Ривер и игры от первого лица в предварительной сборке с однофайловым HTML в качестве ограничения формата.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-01-404783abaef7.webp" width="520" alt="Исходное изображение 1 · Одногрядные прототипы Li River и FPS"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-02-bc2f2feee4b3.webp" width="520" alt="Исходное изображение 2 · Одногрядные прототипы Li River и FPS"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-03-af66ca84178a.webp" width="520" alt="Исходное изображение 3 · Одногрядные прототипы Li River и FPS"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-04-54aa8e842fd4.webp" width="520" alt="Исходное изображение 4 · Одногрядные прототипы Li River и FPS"></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-21"></a>
### Пример 21: [Цифровое воссоздание улицы Токио](https://x.com/RezAIT00/status/2124755397034578258) (автор [@RezAIT00](https://x.com/RezAIT00))

**Просмотрите сцену города на предмет расположения, освещения и глубины.**

Создатель делится кадрами GLM-5.4 улицы Токио и обсуждает постройку в исходном посте.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.webp" width="520" alt="Видео 1 · Цифровое воссоздание улицы Токио"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-22"></a>
### Пример 22: [Реконструкция улиц Парижа](https://x.com/RezAIT00/status/2124754993353719994) (автор [@RezAIT00](https://x.com/RezAIT00))

**Проверьте, можно ли распознать созданную городскую сцену как предполагаемый город.**

Автор публикует кадры сцены из Парижа, созданные с помощью GLM-5.4.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.webp" width="520" alt="Видео 1 · Реконструкция улиц Парижа"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-23"></a>
### Пример 23: [Музыкальный клип-анимация для Hello! Hello!](https://x.com/mikeluan123/status/2124727805409980521) (автор [@mikeluan123](https://x.com/mikeluan123))

**Организуйте визуальные эффекты и музыку как отдельные части рабочего процесса с видео.**

Mike Luan использовал GLM-5.4 в производстве, визуализировал визуальные эффекты с помощью HTML и Canvas и использовал отдельную модель создания музыки для саундтрека.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.webp" width="520" alt="Видео 1 · Музыкальный клип-анимация для Hello! Hello!"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-24"></a>
### Пример 24: [Ошибка создания снежной сцены](https://x.com/loktar00/status/2124765267066491329) (автор [@loktar00](https://x.com/loktar00))

**Проверьте, устраняет ли отправка последующих сообщений ошибку при первой попытке модели.**

Автор рассказывает об ошибке первой попытки и описывает свои последующие попытки.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.webp" width="520" alt="Видео 1 · Ошибка создания снежной сцены"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4">Воспроизвести видео</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-77"></a>
### Пример 77: [Горный храм с красными воротами тории](https://x.com/ItsmeAjayKV/status/2125926039800943087) (автор [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Создайте прототип интерактивного восхождения с помощью одной подсказки.**

Автор сообщает, что GLM-5.4 создал сцену по одному запросу, без визуальных данных, агентной среды и вызовов инструментов. На видео красные ворота тории ведут по склону к храму. По словам автора, модель также добавила анимацию подъёма и звуковые эффекты.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.jpg" width="520" alt="Видео 1 · Горный храм с красными воротами тории"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-26

---

<a id="case-82"></a>
### Пример 82: [Проект стеклянной клавиатуры с Blender](https://x.com/dragono64v/status/2126722064455451050) (автор [@dragono64v](https://x.com/dragono64v))

**Спланируйте сложный 3D-проект, распределяя работу между агентами модели.**

По словам автора, GLM-5.4 составил план проекта, распределил задачи между другими агентами GLM-5.4 и использовал Blender для моделирования части клавиатуры. Автор сообщает, что работа вместе с рендерингом заняла 18 часов и 31 минуту и потребовала 530 миллионов токенов.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.jpg" width="520" alt="Видео 1 · Проект стеклянной клавиатуры с Blender"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-28

---

## 🚲 Велосипедные тесты

<a id="case-25"></a>
### Пример 25: [Быстрый велосипедный тест на пеликанах](https://x.com/kiteciyuan48037/status/2125475044331839732) (автор [@kiteciyuan48037](https://x.com/kiteciyuan48037))

**Используйте небольшую визуальную задачу, чтобы проверить первый результат.**

Автор идентифицирует скриншот как свой тест на пеликана GLM-5.4.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-25-01-e41f81c4dac1.webp" width="520" alt="Исходное изображение 1 · Быстрый велосипедный тест на пеликанах">

Type: Demo | Date: 2026-11-25

---

<a id="case-26"></a>
### Пример 26: [Вращение педалей назад в анимации пеликана](https://x.com/j4kcdq/status/2124777153984381252) (автор [@j4kcdq](https://x.com/j4kcdq))

**Проверьте направление циклического движения в анимации.**

Автор отмечает, что ноги крутят педали назад в узнаваемой сцене езды на велосипеде.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.webp" width="520" alt="Видео 1 · Вращение педалей назад в анимации пеликана"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4">Воспроизвести видео</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-27"></a>
### Пример 27: [Пеликан на велосипеде после четырех итераций](https://x.com/xiangning0/status/2124763740713435563) (автор [@xiangning0](https://x.com/xiangning0))

**Отслеживайте, как повторная генерация влияет на время доставки.**

Автор сообщает, что модель перебрала четыре версии и на возврат окончательной анимации ушло больше часа.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.webp" width="520" alt="Видео 1 · Пеликан на велосипеде после четырех итераций"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-28"></a>
### Пример 28: [Пеликан на велосипеде от северо-востока Китая до Антарктиды](https://x.com/NFT_Chen/status/2124740212744192088) (автор [@NFT_Chen](https://x.com/NFT_Chen))

**Обновляйте одновременно несколько индикаторов пользовательского интерфейса по мере продвижения персонажа по маршруту.**

Создатель показывает интерактивную страницу, на которой обновляются расстояние, температура, карта маршрута и индикатор выполнения по мере смены сцен.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.webp" width="520" alt="Видео 1 · Пеликан на велосипеде от северо-востока Китая до Антарктиды"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-23

---

## 🎮 Игровые прототипы

<a id="case-29"></a>
### Пример 29: [Прототип игры Brickworld](https://x.com/louszbd/status/2124763783805694457) (автор [@louszbd](https://x.com/louszbd))

**Создайте короткую игру с четкой финишной линией.**

Создатель описывает игру, которая заканчивается, когда игрок достигает стартовой площадки ракеты. На видео показана карта, точки и цели.

Связанные исходные сообщения · [@testingcatalog](https://x.com/testingcatalog/status/2124825630852194638), [@karanC_12](https://x.com/karanC_12/status/2124772516401168823)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.webp" width="520" alt="Видео 1 · Прототип игры Brickworld"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4">Воспроизвести видео</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.webp" width="520" alt="Видео 2 · Прототип игры Brickworld"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4">Воспроизвести видео</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-30"></a>
### Пример 30: [Боулинг ужастик](https://x.com/bijanbowen/status/2125460689015980038) (автор [@bijanbowen](https://x.com/bijanbowen))

**Создайте прототип игры с помощью Blender и Godot.**

Создатель называет оба инструмента и делится кадрами игрового процесса из сборки, созданной с помощью GLM-5.4.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.webp" width="520" alt="Видео 1 · Боулинг ужастик"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-31"></a>
### Пример 31: [Прототип игры «Курьер-райдер»](https://x.com/loktar00/status/2125102425824710670) (автор [@loktar00](https://x.com/loktar00))

**Поэкспериментируйте с изменениями точки обзора камеры во время игры.**

Создатель игры отмечает неожиданное изменение перспективы и показывает его в работающем прототипе.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.webp" width="520" alt="Видео 1 · Прототип игры «Курьер-райдер»"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-32"></a>
### Пример 32: [Генерируемая кодом игра «Танец льва»](https://x.com/leo114119/status/2125022416787415452) (автор [@leo114119](https://x.com/leo114119))

**Создайте 3D-игру с генерируемыми кодом изображениями и звуком.**

Автор сообщает о создании сцены, движений персонажей и перкуссии без предварительно существующих изображений или аудиофайлов и о сохранении размера игры менее 1 МБ.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.webp" width="520" alt="Видео 1 · Генерируемая кодом игра «Танец льва»"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-33"></a>
### Пример 33: [Видеоигра по бегу по тропе на рассвете](https://x.com/izag82161/status/2124926484565647535) (автор [@izag82161](https://x.com/izag82161))

**Создайте прототип внешнего вида и движения игры, посвященной бегу по пересеченной местности.**

Создатель публикует видеозапись прототипа, движущегося по горному хребту на рассвете.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.webp" width="520" alt="Видео 1 · Видеоигра по бегу по тропе на рассвете"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4">Воспроизвести видео</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-34"></a>
### Пример 34: [Незавершенный прототип воксельной песочницы](https://x.com/RezAIT00/status/2124891677362200902) (автор [@RezAIT00](https://x.com/RezAIT00))

**Просмотрите промежуточные кадры, если сборка останавливается раньше времени.**

Создатель говорит, что они остановили проект песочницы до его завершения, и делится тем, что сборка уже могла отобразить.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.webp" width="520" alt="Видео 1 · Незавершенный прототип воксельной песочницы"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4">Воспроизвести видео</a>

Type: Limit | Date: 2026-11-23

---

## 📚 Работа и исследования

<a id="case-35"></a>
### Пример 35: [Двухминутные видеоролики, объясняющие научные статьи](https://x.com/askalphaxiv/status/2124901790193967187) (автор [@askalphaxiv](https://x.com/askalphaxiv))

**Кратко изложите исследовательскую работу в коротком поясняющем видео.**

alphaXiv демонстрирует рабочий процесс преобразования бумаги в видео и сообщает, что видеоролики с актуальными статьями можно посмотреть на его домашней странице.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.webp" width="520" alt="Видео 1 · Двухминутные видеоролики, объясняющие научные статьи"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4">Воспроизвести видео</a>

Type: Integration | Date: 2026-11-23

---

## ⚖️ Сравнение моделей

<a id="case-36"></a>
### Пример 36: [Рождественский парк, каток](https://x.com/ItsmeAjayKV/status/2125745097430216940) (автор [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Сравните, как модели генерируют загруженные изометрические сцены по одному запросу.**

Автор запустил ту же подсказку на GLM-5.4 и DeepSeek и сравнил движения фигуристов, масштаб сцены и использование токенов.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.webp" width="520" alt="Видео 1 · Рождественский парк, каток"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-37"></a>
### Пример 37: [Качество и время выполнения 3D-моделирования](https://x.com/gmi_cloud/status/2125744736598409255) (автор [@gmi_cloud](https://x.com/gmi_cloud))

**Сравните качество изображения и затраченное время.**

GMI Cloud представляет GLM-5.4 наряду с Kimi K3.1 и сообщает, что в этом тесте запуск GLM занял примерно в десять раз больше времени.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.webp" width="520" alt="Видео 1 · Качество и время выполнения 3D-моделирования"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-38"></a>
### Пример 38: [Моделирование опрокидывания грузового корабля](https://x.com/AlicanKiraz0/status/2125643741616861346) (автор [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**Оценивайте волны, воду, заливающую корабль, и столкновения при различных случайных начальных значениях.**

Автор сравнил реализации задачи физики корабля GLM-5.4 и DeepSeek с использованием четырех случайных начальных чисел в статических и динамических испытаниях.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.webp" width="520" alt="Видео 1 · Моделирование опрокидывания грузового корабля"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4">Воспроизвести видео</a>

Type: Benchmark | Date: 2026-11-25

---

<a id="case-39"></a>
### Пример 39: [Бамбуковый лес и диорама панды](https://x.com/ItsmeAjayKV/status/2125544058680651964) (автор [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Используйте ту же подсказку для сравнения тумана, уклона местности и видимости объектов.**

Та же задача была запущена на GLM-5.4 и DeepSeek. Создатель обсуждает местность, туман, видимость панд и плотность сцены.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.webp" width="520" alt="Видео 1 · Бамбуковый лес и диорама панды"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-40"></a>
### Пример 40: [Цветущая вишня в японской деревне](https://x.com/ItsmeAjayKV/status/2125433632076837024) (автор [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Сравните две интерпретации одной и той же изометрической композиции.**

Автор попросил GLM-5.4 и DeepSeek построить горную деревню и подчеркивает различия в композиции и моделировании.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.webp" width="520" alt="Видео 1 · Цветущая вишня в японской деревне"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-41"></a>
### Пример 41: [Пеликан на велосипеде по сравнению с Opus 5.5](https://x.com/filicroval/status/2125300216257749281) (автор [@filicroval](https://x.com/filicroval))

**Отслеживайте стоимость создания двух моделей, когда обе получают одно и то же приглашение.**

Автор говорит, что для обеих моделей использовалась одна и та же подсказка, и сообщает о более низкой стоимости их запуска GLM.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.webp" width="520" alt="Видео 1 · Пеликан на велосипеде по сравнению с Opus 5.5"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-42"></a>
### Пример 42: [Задача по моделированию концепт-кара](https://x.com/sfxnz/status/2125239988623200754) (автор [@sfxnz](https://x.com/sfxnz))

**Сравните атмосферу и построение мира в одном задании.**

Автор использовал одну и ту же подсказку для GLM-5.4 и DeepSeek в соответствующих жгутах и комментариях к получившимся сценам.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.webp" width="520" alt="Видео 1 · Задача по моделированию концепт-кара"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-43"></a>
### Пример 43: [HungerG и GLM в одной строке](https://x.com/notjazii/status/2125209375782601108) (автор [@notjazii](https://x.com/notjazii))

**Сравните затраченное время и количество израсходованных токенов при максимальной настройке рассуждения, предлагаемой каждой моделью.**

Автор сообщает, используя общую подсказку, и записывает различные времена выполнения и потребление токенов в соответствии с собственными настройками.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.webp" width="520" alt="Видео 1 · HungerG и GLM в одной строке"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-44"></a>
### Пример 44: [Winterlicht Рождественская диорама](https://x.com/ivanfioravanti/status/2124937274148499896) (автор [@ivanfioravanti](https://x.com/ivanfioravanti))

**При сравнении визуальных эффектов учитывайте последующие исправления и задержку.**

Создатель опубликовал версии GLM-5.4 и Gemini 4 Neon и сообщает о разном времени выполнения и необходимости последующих исправлений в рабочем процессе GLM.

Связанные исходные сообщения · [@ivanfioravanti](https://x.com/ivanfioravanti/status/2125171316151951692)

<table>
<tr><td valign="top"><strong>GLM-5.4</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.webp" width="520" alt="Видео 1 · Winterlicht Рождественская диорама"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4">Воспроизвести видео</a></td><td valign="top"><strong>Gemini 4 Neon</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.webp" width="520" alt="Видео 2 · Winterlicht Рождественская диорама"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4">Воспроизвести видео</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-45"></a>
### Пример 45: [Ракетный Tesla SVG](https://x.com/leo114119/status/2125039198117749127) (автор [@leo114119](https://x.com/leo114119))

**Сравните глубину резкости, выхлоп ракеты и композицию.**

Параллельный тест SVG сравнивает глубину обработки и освещение в GLM-5.4 и Gemini 4 Neon.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.webp" width="520" alt="Видео 1 · Ракетный Tesla SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-46"></a>
### Пример 46: [Сравнение рендеринга воды с той же подсказкой](https://x.com/ItsmeAjayKV/status/2125019064225468475) (автор [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Сравните материалы и отражения на водных поверхностях, созданные по одному запросу.**

Создатель говорит, что GLM-5.4 и DeepSeek использовали одну и ту же подсказку без вызовов инструментов и сравнивали свою обработку воды.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.webp" width="520" alt="Видео 1 · Сравнение рендеринга воды с той же подсказкой"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-47"></a>
### Пример 47: [Пеликан едет на велосипеде в четырех версиях GLM](https://x.com/simonw/status/2125017693917155424) (автор [@simonw](https://x.com/simonw))

**Используйте одно и то же задание по рисованию, чтобы обнаружить изменения между выпусками.**

Саймон Уиллисон сравнивает версии 5.1 и 5.4 и подчеркивает сдвиг визуального стиля между 5.2 и 5.3.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-47-01-96266cfde9b0.webp" width="520" alt="Исходное изображение 1 · Пеликан едет на велосипеде в четырех версиях GLM">

Type: Evaluation | Date: 2026-11-24

---

<a id="case-48"></a>
### Пример 48: [Коллекция рисунков, созданных в ZCode.](https://x.com/leo114119/status/2125007234971164783) (автор [@leo114119](https://x.com/leo114119))

**Сравнивайте рисунки различных объектов, отслеживая прошедшее время и использование токенов.**

Сообщение включает скриншоты для GLM-5.4 и Gemini 4 Neon и записывает время и использование токенов при запуске ZCode.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-01-8714a6340e24.webp" width="520" alt="Исходное изображение 1 · Коллекция рисунков, созданных в ZCode."></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-02-31db5ae02082.webp" width="520" alt="Исходное изображение 2 · Коллекция рисунков, созданных в ZCode."></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-49"></a>
### Пример 49: [Воксельный кот опрокидывает стакан](https://x.com/filicroval/status/2124968635122721202) (автор [@filicroval](https://x.com/filicroval))

**Оценивайте движение, используя одну и ту же сцену в разных поколениях модели.**

Автор создал анимацию кошки с помощью GLM-5.4 и запустил ту же подсказку на GLM-5.3.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.webp" width="520" alt="Видео 1 · Воксельный кот опрокидывает стакан"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-50"></a>
### Пример 50: [Играбельность на двух моделях](https://x.com/JustinGorya/status/2124968064529662244) (автор [@JustinGorya](https://x.com/JustinGorya))

**Играйте в каждую версию игры, проверяйте, как ведут себя объекты, и сравнивайте, сколько времени потребовалось для создания каждой сборки.**

Тестер описывает ошибки и интерактивное поведение в обеих сборках. Gemini 4 Neon работал в Devin, поэтому инструменты различались.

На момент сбора информации в профиле X автора он был описан как представитель Devin в области искусственного интеллекта и познания.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.webp" width="520" alt="Видео 1 · Играбельность на двух моделях"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-51"></a>
### Пример 51: [Прототипы игр о подземельях](https://x.com/loktar00/status/2124956400304398741) (автор [@loktar00](https://x.com/loktar00))

**Сравните две модели одной и той же концепции подземелий.**

Создатель делится примерами запуска GLM-5.4 и DeepSeek Flash и указывает, где была опубликована подсказка о подземелье.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.webp" width="520" alt="Видео 1 · Прототипы игр о подземельях"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-52"></a>
### Пример 52: [Пчела на подсолнухе](https://x.com/loktar00/status/2124931575372509439) (автор [@loktar00](https://x.com/loktar00))

**Сравните результаты двух моделей на небольшой сцене природы.**

Создатель публикует параллельные результаты GLM-5.4 и DeepSeek для задачи «пчела и подсолнух».

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.webp" width="520" alt="Видео 1 · Пчела на подсолнухе"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-53"></a>
### Пример 53: [Воксельная сцена Tiger Reef](https://x.com/ivanfioravanti/status/2124919049008112119) (автор [@ivanfioravanti](https://x.com/ivanfioravanti))

**Сбалансируйте детализацию вокселей и геометрическую точность.**

Создатель сравнивает GLM-5.4 с DeepSeek и сообщает о более подробной информации, а также о некоторых ошибках геометрии в результате GLM.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.webp" width="520" alt="Видео 1 · Воксельная сцена Tiger Reef"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-54"></a>
### Пример 54: [Моделирование сломанного аквариума](https://x.com/plotarmordev/status/2124896438295638375) (автор [@plotarmordev](https://x.com/plotarmordev))

**Прежде чем сравнивать моделируемые движения, убедитесь, что открывается каждая сгенерированная страница моделирования.**

Автор сообщает, что первоначальную страницу GLM-5.4 не удалось загрузить, а версия Opus 5.5 показывала падение уровня воды.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.webp" width="520" alt="Видео 1 · Моделирование сломанного аквариума"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4">Воспроизвести видео</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-55"></a>
### Пример 55: [Миниатюрные прототипы футуристических гоночных игр](https://x.com/loktar00/status/2124887319161590107) (автор [@loktar00](https://x.com/loktar00))

**Сравните, как две модели разыгрывают небольшую гоночную игру.**

Создатель представляет версии GLM-5.4 и DeepSeek Flash бок о бок в одном видео.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.webp" width="520" alt="Видео 1 · Миниатюрные прототипы футуристических гоночных игр"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-56"></a>
### Пример 56: [Баскетбольная площадка вишневого цвета](https://x.com/mhgd3250905/status/2124884267436228885) (автор [@mhgd3250905](https://x.com/mhgd3250905))

**Сравните иллюстрированную ночную сцену и запишите время ее создания.**

Создатель сообщает, что эта сцена уличного баскетбола заняла 11 минут с Gemini 4 Neon и около 108 минут с GLM-5.4.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.webp" width="520" alt="Видео 1 · Баскетбольная площадка вишневого цвета"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4">Воспроизвести видео</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.webp" width="520" alt="Видео 2 · Баскетбольная площадка вишневого цвета"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4">Воспроизвести видео</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-57"></a>
### Пример 57: [Пеликан на велосипеде, анимированный тремя моделями](https://x.com/bebuu_ai/status/2124827231025537347) (автор [@bebuu_ai](https://x.com/bebuu_ai))

**Сравните анимированные результаты трех моделей в одном задании.**

Автор показывает результаты GPT-6.2 Astra, GLM-5.4 и Gemini 4 Neon в соревновании с пеликаном на велосипеде.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.webp" width="520" alt="Видео 1 · Пеликан на велосипеде, анимированный тремя моделями"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-58"></a>
### Пример 58: [Сравнение интерфейса GLM и DeepSeek](https://x.com/ItsmeAjayKV/status/2124801100918448547) (автор [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Сравните новую модель с установленным базовым уровнем интерфейса.**

Создатель использует свою обычную модель DeepSeek в качестве эталона и публикует параллельные результаты.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.webp" width="520" alt="Видео 1 · Сравнение интерфейса GLM и DeepSeek"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-59"></a>
### Пример 59: [Павлин на велосипеде в одном HTML-файле](https://x.com/SahilPanhotra/status/2124798575809077306) (автор [@SahilPanhotra](https://x.com/SahilPanhotra))

**Сравните детали перьев, геометрию велосипеда и визуальную композицию.**

Создатель использует однофайловый вызов SVG и делится результатами GLM-5.4 и параллельными вариантами, включая сравнение с Opus 5.5.

Связанные исходные сообщения · [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124781320182374732), [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124773787006840914), [@xingzengji](https://x.com/xingzengji/status/2124793567260639395)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.webp" width="520" alt="Видео 1 · Павлин на велосипеде в одном HTML-файле"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4">Воспроизвести видео</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.webp" width="520" alt="Видео 2 · Павлин на велосипеде в одном HTML-файле"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4">Воспроизвести видео</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.webp" width="520" alt="Видео 3 · Павлин на велосипеде в одном HTML-файле"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4">Воспроизвести видео</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-60"></a>
### Пример 60: [Игра Frogger в двух версиях GLM](https://x.com/ivanfioravanti/status/2124785920683520487) (автор [@ivanfioravanti](https://x.com/ivanfioravanti))

**Сравните спрайты персонажей и анимацию, созданные с помощью одной и той же подсказки игрового процесса.**

Создатель запустил ту же подсказку на GLM-5.4 и GLM-5.2 и указал на спрайты и анимацию персонажей новой версии.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.webp" width="520" alt="Видео 1 · Игра Frogger в двух версиях GLM"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-61"></a>
### Пример 61: [Снежная деревня, визуализированная с помощью Gaussian Splat](https://x.com/loktar00/status/2124775277482086796) (автор [@loktar00](https://x.com/loktar00))

**Сравните визуальное оформление той же заснеженной деревни.**

Автор сначала сравнивает GLM-5.4 с DeepSeek Flash и добавляет второе сравнение с GPT-6.2 Astra.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.webp" width="520" alt="Видео 1 · Снежная деревня, визуализированная с помощью Gaussian Splat"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4">Воспроизвести видео</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.webp" width="520" alt="Видео 2 · Снежная деревня, визуализированная с помощью Gaussian Splat"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4">Воспроизвести видео</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-62"></a>
### Пример 62: [Дождливый магазин в ZCode](https://x.com/leo114119/status/2124764112353992929) (автор [@leo114119](https://x.com/leo114119))

**Сравните отражения от мокрой поверхности и освещение при различных настройках.**

Создатель опубликовал результаты GLM-5.4 при высоких и максимальных настройках рассуждения со сравнением с GLM-5.3 и Gemini 4 Hydrogen.

Связанные исходные сообщения · [@leo114119](https://x.com/leo114119/status/2124758230543093796), [@leo114119](https://x.com/leo114119/status/2124755743056535781)

<table>
<tr><td valign="top"><strong>GLM-5.4 vs. GLM-5.3</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.webp" width="520" alt="Видео 1 · Дождливый магазин в ZCode"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4">Воспроизвести видео</a></td><td valign="top"><strong>GLM-5.4 vs. Gemini 4 Hydrogen</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.webp" width="520" alt="Видео 2 · Дождливый магазин в ZCode"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4">Воспроизвести видео</a></td></tr>
<tr><td valign="top"><strong>GLM-5.4 Max</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.webp" width="520" alt="Видео 3 · Дождливый магазин в ZCode"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4">Воспроизвести видео</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-63"></a>
### Пример 63: [Плавающий остров и вода, созданные по одному запросу](https://x.com/ItsmeAjayKV/status/2124763173526094324) (автор [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Сравните, завершают ли модели структуру и естественным образом соединяют воду при одном запросе.**

Автор делится результатами GLM-5.4 и Qwen4-max и обсуждает структуру сцены и связь с водой.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.webp" width="520" alt="Видео 1 · Плавающий остров и вода, созданные по одному запросу"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-64"></a>
### Пример 64: [Качество 3D-сцены в четырех моделях](https://x.com/SPAC89/status/2124760560445030409) (автор [@SPAC89](https://x.com/SPAC89))

**Оцените визуализированные сцены вместе с настройками рассуждения, используемыми каждой моделью.**

Автор делится 3D-сравнением GLM-5.4, Gemini, Opus и Fable и обсуждает, сколько времени было потрачено на максимальную настройку рассуждения.

Связанные исходные сообщения · [@SPAC89](https://x.com/SPAC89/status/2124828293505409471)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.webp" width="520" alt="Видео 1 · Качество 3D-сцены в четырех моделях"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4">Воспроизвести видео</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.webp" width="520" alt="Видео 2 · Качество 3D-сцены в четырех моделях"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4">Воспроизвести видео</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-65"></a>
### Пример 65: [Стеклянный механический павлин, анимация](https://x.com/leo114119/status/2124746198141849605) (автор [@leo114119](https://x.com/leo114119))

**Сравните рендеринг материала и время выполнения одной и той же задачи SVG.**

Первоначальный создатель делится результатами GLM-5.4 и Gemini 4 Hydrogen и говорит, что запуск GLM занял больше часа.

Связанные исходные сообщения · [@AnikaCodes](https://x.com/AnikaCodes/status/2124758818349527508), [@leo114119](https://x.com/leo114119/status/2124745667696619877)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.webp" width="520" alt="Видео 1 · Стеклянный механический павлин, анимация"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4">Воспроизвести видео</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.webp" width="520" alt="Видео 2 · Стеклянный механический павлин, анимация"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4">Воспроизвести видео</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-66"></a>
### Пример 66: [Танец лунной походки, анимированный в двух версиях GLM.](https://x.com/LatentOperatorX/status/2124757545701269827) (автор [@LatentOperatorX](https://x.com/LatentOperatorX))

**Сравните затраченное время и стоимость генерации, сохраняя при этом настройки задачи.**

Автор сообщает о запуске GLM-5.3 и GLM-5.4 с одинаковыми приглашениями и настройками и публикует два результата.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.webp" width="520" alt="Видео 1 · Танец лунной походки, анимированный в двух версиях GLM."></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-67"></a>
### Пример 67: [Пеликан на велосипеде в ZCode по сравнению с Gemini](https://x.com/leo114119/status/2124730925233885656) (автор [@leo114119](https://x.com/leo114119))

**Сравните композицию окружающей среды с характером и деталями велосипеда.**

Создатель делится ранними тестами, SVG для прибрежной езды и параллельным сравнением с Gemini 4 Hydrogen.

Связанные исходные сообщения · [@leo114119](https://x.com/leo114119/status/2124730278992367846), [@leo114119](https://x.com/leo114119/status/2124723789133213993), [@wanxubo](https://x.com/wanxubo/status/2124731136744260033)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.webp" width="520" alt="Видео 1 · Пеликан на велосипеде в ZCode по сравнению с Gemini"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4">Воспроизвести видео</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.webp" width="520" alt="Видео 2 · Пеликан на велосипеде в ZCode по сравнению с Gemini"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4">Воспроизвести видео</a></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-03-b549bca4479e.webp" width="520" alt="Исходное изображение 3 · Пеликан на велосипеде в ZCode по сравнению с Gemini"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-68"></a>
### Пример 68: [Пеликан на велосипеде в GLM-5.3 и 5.4.](https://x.com/aiislove666/status/2124729233750815033) (автор [@aiislove666](https://x.com/aiislove666))

**Посмотрите, как два релиза подходят к одному и тому же визуальному тесту.**

Создатель публикует оба результата велосипедного пеликана рядом.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.webp" width="520" alt="Видео 1 · Пеликан на велосипеде в GLM-5.3 и 5.4."></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-69"></a>
### Пример 69: [Собор, библиотека двойной спирали и турбина](https://x.com/dragono64v/status/2124488983451410486) (автор [@dragono64v](https://x.com/dragono64v))

**Сравните геометрию в архитектурных и механических предметах.**

В сообщениях представлена одна предварительная демонстрационная версия GPT-6 Astra и описаны различия в структуре и освещении для трех задач.

Связанные исходные сообщения · [@NFT_Chen](https://x.com/NFT_Chen/status/2124479514080399700)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.webp" width="520" alt="Видео 1 · Собор, библиотека двойной спирали и турбина"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-70"></a>
### Пример 70: [SVG-анимация фортепиано под лимонным деревом](https://x.com/xiax0603/status/2124413596696535508) (автор [@xiax0603](https://x.com/xiax0603))

**Сравните плоскую иллюстрацию и объемную постановку в одном задании.**

В сообщениях показаны превью GLM-5.4 и Gemini 4 Neon, интерпретирующие одну и ту же фортепианную сцену с разными подходами к свету и глубине.

Связанные исходные сообщения · [@leo114119](https://x.com/leo114119/status/2124402515877982464), [@leo114119](https://x.com/leo114119/status/2124391456987288009)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.webp" width="520" alt="Видео 1 · SVG-анимация фортепиано под лимонным деревом"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4">Воспроизвести видео</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.webp" width="520" alt="Видео 2 · SVG-анимация фортепиано под лимонным деревом"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4">Воспроизвести видео</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.webp" width="520" alt="Видео 3 · SVG-анимация фортепиано под лимонным деревом"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4">Воспроизвести видео</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-71"></a>
### Пример 71: [SVG-изображение австралийского кенгуру на велосипеде.](https://x.com/leo114119/status/2124409905046261784) (автор [@leo114119](https://x.com/leo114119))

**Сравните две версии модели GLM на анимации персонажа, едущего на велосипеде.**

Создатель делится результатами предварительного просмотра GLM-5.4 с GLM-5.3. Во втором посте указан первоначальный создатель.

Связанные исходные сообщения · [@ItsmeAjayKV](https://x.com/ItsmeAjayKV/status/2124447380158509143)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.webp" width="520" alt="Видео 1 · SVG-изображение австралийского кенгуру на велосипеде."></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-72"></a>
### Пример 72: [Анимация лунной ветряной турбины](https://x.com/leo114119/status/2124407526037078461) (автор [@leo114119](https://x.com/leo114119))

**Проверьте, соответствует ли созданный дизайн своей физической предпосылке.**

Предварительное сравнение с Gemini 4 Neon определяет отсутствие ветра на Луне как ограничение.

Связанные исходные сообщения · [@leo114119](https://x.com/leo114119/status/2124391946756231313)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.webp" width="520" alt="Видео 1 · Анимация лунной ветряной турбины"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4">Воспроизвести видео</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.webp" width="520" alt="Видео 2 · Анимация лунной ветряной турбины"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4">Воспроизвести видео</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-73"></a>
### Пример 73: [Сравнение крытой гоночной трассы](https://x.com/loktar00/status/2125386096213446760) (автор [@loktar00](https://x.com/loktar00))

**Сравните расположение дорожек, окружающее освещение и композицию сцены.**

Создатель показывает кадры GLM-5.4 и DeepSeek в одном посте.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.webp" width="520" alt="Видео 1 · Сравнение крытой гоночной трассы"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-74"></a>
### Пример 74: [Светящиеся грибы ночью](https://x.com/filicroval/status/2125346218565914723) (автор [@filicroval](https://x.com/filicroval))

**Сравните две модели в ночной сцене, используя одну и ту же подсказку.**

Автор говорит, что в этом тесте выходы GLM-5.4 и Opus 5.5 выглядели одинаково.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.webp" width="520" alt="Видео 1 · Светящиеся грибы ночью"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-75"></a>
### Пример 75: [Сцена из трех моделей с неудачной базовой линией](https://x.com/loktar00/status/2124968349020930400) (автор [@loktar00](https://x.com/loktar00))

**Прогоны модели документа, которые не дали полезного результата наряду с видимыми сравнениями.**

Автор показывает GLM-5.4, DeepSeek Flash и GPT-6.2 Astra после того, как исходный запуск Inkling Mini не дал полезного результата.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.webp" width="520" alt="Видео 1 · Сцена из трех моделей с неудачной базовой линией"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-76"></a>
### Пример 76: [Сравнение рендеринга гидросамолета](https://x.com/Mr_Salio/status/2124792127422959781) (автор [@Mr_Salio](https://x.com/Mr_Salio))

**Сравните воду, форму самолета и кадрирование в сгенерированных сценах.**

В источнике показаны версии GLM-5.4 и Gemini 4 Neon в одном видео.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.webp" width="520" alt="Видео 1 · Сравнение рендеринга гидросамолета"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-78"></a>
### Пример 78: [Сравнение моделей Terminal-Bench 4.0](https://x.com/gosrum/status/2125929544439713793) (автор [@gosrum](https://x.com/gosrum))

**Сравните оценки разных поколений моделей за выполнение заданий в терминале.**

Оценщик делится двумя диаграммами Terminal-Bench 4.0 и сообщает, что GLM-5.4 набрал больше баллов, чем GLM-5.3 в их тесте. Конфигурации различаются в зависимости от модели. Для диаграммы затрат оценщик использовал цены предыдущей версии GLM в качестве оценки.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-01-85bbd5ef21a3.jpg" width="520" alt="Исходное изображение 1 · Сравнение моделей Terminal-Bench 4.0"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-02-45920d7a004c.jpg" width="520" alt="Исходное изображение 2 · Сравнение моделей Terminal-Bench 4.0"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-26

---

<a id="case-79"></a>
### Пример 79: [Оптимизация KernelBench-CUDA по трем задачам](https://x.com/elliotarledge/status/2126014403237830883) (автор [@elliotarledge](https://x.com/elliotarledge))

**Сравните правильность и то, как оптимизация прогрессирует с течением времени.**

По словам автора, на RTX PRO 6000 модель GLM-5.4 справилась со всеми тремя задачами CUDA, а GLM-5.3 — с одной. Графики показывают ход оптимизации декодирования, объединённого MoE и разреженного внимания в сравнении с другими моделями.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-79-01-f8758415bb2f.jpg" width="520" alt="Исходное изображение 1 · Оптимизация KernelBench-CUDA по трем задачам">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-80"></a>
### Пример 80: [Траектория оптимизации KernelBench-Mega](https://x.com/elliotarledge/status/2126014667281793521) (автор [@elliotarledge](https://x.com/elliotarledge))

**Сравните время до первого результата с оценкой и итоговое ускорение.**

Автор сообщает, что GLM-5.4 потратил более пяти часов на прототипирование перед запуском и достиг ускорения в 24,5 раза примерно через 14 часов. На диаграмме сравнивается этот пробег с тремя другими моделями.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-80-01-33e87e439438.jpg" width="520" alt="Исходное изображение 1 · Траектория оптимизации KernelBench-Mega">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-81"></a>
### Пример 81: [Сравнение диорам с заснеженной теплицей](https://x.com/ItsmeAjayKV/status/2126653175168176234) (автор [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Сравните детали сцены и число выходных токенов в одной 3D-задаче.**

Автор попросил GLM-5.4 и DeepSeek V4.1 Flash 1017 построить садовый сарай и стеклянную теплицу без визуальных входных данных. В этом запуске ему больше понравилось, как DeepSeek изобразил снег и теплицу. По его данным, GLM-5.4 использовал 81 945 выходных токенов, а DeepSeek — 184 139.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.jpg" width="520" alt="Видео 1 · Сравнение диорам с заснеженной теплицей"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-28

---

<a id="case-83"></a>
### Пример 83: [Сравнение пиксельных диорам двух моделей](https://x.com/ItsmeAjayKV/status/2126896181951291868) (автор [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Сравните компоновку сцены и управление в одной 3D-задаче.**

Автор сравнил GLM-5.4 и DeepSeek V4.1 Flash 1017 на задаче создания трёхмерной пиксельной диорамы. Визуальные входные данные, среда запуска агентов и вызовы инструментов не использовались. Для исправления ошибок выполнения разрешалась повторная попытка. Автор отмечает схожий расход токенов и отдаёт предпочтение компоновке, деталям и управлению в версии GLM-5.4.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.jpg" width="520" alt="Видео 1 · Сравнение пиксельных диорам двух моделей"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-29

---

<a id="case-84"></a>
### Пример 84: [Тест четырёх моделей на симуляции фабрики](https://x.com/AlicanKiraz0/status/2127096004721696994) (автор [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**Оцените планирование задач и координацию роботов в HTML-симуляции без подключения к сети.**

Автор попросил четыре модели создать 60-секундную симуляцию фабрики в одном HTML-файле, работающем без подключения к сети. В задании было шесть станков, два автономных транспортных робота и 24 задания. По оценке автора, GLM-5.4 набрал 86/100, Gemini 4 Neon — 92, GPT-6.2 Sol — 90, DeepSeek V4.1 Flash 1017 — 85.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.jpg" width="520" alt="Видео 1 · Тест четырёх моделей на симуляции фабрики"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4">Воспроизвести видео</a>

Type: Benchmark | Date: 2026-11-29

---

<a id="case-85"></a>
### Пример 85: [Сравнение пиксельных диорам святилища на склоне](https://x.com/ItsmeAjayKV/status/2127265388920799315) (автор [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Сравните детализацию пиксельной графики и ночное освещение в одной 3D-задаче.**

Автор дал GLM-5.4 и DeepSeek V4.1 Flash 1017 одинаковое задание: сочетать пиксельную графику и трёхмерную диораму. Ему больше понравилась общая сцена от GLM-5.4 и ночное освещение от DeepSeek. По его данным, GLM-5.4 использовал 101 916 токенов, а DeepSeek — 206 686.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.jpg" width="520" alt="Видео 1 · Сравнение пиксельных диорам святилища на склоне"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4">Воспроизвести видео</a>

Type: Evaluation | Date: 2026-11-30

---

<a id="case-86"></a>
### Пример 86: [Оценка оптимизации обучения на Ascend 910C](https://x.com/purshow04/status/2127461327383958006) (автор [@purshow04](https://x.com/purshow04))

**Измерьте ускорение обучения и использование FLOPs модели при оптимизации агентом.**

Команда ResearchBoost проверила, как агенты оптимизируют обучение LLaVA-1.5-7B в BF16 на восьми ускорителях Ascend 910C. В десятичасовом сравнении утилизация FLOPs модели (MFU) составила 51,9% у GLM-5.4 и 56,5% у Gemini 4 Neon. В отдельном запуске с ascend-opt команда сообщила о 59,25% MFU и ускорении в 6,84 раза относительно базового результата для GLM-5.4.

Связанные исходные сообщения · [@XuHuang1031](https://x.com/XuHuang1031/status/2127410116060402098)

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-01-e1f86fd40d9a.jpg" width="520" alt="Исходное изображение 1 · Оценка оптимизации обучения на Ascend 910C"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-02-36aa506b0542.jpg" width="520" alt="Исходное изображение 2 · Оценка оптимизации обучения на Ascend 910C"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-03-6717ba38d4f9.jpg" width="520" alt="Исходное изображение 3 · Оценка оптимизации обучения на Ascend 910C"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-04-b0fc64d06a32.jpg" width="520" alt="Исходное изображение 4 · Оценка оптимизации обучения на Ascend 910C"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-05-acc0cd7415e2.jpg" width="520" alt="Исходное изображение 5 · Оценка оптимизации обучения на Ascend 910C"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-06-3ab6561f52d0.jpg" width="520" alt="Исходное изображение 6 · Оценка оптимизации обучения на Ascend 910C"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-30

---

<a id="related-repositories"></a>
## Связанные репозитории

- [Изучите официальный репозиторий ZCode.](https://github.com/zai-org/ZCode) · Рабочее пространство Z.ai для кодирования с открытым исходным кодом с интерфейсами рабочего стола, браузера и терминала.

<a id="acknowledge"></a>
## 🙏 Благодарности

Спасибо создателям и сообществам, опубликовавшим собранные здесь эксперименты.

[@ItsmeAjayKV](https://x.com/ItsmeAjayKV), [@NFT_Chen](https://x.com/NFT_Chen), [@ivanfioravanti](https://x.com/ivanfioravanti), [@heRiverYY](https://x.com/heRiverYY), [@leo114119](https://x.com/leo114119), [@cfenghub](https://x.com/cfenghub), [@superalesha](https://x.com/superalesha), [@kepochnik](https://x.com/kepochnik), [@dragono64v](https://x.com/dragono64v), [@Mr_Salio](https://x.com/Mr_Salio), [@qwjcool](https://x.com/qwjcool), [@niklaslenz_ai](https://x.com/niklaslenz_ai), [@nemumusitocha](https://x.com/nemumusitocha), [@Kmno4Z62942](https://x.com/Kmno4Z62942), [@RezAIT00](https://x.com/RezAIT00), [@mikeluan123](https://x.com/mikeluan123), [@loktar00](https://x.com/loktar00), [@kiteciyuan48037](https://x.com/kiteciyuan48037), [@j4kcdq](https://x.com/j4kcdq), [@xiangning0](https://x.com/xiangning0), [@louszbd](https://x.com/louszbd), [@bijanbowen](https://x.com/bijanbowen), [@izag82161](https://x.com/izag82161), [@askalphaxiv](https://x.com/askalphaxiv), [@gmi_cloud](https://x.com/gmi_cloud), [@AlicanKiraz0](https://x.com/AlicanKiraz0), [@filicroval](https://x.com/filicroval), [@sfxnz](https://x.com/sfxnz), [@notjazii](https://x.com/notjazii), [@simonw](https://x.com/simonw), [@JustinGorya](https://x.com/JustinGorya), [@plotarmordev](https://x.com/plotarmordev), [@mhgd3250905](https://x.com/mhgd3250905), [@bebuu_ai](https://x.com/bebuu_ai), [@SahilPanhotra](https://x.com/SahilPanhotra), [@SPAC89](https://x.com/SPAC89), [@LatentOperatorX](https://x.com/LatentOperatorX), [@aiislove666](https://x.com/aiislove666), [@xiax0603](https://x.com/xiax0603), [@gosrum](https://x.com/gosrum), [@elliotarledge](https://x.com/elliotarledge), [@purshow04](https://x.com/purshow04)

Если дело требует исправления или удаления кредита, откройте проблему, указав ссылку на источник.
