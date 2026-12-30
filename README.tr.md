<div align="center">

<img src="reports/figures/hero_banner.png" alt="Olist Satış Sonrası Operasyon DMAIC Kapak Görseli" width="100%" />

<br />

[![Language: English](https://img.shields.io/badge/LANGUAGE-ENGLISH-0A1628?style=for-the-badge)](README.md)
[![Dil: Türkçe](https://img.shields.io/badge/D%C4%B0L-T%C3%9CRK%C3%87E-008080?style=for-the-badge)](README.tr.md)

[![DMAIC Notebook'u Aç](https://img.shields.io/badge/NOTEBOOK-TEK%20BA%C5%9EINA%20%C3%87ALI%C5%9EAN%20DMAIC-D97706?style=for-the-badge&logo=jupyter&logoColor=white)](notebooks/olist_after_sales_dmaic.ipynb)
[![Yönetici Özeti](https://img.shields.io/badge/Y%C3%96NET%C4%B0C%C4%B0%20%C3%96ZET%C4%B0-RAPORU%20OKU-1B365D?style=for-the-badge)](reports/executive/executive_summary.md)

<h1>Satış Sonrası Operasyon, SLA &amp; DSAT Karar Sistemi</h1>

<h3>Yüzeysel Ortalamaların Ötesinde: Six Sigma DMAIC, &plusmn;3&sigma; SPC, Portekizce VoC Analitiği, Sızıntısız Makine Öğrenmesi, Fair Delta Karneleri &amp; 30-60-90 Günlük Aksiyon Planı</h3>

<p>
  <img src="https://img.shields.io/badge/Python-3.9+-3776AB?style=flat&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/ML%20Y%C4%B1%C4%9F%C4%B1n%C4%B1-LightGBM%20%2B%20SHAP%20%2B%20Sklearn-0F766E?style=flat" alt="ML Stack" />
  <img src="https://img.shields.io/badge/Six%20Sigma-DMAIC%202.55%CF%83%20%E2%86%92%203.0%CF%83%2B-1E8449?style=flat" alt="Six Sigma DMAIC" />
  <img src="https://img.shields.io/badge/ML%20Denetim%20Lift-3.66x%20(%C4%B0lk%20%2510%20%3D%20%2546.7%20Riskli%20GMV)-6D28D9?style=flat" alt="ML Audit Lift" />
</p>
<p>
  <img src="https://img.shields.io/badge/Veri%20Seti-Olist%2099.4B%20Ger%C3%A7ek%20Sipari%C5%9F-1B365D?style=flat" alt="Olist Veri Seti" />
  <img src="https://img.shields.io/badge/SPC-Kitagawa%20S%C3%BCre%C3%A7%20vs.%20Karma-C0392B?style=flat" alt="SPC Kitagawa" />
  <img src="https://img.shields.io/badge/VoC%20NLP-10.9B%20Portekizce%20DSAT%20Yorumu-B45309?style=flat" alt="Portekizce VoC" />
  <img src="https://img.shields.io/badge/%C3%87%C4%B1kt%C4%B1lar-11%20Grafik%20%2B%204%20Denetim%20CSV-334155?style=flat" alt="Çıktılar" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/Lisans-MIT-0EA5E9?style=flat" alt="MIT Lisansı" /></a>
</p>

</div>

---

## Proje Özeti

Bu çalışma, [Olist Brezilya E-Ticaret Veri Seti](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (2016–2018, 9 ilişkisel tablo, **99.441 gerçek sipariş**) üzerinde kurulmuş uçtan uca bir **Six Sigma DMAIC**, **İstatistiksel Süreç Kontrolü (SPC)**, **Portekizce Müşteri Sesi (VoC)** ve **Açıklanabilir Makine Öğrenmesi** karar sistemidir.

Müşteriler platformu tercih edip satın alma işlemini tamamlamasına rağmen, değerlendirilen siparişlerin **%14,69'u DSAT (1–2 yıldız)** ile sonuçlanmakta, **%1,24'ü** ise teslimata ulaşmadan iptal/tedarik edilememe (`canceled` / `unavailable`) nedeniyle kaybedilmektedir. Toplamda **R\$ 2,81 Milyon (%17,56 GMV)** risk altındadır. Tüm boru hattı tek başına sıfırdan çalışabilen tek bir Jupyter Notebook ([`notebooks/olist_after_sales_dmaic.ipynb`](notebooks/olist_after_sales_dmaic.ipynb)) içinde yer alır ve **1 Operation Manager + 3 Supervisor (Sales, After Sales, Care; her biri 20 temsilci)** için Pazartesi sabahı uygulanabilir aksiyonlar üretir.

---

## Neyi Ölçtük & Ne Başardık?

| Odak Alanı | Neyi Ölçtük? (Gerçek Olist Baz Durumu) | Ne Başardık? (Karar Sistemi Çıktısı) |
| :--- | :--- | :--- |
| **Müşteri Deneyimi & Ciro Riski** | **%77,07 CSAT** · **%14,69 DSAT** · **%73,97 FTR (Proxy)** · Toplam R\$ 16,01M GMV içinde **R\$ 2.811.093 (%17,56) Risk Altındaki Ciro** | Toplam DSAT'ı **%56,10 Gizli Zamanında DSAT** (`8.131` sipariş), **%28,57 Geç Teslimat** ve **%15,33 Teslim Edilemeyen** olarak 3 net sahiplik havuzuna ayırdık |
| **Teslimat & Süreç Yeteneği** | **%91,89 OTD** (**%8,11** SLA ihlali, **2,90σ**) · **%9,04** satıcı kargo limiti ihlali · **2,55σ** DSAT yeteneği (`146.899 DPMO`) | Müşteri kaybının kırıldığı **+3 → +4 gün SLA Uçurumu'nu** (`%19,12 → %61,25`, +42,13 pp çöküş) ve **%72,72 DSAT** üreten **4.967 erken anket** hatasını tespit ettik |
| **Süreç Kararlılığı (SPC)** | `+3σ` sınırını aşan 4 kriz ayı (`2017-11` %18,77, `2017-12` %16,39, `2018-02` %20,89, `2018-03` %22,80) | **Kitagawa ayrıştırmasıyla** tüm kriz aylarındaki artışın **%100+'ının** ürün/eyalet karmasından değil gerçek **süreç bozulmasından (Rate Effect)** geldiğini kanıtladık |
| **Portekizce VoC & Gizli Şikâyetler** | **10.944** yazılı DSAT siparişi (R\$ 2,16M riskli GMV); bunun **6.426'sı** *zamanında teslim edilen* siparişlerde | Şeffaf Portekizce tema sözlüğüyle yazılı şikâyetlerin **%53,16'sını** *After Sales*, **%17,32'sini** *Care* (Gizli Zamanında DSAT'ta **%26,64**!), **%6,97'sini** *Sales* sahiplenmesine bağladık |
| **Tahminleme & Dürüst Karar Kapısı** | Sıfır veri sızıntılı kronolojik 80/20 ayrım (`76.665` eğitim / `19.167` gelecek dönem testi) | Dürüst **Go / No-Go Kapısı**: Teslimat öncesi (`S1`, `0,6531 AUC`) için **NO-GO** (şeffaf kurallar); teslimat anı proaktif kurtarma (`S2`, `0,7219 AUC`, **3,66× Lift@%10**) için **GO** (en riskli %10 → **%36,60 DSAT** & **%46,69 Riskli GMV**) |
| **Adil Satıcı Yönetişimi & Etki** | Farklı mesafe, ağırlık ve kategorilerdeki **619 aktif satıcı** (>=30 değerlendirilen sipariş) | Vaka-karmasına düzeltilmiş **Fair Delta** karnesi (`-36,49 pp` en kötü sapma vs. `+12,45 pp` en iyi) + K-Means (`161` kronik riskli satıcı) + **60 Günlük Baz Senaryo: -3,52 pp DSAT (`%14,69 → %11,17`), yıllık R\$ 413K GMV koruması** (10× kurumsal ölçekte **R\$ 4,13M/yıl**) |

---

## Uçtan Uca DMAIC Karar Mimarisi

```mermaid
flowchart LR
    A["9 Ham Olist Tablosu\n(99.441 Sipariş · 2016-2018)"] --> B["Define\nSipariş Düzeyinde Birleştirme\nSıfır Satır Çoğalması"]
    B --> C["Measure\nSıfır-Mutasyon Denetimi\n3 Katmanlı KPI & Etki Büyüklüğü"]
    C --> D["Analyze\nSLA Uçurumu · ±3σ SPC\nKitagawa · Portekizce VoC"]
    D --> E["Improve\nSızıntısız ML (S0→S1→S2)\nSHAP · 3-Seviye Ağaç · Fair Delta"]
    E --> F["Control\nK-Means Personalar · What-If ROI\nHaftalık ±2σ/±3σ RAG Planı"]
    F --> G["Aksiyon Çıktıları\n4 Öncelikli Denetim CSV'si\n30-60-90 Günlük Plan"]
```

---

## Yönetici Soru & Cevapları (Veriye Dayalı Bulgular)

**S1. Siparişlerin %91,89'u zamanında teslim ediliyorsa, DSAT neden hâlâ %14,69 (R\$ 2,81M Riskli Ciro)?**  
> **Çünkü DSAT iki başlı bir yapıya sahip.** Geç teslimat DSAT riskini **5,86 kat** artırıyor (**%54,05** vs. zamanında **%9,22**); teslim edilemeyen siparişlerde ise DSAT **%78,2**'ye ulaşıyor. Ancak zamanında teslimat hacmi çok büyük olduğu için, **tüm DSAT'ın %56,10'u (8.131 sipariş; teslim edilen DSAT'ın %66,25'i)** aslında **zamanında teslim edilen siparişlerde** yaşanıyor. Sadece lojistiği düzeltmek memnuniyetsizliğin yarısından fazlasını açıkta bırakır.

**S2. Bir gecikme tam olarak kaçıncı günde müşteri kurtarmayı imkânsız hâle getiriyor?**  
> **Vadedilen tarihten sonraki +3. ve +4. gün arasında.** 1–3 gün geciken siparişlerde DSAT **%19,12** (CSAT %66,27) düzeyinde kalıyor — proaktif iletişim hâlâ müşteriyi geri kazanabiliyor. **4–7 gün** bandında ise DSAT tek adımda **+42,13 pp** sıçrayarak **%61,25**'e (CSAT %27,92) çöküyor ve 7 günden sonra **%78,15–%78,79** seviyesinde kilitleniyor.

**S3. Kasım 2017 (Black Friday) ve Şubat–Mart 2018'deki DSAT patlamaları ürün/bölge karmasından mı yoksa operasyonel bozulmadan mı kaynaklandı?**  
> **%100 gerçek süreç bozulmasından.** Hem eyalet (`customer_state`) hem kategori (`primary_category_en`) boyutunda uygulanan simetrik Kitagawa ayrıştırması, `+3σ` sınırını aşan 4 ayın tamamında artışın **%100+'ının** segment içi performans düşüşünden (**Rate Effect**) geldiğini kanıtladı (ör. `2018-03`: eyalet bazında **+8,30 pp Rate** vs. **-0,34 pp Mix**).

**S4. Zamanında teslim edilen siparişler neden 1 yıldız alıyor ve sorumluluk hangi ekipte?**  
> Veride üç somut kök neden net biçimde ayrıştı:
> 1. **Çoklu Satıcı / Bölünmüş Kargo (`n = 1.261`):** Kayıtlı SLA ihlali yalnızca **%1,35** olmasına rağmen DSAT **%47,18**'e fırlıyor — müşteri ilk paketi alıp diğer ürünlerin eksik kaldığını düşünüyor (`order_item_count` global SHAP #2 sürücü).
> 2. **Teslimattan Önce Gönderilen Anketler (`n = 4.967`):** Siparişlerin yaklaşık %5'inde değerlendirme anketi paket müşteriye ulaşmadan önce tetiklenmiş ve DSAT **%72,72** olmuş.
> 3. **Ürün & Paketleme Kusurları (Portekizce VoC):** Zamanında teslim edilen yazılı DSAT şikâyetlerinde (`n = 6.426`) **Care** ekibinin payı **%26,64**'e yükseliyor (`Yanlış/Eksik Ürün` %17,57 + `Kusurlu/Hasarlı` %9,07; **R\$ 361,9K** riskli GMV). En yüksek gizli DSAT oranları `office_furniture` (**%18,60**) ve `bed_bath_table` (**998 gizli DSAT siparişi**) gibi hacimli kategorilerde yoğunlaşıyor.

**S5. Makine öğrenmesi proaktif kurtarmada gerçekten işe yarıyor mu, yoksa kural tabanlı sistem mi seçilmeli?**  
> **Teslimat öncesi şeffaf kurallar, teslimat anında kalibre ML.** Zaman-sıralı holdout testinde (`n = 19.167`) teslimat öncesi model (`S1`) **0,6531 AUC** ile tek başına otomasyon için **NO-GO** aldı (burada satıcı kargo limiti ihlali + çoklu satıcı kuralları daha şeffaf). Teslimat anı modeli (`S2`, yorum oluşmadan hemen önce) ise **0,7219 AUC**, **0,3305 PR-AUC** (baz oranın 3,41 katı) ve **+%14,17 Brier Skill** ile **GO** aldı: en riskli **%10** siparişe müdahale etmek toplam DSAT'ın **%36,60'ını (3,66× Lift)** ve Risk Altındaki Ciro'nun **%46,69'unu** yakalıyor.

**S6. Uzak eyaletlere ağır ürün gönderen satıcıları haksız yere cezalandırmadan nasıl ölçebiliriz?**  
> **Vaka-karmasına göre düzeltilmiş Fair Delta (`Beklenen DSAT − Gerçek DSAT`) ile.** Mesafe, eyalet, ağırlık, hacim ve kategori zorluğuna göre kalibre edilen out-of-fold beklentilerle **619 aktif satıcı** denetlendi: **100 satıcı** gerçek süreç açığı gösteriyor (en kritik satıcı: **%59,81 gerçek vs. %23,32 beklenen**, Fair Delta **-36,49 pp**), **220 satıcı** ise zorluk derecesinin üzerinde performans sergiliyor (~700 km rotalarda **%0,00 DSAT** başaran en iyi uygulamalar dâhil).

---

## Görsel Bulgular Vitrini (Gerçek 300 DPI Çıktılar)

### 1. Temel KPI Karnesi & İki Başlı DSAT Paradoksu
![KPI Karnesi ve İki Başlı DSAT Paradoksu](reports/figures/fig02_kpi_baseline_and_paradox.png)
*Sol: Baz operasyonel karne (`%91,9 OTD`, `%77,1 CSAT`, `%74,0 FTR Proxy`, `%17,6 Riskli GMV`, `%14,7 DSAT`). Sağ: Neden hem After Sales (`%54,1` geç teslimat DSAT oranı) hem de Care (`%56,1` gizli zamanında DSAT hacim payı) birlikte hareket etmeli.*

### 2. +3 → +4 Gün SLA Uçurumu & Six Sigma Süreç Yeteneği
![SLA Uçurumu ve Six Sigma Yeteneği](reports/figures/fig05_sla_cliff_and_capability.png)
*Sol: 1–3 gün gecikmede kurtarılabilir kalan DSAT (`%19,1`), 4–7 günde `+42,1 pp` çöküşle `%61,3`'e sıçrıyor. Sağ: SLA (`2,90σ`), DSAT (`2,55σ`) ve FTR başarısızlığı (`2,14σ`) için DPMO ve Sigma seviyeleri.*

### 3. Six Sigma `±3σ` SPC `p-Chart` & Kitagawa Kök Neden Ayrıştırması
![SPC p-Chart ve Kitagawa Ayrıştırması](reports/figures/fig06_spc_pchart_and_kitagawa.png)
*Sol: `2017-11`–`2018-03` arasındaki 4 üst `+3σ` kriz ayı ve `2018-04` sonrası kalıcı iyileşme rejimi. Sağ: Her kriz ayında artışın %100+'ının vaka karmasından değil süreç bozulmasından (Rate Effect) geldiğinin kanıtı.*

### 4. Açıklanabilir ML: Global SHAP Etkileri & Saha Karar Ağacı (`max_depth=3`)
![SHAP ve Operasyon Karar Ağacı](reports/figures/fig09_shap_and_operations_tree.png)
*Sol: Teslimat anı DSAT tahmininde en baskın 12 SHAP sürücüsü (`delivery_delay_days` `0,183`, `order_item_count` `0,181`, `total_lead_days` `0,177`, `seller_hist_dsat_rate` `0,172`). Sağ: Supervisor'ların sahada 5 saniyede okuyabileceği 3 seviyeli risk ağacı.*

### 5. Vaka-Karmasına Düzeltilmiş Fair Delta Karnesi & Proaktif Denetim Lift Eğrisi
![Fair Delta Karnesi ve Denetim Lift Eğrisi](reports/figures/fig10_fair_delta_and_audit_lift.png)
*Sol: 619 aktif satıcının beklenen vs. gerçek DSAT dağılımı (`100` Kritik Denetim, `299` Beklentiye Paralel, `220` En İyi Uygulama). Sağ: En riskli %10 siparişe müdahale ile `%36,6` DSAT (`3,66× Lift`) ve `%46,7` Riskli GMV yakalama.*

### 6. Gözetimsiz Satıcı Personaları & Karşı-Olgusal (What-If) Etki Köprüsü
![Satıcı Personaları ve What-If Köprüsü](reports/figures/fig11_personas_and_whatif_bridge.png)
*Sol: K-Means (`k=2`, Silhouette `0,268`) ile `%21,0 DSAT` ve `R$ 724K` riskli GMV üreten `161` kronik ihlalci satıcının `458` güvenilir ortaktan (`%9,5 DSAT`) ayrıştırılması. Sağ: 30/60/90 günlük senaryolarda DSAT düşüşü ve yıllık korunan GMV.*

---

## Sonuç & Pazartesi Sabahı Özet Eylem Planı

Bu çalışma, e-ticarette **satış sonrası memnuniyetsizliğin tek bir ekibin sorunu olmadığını** verilerle ortaya koymaktadır. Genel ortalamaların arkasına bakıldığında üç yüksek etkili gerçek öne çıkar: keskin **+3 → +4 gün teslimat uçurumu**, çoklu satıcı bölünmeleri ve ağır kategori kusurlarının tetiklediği **%56,1'lik gizli zamanında DSAT havuzu** ve sıfır maliyetle kapatılabilecek **4.967 erken anket hatası**.

Önceliklendirilmiş **30–60–90 Günlük Yol Haritası** uygulandığında — 1. günde anket tetikleme hatasının düzeltilmesi, kalibre `S2` İlk-%10 kurtarma kuyruğunun 50/50 A/B pilotuyla devreye alınması, bölünmüş kargo SMS bildirimleri, en olumsuz Fair Delta satıcılarının denetimi ve haftalık `±2σ`/`±3σ` RAG kontrol planı — 60 günlük Baz Senaryoda **DSAT'ta -3,52 pp düşüş (`%14,69 → %11,17`)**, **CSAT'ta %79,71'e yükseliş** ve Olist örneklem ölçeğinde yıllık **R\$ 413K** (10× kurumsal ölçekte **R\$ 4,13M/yıl**) GMV koruması öngörülmektedir.

---

## Klasör Yapısı & Aksiyona Hazır Çıktılar

```text
olist-after-sales-ops-analytics/
├── README.md                                 # İngilizce vitrin özeti
├── README.tr.md                              # Türkçe vitrin özeti (bu dosya)
├── LICENSE                                   # MIT Lisansı
├── requirements.txt                          # Sabitlenmiş Python bağımlılıkları
├── .gitignore
├── data/
│   ├── raw/                                  # Kaggle'dan indirilen 9 orijinal Olist CSV'si
│   └── processed/                            # df_clean.parquet, df_feat.parquet
├── notebooks/
│   └── olist_after_sales_dmaic.ipynb         # 57 hücrelik tek başına çalışan DMAIC notebook (0 hata)
└── reports/
    ├── figures/                              # hero_banner.png + 11 adet 300 DPI çok panelli grafik
    ├── tables/                               # 4 adet aksiyona hazır denetim CSV'si
    └── executive/
        └── executive_summary.md              # Yönetici özeti (İngilizce)
```

### Denetim Tabloları (`reports/tables/`)
- [`priority_sellers_fair_scorecard.csv`](reports/tables/priority_sellers_fair_scorecard.csv) — 619 aktif satıcı (>=30 sipariş) için Fair Delta performans karnesi.
- [`high_dsat_categories_audit.csv`](reports/tables/high_dsat_categories_audit.csv) — %95 Wilson güven aralıklı kategori DSAT Pareto tablosu.
- [`ontime_hidden_dsat_care_themes.csv`](reports/tables/ontime_hidden_dsat_care_themes.csv) — Zamanında teslim edilen gizli DSAT siparişlerinin Portekizce VoC tema dağılımı.
- [`ml_proactive_recovery_queue.csv`](reports/tables/ml_proactive_recovery_queue.csv) — Kalibre `S2` risk skoruna göre önceliklendirilmiş ilk 500 holdout siparişi.

---

## Tekrar Çalıştırma Adımları

```bash
# 1. Repoyu klonlayın, sanal ortamı oluşturun ve bağımlılıkları kurun
git clone https://github.com/myslyurt/olist-after-sales-ops-analytics.git
cd olist-after-sales-ops-analytics
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 2. Olist CSV dosyalarını data/raw/ klasörüne indirin
curl -fL -o data/raw/brazilian-ecommerce.zip \
  https://www.kaggle.com/api/v1/datasets/download/olistbr/brazilian-ecommerce
unzip -o data/raw/brazilian-ecommerce.zip -d data/raw/

# 3. Tek başına çalışan notebook'u baştan sona çalıştırın (Restart & Run All)
jupyter nbconvert --to notebook --execute --inplace notebooks/olist_after_sales_dmaic.ipynb
```

---

## Şeffaflık & Metodolojik Sınırlar

- **Santral (ACD/CTI) Verisi Yoktur:** Gerçek ses/chat AHT, ACW, ASA, transfer oranı ve telefon FCR'ı Olist verisinde yer almadığı için bilinçli olarak hesaplanmamıştır.
- **Parametrik 60 Temsilci Simülasyonu:** 1 Operation Manager + 3 Supervisor × 20 Temsilci kapasite/maliyet modeli, gerçek Olist sipariş hacimleri üzerine kurulmuş değiştirilebilir bir simülasyondur; hem `1×` örneklem ölçeği hem `10×` kurumsal ölçek şeffafça raporlanır.
- **Kural Tabanlı Portekizce VoC Sözlüğü:** Doğrudan ham yorum örnekleriyle doğrulanmış açık Portekizce desenler kullanır; yazılı DSAT yorumlarının **%22,55'i** zorlama etiketleme yapılmadan `Genel / Sınıflandırılmamış` olarak bırakılmıştır.

---

## Lisans

Bu projenin kodu, notebook dosyası ve analiz çıktıları [MIT Lisansı](LICENSE) altında paylaşılmıştır. Olist Brezilya E-Ticaret veri seti, Kaggle üzerinden Olist tarafından sunulan orijinal [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) lisansına tabidir.
