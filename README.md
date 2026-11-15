# SÖZÜM SÖZ · Grup 5
# My Word Is My Bond · Group 5

**Samsung Innovation Campus (SIC) AI, Cohort 18 · Dijital Bağımlılık Capstone, Yeşilay iş birliğiyle**
Eğitmen: Eda Nur Saruhan

[Türkçe](#türkçe) · [English](#english)

> **Son güncelleme / Last updated: 16 Kasım 2026.** Bu README, Kasım raporlarındaki
> (Data Preparation, Model Refinement, Deployment Submission) düzeltilmiş sayıları yansıtır.

---

## Türkçe

SÖZÜM SÖZ, kullanıcının bir uygulamayı açmadan önce kullanım süresine dair kısa bir **söz** vermesini ve sistemin bu sözün tutulma olasılığını geçmiş davranıştan **öğrenerek tahmin etmesini** esas alan yapay zekâ destekli bir özdenetim uygulamasıdır. Sistem, kullanıcıya ulaşılabilir süreler önerir ve gerektiğinde uygun zamanda hatırlatma sunar. Tahmin modeli **tamamen cihazın içinde** çalışır; sunucu yoktur, hiçbir kullanım kaydı dışarı gönderilmez. Proje, bu yılın **dijital bağımlılık** teması kapsamında yürütülen 18. dönem bitirme projesidir.

Bu depo beş rapor teslimi ile bir makine öğrenmesi arşiv paketini içerir:

1. **Literatür, Veri ve Teknoloji İncelemesi** (İngilizce + Türkçe) — literatür taraması, veri araştırması ve teknoloji değerlendirmesi
2. **Kavram Notu ve Uygulama Planı** — hedefler, yöntem, mimari, zaman planı, etik
3. **Veri Hazırlığı ve Model Keşfi** (Data Preparation & Model Exploration) — ham LSApp kaydından model tablosuna pipeline ve ilk ölçümler
4. **Model İyileştirme ve Test** (Model Refinement) — etiket kuralı (recent10), monotonik kısıt, kalibrasyon ve tarayıcıya bit-düzeyinde dağıtım
5. **Dağıtım Teklifi** (Deployment Submission) — seri hale getirme, sunum, güvenlik, izleme
6. `sozumsoz_ml.zip` — hackathon dönemi ML pipeline anlık görüntüsü (11 modül, referans koşu çıktıları; `results.json` median-kuralı eski koşudur, nihai sayılar raporlardadır)

> ⚠️ **Sayı düzeltmeleri:** Kavram Notu ve Literatür İncelemesi Ekim dönemine ait taslaklardır ve
> o dönemin geçici sayılarını taşır. Hackathon'da bildirilen **0,881 ve 0,784 ROC-AUC değerleri
> yeniden üretilememiş ve resmen geri çekilmiştir.** Geçerli sayılar aşağıdaki tabloda ve
> *Veri Hazırlığı* (Tablo 1: "concept note'a göre değişiklikler") ile *Model İyileştirme*
> raporlarındadır.

### Veri kaynağı

Analiz, **LSApp — Large Dataset of Sequential Mobile App Usage** (Aliannejadi et al., 2021) açık veri seti üzerinde yürütülmüştür. Veriler, katılımcıların Android telefonlarındaki uSearch uygulaması aracılığıyla onaylı biçimde toplanmıştır (9 Eylül 2017 – 17 Mayıs 2018). Ham dosya **3.658.589 tam olay kaydı** içerir (292 kullanıcı, 87 uygulama). Veri setinde gerçek söz, hatırlatma yanıtı veya müdahale sonucu bulunmadığından bunlar simüle edilmiş; gerçek sözlerle ölçüm için iki oturumlu bir **pilot planlanmıştır** (pilot henüz yapılmamıştır; bu depoda paylaşılan hiçbir sayı gerçek kullanıcı verisine dayanmaz).

### Öne çıkan bulgular

| Bulgu | Değer |
|---|---|
| Ham olay kaydı | 3.658.589 tam satır (292 kullanıcı · 87 uygulama · 76.247 oturum) |
| Sürekli uygulama ziyareti (temizlenmiş) | 311.752 (filtre sonrası 265.258) |
| Simüle edilebilen söz (yeterli geçmişi olan) | 116.936 söz · 259 kullanıcı |
| Simüle edilen sözlerin tutulma oranı | %50,6 |
| Lojistik regresyon ROC-AUC (keşif fazı, test) | 0,599 |
| LightGBM ROC-AUC (keşif fazı, kalibre, test) | 0,613 |
| **LightGBM ROC-AUC (dağıtılan varyant, kronolojik test)** | **0,6383** [0,6304–0,6469] |
| Soğuk başlangıç ROC-AUC (0–4 geçmiş ziyareti) | 0,5961 |
| Kalibrasyon (ECE / Brier, dağıtılan varyant) | 0,0165 / 0,2353 |
| Kişi bazlı 5-fold CV (medyan fold AUC) | 0,610 (±≈0,013) |
| JITAI hatırlatma politikası (top-%20 risk + sözün %80'i) | kırıkların %24,5'i yakalanıyor · uyarılan oturumların %12,3'ü · kesinlik %96,9 · medyan öne-alma 172 sn |
| Besleme türü uygulamalarla başlayan oturum payı | ~%30 |
| Görev amaçlı başlayıp feed/video uygulamasına varan oturumlar | %31 (karşılaştırma: diğer non-feed başlangıçlılarda %40 — bulgu nitelendirilmiştir) |

### Kullanılan teknolojiler

Python ve pandas (veri hazırlama) · lojistik regresyon / scikit-learn (açıklanabilir temel model) · LightGBM (ana tahmin modeli; monotonik kısıt, ~200 ağaç) · isotonic kalibrasyon · sağkalım analizi · **cihaz üstü dağıtım:** LightGBM ağaç JSON'u (≈558 KB) + saf JavaScript değerlendirici — sunucu, CDN ve TF.js **yok** (Python ↔ JS paritesi ölçüldü: maks |ΔP| 2,8e-7) · hazır büyük dil modeli (haftalık yapay zekâ koçu) · GitHub Actions CI ve 275 otomatik doğrulama kontrolü. Ayrıntılar sırasıyla *Veri Hazırlığı*, *Model İyileştirme* ve *Dağıtım* raporlarındadır.

---

## English

My Word Is My Bond is an AI-assisted self-control app built around a simple idea: before opening an app, the user makes a short **promise** about how long they intend to use it. The system **learns from past behavior** to predict how likely that promise is to be kept, suggests realistic durations, and offers a timely reminder when needed. The prediction model runs **entirely on the device**: there is no server and no usage record ever leaves the phone. The project is the Cohort 18 capstone carried out under this year's **digital addiction** theme.

This repository holds five report deliverables and one machine-learning archive package:

1. **Literature, Data and Technology Review** (English + Turkish)
2. **Concept Note and Implementation Plan** — objectives, methodology, architecture, timeline, ethics
3. **Data Preparation & Model Exploration** — the pipeline from the raw LSApp log to the model table, plus first measurements
4. **Model Refinement** — label rule (recent10), monotonic constraint, calibration and bit-exact browser deployment
5. **Deployment Submission** — serialization, serving, security, monitoring
6. `sozumsoz_ml.zip` — hackathon-era ML pipeline snapshot (11 modules + reference-run outputs; its `results.json` is the older median-rule run, the final figures live in the reports)

> ⚠️ **Number corrections:** The Concept Note and the Literature Review are October-stage drafts and
> still carry their interim figures. The **0.881 and 0.784 ROC-AUC values reported at the hackathon
> could not be reproduced and are formally withdrawn.** Valid figures are in the table below and in
> the *Data Preparation* report (Table 1: "changes relative to the concept note") and the
> *Model Refinement* report.

### Data source

The analysis runs on the **LSApp — Large Dataset of Sequential Mobile App Usage** open dataset (Aliannejadi et al., 2021). The data were collected with consent through the uSearch app on participants' Android phones (9 September 2017 – 17 May 2018). The raw file contains **3,658,589 complete event records** (292 users, 87 apps). Because the dataset has no real promises, reminder responses or intervention outcomes, these were simulated; a two-session **pilot with real promises is planned** (not yet conducted; no figure in this repository comes from real user data).

### Key findings

| Finding | Value |
|---|---|
| Raw event records | 3,658,589 complete rows (292 users · 87 apps · 76,247 sessions) |
| Continuous app visits (cleaned) | 311,752 (265,258 after filtering) |
| Simulated promises (sufficient history) | 116,936 promises · 259 users |
| Share of simulated promises kept | 50.6% |
| Logistic regression ROC-AUC (exploration, test) | 0.599 |
| LightGBM ROC-AUC (exploration, calibrated, test) | 0.613 |
| **LightGBM ROC-AUC (shipped variant, chronological test)** | **0.6383** [0.6304–0.6469] |
| Cold-start ROC-AUC (0–4 past visits) | 0.5961 |
| Calibration (ECE / Brier, shipped variant) | 0.0165 / 0.2353 |
| Person-level 5-fold CV (median fold AUC) | 0.610 (±≈0.013) |
| JITAI reminder policy (top-20% risk + 80% of promise) | catches 24.5% of breaks · 12.3% of sessions reminded · 96.9% precision · median lead 172 s |
| Share of sessions starting in feed-type apps | ~30% |
| Sessions starting on a task app that reach a social/video app | 31% (comparison: 40% of other non-feed starts — finding qualified) |

### Technologies

Python and pandas (data preparation) · logistic regression / scikit-learn (interpretable baseline) · LightGBM (main prediction model; monotonic constraint, ~200 trees) · isotonic calibration · survival analysis · **on-device deployment:** LightGBM tree JSON (~558 KB) + a pure-JavaScript evaluator — **no server, no CDN, no TF.js** (measured Python ↔ JS parity: max |ΔP| 2.8e-7) · a ready-made large language model (weekly AI coach) · GitHub Actions CI with 275 automated verification checks. Details in the *Data Preparation*, *Model Refinement* and *Deployment* reports.

---

## Deliverables / Teslim dosyaları

| File | Language | Format |
|---|---|---|
| `LiteratureReview_MyWordIsMyBond_Group5.docx / .pdf` | English | Word + PDF |
| `LiteratürTaramasıSÖZÜMSÖZ_Grup5.docx / .pdf` | Türkçe | Word + PDF |
| `Group5_ConceptNoteandImplementationSubmission.docx` | English | Word |
| `SozumSoz_Data_Preparation_and_Model_Exploration.docx` | English | Word |
| `Model Refinement_SozumSoz_Group5.docx / .pdf` | English | Word + PDF |
| `Deployment Submission.docx / .pdf` | English | Word + PDF |
| `sozumsoz_ml.zip` | — | ML pipeline arşivi / archive |

The same report files are also available under `deliverables/`.

## Team / Ekip

| Name | GitHub |
|---|---|
| Çağan Erdem Üstündağ | [@Caagan](https://github.com/Caagan) |
| Begüm Somay | – |

## Repository layout / Depo yapısı

```
SIC_AI_18_Capstone_Group_5/
├── README.md                                        bu dosya / this file
├── LiteratureReview_MyWordIsMyBond_Group5.*         English review (Word + PDF)
├── LiteratürTaramasıSÖZÜMSÖZ_Grup5.*                Türkçe inceleme (Word + PDF)
├── Group5_ConceptNoteandImplementationSubmission.docx
├── SozumSoz_Data_Preparation_and_Model_Exploration.docx
├── Model Refinement_SozumSoz_Group5.*               (Word + PDF)
├── Deployment Submission.*                          (Word + PDF)
├── sozumsoz_ml.zip                                  hackathon ML snapshot (see note above)
└── deliverables/                                    aynı rapor dosyaları / same report files
```

## Data and privacy / Veri ve gizlilik

The LSApp data files are **not** in this repository. Only aggregated results are published here, with no participant codes, app package names or exact timestamps. LSApp veri dosyaları bu depoda **yer almaz**; yalnızca toplulaştırılmış sonuçlar paylaşılır. The dataset's repository lists no explicit data licence, so the data are used for coursework analysis only; public access is not treated as permission for redistribution or commercial use. Uygulamanın kendisi de veriyi cihazda tutar: tahmin, kalibrasyon ve günlük kullanım kayıtları telefonun dışına çıkmaz; yapay zekâ koç özelliği yalnızca kullanıcı açıkça onay verirse çalışır.

## Main source / Ana kaynak

Aliannejadi, M., Zamani, H., Crestani, F., & Croft, W. B. (2021). *Context-aware target apps selection and recommendation for enhancing personal mobile assistants.* ACM Transactions on Information Systems, 39(3), Article 29. https://doi.org/10.1145/3447678
