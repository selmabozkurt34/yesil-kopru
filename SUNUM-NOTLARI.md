# Jüri Sunum Notları — Yeşil Köprü

Bu dosya, 6 dakikalık demo sunumu, muhtemel jüri soruları, **veri kaynakçası** ve prototipten ürüne geçiş planı için hazırlanmıştır. Sürüm: **v5 (Aralık 2026)**.

> Tam veri kaynakçası: [KAYNAKCA.md](./KAYNAKCA.md). Bu dosyadaki 4. bölüm onun sunum için kısaltılmış halidir.

---

## 0. Demo öncesi 5 dakikalık hazırlık

| Adım | Neden |
|---|---|
| Tarayıcıda canlı linki açın: `selmabozkurt34.github.io/yesil-kopru` | Dosya indirmeden, jürinin kendi telefonundan da açılabilir |
| Footer'daki **"Demo verilerini sıfırla"** ile temiz tohum verisine dönün | Sayaçlar, siparişler ve yorumlar demo günü taze ve tutarlı görünür |
| **İki gerçek hesap** hazırlayın (bir üretici, bir alıcı) | Demo hesaplar **işlem yapamaz** — sadece gezinme içindir |
| Üretici hesabına önceden **profil fotoğrafı ve kapak** yükleyin | Herkese açık profil turunda boş görünmesin |
| İki farklı sekmede giriş yapın (üretici / alıcı) | Sipariş onayı ve durum ilerletme iki rolde aynı anda gösterilebilir |
| Footer'daki **"Bilinen eksikler"** penceresini bir kez açıp okuyun | Jüri "eksikler neler?" diye sorarsa hazır ve dürüst bir liste var |
| İnternet yedeği: `yesil-kopru.html` dosyasını masaüstünde açık tutun | Yazı tipleri de dahil her şey dosyaya gömülüdür; internet gerekmez |

> **Kritik:** `ahmet@greenbridge.tr` / `zeynep@greenbridge.tr` hesapları vitrin içindir. Alım-satım, arz yayınlama, sipariş güncelleme ve puan verme bu hesaplarda engellidir. Sunum sırasında işlem gösterecekseniz **kendi açtığınız hesapları** kullanın.

---

## 1. Altı dakikalık demo senaryosu

| Süre | Ne yapılır | Ne söylenir |
|---|---|---|
| 0:00–0:35 | Ana sayfa | "Ürün tarladan markete gelene kadar aracılar yüzünden %300–600 fiyatlanıyor, meyve-sebzenin %53'ü israf oluyor. Yeşil Köprü bu zinciri tek doğrudan eşleştirmeye indiriyor." |
| 0:35–1:10 | "Hal fiyatıyla yan yana" tablosu | "Bu rakamlar bizim varsayımımız değil: Eylül 2026 hal bültenlerinden derledik. Domates halde ₺30, platformda ürün + nakliye ₺19,17 — %36 daha düşük." |
| 1:10–1:35 | "Tasarruf nasıl hesaplanıyor?" bölümü | "Formül ekranda: geleneksel fiyat = ürün bedeli × 4,5. Bu, TZOB bültenlerindeki %300–600 bandının **orta** değeri; yani gösterdiğimiz tasarruf alt sınır." |
| 1:35–2:00 | **Güven şeridi** + "Köprünün etkisi" panosu | "Üretici ve taşıyıcı ortalama puanları burada. Sayaçlar süslü değil: her tamamlanan işlemle artıyor. Pilot hedefi 60 ton." |
| 2:00–2:40 | Demo hesapla **Alıcı (Zeynep)** girişi → panel turu | "Kategori, il, sıralama ve canlı arama; tazelik rozetleri, gerçek mesafeye göre sıralama. Demo hesapta işlem kapalı, o yüzden kendi hesabıma geçiyorum." |
| 2:40–3:15 | Gerçek alıcı hesabıyla **Eşleştir** → miktarı düşür | "Tüm arzı almak zorunda değil; kalan miktar ilanda kalır. Ürün + nakliye, tasarruf ve formül aynı ekranda." |
| 3:15–3:50 | **Alım-Satımı Onayla** → Sipariş Takibi → **Onay Bekliyor** → **Siparişi Onayla** | "Sipariş doğrudan yola çıkmıyor: önce alıcı onaylıyor. Yola çıkmadan önce iki taraf da iptal edebiliyor; iptaller ayrı sekmede duruyor. Onaydan sonra demo otomasyonu devreye giriyor: sipariş 20 saniye içinde kendiliğinden teslim ediliyor, sayaç kartın üstünde." |
| 3:50–4:30 | Sipariş kartını izle (otomatik) | "Durum akışı dört adım: Eşleştirildi → Yükleniyor → Yolda → Teslim Edildi. Adımları normalde doğru taraf ilerletiyor; sunum için otomasyon açık, 16 saniyede teslim edildi. İsterseniz düğmelerle elle de ilerletilebilir." |
| 4:30–5:10 | **Puan ve yorum** formu → gönder → yorum kartı | "Teslimat bitmeden puan verilemiyor: yorumlar doğrulanmış teslimattan geliyor. Yıldızı seçince etiket canlı yazıyor. Üretici her yoruma bir kez yanıt verebiliyor; yanıt yorumun altında girintili duruyor." |
| 5:10–5:35 | **Herkese açık üretici profili** | "Bunu giriş yapmadan da açabilirsiniz: kapak, profil fotoğrafı, ortalama puan, yıldız dağılımı ve yorumlar. Alıcı, üreticiye güvenip güvenmeyeceğine buradan karar veriyor." |
| 5:35–6:00 | Kapanış | Kapanış cümlesi (aşağıda) |

**Göstermeden anlatılacaklar (zaman kalırsa):** güçlü şifre şartları, alan bazlı hata mesajları, profil düzenlemenin şifreyle açılması, bildirim sayacı, klavyeyle "İçeriğe atla", modal odak tuzağı ve `prefers-reduced-motion` desteği. Bunlar "demo değil, ürün" hissini veren detaylardır.

---

## 2. Muhtemel jüri soruları ve cevaplar

1. **"Bu tür platformlar zaten var, farkınız ne?"**
   Pazaryeri kısmı yeni değil; farkımız **entegre lojistik eşleştirmesi + israf odağı + doğrulanmış değerlendirme**. Güzergâh ve kapasiteye göre taşıyıcıyı sistem öneriyor, kısmi alım destekliyor ve tasarrufu ölçülebilir metrikle gösteriyoruz. Puanlar yalnızca teslimattan sonra verilebiliyor.

2. **"Tasarruf hesabı nereden geliyor? +%350 ne demek?"**
   TZOB'un aylık üretici–market fiyat farkı bültenlerindeki %300–600 bandının orta değeri. Eylül 2026'da limonda %633,4, havuçta %337,8 fark var. Formül ana sayfada adım adım: `geleneksel = ürün bedeli × 4,5`. Muhafazakâr olduğu ve sonucun alt sınır sayıldığı ekranda yazılı.

3. **"Verileriniz gerçek mi?"**
   Üç grup var. **Gerçek:** %300–600 (TZOB bültenleri), %53 israf (TİSVA ve Hollanda Tarım Bakanlığı ağı derlemesi), hal fiyatları (Eylül 2026 belediye bültenleri), il koordinatları. **Demo:** üretici ilanları, fiyatlar, taşıyıcı tarifeleri, kullanıcılar, puanlar. **Varsayım:** ×4,5 katsayısı. Ayrım [KAYNAKCA.md](./KAYNAKCA.md) içinde tek tek yazılı. (Bkz. bölüm 4.)

4. **"Dijital okuryazarlığı düşük çiftçi bunu kullanır mı?"**
   Üç ayaklı plan: SMS/telefonla arz girişi, köy muhtarlığı ve kooperatif iş birliği, sahada destek ekibi. Arayüz tek ekranda arz girişi yapacak kadar sade; kayıt dışında zorunlu alan yok.

5. **"Sayfayı yenilersem veriler gidiyor mu?"**
   Hayır, `localStorage` ile kalıcı: arzlar, siparişler, yorumlar ve oturum korunuyor. Footer'daki sıfırlama bağlantısı temiz tohum verisine döndürür.

6. **"Güven nasıl sağlanıyor? Para nasıl korunuyor?"**
   Escrow modeli: ödeme teslim onayına kadar havuzda tutulur, uyuşmazlıkta platform karar süreci işler. Siparişin alıcı onayı olmadan yüklemeye geçmemesi bunun demo karşılığı. Değerlendirme puanları ikinci ayak: puan yalnızca teslim edilmiş siparişten gelebiliyor.

7. **"Yorumlar sahte olabilir mi, puanı şişirirler mi?"**
   Bugünkü demoda yorumlar tohum verisidir; bunu saklamıyoruz. Üründe kural şu: yorum yalnızca tamamlanmış siparişte açılır, sipariş numarasıyla bağlanır, aynı sipariş için tek yorum yazılır ve taraflar birbirini yalnızca bir kez puanlar. Üretici yanıtı da tek ve silinemez. İleride ağırlıklı ortalama ve şüpheli puan incelemesi eklenir.

8. **"Profil fotoğrafı ve kapak yüklemesi neden var? Kişisel veri sorunu değil mi?"**
   Güven için gerekli: alıcı, ürünü kimin gönderdiğini görüyor. Yükleme sınırlı: 5 MB üstü reddedilir, görsel tarayıcıda kırpılıp küçültülür (fotoğraf 320 px kare, kapak 1200×375). Üründe açık rıza metni, silme hakkı ve sunucu tarafı doğrulama eklenir; şu an dosya cihazdan çıkmıyor.

9. **"Gerçek üretimde ölçeklenir mi? Neden tek dosya?"**
   Tek dosya bilinçli bir **sunum tercihi**: internet olmadan, kurulum yapmadan çalışsın diye. Üretimde aynı akışlar Supabase/Firebase + kimlik doğrulama + SMS servisiyle çalışır (geçiş tablosu aşağıda).

10. **"Kaç kullanıcıyla test ettiniz?"**
    Dürüst cevap: bu aşamada saha testi yok. Yaptığımız: akışların uçtan uca doğrulanması, erişilebilirlik kontrolleri, dar ekran (375 px) kontrolleri ve hal fiyatı karşılaştırmaları. Pilot planı tek ilde 50 üretici.

11. **"İsrafı gerçekten azaltıyor mu, yoksa iddia mı?"**
    Mekanizma şu: ürün alıcıya doğrudan gidiyor, kısmi alım küçük partilerin satılmasını sağlıyor ve tazelik rozetleri bekleme süresini görünür kılıyor. Etki panosu bu metrikleri tutuyor. Ama saha verisi henüz yok — bunu pilot ölçecek.

12. **"Gelir modeliniz sürdürülebilir mi?"**
    Tamamlanan işlemden %2–3 komisyon + taşıyıcıdan sefer başına küçük hizmet payı. Kayıt, arz yayınlama ve arama ücretsiz — platform yalnızca değer oluştuğunda kazanıyor.

13. **"Siparişler kendiliğinden mi ilerliyor?"**
    Sunum için açtığımız bir demo otomasyonu: alıcı onayından sonra 0–16 saniye arasında Yükleniyor, Yolda ve Teslim Edildi adımları kendiliğinden yazılır. Normalde her adımı ilgili taraf düğmeyle ilerletir (üretici yükler ve yola çıkarır, alıcı teslimi onaylar). Otomasyon yalnızca onaylanmış siparişte çalışır; iptal edilen siparişte durur ve kayıt geçmişinde "demo otomasyonu" notuyla görünür.

14. **"Neden bu iller / bu ürünler?"**
    Marmara–Akdeniz hattı Türkiye'nin en yoğun taze sebze-meyve koridoru; 20 il ve 20 ürün demo verisi bu koridordan seçildi. Pilot için tek il + 5 ürün yeterli.

---

## 3. Prototipten ürüne geçiş

| Katman | Prototipte (bugün) | Üründe |
|---|---|---|
| Veri | `localStorage`, tarayıcıda | Postgres/Supabase, kullanıcı bazlı yetkilendirme |
| Kimlik | Demo e-posta + şifre | Telefon OTP + e-posta doğrulama, KVKK uyumlu saklama |
| Görsel | Canvas ile küçültme, cihazda data URL | Sunucu tarafı yükleme, CDN, doğrulama ve silme |
| Lojistik | Güzergâh/kapasite kuralı + haversine | Canlı filo API'si, rota optimizasyonu, soğuk zincir sensörü |
| Ödeme | Kapalı (demo) | Escrow/havuz hesap, teslim onayında serbest bırakma |
| Bildirim | Ekran içi | SMS + WhatsApp, düşük bağlantıda sesli arama |
| Değerlendirme | Tohum yorumlar + tek yanıt | Siparişe bağlı yorum, ağırlıklı ortalama, itiraz süreci |
| Ölçüm | Etki panosu (yerel) | Gerçek işlem verisiyle canlı metrik |

---

## 4. Kaynakça (sunum için kısa sürüm)

Tam liste, bağlantılar ve uyarılar: [KAYNAKCA.md](./KAYNAKCA.md). Son kontrol: 10 Aralık 2026.

### 4.1 Hangi veri gerçek, hangisi demo

| Veri | Durum | Kaynak |
|---|---|---|
| Aracı katkısı **%300–600** | Gerçek | TZOB aylık üretici–market fiyat farkı bültenleri |
| Ürünün **%53'ü** sofraya ulaşmadan kayboluyor | Gerçek | TİSVA israf raporları; Hollanda Tarım Bakanlığı ağı derlemesi (2026) |
| Hal fiyatları (domates 30, elma 55, patates 28, portakal 45, salatalık 17, biber 65 TL/kg) | Gerçek bültenlerden derlenmiş **yuvarlanmış ortalama** | Eylül 2026 belediye hal bültenleri + Elmalı Toptancı Halı |
| İl koordinatları, mesafe | Gerçek | 20 il koordinatı + haversine |
| Platform fiyatları, nakliye tarifeleri | Demo | Örnek ilanlar ve taşıyıcı tarifeleri |
| Kullanıcılar, siparişler, puanlar, yorumlar | Demo | Tohum verisi (kurgu) |
| Tasarruf katsayısı **×4,5** | Varsayım | Gerçek bandın muhafazakâr orta değeri |

### 4.2 Kaynaklar

**Aracı fiyat farkı (TZOB):**
- Eylül 2026 raporu — limon %633,4, kuru incir %339,1, havuç %337,8, elma %237,9
  https://www.tzob.org.tr/eylul-ayinda-uretici-market-ile-girdi-fiyatlarinda-yasanan-degisimler
- Aralık 2025 raporu — havuç %324,1; hal/pazar/market fiyat tablosu
  https://www.tzob.org.tr/2025-yili-ve-aralik-ayi-uretici-market-ile-girdi-fiyatlarinda-yasanan-degisimler
- Mayıs 2026 raporu — elma %388,5
  https://www.tzob.org.tr/mayis-ayinda-uretici-market-ile-girdi-fiyatlarinda-yasanan-degisimler

**İsraf:**
- TİSVA raporları (2019/2020); akademik aktarım: Dilekoğlu Çalca & Ateş (2022), *Tarım Ekonomisi Dergisi* 28(1)
  https://dergipark.org.tr/tr/download/article-file/2125291
- Agroberichten Buitenland, "Food loss in Türkiye…", 23 Nisan 2026 — meyve-sebzelerde kayıp %53'e kadar, 9,5 milyon ton
  https://www.agroberichtenbuitenland.nl/actueel/magazines/agrospecials/2026/01/turkiye
- TÜBA, *Gıda, Su Kaybı ve İsrafı*, 2024
  https://www.tuba.gov.tr/files/yayinlar/raporlar/TUBA-978-625-6110-08-3.pdf

**Hal fiyatları:**
- Elmalı Toptancı Hali fiyat derlemesi (16 Eylül 2026: domates 27 TL, salatalık 15 TL)
  https://www.karekod.org/blog/elmali-hal-fiyatlari
- T.C. Ticaret Bakanlığı, *Yaş Meyve ve Sebze Sektör Raporu*, 2026
  https://ticaret.gov.tr/data/5b8700a513b8761450e18d81/2026%20Ya%C5%9F%20Meyve%20ve%20Sebze.pdf

**Yapı ve pazar (savunma için):**
- Rekabet Kurumu, *Yaş Sebze ve Meyve Sektör İncelemesi Nihai Raporu*, 2022
  https://www.tpf.com.tr/dosyalar/2022/05/yas-sebze-ve-meyve-sektor-raporu-nihai-rapor-yayinlanan-revize16-03-22-20220316161703231-pdf.pdf
- FAO, *Food Losses and Waste in Turkey: Country Report*, 2013/2014
  https://openknowledge.fao.org/server/api/core/bitstreams/9bd8458e-08bb-47e5-b467-ecdc71189b8d/content

### 4.3 Sunumda söylenecek cümle

> "İki temel istatistiğimiz gerçek: aracı katkısı TZOB'un 2026 üretici–market fiyat farkı bültenlerinden, israf oranı TİSVA ve uluslararası derlemelerden geliyor. Hal fiyatları Eylül 2026 bültenlerinden derlenmiş ortalamalar. İlanlar, fiyatlar ve puanlar demo verisi — platformun nasıl çalıştığını göstermek için."

### 4.4 Dikkat edilecek iki nokta

1. Kaynaklar aynı israf sayısını vermiyor: TİSVA bir yerde %25–40, başka aktarımda %53. Jüri sorarsa "kaynaklara göre %25–53 bandı" demek en güvenli cevap.
2. Hal fiyatları tek bir günün tek bir halinin fiyatı değil. Sunumdan önce belediyenin kendi bülteninden bir kez doğrulayın.

---

## 5. Kapanış cümlesi

> "Biz bir pazaryeri uygulaması değil, **tarladan sofraya tek bir köprü** kurduk: üretici fiyatını kendisi koyuyor, alıcı gerçek mesafeye göre seçiyor, taşıyıcıyı sistem öneriyor, tasarruf her adımda ölçülüyor ve güven teslimattan sonra verilen puanlarla kuruluyor. Denediğiniz her şey şu an çalışıyor — sıradaki adım, bunu bir ilde 50 üreticiyle sahada doğrulamak."

---

## 6. Yedek plan

- **İnternet yok:** `yesil-kopru.html` dosyasını çift tıklayın; logo ve yazı tipleri gömülü, uygulama tamamen yerel çalışır, görünüm değişmez.
- **Bir akış tıkanırsa:** footer → "Demo verilerini sıfırla" ile temiz duruma dönün, kaldığınız yerden devam edin.
- **Süre kısalırsa:** 0:00–1:35 (problem + doğrulama) ve 3:50–5:35 (sipariş akışı + değerlendirme) bölümlerini gösterin; filtre turunu anlatıp geçin.
- **Puan formu açılmazsa:** siparişin "Teslim Edildi" olduğundan emin olun; puan yalnızca teslim edilmiş siparişte açılır. Onaydan sonra 20 saniye bekleyin ya da sekmeye geri dönün — otomasyon sekmeye dönüşte hemen yakalar.
- **Jüri eksik sorarsa:** footer → "Bilinen eksikler" → beş madde: ödeme yok, bildirim yok, veri tek cihazda, tohum veri kurgu, otomasyon sunum kolaylığı. Bu listeyi gösterip "bunları biliyoruz, sıradaki adım arka uç" demek en güvenli cevap.
- **Otomasyon beklemeden ilerlesin:** sipariş kartındaki düğmelerle adımları elle de ilerletebilirsiniz; otomasyon kalan adımı yine tamamlar.
