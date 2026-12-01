**[PLEASE CLICK HERE TO READ IN ENGLISH](README.en.md)**

<img src="sozumsoz-logo.svg" width="88" alt="SözümSöz uygulama simgesi">

# SözümSöz

**Bir uygulamayı açmadan önce ne kadar kalacağını seç. Bitirdiğinde sözünün sonucunu gör.**

Samsung Innovation Campus AI · 18. dönem · Capstone Grup 5

Çağan Erdem Üstündağ ve Begüm Somay · Eğitmen Eda Nur Saruhan

[**Canlı demoyu aç**](https://sozum-soz-demo.roanseahorse32.chatgpt.site/) · [Final sunumu](Sunum/Presentation/S%C3%B6z%C3%BCmS%C3%B6z_Sunum.pdf) · [HTML’yi indir](https://raw.githubusercontent.com/edasaruhan/SIC_AI_18_Capstone_Group_5/main/Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.html) · [QR kodu](Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.png)

<a href="https://sozum-soz-demo.roanseahorse32.chatgpt.site/"><img src="Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.png" width="112" alt="Canlı demo QR kodu"></a>

## Anketler ve pilot çalışma

| Çalışma | Özgün bağlantı | Depodaki kopya |
|---|---|---|
| Başlangıç anketi | [Aç](https://docs.google.com/forms/d/e/1FAIpQLSel2z5YIk5fF_rKRq5LePadvMqPJzDcUDbEGP2_b9o4TYWd3g/viewform?usp=preview) | [Görüntüle](Anketler/Surveys/Baslangic_Anketi%20-%20Baseline_Questionnaire.docx) |
| Başlangıç anketi sonuçları | [Aç](https://docs.google.com/document/d/1c-pI-uJ6aUQu9s4eTaGXgfD01w2hi-6ztQlrqvw-Qe4/edit?usp=sharing) | [Görüntüle](Anketler/Surveys/Baslangic_Anketi_Sonuclari%20-%20Baseline_Results.pdf) |
| Değerlendirme anketi | [Aç](https://docs.google.com/forms/d/e/1FAIpQLSe-q57Af6lTBEtNHSstWPucwQkhsNQHOCqNwf4JZMFszdAiyA/viewform?usp=preview) | [Görüntüle](Anketler/Surveys/Degerlendirme_Anketi%20-%20Followup_Questionnaire.docx) |
| Değerlendirme anketi sonuçları | [Aç](https://docs.google.com/document/d/1ZYAXJNFvL9lLWHWLl9GaFuUiCgEiXFP9CbJnTXZia10/edit?usp=sharing) | [Görüntüle](Anketler/Surveys/Degerlendirme_Anketi_Sonuclari%20-%20Followup_Results.pdf) |
| Pilot oturum kayıtları | [Aç](https://docs.google.com/document/d/15G8Apsv2lWXuIXK7XvPPJScjErKR5XExHUhKRjpgAT8/edit?usp=sharing) | [Görüntüle](Anketler/Surveys/Pilot_Oturum_Kayitlari%20-%20Pilot_Session_Records.pdf) |

## SözümSöz nedir?

SözümSöz’ü, telefonunda planladığından uzun kalan kişilerin kendi süre kararlarını uygulamasına yardımcı olmak için geliştirdik. Bir uygulamayı açarken süre sözü verirsin. Sözünü tutma olasılığını görür, gerektiğinde hatırlatma alır ve oturum bitince sonucu takip edersin. Devam etme kararı sende kalır.

## Nasıl kullanılır?

1. Canlı demoyu aç veya HTML dosyasını tarayıcıda aç.
2. Menüden Instagram gibi bir uygulama seç ve ne kadar kalacağına karar ver.
3. Kanca Skoru’na ve süre tahminine bak, ardından **Sözü başlat**.
4. Oturumu bitir, sonucu ve Profil’deki ilerlemeni gör.

İlk kullanımda Öğretici’yi açabilirsin. Web demosu uygulama oturumlarını kendi içinde simüle eder.

![Karar akışı](decision-flow.png)

## SözümSöz içerikleri

| Özellik | Ne yapar? |
|---|---|
| **Süre sözü ve hatırlatma** | Süreyi seç, kişisel tahmini gör ve gerektiğinde gelen hatırlatmayla kararını yeniden değerlendir. |
| **Kanca Skoru** | Sonsuz kaydırma gibi dikkati tutan tasarım özellikleri için bir uygulama skoru. |
| **Kintsugi ağacı, rozetler ve arkadaşlar** | İlerlemeyi ağacında ve rozetlerinde gör. Arkadaşlar ekranı dayanışma fikrini örnek profillerle gösterir. |
| **Mola Kasası** | Nefes, hareket veya doğa sesiyle kısa bir ara seç. |
| **Koç ve istatistikler** | Hazır soruları, geçmişe dayalı önerileri, görevleri ve özetleri kullan. |
| **Kanıt paneli** | 24 simüle örnek kayıttan ROC-AUC, Brier ve ECE’yi tarayıcıda yeniden hesapla. |

## Mimari ve model

LightGBM modelimizi LSApp kullanım olaylarından oluşturduğumuz simüle süre sözleriyle eğittik. Kaynak veri 292 kullanıcı, 87 uygulama ve 3.658.589 olay içeriyor. Model ağaçlarını ve JavaScript değerlendiriciyi tek HTML’ye paketledik. Tahmin, seçilen süreyi ve yerel oturum geçmişini kullanır.

![Sistem mimarisi](architecture.png)

## Doğrulama ve pilot sonuçları

SözümSöz’ü **233 doğrulama testi dâhil 284 otomatik kontrolle** sınadık. Örneğin, aynı girdileri Python’daki modele ve tarayıcıdaki JavaScript değerlendiriciye verip sonuçlarını karşılaştırdık.

| Çevrimdışı model ölçümü | Sonuç |
|---|---:|
| Kronolojik test ROC-AUC (%95 güven aralığı) | 0,6383 [0,6304–0,6469] |
| Kişi bazlı çapraz doğrulama (medyan ROC-AUC) | 0,610 |
| Soğuk başlangıç ROC-AUC | 0,5961 |
| ECE / Brier | 0,0165 / 0,2353 |

Çevrimdışı değerlendirmede hatırlatma politikamız oturumların %12,3’ünde uyarı verdi, süre aşımlarının %24,5’ini yakaladı ve %96,9 kesinlik elde etti.

![Model ve hatırlatma ölçümleri](model-metrics.png)

Pilotumuzda **23 katılımcıyla 224 oturum** kaydettik. Her katılımcının oturumlarını ikiye ayırdığımızda söz tutma oranı ilk yarıda **49/111 (%44)**, ikinci yarıda **74/113 (%65)** oldu. **18/23 katılımcıda** oran arttı. Son ankette **19/23 katılımcı** uygulamayı açmadan önce ne kadar kalacağını daha sık düşündüğünü söyledi. Pilot çalışmada karşılaştırma grubu yoktu.

## Gizlilik ve demo kapsamı

Süre tahmini, yerel oturum geçmişi ve CSV değerlendirmesi tarayıcıda çalışır. Canlı Koç bağlantısı isteğe bağlıdır ve açıldığında ilgili istek seçilen sağlayıcıya gider. Web demosu oturumları simüle eder ve örnek arkadaş profilleri kullanır.

## Depo ve teslim dosyaları

Klasörlerde araştırma belgeleri, dağıtılan demo ve güncel sunumun kopyaları bulunur. Tarihli teslimler ilk yüklendikleri konumlarda yer alır.

| Teslim | Dosya |
|---|---|
| Literatür, veri ve teknoloji incelemesi | [Türkçe PDF](Literat%C3%BCrTaramas%C4%B1S%C3%96Z%C3%9CMS%C3%96Z_Grup5.pdf) · [English PDF](LiteratureReview_MyWordIsMyBond_Group5.pdf) |
| Kavram notu ve uygulama planı | [Word](Group5_ConceptNoteandImplementationSubmission.docx) |
| Veri hazırlığı ve model keşfi | [Word](SozumSoz_Data_Preparation_and_Model_Exploration.docx) |
| Model iyileştirme ve test | [PDF](Model%20Refinement_SozumSoz_Group5.pdf) |
| Dağıtım | [PDF](Deployment%20Submission.pdf) |
| Hackathon dönemindeki ML arşivi | [ZIP](sozumsoz_ml.zip) |

Hackathon’da bildirilen 0,881 ve 0,784 ROC-AUC değerlerini yeniden üretemediğimiz için geri çektik. Yukarıdaki kronolojik test sonucu dağıtılan modele aittir. [LSApp araştırması](https://doi.org/10.1145/3447678)
