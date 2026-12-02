# Jüri Sunum Notları — Yeşil Köprü

Bu dosya, 5–6 dakikalık demo sunumu, muhtemel jüri soruları ve prototipten ürüne geçiş planı için hazırlanmıştır. Sürüm: **v4 (Ekim 2026)**.

---

## 0. Demo öncesi 5 dakikalık hazırlık

| Adım | Neden |
|---|---|
| Tarayıcıda canlı linki açın: `selmabozkurt34.github.io/yesil-kopru` | Dosya indirmeden, jürinin kendi telefonundan da açılabilir |
| Footer'daki **"Demo verilerini sıfırla"** ile temiz tohum verisine dönün | Sayaçlar ve siparişler demo günü taze ve tutarlı görünür |
| **İki gerçek hesap** hazırlayın (bir üretici, bir alıcı) | Demo hesaplar **işlem yapamaz** — sadece gezinme içindir |
| İki farklı sekmede giriş yapın (üretici / alıcı) | Sipariş onayı ve durum ilerletme iki rolde aynı anda gösterilebilir |
| İnternet yedeği: `yesil-kopru.html` dosyasını masaüstünde açık tutun | Font CDN'i dışında her şey dosyaya gömülüdür |

> **Kritik:** `ahmet@greenbridge.tr` / `zeynep@greenbridge.tr` hesapları vitrin içindir. Alım-satım, arz yayınlama ve sipariş güncelleme bu hesaplarda engellidir; denendiğinde sistem giriş ekranına yönlendirir. Sunum sırasında işlem gösterecekseniz **kendi açtığınız hesapları** kullanın.

---

## 1. Altı dakikalık demo senaryosu

| Süre | Ne yapılır | Ne söylenir |
|---|---|---|
| 0:00–0:40 | Ana sayfa | "Ürün tarladan markete gelene kadar aracılar yüzünden %300–600 fiyatlanıyor, meyve-sebzenin %53'ü israf oluyor. Yeşil Köprü bu zinciri tek doğrudan eşleştirmeye indiriyor." |
| 0:40–1:20 | "Gerçek fiyatlarla karşılaştırma" tablosu | "Bu rakamlar bizim varsayımımız değil: Eylül 2026 hal bültenlerinden derledik. Domates halde ₺30, platformda ürün + nakliye ₺19,17 — %36 daha düşük." |
| 1:20–1:50 | "Tasarruf hesabı nasıl yapılır?" bölümü | "Formül ekranda: geleneksel fiyat = ürün bedeli × 4,5. Bu, raporun %300–600 bandının **orta** değeri; yani gösterdiğimiz tasarruf alt sınır." |
| 1:50–2:20 | "Köprünün etkisi" panosu | "Sayaçlar süslü değil: platform büyüdükçe artıyor. Pilot ayı hedefi 60 ton, ilerleme çubuğu canlı." |
| 2:20–3:00 | Demo hesapla **Alıcı (Zeynep)** girişi → panel turu | "Kategori ve sıralama filtreleri, tazelik rozetleri, havuzdaki mesafeye göre gerçek sıralama. Demo hesapta işlem kapalı, o yüzden kendi hesabıma geçiyorum." |
| 3:00–3:40 | Gerçek alıcı hesabıyla **Eşleştir** → miktarı düşür (kısmi alım) | "Tüm arzı almak zorunda değil; kalan miktar ilanda kalır. Ürün + nakliye, tasarruf ve formül dipnotu aynı ekranda." |
| 3:40–4:20 | **Alım-Satımı Onayla** → Sipariş Takibi → **Onay Bekliyor** | "Sipariş doğrudan yola çıkmıyor: önce **Sipariş Onayı** bölümünde alıcı onaylıyor. Yola çıkmadan önce iki taraf da onaylı iptal edebiliyor; iptaller ayrı sekmede duruyor." |
| 4:20–5:00 | Üretici sekmesi → **Yüklemeye Başla** → **Yola Çıkar**; alıcı → **Teslim Aldım** | "Durum akışı dört adım: Eşleştirildi → Yükleniyor → Yolda → Teslim Edildi. Her adımı doğru taraf ilerletiyor, diğeri bekliyor notunu görüyor." |
| 5:00–5:40 | Etki panosuna dön (sayaç arttı) + **Profilim** | "Her tamamlanan işlem panoyu canlı büyütüyor. Profil, +90 telefon doğrulaması, hesap silmede çift onay — ürünleşme detayları da hazır." |
| 5:40–6:00 | Kapanış | Kapanış cümlesi (aşağıda) |

**Göstermeden anlatılacaklar (zaman kalırsa):** güçlü şifre şartları (madde madde, canlı yeşil ✓), alan bazlı hata mesajları, klavyeyle "İçeriğe atla", modal odak tuzağı ve `prefers-reduced-motion` desteği. Bunlar "demo değil, ürün" hissini veren detaylardır.

---

## 2. Muhtemel jüri soruları ve cevaplar

1. **"Bu tür platformlar zaten var, farkınız ne?"**
   Pazaryeri kısmı yeni değil; farkımız **entegre lojistik eşleştirmesi + israf odağı**. Güzergâh ve kapasiteye göre taşıyıcıyı sistem öneriyor, kısmi alım destekliyor ve tasarrufu ölçülebilir metrikle (kurtarılan kg, önlenen kayıp TL) gösteriyoruz.

2. **"Tasarruf hesabı nereden geliyor? +%350 ne demek?"**
   Rapordaki %300–600 bandının orta değeri. Formül ana sayfada adım adım: `geleneksel = ürün bedeli × 4,5`. Muhafazakâr olduğu ve sonucun alt sınır sayıldığı ekranda yazılı. Fiyatlar hal bültenleriyle karşılaştırmalı gösteriliyor.

3. **"Dijital okuryazarlığı düşük çiftçi bunu kullanır mı?"**
   Üç ayaklı plan: SMS/telefonla arz girişi, köy muhtarlığı ve kooperatif iş birliği, sahada destek ekibi. Arayüz tek ekranda arz girişi yapacak kadar sade; kayıt dışında zorunlu alan yok.

4. **"Sayfayı yenilersem veriler gidiyor mu?"**
   Hayır, `localStorage` ile kalıcı: arzlar, siparişler ve oturum korunuyor. Footer'daki sıfırlama bağlantısı temiz tohum verisine döndürür.

5. **"Güven nasıl sağlanıyor? Para nasıl korunuyor?"**
   Escrow modeli: ödeme teslim onayına kadar havuzda tutulur, uyuşmazlıkta platform karar süreci işler; taşıyıcılar değerlendirme puanı alır. Siparişin alıcı onayı olmadan yüklemeye geçmemesi bu güvenin demo karşılığı.

6. **"Gerçek üretimde ölçeklenir mi? Neden tek dosya?"**
   Tek dosya bilinçli bir **sunum tercihi**: internet olmadan, kurulum yapmadan çalışsın diye. Üretimde aynı akışlar Supabase/Firebase + kimlik doğrulama + SMS servisiyle çalışır (geçiş tablosu aşağıda).

7. **"Kaç kullanıcıyla test ettiniz?"**
   Dürüst cevap: bu aşamada saha testi yok. Yaptığımız: akışların uçtan uca doğrulanması, erişilebilirlik kontrolleri ve hal fiyatı karşılaştırmaları. Pilot planı tek ilde 50 üretici.

8. **"İsrafı gerçekten azaltıyor mu, yoksa iddia mı?"**
   Mekanizma şu: ürün alıcıya doğrudan gidiyor, kısmi alım küçük partilerin satılmasını sağlıyor ve tazelik rozetleri bekleme süresini görünür kılıyor. Etki panosu bu metrikleri ölçülebilir biçimde tutuyor.

9. **"Gelir modeliniz sürdürülebilir mi?"**
   Tamamlanan işlemden %2–3 komisyon + taşıyıcıdan sefer başına küçük hizmet payı. Kayıt, arz yayınlama ve arama ücretsiz — platform yalnızca değer oluştuğunda kazanıyor.

10. **"Neden bu iller / bu ürünler?"**
    Marmara–Akdeniz hattı Türkiye'nin en yoğun taze sebze-meyve koridoru; 20 il ve 20 ürün demo verisi bu koridordan seçildi. Pilot için tek il + 5 ürün yeterli.

---

## 3. Prototipten ürüne geçiş

| Katman | Prototipte (bugün) | Üründe |
|---|---|---|
| Veri | `localStorage`, tarayıcıda | Postgres/Supabase, kullanıcı bazlı yetkilendirme |
| Kimlik | Demo e-posta + şifre | Telefon OTP + e-posta doğrulama, KVKK uyumlu saklama |
| Lojistik | Güzergâh/kapasite kuralı + haversine | Canlı filo API'si, rota optimizasyonu, soğuk zincir sensörü |
| Ödeme | Kapalı (demo) | Escrow/havuz hesap, teslim onayında serbest bırakma |
| Bildirim | Ekran içi | SMS + WhatsApp, düşük bağlantıda sesli arama |
| Ölçüm | Etki panosu (yerel) | Gerçek işlem verisiyle canlı metrik |

---

## 4. Kapanış cümlesi

> "Biz bir pazaryeri uygulaması değil, **tarladan sofraya tek bir köprü** kurduk: üretici fiyatını kendisi koyuyor, alıcı gerçek mesafeye göre seçiyor, taşıyıcıyı sistem öneriyor ve tasarruf her adımda ölçülüyor. Denediğiniz her şey şu an çalışıyor — sıradaki adım, bunu bir ilde 50 üreticiyle sahada doğrulamak."

---

## 5. Yedek plan

- **İnternet yok:** `yesil-kopru.html` dosyasını çift tıklayın; logo gömülü, uygulama tamamen yerel çalışır (yalnızca yazı tipleri sistem fontuna düşer).
- **Bir akış tıkanırsa:** footer → "Demo verilerini sıfırla" ile temiz duruma dönün, kaldığınız yerden devam edin.
- **Süre kısalırsa:** 0:00–1:50 (problem + doğrulama) ve 3:40–5:00 (sipariş akışı) bölümlerini gösterin; filtre turunu anlatıp geçin.
