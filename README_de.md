<div align="center">

<a href="https://www.zhipuai.cn/zh/news/164?utm_source=github&utm_medium=banner&utm_campaign=awesome-glm-5-4-use-cases&utm_content=readme_banner"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/banner/glm-5-4-use-cases-banner.png" alt="Anwendungsbeispiele für GLM-5.4" width="760"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE) [![GLM-5.4 in ZCode ausprobieren](https://img.shields.io/badge/GLM--5.4_in_ZCode_ausprobieren-2563EB)](https://zcode.z.ai/en?utm_source=github&utm_medium=badge&utm_campaign=awesome-glm-5-4-use-cases&utm_content=model_try)

[![English](https://img.shields.io/badge/English-111111)](README.md) [![Español](https://img.shields.io/badge/Espa%C3%B1ol-ffb703)](README_es.md) [![Português](https://img.shields.io/badge/Portugu%C3%AAs-2a9d8f)](README_pt.md) [![日本語](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-52b788)](README_ja.md) [![한국어](https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-4ea8de)](README_ko.md) [![Deutsch](https://img.shields.io/badge/Deutsch-f4a261)](README_de.md) [![Français](https://img.shields.io/badge/Fran%C3%A7ais-e76f51)](README_fr.md) [![Türkçe](https://img.shields.io/badge/T%C3%BCrk%C3%A7e-d62828)](README_tr.md) [![繁體中文](https://img.shields.io/badge/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-8338ec)](README_zh-TW.md) [![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-ef476f)](README_zh-CN.md) [![Русский](https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-577590)](README_ru.md)

</div>

## 🍌 Einführung

Eine kuratierte Sammlung von GLM-5.4-Anwendungsfällen für Entwickler, die sich mit kreativem Codieren, interaktiven Demos und Modellbewertungen befassen.

Durchsuchen Sie die Projekte nach Aufgabe, folgen Sie den Originalbeiträgen für den Kontext und nutzen Sie die Vergleiche, um Ihr nächstes Experiment auszuwählen.

## 📊 Übersicht

- **96 ausgewählte GLM-5.4-Anwendungsfälle** · darunter 57 Modellvergleiche und Berichterstattung über 3D-Szenen, Animationen, Spielprototypen, Fahrradherausforderungen und Forschung.
- Jeder Eintrag enthält einen Quellbeitrag, ein Buchungskonto, ein Datum, eine praktische Erkenntnis und einen visuellen Beweis.

> [!NOTE]
> Ergebnisse und Laufzeiten stammen aus eigenen Tests der Autoren. Wenn Autoren unterschiedliche Tools oder Vorschau-Builds verwendet haben, gibt der Eintrag diesen Kontext an.

<a id="quick-start"></a>
## ⚡ Schnellstart

[GLM-5.4 in ZCode ausprobieren](https://zcode.z.ai/en?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-glm-5-4-use-cases&utm_content=browser_try). Melden Sie sich mit GLM Coding Plan in ZCode an, wählen Sie GLM-5.4 aus und beginnen Sie mit einer Aufgabe aus dieser Sammlung. Um Läufe zu vergleichen, notieren Sie die Eingabeaufforderung, die Tools, die Argumentationseinstellung und die verstrichene Zeit.

## 📑 Inhaltsverzeichnis

| Fall | Kategorie | Was gezeigt wird | Typ |
| --- | --- | --- | --- |
| [Kiefernholzhütte mit Tag-Nacht-Steuerung](#case-1) | 3D, Animation und Video | Erstellen Sie eine kleine Szene mit interaktiver Beleuchtung und Wetter. | Demo |
| [Australisches Outback-Diorama](#case-2) | 3D, Animation und Video | Erstellen Sie das Grundlayout einer Landschaft mit animierten Tieren und Sonnenuntergangsbeleuchtung. | Demo |
| [Blender-Mondmissionsanimation](#case-3) | 3D, Animation und Video | Sehen Sie, wie eine codegesteuerte Animation eine Mondmission inszeniert. | Demo |
| [Fliegende Pagode aus der Drachenperspektive](#case-4) | 3D, Animation und Video | Erstellen Sie eine Szene um einen gerichteten Kamerablickpunkt. | Demo |
| [3D-Modell einer mechanischen Uhr](#case-5) | 3D, Animation und Video | Untersuchen Sie ein erzeugtes mechanisches Objekt, bevor Sie ein zweites Modell testen. | Demo |
| [Tag und Nacht um ein Haus mit einem Jacarandabaum](#case-6) | 3D, Animation und Video | Überprüfen Sie, ob eine Szene bei wechselndem Licht kohärent bleibt. | Demo |
| [Unvollendeter 3D-Raketenstart](#case-7) | 3D, Animation und Video | Legen Sie ein Zeitlimit für eine komplexe 3D-Generierungsaufgabe fest. | Limit |
| [Schwebende Voxeltürme](#case-8) | 3D, Animation und Video | Untersuchen Sie die Vielfalt in einer Voxelszene mit mehreren Objekten. | Demo |
| [Beat-synchronisierte Partikelanimation](#case-9) | 3D, Animation und Video | Überprüfen Sie, ob eine generierte Animation ihr Leistungsziel erfüllt. | Limit |
| [Leuchtturm mit Drahtgitter-Schalter](#case-10) | 3D, Animation und Video | Geben Sie den Zuschauern Beleuchtungssteuerung und einen Schalter für das Drahtmodell in einer generierten Three.js-Szene. | Demo |
| [Photonenverfolgungs-Renderer im Rohformat WebGL2](#case-11) | 3D, Animation und Video | Fragen Sie nach einer Grafikimplementierung ohne externe Bibliotheken. | Demo |
| [Ein Flug vom Weltraum zur Erde](#case-12) | 3D, Animation und Video | Erstellen Sie einen Prototyp mit einer Kamera, die sich kontinuierlich auf einen Planeten zubewegt. | Demo |
| [Rainy-Convenience-Store-Demo](#case-13) | 3D, Animation und Video | Untersuchen Sie Regen, Licht und Farbe in einer kurzen Stadtszene. | Demo |
| [Japanisches Reise-Popup-Buch](#case-14) | 3D, Animation und Video | Bauen Sie eine Umblätterbewegung in ein Papierdiorama ein. | Demo |
| [Interaktive 3D-Vogelbeobachtung](#case-15) | 3D, Animation und Video | Erstellen Sie mithilfe mathematischer Geometrie und Shader eine Nahaufnahme einer 3D-Wildtierszene. | Demo |
| [ASCII-Animation auf einer Küstenstraße](#case-16) | 3D, Animation und Video | Überprüfen Sie, wie das Modell einen Tippfehler interpretiert, bevor Sie eine lange Generierung starten. | Limit |
| [Terra Cubus Voxelplanet](#case-17) | 3D, Animation und Video | Fügen Sie sechs verschiedene Umgebungen in eine interaktive Szene ein. | Demo |
| [Wiederholung des Castle-Referenzbilds](#case-18) | 3D, Animation und Video | Stellen Sie sicher, dass das Referenzbild gelesen wurde, bevor Sie das Ergebnis beurteilen. | Limit |
| [Sensenmann reitet nachts in einer Voxelszene](#case-19) | 3D, Animation und Video | Erzeugen Sie eine stilisierte Voxelszene mit Ton und Bewegung. | Demo |
| [Einzelne Li River- und FPS-Prototypen](#case-20) | 3D, Animation und Video | Verpacken Sie interaktive Prototypen als gemeinsam nutzbare HTML-Dateien. | Demo |
| [Digitale Nachbildung einer Straße in Tokio](#case-21) | 3D, Animation und Video | Überprüfen Sie eine Stadtszene auf Layout, Beleuchtung und Tiefe. | Demo |
| [Wiederaufbau der Pariser Straßen](#case-22) | 3D, Animation und Video | Prüfen Sie, ob die generierte Stadtszene als die beabsichtigte Stadt erkennbar ist. | Demo |
| [Musikvideoanimation für Hello! Hello!](#case-23) | 3D, Animation und Video | Orchestrieren Sie Bildmaterial und Musik als separate Teile eines Video-Workflows. | Demo |
| [Fehler bei der Generierung der Schneeszene](#case-24) | 3D, Animation und Video | Überprüfen Sie, ob das Senden von Folgenachrichten einen Fehler im ersten Versuch des Modells behebt. | Limit |
| [Bergschrein mit roten Torii](#case-77) | 3D, Animation und Video | Erstellen Sie einen Prototyp eines interaktiven Aufstiegs mit einer einzigen Eingabeaufforderung. | Demo |
| [Glastastatur-Projekt mit Blender](#case-82) | 3D, Animation und Video | Plane ein komplexes 3D-Projekt mit mehreren Modellagenten. | Demo |
| [Küstendiorama in Knetoptik](#case-87) | 3D, Animation und Video | Erprobe Stop-Motion-Optik in einer einzigen 3D-Generierung. | Demo |
| [Voxelgarten mit Pagode](#case-94) | 3D, Animation und Video | Prüfe nach einer langen Generierung die Details der Szene. | Demo |
| [Ein kurzer Pelikan-Fahrradtest](#case-25) | Fahrradtests | Verwenden Sie eine kleine visuelle Aufgabe, um das erste Ergebnis zu überprüfen. | Demo |
| [Rückwärtstreten in einer Pelikan-Animation](#case-26) | Fahrradtests | Überprüfen Sie die Richtung der zyklischen Bewegung in einer Animation. | Limit |
| [Pelikan beim Fahrradfahren nach vier Iterationen](#case-27) | Fahrradtests | Verfolgen Sie, wie sich die wiederholte Generierung auf die Zeit bis zur Lieferung auswirkt. | Demo |
| [Pelikan radelt von Nordostchina in die Antarktis](#case-28) | Fahrradtests | Aktualisieren Sie mehrere Benutzeroberflächenindikatoren gleichzeitig, während der Charakter eine Route entlangschreitet. | Demo |
| [Brickworld-Spielprototyp](#case-29) | Spielprototypen | Erstellen Sie ein kurzes Spiel mit einer klaren Ziellinie. | Demo |
| [Bowling-Horrorspiel](#case-30) | Spielprototypen | Erstellen Sie einen Prototyp eines Spiels mit Blender und Godot. | Demo |
| [Prototyp des Courier Rider-Spiels](#case-31) | Spielprototypen | Experimentieren Sie während des Spiels mit Änderungen im Kamerablickwinkel. | Demo |
| [Codegeneriertes Löwentanzspiel](#case-32) | Spielprototypen | Erstellen Sie ein 3D-Spiel mit Code-generierter Grafik und Sound. | Demo |
| [Trailrunning-Videospiel im Morgengrauen](#case-33) | Spielprototypen | Erstellen Sie einen Prototyp für das Aussehen und die Bewegung eines Trailrunning-Spiels. | Demo |
| [Unvollendeter Voxel-Sandbox-Prototyp](#case-34) | Spielprototypen | Sehen Sie sich Zwischenaufnahmen an, wenn ein Bau vorzeitig beendet wird. | Limit |
| [Zweiminütige Videos zur Erläuterung von Forschungsarbeiten](#case-35) | Arbeit und Forschung | Fassen Sie eine Forschungsarbeit in einem kurzen Erklärvideo zusammen. | Integration |
| [Eisbahn im Weihnachtspark](#case-36) | Modellvergleich | Vergleichen Sie, wie Modelle aus einer einzigen Anfrage belebte isometrische Szenen generieren. | Evaluation |
| [Qualität und Laufzeit der 3D-Modellierung](#case-37) | Modellvergleich | Vergleichen Sie die visuelle Qualität und die verstrichene Zeit miteinander. | Evaluation |
| [Simulation des Kenterns eines Frachtschiffs](#case-38) | Modellvergleich | Bewerten Sie Wellen, in das Schiff eindringendes Wasser und Kollisionen unter verschiedenen zufälligen Startbedingungen. | Benchmark |
| [Bambuswald und Panda-Diorama](#case-39) | Modellvergleich | Verwenden Sie dieselbe Eingabeaufforderung, um Nebel, Geländeneigung und die Sichtbarkeit von Objekten zu vergleichen. | Evaluation |
| [Kirschblüten in einem japanischen Dorf](#case-40) | Modellvergleich | Vergleichen Sie zwei Interpretationen derselben isometrischen Zusammensetzung. | Evaluation |
| [Pelikan auf einem Fahrrad im Vergleich zu Opus 5.5](#case-41) | Modellvergleich | Verfolgen Sie die Erzeugungskosten der beiden Modelle, wenn beide die gleiche Aufforderung erhalten. | Evaluation |
| [Herausforderung beim Modellieren eines Konzeptautos](#case-42) | Modellvergleich | Vergleichen Sie Atmosphäre und Weltaufbau unter demselben Auftrag. | Evaluation |
| [HungerG und GLM an derselben Eingabeaufforderung](#case-43) | Modellvergleich | Vergleichen Sie die verstrichene Zeit und die Anzahl der verbrauchten Token bei der höchsten von jedem Modell angebotenen Argumentationseinstellung. | Evaluation |
| [Winterlicht Weihnachtsdiorama](#case-44) | Modellvergleich | Berücksichtigen Sie beim Vergleich von Bildern Folgekorrekturen und Latenz. | Evaluation |
| [Raketenbetriebener Tesla SVG](#case-45) | Modellvergleich | Vergleichen Sie Schärfentiefe, Raketenabgase und Zusammensetzung. | Evaluation |
| [Vergleich der Wasserwiedergabe mit derselben Eingabeaufforderung](#case-46) | Modellvergleich | Vergleichen Sie Materialien und Reflexionen auf Wasseroberflächen, die aus einer Anfrage generiert wurden. | Evaluation |
| [Pelikan auf einem Fahrrad in vier GLM-Versionen](#case-47) | Modellvergleich | Verwenden Sie dieselbe Zeichenaufgabe, um Änderungen zwischen Versionen zu erkennen. | Evaluation |
| [Eine Sammlung von Zeichnungen, die in ZCode erstellt wurden](#case-48) | Modellvergleich | Vergleichen Sie Zeichnungen verschiedener Objekte und verfolgen Sie dabei die verstrichene Zeit und die Token-Nutzung. | Evaluation |
| [Voxel-Katze wirft ein Glas um](#case-49) | Modellvergleich | Bewerten Sie die Bewegung mithilfe derselben Szene über Modellgenerationen hinweg. | Evaluation |
| [Spielbarkeit auf zwei Modellen](#case-50) | Modellvergleich | Spielen Sie jede Version des Spiels, testen Sie, wie sich Objekte verhalten, und vergleichen Sie, wie lange die Erstellung jedes Builds gedauert hat. | Evaluation |
| [Prototypen von Dungeon-Spielen](#case-51) | Modellvergleich | Vergleichen Sie zwei Modelle mit demselben Dungeon-Konzept. | Evaluation |
| [Eine Biene auf einer Sonnenblume](#case-52) | Modellvergleich | Vergleichen Sie zwei Modellausgaben in einer kleinen Naturszene. | Evaluation |
| [Tiger Reef Voxelszene](#case-53) | Modellvergleich | Voxeldetails gegen geometrische Genauigkeit abwägen. | Evaluation |
| [Simulation eines kaputten Aquariums](#case-54) | Modellvergleich | Stellen Sie sicher, dass jede generierte Simulationsseite geöffnet wird, bevor Sie die simulierten Bewegungen vergleichen. | Limit |
| [Miniatur-Prototypen eines futuristischen Rennspiels](#case-55) | Modellvergleich | Vergleichen Sie, wie zwei Modelle ein kleines Rennspiel inszenieren. | Evaluation |
| [Kirschblüten-Basketballplatz](#case-56) | Modellvergleich | Vergleichen Sie eine illustrierte Nachtszene und notieren Sie deren Erstellungszeit. | Evaluation |
| [Pelikan auf einem Fahrrad, animiert von drei Modellen](#case-57) | Modellvergleich | Vergleichen Sie die animierten Ergebnisse von drei Modellen in einem Briefing. | Evaluation |
| [GLM- und DeepSeek-Frontend-Vergleich](#case-58) | Modellvergleich | Vergleichen Sie ein neues Modell mit einer etablierten Frontend-Basislinie. | Evaluation |
| [Ein Pfau, der Fahrrad fährt, in einer einzigen HTML-Datei](#case-59) | Modellvergleich | Vergleichen Sie Federdetails, Fahrradgeometrie und visuelle Komposition. | Evaluation |
| [Das Spiel Frogger in zwei GLM-Versionen](#case-60) | Modellvergleich | Vergleichen Sie die Charakter-Sprites und Animationen, die mit derselben Gameplay-Eingabeaufforderung erstellt wurden. | Evaluation |
| [Verschneites Dorf, gerendert mit Gaussian Splat](#case-61) | Modellvergleich | Vergleichen Sie die visuelle Behandlung desselben schneebedeckten Dorfes. | Evaluation |
| [Regnerischer Supermarkt in ZCode](#case-62) | Modellvergleich | Vergleichen Sie Reflexionen und Beleuchtung auf nassen Oberflächen unter verschiedenen Einstellungen. | Evaluation |
| [Schwimmende Insel und Wasser aus einer Anfrage generiert](#case-63) | Modellvergleich | Vergleichen Sie auf Anfrage, ob die Modelle die Struktur vervollständigen und das Wasser auf natürliche Weise verbinden. | Evaluation |
| [3D-Szenenqualität über vier Modelle hinweg](#case-64) | Modellvergleich | Bewerten Sie die gerenderten Szenen zusammen mit den von jedem Modell verwendeten Argumentationseinstellungen. | Evaluation |
| [Mechanische Pfauenanimation aus Glas](#case-65) | Modellvergleich | Vergleichen Sie Materialrendering und Laufzeit bei derselben SVG-Aufgabe. | Evaluation |
| [Der Moonwalk-Tanz animiert durch zwei GLM-Versionen](#case-66) | Modellvergleich | Vergleichen Sie die verstrichene Zeit und die Generierungskosten und behalten Sie dabei die gleichen Aufgabeneinstellungen bei. | Evaluation |
| [Pelikan auf einem Fahrrad in ZCode im Vergleich zu Gemini](#case-67) | Modellvergleich | Vergleichen Sie die Umweltzusammensetzung mit den Charakter- und Fahrraddetails. | Evaluation |
| [Ein Pelikan auf einem Fahrrad in GLM-5.3 und 5.4](#case-68) | Modellvergleich | Sehen Sie, wie zwei Veröffentlichungen denselben visuellen Test durchführen. | Evaluation |
| [Kathedrale, Doppelhelix-Bibliothek und Turbine](#case-69) | Modellvergleich | Vergleichen Sie die Geometrie in architektonischen und mechanischen Fächern. | Evaluation |
| [SVG-Klavieranimation unter einem Zitronenbaum](#case-70) | Modellvergleich | Vergleichen Sie flache Illustration und dimensionale Inszenierung in einem Briefing. | Evaluation |
| [Ein SVG eines australischen Kängurus, das Fahrrad fährt](#case-71) | Modellvergleich | Vergleichen Sie zwei GLM-Modellversionen anhand einer Animation einer Figur, die Fahrrad fährt. | Evaluation |
| [Animation einer Mondwindturbine](#case-72) | Modellvergleich | Überprüfen Sie, ob ein generierter Entwurf seinen physischen Voraussetzungen entspricht. | Evaluation |
| [Vergleich der Indoor-Rennstrecken](#case-73) | Modellvergleich | Vergleichen Sie Gleislayout, Umgebungsbeleuchtung und Szenenkomposition. | Evaluation |
| [Leuchtende Pilze in der Nacht](#case-74) | Modellvergleich | Vergleichen Sie zwei Modelle in einer Nachtszene mit derselben Eingabeaufforderung. | Evaluation |
| [Drei-Modell-Szene mit einer fehlgeschlagenen Grundlinie](#case-75) | Modellvergleich | Dokumentieren Sie Modellläufe, die neben den sichtbaren Vergleichen kein brauchbares Ergebnis lieferten. | Evaluation |
| [Vergleich der Wasserflugzeug-Renderings](#case-76) | Modellvergleich | Vergleichen Sie Wasser, Flugzeugform und Bildausschnitt in generierten Szenen. | Evaluation |
| [Terminal-Bench 4.0-Modellvergleich](#case-78) | Modellvergleich | Vergleichen Sie, wie verschiedene Modellgenerationen bei Aufgaben im Terminal abschneiden. | Benchmark |
| [KernelBench-CUDA-Optimierung über drei Aufgaben hinweg](#case-79) | Modellvergleich | Vergleichen Sie die Korrektheit und den Fortschritt der Optimierung im Laufe der Zeit. | Benchmark |
| [KernelBench-Mega-Optimierungstrajektorie](#case-80) | Modellvergleich | Vergleichen Sie die Zeit bis zum ersten gewerteten Lauf und die schließlich erreichte Beschleunigung. | Benchmark |
| [Vergleich zweier Dioramen mit verschneitem Gewächshaus](#case-81) | Modellvergleich | Vergleiche Szenendetails und Ausgabetokens bei derselben 3D-Aufgabe. | Evaluation |
| [Pixelart-Diorama im Vergleich zweier Modelle](#case-83) | Modellvergleich | Vergleiche Szenenanordnung und Steuerung bei derselben 3D-Aufgabe. | Evaluation |
| [Benchmark zur Fabriksimulation mit vier Modellen](#case-84) | Modellvergleich | Bewerte Ablaufplanung und Roboterkoordination in einer offline laufenden HTML-Simulation. | Benchmark |
| [Vergleich eines Schreins am Hang im Pixelart-Stil](#case-85) | Modellvergleich | Vergleiche Pixelart-Details und Nachtbeleuchtung bei derselben 3D-Aufgabe. | Evaluation |
| [Benchmark zur Trainingsoptimierung auf Ascend 910C](#case-86) | Modellvergleich | Miss die Beschleunigung und die FLOPs-Auslastung des Modells, wenn ein Agent das Training optimiert. | Benchmark |
| [Bergstraßen-Drift in Qoder](#case-88) | Modellvergleich | Miss die Laufzeit und prüfe Details von Auto und Gelände. | Evaluation |
| [Kettenreaktion mit Murmel und Dominosteinen](#case-89) | Modellvergleich | Prüfe Schwerkraft und Kollisionen in der Bewegungssimulation. | Evaluation |
| [Drachenflugspiel in einer offenen Welt](#case-90) | Modellvergleich | Teste Flugsteuerung und das Entdecken von Orten in beiden Fassungen. | Evaluation |
| [Dioramen einer Insel mit Lagune](#case-91) | Modellvergleich | Prüfe die Geländeform und erfasse die Ausgabetokens. | Evaluation |
| [Skispiel mit zwei GLM-Versionen](#case-92) | Modellvergleich | Prüfe Spielfigur und Ausrichtung der Schilder. | Evaluation |
| [3D-Geparden aus jeweils einem Versuch](#case-93) | Modellvergleich | Prüfe, ob die animierten Körperteile verbunden bleiben. | Evaluation |
| [Krokodil im Fluss in Three.js](#case-95) | Modellvergleich | Halte bei Versionsvergleichen die Agentenumgebung fest. | Evaluation |
| [Punktzahlen in Code Arena WebDev](#case-96) | Modellvergleich | Vergleiche die Versionen im selben Stand der Rangliste. | Benchmark |

| Abschnitt | Zweck |
| --- | --- |
| [Verwandte Repositories](#related-repositories) | Finden Sie das offizielle ZCode-Quell-Repository |
| [Schnellstart](#quick-start) | Öffnen Sie das offizielle Tool zum Arbeiten mit GLM-5.4 |
| [Danksagung](#acknowledge) | Finden Sie Credits und fordern Sie Korrekturen an |

## 🎨 3D, Animation und Video

<a id="case-1"></a>
### Fall 1: [Kiefernholzhütte mit Tag-Nacht-Steuerung](https://x.com/ItsmeAjayKV/status/2125615300825796878) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Erstellen Sie eine kleine Szene mit interaktiver Beleuchtung und Wetter.**

Der Autor zeigt einen einmaligen isometrischen Kiefernwald mit einer Hütte und stellt fest, dass die Hütte zu klein wirkt.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.webp" width="520" alt="Video 1 · Kiefernholzhütte mit Tag-Nacht-Steuerung"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-2"></a>
### Fall 2: [Australisches Outback-Diorama](https://x.com/ItsmeAjayKV/status/2125488015292383643) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Erstellen Sie das Grundlayout einer Landschaft mit animierten Tieren und Sonnenuntergangsbeleuchtung.**

Die Szene zeigt springende Kängurus, Emus und ein ausgetrocknetes Bachbett. Der Ersteller meldet die Anzahl der vom Modell verbrauchten Token.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.webp" width="520" alt="Video 1 · Australisches Outback-Diorama"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-3"></a>
### Fall 3: [Blender-Mondmissionsanimation](https://x.com/NFT_Chen/status/2125277324954505223) (von [@NFT_Chen](https://x.com/NFT_Chen))

**Sehen Sie, wie eine codegesteuerte Animation eine Mondmission inszeniert.**

Ein Repost schreibt die Start-, Andock-, Mondspaziergang- und Rover-Szenen GLM-5.4 mit Blender zu. Das Posting-Konto ist die Quelle des geteilten Filmmaterials.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.webp" width="520" alt="Video 1 · Blender-Mondmissionsanimation"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-4"></a>
### Fall 4: [Fliegende Pagode aus der Drachenperspektive](https://x.com/ItsmeAjayKV/status/2125185061159137375) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Erstellen Sie eine Szene um einen gerichteten Kamerablickpunkt.**

Der Autor teilt seine ZCode-Szene und sagt, dass keine externen Tools verwendet wurden, um sie zu generieren.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.webp" width="520" alt="Video 1 · Fliegende Pagode aus der Drachenperspektive"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-5"></a>
### Fall 5: [3D-Modell einer mechanischen Uhr](https://x.com/ivanfioravanti/status/2125159992542335190) (von [@ivanfioravanti](https://x.com/ivanfioravanti))

**Untersuchen Sie ein erzeugtes mechanisches Objekt, bevor Sie ein zweites Modell testen.**

Der Ersteller zeigt die GLM-5.4-Uhr aus zwei Medienanhängen und sagt, dass zu diesem Zeitpunkt ein Vergleichslauf im Gange sei.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.webp" width="520" alt="Video 1 · 3D-Modell einer mechanischen Uhr"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4">Video abspielen</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-02-fcfdadcbcfd3.webp" width="520" alt="Quellbild 2 · 3D-Modell einer mechanischen Uhr"></td></tr>
</table>

Type: Demo | Date: 2026-11-24

---

<a id="case-6"></a>
### Fall 6: [Tag und Nacht um ein Haus mit einem Jacarandabaum](https://x.com/NFT_Chen/status/2125138973614088267) (von [@NFT_Chen](https://x.com/NFT_Chen))

**Überprüfen Sie, ob eine Szene bei wechselndem Licht kohärent bleibt.**

Das Filmmaterial zeigt eine weiße Fassade und einen Jacarandabaum, während die Beleuchtung vom Tageslicht über den Abend bis zur Nacht wechselt.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.webp" width="520" alt="Video 1 · Tag und Nacht um ein Haus mit einem Jacarandabaum"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-7"></a>
### Fall 7: [Unvollendeter 3D-Raketenstart](https://x.com/heRiverYY/status/2125114693505400843) (von [@heRiverYY](https://x.com/heRiverYY))

**Legen Sie ein Zeitlimit für eine komplexe 3D-Generierungsaufgabe fest.**

Der Autor hörte nach etwa 3 Stunden und 12 Minuten auf und veröffentlichte Screenshots und Filmmaterial der unvollendeten Startszene.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.webp" width="520" alt="Video 1 · Unvollendeter 3D-Raketenstart"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4">Video abspielen</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-02-ae4f04a44a46.webp" width="520" alt="Quellbild 2 · Unvollendeter 3D-Raketenstart"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-03-bd132f696e2b.webp" width="520" alt="Quellbild 3 · Unvollendeter 3D-Raketenstart"></td></tr>
</table>

Type: Limit | Date: 2026-11-24

---

<a id="case-8"></a>
### Fall 8: [Schwebende Voxeltürme](https://x.com/leo114119/status/2125016798190027262) (von [@leo114119](https://x.com/leo114119))

**Untersuchen Sie die Vielfalt in einer Voxelszene mit mehreren Objekten.**

Die resultierende Szene enthält sieben schwimmende Gebäude und Vögel. Der Schöpfer ruft die lange Generationszeit hervor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.webp" width="520" alt="Video 1 · Schwebende Voxeltürme"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-9"></a>
### Fall 9: [Beat-synchronisierte Partikelanimation](https://x.com/cfenghub/status/2125011513195082204) (von [@cfenghub](https://x.com/cfenghub))

**Überprüfen Sie, ob eine generierte Animation ihr Leistungsziel erfüllt.**

Der Autor strebte mit Three.js und GLSL drei Millionen synchronisierte Teilchen an und berichtet, dass die aufgezeichnete Demo mit einer Million lief.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.webp" width="520" alt="Video 1 · Beat-synchronisierte Partikelanimation"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4">Video abspielen</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-10"></a>
### Fall 10: [Leuchtturm mit Drahtgitter-Schalter](https://x.com/ItsmeAjayKV/status/2124978706586477050) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Geben Sie den Zuschauern Beleuchtungssteuerung und einen Schalter für das Drahtmodell in einer generierten Three.js-Szene.**

Der Ersteller teilt eine One-Shot-Szene mit einem Leuchtturm und einem kleinen Haus mit mehreren Beleuchtungseinstellungen.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.webp" width="520" alt="Video 1 · Leuchtturm mit Drahtgitter-Schalter"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-11"></a>
### Fall 11: [Photonenverfolgungs-Renderer im Rohformat WebGL2](https://x.com/superalesha/status/2124930242972156027) (von [@superalesha](https://x.com/superalesha))

**Fragen Sie nach einer Grafikimplementierung ohne externe Bibliotheken.**

Der Autor berichtet, dass GLM-5.4 zwei rohe WebGL2-Szenen in OpenCode von Grund auf erstellt hat und ihre visuelle Ausgabe teilt.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.webp" width="520" alt="Video 1 · Photonenverfolgungs-Renderer im Rohformat WebGL2"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-12"></a>
### Fall 12: [Ein Flug vom Weltraum zur Erde](https://x.com/kepochnik/status/2124911437772669313) (von [@kepochnik](https://x.com/kepochnik))

**Erstellen Sie einen Prototyp mit einer Kamera, die sich kontinuierlich auf einen Planeten zubewegt.**

Der Ersteller veröffentlicht das resultierende Fly-In und meldet einen 44-minütigen Lauf.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.webp" width="520" alt="Video 1 · Ein Flug vom Weltraum zur Erde"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-13"></a>
### Fall 13: [Rainy-Convenience-Store-Demo](https://x.com/dragono64v/status/2124819635828887944) (von [@dragono64v](https://x.com/dragono64v))

**Untersuchen Sie Regen, Licht und Farbe in einer kurzen Stadtszene.**

Mehrere Beiträge teilen dieselbe Demo und ordnen sie GLM-5.4 zu. Ein Konto meldet eine lange Generierungszeit mit der höchsten Argumentationseinstellung.

Verwandte Quellbeiträge · [@BilalGreyrat](https://x.com/BilalGreyrat/status/2124884777501172045), [@itsfazley](https://x.com/itsfazley/status/2124885765528453299)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.webp" width="520" alt="Video 1 · Rainy-Convenience-Store-Demo"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-14"></a>
### Fall 14: [Japanisches Reise-Popup-Buch](https://x.com/ivanfioravanti/status/2124884426072916153) (von [@ivanfioravanti](https://x.com/ivanfioravanti))

**Bauen Sie eine Umblätterbewegung in ein Papierdiorama ein.**

Der Ersteller nutzte die höchste verfügbare Argumentationseinstellung, um ein animiertes Pop-up-Buch über Reisen in Japan zu erstellen.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.webp" width="520" alt="Video 1 · Japanisches Reise-Popup-Buch"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-15"></a>
### Fall 15: [Interaktive 3D-Vogelbeobachtung](https://x.com/Mr_Salio/status/2124838731345453467) (von [@Mr_Salio](https://x.com/Mr_Salio))

**Erstellen Sie mithilfe mathematischer Geometrie und Shader eine Nahaufnahme einer 3D-Wildtierszene.**

Z.ai schreibt die Arbeit 夜神不说话 gut. Die Startdemo verwendet mathematische Geometrie und benutzerdefinierte GLSL-Shader, und die verlinkten X-Beiträge teilen die Demonstration.

Verwandte Quellbeiträge · [@chetaslua](https://x.com/chetaslua/status/2124830505413829082), [@ai_for_success](https://x.com/ai_for_success/status/2124820522873786512)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.webp" width="520" alt="Video 1 · Interaktive 3D-Vogelbeobachtung"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4">Video abspielen</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.webp" width="520" alt="Video 2 · Interaktive 3D-Vogelbeobachtung"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4">Video abspielen</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.webp" width="520" alt="Video 3 · Interaktive 3D-Vogelbeobachtung"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4">Video abspielen</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-16"></a>
### Fall 16: [ASCII-Animation auf einer Küstenstraße](https://x.com/qwjcool/status/2124823187016020441) (von [@qwjcool](https://x.com/qwjcool))

**Überprüfen Sie, wie das Modell einen Tippfehler interpretiert, bevor Sie eine lange Generierung starten.**

Der Ersteller berichtet, dass GLM-5.4 nach mehr als sechs Stunden eine Szene generierte, die nur ein Auto enthielt, und vergleicht die verstrichene Zeit mit einem vorherigen Gemini-Lauf.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.webp" width="520" alt="Video 1 · ASCII-Animation auf einer Küstenstraße"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4">Video abspielen</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-17"></a>
### Fall 17: [Terra Cubus Voxelplanet](https://x.com/niklaslenz_ai/status/2124813394129633627) (von [@niklaslenz_ai](https://x.com/niklaslenz_ai))

**Fügen Sie sechs verschiedene Umgebungen in eine interaktive Szene ein.**

Der Ersteller berichtet, dass er aus einer Eingabeaufforderung heraus einen sechsseitigen Planeten erstellt und die Kamerasteuerung separat angepasst hat.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.webp" width="520" alt="Video 1 · Terra Cubus Voxelplanet"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-18"></a>
### Fall 18: [Wiederholung des Castle-Referenzbilds](https://x.com/nemumusitocha/status/2124803805342826658) (von [@nemumusitocha](https://x.com/nemumusitocha))

**Stellen Sie sicher, dass das Referenzbild gelesen wurde, bevor Sie das Ergebnis beurteilen.**

Der Autor führte die Aufgabe erneut aus, nachdem er festgestellt hatte, dass das Bild nicht gelesen wurde. Sie zeigen beide Versuche und weisen auf ein verbleibendes Problem über dem Tor hin.

Verwandte Quellbeiträge · [@nemumusitocha](https://x.com/nemumusitocha/status/2124752890611040543)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.webp" width="520" alt="Video 1 · Wiederholung des Castle-Referenzbilds"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4">Video abspielen</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-02-7e290f4805a6.webp" width="520" alt="Quellbild 2 · Wiederholung des Castle-Referenzbilds"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-03-e8db5a779bda.webp" width="520" alt="Quellbild 3 · Wiederholung des Castle-Referenzbilds"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-04-6b1f1c365372.webp" width="520" alt="Quellbild 4 · Wiederholung des Castle-Referenzbilds"></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.webp" width="520" alt="Video 5 · Wiederholung des Castle-Referenzbilds"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4">Video abspielen</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-06-b6c89ea90bf4.webp" width="520" alt="Quellbild 6 · Wiederholung des Castle-Referenzbilds"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-07-c3a371cdc197.webp" width="520" alt="Quellbild 7 · Wiederholung des Castle-Referenzbilds"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-08-4ba7d5625ac5.webp" width="520" alt="Quellbild 8 · Wiederholung des Castle-Referenzbilds"></td></tr>
</table>

Type: Limit | Date: 2026-11-23

---

<a id="case-19"></a>
### Fall 19: [Sensenmann reitet nachts in einer Voxelszene](https://x.com/ivanfioravanti/status/2124793951546691814) (von [@ivanfioravanti](https://x.com/ivanfioravanti))

**Erzeugen Sie eine stilisierte Voxelszene mit Ton und Bewegung.**

Der Schöpfer sagt, dass die Szene Mondlicht, lange Schatten, ein komplettes Setup zur Animation der Figur und einen Soundtrack beinhaltete.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.webp" width="520" alt="Video 1 · Sensenmann reitet nachts in einer Voxelszene"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-20"></a>
### Fall 20: [Einzelne Li River- und FPS-Prototypen](https://x.com/Kmno4Z62942/status/2124760751843991771) (von [@Kmno4Z62942](https://x.com/Kmno4Z62942))

**Verpacken Sie interaktive Prototypen als gemeinsam nutzbare HTML-Dateien.**

Der Ersteller berichtet, dass er eine Li-Fluss-Szene und ein Ego-Spiel in einem Vorschau-Build getestet hat, mit Einzeldatei-HTML als Formatbeschränkung.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-01-404783abaef7.webp" width="520" alt="Quellbild 1 · Einzelne Li River- und FPS-Prototypen"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-02-bc2f2feee4b3.webp" width="520" alt="Quellbild 2 · Einzelne Li River- und FPS-Prototypen"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-03-af66ca84178a.webp" width="520" alt="Quellbild 3 · Einzelne Li River- und FPS-Prototypen"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-04-54aa8e842fd4.webp" width="520" alt="Quellbild 4 · Einzelne Li River- und FPS-Prototypen"></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-21"></a>
### Fall 21: [Digitale Nachbildung einer Straße in Tokio](https://x.com/RezAIT00/status/2124755397034578258) (von [@RezAIT00](https://x.com/RezAIT00))

**Überprüfen Sie eine Stadtszene auf Layout, Beleuchtung und Tiefe.**

Der Ersteller teilt GLM-5.4-Aufnahmen einer Straße in Tokio und bespricht den Bau im Quellbeitrag.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.webp" width="520" alt="Video 1 · Digitale Nachbildung einer Straße in Tokio"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-22"></a>
### Fall 22: [Wiederaufbau der Pariser Straßen](https://x.com/RezAIT00/status/2124754993353719994) (von [@RezAIT00](https://x.com/RezAIT00))

**Prüfen Sie, ob die generierte Stadtszene als die beabsichtigte Stadt erkennbar ist.**

Der Ersteller veröffentlicht mit GLM-5.4 erstelltes Filmmaterial der Pariser Szene.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.webp" width="520" alt="Video 1 · Wiederaufbau der Pariser Straßen"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-23"></a>
### Fall 23: [Musikvideoanimation für Hello! Hello!](https://x.com/mikeluan123/status/2124727805409980521) (von [@mikeluan123](https://x.com/mikeluan123))

**Orchestrieren Sie Bildmaterial und Musik als separate Teile eines Video-Workflows.**

Mike Luan verwendete GLM-5.4 in der Produktion, renderte die Visuals mit HTML und Canvas und nutzte ein separates Musikgenerierungsmodell für den Soundtrack.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.webp" width="520" alt="Video 1 · Musikvideoanimation für Hello! Hello!"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-24"></a>
### Fall 24: [Fehler bei der Generierung der Schneeszene](https://x.com/loktar00/status/2124765267066491329) (von [@loktar00](https://x.com/loktar00))

**Überprüfen Sie, ob das Senden von Folgenachrichten einen Fehler im ersten Versuch des Modells behebt.**

Der Autor berichtet von einem Fehler beim ersten Versuch und beschreibt die weiteren Versuche.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.webp" width="520" alt="Video 1 · Fehler bei der Generierung der Schneeszene"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4">Video abspielen</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-77"></a>
### Fall 77: [Bergschrein mit roten Torii](https://x.com/ItsmeAjayKV/status/2125926039800943087) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Erstellen Sie einen Prototyp eines interaktiven Aufstiegs mit einer einzigen Eingabeaufforderung.**

Der Autor berichtet, dass GLM-5.4 die Szene aus einer einzigen Eingabe erzeugte, ohne visuelle Eingabe, Agenten-Framework oder Werkzeugaufrufe. Im Video führen rote Torii den Berg hinauf zu einem Schrein. Der Autor nennt außerdem eine Animation des Aufstiegs und Soundeffekte.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.jpg" width="520" alt="Video 1 · Bergschrein mit roten Torii"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-26

---

<a id="case-82"></a>
### Fall 82: [Glastastatur-Projekt mit Blender](https://x.com/dragono64v/status/2126722064455451050) (von [@dragono64v](https://x.com/dragono64v))

**Plane ein komplexes 3D-Projekt mit mehreren Modellagenten.**

Laut dem Ersteller plante GLM-5.4 das Projekt, delegierte Aufgaben an weitere GLM-5.4-Agenten und modellierte einen Teil der Tastatur in Blender. Der Ersteller gibt an, dass der Durchlauf inklusive Rendering 18 Stunden und 31 Minuten dauerte und 530 Millionen Tokens verbrauchte.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.jpg" width="520" alt="Video 1 · Glastastatur-Projekt mit Blender"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-28

---

<a id="case-87"></a>
### Fall 87: [Küstendiorama in Knetoptik](https://x.com/ItsmeAjayKV/status/2127603348488822803) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Erprobe Stop-Motion-Optik in einer einzigen 3D-Generierung.**

Der Autor meldete 87.861 Tokens für seinen Versuch mit GLM-5.4 ohne Bildeingabe, Werkzeugaufrufe oder Agentenumgebung.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.jpg" width="520" alt="Video 1 · Küstendiorama in Knetoptik"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.mp4">Video abspielen</a>

Type: Demo | Date: 2026-12-01

---

<a id="case-94"></a>
### Fall 94: [Voxelgarten mit Pagode](https://x.com/notjazii/status/2128071462351479277) (von [@notjazii](https://x.com/notjazii))

**Prüfe nach einer langen Generierung die Details der Szene.**

Laut Autor dauerte die Generierung des GLM-5.4-Gartens rund 90 Minuten und blieb hinter dem gewünschten Entwurf zurück.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.jpg" width="520" alt="Video 1 · Voxelgarten mit Pagode"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.mp4">Video abspielen</a>

Type: Demo | Date: 2026-12-02

---

## 🚲 Fahrradtests

<a id="case-25"></a>
### Fall 25: [Ein kurzer Pelikan-Fahrradtest](https://x.com/kiteciyuan48037/status/2125475044331839732) (von [@kiteciyuan48037](https://x.com/kiteciyuan48037))

**Verwenden Sie eine kleine visuelle Aufgabe, um das erste Ergebnis zu überprüfen.**

Der Autor identifiziert den Screenshot als seinen GLM-5.4-Pelikantest.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-25-01-e41f81c4dac1.webp" width="520" alt="Quellbild 1 · Ein kurzer Pelikan-Fahrradtest">

Type: Demo | Date: 2026-11-25

---

<a id="case-26"></a>
### Fall 26: [Rückwärtstreten in einer Pelikan-Animation](https://x.com/j4kcdq/status/2124777153984381252) (von [@j4kcdq](https://x.com/j4kcdq))

**Überprüfen Sie die Richtung der zyklischen Bewegung in einer Animation.**

Der Autor weist darauf hin, dass in einer ansonsten erkennbaren Fahrradszene die Beine rückwärts treten.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.webp" width="520" alt="Video 1 · Rückwärtstreten in einer Pelikan-Animation"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4">Video abspielen</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-27"></a>
### Fall 27: [Pelikan beim Fahrradfahren nach vier Iterationen](https://x.com/xiangning0/status/2124763740713435563) (von [@xiangning0](https://x.com/xiangning0))

**Verfolgen Sie, wie sich die wiederholte Generierung auf die Zeit bis zur Lieferung auswirkt.**

Der Autor berichtet, dass das Modell vier Versionen durchlief und mehr als eine Stunde brauchte, um die endgültige Animation zurückzugeben.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.webp" width="520" alt="Video 1 · Pelikan beim Fahrradfahren nach vier Iterationen"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-28"></a>
### Fall 28: [Pelikan radelt von Nordostchina in die Antarktis](https://x.com/NFT_Chen/status/2124740212744192088) (von [@NFT_Chen](https://x.com/NFT_Chen))

**Aktualisieren Sie mehrere Benutzeroberflächenindikatoren gleichzeitig, während der Charakter eine Route entlangschreitet.**

Der Ersteller zeigt eine interaktive Seite an, die Entfernung, Temperatur, die Routenkarte und den Fortschrittsbalken aktualisiert, wenn sich die Szenen ändern.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.webp" width="520" alt="Video 1 · Pelikan radelt von Nordostchina in die Antarktis"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-23

---

## 🎮 Spielprototypen

<a id="case-29"></a>
### Fall 29: [Brickworld-Spielprototyp](https://x.com/louszbd/status/2124763783805694457) (von [@louszbd](https://x.com/louszbd))

**Erstellen Sie ein kurzes Spiel mit einer klaren Ziellinie.**

Der Ersteller beschreibt ein Spiel, das endet, wenn der Spieler eine Raketenabschussrampe erreicht. Das Video zeigt die Karte, Punkte und Ziele.

Verwandte Quellbeiträge · [@testingcatalog](https://x.com/testingcatalog/status/2124825630852194638), [@karanC_12](https://x.com/karanC_12/status/2124772516401168823)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.webp" width="520" alt="Video 1 · Brickworld-Spielprototyp"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4">Video abspielen</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.webp" width="520" alt="Video 2 · Brickworld-Spielprototyp"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4">Video abspielen</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-30"></a>
### Fall 30: [Bowling-Horrorspiel](https://x.com/bijanbowen/status/2125460689015980038) (von [@bijanbowen](https://x.com/bijanbowen))

**Erstellen Sie einen Prototyp eines Spiels mit Blender und Godot.**

Der Ersteller benennt beide Tools und teilt Gameplay-Aufnahmen aus dem von GLM-5.4 unterstützten Build.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.webp" width="520" alt="Video 1 · Bowling-Horrorspiel"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-31"></a>
### Fall 31: [Prototyp des Courier Rider-Spiels](https://x.com/loktar00/status/2125102425824710670) (von [@loktar00](https://x.com/loktar00))

**Experimentieren Sie während des Spiels mit Änderungen im Kamerablickwinkel.**

Der Schöpfer des Spiels weist auf einen unerwarteten Perspektivwechsel hin und zeigt ihn im laufenden Prototyp.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.webp" width="520" alt="Video 1 · Prototyp des Courier Rider-Spiels"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-32"></a>
### Fall 32: [Codegeneriertes Löwentanzspiel](https://x.com/leo114119/status/2125022416787415452) (von [@leo114119](https://x.com/leo114119))

**Erstellen Sie ein 3D-Spiel mit Code-generierter Grafik und Sound.**

Der Autor berichtet, dass er die Szene, die Charakterbewegung und die Percussion ohne bereits vorhandene Bild- oder Audiodateien erstellt und das Spiel unter 1 MB gehalten hat.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.webp" width="520" alt="Video 1 · Codegeneriertes Löwentanzspiel"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-33"></a>
### Fall 33: [Trailrunning-Videospiel im Morgengrauen](https://x.com/izag82161/status/2124926484565647535) (von [@izag82161](https://x.com/izag82161))

**Erstellen Sie einen Prototyp für das Aussehen und die Bewegung eines Trailrunning-Spiels.**

Der Ersteller veröffentlicht Videoaufnahmen eines Trailrunning-Prototyps auf einem Bergrücken bei Sonnenaufgang.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.webp" width="520" alt="Video 1 · Trailrunning-Videospiel im Morgengrauen"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4">Video abspielen</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-34"></a>
### Fall 34: [Unvollendeter Voxel-Sandbox-Prototyp](https://x.com/RezAIT00/status/2124891677362200902) (von [@RezAIT00](https://x.com/RezAIT00))

**Sehen Sie sich Zwischenaufnahmen an, wenn ein Bau vorzeitig beendet wird.**

Der Ersteller sagt, dass er das Sandbox-Projekt gestoppt hat, bevor es abgeschlossen war, und teilt mit, was der Build bereits anzeigen konnte.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.webp" width="520" alt="Video 1 · Unvollendeter Voxel-Sandbox-Prototyp"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4">Video abspielen</a>

Type: Limit | Date: 2026-11-23

---

## 📚 Arbeit und Forschung

<a id="case-35"></a>
### Fall 35: [Zweiminütige Videos zur Erläuterung von Forschungsarbeiten](https://x.com/askalphaxiv/status/2124901790193967187) (von [@askalphaxiv](https://x.com/askalphaxiv))

**Fassen Sie eine Forschungsarbeit in einem kurzen Erklärvideo zusammen.**

alphaXiv zeigt einen Paper-to-Video-Workflow und gibt an, dass Videos zu Trendpapieren auf seiner Homepage angesehen werden können.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.webp" width="520" alt="Video 1 · Zweiminütige Videos zur Erläuterung von Forschungsarbeiten"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4">Video abspielen</a>

Type: Integration | Date: 2026-11-23

---

## ⚖️ Modellvergleich

<a id="case-36"></a>
### Fall 36: [Eisbahn im Weihnachtspark](https://x.com/ItsmeAjayKV/status/2125745097430216940) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Vergleichen Sie, wie Modelle aus einer einzigen Anfrage belebte isometrische Szenen generieren.**

Der Autor führte die gleiche Eingabeaufforderung auf GLM-5.4 und DeepSeek aus und verglich die Bewegung des Skaters, den Szenenumfang und die Token-Nutzung.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.webp" width="520" alt="Video 1 · Eisbahn im Weihnachtspark"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-37"></a>
### Fall 37: [Qualität und Laufzeit der 3D-Modellierung](https://x.com/gmi_cloud/status/2125744736598409255) (von [@gmi_cloud](https://x.com/gmi_cloud))

**Vergleichen Sie die visuelle Qualität und die verstrichene Zeit miteinander.**

GMI Cloud präsentiert GLM-5.4 neben Kimi K3.1 und berichtet, dass der GLM-Lauf in diesem Test etwa zehnmal so lange gedauert hat.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.webp" width="520" alt="Video 1 · Qualität und Laufzeit der 3D-Modellierung"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-38"></a>
### Fall 38: [Simulation des Kenterns eines Frachtschiffs](https://x.com/AlicanKiraz0/status/2125643741616861346) (von [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**Bewerten Sie Wellen, in das Schiff eindringendes Wasser und Kollisionen unter verschiedenen zufälligen Startbedingungen.**

Der Autor verglich GLM-5.4- und DeepSeek-Implementierungen der Schiffsphysik-Aufgabe unter Verwendung von vier Zufallsstartwerten in statischen und dynamischen Versuchen.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.webp" width="520" alt="Video 1 · Simulation des Kenterns eines Frachtschiffs"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4">Video abspielen</a>

Type: Benchmark | Date: 2026-11-25

---

<a id="case-39"></a>
### Fall 39: [Bambuswald und Panda-Diorama](https://x.com/ItsmeAjayKV/status/2125544058680651964) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Verwenden Sie dieselbe Eingabeaufforderung, um Nebel, Geländeneigung und die Sichtbarkeit von Objekten zu vergleichen.**

Die gleiche Aufgabe wurde auf GLM-5.4 und DeepSeek ausgeführt. Der Ersteller spricht über Gelände, Nebel, Panda-Sichtbarkeit und Szenendichte.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.webp" width="520" alt="Video 1 · Bambuswald und Panda-Diorama"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-40"></a>
### Fall 40: [Kirschblüten in einem japanischen Dorf](https://x.com/ItsmeAjayKV/status/2125433632076837024) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Vergleichen Sie zwei Interpretationen derselben isometrischen Zusammensetzung.**

Der Autor hat GLM-5.4 und DeepSeek gebeten, ein Bergdorf zu bauen, und hebt Unterschiede in der Zusammensetzung und Modellierung hervor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.webp" width="520" alt="Video 1 · Kirschblüten in einem japanischen Dorf"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-41"></a>
### Fall 41: [Pelikan auf einem Fahrrad im Vergleich zu Opus 5.5](https://x.com/filicroval/status/2125300216257749281) (von [@filicroval](https://x.com/filicroval))

**Verfolgen Sie die Erzeugungskosten der beiden Modelle, wenn beide die gleiche Aufforderung erhalten.**

Der Autor sagt, dass für beide Modelle die gleiche Eingabeaufforderung verwendet wurde und berichtet von geringeren Kosten für ihren GLM-Lauf.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.webp" width="520" alt="Video 1 · Pelikan auf einem Fahrrad im Vergleich zu Opus 5.5"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-42"></a>
### Fall 42: [Herausforderung beim Modellieren eines Konzeptautos](https://x.com/sfxnz/status/2125239988623200754) (von [@sfxnz](https://x.com/sfxnz))

**Vergleichen Sie Atmosphäre und Weltaufbau unter demselben Auftrag.**

Der Autor verwendete die gleiche Eingabeaufforderung für GLM-5.4 und DeepSeek in ihren jeweiligen Kabelbäumen und Kommentaren zu den resultierenden Szenen.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.webp" width="520" alt="Video 1 · Herausforderung beim Modellieren eines Konzeptautos"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-43"></a>
### Fall 43: [HungerG und GLM an derselben Eingabeaufforderung](https://x.com/notjazii/status/2125209375782601108) (von [@notjazii](https://x.com/notjazii))

**Vergleichen Sie die verstrichene Zeit und die Anzahl der verbrauchten Token bei der höchsten von jedem Modell angebotenen Argumentationseinstellung.**

Der Autor berichtet über eine gemeinsame Eingabeaufforderung und zeichnet unterschiedliche Laufzeiten und Token-Verbrauch unter seinem eigenen Setup auf.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.webp" width="520" alt="Video 1 · HungerG und GLM an derselben Eingabeaufforderung"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-44"></a>
### Fall 44: [Winterlicht Weihnachtsdiorama](https://x.com/ivanfioravanti/status/2124937274148499896) (von [@ivanfioravanti](https://x.com/ivanfioravanti))

**Berücksichtigen Sie beim Vergleich von Bildern Folgekorrekturen und Latenz.**

Der Ersteller hat sowohl die Versionen GLM-5.4 als auch Gemini 4 Neon veröffentlicht und berichtet von unterschiedlichen Laufzeiten und einem Bedarf an Folgekorrekturen im GLM-Workflow.

Verwandte Quellbeiträge · [@ivanfioravanti](https://x.com/ivanfioravanti/status/2125171316151951692)

<table>
<tr><td valign="top"><strong>GLM-5.4</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.webp" width="520" alt="Video 1 · Winterlicht Weihnachtsdiorama"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4">Video abspielen</a></td><td valign="top"><strong>Gemini 4 Neon</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.webp" width="520" alt="Video 2 · Winterlicht Weihnachtsdiorama"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4">Video abspielen</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-45"></a>
### Fall 45: [Raketenbetriebener Tesla SVG](https://x.com/leo114119/status/2125039198117749127) (von [@leo114119](https://x.com/leo114119))

**Vergleichen Sie Schärfentiefe, Raketenabgase und Zusammensetzung.**

Ein nebeneinander liegender SVG-Test vergleicht die Tiefenbehandlung und Beleuchtung in GLM-5.4 und Gemini 4 Neon.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.webp" width="520" alt="Video 1 · Raketenbetriebener Tesla SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-46"></a>
### Fall 46: [Vergleich der Wasserwiedergabe mit derselben Eingabeaufforderung](https://x.com/ItsmeAjayKV/status/2125019064225468475) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Vergleichen Sie Materialien und Reflexionen auf Wasseroberflächen, die aus einer Anfrage generiert wurden.**

Der Ersteller sagt, dass GLM-5.4 und DeepSeek dieselbe Eingabeaufforderung ohne Tool-Aufrufe verwendet haben, und vergleicht ihren Umgang mit dem Wasser.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.webp" width="520" alt="Video 1 · Vergleich der Wasserwiedergabe mit derselben Eingabeaufforderung"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-47"></a>
### Fall 47: [Pelikan auf einem Fahrrad in vier GLM-Versionen](https://x.com/simonw/status/2125017693917155424) (von [@simonw](https://x.com/simonw))

**Verwenden Sie dieselbe Zeichenaufgabe, um Änderungen zwischen Versionen zu erkennen.**

Simon Willison vergleicht die Versionen 5.1 bis 5.4 und hebt einen visuellen Stilwechsel zwischen 5.2 und 5.3 hervor.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-47-01-96266cfde9b0.webp" width="520" alt="Quellbild 1 · Pelikan auf einem Fahrrad in vier GLM-Versionen">

Type: Evaluation | Date: 2026-11-24

---

<a id="case-48"></a>
### Fall 48: [Eine Sammlung von Zeichnungen, die in ZCode erstellt wurden](https://x.com/leo114119/status/2125007234971164783) (von [@leo114119](https://x.com/leo114119))

**Vergleichen Sie Zeichnungen verschiedener Objekte und verfolgen Sie dabei die verstrichene Zeit und die Token-Nutzung.**

Der Beitrag enthält Screenshots für GLM-5.4 und Gemini 4 Neon und zeichnet die Zeit und Token-Nutzung des ZCode-Laufs auf.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-01-8714a6340e24.webp" width="520" alt="Quellbild 1 · Eine Sammlung von Zeichnungen, die in ZCode erstellt wurden"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-02-31db5ae02082.webp" width="520" alt="Quellbild 2 · Eine Sammlung von Zeichnungen, die in ZCode erstellt wurden"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-49"></a>
### Fall 49: [Voxel-Katze wirft ein Glas um](https://x.com/filicroval/status/2124968635122721202) (von [@filicroval](https://x.com/filicroval))

**Bewerten Sie die Bewegung mithilfe derselben Szene über Modellgenerationen hinweg.**

Der Autor hat die Katzenanimation mit GLM-5.4 generiert und die gleiche Eingabeaufforderung auf GLM-5.3 ausgeführt.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.webp" width="520" alt="Video 1 · Voxel-Katze wirft ein Glas um"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-50"></a>
### Fall 50: [Spielbarkeit auf zwei Modellen](https://x.com/JustinGorya/status/2124968064529662244) (von [@JustinGorya](https://x.com/JustinGorya))

**Spielen Sie jede Version des Spiels, testen Sie, wie sich Objekte verhalten, und vergleichen Sie, wie lange die Erstellung jedes Builds gedauert hat.**

Der Tester beschreibt Fehler und interaktives Verhalten in beiden Builds. Gemini 4 Neon lief in Devin, daher unterschieden sich die Tools.

Zum Zeitpunkt der Sammlung wurden sie im X-Profil des Autors als Devin-Botschafter für KI und Kognition beschrieben.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.webp" width="520" alt="Video 1 · Spielbarkeit auf zwei Modellen"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-51"></a>
### Fall 51: [Prototypen von Dungeon-Spielen](https://x.com/loktar00/status/2124956400304398741) (von [@loktar00](https://x.com/loktar00))

**Vergleichen Sie zwei Modelle mit demselben Dungeon-Konzept.**

Der Ersteller teilt Laufbeispiele von GLM-5.4 und DeepSeek Flash und gibt an, wo die Dungeon-Eingabeaufforderung geteilt wurde.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.webp" width="520" alt="Video 1 · Prototypen von Dungeon-Spielen"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-52"></a>
### Fall 52: [Eine Biene auf einer Sonnenblume](https://x.com/loktar00/status/2124931575372509439) (von [@loktar00](https://x.com/loktar00))

**Vergleichen Sie zwei Modellausgaben in einer kleinen Naturszene.**

Der Ersteller veröffentlicht nebeneinander Ergebnisse von GLM-5.4 und DeepSeek für eine Bienen- und Sonnenblumenaufgabe.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.webp" width="520" alt="Video 1 · Eine Biene auf einer Sonnenblume"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-53"></a>
### Fall 53: [Tiger Reef Voxelszene](https://x.com/ivanfioravanti/status/2124919049008112119) (von [@ivanfioravanti](https://x.com/ivanfioravanti))

**Voxeldetails gegen geometrische Genauigkeit abwägen.**

Der Ersteller vergleicht GLM-5.4 mit DeepSeek und meldet umfangreichere Details sowie einige Geometriefehler im GLM-Ergebnis.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.webp" width="520" alt="Video 1 · Tiger Reef Voxelszene"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-54"></a>
### Fall 54: [Simulation eines kaputten Aquariums](https://x.com/plotarmordev/status/2124896438295638375) (von [@plotarmordev](https://x.com/plotarmordev))

**Stellen Sie sicher, dass jede generierte Simulationsseite geöffnet wird, bevor Sie die simulierten Bewegungen vergleichen.**

Der Autor berichtet, dass die ursprüngliche GLM-5.4-Seite nicht geladen werden konnte, während die Opus 5.5-Version einen sinkenden Wasserstand zeigte.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.webp" width="520" alt="Video 1 · Simulation eines kaputten Aquariums"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4">Video abspielen</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-55"></a>
### Fall 55: [Miniatur-Prototypen eines futuristischen Rennspiels](https://x.com/loktar00/status/2124887319161590107) (von [@loktar00](https://x.com/loktar00))

**Vergleichen Sie, wie zwei Modelle ein kleines Rennspiel inszenieren.**

Der Ersteller präsentiert die Versionen GLM-5.4 und DeepSeek Flash nebeneinander in einem einzigen Video.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.webp" width="520" alt="Video 1 · Miniatur-Prototypen eines futuristischen Rennspiels"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-56"></a>
### Fall 56: [Kirschblüten-Basketballplatz](https://x.com/mhgd3250905/status/2124884267436228885) (von [@mhgd3250905](https://x.com/mhgd3250905))

**Vergleichen Sie eine illustrierte Nachtszene und notieren Sie deren Erstellungszeit.**

Der Ersteller berichtet, dass diese Street-Basketball-Szene mit Gemini 4 Neon 11 Minuten und mit GLM-5.4 etwa 108 Minuten gedauert hat.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.webp" width="520" alt="Video 1 · Kirschblüten-Basketballplatz"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4">Video abspielen</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.webp" width="520" alt="Video 2 · Kirschblüten-Basketballplatz"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4">Video abspielen</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-57"></a>
### Fall 57: [Pelikan auf einem Fahrrad, animiert von drei Modellen](https://x.com/bebuu_ai/status/2124827231025537347) (von [@bebuu_ai](https://x.com/bebuu_ai))

**Vergleichen Sie die animierten Ergebnisse von drei Modellen in einem Briefing.**

Der Autor zeigt seine Ergebnisse von GPT-6.2 Astra, GLM-5.4 und Gemini 4 Neon für die Cycling Pelican Challenge.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.webp" width="520" alt="Video 1 · Pelikan auf einem Fahrrad, animiert von drei Modellen"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-58"></a>
### Fall 58: [GLM- und DeepSeek-Frontend-Vergleich](https://x.com/ItsmeAjayKV/status/2124801100918448547) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Vergleichen Sie ein neues Modell mit einer etablierten Frontend-Basislinie.**

Der Ersteller verwendet sein reguläres DeepSeek-Modell als Referenz und teilt die Ausgabe nebeneinander.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.webp" width="520" alt="Video 1 · GLM- und DeepSeek-Frontend-Vergleich"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-59"></a>
### Fall 59: [Ein Pfau, der Fahrrad fährt, in einer einzigen HTML-Datei](https://x.com/SahilPanhotra/status/2124798575809077306) (von [@SahilPanhotra](https://x.com/SahilPanhotra))

**Vergleichen Sie Federdetails, Fahrradgeometrie und visuelle Komposition.**

Der Ersteller verwendet eine Einzeldatei-SVG-Herausforderung und teilt GLM-5.4-Ergebnisse und nebeneinander liegende Varianten, einschließlich eines Vergleichs mit Opus 5.5.

Verwandte Quellbeiträge · [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124781320182374732), [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124773787006840914), [@xingzengji](https://x.com/xingzengji/status/2124793567260639395)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.webp" width="520" alt="Video 1 · Ein Pfau, der Fahrrad fährt, in einer einzigen HTML-Datei"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4">Video abspielen</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.webp" width="520" alt="Video 2 · Ein Pfau, der Fahrrad fährt, in einer einzigen HTML-Datei"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4">Video abspielen</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.webp" width="520" alt="Video 3 · Ein Pfau, der Fahrrad fährt, in einer einzigen HTML-Datei"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4">Video abspielen</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-60"></a>
### Fall 60: [Das Spiel Frogger in zwei GLM-Versionen](https://x.com/ivanfioravanti/status/2124785920683520487) (von [@ivanfioravanti](https://x.com/ivanfioravanti))

**Vergleichen Sie die Charakter-Sprites und Animationen, die mit derselben Gameplay-Eingabeaufforderung erstellt wurden.**

Der Ersteller hat die gleiche Eingabeaufforderung für GLM-5.4 und GLM-5.2 ausgeführt und auf die Sprites und Charakteranimationen der neueren Version hingewiesen.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.webp" width="520" alt="Video 1 · Das Spiel Frogger in zwei GLM-Versionen"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-61"></a>
### Fall 61: [Verschneites Dorf, gerendert mit Gaussian Splat](https://x.com/loktar00/status/2124775277482086796) (von [@loktar00](https://x.com/loktar00))

**Vergleichen Sie die visuelle Behandlung desselben schneebedeckten Dorfes.**

Der Autor vergleicht zunächst GLM-5.4 mit DeepSeek Flash und fügt einen zweiten Vergleich mit GPT-6.2 Astra hinzu.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.webp" width="520" alt="Video 1 · Verschneites Dorf, gerendert mit Gaussian Splat"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4">Video abspielen</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.webp" width="520" alt="Video 2 · Verschneites Dorf, gerendert mit Gaussian Splat"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4">Video abspielen</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-62"></a>
### Fall 62: [Regnerischer Supermarkt in ZCode](https://x.com/leo114119/status/2124764112353992929) (von [@leo114119](https://x.com/leo114119))

**Vergleichen Sie Reflexionen und Beleuchtung auf nassen Oberflächen unter verschiedenen Einstellungen.**

Der Ersteller hat GLM-5.4-Ergebnisse bei hohen und maximalen Argumentationseinstellungen veröffentlicht, mit Vergleichen zu GLM-5.3 und Gemini 4 Hydrogen.

Verwandte Quellbeiträge · [@leo114119](https://x.com/leo114119/status/2124758230543093796), [@leo114119](https://x.com/leo114119/status/2124755743056535781)

<table>
<tr><td valign="top"><strong>GLM-5.4 vs. GLM-5.3</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.webp" width="520" alt="Video 1 · Regnerischer Supermarkt in ZCode"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4">Video abspielen</a></td><td valign="top"><strong>GLM-5.4 vs. Gemini 4 Hydrogen</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.webp" width="520" alt="Video 2 · Regnerischer Supermarkt in ZCode"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4">Video abspielen</a></td></tr>
<tr><td valign="top"><strong>GLM-5.4 Max</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.webp" width="520" alt="Video 3 · Regnerischer Supermarkt in ZCode"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4">Video abspielen</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-63"></a>
### Fall 63: [Schwimmende Insel und Wasser aus einer Anfrage generiert](https://x.com/ItsmeAjayKV/status/2124763173526094324) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Vergleichen Sie auf Anfrage, ob die Modelle die Struktur vervollständigen und das Wasser auf natürliche Weise verbinden.**

Der Autor teilt die Ergebnisse von GLM-5.4 und Qwen4-max und diskutiert die Szenenstruktur und die Verbindung zum Wasser.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.webp" width="520" alt="Video 1 · Schwimmende Insel und Wasser aus einer Anfrage generiert"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-64"></a>
### Fall 64: [3D-Szenenqualität über vier Modelle hinweg](https://x.com/SPAC89/status/2124760560445030409) (von [@SPAC89](https://x.com/SPAC89))

**Bewerten Sie die gerenderten Szenen zusammen mit den von jedem Modell verwendeten Argumentationseinstellungen.**

Der Autor teilt einen 3D-Vergleich mit GLM-5.4, Gemini, Opus und Fable und erläutert, wie viel Zeit bei der maximalen Argumentationseinstellung aufgewendet wurde.

Verwandte Quellbeiträge · [@SPAC89](https://x.com/SPAC89/status/2124828293505409471)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.webp" width="520" alt="Video 1 · 3D-Szenenqualität über vier Modelle hinweg"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4">Video abspielen</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.webp" width="520" alt="Video 2 · 3D-Szenenqualität über vier Modelle hinweg"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4">Video abspielen</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-65"></a>
### Fall 65: [Mechanische Pfauenanimation aus Glas](https://x.com/leo114119/status/2124746198141849605) (von [@leo114119](https://x.com/leo114119))

**Vergleichen Sie Materialrendering und Laufzeit bei derselben SVG-Aufgabe.**

Der ursprüngliche Ersteller teilt die Ergebnisse von GLM-5.4 und Gemini 4 Hydrogen mit und gibt an, dass der GLM-Lauf mehr als eine Stunde gedauert hat.

Verwandte Quellbeiträge · [@AnikaCodes](https://x.com/AnikaCodes/status/2124758818349527508), [@leo114119](https://x.com/leo114119/status/2124745667696619877)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.webp" width="520" alt="Video 1 · Mechanische Pfauenanimation aus Glas"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4">Video abspielen</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.webp" width="520" alt="Video 2 · Mechanische Pfauenanimation aus Glas"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4">Video abspielen</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-66"></a>
### Fall 66: [Der Moonwalk-Tanz animiert durch zwei GLM-Versionen](https://x.com/LatentOperatorX/status/2124757545701269827) (von [@LatentOperatorX](https://x.com/LatentOperatorX))

**Vergleichen Sie die verstrichene Zeit und die Generierungskosten und behalten Sie dabei die gleichen Aufgabeneinstellungen bei.**

Der Autor berichtet, dass GLM-5.3 und GLM-5.4 mit derselben Eingabeaufforderung und denselben Einstellungen ausgeführt werden, und veröffentlicht die beiden Ausgaben.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.webp" width="520" alt="Video 1 · Der Moonwalk-Tanz animiert durch zwei GLM-Versionen"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-67"></a>
### Fall 67: [Pelikan auf einem Fahrrad in ZCode im Vergleich zu Gemini](https://x.com/leo114119/status/2124730925233885656) (von [@leo114119](https://x.com/leo114119))

**Vergleichen Sie die Umweltzusammensetzung mit den Charakter- und Fahrraddetails.**

Der Ersteller teilt frühe Tests, ein Küstenradfahren-SVG und einen direkten Vergleich mit Gemini 4 Hydrogen.

Verwandte Quellbeiträge · [@leo114119](https://x.com/leo114119/status/2124730278992367846), [@leo114119](https://x.com/leo114119/status/2124723789133213993), [@wanxubo](https://x.com/wanxubo/status/2124731136744260033)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.webp" width="520" alt="Video 1 · Pelikan auf einem Fahrrad in ZCode im Vergleich zu Gemini"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4">Video abspielen</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.webp" width="520" alt="Video 2 · Pelikan auf einem Fahrrad in ZCode im Vergleich zu Gemini"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4">Video abspielen</a></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-03-b549bca4479e.webp" width="520" alt="Quellbild 3 · Pelikan auf einem Fahrrad in ZCode im Vergleich zu Gemini"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-68"></a>
### Fall 68: [Ein Pelikan auf einem Fahrrad in GLM-5.3 und 5.4](https://x.com/aiislove666/status/2124729233750815033) (von [@aiislove666](https://x.com/aiislove666))

**Sehen Sie, wie zwei Veröffentlichungen denselben visuellen Test durchführen.**

Der Ersteller veröffentlicht beide Radsport-Pelikan-Ergebnisse nebeneinander.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.webp" width="520" alt="Video 1 · Ein Pelikan auf einem Fahrrad in GLM-5.3 und 5.4"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-69"></a>
### Fall 69: [Kathedrale, Doppelhelix-Bibliothek und Turbine](https://x.com/dragono64v/status/2124488983451410486) (von [@dragono64v](https://x.com/dragono64v))

**Vergleichen Sie die Geometrie in architektonischen und mechanischen Fächern.**

Die Beiträge teilen eine Vorschau-Build-Demo gegen GPT-6 Astra und beschreiben Unterschiede in der Struktur und Beleuchtung bei drei Aufgaben.

Verwandte Quellbeiträge · [@NFT_Chen](https://x.com/NFT_Chen/status/2124479514080399700)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.webp" width="520" alt="Video 1 · Kathedrale, Doppelhelix-Bibliothek und Turbine"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-70"></a>
### Fall 70: [SVG-Klavieranimation unter einem Zitronenbaum](https://x.com/xiax0603/status/2124413596696535508) (von [@xiax0603](https://x.com/xiax0603))

**Vergleichen Sie flache Illustration und dimensionale Inszenierung in einem Briefing.**

Die Beiträge zeigen die GLM-5.4-Vorschau und die Gemini 4 Neon-Interpretation derselben Klavierszene mit unterschiedlichen Herangehensweisen an Licht und Tiefe.

Verwandte Quellbeiträge · [@leo114119](https://x.com/leo114119/status/2124402515877982464), [@leo114119](https://x.com/leo114119/status/2124391456987288009)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.webp" width="520" alt="Video 1 · SVG-Klavieranimation unter einem Zitronenbaum"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4">Video abspielen</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.webp" width="520" alt="Video 2 · SVG-Klavieranimation unter einem Zitronenbaum"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4">Video abspielen</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.webp" width="520" alt="Video 3 · SVG-Klavieranimation unter einem Zitronenbaum"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4">Video abspielen</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-71"></a>
### Fall 71: [Ein SVG eines australischen Kängurus, das Fahrrad fährt](https://x.com/leo114119/status/2124409905046261784) (von [@leo114119](https://x.com/leo114119))

**Vergleichen Sie zwei GLM-Modellversionen anhand einer Animation einer Figur, die Fahrrad fährt.**

Der Ersteller teilt eine GLM-5.4-Vorschauausgabe mit GLM-5.3. Im zweiten Beitrag wird der ursprüngliche Ersteller genannt.

Verwandte Quellbeiträge · [@ItsmeAjayKV](https://x.com/ItsmeAjayKV/status/2124447380158509143)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.webp" width="520" alt="Video 1 · Ein SVG eines australischen Kängurus, das Fahrrad fährt"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-72"></a>
### Fall 72: [Animation einer Mondwindturbine](https://x.com/leo114119/status/2124407526037078461) (von [@leo114119](https://x.com/leo114119))

**Überprüfen Sie, ob ein generierter Entwurf seinen physischen Voraussetzungen entspricht.**

Der Vorschauvergleich mit Gemini 4 Neon identifiziert den fehlenden Wind auf dem Mond als Einschränkung.

Verwandte Quellbeiträge · [@leo114119](https://x.com/leo114119/status/2124391946756231313)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.webp" width="520" alt="Video 1 · Animation einer Mondwindturbine"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4">Video abspielen</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.webp" width="520" alt="Video 2 · Animation einer Mondwindturbine"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4">Video abspielen</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-73"></a>
### Fall 73: [Vergleich der Indoor-Rennstrecken](https://x.com/loktar00/status/2125386096213446760) (von [@loktar00](https://x.com/loktar00))

**Vergleichen Sie Gleislayout, Umgebungsbeleuchtung und Szenenkomposition.**

Der Ersteller zeigt GLM-5.4- und DeepSeek-Filmmaterial in einem Beitrag.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.webp" width="520" alt="Video 1 · Vergleich der Indoor-Rennstrecken"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-74"></a>
### Fall 74: [Leuchtende Pilze in der Nacht](https://x.com/filicroval/status/2125346218565914723) (von [@filicroval](https://x.com/filicroval))

**Vergleichen Sie zwei Modelle in einer Nachtszene mit derselben Eingabeaufforderung.**

Der Autor sagt, dass die Ausgänge GLM-5.4 und Opus 5.5 in diesem Test ähnlich aussahen.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.webp" width="520" alt="Video 1 · Leuchtende Pilze in der Nacht"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-75"></a>
### Fall 75: [Drei-Modell-Szene mit einer fehlgeschlagenen Grundlinie](https://x.com/loktar00/status/2124968349020930400) (von [@loktar00](https://x.com/loktar00))

**Dokumentieren Sie Modellläufe, die neben den sichtbaren Vergleichen kein brauchbares Ergebnis lieferten.**

Der Autor zeigt GLM-5.4, DeepSeek Flash und GPT-6.2 Astra, nachdem der ursprüngliche Inkling Mini-Lauf kein brauchbares Ergebnis lieferte.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.webp" width="520" alt="Video 1 · Drei-Modell-Szene mit einer fehlgeschlagenen Grundlinie"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-76"></a>
### Fall 76: [Vergleich der Wasserflugzeug-Renderings](https://x.com/Mr_Salio/status/2124792127422959781) (von [@Mr_Salio](https://x.com/Mr_Salio))

**Vergleichen Sie Wasser, Flugzeugform und Bildausschnitt in generierten Szenen.**

Die Quelle zeigt die Versionen GLM-5.4 und Gemini 4 Neon in einem Video.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.webp" width="520" alt="Video 1 · Vergleich der Wasserflugzeug-Renderings"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-78"></a>
### Fall 78: [Terminal-Bench 4.0-Modellvergleich](https://x.com/gosrum/status/2125929544439713793) (von [@gosrum](https://x.com/gosrum))

**Vergleichen Sie, wie verschiedene Modellgenerationen bei Aufgaben im Terminal abschneiden.**

Der Bewerter teilt zwei Terminal-Bench 4.0-Diagramme und berichtet, dass GLM-5.4 in seinem Lauf eine höhere Punktzahl als GLM-5.3 erzielte. Die Konfigurationen unterscheiden sich je nach Modell. Für das Kostendiagramm verwendete der Gutachter die Preise der früheren GLM-Version als Schätzung.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-01-85bbd5ef21a3.jpg" width="520" alt="Quellbild 1 · Terminal-Bench 4.0-Modellvergleich"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-02-45920d7a004c.jpg" width="520" alt="Quellbild 2 · Terminal-Bench 4.0-Modellvergleich"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-26

---

<a id="case-79"></a>
### Fall 79: [KernelBench-CUDA-Optimierung über drei Aufgaben hinweg](https://x.com/elliotarledge/status/2126014403237830883) (von [@elliotarledge](https://x.com/elliotarledge))

**Vergleichen Sie die Korrektheit und den Fortschritt der Optimierung im Laufe der Zeit.**

Laut Autor löste GLM-5.4 alle drei CUDA-Aufgaben auf einer RTX PRO 6000, GLM-5.3 eine davon. Die Diagramme zeigen die Entwicklung bei Decoding, Fused MoE und Sparse Attention im Vergleich zu anderen Modellen.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-79-01-f8758415bb2f.jpg" width="520" alt="Quellbild 1 · KernelBench-CUDA-Optimierung über drei Aufgaben hinweg">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-80"></a>
### Fall 80: [KernelBench-Mega-Optimierungstrajektorie](https://x.com/elliotarledge/status/2126014667281793521) (von [@elliotarledge](https://x.com/elliotarledge))

**Vergleichen Sie die Zeit bis zum ersten gewerteten Lauf und die schließlich erreichte Beschleunigung.**

Der Autor berichtet, dass GLM-5.4 vor einem gewerteten Lauf mehr als fünf Stunden mit dem Prototyping verbrachte und nach etwa 14 Stunden eine 24,5-fache Beschleunigung erreichte. Das Diagramm vergleicht diesen Lauf mit drei anderen Modellen.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-80-01-33e87e439438.jpg" width="520" alt="Quellbild 1 · KernelBench-Mega-Optimierungstrajektorie">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-81"></a>
### Fall 81: [Vergleich zweier Dioramen mit verschneitem Gewächshaus](https://x.com/ItsmeAjayKV/status/2126653175168176234) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Vergleiche Szenendetails und Ausgabetokens bei derselben 3D-Aufgabe.**

Der Ersteller bat GLM-5.4 und DeepSeek V4.1 Flash 1017, ohne visuelle Eingabe einen Geräteschuppen für die Gartenarbeit und ein Glasgewächshaus zu bauen. In diesem Versuch gefielen ihm Schnee und Gewächshaus von DeepSeek besser. Er meldete 81.945 Ausgabetokens für GLM-5.4 und 184.139 für DeepSeek.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.jpg" width="520" alt="Video 1 · Vergleich zweier Dioramen mit verschneitem Gewächshaus"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-28

---

<a id="case-83"></a>
### Fall 83: [Pixelart-Diorama im Vergleich zweier Modelle](https://x.com/ItsmeAjayKV/status/2126896181951291868) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Vergleiche Szenenanordnung und Steuerung bei derselben 3D-Aufgabe.**

Der Ersteller verglich GLM-5.4 und DeepSeek V4.1 Flash 1017 bei einem 3D-Diorama im Pixelart-Stil. Visuelle Eingaben, eine Agenten-Laufzeitumgebung und Werkzeugaufrufe kamen nicht zum Einsatz. Ein weiterer Versuch zur Behebung von Laufzeitfehlern war erlaubt. Der Ersteller meldete einen ähnlichen Tokenverbrauch und bevorzugte Raumaufteilung, Szenendetails und Steuerung von GLM-5.4.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.jpg" width="520" alt="Video 1 · Pixelart-Diorama im Vergleich zweier Modelle"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-29

---

<a id="case-84"></a>
### Fall 84: [Benchmark zur Fabriksimulation mit vier Modellen](https://x.com/AlicanKiraz0/status/2127096004721696994) (von [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**Bewerte Ablaufplanung und Roboterkoordination in einer offline laufenden HTML-Simulation.**

Der Autor ließ vier Modelle eine 60 Sekunden lange Fabriksimulation in einer einzigen offline nutzbaren HTML-Datei erstellen. Die Aufgabe umfasste sechs Maschinen, zwei autonome Transportroboter und 24 Aufträge. In der Bewertung des Autors erhielt GLM-5.4 86 von 100 Punkten, Gemini 4 Neon 92, GPT-6.2 Sol 90 und DeepSeek V4.1 Flash 1017 85.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.jpg" width="520" alt="Video 1 · Benchmark zur Fabriksimulation mit vier Modellen"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4">Video abspielen</a>

Type: Benchmark | Date: 2026-11-29

---

<a id="case-85"></a>
### Fall 85: [Vergleich eines Schreins am Hang im Pixelart-Stil](https://x.com/ItsmeAjayKV/status/2127265388920799315) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Vergleiche Pixelart-Details und Nachtbeleuchtung bei derselben 3D-Aufgabe.**

Der Ersteller gab GLM-5.4 und DeepSeek V4.1 Flash 1017 dieselbe Aufgabe, Pixelart und ein 3D-Diorama zu verbinden. Die Gesamtszene von GLM-5.4 gefiel ihm besser, bei der Nachtbeleuchtung bevorzugte er DeepSeek. Er meldete 101.916 Tokens für GLM-5.4 und 206.686 für DeepSeek.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.jpg" width="520" alt="Video 1 · Vergleich eines Schreins am Hang im Pixelart-Stil"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-11-30

---

<a id="case-86"></a>
### Fall 86: [Benchmark zur Trainingsoptimierung auf Ascend 910C](https://x.com/purshow04/status/2127461327383958006) (von [@purshow04](https://x.com/purshow04))

**Miss die Beschleunigung und die FLOPs-Auslastung des Modells, wenn ein Agent das Training optimiert.**

Das ResearchBoost-Team testete Agenten, die das BF16-Training von LLaVA-1.5-7B auf acht Ascend-910C-Beschleunigern optimierten. Im zehnstündigen Vergleich lag die Modell-FLOPs-Auslastung (MFU) bei 51,9 % für GLM-5.4 und 56,5 % für Gemini 4 Neon. In einem separaten Lauf mit ascend-opt meldete das Team für GLM-5.4 59,25 % MFU und eine 6,84-fache Beschleunigung gegenüber seiner Referenz.

Verwandte Quellbeiträge · [@XuHuang1031](https://x.com/XuHuang1031/status/2127410116060402098)

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-01-e1f86fd40d9a.jpg" width="520" alt="Quellbild 1 · Benchmark zur Trainingsoptimierung auf Ascend 910C"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-02-36aa506b0542.jpg" width="520" alt="Quellbild 2 · Benchmark zur Trainingsoptimierung auf Ascend 910C"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-03-6717ba38d4f9.jpg" width="520" alt="Quellbild 3 · Benchmark zur Trainingsoptimierung auf Ascend 910C"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-04-b0fc64d06a32.jpg" width="520" alt="Quellbild 4 · Benchmark zur Trainingsoptimierung auf Ascend 910C"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-05-acc0cd7415e2.jpg" width="520" alt="Quellbild 5 · Benchmark zur Trainingsoptimierung auf Ascend 910C"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-06-3ab6561f52d0.jpg" width="520" alt="Quellbild 6 · Benchmark zur Trainingsoptimierung auf Ascend 910C"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-30

---

<a id="case-88"></a>
### Fall 88: [Bergstraßen-Drift in Qoder](https://x.com/sashikantsingh_/status/2127606233133883691) (von [@sashikantsingh_](https://x.com/sashikantsingh_))

**Miss die Laufzeit und prüfe Details von Auto und Gelände.**

Der Autor nutzte dieselbe Anweisung in Qoder. Step 5 brauchte 19 Minuten, GLM-5.4 28. Ihm gefielen die Fahrzeugdetails bei Step 5 sowie Reifenrauch und Hangtextur bei GLM-5.4.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.jpg" width="520" alt="Video 1 · Bergstraßen-Drift in Qoder"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-89"></a>
### Fall 89: [Kettenreaktion mit Murmel und Dominosteinen](https://x.com/mikenevermiss/status/2127653511156342824) (von [@mikenevermiss](https://x.com/mikenevermiss))

**Prüfe Schwerkraft und Kollisionen in der Bewegungssimulation.**

Step 5 und GLM-5.4 erhielten dieselbe Aufgabe. Bei GLM-5.4 hob die Murmel von der Rampe ab, während die Dominosteine rutschten und sich überlappten.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.jpg" width="520" alt="Video 1 · Kettenreaktion mit Murmel und Dominosteinen"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-90"></a>
### Fall 90: [Drachenflugspiel in einer offenen Welt](https://x.com/Mr_Buzzoni/status/2127722538943840301) (von [@Mr_Buzzoni](https://x.com/Mr_Buzzoni))

**Teste Flugsteuerung und das Entdecken von Orten in beiden Fassungen.**

Beide Modelle sollten dasselbe Three.js-Spiel in einer Datei erstellen. Der Autor meldete 15 Minuten für GLM-5.4 und 19 für Step 5. Dessen Fassung lief beim ersten Versuch.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.jpg" width="520" alt="Video 1 · Drachenflugspiel in einer offenen Welt"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-91"></a>
### Fall 91: [Dioramen einer Insel mit Lagune](https://x.com/ItsmeAjayKV/status/2127943011049095610) (von [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Prüfe die Geländeform und erfasse die Ausgabetokens.**

Beide Modelle liefen einmal ohne Bildeingabe, Werkzeugaufrufe oder Agentenumgebung. GLM-5.4 legte die Insel ans Ufer und erzeugte 84.038 Tokens, Step 5 erzeugte 35.074.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.jpg" width="520" alt="Video 1 · Dioramen einer Insel mit Lagune"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-92"></a>
### Fall 92: [Skispiel mit zwei GLM-Versionen](https://x.com/Intelligence_ai/status/2128012416877199705) (von [@Intelligence_ai](https://x.com/Intelligence_ai))

**Prüfe Spielfigur und Ausrichtung der Schilder.**

DesignArena stellte GLM-5.4 und GLM-5.3 dieselbe Aufgabe. GLM-5.4 zeichnete einen ganzen Skifahrer, kehrte aber die Schilder um. Laufzeit und Kosten betrugen das 1,2- beziehungsweise 1,3-Fache.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.jpg" width="520" alt="Video 1 · Skispiel mit zwei GLM-Versionen"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-93"></a>
### Fall 93: [3D-Geparden aus jeweils einem Versuch](https://x.com/AIMind_Ai/status/2128012653297651752) (von [@AIMind_Ai](https://x.com/AIMind_Ai))

**Prüfe, ob die animierten Körperteile verbunden bleiben.**

Bei derselben Aufgabe erzeugte Step 5 in etwa zwei Minuten einen galoppierenden Geparden. GLM-5.4 brauchte 14 Minuten, und der Kopf war vom Körper getrennt, während die Beine herabhingen.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.jpg" width="520" alt="Video 1 · 3D-Geparden aus jeweils einem Versuch"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-95"></a>
### Fall 95: [Krokodil im Fluss in Three.js](https://x.com/LatentOperatorX/status/2128088963038789942) (von [@LatentOperatorX](https://x.com/LatentOperatorX))

**Halte bei Versionsvergleichen die Agentenumgebung fest.**

Der Autor verwendete dieselbe Aufgabe mit hoher Rechenstufe. GLM-5.4 lief in Pi 28 Minuten 17 Sekunden für 1,64 US-Dollar, GLM-5.3 in OpenCode 57 Minuten 2 Sekunden für 3,75 US-Dollar.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.jpg" width="520" alt="Video 1 · Krokodil im Fluss in Three.js"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.mp4">Video abspielen</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-96"></a>
### Fall 96: [Punktzahlen in Code Arena WebDev](https://x.com/arena/status/2128166903113978057) (von [@arena](https://x.com/arena))

**Vergleiche die Versionen im selben Stand der Rangliste.**

Arena meldete 1.692 Punkte für GLM-5.4 (Max) und 1.623 für GLM-5.3 (Max). Die Mediankosten lagen bei beiden bei 1,41 US-Dollar pro Aufgabe.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-96-01-8a1c8bb69441.png" width="520" alt="Quellbild 1 · Punktzahlen in Code Arena WebDev">

Type: Benchmark | Date: 2026-12-02

---

<a id="related-repositories"></a>
## Verwandte Repositories

- [Entdecken Sie das offizielle ZCode-Repository](https://github.com/zai-org/ZCode) · Z.ais Open-Source-Codierungsarbeitsbereich mit Desktop-, Browser- und Terminalschnittstellen.

<a id="acknowledge"></a>
## 🙏 Danksagung

Vielen Dank an die Ersteller und Communities, die die hier gesammelten Experimente veröffentlicht haben.

[@ItsmeAjayKV](https://x.com/ItsmeAjayKV), [@NFT_Chen](https://x.com/NFT_Chen), [@ivanfioravanti](https://x.com/ivanfioravanti), [@heRiverYY](https://x.com/heRiverYY), [@leo114119](https://x.com/leo114119), [@cfenghub](https://x.com/cfenghub), [@superalesha](https://x.com/superalesha), [@kepochnik](https://x.com/kepochnik), [@dragono64v](https://x.com/dragono64v), [@Mr_Salio](https://x.com/Mr_Salio), [@qwjcool](https://x.com/qwjcool), [@niklaslenz_ai](https://x.com/niklaslenz_ai), [@nemumusitocha](https://x.com/nemumusitocha), [@Kmno4Z62942](https://x.com/Kmno4Z62942), [@RezAIT00](https://x.com/RezAIT00), [@mikeluan123](https://x.com/mikeluan123), [@loktar00](https://x.com/loktar00), [@kiteciyuan48037](https://x.com/kiteciyuan48037), [@j4kcdq](https://x.com/j4kcdq), [@xiangning0](https://x.com/xiangning0), [@louszbd](https://x.com/louszbd), [@bijanbowen](https://x.com/bijanbowen), [@izag82161](https://x.com/izag82161), [@askalphaxiv](https://x.com/askalphaxiv), [@gmi_cloud](https://x.com/gmi_cloud), [@AlicanKiraz0](https://x.com/AlicanKiraz0), [@filicroval](https://x.com/filicroval), [@sfxnz](https://x.com/sfxnz), [@notjazii](https://x.com/notjazii), [@simonw](https://x.com/simonw), [@JustinGorya](https://x.com/JustinGorya), [@plotarmordev](https://x.com/plotarmordev), [@mhgd3250905](https://x.com/mhgd3250905), [@bebuu_ai](https://x.com/bebuu_ai), [@SahilPanhotra](https://x.com/SahilPanhotra), [@SPAC89](https://x.com/SPAC89), [@LatentOperatorX](https://x.com/LatentOperatorX), [@aiislove666](https://x.com/aiislove666), [@xiax0603](https://x.com/xiax0603), [@gosrum](https://x.com/gosrum), [@elliotarledge](https://x.com/elliotarledge), [@purshow04](https://x.com/purshow04), [@sashikantsingh_](https://x.com/sashikantsingh_), [@mikenevermiss](https://x.com/mikenevermiss), [@Mr_Buzzoni](https://x.com/Mr_Buzzoni), [@Intelligence_ai](https://x.com/Intelligence_ai), [@AIMind_Ai](https://x.com/AIMind_Ai), [@arena](https://x.com/arena)

Wenn für einen Fall eine Kreditkorrektur oder Entfernung erforderlich ist, öffnen Sie bitte ein Problem mit dem entsprechenden Quelllink.
