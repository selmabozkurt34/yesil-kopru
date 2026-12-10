<p align="center">
  <img src="logo.webp" alt="Yeşil Köprü logosu" width="220">
</p>

# Yeşil Köprü — Aracısız Tarım Pazaryeri

[![Canlı Demo](https://img.shields.io/badge/canl%C4%B1%20demo-GitHub%20Pages-2f6b3a)](https://selmabozkurt34.github.io/yesil-kopru/)

**Yeşil Köprü**, çiftçiler (üreticiler) ile alıcıları aracısız buluşturan bir dijital tarım pazaryeri prototipidir. Üretici kıyısı ile alıcı kıyısı arasında bir köprü kurar: ürün tarladan doğrudan alıcıya geçer, aracı katkısı ve taşıma kayıpları ortadan kalkar.

> Tarayıcıda doğrudan çalışan, tek dosyalık bir demo/prototiptir.

---

## Son Güncellemeler (Aralık 2026 · v5)

- **Değerlendirme sistemi (üretici ve taşıyıcı)** — teslim edilen siparişte alıcı üreticiyi puanlar; teslimat tamamlanınca alıcı ve üretici taşıyıcıyı da puanlar. Puan 1–5 yıldız, yanına yorum yazılır. Üretici her yoruma **tek kez** yanıt verir. Puan formunda canlı etiket ("4 / 5 · İyi"), yorum kartında baş harf avatarı, sağa hizalı yıldız, girintili yanıt ve yorum yazılmadıysa "Yorum yazılmadı." satırı görünür.
- **Puan özeti ve dağılımı** — ortalama puan ile 5→1 yıldız dağılım çubukları aynı yardımcıyla (`ratingSummary`) hem Profilim'deki "Puanım" kartında hem üretici profilinde hesaplanır; iki yerde farklı sayı çıkmaz.
- **Herkese açık üretici profili** — giriş yapmadan açılabilen ayrı görünüm: kapak görseli, profil fotoğrafı, ortalama puan ve dağılımı, yorumlar ve aktif ilanlar. Giriş durumundan bağımsızdır.
- **Profil fotoğrafı ve kapak yükleme** — Profilim düzenleme ekranında dosya seçilir, önizlenir, × ile kaldırılır. Fotoğraf 320 px kareye, kapak 1200×375'e kırpılıp JPEG (%82) olarak saklanır; üst sınır **5 MB**. Kapak, üretici profilinde hafif degradeyle banner olur. Kaydedilmemiş fotoğraf/kapak değişikliği de "Değişiklikleri kaydet?" uyarısını tetikler.
- **Bildirimler ve panel filtreleri** — panelde okunmamış bildirim sayacı; sipariş ve ilan listelerinde hızlı filtreler; "sıra sizde" yönlendirmesi hangi adımın kimde olduğunu söyler.
- **Ana sayfa güven şeridi** — üretici ortalama puanı, taşıyıcı ortalama puanı ve yayınlanmış değerlendirme sayısı tek bakışta.
- **Demo otomasyonu (20 saniye)** — alıcı siparişi onayladıktan sonra sipariş kendiliğinden ilerler: hemen **Yükleniyor**, 8. saniyede **Yolda**, 16. saniyede **Teslim Edildi**. Böylece sunumda beklemeden değerlendirme adımı gösterilir. Kartta geri sayım görünür ("Demo: 19 sn içinde tamamlanır"); adımlar daha önce manuel düğmelerle de ilerletilebilir.
- **Veri kaynakçası** — [KAYNAKCA.md](./KAYNAKCA.md): hangi sayı gerçek, hangisi demo, hangisi varsayım.
- **Bilinen eksikler** — footer'daki bağlantı, prototipin sınırlarını beş maddede açıkça yazar: ödeme yok, bildirim yok, veri tek cihazda, tohum veri kurgu, otomasyon sunum kolaylığı. Jüri "eksikler neler?" diye sorduğunda cevap hazır.
- **Sunum güvenliği** — footer'daki "Demo verilerini sıfırla" artık onay ister; yanlış tıkla demo verisi silinmez. Yazı tipleri (Fraunces, Manrope, Space Mono) woff2 olarak dosyaya gömüldü: internet olmadan da tasarım aynı kalır.

### Önceki sürümlerden gelenler

- **Hızlı filtreleme ve miktar seçimi** — alıcı panelinde kategori/ürün/il seçimleri anında uygulanır; etkin filtreler tek tıkla kaldırılabilen etiketler olarak görünür. Eşleştirmede miktar **Çeyrek / Yarısı / Tümü** düğmeleriyle seçilir ve Enter onaylar. Üretici formu kg × TL toplamını canlı hesaplar; yayınlanan ilan listede vurgulanır ve sayfa oraya kaydırılır.
- **Güçlü şifre zorunluluğu** — kayıtta şifre altına madde madde şartlar (8 karakter, büyük/küçük harf, rakam, özel karakter): karşılanana kadar kırmızı, karşılanınca yeşil + ✓, tik atıldıktan 1 sn sonra kaybolur; şartlar sağlanmadan hesap açılmaz.
- **Sipariş onayı ve iptali** — eşleşen siparişler "Sipariş Onayı" bölümünde alıcının onayını bekler; onaylanmadan üretici yüklemeye başlayamaz. Yola çıkmadan önce iki taraf da onaylı iptal edebilir, iptaller ayrı sekmede "İptal Edildi" rozetiyle listelenir.
- **Profil düzenleme** — Profilim'den ad/telefon/il ve görseller düzenlenir; alan bazlı doğrulama, e-posta sabit (giriş adresi). Kaydedilen ad ilan ve sipariş kartlarına da yansır. Demo hesaplar düzenlenemez.
- **Çift onaylı hesap silme** — "Hesabı Sil" iki ayrı "Emin misiniz?" penceresiyle korunur; ikincide vazgeçilirse hiçbir şey silinmez.
- **Girişte anasayfa yok** — oturum açıldığında nav'daki "Ana Sayfa" kalkar, sayfa yenilendiğinde doğrudan kendi panel açılır.
- **Yerinde karakter sayacı + @gmail.com çipi** — ad/e-posta alanlarında canlı sayaç (`12 / 80`), e-postada yazdıkça önizleyen ve tek tıkla tamamlayan @gmail.com çipi.
- **Erişilebilirlik paketi (odak + canlı arama + duyuru)** — filtre/sıralama değişimlerinde odak korunur, "Metin Ara" alanı yazıldıkça canlı filtreler, klavyeyle ilk sekmede "İçeriğe atla" bağlantısı görünür, aktif nav bağlantısında `aria-current="page"`, sonuç sayısı ve şifre şartları `aria-live` ile duyurulur.
- **Profilim sayfası** — sağ üstteki kullanıcı çipi profil sayfasını açar: kullanıcı bilgileri, geçmiş işlemler, aktif ilanlar, puan kartı ve oturum kartı. "Oturumu Kapat" ve "Hesabı Sil" onay penceresiyle korunur. Demo hesaplar silinemez.
- **Telefon alanı +90** — kayıtta ülke kodu hazır; kullanıcı yalnızca 10 hane girer (fazla hane, harf ve baştaki 0 otomatik temizlenir), numara `+90 5XX XXX XX XX` biçiminde saklanır.
- **Form UX paketi** — giriş/kayıtta şifre göster/gizle düğmesi; kayıt formunda tarayıcı otomatik doldurma alanları (`name`/`email`/`new-password`); ad/e-posta alanlarında karakter sınırı.
- **Serbest metin arama** — alıcı paneline ürün **veya üretici adıyla** arama kutusu; kategori/ürün/il filtreleriyle birlikte çalışır, "Filtreleri temizle" ile sıfırlanır.
- **TR sayı girişi** — fiyat/miktar/kapasite alanları `18,75` (virgüllü ondalık) ve `1.500` (binlik ayraç) girdilerini doğru okur.
- **Form hataları alanda** — giriş/kayıt hataları kalıcı olarak ilgili alanın altında gösterilir (`aria-invalid` + odak hatalı alana); kullanıcı alanı düzenlediği anda hatası kalkar.
- **Bildirim (toast) erişilebilirliği** — `role="status"`/`aria-live` ile ekran okuyuculara duyurulur; ✕ düğmesiyle kapatılabilir, üzerine gelince otomatik kapanma duraklar.
- **Hasat tarihi sınırı** — hasat tarihi için `min`/`max` (bugün → 1 yıl önce); gelecekteki veya 1 yıldan eski tarihler reddedilir. Karşılaştırmalar yerel saat diliminde yapılır.
- **Erişilebilirlik** — açık modallarda **odak tuzağı**, açılışta odak ve kapanışta geri yükleme; ESC ile kapanma; `prefers-reduced-motion` desteğinde animasyonlar ve sayaçlar anında tamamlanır; gövde metni kontrastı AA seviyesine çıkarıldı, `:focus-visible` tanımlı.
- **Demo rol seçici** — "Demo hesabıyla dene" düğmesi üretici mi alıcı mı denemek istediğini sorar; demo hesaplarla alım-satım/arz yayınlama/sipariş güncelleme engellenir.
- **Kategori filtresi + sıralama** — alıcı aramasında kategori/ürün select'leri; sonuçlar mesafe, tazelik veya fiyata göre sıralanabilir.
- **Tazelik rozetleri** — her arz kartında hasat tarihine göre tazeliği gösteren rozet ve "X gün önce hasat" detayı.
- **Kısmi alım** — eşleştirmede tüm arz yerine istenen kg kadarı satın alınabilir; kalan miktar arzda görünür kalır.
- **Dinamik tohum verisi (localStorage v2)** — hasat tarihleri "bugünden n gün önce" olarak üretilir; demo her açılışta taze görünür.

## Sürümler

| Sürüm | İçerik |
|---|---|
| **v5** (Aralık 2026) | Değerlendirme sistemi (üretici + taşıyıcı, üretici yanıtı), puan özeti + yıldız dağılımı, herkese açık üretici profili, profil fotoğrafı + kapak yükleme, bildirimler ve panel filtreleri, ana sayfa güven şeridi, yorum kartı yeniden tasarımı, veri kaynakçası |
| **v4** (Ekim 2026) | Güçlü şifre şartları, sipariş onayı ve iptali, profil düzenleme, çift onaylı hesap silme, girişte anasayfa gizleme, karakter sayacı + @gmail.com çipi |
| **v3** (Ekim 2026) | Profilim sayfası, +90 telefon alanı, form UX paketi (şifre göster/gizle, otomatik doldurma, karakter sınırları), serbest metin arama, TR sayı girişi, erişilebilirlik paketi, form hataları alanda, bildirim erişilebilirliği, hasat tarihi sınırı |
| **v2** (Ekim 2026) | Dinamik tohum verisi (hasat tarihleri göreli), demo rol seçici ve demo hesap korumaları, kısmi alım, tazelik motoru, kategori filtresi + sıralama |
| **v1** | İlk sürüm: iki taraflı paneller, eşleştirme, sipariş durum akışı, lojistik ağı, etki panosu |

Etiketler ve tüm commit geçmişi [GitHub](https://github.com/selmabozkurt34/yesil-kopru) üzerinde saklanır.

## Problem

| İstatistik | Değer |
|---|---|
| Ürünlerin aracılar yüzünden fiyatlanma artışı | **%300 – %600** |
| Tüketiciye ulaşamadan israf olan meyve-sebze | **≈ %53** |
| Yeşil Köprü'deki aracı sayısı | **0** |

Geleneksel zincirde tarladan markete uzanan yolda ürün el değiştirdikçe katlanır; Yeşil Köprü bu zinciri tek bir doğrudan eşleştirmeye indirger.

## Bilimsel Doğrulama

- **Gerçek fiyat karşılaştırması:** Ana sayfada, Eylül 2026 toptancı hal bültenlerinden derlenen fiyatlar (Çanakkale, Çorum, Denizli, Eskişehir belediye bültenleri + Elmalı Toptancı Halı) ile platformdaki üretici arzları yan yana gösterilir. Örnek: domates hal fiyatı ₺30/kg iken platformda ürün + nakliye ₺19,17/kg — **%36 daha düşük**.
- **Şeffaf tasarruf matematiği:** "Tasarruf hesabı nasıl yapılır?" bölümü formülü adım adım açıklar: `Geleneksel fiyat = ürün bedeli × 4,5` (+%350 aracı katkısı, TZOB bültenlerindeki %300–600 bandının orta değeri). +350'nin muhafazakâr bir varsayım olduğu ve gösterilen tasarrufun alt sınır niteliği taşıdığı açıkça belirtilir.
- **Nakliye modeli:** Nakliye, tek araçlık parti mantığıyla hesaplanır: yük tonajı yukarı yuvarlanır (ör. 2,5 ton → 3 ton) ve taşıyıcının TL/ton birim ücretiyle çarpılır.
- **Etki bandı:** Ana sayfada demo oturumunda doğrudan satışla kurtarılan ürün (kg), önlenen tasarruf kaybı (TL) ve tamamlanan eşleştirme sayısı canlı gösterilir.
- **İş modeli:** %2–3 işlem komisyonu + taşıyıcı hizmet payı; SMS/telefonla arz girişi ve kooperatif iş birliğiyle çiftçi benimseme planı; teslim onayına kadar escrow tipi ödeme koruması.
- **Kalıcılık:** Demo verileri `localStorage`'da tutulur — sayfa yenilense bile arzlar, siparişler, yorumlar ve oturum korunur; footer'daki "Demo verilerini sıfırla" bağlantısı her şeyi başa döndürür. Tohum verisi v2'dir: hasat tarihleri dinamik üretildiği için demo hiçbir zaman "bayat" görünmez.

## Kaynakça ve Veri Ayrımı

Hangi sayının gerçek, hangisinin demo olduğu [KAYNAKCA.md](./KAYNAKCA.md) dosyasında tek tek listelenir. Özet:

| Veri | Durum | Kaynak |
|---|---|---|
| Aracı katkısı **%300–600** | Gerçek | TZOB aylık üretici–market fiyat farkı bültenleri (Aralık 2025 – Kasım 2026) |
| Ürünün **%53'ü** sofraya ulaşmadan kayboluyor | Gerçek | TİSVA israf raporları; Hollanda Tarım Bakanlığı ağı derlemesi (2026) |
| Hal fiyatları (domates 30, elma 55, patates 28, portakal 45, salatalık 17, biber 65 TL/kg) | Gerçek bültenlerden derlenmiş **yuvarlanmış ortalama** | Eylül 2026 belediye hal bültenleri + Elmalı Toptancı Halı |
| Platform fiyatları, nakliye tarifeleri | Demo | Örnek üretici ilanları ve taşıyıcı tarifeleri |
| Kullanıcılar, siparişler, puanlar, yorumlar | Demo | Tohum verisi (kurgu) |
| İl koordinatları ve mesafe | Gerçek | 20 il koordinatı + haversine formülü |
| Tasarruf formülü **×4,5** | Varsayım | Gerçek bandın muhafazakâr orta değeri |

> Hal fiyatları tek bir günün tek bir halinin fiyatı değildir; ürün ve tipe göre değişir. Sunumdan önce ilgili belediyenin kendi bülteninden bir kez doğrulanması önerilir.

## Özellikler

- **Rol tabanlı kimlik doğrulama** — ayrı Giriş / Kayıt akışı; kayıt olurken ad-soyad, telefon, e-posta, il ve rol (Üretici/Alıcı) seçilir. Kullanıcı, rolüne uygun panele otomatik yönlendirilir.
- **Erişim kontrolü** — üretici paneli, alıcı paneli ve lojistik ağı giriş yapmadan görüntülenemez; her rol yalnızca kendi panelini açar. Herkese açık olan tek profil görünümü üretici profilidir.
- **Üretici Paneli** — ürün adı, miktar (kg), fiyat (TL/kg), konum (kayıt ilinden otomatik), hasat tarihi ve **ürün fotoğrafı** ile arz ekleme; aktif arzları listeleme ve silme. Fotoğraf yüklenirken en fazla 5 MB kontrolü uygulanır ve 720 px genişlikte yeniden boyutlandırılır; fotoğrafsız arzlarda ürün adından üretilen monogram görseli gösterilir.
- **Alıcı Paneli** — kategori ve ürün select'leri, il filtresi ve **serbest metin arama** kutusu (ürün veya üretici adı); sonuçların **haversine formülü** ile alıcının konumuna olan gerçek coğrafi mesafesine göre yakından uzağa sıralanması. **Sıralama mesafe / tazelik / fiyat olarak değiştirilebilir.** Boş sonuçta tek tıkla "Filtreleri temizle".
- **Tazelik motoru** — hasat tarihinden otomatik hesaplanan rozetler: dayanıklı ürünlerde *Güncel hasat → Depolanabilir → Uzun süreli*, bozulabilir ürünlerde *Çok taze → Taze → Orta → Tazeliği azalıyor*; kartlarda "X gün önce hasat" detayı.
- **Eşleştirme akışı** — üretici + önerilen taşıyıcı + alıcı bilgisinin yan yana gösterildiği özet ekranı; **kısmi miktar alımı**; ürün bedeli + nakliye = toplam dökümü; aracılı zincire kıyasla tahmini tasarruf (+%350 varsayımıyla). Onaylamayla arz ya tamamen satılır ya kalan miktar güncellenir; sipariş numarası üretilir ve "İşlem Başarılı!" ekranı gösterilir.
- **Sipariş Takibi** — **Eşleştirildi → Yükleniyor → Yolda → Teslim Edildi** ilerleme çubuğu, olay geçmişi, maliyet ve tasarruf özeti. Durumu üretici/alıcı birlikte ilerletir; "sıra sizde" hangi adımın kimde olduğunu söyler. Demo kolaylığı: alıcı onayından sonra sipariş 20 saniye içinde kendiliğinden tamamlanır, böylece değerlendirme adımı beklemeden açılır. "Aktif Siparişler / Tamamlananlar" sekmeleri ve panellerdeki tıklanabilir sipariş satırları takibi tek tıkla açar.
- **Değerlendirme sistemi** — teslim edilen siparişte alıcı üreticiyi puanlar; teslimattan sonra alıcı ve üretici taşıyıcıyı puanlar. 1–5 yıldız + yorum; üretici yoruma bir kez yanıt verir. Herkese açık üretici profilinde ortalama puan, 5→1 yıldız dağılımı, yorumlar ve yanıtlar birlikte görünür. Profilim'deki "Puanım" kartı aynı özeti kullanır.
- **Herkese açık üretici profili** — giriş gerekmez. Kapak görseli (yoksa renk), profil fotoğrafı (yoksa baş harf), kısa bilgi, ortalama puan, yorumlar ve aktif ilanlar.
- **Bildirimler** — panelde okunmamış bildirim sayacı; yeni yorum, yanıt ve sipariş adımları burada toplanır.
- **Profilim** — kullanıcı bilgileri, puan kartı, geçmiş işlemler ve ilan listesi tek sayfada. Düzenleme şifreyle açılır; ad/telefon/il yanında **profil fotoğrafı ve kapak** yüklenir (önizleme + × kaldırma). Kaydedilmemiş değişiklikle çıkışta "Değişiklikleri kaydet?" sorulur. Oturum kapatma ve hesap silme "Emin misiniz?" onayıyla yapılır; demo hesaplar düzenlenemez ve silinemez.
- **Lojistik Ağı** — taşıyıcı firmalar güzergâh (kalkış→varış ili), kapasite (ton) ve birim ücret (TL/ton) ile kaydolur. Tek araç kapasitesi **1–25 ton** ile sınırlıdır; daha büyük yükler birden fazla araçla karşılanır. Eşleşmede güzergâha ve kapasiteye en uygun taşıyıcı önerilir (önce birebir hat, yoksa en yakın hat).
- **Erişilebilirlik** — modal odak tuzağı ve geri odaklama, ESC ile kapanma, `prefers-reduced-motion` desteği, AA kontrastı ve görünür odak halkaları (`:focus-visible`), canlı duyuru bölgeleri.
- **Responsive tasarım** — masaüstünde ve mobilde düzgün görünüm (375 px'te yatay taşma yok); yeşil–bej paleti, tek toprak/bakır vurgu rengi ve rakamsal veriler için mono/teknik font.

## Demo Hesapları

Ana sayfadaki **"Demo hesabıyla dene"** düğmesi hangi rolle denemek istediğinizi sorar; giriş ekranındaki "Doldur" düğmeleriyle de tek tıkla doldurulabilir:

| Rol | E-posta | Şifre | Konum |
|---|---|---|---|
| Üretici | `ahmet@greenbridge.tr` | `123456` | Antalya |
| Alıcı | `zeynep@greenbridge.tr` | `123456` | İstanbul |

Kayıt ekranından yeni üretici/alıcı hesapları da oluşturulabilir; prototip 6 hazır kullanıcı, 9 örnek arz, 7 taşıyıcı firma ve 20 illik koordinat listesiyle gelir. Giriş yaptığınızda **Sipariş Takibi** sayfasında iki örnek sipariş (biri "Yolda", biri "Yükleniyor") hazır bulunur; yorumlar ve puanlar da tohum verisinden gelir.

> **Demo hesaplar yalnızca gezinme amaçlıdır:** bu hesaplarla paneller ve akışlar izlenebilir, ancak yeni alım-satım onaylanamaz, arz yayınlanamaz, sipariş durumu güncellenemez ve puan verilemez — denendiğinde sistem sizi normal giriş/kayıt ekranına yönlendirir. Oturum açıkken ana sayfadaki "Demo hesabıyla dene" düğmesi pasif görünür.

## Sipariş Durum Akışı

```
Eşleştirildi ──▶ Yükleniyor ──▶ Yolda ──▶ Teslim Edildi ──▶ Değerlendirme
  (onay)      üretici başlatır  üretici yola   alıcı onaylar    alıcı üreticiyi,
                                  çıkarır                        iki taraf taşıyıcıyı puanlar
```

Her adımda butonu gören taraf (üretici ya da alıcı) durumu ilerletir; karşı taraf "Bu adımı üretici/alıcı gerçekleştirir" notuyla bekler. Tamamlanan siparişler "Tamamlananlar" sekmesine düşer ve değerlendirme formunu açar.

## Etki Panosu ve Yol Haritası

Ana sayfadaki **"Köprünün etkisi"** panosu, platformun yaşam boyu metriklerini (ton bazında güvenle yola çıkan ürün, aracıya ödenmeyen pay, eşleşme sayısı) animasyonlu sayaçlarla gösterir; her yeni eşleşme sayaçları canlı artırır. Pilot hedefi (2027, 60 ton) için ilerleme çubuğu ve 2027 → 2029 arası yol haritası da aynı bantta yer alır. Hemen üstündeki **güven şeridi** üretici ve taşıyıcı ortalama puanlarını, yayınlanmış değerlendirme sayısını gösterir.

## Çalıştırma

Ek bir kurulum gerektirmez:

1. [`yesil-kopru.html`](./yesil-kopru.html) dosyasını indirin.
2. Herhangi bir modern tarayıcıda açın (çift tık yeterli).
3. Ya da kurulum gerektirmeden **canlı demoyu** açın: [selmabozkurt34.github.io/yesil-kopru](https://selmabozkurt34.github.io/yesil-kopru/)

Canlı demo GitHub Pages ile `main` dalından yayınlanır. `index.html` yalnızca kök adresi uygulamaya yönlendiren küçük bir dosyadır; **tek kaynak `yesil-kopru.html`'dir**, ikinci bir kopya tutulmaz.

### Depo düzeni

| Dosya | Rol |
|---|---|
| `yesil-kopru.html` | Uygulamanın tamamı (tek dosya, logo gömülü) |
| `index.html` | GitHub Pages kök adresini uygulamaya yönlendirir |
| `logo.webp` | README'de kullanılan logo |
| `SUNUM-NOTLARI.md` | 6 dakikalık demo senaryosu, jüri soru-cevabı, kaynakça, geçiş planı |
| `KAYNAKCA.md` | Veri kaynakçası: hangi sayı gerçek, hangisi demo, hangisi varsayım |
| `README.md` | Proje dokümanı |

Önerilen demo akışı: **"Demo hesabıyla dene"** ile **Alıcı (Zeynep)** seçip paneli gezin → kategori filtresi ve sıralama seçeneklerini gösterin → ana sayfada hal fiyatı tablosu ve güven şeridini gösterin → **gerçek bir hesapla** devam edin (hızlıca kayıt olun ya da önceden açtığınız üretici + alıcı hesaplarını kullanın) → bir arzda **Eşleştir** deyin → miktarı kısmi alım için düşürün → maliyet dökümü ve tasarrufu inceleyin → **Alım-Satımı Onayla** → **Siparişi Takip Et** → üretici hesabıyla yola çıkarın, alıcı hesabıyla **Teslim Aldım** ile tamamlayın → açılan formda **puan ve yorum** verin → kendi üretici profilinizi herkese açık görünümde gösterin. (Demo hesaplar işlem yapmaz.)

## Teknik Notlar

- **Tek dosya**: HTML + CSS + JS tek bir `yesil-kopru.html` içinde; harici framework/backend yoktur.
- **Bellek içi + localStorage veri**: kalıcı veritabanı yoktur; veriler tarayıcı `localStorage`'ında tutulur (anahtar `yesil-kopru-demo-v2`) ve sayfa yenilense bile korunur (footer'daki "Demo verilerini sıfırla" bağlantısı temizler). Tohum verisi dinamiktir: hasat tarihleri açılışta hesaplanır.
- **Görsel saklama**: profil fotoğrafı 320 px kare, kapak 1200×375 olarak canvas ile kırpılır ve JPEG (%82) data URL biçiminde kullanıcı kaydında tutulur; 5 MB üstü dosyalar reddedilir. Bu boyutlar `localStorage` kotasını korumak için seçildi.
- **Haversine mesafesi**: il koordinatları üzerinden gerçek kuş uçuşu mesafesi hesaplanır; taşıyıcı önerisi de aynı koordinat tabanını kullanır.
- **Puan hesabı**: ortalama ve yıldız dağılımı tek yardımcıyla (`ratingSummary`) hesaplanır; form ve özet aynı sayıyı gösterir. Demo hesaplar puan veremez.
- **Demo düzeyi giriş**: şifreler düz metin tutulur; gerçek ödeme, e-posta/SMS bildirimi ve production seviyesinde güvenlik bu aşamanın kapsamı dışındadır.
- **Görsel kimlik**: resmî logo (navbar, giriş ekranı ve favicon'a base64 gömülü — tek dosya yapısı korunur); köprü metaforu; Fraunces (başlık), Manrope (gövde), Space Mono (sayısal veri) fontları. Üç font ailesi de woff2 olarak `@font-face` ile dosyaya gömülüdür (latin + latin-ext alt kümeleri); Google Fonts bağlantısı yoktur, internet gerekmez.

---

*Yeşil Köprü · Tarladan sofraya aracısız köprü*
