# SözümSöz

**Bir uygulamayı açmadan önce ne kadar kalacağını seç. Bitirdiğinde sözünün sonucunu gör.**

Samsung Innovation Campus AI · 18. dönem · Capstone Grup 5

Çağan Erdem Üstündağ ve Begüm Somay · Eğitmen: Eda Nur Saruhan

[Canlı demoyu aç](https://sozum-soz-demo.roanseahorse32.chatgpt.site/) · [Tek dosyalık HTML’yi indir](https://raw.githubusercontent.com/edasaruhan/SIC_AI_18_Capstone_Group_5/main/S%C3%B6z%C3%BCmS%C3%B6z.html) · [QR kodu](S%C3%B6z%C3%BCmS%C3%B6z.png) · [English](#english)

<a href="https://sozum-soz-demo.roanseahorse32.chatgpt.site/"><img src="S%C3%B6z%C3%BCmS%C3%B6z.png" width="124" alt="SözümSöz canlı demosunu açan QR kodu"></a>

## İlk sözünü ver

1. **Bir uygulama seç.** Demodaki menüden örneğin Instagram’a dokun.
2. **Süre belirle.** Kanca Skoru uygulamanın dikkati tutan tasarımına dair bir gösterge sunar. Model tablosu ise seçtiğin süreye ilişkin **söz tutma olasılığını** gösterir.
3. **Sözü başlat ve sonucu gör.** Sayaç ilerler, uygun durumda bir hatırlatma görünür. Oturumdan çıktığında sonucu **Durumum** ekranında izleyebilirsin.
4. **İlerlemene bak.** Profil’de tuttuğun sözler ağacına yansır. Arkadaşlar bölümü haftalık hedefi ve sosyal destek fikrini örnek profillerle gösterir.

**Öğretici** ilk kullanımda ekranları adım adım gösterir. Web demosu oturumları kendi içinde simüle eder. Yerel kullanım için HTML dosyasını indirip tarayıcıda açabilirsin.

## Model ve değerlendirme

SözümSöz, cihazda çalışan LightGBM tahminini, zamanında hatırlatmayı ve oturum sonucunu aynı akışta birleştirir. Eğitilen ağaçlar JSON olarak paketlenir ve tarayıcıdaki JavaScript değerlendiriciyle çalışır. LSApp veri setindeki **3.658.589 olay kaydı** 292 kullanıcı ve 87 uygulamayı kapsar. LSApp süre sözü kaydetmediği için eğitim ve çevrimdışı değerlendirmede süre sözleri simüle edilmiştir.

| Dağıtılan modelin çevrimdışı ölçümleri | Sonuç |
|---|---:|
| Kronolojik test ROC-AUC (%95 güven aralığı) | **0,6383** [0,6304–0,6469] |
| Kişi bazlı 5 katlı çapraz doğrulama (medyan ROC-AUC) | 0,610 |
| Soğuk başlangıç ROC-AUC | 0,5961 |
| ECE / Brier | 0,0165 / 0,2353 |

**Hatırlatma politikası**, çevrimdışı değerlendirmede oturumların **%12,3’üne** uyarı vererek ihlallerin **%24,5’ini** yakaladı. Uyarı verilen oturumlarda kesinlik **%96,9** idi. Bunlar yeniden oynatma ölçümleridir. Hatırlatmanın davranışı değiştirdiğini ölçmek için karşılaştırmalı saha değerlendirmesi gerekir.

**Kanıt paneli → Pilot karnesi** bölümünde **Örnek satırları yükle** düğmesiyle 24 simüle kayıt açılır. Panel, CSV’deki önceden üretilmiş söz tutma olasılığını (`pred_kept`) ve gerçekleşen sonucu (`kept`) karşılaştırarak ROC-AUC, Brier ve ECE’yi tarayıcıda hesaplar. Bu örnek, capstone sunumundaki pilot oturumlarından ayrıdır.

### Capstone pilot özeti

Sunum için derlenen oturum özetinde **23 katılımcı ve 224 oturum** yer aldı. Söz tutma oranı ilk yarıda **49/111 (%44)**, ikinci yarıda **74/113 (%65)** olarak hesaplandı. **18 katılımcının** oturum bazlı tutma oranı arttı. Ayrı değerlendirme anketinde **19/23** katılımcı, bir uygulamayı açmadan önce ayıracağı süreyi daha sık düşündüğünü bildirdi. Bulgular küçük bir öncesi–sonrası çalışmasını betimler. Katılımcı düzeyindeki kayıtlar bu güncellemeyle paylaşılmamıştır.

## Gizlilik ve kapsam

- Süre tahmini, oturum geçmişi ve CSV değerlendirmesi tarayıcıda işlenir. Hesap açmadan demo akışını deneyebilirsin.
- Koç, canlı bağlantı kapalıyken şablon yanıtlar kullanır. Kullanıcı canlı bağlantıyı etkinleştirirse ilgili istek yapılandırılan sağlayıcıya gider.
- Prototip dijital özdenetimi destekler. Android sistem düzeyindeki ekran süresi kontrolü ve klinik kullanım bu demo kapsamının dışındadır.

## Teslim dosyaları

İlk teslimler, ilgili dönemlerde gönderilen sürümler olarak depoda korunuyor. Aşağıdaki bağlantılar o dosyalara gider.

| Teslim | Dosya |
|---|---|
| Literatür, veri ve teknoloji incelemesi | [Türkçe PDF](Literat%C3%BCrTaramas%C4%B1S%C3%96Z%C3%9CMS%C3%96Z_Grup5.pdf) · [English PDF](LiteratureReview_MyWordIsMyBond_Group5.pdf) |
| Kavram notu ve uygulama planı | [Word](Group5_ConceptNoteandImplementationSubmission.docx) |
| Veri hazırlığı ve model keşfi | [Word](SozumSoz_Data_Preparation_and_Model_Exploration.docx) |
| Model iyileştirme ve test | [PDF](Model%20Refinement_SozumSoz_Group5.pdf) |
| Dağıtım | [PDF](Deployment%20Submission.pdf) |
| Hackathon dönemindeki ML arşivi | [ZIP](sozumsoz_ml.zip) |

Hackathon döneminde bildirilen **0,881 ve 0,784 ROC-AUC** değerleri yeniden üretilemedi ve geri çekildi. Dağıtılan model için yukarıdaki kronolojik test sonucu geçerlidir. LSApp ham verileri depoya eklenmemiştir. [LSApp araştırması](https://doi.org/10.1145/3447678)

## English

**SözümSöz (My Word Is My Bond)** is a browser-based digital wellbeing prototype. Pick an app and set a time promise, review an on-device estimate, then start the simulated session and see whether you kept your promise. The profile and example friend cards show how repeated promises can make progress visible.

[Open the demo](https://sozum-soz-demo.roanseahorse32.chatgpt.site/) and use **English** in the header. The standalone HTML includes the model and interface. The prediction and CSV evaluation run locally in the browser. Optional live coaching uses the provider the user configures.

The shipped LightGBM model’s chronological test ROC-AUC is **0.6383**, with **ECE 0.0165**. Training and offline policy evaluation use simulated duration promises derived from LSApp usage traces. The capstone pilot summary and the Evidence panel’s 24-row synthetic example are distinct. See the Turkish sections above for the study summary, validation metrics, and historical deliverables.
