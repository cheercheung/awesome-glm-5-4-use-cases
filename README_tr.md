<div align="center">

<a href="https://www.zhipuai.cn/zh/news/164?utm_source=github&utm_medium=banner&utm_campaign=awesome-glm-5-4-use-cases&utm_content=readme_banner"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/banner/glm-5-4-use-cases-banner.png" alt="GLM-5.4 kullanım örnekleri" width="760"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE) [![GLM-5.4 modelini ZCode’da deneyin](https://img.shields.io/badge/GLM--5.4_modelini_ZCode%E2%80%99da_deneyin-2563EB)](https://zcode.z.ai/en?utm_source=github&utm_medium=badge&utm_campaign=awesome-glm-5-4-use-cases&utm_content=model_try)

[![English](https://img.shields.io/badge/English-111111)](README.md) [![Español](https://img.shields.io/badge/Espa%C3%B1ol-ffb703)](README_es.md) [![Português](https://img.shields.io/badge/Portugu%C3%AAs-2a9d8f)](README_pt.md) [![日本語](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-52b788)](README_ja.md) [![한국어](https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-4ea8de)](README_ko.md) [![Deutsch](https://img.shields.io/badge/Deutsch-f4a261)](README_de.md) [![Français](https://img.shields.io/badge/Fran%C3%A7ais-e76f51)](README_fr.md) [![Türkçe](https://img.shields.io/badge/T%C3%BCrk%C3%A7e-d62828)](README_tr.md) [![繁體中文](https://img.shields.io/badge/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-8338ec)](README_zh-TW.md) [![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-ef476f)](README_zh-CN.md) [![Русский](https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-577590)](README_ru.md)

</div>

## 🍌 Giriş

Yaratıcı kodlamayı, etkileşimli demoları ve model değerlendirmeyi keşfeden geliştiriciler için seçilmiş bir GLM-5.4 kullanım örnekleri koleksiyonu.

Projelere göreve göre göz atın, bağlam için orijinal gönderileri takip edin ve bir sonraki denemenizi seçmek için karşılaştırmaları kullanın.

## 📊 Genel Bakış

- **96 seçilmiş GLM-5.4 vakası** · 57 model karşılaştırması ve 3 boyutlu sahnelerin kapsamı, animasyon, oyun prototipleri, bisiklet mücadeleleri ve araştırmalar dahil.
- Her giriş bir kaynak gönderi, gönderi hesabı, tarih, pratik bir çıkarım ve görsel kanıt içerir.

> [!NOTE]
> Sonuçlar ve çalışma süreleri yazarların kendi testlerinden gelir. Yazarların farklı araçlar veya önizleme yapıları kullandığı durumlarda, girdi bu bağlamı tanımlar.

<a id="quick-start"></a>
## ⚡ Hızlı Başlangıç

[GLM-5.4 modelini ZCode’da deneyin](https://zcode.z.ai/en?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-glm-5-4-use-cases&utm_content=browser_try). ZCode'te GLM Coding Plan ile oturum açın, GLM-5.4'i seçin ve bu koleksiyondan bir görevle başlayın. Çalıştırmaları karşılaştırmak için istemi, araçları, akıl yürütme ayarını ve geçen süreyi kaydedin.

## 📑 İçindekiler

| Örnek | Kategori | Gösterilenler | Tür |
| --- | --- | --- | --- |
| [Gündüz-gece kontrollerine sahip çam kabini](#case-1) | 3B, Animasyon ve Video | Etkileşimli aydınlatma ve hava durumuyla küçük bir sahne oluşturun. | Demo |
| [Avustralya taşra dioraması](#case-2) | 3B, Animasyon ve Video | Animasyonlu hayvanlar ve gün batımı aydınlatmasıyla bir manzaranın temel düzenini oluşturun. | Demo |
| [Blender ay görevi animasyonu](#case-3) | 3B, Animasyon ve Video | Kod odaklı bir animasyonun bir ay görevini nasıl gerçekleştirdiğini görün. | Demo |
| [Bir ejderhanın bakış açısından uçan pagoda](#case-4) | 3B, Animasyon ve Video | Yönlendirilmiş bir kamera bakış açısı etrafında bir sahne oluşturun. | Demo |
| [Mekanik bir saatin 3 boyutlu modeli](#case-5) | 3B, Animasyon ve Video | İkinci bir modeli test etmeden önce oluşturulan mekanik nesneyi inceleyin. | Demo |
| [Jakaranda ağacı olan bir evin etrafında gece gündüz](#case-6) | 3B, Animasyon ve Video | Bir sahnenin değişen ışık altında tutarlı kalıp kalmadığını kontrol edin. | Demo |
| [Bitmemiş 3D roket fırlatma](#case-7) | 3B, Animasyon ve Video | Karmaşık bir 3B oluşturma görevi için bir zaman sınırı belirleyin. | Limit |
| [Yüzen voksel kuleleri](#case-8) | 3B, Animasyon ve Video | Çok nesneli bir voksel sahnesindeki çeşitliliği inceleyin. | Demo |
| [Vuruşla senkronize parçacık animasyonu](#case-9) | 3B, Animasyon ve Video | Oluşturulan bir animasyonun performans hedefini karşılayıp karşılamadığını kontrol edin. | Limit |
| [Tel kafes geçişli deniz feneri](#case-10) | 3B, Animasyon ve Video | Oluşturulan bir Three.js sahnesinde izleyicilere aydınlatma kontrolleri ve tel çerçeve için bir geçiş olanağı sunun. | Demo |
| [Ham WebGL2'te foton izleme oluşturucusu](#case-11) | 3B, Animasyon ve Video | Harici kütüphaneler olmadan bir grafik uygulaması isteyin. | Demo |
| [Uzaydan Dünya'ya uçuş](#case-12) | 3B, Animasyon ve Video | Sürekli olarak bir gezegene doğru hareket eden kameralı bir prototip oluşturun. | Demo |
| [Rainy market demosu](#case-13) | 3B, Animasyon ve Video | Kısa bir şehir sahnesinde yağmuru, ışığı ve rengi inceleyin. | Demo |
| [Japonca seyahat açılır kitabı](#case-14) | 3B, Animasyon ve Video | Sayfa çevirme hareketini kağıttan bir dioramaya dönüştürün. | Demo |
| [İnteraktif 3D kuş gözlemciliği](#case-15) | 3B, Animasyon ve Video | Matematiksel geometri ve gölgelendiricileri kullanarak yakın çekim 3 boyutlu bir yaban hayatı sahnesi oluşturun. | Demo |
| [Sahil yolunda ASCII animasyonu](#case-16) | 3B, Animasyon ve Video | Uzun bir nesile başlamadan önce modelin bir yazım hatasını nasıl yorumladığını kontrol edin. | Limit |
| [Terra Cubus voksel gezegeni](#case-17) | 3B, Animasyon ve Video | Altı farklı ortamı tek bir etkileşimli sahneye sığdırın. | Demo |
| [Kale referans görüntüsünü yeniden deneme](#case-18) | 3B, Animasyon ve Video | Sonucu değerlendirmeden önce referans görüntünün okunduğunu doğrulayın. | Limit |
| [Grim Reaper gece vakti bir voksel sahnesinde sürüyor](#case-19) | 3B, Animasyon ve Video | Ses ve hareketle stilize edilmiş bir voksel sahnesi oluşturun. | Demo |
| [Tek dosyalı Li Nehri ve FPS prototipleri](#case-20) | 3B, Animasyon ve Video | Etkileşimli prototipleri paylaşılabilir HTML dosyaları olarak paketleyin. | Demo |
| [Tokyo caddesini dijital olarak yeniden yaratmak](#case-21) | 3B, Animasyon ve Video | Bir şehir manzarasını düzen, ışıklandırma ve derinlik açısından inceleyin. | Demo |
| [Paris caddesinin yeniden inşası](#case-22) | 3B, Animasyon ve Video | Oluşturulan şehir manzarasının amaçlanan şehir olarak tanınabilir olup olmadığını kontrol edin. | Demo |
| [Hello! Hello! için müzik videosu animasyonu](#case-23) | 3B, Animasyon ve Video | Görselleri ve müziği bir video iş akışının ayrı parçaları olarak düzenleyin. | Demo |
| [Kar sahnesi oluşturma hatası](#case-24) | 3B, Animasyon ve Video | Takip mesajları göndermenin modelin ilk denemesinde hatayı çözüp çözmediğini kontrol edin. | Limit |
| [Kırmızı torii kapılarının sıralandığı dağ tapınağı](#case-77) | 3B, Animasyon ve Video | Tek bir komutla etkileşimli bir tırmanışın prototipini yapın. | Demo |
| [Blender ile cam klavye projesi](#case-82) | 3B, Animasyon ve Video | Karmaşık bir 3B projeyi modeli kullanan bir ajan ekibiyle planla. | Demo |
| [Kil görünümlü kıyı dioraması](#case-87) | 3B, Animasyon ve Video | Tek seferlik 3B üretimde kare kare animasyon görünümünü deneyin. | Demo |
| [Voksel pagoda bahçesi](#case-94) | 3B, Animasyon ve Video | Uzun bir üretimden sonra sahnenin ayrıntılarını inceleyin. | Demo |
| [Hızlı bir pelikan bisiklet testi](#case-25) | Bisiklet Testleri | İlk sonucu incelemek için küçük bir görsel görev kullanın. | Demo |
| [Pelikan animasyonunda geriye doğru pedal çevirmek](#case-26) | Bisiklet Testleri | Bir animasyonda döngüsel hareketin yönünü inceleyin. | Limit |
| [Pelikan dört tekrardan sonra bisiklete biniyor](#case-27) | Bisiklet Testleri | Tekrarlanan üretimin teslimat süresini nasıl etkilediğini izleyin. | Demo |
| [Pelikan bisikletle kuzeydoğu Çin'den Antarktika'ya gidiyor](#case-28) | Bisiklet Testleri | Karakter bir rota boyunca ilerledikçe çeşitli kullanıcı arayüzü göstergelerini birlikte güncelleyin. | Demo |
| [Brickworld oyun prototipi](#case-29) | Oyun Prototipleri | Net bir bitiş çizgisine sahip kısa bir oyun oluşturun. | Demo |
| [Bowling korku oyunu](#case-30) | Oyun Prototipleri | Blender ve Godot ile bir oyunun prototipini yapın. | Demo |
| [Kurye binicisi oyun prototipi](#case-31) | Oyun Prototipleri | Oyun sırasında kamera bakış açısındaki değişiklikleri deneyin. | Demo |
| [Kodla oluşturulan aslan dansı oyunu](#case-32) | Oyun Prototipleri | Kodla oluşturulan görseller ve seslerle bir 3D oyun oluşturun. | Demo |
| [Şafakta patika koşusu video oyunu](#case-33) | Oyun Prototipleri | Bir arazi koşusu oyununun görünüşünü ve hareketini prototipleyin. | Demo |
| [Bitmemiş voksel korumalı alan prototipi](#case-34) | Oyun Prototipleri | Bir derleme erken durdurulduğunda ara görüntüleri inceleyin. | Limit |
| [Araştırma makalelerini açıklayan iki dakikalık videolar](#case-35) | İş ve Araştırma | Bir araştırma makalesini kısa, açıklayıcı bir videoyla özetleyin. | Integration |
| [Noel parkı buz pateni pisti](#case-36) | Model Karşılaştırması | Modellerin tek bir istekten yoğun izometrik sahneleri nasıl oluşturduğunu karşılaştırın. | Evaluation |
| [3D modelleme kalitesi ve çalışma süresi](#case-37) | Model Karşılaştırması | Görsel kaliteyi ve geçen süreyi birlikte karşılaştırın. | Evaluation |
| [Kargo gemisi alabora olma simülasyonu](#case-38) | Model Karşılaştırması | Dalgaları, gemiye su basmasını ve farklı rastgele tohumlar altındaki çarpışmaları değerlendirin. | Benchmark |
| [Bambu ormanı ve panda dioraması](#case-39) | Model Karşılaştırması | Sisi, arazi eğimini ve nesnelerin görünürlüğünü karşılaştırmak için aynı istemi kullanın. | Evaluation |
| [Bir Japon köyünde kiraz çiçekleri](#case-40) | Model Karşılaştırması | Aynı izometrik kompozisyonun iki yorumunu karşılaştırın. | Evaluation |
| [Pelikan, Opus 5.5 ile karşılaştırıldığında bisiklete biniyor](#case-41) | Model Karşılaştırması | Her ikisi de aynı istemi aldığında iki modelin üretim maliyetini takip edin. | Evaluation |
| [Konsept otomobil modelleme mücadelesi](#case-42) | Model Karşılaştırması | Atmosferi ve dünya inşasını aynı özet altında karşılaştırın. | Evaluation |
| [HungerG ve GLM aynı komutta](#case-43) | Model Karşılaştırması | Geçen süreyi ve her modelin sunduğu en yüksek akıl yürütme ayarında tüketilen jeton sayısını karşılaştırın. | Evaluation |
| [Winterlicht Noel dioraması](#case-44) | Model Karşılaştırması | Görselleri karşılaştırırken takip düzeltmelerini ve gecikmeyi göz önünde bulundurun. | Evaluation |
| [Roketle çalışan Tesla SVG](#case-45) | Model Karşılaştırması | Alan derinliğini, roket egzozunu ve kompozisyonu karşılaştırın. | Evaluation |
| [Aynı istemle su işleme karşılaştırması](#case-46) | Model Karşılaştırması | Tek bir istekten kaynaklanan malzemeleri ve su yüzeylerindeki yansımaları karşılaştırın. | Evaluation |
| [Pelikan dört GLM versiyonunda bisiklet sürüyor](#case-47) | Model Karşılaştırması | Sürümler arasındaki değişiklikleri tespit etmek için aynı çizim zorluğunu kullanın. | Evaluation |
| [ZCode'te oluşturulan çizimlerden oluşan bir koleksiyon](#case-48) | Model Karşılaştırması | Geçen süreyi ve jeton kullanımını takip ederken farklı nesnelerin çizimlerini karşılaştırın. | Evaluation |
| [Voxel kedisi bardağı deviriyor](#case-49) | Model Karşılaştırması | Model nesilleri boyunca aynı sahneyi kullanarak hareketi değerlendirin. | Evaluation |
| [İki modelde oyun oynanabilirliği](#case-50) | Model Karşılaştırması | Oyunun her sürümünü oynayın, nesnelerin nasıl davrandığını test edin ve her bir yapının oluşturulmasının ne kadar sürdüğünü karşılaştırın. | Evaluation |
| [Zindan oyunu prototipleri](#case-51) | Model Karşılaştırması | Aynı zindan konseptindeki iki modeli karşılaştırın. | Evaluation |
| [Ayçiçeğindeki arı](#case-52) | Model Karşılaştırması | Küçük bir doğa sahnesindeki iki model çıktısını karşılaştırın. | Evaluation |
| [Tiger Reef voksel sahnesi](#case-53) | Model Karşılaştırması | Voksel ayrıntısını geometrik doğrulukla dengeleyin. | Evaluation |
| [Kırık bir akvaryumun simülasyonu](#case-54) | Model Karşılaştırması | Simüle edilen hareketleri karşılaştırmadan önce oluşturulan her simülasyon sayfasının açıldığını doğrulayın. | Limit |
| [Minyatür fütüristik yarış oyunu prototipleri](#case-55) | Model Karşılaştırması | İki modelin küçük bir yarış oyununu nasıl sahnelediğini karşılaştırın. | Evaluation |
| [Kiraz çiçeği basketbol sahası](#case-56) | Model Karşılaştırması | Resimli bir gece manzarasını karşılaştırın ve yapım süresini kaydedin. | Evaluation |
| [Üç modelle canlandırılan bisiklete binen pelikan](#case-57) | Model Karşılaştırması | Üç modelin animasyonlu çıktılarını tek bir brifingde karşılaştırın. | Evaluation |
| [GLM ve DeepSeek ön uç karşılaştırması](#case-58) | Model Karşılaştırması | Yeni bir modeli yerleşik bir ön uç temel çizgisiyle karşılaştırın. | Evaluation |
| [Tek bir HTML dosyasında bisiklete binen bir tavus kuşu](#case-59) | Model Karşılaştırması | Tüy ayrıntılarını, bisiklet geometrisini ve görsel kompozisyonu karşılaştırın. | Evaluation |
| [Frogger oyunu iki GLM versiyonunda](#case-60) | Model Karşılaştırması | Aynı oyun isteminden üretilen karakter spritelarını ve animasyonlarını karşılaştırın. | Evaluation |
| [Karlı köy Gaussian Splat ile oluşturuldu](#case-61) | Model Karşılaştırması | Aynı karla kaplı köyün görsel işleyişini karşılaştırın. | Evaluation |
| [ZCode'teki yağmurlu market](#case-62) | Model Karşılaştırması | Farklı ayarlar altında ıslak yüzey yansımalarını ve ışıklandırmayı karşılaştırın. | Evaluation |
| [Yüzen ada ve tek bir istekten elde edilen su](#case-63) | Model Karşılaştırması | Modellerin yapıyı tamamlayıp tamamlamadığını ve bir talep verildiğinde suyu doğal olarak bağlayıp bağlamadığını karşılaştırın. | Evaluation |
| [Dört modelde 3D sahne kalitesi](#case-64) | Model Karşılaştırması | Oluşturulan sahneleri, her modelin kullandığı muhakeme ayarlarıyla birlikte değerlendirin. | Evaluation |
| [Cam mekanik tavus kuşu animasyonu](#case-65) | Model Karşılaştırması | Aynı SVG görevinde malzeme oluşturma ve çalışma süresini karşılaştırın. | Evaluation |
| [İki GLM versiyonuyla canlandırılan ay yürüyüşü dansı](#case-66) | Model Karşılaştırması | Görev ayarlarını aynı tutarken geçen süreyi ve üretim maliyetini karşılaştırın. | Evaluation |
| [Pelikan, Gemini ile karşılaştırıldığında ZCode'te bisiklete biniyor](#case-67) | Model Karşılaştırması | Çevresel kompozisyonu karakter ve bisiklet detaylarıyla karşılaştırın. | Evaluation |
| [GLM-5.3 ve 5.4'te bisiklete binen bir pelikan](#case-68) | Model Karşılaştırması | İki sürümün aynı görsel teste nasıl yaklaştığını görün. | Evaluation |
| [Katedral, çift sarmal kütüphane ve türbin](#case-69) | Model Karşılaştırması | Geometriyi mimari ve mekanik konular arasında karşılaştırın. | Evaluation |
| [Limon ağacının altında SVG piyano animasyonu](#case-70) | Model Karşılaştırması | Düz çizimi ve boyutsal sahnelemeyi tek bir özette karşılaştırın. | Evaluation |
| [Bisiklete binen Avustralyalı bir kangurunun SVG'si](#case-71) | Model Karşılaştırması | Bisiklete binen bir karakterin animasyonunda iki GLM modeli versiyonunu karşılaştırın. | Evaluation |
| [Ay rüzgar türbini animasyonu](#case-72) | Model Karşılaştırması | Oluşturulan bir tasarımın fiziksel öncüllerine hitap edip etmediğini kontrol edin. | Evaluation |
| [Kapalı yarış pisti karşılaştırması](#case-73) | Model Karşılaştırması | Parkur düzenini, çevre aydınlatmasını ve sahne kompozisyonunu karşılaştırın. | Evaluation |
| [Geceleri parlayan mantarlar](#case-74) | Model Karşılaştırması | Aynı istemi kullanarak bir gece sahnesindeki iki modeli karşılaştırın. | Evaluation |
| [Başarısız bir taban çizgisine sahip üç modelli sahne](#case-75) | Model Karşılaştırması | Görünür karşılaştırmaların yanı sıra kullanılabilir bir sonuç üretmeyen belge modeli çalıştırmaları. | Evaluation |
| [Deniz uçağı oluşturma karşılaştırması](#case-76) | Model Karşılaştırması | Oluşturulan sahnelerdeki suyu, uçak formunu ve çerçeveyi karşılaştırın. | Evaluation |
| [Terminal-Bench 4.0 model karşılaştırması](#case-78) | Model Karşılaştırması | Farklı model nesillerinin terminal görevlerinde aldığı puanları karşılaştırın. | Benchmark |
| [Üç görevde KernelBench-CUDA optimizasyonu](#case-79) | Model Karşılaştırması | Doğruluğu ve optimizasyonun zaman içinde nasıl ilerlediğini karşılaştırın. | Benchmark |
| [KernelBench-Mega optimizasyon yörüngesi](#case-80) | Model Karşılaştırması | İlk puanlı sonuca kadar geçen süreyi ve nihai hızlanmayı karşılaştırın. | Benchmark |
| [Karlı sera dioramalarının karşılaştırması](#case-81) | Model Karşılaştırması | Aynı 3B görevde sahne ayrıntılarını ve çıktı token sayılarını karşılaştır. | Evaluation |
| [İki modelle piksel sanatı dioraması](#case-83) | Model Karşılaştırması | Aynı 3B görevde sahne düzenini ve kontrolleri karşılaştır. | Evaluation |
| [Dört modelle fabrika simülasyonu testi](#case-84) | Model Karşılaştırması | Çevrimdışı bir HTML simülasyonunda iş çizelgelemesini ve robot koordinasyonunu değerlendir. | Benchmark |
| [Yamaçtaki tapınağın piksel sanatı karşılaştırması](#case-85) | Model Karşılaştırması | Aynı 3B görevde piksel sanatı ayrıntılarını ve gece aydınlatmasını karşılaştır. | Evaluation |
| [Ascend 910C üzerinde eğitim optimizasyonu testi](#case-86) | Model Karşılaştırması | Bir ajan eğitimi optimize ederken hızlanmayı ve modelin FLOPs kullanımını ölç. | Benchmark |
| [Qoder ile dağ yolunda drift](#case-88) | Model Karşılaştırması | Süreyi kaydedin, araç ve arazi ayrıntılarını inceleyin. | Evaluation |
| [Bilye ve dominoyla zincirleme tepki](#case-89) | Model Karşılaştırması | Hareketi değerlendirirken yer çekimini ve çarpışmaları kontrol edin. | Evaluation |
| [Açık dünya yelken kanat oyunu](#case-90) | Model Karşılaştırması | Her iki sürümde uçuş denetimlerini ve keşfi deneyin. | Evaluation |
| [Adalı lagün dioramaları](#case-91) | Model Karşılaştırması | İstenen arazi biçimini ve çıktı token sayısını kontrol edin. | Evaluation |
| [İki GLM sürümüyle kayak oyunu](#case-92) | Model Karşılaştırması | Karakter çizimini ve tabelaların yönünü kontrol edin. | Evaluation |
| [Tek denemede 3B çita karşılaştırması](#case-93) | Model Karşılaştırması | Hareket sırasında gövdenin parçalarının bağlantısını kontrol edin. | Evaluation |
| [Three.js ile nehirde timsah sahnesi](#case-95) | Model Karşılaştırması | Sürüm karşılaştırmalarında ajan ortamını kaydedin. | Evaluation |
| [Code Arena WebDev puanları](#case-96) | Model Karşılaştırması | Sürümleri aynı sıralama anındaki verilerle karşılaştırın. | Benchmark |

| Bölüm | Amaç |
| --- | --- |
| [İlgili Depolar](#related-repositories) | Resmi ZCode kaynak deposunu bulun |
| [Hızlı Başlangıç](#quick-start) | GLM-5.4 ile çalışmak için resmi aracı açın |
| [Teşekkür](#acknowledge) | Kredi bulun ve düzeltme isteyin |

## 🎨 3B, Animasyon ve Video

<a id="case-1"></a>
### Örnek 1: [Gündüz-gece kontrollerine sahip çam kabini](https://x.com/ItsmeAjayKV/status/2125615300825796878) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Etkileşimli aydınlatma ve hava durumuyla küçük bir sahne oluşturun.**

Yazar, kabinli bir izometrik çam ormanını tek seferlik gösteriyor ve kabinin küçük göründüğünü belirtiyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.webp" width="520" alt="video 1 · Gündüz-gece kontrollerine sahip çam kabini"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-01-01-efba3dcfe096.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-2"></a>
### Örnek 2: [Avustralya taşra dioraması](https://x.com/ItsmeAjayKV/status/2125488015292383643) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Animasyonlu hayvanlar ve gün batımı aydınlatmasıyla bir manzaranın temel düzenini oluşturun.**

Sahnede zıplayan kangurular, devekuşu ve kuru bir dere yatağı görülüyor. Oluşturucu, model tarafından tüketilen token sayısını bildirir.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.webp" width="520" alt="video 1 · Avustralya taşra dioraması"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-02-01-539edddef7ec.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-3"></a>
### Örnek 3: [Blender ay görevi animasyonu](https://x.com/NFT_Chen/status/2125277324954505223) (yazan [@NFT_Chen](https://x.com/NFT_Chen))

**Kod odaklı bir animasyonun bir ay görevini nasıl gerçekleştirdiğini görün.**

Bir yeniden paylaşım, fırlatma, yanaşma, ay yürüyüşü ve gezici sahnelerini Blender'lı GLM-5.4'e atfediyor. Gönderim hesabı, paylaşılan görüntülerin kaynağıdır.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.webp" width="520" alt="video 1 · Blender ay görevi animasyonu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-03-01-4a8f8285d85d.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-4"></a>
### Örnek 4: [Bir ejderhanın bakış açısından uçan pagoda](https://x.com/ItsmeAjayKV/status/2125185061159137375) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Yönlendirilmiş bir kamera bakış açısı etrafında bir sahne oluşturun.**

Yazar, ZCode sahnesini paylaşıyor ve bunu oluşturmak için hiçbir harici aracın kullanılmadığını söylüyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.webp" width="520" alt="video 1 · Bir ejderhanın bakış açısından uçan pagoda"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-04-01-7de41dab7eb3.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-5"></a>
### Örnek 5: [Mekanik bir saatin 3 boyutlu modeli](https://x.com/ivanfioravanti/status/2125159992542335190) (yazan [@ivanfioravanti](https://x.com/ivanfioravanti))

**İkinci bir modeli test etmeden önce oluşturulan mekanik nesneyi inceleyin.**

Yaratıcı, GLM-5.4 saatini iki medya ekinden gösteriyor ve o sırada bir karşılaştırma çalışmasının sürdüğünü söylüyor.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.webp" width="520" alt="video 1 · Mekanik bir saatin 3 boyutlu modeli"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-01-d13434df7f97.mp4">Videoyu oynat</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-05-02-fcfdadcbcfd3.webp" width="520" alt="Kaynak resim 2 · Mekanik bir saatin 3 boyutlu modeli"></td></tr>
</table>

Type: Demo | Date: 2026-11-24

---

<a id="case-6"></a>
### Örnek 6: [Jakaranda ağacı olan bir evin etrafında gece gündüz](https://x.com/NFT_Chen/status/2125138973614088267) (yazan [@NFT_Chen](https://x.com/NFT_Chen))

**Bir sahnenin değişen ışık altında tutarlı kalıp kalmadığını kontrol edin.**

Görüntüler, aydınlatmanın gün ışığından akşama ve geceye doğru ilerlediği beyaz bir cephe ve jakaranda ağacını gösteriyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.webp" width="520" alt="video 1 · Jakaranda ağacı olan bir evin etrafında gece gündüz"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-06-01-6e622f35aad8.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-7"></a>
### Örnek 7: [Bitmemiş 3D roket fırlatma](https://x.com/heRiverYY/status/2125114693505400843) (yazan [@heRiverYY](https://x.com/heRiverYY))

**Karmaşık bir 3B oluşturma görevi için bir zaman sınırı belirleyin.**

Yazar yaklaşık 3 saat 12 dakika sonra durdu ve tamamlanmamış fırlatma sahnesinin ekran görüntülerini ve görüntülerini yayınladı.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.webp" width="520" alt="video 1 · Bitmemiş 3D roket fırlatma"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-01-3928fdff14c2.mp4">Videoyu oynat</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-02-ae4f04a44a46.webp" width="520" alt="Kaynak resim 2 · Bitmemiş 3D roket fırlatma"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-07-03-bd132f696e2b.webp" width="520" alt="Kaynak resim 3 · Bitmemiş 3D roket fırlatma"></td></tr>
</table>

Type: Limit | Date: 2026-11-24

---

<a id="case-8"></a>
### Örnek 8: [Yüzen voksel kuleleri](https://x.com/leo114119/status/2125016798190027262) (yazan [@leo114119](https://x.com/leo114119))

**Çok nesneli bir voksel sahnesindeki çeşitliliği inceleyin.**

Ortaya çıkan sahnede yedi yüzen bina ve kuşlar yer alıyor. Yaratıcı uzun nesil zamanına sesleniyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.webp" width="520" alt="video 1 · Yüzen voksel kuleleri"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-08-01-ee1aa5da825c.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-9"></a>
### Örnek 9: [Vuruşla senkronize parçacık animasyonu](https://x.com/cfenghub/status/2125011513195082204) (yazan [@cfenghub](https://x.com/cfenghub))

**Oluşturulan bir animasyonun performans hedefini karşılayıp karşılamadığını kontrol edin.**

Yazar, Three.js ve GLSL ile üç milyon senkronize parçacığı hedefledi ve kaydedilen demonun bir milyonla çalıştığını bildirdi.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.webp" width="520" alt="video 1 · Vuruşla senkronize parçacık animasyonu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-09-01-92408d05524d.mp4">Videoyu oynat</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-10"></a>
### Örnek 10: [Tel kafes geçişli deniz feneri](https://x.com/ItsmeAjayKV/status/2124978706586477050) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Oluşturulan bir Three.js sahnesinde izleyicilere aydınlatma kontrolleri ve tel çerçeve için bir geçiş olanağı sunun.**

İçerik oluşturucu, bir deniz feneri ve birden fazla aydınlatma ayarına sahip küçük bir evin yer aldığı tek çekimlik bir sahneyi paylaşıyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.webp" width="520" alt="video 1 · Tel kafes geçişli deniz feneri"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-10-01-f9128050c784.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-11"></a>
### Örnek 11: [Ham WebGL2'te foton izleme oluşturucusu](https://x.com/superalesha/status/2124930242972156027) (yazan [@superalesha](https://x.com/superalesha))

**Harici kütüphaneler olmadan bir grafik uygulaması isteyin.**

Yazar, GLM-5.4'in OpenCode'te sıfırdan iki ham WebGL2 sahnesi oluşturduğunu ve bunların görsel çıktılarını paylaştığını bildiriyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.webp" width="520" alt="video 1 · Ham WebGL2&#x27;te foton izleme oluşturucusu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-11-01-32ed762bfec1.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-12"></a>
### Örnek 12: [Uzaydan Dünya'ya uçuş](https://x.com/kepochnik/status/2124911437772669313) (yazan [@kepochnik](https://x.com/kepochnik))

**Sürekli olarak bir gezegene doğru hareket eden kameralı bir prototip oluşturun.**

İçerik oluşturucu, ortaya çıkan uçuşu yayınlar ve 44 dakikalık bir koşuyu bildirir.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.webp" width="520" alt="video 1 · Uzaydan Dünya&#x27;ya uçuş"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-12-01-a9c1e1a91847.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-13"></a>
### Örnek 13: [Rainy market demosu](https://x.com/dragono64v/status/2124819635828887944) (yazan [@dragono64v](https://x.com/dragono64v))

**Kısa bir şehir sahnesinde yağmuru, ışığı ve rengi inceleyin.**

Birkaç gönderi aynı demoyu paylaşıyor ve onu GLM-5.4'e atfediyor. Bir hesap, en yüksek muhakeme ayarıyla uzun bir nesil süresi rapor ediyor.

İlgili kaynak gönderileri · [@BilalGreyrat](https://x.com/BilalGreyrat/status/2124884777501172045), [@itsfazley](https://x.com/itsfazley/status/2124885765528453299)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.webp" width="520" alt="video 1 · Rainy market demosu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-13-01-5e900e08a36d.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-14"></a>
### Örnek 14: [Japonca seyahat açılır kitabı](https://x.com/ivanfioravanti/status/2124884426072916153) (yazan [@ivanfioravanti](https://x.com/ivanfioravanti))

**Sayfa çevirme hareketini kağıttan bir dioramaya dönüştürün.**

İçerik oluşturucu, Japonya'da seyahat etmeyle ilgili animasyonlu bir açılır kitap oluşturmak için mevcut en yüksek akıl yürütme ayarını kullandı.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.webp" width="520" alt="video 1 · Japonca seyahat açılır kitabı"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-14-01-65add0d8e274.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-15"></a>
### Örnek 15: [İnteraktif 3D kuş gözlemciliği](https://x.com/Mr_Salio/status/2124838731345453467) (yazan [@Mr_Salio](https://x.com/Mr_Salio))

**Matematiksel geometri ve gölgelendiricileri kullanarak yakın çekim 3 boyutlu bir yaban hayatı sahnesi oluşturun.**

Z.ai, çalışmayı 夜神不说话'e borçludur. Lansman demosu matematiksel geometri ve özel GLSL gölgelendiricileri kullanıyor ve bağlantılı X gönderileri gösteriyi paylaşıyor.

İlgili kaynak gönderileri · [@chetaslua](https://x.com/chetaslua/status/2124830505413829082), [@ai_for_success](https://x.com/ai_for_success/status/2124820522873786512)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.webp" width="520" alt="video 1 · İnteraktif 3D kuş gözlemciliği"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-01-75b7c837dfe5.mp4">Videoyu oynat</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.webp" width="520" alt="video 2 · İnteraktif 3D kuş gözlemciliği"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-02-4de684a50b11.mp4">Videoyu oynat</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.webp" width="520" alt="video 3 · İnteraktif 3D kuş gözlemciliği"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-15-03-0dfc6298346d.mp4">Videoyu oynat</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-16"></a>
### Örnek 16: [Sahil yolunda ASCII animasyonu](https://x.com/qwjcool/status/2124823187016020441) (yazan [@qwjcool](https://x.com/qwjcool))

**Uzun bir nesile başlamadan önce modelin bir yazım hatasını nasıl yorumladığını kontrol edin.**

İçerik oluşturucu, GLM-5.4'in altı saatten fazla bir süre sonra yalnızca bir araba içeren bir sahne oluşturduğunu ve geçen süreyi önceki bir Gemini çalışmasıyla karşılaştırdığını bildirdi.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.webp" width="520" alt="video 1 · Sahil yolunda ASCII animasyonu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-16-01-e4b290ea0836.mp4">Videoyu oynat</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-17"></a>
### Örnek 17: [Terra Cubus voksel gezegeni](https://x.com/niklaslenz_ai/status/2124813394129633627) (yazan [@niklaslenz_ai](https://x.com/niklaslenz_ai))

**Altı farklı ortamı tek bir etkileşimli sahneye sığdırın.**

İçerik oluşturucu, tek bir istemle altı kenarlı bir gezegen oluşturduğunu ve kamera kontrollerini ayrı ayrı ayarladığını bildiriyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.webp" width="520" alt="video 1 · Terra Cubus voksel gezegeni"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-17-01-117155010645.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-18"></a>
### Örnek 18: [Kale referans görüntüsünü yeniden deneme](https://x.com/nemumusitocha/status/2124803805342826658) (yazan [@nemumusitocha](https://x.com/nemumusitocha))

**Sonucu değerlendirmeden önce referans görüntünün okunduğunu doğrulayın.**

Yazar, görselin okunmadığını fark ettikten sonra görevi yeniden gerçekleştirdi. Her iki girişimi de gösteriyorlar ve kapının üzerinde kalan bir soruna işaret ediyorlar.

İlgili kaynak gönderileri · [@nemumusitocha](https://x.com/nemumusitocha/status/2124752890611040543)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.webp" width="520" alt="video 1 · Kale referans görüntüsünü yeniden deneme"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-01-7d1089afbdf2.mp4">Videoyu oynat</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-02-7e290f4805a6.webp" width="520" alt="Kaynak resim 2 · Kale referans görüntüsünü yeniden deneme"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-03-e8db5a779bda.webp" width="520" alt="Kaynak resim 3 · Kale referans görüntüsünü yeniden deneme"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-04-6b1f1c365372.webp" width="520" alt="Kaynak resim 4 · Kale referans görüntüsünü yeniden deneme"></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.webp" width="520" alt="video 5 · Kale referans görüntüsünü yeniden deneme"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-05-f569c9becb5e.mp4">Videoyu oynat</a></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-06-b6c89ea90bf4.webp" width="520" alt="Kaynak resim 6 · Kale referans görüntüsünü yeniden deneme"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-07-c3a371cdc197.webp" width="520" alt="Kaynak resim 7 · Kale referans görüntüsünü yeniden deneme"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-18-08-4ba7d5625ac5.webp" width="520" alt="Kaynak resim 8 · Kale referans görüntüsünü yeniden deneme"></td></tr>
</table>

Type: Limit | Date: 2026-11-23

---

<a id="case-19"></a>
### Örnek 19: [Grim Reaper gece vakti bir voksel sahnesinde sürüyor](https://x.com/ivanfioravanti/status/2124793951546691814) (yazan [@ivanfioravanti](https://x.com/ivanfioravanti))

**Ses ve hareketle stilize edilmiş bir voksel sahnesi oluşturun.**

Yaratıcı, sahnenin ay ışığı, uzun gölgeler, karakteri canlandırmak için eksiksiz bir kurulum ve bir film müziği içerdiğini söylüyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.webp" width="520" alt="video 1 · Grim Reaper gece vakti bir voksel sahnesinde sürüyor"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-19-01-190d039a2f69.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-20"></a>
### Örnek 20: [Tek dosyalı Li Nehri ve FPS prototipleri](https://x.com/Kmno4Z62942/status/2124760751843991771) (yazan [@Kmno4Z62942](https://x.com/Kmno4Z62942))

**Etkileşimli prototipleri paylaşılabilir HTML dosyaları olarak paketleyin.**

İçerik oluşturucu, bir Li River sahnesini ve birinci şahıs oyununu, format kısıtlaması olarak tek dosya HTML ile bir önizleme yapısında test ettiğini bildirdi.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-01-404783abaef7.webp" width="520" alt="Kaynak resim 1 · Tek dosyalı Li Nehri ve FPS prototipleri"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-02-bc2f2feee4b3.webp" width="520" alt="Kaynak resim 2 · Tek dosyalı Li Nehri ve FPS prototipleri"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-03-af66ca84178a.webp" width="520" alt="Kaynak resim 3 · Tek dosyalı Li Nehri ve FPS prototipleri"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-20-04-54aa8e842fd4.webp" width="520" alt="Kaynak resim 4 · Tek dosyalı Li Nehri ve FPS prototipleri"></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-21"></a>
### Örnek 21: [Tokyo caddesini dijital olarak yeniden yaratmak](https://x.com/RezAIT00/status/2124755397034578258) (yazan [@RezAIT00](https://x.com/RezAIT00))

**Bir şehir manzarasını düzen, ışıklandırma ve derinlik açısından inceleyin.**

İçerik oluşturucu, bir Tokyo caddesinin GLM-5.4 görüntülerini paylaşıyor ve kaynak gönderide yapıyı tartışıyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.webp" width="520" alt="video 1 · Tokyo caddesini dijital olarak yeniden yaratmak"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-21-01-bb254e6a163f.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-22"></a>
### Örnek 22: [Paris caddesinin yeniden inşası](https://x.com/RezAIT00/status/2124754993353719994) (yazan [@RezAIT00](https://x.com/RezAIT00))

**Oluşturulan şehir manzarasının amaçlanan şehir olarak tanınabilir olup olmadığını kontrol edin.**

İçerik oluşturucu, GLM-5.4 ile oluşturulan Paris sahnesinin görüntülerini yayınlıyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.webp" width="520" alt="video 1 · Paris caddesinin yeniden inşası"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-22-01-1e54118ba66d.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-23"></a>
### Örnek 23: [Hello! Hello! için müzik videosu animasyonu](https://x.com/mikeluan123/status/2124727805409980521) (yazan [@mikeluan123](https://x.com/mikeluan123))

**Görselleri ve müziği bir video iş akışının ayrı parçaları olarak düzenleyin.**

Mike Luan, prodüksiyonda GLM-5.4'i kullandı, görselleri HTML ve Canvas ile oluşturdu ve film müziği için ayrı bir müzik oluşturma modeli kullandı.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.webp" width="520" alt="video 1 · Hello! Hello! için müzik videosu animasyonu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-23-01-733d572bb4e4.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-24"></a>
### Örnek 24: [Kar sahnesi oluşturma hatası](https://x.com/loktar00/status/2124765267066491329) (yazan [@loktar00](https://x.com/loktar00))

**Takip mesajları göndermenin modelin ilk denemesinde hatayı çözüp çözmediğini kontrol edin.**

Yazar bir ilk deneme hatasını paylaşıyor ve sonraki girişimlerini anlatıyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.webp" width="520" alt="video 1 · Kar sahnesi oluşturma hatası"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-24-01-d9c3b0d3fd9e.mp4">Videoyu oynat</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-77"></a>
### Örnek 77: [Kırmızı torii kapılarının sıralandığı dağ tapınağı](https://x.com/ItsmeAjayKV/status/2125926039800943087) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Tek bir komutla etkileşimli bir tırmanışın prototipini yapın.**

Yazar, GLM-5.4 modelinin sahneyi tek bir istemle, görsel girdi, ajan çalışma ortamı veya araç çağrısı kullanmadan ürettiğini belirtiyor. Videoda kırmızı torii kapıları dağın tepesindeki tapınağa kadar uzanıyor. Yazar ayrıca tırmanış animasyonu ve ses efektleri üretildiğini bildiriyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.jpg" width="520" alt="video 1 · Kırmızı torii kapılarının sıralandığı dağ tapınağı"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-77-01-6b0d4ad6be86.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-26

---

<a id="case-82"></a>
### Örnek 82: [Blender ile cam klavye projesi](https://x.com/dragono64v/status/2126722064455451050) (yazan [@dragono64v](https://x.com/dragono64v))

**Karmaşık bir 3B projeyi modeli kullanan bir ajan ekibiyle planla.**

İçerik üreticisine göre GLM-5.4 projeyi planladı, işleri diğer GLM-5.4 ajanlarına dağıttı ve klavyenin bir bölümünü Blender’da modelledi. Üretici, video render süresi dahil sürecin 18 saat 31 dakika sürdüğünü ve 530 milyon token kullanıldığını belirtti.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.jpg" width="520" alt="video 1 · Blender ile cam klavye projesi"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-82-01-aca5ac2abb41.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-28

---

<a id="case-87"></a>
### Örnek 87: [Kil görünümlü kıyı dioraması](https://x.com/ItsmeAjayKV/status/2127603348488822803) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Tek seferlik 3B üretimde kare kare animasyon görünümünü deneyin.**

Üretici, görsel girdi, araç çağrısı veya ajan ortamı olmadan GLM-5.4 ile 87.861 token kullandığını bildirdi.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.jpg" width="520" alt="video 1 · Kil görünümlü kıyı dioraması"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-87-01-413935757f34.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-12-01

---

<a id="case-94"></a>
### Örnek 94: [Voksel pagoda bahçesi](https://x.com/notjazii/status/2128071462351479277) (yazan [@notjazii](https://x.com/notjazii))

**Uzun bir üretimden sonra sahnenin ayrıntılarını inceleyin.**

Üretici GLM-5.4 ile bahçenin yaklaşık 90 dakika sürdüğünü ve sonucun istenen tasarıma ulaşmadığını belirtti.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.jpg" width="520" alt="video 1 · Voksel pagoda bahçesi"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-94-01-1133ec01ce51.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-12-02

---

## 🚲 Bisiklet Testleri

<a id="case-25"></a>
### Örnek 25: [Hızlı bir pelikan bisiklet testi](https://x.com/kiteciyuan48037/status/2125475044331839732) (yazan [@kiteciyuan48037](https://x.com/kiteciyuan48037))

**İlk sonucu incelemek için küçük bir görsel görev kullanın.**

Yazar, ekran görüntüsünün GLM-5.4 pelikan testi olduğunu belirtiyor.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-25-01-e41f81c4dac1.webp" width="520" alt="Kaynak resim 1 · Hızlı bir pelikan bisiklet testi">

Type: Demo | Date: 2026-11-25

---

<a id="case-26"></a>
### Örnek 26: [Pelikan animasyonunda geriye doğru pedal çevirmek](https://x.com/j4kcdq/status/2124777153984381252) (yazan [@j4kcdq](https://x.com/j4kcdq))

**Bir animasyonda döngüsel hareketin yönünü inceleyin.**

Yazar, normalde tanınabilecek bir bisiklet sahnesinde bacakların geriye doğru pedal çevirdiğine dikkat çekiyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.webp" width="520" alt="video 1 · Pelikan animasyonunda geriye doğru pedal çevirmek"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-26-01-2784abe989f4.mp4">Videoyu oynat</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-27"></a>
### Örnek 27: [Pelikan dört tekrardan sonra bisiklete biniyor](https://x.com/xiangning0/status/2124763740713435563) (yazan [@xiangning0](https://x.com/xiangning0))

**Tekrarlanan üretimin teslimat süresini nasıl etkilediğini izleyin.**

Yazar, modelin dört versiyon boyunca yinelendiğini ve son animasyona geri dönmesinin bir saatten fazla sürdüğünü bildirdi.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.webp" width="520" alt="video 1 · Pelikan dört tekrardan sonra bisiklete biniyor"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-27-01-ab9dfe177dba.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-28"></a>
### Örnek 28: [Pelikan bisikletle kuzeydoğu Çin'den Antarktika'ya gidiyor](https://x.com/NFT_Chen/status/2124740212744192088) (yazan [@NFT_Chen](https://x.com/NFT_Chen))

**Karakter bir rota boyunca ilerledikçe çeşitli kullanıcı arayüzü göstergelerini birlikte güncelleyin.**

Yaratıcı, sahneler değiştikçe mesafeyi, sıcaklığı, rota haritasını ve ilerleme çubuğunu güncelleyen etkileşimli bir sayfa gösterir.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.webp" width="520" alt="video 1 · Pelikan bisikletle kuzeydoğu Çin&#x27;den Antarktika&#x27;ya gidiyor"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-28-01-c5c9f514532b.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-23

---

## 🎮 Oyun Prototipleri

<a id="case-29"></a>
### Örnek 29: [Brickworld oyun prototipi](https://x.com/louszbd/status/2124763783805694457) (yazan [@louszbd](https://x.com/louszbd))

**Net bir bitiş çizgisine sahip kısa bir oyun oluşturun.**

Yaratıcı, oyuncu roket fırlatma rampasına ulaştığında sona eren bir oyunu anlatıyor. Videoda harita, noktalar ve hedefler gösterilmektedir.

İlgili kaynak gönderileri · [@testingcatalog](https://x.com/testingcatalog/status/2124825630852194638), [@karanC_12](https://x.com/karanC_12/status/2124772516401168823)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.webp" width="520" alt="video 1 · Brickworld oyun prototipi"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-01-ab67998becb8.mp4">Videoyu oynat</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.webp" width="520" alt="video 2 · Brickworld oyun prototipi"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-29-02-69875825f36f.mp4">Videoyu oynat</a></td></tr>
</table>

Type: Demo | Date: 2026-11-23

---

<a id="case-30"></a>
### Örnek 30: [Bowling korku oyunu](https://x.com/bijanbowen/status/2125460689015980038) (yazan [@bijanbowen](https://x.com/bijanbowen))

**Blender ve Godot ile bir oyunun prototipini yapın.**

Yaratıcı, her iki aracı da adlandırıyor ve GLM-5.4 destekli yapıdaki oynanış görüntülerini paylaşıyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.webp" width="520" alt="video 1 · Bowling korku oyunu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-30-01-8f0645635d63.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-25

---

<a id="case-31"></a>
### Örnek 31: [Kurye binicisi oyun prototipi](https://x.com/loktar00/status/2125102425824710670) (yazan [@loktar00](https://x.com/loktar00))

**Oyun sırasında kamera bakış açısındaki değişiklikleri deneyin.**

Oyunun yaratıcısı beklenmedik bir perspektif değişikliğine dikkat çekiyor ve bunu çalışan prototipte gösteriyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.webp" width="520" alt="video 1 · Kurye binicisi oyun prototipi"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-31-01-c1d3eedab9bb.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-32"></a>
### Örnek 32: [Kodla oluşturulan aslan dansı oyunu](https://x.com/leo114119/status/2125022416787415452) (yazan [@leo114119](https://x.com/leo114119))

**Kodla oluşturulan görseller ve seslerle bir 3D oyun oluşturun.**

Yazar, önceden var olan görüntü veya ses dosyaları olmadan sahneyi, karakter hareketini ve perküsyonu oluşturduğunu ve oyunu 1 MB'ın altında tuttuğunu belirtiyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.webp" width="520" alt="video 1 · Kodla oluşturulan aslan dansı oyunu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-32-01-861fb0a896a0.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-24

---

<a id="case-33"></a>
### Örnek 33: [Şafakta patika koşusu video oyunu](https://x.com/izag82161/status/2124926484565647535) (yazan [@izag82161](https://x.com/izag82161))

**Bir arazi koşusu oyununun görünüşünü ve hareketini prototipleyin.**

Yaratıcı, gün doğumunda bir dağ sırtı üzerinde patika koşusu yapan bir prototipin video görüntülerini yayınlıyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.webp" width="520" alt="video 1 · Şafakta patika koşusu video oyunu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-33-01-02d83350d183.mp4">Videoyu oynat</a>

Type: Demo | Date: 2026-11-23

---

<a id="case-34"></a>
### Örnek 34: [Bitmemiş voksel korumalı alan prototipi](https://x.com/RezAIT00/status/2124891677362200902) (yazan [@RezAIT00](https://x.com/RezAIT00))

**Bir derleme erken durdurulduğunda ara görüntüleri inceleyin.**

İçerik oluşturucu, korumalı alan projesini tamamlanmadan durdurduğunu söylüyor ve yapının halihazırda görüntüleyebildiği şeyleri paylaşıyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.webp" width="520" alt="video 1 · Bitmemiş voksel korumalı alan prototipi"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-34-01-833042aab3bf.mp4">Videoyu oynat</a>

Type: Limit | Date: 2026-11-23

---

## 📚 İş ve Araştırma

<a id="case-35"></a>
### Örnek 35: [Araştırma makalelerini açıklayan iki dakikalık videolar](https://x.com/askalphaxiv/status/2124901790193967187) (yazan [@askalphaxiv](https://x.com/askalphaxiv))

**Bir araştırma makalesini kısa, açıklayıcı bir videoyla özetleyin.**

alphaXiv, kağıttan videoya iş akışını gösteriyor ve trend olan makalelere yönelik videoların ana sayfasında görüntülenebileceğini söylüyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.webp" width="520" alt="video 1 · Araştırma makalelerini açıklayan iki dakikalık videolar"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-35-01-f93d2a0a5410.mp4">Videoyu oynat</a>

Type: Integration | Date: 2026-11-23

---

## ⚖️ Model Karşılaştırması

<a id="case-36"></a>
### Örnek 36: [Noel parkı buz pateni pisti](https://x.com/ItsmeAjayKV/status/2125745097430216940) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Modellerin tek bir istekten yoğun izometrik sahneleri nasıl oluşturduğunu karşılaştırın.**

Yazar aynı istemi GLM-5.4 ve DeepSeek'te çalıştırdı ve patencinin hareketini, sahne ölçeğini ve jeton kullanımını karşılaştırdı.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.webp" width="520" alt="video 1 · Noel parkı buz pateni pisti"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-36-01-87253278765d.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-37"></a>
### Örnek 37: [3D modelleme kalitesi ve çalışma süresi](https://x.com/gmi_cloud/status/2125744736598409255) (yazan [@gmi_cloud](https://x.com/gmi_cloud))

**Görsel kaliteyi ve geçen süreyi birlikte karşılaştırın.**

GMI Cloud, Kimi K3.1 ile birlikte GLM-5.4'i de sunuyor ve bu testte GLM çalışmasının yaklaşık on kat daha uzun sürdüğünü bildiriyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.webp" width="520" alt="video 1 · 3D modelleme kalitesi ve çalışma süresi"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-37-01-a33e41ee9a5a.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-26

---

<a id="case-38"></a>
### Örnek 38: [Kargo gemisi alabora olma simülasyonu](https://x.com/AlicanKiraz0/status/2125643741616861346) (yazan [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**Dalgaları, gemiye su basmasını ve farklı rastgele tohumlar altındaki çarpışmaları değerlendirin.**

Yazar, statik ve dinamik denemelerde dört rastgele tohum kullanarak gemi fiziği görevinin GLM-5.4 ve DeepSeek uygulamalarını karşılaştırdı.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.webp" width="520" alt="video 1 · Kargo gemisi alabora olma simülasyonu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-38-01-635c4f48996b.mp4">Videoyu oynat</a>

Type: Benchmark | Date: 2026-11-25

---

<a id="case-39"></a>
### Örnek 39: [Bambu ormanı ve panda dioraması](https://x.com/ItsmeAjayKV/status/2125544058680651964) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Sisi, arazi eğimini ve nesnelerin görünürlüğünü karşılaştırmak için aynı istemi kullanın.**

Aynı görev GLM-5.4 ve DeepSeek'te de çalıştırıldı. İçerik oluşturucu araziyi, sisi, panda görünürlüğünü ve sahne yoğunluğunu tartışıyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.webp" width="520" alt="video 1 · Bambu ormanı ve panda dioraması"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-39-01-e8cecc8ddc07.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-40"></a>
### Örnek 40: [Bir Japon köyünde kiraz çiçekleri](https://x.com/ItsmeAjayKV/status/2125433632076837024) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Aynı izometrik kompozisyonun iki yorumunu karşılaştırın.**

Yazar, GLM-5.4 ve DeepSeek'ten bir dağ köyü inşa etmelerini istedi ve kompozisyon ve modellemedeki farklılıkları vurguladı.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.webp" width="520" alt="video 1 · Bir Japon köyünde kiraz çiçekleri"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-40-01-88e0b7515943.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-41"></a>
### Örnek 41: [Pelikan, Opus 5.5 ile karşılaştırıldığında bisiklete biniyor](https://x.com/filicroval/status/2125300216257749281) (yazan [@filicroval](https://x.com/filicroval))

**Her ikisi de aynı istemi aldığında iki modelin üretim maliyetini takip edin.**

Yazar, her iki model için de aynı istemin kullanıldığını ve GLM çalıştırması için daha düşük maliyet bildirdiğini söylüyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.webp" width="520" alt="video 1 · Pelikan, Opus 5.5 ile karşılaştırıldığında bisiklete biniyor"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-41-01-d1c88d2efc2d.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-42"></a>
### Örnek 42: [Konsept otomobil modelleme mücadelesi](https://x.com/sfxnz/status/2125239988623200754) (yazan [@sfxnz](https://x.com/sfxnz))

**Atmosferi ve dünya inşasını aynı özet altında karşılaştırın.**

Yazar, GLM-5.4 ve DeepSeek için aynı istemi kendi donanımlarında ve ortaya çıkan sahnelere ilişkin yorumlarında kullandı.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.webp" width="520" alt="video 1 · Konsept otomobil modelleme mücadelesi"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-42-01-f0b18266d074.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-43"></a>
### Örnek 43: [HungerG ve GLM aynı komutta](https://x.com/notjazii/status/2125209375782601108) (yazan [@notjazii](https://x.com/notjazii))

**Geçen süreyi ve her modelin sunduğu en yüksek akıl yürütme ayarında tüketilen jeton sayısını karşılaştırın.**

Yazar, paylaşılan bir bilgi istemi kullanarak rapor verir ve kendi kurulumu altında farklı çalışma zamanlarını ve belirteç tüketimini kaydeder.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.webp" width="520" alt="video 1 · HungerG ve GLM aynı komutta"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-43-01-a6f9ae258380.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-44"></a>
### Örnek 44: [Winterlicht Noel dioraması](https://x.com/ivanfioravanti/status/2124937274148499896) (yazan [@ivanfioravanti](https://x.com/ivanfioravanti))

**Görselleri karşılaştırırken takip düzeltmelerini ve gecikmeyi göz önünde bulundurun.**

Yaratıcı, hem GLM-5.4 hem de Gemini 4 Neon sürümlerini yayınladı ve farklı çalışma zamanlarını ve GLM iş akışında takip düzeltmelerine ihtiyaç duyulduğunu bildirdi.

İlgili kaynak gönderileri · [@ivanfioravanti](https://x.com/ivanfioravanti/status/2125171316151951692)

<table>
<tr><td valign="top"><strong>GLM-5.4</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.webp" width="520" alt="video 1 · Winterlicht Noel dioraması"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-01-d982da17201d.mp4">Videoyu oynat</a></td><td valign="top"><strong>Gemini 4 Neon</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.webp" width="520" alt="video 2 · Winterlicht Noel dioraması"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-44-02-306c83d506f5.mp4">Videoyu oynat</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-45"></a>
### Örnek 45: [Roketle çalışan Tesla SVG](https://x.com/leo114119/status/2125039198117749127) (yazan [@leo114119](https://x.com/leo114119))

**Alan derinliğini, roket egzozunu ve kompozisyonu karşılaştırın.**

Yan yana SVG testi, GLM-5.4 ve Gemini 4 Neon'teki derinlik işleme ve aydınlatmayı karşılaştırıyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.webp" width="520" alt="video 1 · Roketle çalışan Tesla SVG"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-45-01-12a7a9475acf.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-46"></a>
### Örnek 46: [Aynı istemle su işleme karşılaştırması](https://x.com/ItsmeAjayKV/status/2125019064225468475) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Tek bir istekten kaynaklanan malzemeleri ve su yüzeylerindeki yansımaları karşılaştırın.**

İçerik oluşturucu, GLM-5.4 ve DeepSeek'in alet çağırmadan aynı istemi kullandığını ve suyla nasıl başa çıktıklarını karşılaştırdığını söylüyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.webp" width="520" alt="video 1 · Aynı istemle su işleme karşılaştırması"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-46-01-4bfe9ee73b62.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-47"></a>
### Örnek 47: [Pelikan dört GLM versiyonunda bisiklet sürüyor](https://x.com/simonw/status/2125017693917155424) (yazan [@simonw](https://x.com/simonw))

**Sürümler arasındaki değişiklikleri tespit etmek için aynı çizim zorluğunu kullanın.**

Simon Willison, 5.1 ile 5.4 arasındaki sürümleri karşılaştırıyor ve 5.2 ile 5.3 arasındaki görsel stil değişimini vurguluyor.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-47-01-96266cfde9b0.webp" width="520" alt="Kaynak resim 1 · Pelikan dört GLM versiyonunda bisiklet sürüyor">

Type: Evaluation | Date: 2026-11-24

---

<a id="case-48"></a>
### Örnek 48: [ZCode'te oluşturulan çizimlerden oluşan bir koleksiyon](https://x.com/leo114119/status/2125007234971164783) (yazan [@leo114119](https://x.com/leo114119))

**Geçen süreyi ve jeton kullanımını takip ederken farklı nesnelerin çizimlerini karşılaştırın.**

Gönderi, GLM-5.4 ve Gemini 4 Neon için ekran görüntüleri içeriyor ve ZCode çalışmasının zamanını ve token kullanımını kaydediyor.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-01-8714a6340e24.webp" width="520" alt="Kaynak resim 1 · ZCode&#x27;te oluşturulan çizimlerden oluşan bir koleksiyon"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-48-02-31db5ae02082.webp" width="520" alt="Kaynak resim 2 · ZCode&#x27;te oluşturulan çizimlerden oluşan bir koleksiyon"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-49"></a>
### Örnek 49: [Voxel kedisi bardağı deviriyor](https://x.com/filicroval/status/2124968635122721202) (yazan [@filicroval](https://x.com/filicroval))

**Model nesilleri boyunca aynı sahneyi kullanarak hareketi değerlendirin.**

Yazar kedi animasyonunu GLM-5.4 ile oluşturdu ve aynı istemi GLM-5.3 üzerinde çalıştırdı.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.webp" width="520" alt="video 1 · Voxel kedisi bardağı deviriyor"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-49-01-0e32355442a4.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-50"></a>
### Örnek 50: [İki modelde oyun oynanabilirliği](https://x.com/JustinGorya/status/2124968064529662244) (yazan [@JustinGorya](https://x.com/JustinGorya))

**Oyunun her sürümünü oynayın, nesnelerin nasıl davrandığını test edin ve her bir yapının oluşturulmasının ne kadar sürdüğünü karşılaştırın.**

Test cihazı her iki yapıdaki hataları ve etkileşimli davranışları açıklar. Gemini 4 Neon, Devin'te çalışıyordu, dolayısıyla araçlar farklıydı.

Derleme sırasında yazarın X profili onları bir Devin Yapay Zeka ve Biliş elçisi olarak tanımlıyordu.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.webp" width="520" alt="video 1 · İki modelde oyun oynanabilirliği"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-50-01-548371b8f32b.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-51"></a>
### Örnek 51: [Zindan oyunu prototipleri](https://x.com/loktar00/status/2124956400304398741) (yazan [@loktar00](https://x.com/loktar00))

**Aynı zindan konseptindeki iki modeli karşılaştırın.**

Oluşturucu, GLM-5.4 ve DeepSeek Flash'ten çalışan örnekleri paylaşır ve zindan isteminin nerede paylaşıldığını tanımlar.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.webp" width="520" alt="video 1 · Zindan oyunu prototipleri"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-51-01-4f158cb558eb.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-52"></a>
### Örnek 52: [Ayçiçeğindeki arı](https://x.com/loktar00/status/2124931575372509439) (yazan [@loktar00](https://x.com/loktar00))

**Küçük bir doğa sahnesindeki iki model çıktısını karşılaştırın.**

İçerik oluşturucu, arı ve ayçiçeği görevi için GLM-5.4 ve DeepSeek'ten sonuçları yan yana yayınlıyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.webp" width="520" alt="video 1 · Ayçiçeğindeki arı"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-52-01-b84a3d8b7c9b.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-53"></a>
### Örnek 53: [Tiger Reef voksel sahnesi](https://x.com/ivanfioravanti/status/2124919049008112119) (yazan [@ivanfioravanti](https://x.com/ivanfioravanti))

**Voksel ayrıntısını geometrik doğrulukla dengeleyin.**

İçerik oluşturucu, GLM-5.4'i DeepSeek ile karşılaştırıyor ve GLM sonucundaki bazı geometri hatalarının yanı sıra daha zengin ayrıntılar rapor ediyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.webp" width="520" alt="video 1 · Tiger Reef voksel sahnesi"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-53-01-eba920502eea.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-54"></a>
### Örnek 54: [Kırık bir akvaryumun simülasyonu](https://x.com/plotarmordev/status/2124896438295638375) (yazan [@plotarmordev](https://x.com/plotarmordev))

**Simüle edilen hareketleri karşılaştırmadan önce oluşturulan her simülasyon sayfasının açıldığını doğrulayın.**

Yazar, ilk GLM-5.4 sayfasının yüklenemediğini, Opus 5.5 sürümünün ise düşen su seviyesi gösterdiğini bildirdi.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.webp" width="520" alt="video 1 · Kırık bir akvaryumun simülasyonu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-54-01-ddc8567a99b4.mp4">Videoyu oynat</a>

Type: Limit | Date: 2026-11-23

---

<a id="case-55"></a>
### Örnek 55: [Minyatür fütüristik yarış oyunu prototipleri](https://x.com/loktar00/status/2124887319161590107) (yazan [@loktar00](https://x.com/loktar00))

**İki modelin küçük bir yarış oyununu nasıl sahnelediğini karşılaştırın.**

Yaratıcı, GLM-5.4 ve DeepSeek Flash versiyonlarını tek bir videoda yan yana sunuyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.webp" width="520" alt="video 1 · Minyatür fütüristik yarış oyunu prototipleri"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-55-01-8b5ba0e85dc8.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-56"></a>
### Örnek 56: [Kiraz çiçeği basketbol sahası](https://x.com/mhgd3250905/status/2124884267436228885) (yazan [@mhgd3250905](https://x.com/mhgd3250905))

**Resimli bir gece manzarasını karşılaştırın ve yapım süresini kaydedin.**

Yaratıcı, bu sokak basketbolu sahnesinin Gemini 4 Neon ile 11 dakika, GLM-5.4 ile ise yaklaşık 108 dakika sürdüğünü bildiriyor.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.webp" width="520" alt="video 1 · Kiraz çiçeği basketbol sahası"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-01-40737ae37033.mp4">Videoyu oynat</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.webp" width="520" alt="video 2 · Kiraz çiçeği basketbol sahası"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-56-02-3a0c8ca382e9.mp4">Videoyu oynat</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-57"></a>
### Örnek 57: [Üç modelle canlandırılan bisiklete binen pelikan](https://x.com/bebuu_ai/status/2124827231025537347) (yazan [@bebuu_ai](https://x.com/bebuu_ai))

**Üç modelin animasyonlu çıktılarını tek bir brifingde karşılaştırın.**

Yazar bisikletli pelikan mücadelesi için GPT-6.2 Astra, GLM-5.4 ve Gemini 4 Neon'ten elde edilen sonuçları gösteriyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.webp" width="520" alt="video 1 · Üç modelle canlandırılan bisiklete binen pelikan"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-57-01-ae9830f16e38.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-58"></a>
### Örnek 58: [GLM ve DeepSeek ön uç karşılaştırması](https://x.com/ItsmeAjayKV/status/2124801100918448547) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Yeni bir modeli yerleşik bir ön uç temel çizgisiyle karşılaştırın.**

İçerik oluşturucu, referans olarak normal DeepSeek modelini kullanıyor ve çıktıyı yan yana paylaşıyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.webp" width="520" alt="video 1 · GLM ve DeepSeek ön uç karşılaştırması"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-58-01-9cec371f2265.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-59"></a>
### Örnek 59: [Tek bir HTML dosyasında bisiklete binen bir tavus kuşu](https://x.com/SahilPanhotra/status/2124798575809077306) (yazan [@SahilPanhotra](https://x.com/SahilPanhotra))

**Tüy ayrıntılarını, bisiklet geometrisini ve görsel kompozisyonu karşılaştırın.**

İçerik oluşturucu, tek dosyalı bir SVG mücadelesi kullanıyor ve GLM-5.4 sonuçlarını ve yan yana değişkenleri, Opus 5.5 ile karşılaştırma da dahil olmak üzere paylaşıyor.

İlgili kaynak gönderileri · [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124781320182374732), [@SahilPanhotra](https://x.com/SahilPanhotra/status/2124773787006840914), [@xingzengji](https://x.com/xingzengji/status/2124793567260639395)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.webp" width="520" alt="video 1 · Tek bir HTML dosyasında bisiklete binen bir tavus kuşu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-01-b72f88f6119b.mp4">Videoyu oynat</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.webp" width="520" alt="video 2 · Tek bir HTML dosyasında bisiklete binen bir tavus kuşu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-02-c45c51b443cd.mp4">Videoyu oynat</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.webp" width="520" alt="video 3 · Tek bir HTML dosyasında bisiklete binen bir tavus kuşu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-59-03-3e75f4ab83bb.mp4">Videoyu oynat</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-60"></a>
### Örnek 60: [Frogger oyunu iki GLM versiyonunda](https://x.com/ivanfioravanti/status/2124785920683520487) (yazan [@ivanfioravanti](https://x.com/ivanfioravanti))

**Aynı oyun isteminden üretilen karakter spritelarını ve animasyonlarını karşılaştırın.**

İçerik oluşturucu aynı istemi GLM-5.4 ve GLM-5.2'te çalıştırdı ve yeni sürümün spritelarına ve karakter animasyonlarına dikkat çekti.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.webp" width="520" alt="video 1 · Frogger oyunu iki GLM versiyonunda"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-60-01-fc9ab9dfd347.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-61"></a>
### Örnek 61: [Karlı köy Gaussian Splat ile oluşturuldu](https://x.com/loktar00/status/2124775277482086796) (yazan [@loktar00](https://x.com/loktar00))

**Aynı karla kaplı köyün görsel işleyişini karşılaştırın.**

Yazar ilk olarak GLM-5.4'i DeepSeek Flash ile karşılaştırır ve GPT-6.2 Astra ile ikinci bir karşılaştırma ekler.

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.webp" width="520" alt="video 1 · Karlı köy Gaussian Splat ile oluşturuldu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-01-95fb852295c4.mp4">Videoyu oynat</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.webp" width="520" alt="video 2 · Karlı köy Gaussian Splat ile oluşturuldu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-61-02-e027e80f3110.mp4">Videoyu oynat</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-62"></a>
### Örnek 62: [ZCode'teki yağmurlu market](https://x.com/leo114119/status/2124764112353992929) (yazan [@leo114119](https://x.com/leo114119))

**Farklı ayarlar altında ıslak yüzey yansımalarını ve ışıklandırmayı karşılaştırın.**

Yaratıcı, GLM-5.4 sonuçlarını yüksek ve maksimum muhakeme ayarlarında, GLM-5.3 ve Gemini 4 Hydrogen ile karşılaştırmalarla birlikte yayınladı.

İlgili kaynak gönderileri · [@leo114119](https://x.com/leo114119/status/2124758230543093796), [@leo114119](https://x.com/leo114119/status/2124755743056535781)

<table>
<tr><td valign="top"><strong>GLM-5.4 vs. GLM-5.3</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.webp" width="520" alt="video 1 · ZCode&#x27;teki yağmurlu market"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-01-ea417a654830.mp4">Videoyu oynat</a></td><td valign="top"><strong>GLM-5.4 vs. Gemini 4 Hydrogen</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.webp" width="520" alt="video 2 · ZCode&#x27;teki yağmurlu market"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-02-3f3262717c4d.mp4">Videoyu oynat</a></td></tr>
<tr><td valign="top"><strong>GLM-5.4 Max</strong><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.webp" width="520" alt="video 3 · ZCode&#x27;teki yağmurlu market"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-62-03-d5d062d17315.mp4">Videoyu oynat</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-63"></a>
### Örnek 63: [Yüzen ada ve tek bir istekten elde edilen su](https://x.com/ItsmeAjayKV/status/2124763173526094324) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Modellerin yapıyı tamamlayıp tamamlamadığını ve bir talep verildiğinde suyu doğal olarak bağlayıp bağlamadığını karşılaştırın.**

Yazar, GLM-5.4 ve Qwen4-max sonuçlarını paylaşıyor ve sahne yapısını ve suyla bağlantısını tartışıyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.webp" width="520" alt="video 1 · Yüzen ada ve tek bir istekten elde edilen su"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-63-01-9810fe9f0171.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-64"></a>
### Örnek 64: [Dört modelde 3D sahne kalitesi](https://x.com/SPAC89/status/2124760560445030409) (yazan [@SPAC89](https://x.com/SPAC89))

**Oluşturulan sahneleri, her modelin kullandığı muhakeme ayarlarıyla birlikte değerlendirin.**

Yazar, GLM-5.4, Gemini, Opus ve Fable'ı içeren bir 3 boyutlu karşılaştırmayı paylaşıyor ve maksimum muhakeme ayarında ne kadar zaman harcandığını tartışıyor.

İlgili kaynak gönderileri · [@SPAC89](https://x.com/SPAC89/status/2124828293505409471)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.webp" width="520" alt="video 1 · Dört modelde 3D sahne kalitesi"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-01-4992bdda65a8.mp4">Videoyu oynat</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.webp" width="520" alt="video 2 · Dört modelde 3D sahne kalitesi"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-64-02-ec79600d5a4c.mp4">Videoyu oynat</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-65"></a>
### Örnek 65: [Cam mekanik tavus kuşu animasyonu](https://x.com/leo114119/status/2124746198141849605) (yazan [@leo114119](https://x.com/leo114119))

**Aynı SVG görevinde malzeme oluşturma ve çalışma süresini karşılaştırın.**

Orijinal yaratıcı, GLM-5.4 ve Gemini 4 Hydrogen sonuçlarını paylaşıyor ve GLM çalışmasının bir saatten fazla sürdüğünü söylüyor.

İlgili kaynak gönderileri · [@AnikaCodes](https://x.com/AnikaCodes/status/2124758818349527508), [@leo114119](https://x.com/leo114119/status/2124745667696619877)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.webp" width="520" alt="video 1 · Cam mekanik tavus kuşu animasyonu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-01-a8c70fd10158.mp4">Videoyu oynat</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.webp" width="520" alt="video 2 · Cam mekanik tavus kuşu animasyonu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-65-03-5d608a10c593.mp4">Videoyu oynat</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-66"></a>
### Örnek 66: [İki GLM versiyonuyla canlandırılan ay yürüyüşü dansı](https://x.com/LatentOperatorX/status/2124757545701269827) (yazan [@LatentOperatorX](https://x.com/LatentOperatorX))

**Görev ayarlarını aynı tutarken geçen süreyi ve üretim maliyetini karşılaştırın.**

Yazar, GLM-5.3 ve GLM-5.4'in aynı istem ve ayarlarla çalıştırıldığını bildiriyor ve iki çıktıyı yayınlıyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.webp" width="520" alt="video 1 · İki GLM versiyonuyla canlandırılan ay yürüyüşü dansı"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-66-01-35d374e0b9fa.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-67"></a>
### Örnek 67: [Pelikan, Gemini ile karşılaştırıldığında ZCode'te bisiklete biniyor](https://x.com/leo114119/status/2124730925233885656) (yazan [@leo114119](https://x.com/leo114119))

**Çevresel kompozisyonu karakter ve bisiklet detaylarıyla karşılaştırın.**

Yaratıcı, ilk testleri, kıyı bisikleti SVG'sini ve Gemini 4 Hydrogen ile yan yana karşılaştırmayı paylaşıyor.

İlgili kaynak gönderileri · [@leo114119](https://x.com/leo114119/status/2124730278992367846), [@leo114119](https://x.com/leo114119/status/2124723789133213993), [@wanxubo](https://x.com/wanxubo/status/2124731136744260033)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.webp" width="520" alt="video 1 · Pelikan, Gemini ile karşılaştırıldığında ZCode&#x27;te bisiklete biniyor"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-01-3e6f0fbcd27f.mp4">Videoyu oynat</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.webp" width="520" alt="video 2 · Pelikan, Gemini ile karşılaştırıldığında ZCode&#x27;te bisiklete biniyor"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-02-b9be5b1583d9.mp4">Videoyu oynat</a></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-67-03-b549bca4479e.webp" width="520" alt="Kaynak resim 3 · Pelikan, Gemini ile karşılaştırıldığında ZCode&#x27;te bisiklete biniyor"></td></tr>
</table>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-68"></a>
### Örnek 68: [GLM-5.3 ve 5.4'te bisiklete binen bir pelikan](https://x.com/aiislove666/status/2124729233750815033) (yazan [@aiislove666](https://x.com/aiislove666))

**İki sürümün aynı görsel teste nasıl yaklaştığını görün.**

İçerik oluşturucu, her iki bisiklet pelikanının sonuçlarını yan yana yayınlıyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.webp" width="520" alt="video 1 · GLM-5.3 ve 5.4&#x27;te bisiklete binen bir pelikan"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-68-01-10ff101ff79e.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-69"></a>
### Örnek 69: [Katedral, çift sarmal kütüphane ve türbin](https://x.com/dragono64v/status/2124488983451410486) (yazan [@dragono64v](https://x.com/dragono64v))

**Geometriyi mimari ve mekanik konular arasında karşılaştırın.**

Gönderilerde GPT-6 Astra'ya karşı bir ön izleme demosu paylaşılıyor ve üç görevdeki yapı ve ışıklandırmadaki farklılıklar açıklanıyor.

İlgili kaynak gönderileri · [@NFT_Chen](https://x.com/NFT_Chen/status/2124479514080399700)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.webp" width="520" alt="video 1 · Katedral, çift sarmal kütüphane ve türbin"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-69-01-97c40f770bfe.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-70"></a>
### Örnek 70: [Limon ağacının altında SVG piyano animasyonu](https://x.com/xiax0603/status/2124413596696535508) (yazan [@xiax0603](https://x.com/xiax0603))

**Düz çizimi ve boyutsal sahnelemeyi tek bir özette karşılaştırın.**

Gönderilerde GLM-5.4 önizlemesi ve Gemini 4 Neon'in aynı piyano sahnesini ışık ve derinliğe farklı yaklaşımlarla yorumladığı görülüyor.

İlgili kaynak gönderileri · [@leo114119](https://x.com/leo114119/status/2124402515877982464), [@leo114119](https://x.com/leo114119/status/2124391456987288009)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.webp" width="520" alt="video 1 · Limon ağacının altında SVG piyano animasyonu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-01-48554bfaa1c8.mp4">Videoyu oynat</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.webp" width="520" alt="video 2 · Limon ağacının altında SVG piyano animasyonu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-02-90546df4fc27.mp4">Videoyu oynat</a></td></tr>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.webp" width="520" alt="video 3 · Limon ağacının altında SVG piyano animasyonu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-70-03-684281514630.mp4">Videoyu oynat</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-71"></a>
### Örnek 71: [Bisiklete binen Avustralyalı bir kangurunun SVG'si](https://x.com/leo114119/status/2124409905046261784) (yazan [@leo114119](https://x.com/leo114119))

**Bisiklete binen bir karakterin animasyonunda iki GLM modeli versiyonunu karşılaştırın.**

İçerik oluşturucu, GLM-5.3'e karşı bir GLM-5.4 önizleme çıktısını paylaşıyor. İkinci gönderi orijinal yaratıcıya atıfta bulunur.

İlgili kaynak gönderileri · [@ItsmeAjayKV](https://x.com/ItsmeAjayKV/status/2124447380158509143)

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.webp" width="520" alt="video 1 · Bisiklete binen Avustralyalı bir kangurunun SVG&#x27;si"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-71-01-5f7dcad32a58.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-72"></a>
### Örnek 72: [Ay rüzgar türbini animasyonu](https://x.com/leo114119/status/2124407526037078461) (yazan [@leo114119](https://x.com/leo114119))

**Oluşturulan bir tasarımın fiziksel öncüllerine hitap edip etmediğini kontrol edin.**

Gemini 4 Neon ile ön izleme karşılaştırması, Ay'da rüzgarın olmayışını bir kısıtlama olarak tanımlıyor.

İlgili kaynak gönderileri · [@leo114119](https://x.com/leo114119/status/2124391946756231313)

<table>
<tr><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.webp" width="520" alt="video 1 · Ay rüzgar türbini animasyonu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-01-3780833b00fe.mp4">Videoyu oynat</a></td><td valign="top"><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.webp" width="520" alt="video 2 · Ay rüzgar türbini animasyonu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-72-02-a61c0706d0bd.mp4">Videoyu oynat</a></td></tr>
</table>

Type: Evaluation | Date: 2026-11-22

---

<a id="case-73"></a>
### Örnek 73: [Kapalı yarış pisti karşılaştırması](https://x.com/loktar00/status/2125386096213446760) (yazan [@loktar00](https://x.com/loktar00))

**Parkur düzenini, çevre aydınlatmasını ve sahne kompozisyonunu karşılaştırın.**

Yaratıcı, GLM-5.4 ve DeepSeek görüntülerini tek bir gönderide gösteriyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.webp" width="520" alt="video 1 · Kapalı yarış pisti karşılaştırması"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-73-01-8395bf976a63.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-25

---

<a id="case-74"></a>
### Örnek 74: [Geceleri parlayan mantarlar](https://x.com/filicroval/status/2125346218565914723) (yazan [@filicroval](https://x.com/filicroval))

**Aynı istemi kullanarak bir gece sahnesindeki iki modeli karşılaştırın.**

Yazar, bu testte GLM-5.4 ve Opus 5.5 çıkışlarının benzer göründüğünü söylüyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.webp" width="520" alt="video 1 · Geceleri parlayan mantarlar"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-74-01-75b30027e9a6.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-24

---

<a id="case-75"></a>
### Örnek 75: [Başarısız bir taban çizgisine sahip üç modelli sahne](https://x.com/loktar00/status/2124968349020930400) (yazan [@loktar00](https://x.com/loktar00))

**Görünür karşılaştırmaların yanı sıra kullanılabilir bir sonuç üretmeyen belge modeli çalıştırmaları.**

Yazar, orijinal Inkling Mini çalıştırmasının kullanılabilir bir sonuç üretememesinden sonra GLM-5.4, DeepSeek Flash ve GPT-6.2 Astra'i gösteriyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.webp" width="520" alt="video 1 · Başarısız bir taban çizgisine sahip üç modelli sahne"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-75-01-82fee197e01f.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-76"></a>
### Örnek 76: [Deniz uçağı oluşturma karşılaştırması](https://x.com/Mr_Salio/status/2124792127422959781) (yazan [@Mr_Salio](https://x.com/Mr_Salio))

**Oluşturulan sahnelerdeki suyu, uçak formunu ve çerçeveyi karşılaştırın.**

Kaynak, tek bir videoda GLM-5.4 ve Gemini 4 Neon sürümlerini gösteriyor.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.webp" width="520" alt="video 1 · Deniz uçağı oluşturma karşılaştırması"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-76-01-ec6ec059a9f3.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-23

---

<a id="case-78"></a>
### Örnek 78: [Terminal-Bench 4.0 model karşılaştırması](https://x.com/gosrum/status/2125929544439713793) (yazan [@gosrum](https://x.com/gosrum))

**Farklı model nesillerinin terminal görevlerinde aldığı puanları karşılaştırın.**

Değerlendirici iki Terminal-Bench 4.0 grafiği paylaşıyor ve GLM-5.4'in kendi çalışmalarında GLM-5.3'ten daha yüksek puan aldığını bildiriyor. Yapılandırmalar modellere göre farklılık gösterir. Maliyet tablosu için değerlendirici, önceki GLM versiyonunun fiyatlarını bir tahmin olarak kullandı.

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-01-85bbd5ef21a3.jpg" width="520" alt="Kaynak resim 1 · Terminal-Bench 4.0 model karşılaştırması"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-78-02-45920d7a004c.jpg" width="520" alt="Kaynak resim 2 · Terminal-Bench 4.0 model karşılaştırması"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-26

---

<a id="case-79"></a>
### Örnek 79: [Üç görevde KernelBench-CUDA optimizasyonu](https://x.com/elliotarledge/status/2126014403237830883) (yazan [@elliotarledge](https://x.com/elliotarledge))

**Doğruluğu ve optimizasyonun zaman içinde nasıl ilerlediğini karşılaştırın.**

Yazara göre GLM-5.4 bir RTX PRO 6000 üzerinde üç CUDA görevinin tamamını, GLM-5.3 ise birini geçti. Grafikler kod çözme, birleştirilmiş MoE ve seyrek dikkat görevlerindeki ilerlemeyi diğer modellerle karşılaştırıyor.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-79-01-f8758415bb2f.jpg" width="520" alt="Kaynak resim 1 · Üç görevde KernelBench-CUDA optimizasyonu">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-80"></a>
### Örnek 80: [KernelBench-Mega optimizasyon yörüngesi](https://x.com/elliotarledge/status/2126014667281793521) (yazan [@elliotarledge](https://x.com/elliotarledge))

**İlk puanlı sonuca kadar geçen süreyi ve nihai hızlanmayı karşılaştırın.**

Yazar, GLM-5.4'in puanlı bir çalışmadan önce prototip oluşturmak için beş saatten fazla zaman harcadığını ve yaklaşık 14 saat sonra 24,5 kat hıza ulaştığını bildirdi. Grafik bu koşuyu diğer üç modelle karşılaştırıyor.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-80-01-33e87e439438.jpg" width="520" alt="Kaynak resim 1 · KernelBench-Mega optimizasyon yörüngesi">

Type: Benchmark | Date: 2026-11-26

---

<a id="case-81"></a>
### Örnek 81: [Karlı sera dioramalarının karşılaştırması](https://x.com/ItsmeAjayKV/status/2126653175168176234) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Aynı 3B görevde sahne ayrıntılarını ve çıktı token sayılarını karşılaştır.**

İçerik üreticisi, GLM-5.4 ve DeepSeek V4.1 Flash 1017’den görsel girdi olmadan bir bahçe kulübesi ve cam sera oluşturmalarını istedi. Bu denemede DeepSeek’in kar ve sera görünümünü daha başarılı bulduğunu, GLM-5.4’ün 81.945 ve DeepSeek’in 184.139 çıktı tokenı ürettiğini belirtti.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.jpg" width="520" alt="video 1 · Karlı sera dioramalarının karşılaştırması"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-81-01-82615858496d.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-28

---

<a id="case-83"></a>
### Örnek 83: [İki modelle piksel sanatı dioraması](https://x.com/ItsmeAjayKV/status/2126896181951291868) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Aynı 3B görevde sahne düzenini ve kontrolleri karşılaştır.**

İçerik üreticisi, 3B bir piksel sanatı dioramasında GLM-5.4 ile DeepSeek V4.1 Flash 1017’yi karşılaştırdı. Görsel girdi, ajan çalıştırma altyapısı veya araç çağrısı kullanmadı ve çalışma zamanı hatalarını düzeltmek için bir kez daha denemeye izin verdi. Token kullanımının benzer olduğunu bildirdi ve GLM-5.4’ün mekânsal düzenini, sahne ayrıntılarını ve kontrollerini daha başarılı buldu.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.jpg" width="520" alt="video 1 · İki modelle piksel sanatı dioraması"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-83-01-4b4dd4a75a5d.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-29

---

<a id="case-84"></a>
### Örnek 84: [Dört modelle fabrika simülasyonu testi](https://x.com/AlicanKiraz0/status/2127096004721696994) (yazan [@AlicanKiraz0](https://x.com/AlicanKiraz0))

**Çevrimdışı bir HTML simülasyonunda iş çizelgelemesini ve robot koordinasyonunu değerlendir.**

Yazar dört modelden, altı makine, iki otonom taşıma robotu ve 24 iş içeren 60 saniyelik bir fabrika simülasyonunu tek bir çevrimdışı HTML dosyasında hazırlamalarını istedi. Yazarın puanlamasında GLM-5.4 86/100, Gemini 4 Neon 92, GPT-6.2 Sol 90 ve DeepSeek V4.1 Flash 1017 85 puan aldı.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.jpg" width="520" alt="video 1 · Dört modelle fabrika simülasyonu testi"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-84-01-7e69cdf4b3c4.mp4">Videoyu oynat</a>

Type: Benchmark | Date: 2026-11-29

---

<a id="case-85"></a>
### Örnek 85: [Yamaçtaki tapınağın piksel sanatı karşılaştırması](https://x.com/ItsmeAjayKV/status/2127265388920799315) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**Aynı 3B görevde piksel sanatı ayrıntılarını ve gece aydınlatmasını karşılaştır.**

İçerik üreticisi, GLM-5.4 ve DeepSeek V4.1 Flash 1017’ye piksel sanatını 3B bir dioramayla birleştiren aynı görevi verdi. Genel sahnede GLM-5.4’ü, gece aydınlatmasında ise DeepSeek’i tercih etti. GLM-5.4 için 101.916, DeepSeek için 206.686 token kullanıldığını bildirdi.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.jpg" width="520" alt="video 1 · Yamaçtaki tapınağın piksel sanatı karşılaştırması"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-85-01-21c038c94a15.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-11-30

---

<a id="case-86"></a>
### Örnek 86: [Ascend 910C üzerinde eğitim optimizasyonu testi](https://x.com/purshow04/status/2127461327383958006) (yazan [@purshow04](https://x.com/purshow04))

**Bir ajan eğitimi optimize ederken hızlanmayı ve modelin FLOPs kullanımını ölç.**

ResearchBoost ekibi, sekiz Ascend 910C hızlandırıcı üzerinde LLaVA-1.5-7B’nin BF16 eğitimini optimize eden ajanları test etti. 10 saatlik karşılaştırmada model FLOPs kullanım oranı (MFU) GLM-5.4 için %51,9, Gemini 4 Neon için %56,5 oldu. Ekip, ascend-opt kullanılan ayrı bir denemede GLM-5.4’ün %59,25 MFU’ya ve referansa göre 6,84 kat hızlanmaya ulaştığını bildirdi.

İlgili kaynak gönderileri · [@XuHuang1031](https://x.com/XuHuang1031/status/2127410116060402098)

<table>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-01-e1f86fd40d9a.jpg" width="520" alt="Kaynak resim 1 · Ascend 910C üzerinde eğitim optimizasyonu testi"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-02-36aa506b0542.jpg" width="520" alt="Kaynak resim 2 · Ascend 910C üzerinde eğitim optimizasyonu testi"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-03-6717ba38d4f9.jpg" width="520" alt="Kaynak resim 3 · Ascend 910C üzerinde eğitim optimizasyonu testi"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-04-b0fc64d06a32.jpg" width="520" alt="Kaynak resim 4 · Ascend 910C üzerinde eğitim optimizasyonu testi"></td></tr>
<tr><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-05-acc0cd7415e2.jpg" width="520" alt="Kaynak resim 5 · Ascend 910C üzerinde eğitim optimizasyonu testi"></td><td valign="top"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-86-06-3ab6561f52d0.jpg" width="520" alt="Kaynak resim 6 · Ascend 910C üzerinde eğitim optimizasyonu testi"></td></tr>
</table>

Type: Benchmark | Date: 2026-11-30

---

<a id="case-88"></a>
### Örnek 88: [Qoder ile dağ yolunda drift](https://x.com/sashikantsingh_/status/2127606233133883691) (yazan [@sashikantsingh_](https://x.com/sashikantsingh_))

**Süreyi kaydedin, araç ve arazi ayrıntılarını inceleyin.**

Üretici Qoder'da aynı istemi kullandı. Step 5 19 dakika, GLM-5.4 28 dakika sürdü. Step 5'in araç ayrıntılarını tercih etti ve GLM-5.4'ün lastik dumanıyla yamaç dokusuna dikkat çekti.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.jpg" width="520" alt="video 1 · Qoder ile dağ yolunda drift"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-88-01-6daf77e0ce29.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-89"></a>
### Örnek 89: [Bilye ve dominoyla zincirleme tepki](https://x.com/mikenevermiss/status/2127653511156342824) (yazan [@mikenevermiss](https://x.com/mikenevermiss))

**Hareketi değerlendirirken yer çekimini ve çarpışmaları kontrol edin.**

Üretici Step 5 ve GLM-5.4'e aynı görevi verdi. GLM-5.4'ün bilyesi rampadan havalandı, domino taşları kayıp iç içe geçti.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.jpg" width="520" alt="video 1 · Bilye ve dominoyla zincirleme tepki"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-89-01-fe6171c86e1d.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-90"></a>
### Örnek 90: [Açık dünya yelken kanat oyunu](https://x.com/Mr_Buzzoni/status/2127722538943840301) (yazan [@Mr_Buzzoni](https://x.com/Mr_Buzzoni))

**Her iki sürümde uçuş denetimlerini ve keşfi deneyin.**

İki modelden de tek dosyalık aynı Three.js oyunu istendi. Üretici GLM-5.4 için 15, Step 5 için 19 dakika bildirdi. Step 5 sürümü ilk denemede çalıştı.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.jpg" width="520" alt="video 1 · Açık dünya yelken kanat oyunu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-90-01-687621f651ab.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-12-01

---

<a id="case-91"></a>
### Örnek 91: [Adalı lagün dioramaları](https://x.com/ItsmeAjayKV/status/2127943011049095610) (yazan [@ItsmeAjayKV](https://x.com/ItsmeAjayKV))

**İstenen arazi biçimini ve çıktı token sayısını kontrol edin.**

Her model görsel girdi, araç çağrısı veya ajan ortamı olmadan bir kez çalıştırıldı. GLM-5.4 adayı kıyıya koyup 84.038 token üretti. Step 5 35.074 token üretti.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.jpg" width="520" alt="video 1 · Adalı lagün dioramaları"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-91-01-9d2f38b4feaf.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-92"></a>
### Örnek 92: [İki GLM sürümüyle kayak oyunu](https://x.com/Intelligence_ai/status/2128012416877199705) (yazan [@Intelligence_ai](https://x.com/Intelligence_ai))

**Karakter çizimini ve tabelaların yönünü kontrol edin.**

DesignArena, GLM-5.4 ve GLM-5.3'e aynı görevi verdi. GLM-5.4 kayakçıyı tam çizdi, ancak tabelaları ters çevirdi. GLM-5.3'e göre süre 1,2 kat, maliyet 1,3 kattı.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.jpg" width="520" alt="video 1 · İki GLM sürümüyle kayak oyunu"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-92-01-b21bd5166058.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-93"></a>
### Örnek 93: [Tek denemede 3B çita karşılaştırması](https://x.com/AIMind_Ai/status/2128012653297651752) (yazan [@AIMind_Ai](https://x.com/AIMind_Ai))

**Hareket sırasında gövdenin parçalarının bağlantısını kontrol edin.**

Aynı görevde Step 5 yaklaşık 2 dakikada koşan çita üretti. GLM-5.4 14 dakika sürdü ve baş gövdeden ayrılırken bacaklar aşağı sarktı.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.jpg" width="520" alt="video 1 · Tek denemede 3B çita karşılaştırması"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-93-01-aebb7e8a5403.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-95"></a>
### Örnek 95: [Three.js ile nehirde timsah sahnesi](https://x.com/LatentOperatorX/status/2128088963038789942) (yazan [@LatentOperatorX](https://x.com/LatentOperatorX))

**Sürüm karşılaştırmalarında ajan ortamını kaydedin.**

Üretici aynı görevi yüksek çaba ayarında verdi. Pi'deki GLM-5.4 28 dk 17 sn ve 1,64 ABD doları, OpenCode'daki GLM-5.3 57 dk 02 sn ve 3,75 ABD doları gerektirdi.

<a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.mp4"><img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.jpg" width="520" alt="video 1 · Three.js ile nehirde timsah sahnesi"></a><br><a href="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-95-01-f0e45e20c714.mp4">Videoyu oynat</a>

Type: Evaluation | Date: 2026-12-02

---

<a id="case-96"></a>
### Örnek 96: [Code Arena WebDev puanları](https://x.com/arena/status/2128166903113978057) (yazan [@arena](https://x.com/arena))

**Sürümleri aynı sıralama anındaki verilerle karşılaştırın.**

Arena, GLM-5.4 (Max) için 1.692, GLM-5.3 (Max) için 1.623 puan bildirdi. İkisinin de görev başına medyan maliyeti 1,41 ABD dolarıydı.

<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/github-repo-media/awesome-glm-5-4-use-cases/assets/media/case-96-01-8a1c8bb69441.png" width="520" alt="Kaynak resim 1 · Code Arena WebDev puanları">

Type: Benchmark | Date: 2026-12-02

---

<a id="related-repositories"></a>
## İlgili Depolar

- [Resmi ZCode deposunu keşfedin](https://github.com/zai-org/ZCode) · Z.ai'nin masaüstü, tarayıcı ve terminal arayüzlerine sahip açık kaynaklı kodlama çalışma alanı.

<a id="acknowledge"></a>
## 🙏 Teşekkür

Burada toplanan deneyleri yayınlayan yaratıcılara ve topluluklara teşekkür ederiz.

[@ItsmeAjayKV](https://x.com/ItsmeAjayKV), [@NFT_Chen](https://x.com/NFT_Chen), [@ivanfioravanti](https://x.com/ivanfioravanti), [@heRiverYY](https://x.com/heRiverYY), [@leo114119](https://x.com/leo114119), [@cfenghub](https://x.com/cfenghub), [@superalesha](https://x.com/superalesha), [@kepochnik](https://x.com/kepochnik), [@dragono64v](https://x.com/dragono64v), [@Mr_Salio](https://x.com/Mr_Salio), [@qwjcool](https://x.com/qwjcool), [@niklaslenz_ai](https://x.com/niklaslenz_ai), [@nemumusitocha](https://x.com/nemumusitocha), [@Kmno4Z62942](https://x.com/Kmno4Z62942), [@RezAIT00](https://x.com/RezAIT00), [@mikeluan123](https://x.com/mikeluan123), [@loktar00](https://x.com/loktar00), [@kiteciyuan48037](https://x.com/kiteciyuan48037), [@j4kcdq](https://x.com/j4kcdq), [@xiangning0](https://x.com/xiangning0), [@louszbd](https://x.com/louszbd), [@bijanbowen](https://x.com/bijanbowen), [@izag82161](https://x.com/izag82161), [@askalphaxiv](https://x.com/askalphaxiv), [@gmi_cloud](https://x.com/gmi_cloud), [@AlicanKiraz0](https://x.com/AlicanKiraz0), [@filicroval](https://x.com/filicroval), [@sfxnz](https://x.com/sfxnz), [@notjazii](https://x.com/notjazii), [@simonw](https://x.com/simonw), [@JustinGorya](https://x.com/JustinGorya), [@plotarmordev](https://x.com/plotarmordev), [@mhgd3250905](https://x.com/mhgd3250905), [@bebuu_ai](https://x.com/bebuu_ai), [@SahilPanhotra](https://x.com/SahilPanhotra), [@SPAC89](https://x.com/SPAC89), [@LatentOperatorX](https://x.com/LatentOperatorX), [@aiislove666](https://x.com/aiislove666), [@xiax0603](https://x.com/xiax0603), [@gosrum](https://x.com/gosrum), [@elliotarledge](https://x.com/elliotarledge), [@purshow04](https://x.com/purshow04), [@sashikantsingh_](https://x.com/sashikantsingh_), [@mikenevermiss](https://x.com/mikenevermiss), [@Mr_Buzzoni](https://x.com/Mr_Buzzoni), [@Intelligence_ai](https://x.com/Intelligence_ai), [@AIMind_Ai](https://x.com/AIMind_Ai), [@arena](https://x.com/arena)

Bir vakanın kredi düzeltmesi veya kaldırılması gerekiyorsa lütfen kaynak bağlantısıyla bir sorun açın.
