# Satış Ayarları

**Ayarlar › Satış ve Ödeme › Satış Ayarları** fiyatların KDV dahil / hariç gösterimini, teklif
geçerlilik süresini, iade talebi süresini, yönetici bildirimlerinin gideceği e-posta adresini ve
ödeme yöntemlerinin en düşük tutarını belirler; kart ekranı önizlemesi de buradan açılır.
**Kaydet** ile kaydedilir. Değişiklik etkinlik kayıtlarına yazılır.

**Satış ve Ödeme** bölümünde ayrıca [Cari Ayarları](/cari/#cari-ayarlari),
[Banka Hesapları](/cari/havale#banka-hesaplari) ve
[Vergi Oranları](/yonetim/tanimlamalar#vergi-oranlari) bulunur. Bölümün **Genel Bakış** sayfası her
ekranın kısa durumunu gösterir (ör. "Bayi fiyatları KDV hariç · teklif 15 gün · iade 14 gün";
havale açık ama aktif banka hesabı yoksa "Aktif hesap yok; havale / EFT gösterilmiyor" uyarısı).

## Fiyat gösterimi

Ürün fiyatları her zaman KDV hariç girilir. Bu ayar, müşterilerin ürün listesinde ve ürün
sayfasında fiyatı nasıl göreceğini seçer.

| Alan | Seçenekler | Varsayılan | Açıklama |
|---|---|---|---|
| **Bayi** | *KDV dahil* / *KDV hariç (girildiği gibi)* | KDV hariç | Giriş yapmış bayiler için |
| **Ziyaretçi / müşteri** | *KDV dahil* / *KDV hariç (girildiği gibi)* | KDV dahil | Yalnız [Vitrin eklentisi](/vitrin/) kuruluysa görünür. Giriş yapmamış ziyaretçiler ve bayi olmayan müşteriler için |

Bu ayar yalnız fiyatların nasıl gösterileceğini etkiler. Sipariş tutarını değiştirmez (siparişe
KDV her durumda eklenir).

## Teklif ve iade

| Alan | Sınır | Varsayılan | Açıklama |
|---|---|---|---|
| **Teklif geçerlilik süresi (gün)** | 1-365 | 15 | Teklif gönderilirken geçerlilik bitiş tarihi boşsa (ya da süresi geçmişse) gönderim gününe bu kadar gün eklenir. Onaylanan teklif bu süre içinde siparişe dönüştürülebilir. Bkz. [Teklifler](/satis/teklifler). |
| **İade talebi süresi (gün)** | 0-365 | 14 | Müşteri, siparişin kargoya verildiği tarihten itibaren bu kadar gün içinde iade talebi açabilir. Ekrandaki açıklama: "Sipariş kargoya verildikten sonra bu süre içinde iade talebi açılabilir. 0 = iade kapalı." Bkz. [İadeler](/satis/iadeler). |

::: info İade süresi 0 olursa
**0** girildiğinde iade tamamen kapanır: hiçbir sipariş için iade talebi açılamaz. Müşteri yine
de denerse "İade talebi kabul edilmiyor." uyarısını görür.
:::

Değişiklik yalnız bundan sonraki işlemleri etkiler: gönderilmiş tekliflerin bitiş tarihi
değişmez. İade süresi ise talep açılırken o anki ayara göre denetlenir.

## Bildirimler {#bildirimler}

| Alan | Açıklama |
|---|---|
| **Bildirim e-postası** | İsteğe bağlı. Ekrandaki açıklama: "Yeni sipariş, ödeme, teklif ve iade talepleri bu adrese bildirilir. Boşsa yöneticilere e-posta gitmez." Havale bildirimleri ve müşterinin teklife verdiği yanıtlar da bu adrese gelir. Tek bir e-posta adresi yazılır. Sitede görünmez. |

::: warning Boş bırakırsanız
Bildirim e-postası boşsa yeni sipariş, teklif, iade ve havale bildirimleri size **hiç gelmez**.
Bkz. [E-posta ve bildirimler](/yonetim/e-posta-bildirimleri).
:::

## Ödeme yöntemleri için en düşük tutar {#en-dusuk-tutar}

Her ödeme yöntemi (Havale / EFT, cari hesaba (vadeli), kurulu kart eklentileri …) için bir alan
vardır. Sipariş tutarı (KDV dahil, ana para biriminde) burada yazan tutarın **altındaysa** o
yöntem ödeme ekranında hiç gösterilmez; bayi kalan yöntemlerden birini seçer. Boş bırakılan (ya
da 0 yazılan) yöntemde sınır yoktur.

| Örnek | Ne olur |
|---|---|
| Cari hesaba (vadeli): **5.000** | 5.000 TL'nin altındaki siparişe vade açılmaz; bayi peşin (havale, kart) öder. Kredi limiti dolmamış olsa bile geçerlidir. |
| Havale / EFT: **500** | Küçük tutarlı havaleleri tek tek takip etmek istemiyorsanız; 500 TL'nin altında bayi kartla ya da vadeli öder. |

- **Kredi limitinden farkı:** kredi limiti bayinin **toplam borcunu üstten** sınırlar; bu ayar
  **tek bir siparişin tutarını alttan** sınırlar. Biri diğerinin yerine geçmez.
- Bütün yöntemlere tutar yazarsanız, en küçüğünün altındaki siparişte hiçbir yöntem kalmaz ve
  sipariş verilemez.
- Ayar yalnız sipariş ödemesinde geçerlidir; cari borç ödemesini (ör. kartla cari ödeme)
  etkilemez.

## Kartla ödeme {#kartla-odeme}

| Alan | Açıklama |
|---|---|
| **Kart ekranı önizlemesi** | Varsayılan kapalı. Sanal pos bağlanmadan önce kartla ödeme akışını (ödeme sayfası → kart ekranı) gösterir; **ödeme almaz**. Bkz. [Kart ekranı önizlemesi](/cari/kartla-odeme#onizleme). |

## İlgili ayarlar

- Kargo: **Ayarlar › Kargo Yönetimi**: bkz. [Kargo](/satis/kargo).
- Vade uyarısı, vade ve ödeme bağlantısı hatırlatmaları, kredi limitinin gösterimi, çek / senet:
  **Cari Ayarları**: bkz. [Cari hesap](/cari/#cari-ayarlari).
- Havale / EFT ve havale indirimi: **Banka Hesapları**: bkz. [Havale](/cari/havale).
- Bayi ve bayi grubu indirimleri: bkz. [Fiyat ve indirimler](/musteriler/fiyat-ve-indirimler).
