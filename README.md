# Müşteri Segmentasyonu (K-Means)

Bir perakende şirketinin müşteri verisi üzerinde K-Means ile müşteri segmentasyonu yapan uçtan uca bir veri bilimi projesi: veri temizleme, özellik mühendisliği, küme sayısı seçimi, segment profilleme ve kampanya önerileri.

Tüm analiz [`customer_segmentation.ipynb`](customer_segmentation.ipynb) dosyasında, çıktılarıyla birlikte.

## Yönetici Özeti

**Amaç:** 2.236 müşteriyi davranışlarına göre gruplayıp her gruba uygun kampanya belirlemek.

**Yöntem:** Yaş, gelir, harcama, çocuk sayısı, alışveriş sıklığı ve müşteri süresi kullanılarak K-Means ile 4 segment oluşturuldu.

| Segment | Kişi | Profil | Kanal |
|---|---|---|---|
| **Lüks** | 530 | En yüksek gelir (78 bin $) ve harcama, çocuk yok | Katalog |
| **Sadık** | 589 | Orta-üst gelir, 1 çocuk, en eski müşteriler | Web |
| **Çocuklu** | 482 | Orta-alt gelir, ortalama 2 çocuk, düşük harcama | Mağaza |
| **Ekonomik** | 635 | En genç (37) ve en düşük gelirli grup | Mağaza |

**Öne çıkan bulgu:** İndirime en duyarlı gruplar, beklendiği gibi Ekonomik grup değil, **Çocuklu ve Sadık aileler**. Kampanyalara en çok yanıt veren grup ise **Lüks**.

**Öneriler:**
1. **Lüks:** Premium katalogla, indirim yerine özel ürün ve ayrıcalık sun.
2. **Sadık:** E-posta ile sadakat puanı ve kişiye özel indirim gönder.
3. **Çocuklu:** Mağaza içinde aile boyu paketler ve toplu alım indirimleri yap.
4. **Ekonomik:** Bütçe dostu temel ürünleri öne çıkar. İndirime düşük duyarlılık gösterdikleri için kampanya bütçesinin en azını bu gruba ayır.

**Sınırlama:** Silhouette skoru yaklaşık 0.21, yani segmentler arasında keskin sınırlar yok. Segmentler kesin kutular değil, eğilimler olarak yorumlanmalı.

## Adımlar
1. Veri yükleme ve ilk inceleme: 2.240 satır, 29 sütun. Sadece `Income`'da 24 eksik değer var.
2. Temizleme: `Income` medyanla dolduruldu, `Year_Birth < 1930` olan 3 kayıt ve `Income = 666666` olan 1 kayıt çıkarıldı. Kalan: **2.236 müşteri**.
3. Özellik mühendisliği: `Age`, `TotalSpent` (tüm `Mnt*` toplamı), `Children` (`Kidhome + Teenhome`), `TotalPurchases` (tüm `Num*Purchases` toplamı), `Tenure` (müşteri olunan gün sayısı).
4. Ölçeklendirme: 6 özellik `StandardScaler` ile standartlaştırıldı.
5. Küme sayısı: k=2..10 için elbow ve silhouette. Elbow'da net kırılma yok. Silhouette en yüksek k=2'de (0.32), k=3-10 arası 0.21-0.24. İş açısından anlamlı 4 grup verdiği için **k=4** seçildi.
6. `KMeans(n_clusters=4, random_state=42, n_init=10)`, silhouette = 0.21.
7. Segmentler küme numarasına göre değil profile göre isimlendirildi (en yüksek gelir → Lüks, en düşük gelir → Ekonomik, kalan ikisinden çocuk sayısı yüksek olan → Çocuklu).
8. Ürün ve kanal endeksleri (segment ortalaması / genel ortalama × 100), indirim duyarlılığı ve kampanya yanıtı.

| Segment | Kişi | Ort. gelir | Ort. harcama | Çocuk | Ort. indirimli alışveriş | İndirimli alışveriş payı | Kampanya yanıtı |
|---|---|---|---|---|---|---|---|
| Lüks | 530 | 78.0 bin $ | 1.404 $ | 0.1 | 1.1 | %6 | **%29** |
| Sadık | 589 | 59.1 bin $ | 810 $ | 1.1 | **3.7** | %17 | %13 |
| Çocuklu | 482 | 43.3 bin $ | 141 $ | 1.8 | **2.6** | **%27** | %6 |
| Ekonomik | 635 | 30.2 bin $ | 104 $ | 0.8 | 1.8 | %23 | %11 |

## Veri Seti
[Kaggle – Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis) (`marketing_campaign.csv`, 2.240 müşteri, 29 sütun).

CSV repoya eklenmedi. Notebook, aynı klasörde `marketing_campaign.csv` varsa onu, yoksa veriyi `kagglehub` ile Kaggle'dan otomatik indirir. Dosyanın ayırıcısı (sekme veya noktalı virgül) ve tarih formatı otomatik algılanır.

## Çalıştırma
```bash
pip install -r requirements.txt
jupyter notebook customer_segmentation.ipynb
```
Google Colab'da da doğrudan açılıp çalıştırılabilir.
