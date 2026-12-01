**[PLEASE CLICK HERE TO READ IN ENGLISH](#english)**

<img src="Gorseller/Visuals/sozumsoz-logo.svg" width="88" alt="SözümSöz uygulama simgesi">

# SözümSöz

**Bir uygulamayı açmadan önce ne kadar kalacağını seç. Bitirdiğinde sözünün sonucunu gör.**

Samsung Innovation Campus AI · 18. dönem · Capstone Grup 5

Çağan Erdem Üstündağ ve Begüm Somay · Eğitmen Eda Nur Saruhan

[**Canlı demoyu aç**](https://sozum-soz-demo.roanseahorse32.chatgpt.site/) · [Final sunumu](Sunum/Presentation/S%C3%B6z%C3%BCmS%C3%B6z_Sunum.pdf) · [HTML’yi indir](https://raw.githubusercontent.com/edasaruhan/SIC_AI_18_Capstone_Group_5/main/Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.html) · [QR kodu](Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.png)

<a href="https://sozum-soz-demo.roanseahorse32.chatgpt.site/"><img src="Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.png" width="112" alt="Canlı demo QR kodu"></a>

[Ürün ve kullanım](#sözümsöz-nedir) · [Çalışan sistemler](#sözümsöz-içerikleri) · [Model ve doğrulama](#doğrulama-ve-pilot-sonuçları) · [Anketler ve pilot çalışma](#anketler-ve-pilot-çalışma)

## SözümSöz nedir?

**“İki dakika bakıp çıkacağım.” O iki dakika çoğu zaman ne kadar sürüyor?** SözümSöz, telefonu açtığın anda kalacağın süreyi seçmeni ve oturum bitince kendi kararının sonucunu görmeni sağlayan, yapay zekâ destekli bir dijital iyi oluş uygulaması prototipi.

### Sorun ve hedefimiz

Türkiye’de 16 yaş ve üzeri internet kullanıcıları, cep telefonundan internete günde ortalama **4 saat 4 dakika** ayırıyor. Biz bu sürenin içindeki tanıdık bir ana odaklandık. Bir uygulamayı kısa süreliğine açıyoruz, sonra planladığımızdan uzun kalıyoruz. Hedefimiz, kullanıcının kendi süresini belirlemesini ve devam edip etmeyeceğine bilinçli karar vermesini kolaylaştırmak. [We Are Social ve Meltwater, Dijital 2025, GWI verisi](https://wearesocial.com/wp-content/uploads/2025/02/GDR-2025-v2.pdf#page=81)

Bunu anlamak için **23 üniversite öğrencisiyle bir başlangıç anketi yaptık**. Süre planlayan 19 kişiden **15’i** planını sık sık ya da her zaman aştığını söyledi. **23 kişiden 14’ü** ise süre dolmadan uyarılmayı ve devam etme kararının kendisine bırakılmasını tercih etti. Süre sözü ve isteğe göre devam etme fikrini bu iki bulgu üzerine kurduk.

### Çözümümüz

**Süreyi sen seçersin. SözümSöz ne zaman durup düşünmenin faydalı olabileceğini gösterir.** Uygulamayı açarken model, seçtiğin süreye göre sözünü tutma olasılığını hesaplar. Gerektiğinde hatırlatma gelir. Oturumun sonunda sözünle gerçekleşen süreyi karşılaştırır, ilerlemeni ağaç, rozet ve özetlerde görürsün. Aynı akışta **Kanca Skoru** uygulamanın dikkat tutan tasarımını, **kişisel tahmin** ise o oturumdaki süre kararını açıklar.

## Nasıl kullanılır? Canlı demo

[**Demoyu tarayıcıda aç**](https://sozum-soz-demo.roanseahorse32.chatgpt.site/) ve şu akışı dene.

1. Canlı demoyu aç veya HTML dosyasını tarayıcıda aç.
2. Menüden Instagram gibi bir uygulama seç ve ne kadar kalacağına karar ver.
3. Kanca Skoru’na ve süre tahminine bak, ardından **Sözü başlat**.
4. Oturumu bitir, sonucu ve Profil’deki ilerlemeni gör.

İlk kullanımda Öğretici’yi açabilirsin. Web demosu uygulama oturumlarını kendi içinde simüle eder.

![Karar akışı](Gorseller/Visuals/decision-flow.png)

### Demoya bir bakış

![Süre sözü, oturum sonucu ve kintsugi ağacından ekran görüntüleri](Gorseller/Visuals/readme-demo-preview.png)

Soldan sağa süre seçimi, oturum sonucu ve Profil’deki kintsugi ağacı. Görselleri final sunumumuzdaki ürün ekranlarından aldık.

## SözümSöz içerikleri

### Demoda çalışan sistemler

Bir süre seç, simüle oturumu tamamla ve her süre sözünü geri bildirime ve bir sonraki adıma dönüştüren sistemleri keşfet.

#### Süre kararı ve oturum

| Sistem | Demoda ne yapabilirsin? |
|---|---|
| **Söz ekranı ve süre seçenekleri** | Uygulamayı seç, farklı süreleri karşılaştır ve kendi sözünü ver. |
| **LightGBM tahmini ve süre önerisi** | Her süre için kişisel söz tutma tahminini ve önerilen süreyi gör. |
| **Kanca Skoru** | Sonsuz kaydırma gibi dikkat tutan tasarım özelliklerini uygulama bazında incele. |
| **Sayaç ve zamanında hatırlatma** | Simüle oturumu başlat ve süreyi izle. Uygun durumda hatırlatma gelir ve devam kararı sende kalır. |
| **Oturum sonucu ve puan** | Oturumu bitirip söz verdiğin süreyi ve gerçekleşen süreyi karşılaştır. |

#### İlerleme, motivasyon ve mola

| Sistem | Demoda ne yapabilirsin? |
|---|---|
| **Durumum, Geçmiş ve Grafikler** | Söz tutma oranını, serini, eski oturumlarını ve uygulamalara göre kullanımını gör. |
| **Kintsugi ağacı, seviyeler ve rozetler** | Tuttuğun sözlerin profilindeki ağaca ve kazandığın rozetlere nasıl yansıdığını gör. |
| **Görevler ve ödüller** | Hedefleri, ilerlemeyi ve görevlere bağlı ödülleri incele. |
| **Arkadaşlar** | Örnek profiller üzerinden haftalık hedef ve karşılıklı destek deneyimine bak. |
| **Mola Kasası** | Nefes, hareket veya doğa sesi için kısa bir mola seç ve oynatıcıyı başlat. |

#### Kişisel öneriler, Koç ve ayarlar

| Sistem | Demoda ne yapabilirsin? |
|---|---|
| **Tavsiyeler ve gidişat simülasyonu** | Profilinde önerileri gör ve mevcut gidişat için örnek bir senaryo çalıştır. |
| **Koç ve hazır sorular** | Dijital alışkanlıkların hakkında hazır bir soru seç. Varsayılan demo şablon yanıtlar kullanır. Canlı bağlantı isteğe bağlıdır. |
| **Günlük ve haftalık özet** | Oturum kayıtlarını günlük ya da haftalık olarak özetle. |
| **Öğretici ve rehber** | İlk kullanımda etkileşimli turu aç veya rehberden istediğin bölüme dön. |
| **Gizlilik ve görünüm** | Bilgilendirme ekranını aç, dil ve temayı değiştir, yerel kayıt seçeneklerini incele. |

#### Kanıt ve model inceleme

| Sistem | Demoda ne yapabilirsin? |
|---|---|
| **CSV ile model değerlendirme** | 24 simüle örnek kaydı aç veya kendi CSV’ni seç. ROC-AUC, Brier ve ECE tarayıcıda hesaplanır. |
| **Kalibrasyon grafiği** | Tahmin aralıklarında modelin olasılığıyla gözlenen söz tutma oranını karşılaştır. |
| **Model, veri ve hatırlatma politikası** | Kanıt panelindeki model, ham veri, doğrulama ve hatırlatma bölümlerini incele. |

## Mimari ve model

LightGBM modelimizi LSApp kullanım olaylarından oluşturduğumuz simüle süre sözleriyle eğittik. Kaynak veri 292 kullanıcı, 87 uygulama ve 3.658.589 olay içeriyor. Model ağaçlarını ve JavaScript değerlendiriciyi tek HTML’ye paketledik. Tahmin, seçilen süreyi ve yerel oturum geçmişini kullanır.

![Sistem mimarisi](Gorseller/Visuals/architecture.png)

## Doğrulama ve pilot sonuçları

SözümSöz’ü **233 doğrulama testi dâhil 284 otomatik kontrolle** sınadık. Örneğin, aynı girdileri Python’daki modele ve tarayıcıdaki JavaScript değerlendiriciye verip sonuçlarını karşılaştırdık.

| Çevrimdışı model ölçümü | Sonuç |
|---|---:|
| Kronolojik test ROC-AUC (%95 güven aralığı) | 0,6383 [0,6304–0,6469] |
| Kişi bazlı çapraz doğrulama (medyan ROC-AUC) | 0,610 |
| Soğuk başlangıç ROC-AUC | 0,5961 |
| ECE / Brier | 0,0165 / 0,2353 |

Çevrimdışı değerlendirmede hatırlatma politikamız oturumların %12,3’ünde uyarı verdi, süre aşımlarının %24,5’ini yakaladı ve %96,9 kesinlik elde etti.

![Model ve hatırlatma ölçümleri](Gorseller/Visuals/model-metrics.png)

### Pilot ve etkisi

Pilotumuzda iki şeye baktık. Katılımcılar kalacakları süreyi daha sık düşünmeye başladı mı ve bu değişim oturum kayıtlarında nasıl göründü?

**%78 (18/23)** katılımcının söz tutma oranı pilot oturumlarının ikinci yarısında arttı. **224 oturumda** toplam söz tutma oranı ilk yarıda **%44 (49/111)**, ikinci yarıda **%65 (74/113)** oldu. Son ankette **19/23** katılımcı, uygulamayı açmadan önce ne kadar kalacağını daha sık düşündüğünü belirtti.

## Anketler ve pilot çalışma

| Çalışma | Özgün bağlantı | Depodaki kopya |
|---|---|---|
| Başlangıç anketi | [Aç](https://docs.google.com/forms/d/e/1FAIpQLSel2z5YIk5fF_rKRq5LePadvMqPJzDcUDbEGP2_b9o4TYWd3g/viewform?usp=preview) | [Görüntüle](Anketler/Surveys/Baslangic_Anketi%20-%20Baseline_Questionnaire.docx) |
| Başlangıç anketi sonuçları | [Aç](https://docs.google.com/document/d/1c-pI-uJ6aUQu9s4eTaGXgfD01w2hi-6ztQlrqvw-Qe4/edit?usp=sharing) | [Görüntüle](Anketler/Surveys/Baslangic_Anketi_Sonuclari%20-%20Baseline_Results.pdf) |
| Değerlendirme anketi | [Aç](https://docs.google.com/forms/d/e/1FAIpQLSe-q57Af6lTBEtNHSstWPucwQkhsNQHOCqNwf4JZMFszdAiyA/viewform?usp=preview) | [Görüntüle](Anketler/Surveys/Degerlendirme_Anketi%20-%20Followup_Questionnaire.docx) |
| Değerlendirme anketi sonuçları | [Aç](https://docs.google.com/document/d/1ZYAXJNFvL9lLWHWLl9GaFuUiCgEiXFP9CbJnTXZia10/edit?usp=sharing) | [Görüntüle](Anketler/Surveys/Degerlendirme_Anketi_Sonuclari%20-%20Followup_Results.pdf) |
| Pilot oturum kayıtları | [Aç](https://docs.google.com/document/d/15G8Apsv2lWXuIXK7XvPPJScjErKR5XExHUhKRjpgAT8/edit?usp=sharing) | [Görüntüle](Anketler/Surveys/Pilot_Oturum_Kayitlari%20-%20Pilot_Session_Records.pdf) |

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

---

# English

## SözümSöz (My Word Is My Bond)

**Before opening an app, choose how long you want to stay. When you finish, see whether you kept your promise.**

Samsung Innovation Campus AI · Cohort 18 · Capstone Group 5

Çağan Erdem Üstündağ and Begüm Somay · Instructor Eda Nur Saruhan

[**Open the live demo**](https://sozum-soz-demo.roanseahorse32.chatgpt.site/) · [Final presentation](Sunum/Presentation/S%C3%B6z%C3%BCmS%C3%B6z_Sunum.pdf) · [Download HTML](https://raw.githubusercontent.com/edasaruhan/SIC_AI_18_Capstone_Group_5/main/Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.html) · [QR code](Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.png)

<a href="https://sozum-soz-demo.roanseahorse32.chatgpt.site/"><img src="Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.png" width="112" alt="Live demo QR code"></a>

[Product and quick start](#what-is-sözümsöz) · [Working systems](#sözümsöz-features) · [Model and verification](#verification-and-pilot-results) · [Surveys and pilot study](#surveys-and-pilot-study)

## What is SözümSöz?

**“I’ll just check for two minutes.” How long do those two minutes usually last?** SözümSöz is an AI-powered digital wellbeing prototype that lets you choose a duration when opening an app and see how that decision played out when the session ends.

### The problem and our objective

In Türkiye, internet users aged 16 and over spend an average of **4 hours and 4 minutes** a day accessing the internet on mobile phones. We focused on a familiar moment within that time. We open an app for a quick check and stay longer than planned. Our goal is to help people set their own limit and make a deliberate choice about continuing. [We Are Social and Meltwater, Digital 2025, GWI data](https://wearesocial.com/wp-content/uploads/2025/02/GDR-2025-v2.pdf#page=81)

We ran a **baseline survey with 23 university students**. Of the 19 who planned a duration, **15** said they often or always went over it. **14 of 23** preferred a reminder before time ran out and wanted to decide for themselves whether to continue. These two findings shaped the time promise and the choice to continue.

### Our solution

**You choose the duration. SözümSöz helps you recognise when it might be worth pausing.** As you open an app, the model estimates the chance of keeping the promise for the duration you chose. A reminder appears when appropriate. At the end, you compare the actual session time with your promise and see your progress through your tree, badges, and summaries. In the same flow, the **Hook Score** describes the app’s attention-retaining design, while the **personal estimate** explains your time decision for that session.

## How do you use it? Live demo

[**Open the demo in your browser**](https://sozum-soz-demo.roanseahorse32.chatgpt.site/) and try this flow.

1. Open the live demo or open the HTML file in your browser.
2. Pick an app such as Instagram and choose how long you want to stay.
3. Review the Hook Score and time prediction, then start your promise.
4. End the session and review the outcome and your progress in Profile.

Open the tutorial on your first visit. The web demo simulates app sessions within the prototype.

![Decision flow](Gorseller/Visuals/decision-flow.png)

### Demo at a glance

![Screenshots of the time promise, session outcome, and Kintsugi tree](Gorseller/Visuals/readme-demo-preview.png)

From left to right, choose a duration, review the session outcome, and see the Kintsugi tree in your profile. These are product screenshots from our final presentation.

## SözümSöz features

### Working systems in the demo

Choose a duration, complete a simulated session, and explore the systems that turn each time promise into feedback and a next step.

#### Time decisions and sessions

| System | Try it in the demo |
|---|---|
| **Promise screen and duration options** | Choose an app, compare durations, and make your own promise. |
| **LightGBM estimate and duration recommendation** | See your estimated chance of keeping each promise and the recommended duration. |
| **Hook Score** | Review attention-retaining design features, such as infinite scroll, by app. |
| **Timer and timely reminders** | Start a simulated session and track its duration. When a reminder appears, you choose whether to continue. |
| **Session outcome and points** | End the session and compare your promised duration with your actual session time. |

#### Progress, motivation, and breaks

| System | Try it in the demo |
|---|---|
| **Status, History, and Charts** | Review your promise-keeping rate, streak, past sessions, and usage by app. |
| **Kintsugi tree, levels, and badges** | See how keeping promises changes your profile tree and earns badges. |
| **Challenges and rewards** | Review goals, progress, and the rewards tied to challenges. |
| **Friends** | Explore weekly goals and peer support through sample profiles. |
| **Break Bank** | Choose a short breathing, movement, or nature-sound break and start the player. |

#### Personal guidance, Coach, and settings

| System | Try it in the demo |
|---|---|
| **Recommendations and trend simulation** | Review recommendations in your profile and run an illustrative scenario based on your current trend. |
| **Coach and suggested questions** | Pick a question about your digital habits. The default demo uses template responses. Live connectivity is optional. |
| **Daily and weekly summaries** | Summarise session records by day or week. |
| **Tutorial and guide** | Start the interactive tour or revisit a section in the guide. |
| **Privacy and appearance** | Open the privacy notice, switch language or theme, and review local data options. |

#### Evidence and model inspection

| System | Try it in the demo |
|---|---|
| **CSV model evaluation** | Load 24 simulated sample rows or select your own CSV. ROC-AUC, Brier score, and ECE are calculated in the browser. |
| **Calibration chart** | Compare predicted probabilities with observed promise-keeping rates across probability bins. |
| **Model, data, and reminder policy** | Explore the model, raw data, verification, and reminder sections in the Evidence panel. |

## Architecture and model

We trained our LightGBM model on simulated time promises derived from LSApp usage events. The source data includes 292 users, 87 apps, and 3,658,589 events. We bundled the model trees and JavaScript evaluator into a single HTML file. Predictions use the selected duration and local session history.

![System architecture](Gorseller/Visuals/architecture.png)

## Verification and pilot results

We tested SözümSöz with **284 automated checks, including 233 verification tests**. For example, we compared the outputs of the Python model and browser JavaScript evaluator on the same inputs.

| Offline model measure | Result |
|---|---:|
| Chronological test ROC-AUC (95% confidence interval) | 0.6383 [0.6304–0.6469] |
| Grouped cross-validation (median ROC-AUC) | 0.610 |
| Cold-start ROC-AUC | 0.5961 |
| ECE / Brier | 0.0165 / 0.2353 |

In offline replay, our reminder policy alerted on 12.3% of sessions, caught 24.5% of overruns, and achieved 96.9% precision.

![Model and reminder metrics](Gorseller/Visuals/model-metrics.png)

### Pilot and impact

Our pilot looked at two questions. Did participants think about their intended duration more often, and what changed in the session records?

**78% (18/23)** of participants kept a higher share of their promises in the second half of the pilot. Across **224 sessions**, the overall share was **44% (49/111)** in the first half and **65% (74/113)** in the second. In the follow-up survey, **19/23** participants said they thought more often about how long they intended to stay before opening an app.

## Surveys and pilot study

| Study | Original link | Repository copy |
|---|---|---|
| Baseline questionnaire | [Open](https://docs.google.com/forms/d/e/1FAIpQLSel2z5YIk5fF_rKRq5LePadvMqPJzDcUDbEGP2_b9o4TYWd3g/viewform?usp=preview) | [View](Anketler/Surveys/Baslangic_Anketi%20-%20Baseline_Questionnaire.docx) |
| Baseline survey results | [Open](https://docs.google.com/document/d/1c-pI-uJ6aUQu9s4eTaGXgfD01w2hi-6ztQlrqvw-Qe4/edit?usp=sharing) | [View](Anketler/Surveys/Baslangic_Anketi_Sonuclari%20-%20Baseline_Results.pdf) |
| Follow-up questionnaire | [Open](https://docs.google.com/forms/d/e/1FAIpQLSe-q57Af6lTBEtNHSstWPucwQkhsNQHOCqNwf4JZMFszdAiyA/viewform?usp=preview) | [View](Anketler/Surveys/Degerlendirme_Anketi%20-%20Followup_Questionnaire.docx) |
| Follow-up survey results | [Open](https://docs.google.com/document/d/1ZYAXJNFvL9lLWHWLl9GaFuUiCgEiXFP9CbJnTXZia10/edit?usp=sharing) | [View](Anketler/Surveys/Degerlendirme_Anketi_Sonuclari%20-%20Followup_Results.pdf) |
| Pilot session records | [Open](https://docs.google.com/document/d/15G8Apsv2lWXuIXK7XvPPJScjErKR5XExHUhKRjpgAT8/edit?usp=sharing) | [View](Anketler/Surveys/Pilot_Oturum_Kayitlari%20-%20Pilot_Session_Records.pdf) |

## Privacy and demo scope

Time prediction, local session history, and CSV evaluation run in the browser. Live Coach access is optional and sends the relevant request to the selected provider when enabled. The web demo simulates sessions and uses sample friend profiles.

## Repository and coursework

The folders contain copies of the research materials, deployed demo, and current presentation. Dated coursework remains in its original locations.

| Deliverable | File |
|---|---|
| Literature, data and technology review | [Turkish PDF](Literat%C3%BCrTaramas%C4%B1S%C3%96Z%C3%9CMS%C3%96Z_Grup5.pdf) · [English PDF](LiteratureReview_MyWordIsMyBond_Group5.pdf) |
| Concept note and implementation plan | [Word](Group5_ConceptNoteandImplementationSubmission.docx) |
| Data preparation and model exploration | [Word](SozumSoz_Data_Preparation_and_Model_Exploration.docx) |
| Model refinement and testing | [PDF](Model%20Refinement_SozumSoz_Group5.pdf) |
| Deployment | [PDF](Deployment%20Submission.pdf) |
| Hackathon ML archive | [ZIP](sozumsoz_ml.zip) |

We withdrew the hackathon ROC-AUC figures of 0.881 and 0.784 because we could not reproduce them. The chronological test above evaluates the deployed model. [LSApp study](https://doi.org/10.1145/3447678)
