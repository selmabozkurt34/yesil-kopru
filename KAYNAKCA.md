# Yeşil Köprü — Veri Kaynakçası

Bu dosya, prototipte gösterilen her sayının nereden geldiğini açıklar.
Üç tür veri vardır: **gerçek kaynaklı**, **demo (kurgu)** ve **varsayım**.

Son kontrol: 10 Aralık 2026.

---

## Kısa cevap: bütün verilerimiz gerçek mi?

**Hayır.** Sayıların bir kısmı gerçek kaynaklara dayanır, bir kısmı demo amaçlı üretilmiştir.
Jüri önünde bu ayrımı açıkça söylemek gerekir.

| Veri | Durum | Nerede görünür |
|---|---|---|
| Aracı katkısı %300–600 | **Gerçek** — TZOB aylık üretici–market fiyat farkı bültenleri | Ana sayfa, yöntem bölümü |
| Ürünün %53'ü tüketiciye ulaşmadan kayboluyor | **Gerçek** — TİSVA ve Hollanda Tarım Bakanlığı ağı derlemesi | Ana sayfa, giriş metni |
| Hal fiyatları (domates 30, elma 55, patates 28, portakal 45, salatalık 17, biber 65 TL/kg) | **Gerçek bültenlerden derlenmiş ortalama** — altı ürün için yuvarlanmış tek değer | "Hal fiyatıyla yan yana" tablosu |
| Platform fiyatları (domates 18,50 TL/kg vb.) | **Demo** — örnek üretici ilanları | Fiyat tablosu, ilanlar |
| Nakliye ücretleri (TL/ton) | **Demo** — örnek taşıyıcı tarifeleri | Eşleştirme, fiyat tablosu |
| Üretici/alıcı hesapları, isimler, siparişler | **Demo** — kurgu | Paneller |
| Puanlar ve yorumlar (4,6 / 4,5; 14 yorum) | **Demo** — örnek tohum verisi | Güven şeridi, profiller |
| İl koordinatları ve mesafe | **Gerçek** — 20 ilin koordinatı; mesafe haversine formülüyle hesaplanır | Alıcı paneli, taşıyıcı önerisi |
| Tasarruf formülü (+%350, ×4,5) | **Varsayım** — gerçek bandın orta değeri | Yöntem bölümü |
| Etki panosundaki ton/TL/eşleşme sayıları | **Demo** — oturum içi sayım | Ana sayfa |

---

## 1. Aracı katkısı: %300–600

Türkiye Ziraat Odaları Birliği (TZOB), her ay üretici fiyatı ile market fiyatını karşılaştırır.
2026 bültenlerindeki en yüksek farklar bu bandı doğrular:

| Ay | En yüksek fark | Ürün | Kaynak |
|---|---|---|---|
| Eylül 2026 | %633,4 | Limon | TZOB, 1 Ekim 2026 |
| Ekim 2026 | %999,2 | Limon | TZOB, 31 Ekim 2026 |
| Kasım 2026 | %517,5 | Limon | TZOB, 1 Aralık 2026 |
| Haziran 2026 | %379,3 | Elma | TZOB, 2 Temmuz 2026 |
| Aralık 2025 | %324,1 | Havuç | TZOB, 31 Aralık 2025 |

- **[1] TZOB — "Eylül ayında üretici market ile girdi fiyatlarında yaşanan değişimler", 1 Ekim 2026**
  https://www.tzob.org.tr/eylul-ayinda-uretici-market-ile-girdi-fiyatlarinda-yasanan-degisimler
- **[2] TZOB — "2025 yılı ve Aralık ayı üretici market ile girdi fiyatlarında yaşanan değişimler", 31 Aralık 2025**
  https://www.tzob.org.tr/2025-yili-ve-aralik-ayi-uretici-market-ile-girdi-fiyatlarinda-yasanan-degisimler
- **[3] TZOB — Mayıs 2026 raporu** (elma %388,5)
  https://www.tzob.org.tr/mayis-ayinda-uretici-market-ile-girdi-fiyatlarinda-yasanan-degisimler

**Not:** Bu farklar tek tek ürünler içindir ve üretici–market arasıdır; hal fiyatı ile market arasındaki fark daha küçüktür. Bu yüzden sitede +%350 (×4,5) **muhafazakâr orta değer** olarak kullanılır ve sonucun "alt sınır" olduğu yazılıdır.

---

## 2. İsraf: ürünün %53'ü sofraya ulaşmadan kayboluyor

- **[4] TİSVA (Türkiye İsrafı Önleme Vakfı), 2019/2020 raporları.** Türkiye'de üretilen meyve-sebzenin %53'ünün tarladan tüketiciye gidene kadar israf edildiği belirtilir. Vakfın 2020 "Sayılarla İsraf Raporu"nda aralık %25–40 olarak da verilir.
  Akademik aktarım: Dilekoğlu Çalca & Ateş (2022), *Tarım Ekonomisi Dergisi* 28(1)
  https://dergipark.org.tr/tr/download/article-file/2125291
- **[5] Agroberichten Buitenland (Hollanda Tarım Bakanlığı ağı), "Food loss in Türkiye puts pressure on prices, water, and food security", 23 Nisan 2026.** "Meyve-sebzelerde kayıp %53'e kadar çıkıyor, yılda 9,5 milyon ton."
  https://www.agroberichtenbuitenland.nl/actueel/magazines/agrospecials/2026/01/turkiye
- **[6] TÜBA — "Gıda, Su Kaybı ve İsrafı" raporu, 2024.** Kaybın hangi aşamalarda oluştuğu (üretim, hasat sonrası, işleme, dağıtım, tüketim).
  https://www.tuba.gov.tr/files/yayinlar/raporlar/TUBA-978-625-6110-08-3.pdf

**Dikkat:** Kaynaklar aynı sayıyı vermiyor (%25–40, %53, %12 genel tarımsal kayıp). Sitede en çok konuşulan **%53** kullanılıyor; sunumda "kaynaklara göre %25–53 bandı" demek daha güvenli.

---

## 3. Hal fiyatları tablosu

Tablodaki hal fiyatları, Eylül 2026 belediye hal bültenlerinden derlenen **yuvarlanmış ortalamalardır**; tek bir günün tek bir halinin fiyatı değildir.

| Ürün | Sitedeki değer | Karşılaştırma (gerçek bülten) |
|---|---|---|
| Domates | 30 TL/kg | Elmalı Toptancı Hali, 16 Eylül 2026: 27 TL/kg |
| Salatalık | 17 TL/kg | Elmalı, 16 Eylül 2026: 15 TL/kg |
| Biber | 65 TL/kg | Elmalı, 16 Eylül 2026: çarlı 70, dolma 40, sivri 80 TL/kg |
| Elma, patates, portakal | 55 / 28 / 45 TL/kg | Hal bülteni ortalaması (ürün ve tipe göre değişir) |

- **[7] Elmalı Toptancı Hali fiyat listesi derlemesi (16 Eylül 2026 ve 17 Ekim 2026)**
  https://www.karekod.org/blog/elmali-hal-fiyatlari
- **[8] T.C. Ticaret Bakanlığı — "Yaş Meyve ve Sebze Sektör Raporu", 2026** (üretim ve dış ticaret hacmi)
  https://ticaret.gov.tr/data/5b8700a513b8761450e18d81/2026%20Ya%C5%9F%20Meyve%20ve%20Sebze.pdf

**Uyarı:** Karekod gibi derleme siteleri belediye bültenlerini aktarır. Sunumdan önce fiyatı ilgili belediyenin kendi bülteninden bir kez doğrulamak en sağlam yol.

---

## 4. Yapı ve pazar analizi (savunma için arka plan)

- **[9] Rekabet Kurumu — "Yaş Sebze ve Meyve Sektör İncelemesi Nihai Raporu", 2022.** Tarladan tüketiciye zincirdeki aracılar, komisyon yapısı ve maliyet kalemleri. "Aracı neden var, kaldırılabilir mi?" sorusunun cevabı burada.
  https://www.tpf.com.tr/dosyalar/2022/05/yas-sebze-ve-meyve-sektor-raporu-nihai-rapor-yayinlanan-revize16-03-22-20220316161703231-pdf.pdf
- **[10] FAO — "Food Losses and Waste in Turkey: Country Report", 2013/2014.** Türkiye için ürün grubu bazında kayıp oranları.
  https://openknowledge.fao.org/server/api/core/bitstreams/9bd8458e-08bb-47e5-b467-ecdc71189b8d/content
- **[11] UNEP Food Waste Index 2024** — Türkiye'de hane başına 102 kg/kişi/yıl gıda israfı (TÜBA raporu üzerinden aktarım).

---

## 5. Demo veriler (kurgu olduğu açıkça belirtilmeli)

- 6 hazır kullanıcı (Ahmet, Zeynep ve diğerleri), 9 örnek arz, 7 taşıyıcı firma, 2 örnek sipariş.
- Ürün fiyatları ve nakliye tarifeleri: platformun nasıl çalıştığını göstermek için seçilmiş örnek değerler.
- Puanlar ve yorumlar: arayüzü göstermek için yazılmış örnek metinler. Gerçek müşteri geri bildirimi değildir.
- Etki panosu ve "bu oturumda kurtarılan ürün": demo oturumundaki eşleşmelerin sayımı.

Veriler tarayıcının `localStorage` alanında tutulur (`yesil-kopru-demo-v2`); sayfa yenilenince korunur, footer'daki "Demo verilerini sıfırla" bağlantısı temizler.

---

## Sunumda söylenecek tek cümle

> "İki temel istatistiğimiz gerçek: aracı katkısı TZOB'un 2026 üretici–market fiyat farkı bültenlerinden, israf oranı TİSVA ve uluslararası derlemelerden geliyor. Hal fiyatları Eylül 2026 bültenlerinden derlenmiş ortalamalar. İlanlar, fiyatlar ve puanlar ise demo verisi — platformun nasıl çalıştığını göstermek için."
