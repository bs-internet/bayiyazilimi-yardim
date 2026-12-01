# Vitrin nedir?

::: info Ek eklenti
Vitrin, ayrıca satılan bir eklentidir. Bilgi, demo ve satın alma için
[market.bayiyazilimi.com](https://market.bayiyazilimi.com).
:::

Bayi Yazılımı kendi başına bir **B2B** sistemidir: yalnız sizin eklediğiniz bayiler giriş yapıp
bayi panelinden sipariş verir. **Vitrin eklentisi** buna herkese açık bir **e-ticaret sitesi**
ekler: sitenizin ana adresi (`/`) mağazanın ana sayfası olur, ziyaretçiler ürünleri gezer,
üye olur ya da üye olmadan (misafir olarak) sipariş verir.

## Vitrinle neler gelir?

| Parça | Ne işe yarar | Ayrıntı |
|---|---|---|
| Herkese açık katalog | Kategori, marka, arama ve ürün sayfaları. Filtreler ve sıralama | [Müşteri deneyimi](/vitrin/musteri-deneyimi) |
| Sepet ve ödeme | Üye ve misafir alışverişi, kargo ve ödeme seçimi, sözleşme onayları | [Müşteri deneyimi](/vitrin/musteri-deneyimi#odeme) |
| Teklif listesi | Fiyatsız ya da toplu alım ürünleri için teklif isteme | [Müşteri deneyimi](/vitrin/musteri-deneyimi#teklif-listesi) |
| Müşteri kaydı ve Hesabım | Siparişler, teklifler, adresler, ödemeler, iadeler | [Müşteri hesabı](/vitrin/musteri-hesabi) |
| Ana sayfa düzenleyici ve slider | Ana sayfayı bölüm bölüm kurma | [Ana sayfa ve slider](/vitrin/ana-sayfa) |
| Menüler, sayfalar, görünüm | **İçerik** menüsü: üst menü, kategori menüsü, Hakkımızda gibi içerik sayfaları, mağaza renkleri, duyuru bandı | [İçerik yönetimi](/vitrin/icerik-yonetimi) |
| İletişim Bilgileri | WhatsApp, çalışma saatleri, iletişim sayfası, harita, sosyal medya | [Vitrin ayarları › İletişim Bilgileri](/vitrin/ayarlar#iletisim-bilgileri) |
| Müşteri hesapları | Panelde **Bayiler** menüsü **Müşteriler** olur. Müşteri türü filtresi, **Müşteriye çevir**, raporlarda müşteri kırılımları | [Müşteriler ve bayiler](/musteriler/) |
| Üyelik formunda sözleşme onayı | Sözleşme formunda **Üyelik formunda göster** seçeneği | [Vitrin ayarları › Sözleşmeler](/vitrin/ayarlar#sozlesmeler) |
| İçerik Editörü görevi | Ana Sayfa, Menüler, Slider, Görünüm ve Sayfalar yetkileriyle hazır görev | [Görevler ve yetkiler](/yonetim/roller-yetkiler#hazir-gorevler) |
| Site erişimi, çerezler, ETBİS, kupon kodu, arama motoru | Vitrinin kimlere açık olduğu ve yasal gereklilikler | [Vitrin ayarları](/vitrin/ayarlar) |
| Ek kampanya koşulları | **Müşteri tipi**, **İlk sipariş**, **Kupon kodu** | [Kampanyalar](/musteriler/kampanyalar) |
| Ürün görünürlüğü | Ürün formunda **Kimler görsün?** (Vitrin / Bayi) | [Ürünler](/satis/urunler#kimler-gorsun) |
| Mağaza tasarımı ve temalar | Varsayılan tasarım (açık renkli alt bilgi, hap biçimli arama kutusu, ürün kartları). Renkleri **İçerik › Görünüm**'den değişir. Farklı bir tasarım için tema kurulup **Ayarlar › Eklentiler › Temalar**'dan etkinleştirilir | [Görünüm](/vitrin/icerik-yonetimi#gorunum), [Temalar](/yonetim/temalar) |

## Kim neyi görür? {#kim-neyi-gorur}

| Kişi | Vitrinde | Hesap alanı |
|---|---|---|
| **Ziyaretçi** (giriş yapmamış) | Yalnız "Vitrin" ürünlerini görür. Sepete ekler, misafir olarak sipariş verir, teklif ister | Yok. Sipariş ve teklif sayfalarını e-postadaki bağlantıyla açar |
| **Müşteri** (vitrinden kayıt olmuş) | Ziyaretçiyle aynı ürünler. Kayıtlı adreslerini ödeme ekranında seçer | Vitrin tasarımındaki **Hesabım** (`/hesabim`) |
| **Bayi** | "Vitrin" ürünlerine ek olarak "Bayi" ürünlerini de görür. Kendi fiyatlarıyla (grup / bayi indirimi) | **Bayi paneli** (`/app`) |
| **Yönetici** | Vitrini her durumda görür (bakım modunda da) | Yönetim paneli (`/panel`) |

- Vitrinden kayıt olan ya da panelden üye olarak eklenen kişinin hesabı **müşteri** hesabıdır.
  Bayi hesabı panelden bayi olarak açılır (bkz. [Müşteriler ve bayiler](/musteriler/)).
- Müşteri bayi paneline (`/app`) girmeye çalışırsa vitrindeki Hesabım'a. Bayi `/hesabim`
  adresine girmeye çalışırsa bayi paneline yönlendirilir.
- Vitrin üst bilgisindeki hesap bağlantısı da kişiye göre değişir: ziyaretçiyi giriş sayfasına,
  müşteriyi Hesabım'a, bayiyi bayi paneline, yöneticiyi yönetim paneline götürür.

## B2B ve B2C birlikte nasıl çalışır? {#b2b-b2c}

- **Bayiler her işi bayi panelinden yapar.** Vitrin kurulu olsa da bayinin siparişleri,
  teklifleri, cari hesabı ve iadeleri bayi panelindedir. Bayi panelinin menüsünde ayrıca
  **Mağazaya Git** bağlantısı görünür (vitrin bakım modundayken gizlenir).
- **Fiyat gösterimi ayrıdır.** KDV dahil / hariç gösterim ziyaretçi-müşteri için ve bayi için
  ayrı ayarlanır (bkz. [Fiyat gösterimi](/vitrin/ayarlar#fiyat-gosterimi)).
- **Kampanyalar** müşteri tipine göre ayrılabilir: misafir, müşteri ya da bayi. **İlk sipariş**
  ve **Kupon kodu** koşulları da yalnız vitrinle gelir. Kupon kodu yalnız vitrin sepetinde girilir.
- **Raporlar** misafir ve müşteri siparişlerini bayi siparişlerinden ayrı gösterir.

## Misafir alışverişi

Ziyaretçi üye olmadan sepetini doldurup ödeme ekranında iletişim, teslimat ve fatura bilgilerini
girerek sipariş verebilir. Misafir siparişlerinde ve tekliflerinde:

- Sipariş / teklif e-postasındaki bağlantı, **giriş gerektirmeyen** özel bir sayfayı açar.
  Misafir siparişin durumunu, kargo takip numarasını ve havale bilgilerini buradan görür. Teklifi
  buradan onaylar, revize ister, reddeder ve öder.
- Bu bağlantılar bakım modunda yalnız görüntülenir. Vitrin eklentisi kapatılırsa açılmaz.
- İade talebi, ödeme geçmişi ve kayıtlı adres gibi işlemler yalnız üyelerin Hesabım'ındadır.

## Müşteri kaydı

Vitrin herkese açıkken giriş sayfasında kayıt bağlantısı görünür. Kayıt formu: **Ad soyad**,
**E-posta adresi**, **Şifre**, **Şifre tekrarı**. Kayıttan sonra e-posta adresine doğrulama
bağlantısı gider. Müşteri hesabı **e-posta doğrulanınca açılır**. Ayrıntılar:
[Müşteri hesabı](/vitrin/musteri-hesabi).

## Vitrini kapatmak

Vitrin eklentisi kurulu ve etkinken site herkese açıktır. Siteyi yalnız bayilere açmak için
**Ayarlar › Eklentiler**'de **Vitrin** eklentisini kapatın: ziyaretçiler giriş
sayfasına yönlendirilir, yeni kayıt kapanır, veriler korunur. Geçici kapatma için
**Ayarlar › Genel Ayarlar › Site Erişimi**'ndeki **Bakım modu**nu kullanın. Bkz.
[Site erişimi](/vitrin/ayarlar#site-erisimi).

## Vitrin sayfa adresleri {#adresler}

| Adres | Sayfa |
|---|---|
| `/` | Ana sayfa |
| `/urunler` | Tüm Ürünler |
| `/kampanyali-urunler` | Kampanyalı Ürünler |
| `/yeni-urunler` | Yeni Ürünler |
| `/arama?q=…` | Arama sonuçları |
| `/kategoriler`, `/kategori/{adres}` | Kategori listesi, kategori sayfası |
| `/markalar`, `/marka/{adres}` | Marka listesi, marka sayfası |
| `/urun/{adres}` | Ürün sayfası |
| `/sepet` | Sepetim |
| `/teklif-listesi` | Teklif Listem |
| `/odeme` | Ödeme |
| `/sayfa/{adres}` | İçerik sayfaları (Hakkımızda, Sipariş ve Teslimat …) |
| `/iletisim` | İletişim |
| `/hesabim` | Müşterinin Hesabım alanı |

Panelde ürün listesindeki **Sitede gör** işlemi (aktif "Vitrin" ürünlerinde) ve **İçerik ›
Sayfalar** listesindeki **Görüntüle** bağlantısı bu adresleri yeni sekmede açar.

## API ve MCP {#api-ve-mcp}

Vitrin 1.3.0 ile vitrin içeriği [REST API](/gelistirici/rest-api#eklenti-uc-noktalari) ve
[MCP sunucusu](/gelistirici/mcp#eklenti-araclari) üzerinden de okunur. Eklenti üç API yetkisi ekler
(**Ayarlar › API Anahtarları**):

| Yetki | Ne sağlar |
|---|---|
| `storefront:read` | İçerik sayfaları, üst menü ve kategori menüsü, ana sayfa bölümleri |
| `storefront:write` | İçerik sayfası ekleme (varsayılan taslak) ve güncelleme. Silme panelden yapılır |
| `customers:read` | Vitrinden kayıt olan bireysel müşteriler |

Menüler, ana sayfa bölümleri ve slider API'den yalnız okunur; düzenlemesi panelde kalır. İçerik
sayfası panel editörüyle aynı kurallardan geçer. Anahtarın sahibi panelde aynı işi yapamıyorsa API o
isteği reddeder.

## Eklenti kapatılırsa

Vitrin **Ayarlar › Eklentiler** ekranından kapatılabilir. Kapatınca sistem yeniden
yalnız B2B çalışır: herkese açık site, müşterinin Hesabım'ı ve vitrinin panel ekranları (Ana Sayfa,
Menüler, Görünüm, Slider, Sayfalar, Çerez Yönetimi, İletişim Bilgileri) kaybolur. Veriler **silinmez**. Bayiler bayi
panelini kullanmayı sürdürür. Bkz. [Eklentiler](/yonetim/moduller).
