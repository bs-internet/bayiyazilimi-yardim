# Kargo

Kargo ayarlarının hepsi **Ayarlar › Kargo Yönetimi** bölümündedir. Bölümün iç menüsü:

| Ekran | Ne yapılır |
|---|---|
| **Genel Bakış** | Her ekranın kısa durumu (ör. "Ücretsiz kargo 5.000 ₺ üzeri", "3 grupta özel kural"). Bir sorun varsa kart uyarı olarak görünür. |
| **Kargo Ayarları** | Genel kural (kargoyu kim öder, ücretsiz kargo eşiği), sabit ücret, varsayılan desi, vitrin müşterileri için ayrı kural |
| **Kargo Firmaları** | Firmalar ve desi fiyat tabloları |
| **Bayi Grubu Kuralları** | Bayi gruplarının kargo kuralı, tek tabloda |
| **Bayiye Özel Kurallar** | Tek bir bayiye özel kargo kuralı |
| **Ücretsiz Kargolu Ürünler** | Kargo ücretine girmeyen ürünler |

Kargo ücreti, sepetin toplam desisine göre seçilen kargo firmasının **desi fiyat tablosundan**
hesaplanır. Kargoyu **kimin ödediği** ve **ücretsiz kargo eşiği** ise kurallarla belirlenir:
bayiye özel kural → bayi grubunun kuralı → genel kural.

## Kargoyu kim öder? {#kim-oder}

Her kuralda **Kargo ücreti** alanı üç seçenekten birini alır:

| Seçenek | Ne olur | Siparişte ve e-postada kargo satırı |
|---|---|---|
| **Alıcı Öder** | Kargo ücreti desi tablosundan hesaplanır ve **siparişe eklenir**; alıcı size öder. Ücretsiz kargo eşiği yalnız bu seçenekte çalışır. | Tutar (eşik aşıldıysa "Ücretsiz") |
| **Ücretsiz Kargo** | Kargoyu siz ödersiniz; siparişe ücret eklenmez. | "Ücretsiz" |
| **Teslimatta Kargoya** | Ücret siparişe eklenmez; alıcı paketi teslim alırken kargo firmasına öder (alıcı ödemeli). | "Alıcı ödemeli" |

Sipariş, verildiği anki seçeneği saklar. Kuralı sonradan değiştirmek eski siparişleri etkilemez.

## Kural sırası {#kural-sirasi}

Bir bayinin siparişinde kural şu sırayla aranır. Bir alan boşsa bir sonraki kaynağa bakılır
(kargo ücreti ve eşik ayrı ayrı):

1. **Bayiye özel kural** ([Bayiye Özel Kurallar](#bayiye-ozel)).
2. Bayinin **bayi grubunun kuralı** ([Bayi Grubu Kuralları](#bayi-grubu)).
3. **Genel kural** ([Kargo Ayarları](#kargo-ayarlari)).

Örnek: genel kural "Alıcı Öder, 5.000 TL üzeri ücretsiz". "Toptan" grubunun kuralı "Ücretsiz
Kargo". Gruptaki bir bayiye özel "Alıcı Öder, eşik 10.000 TL" tanımlanırsa o bayi 10.000 TL'nin
altındaki siparişlerde kargo öder; gruptaki diğer bayiler hiç ödemez; grubu olmayan bayiler
5.000 TL'nin altında öder.

Vitrin kuruluysa site ziyaretçileri ve bayi olmayan mağaza müşterileri için **Mağaza müşterileri
(vitrin)** kuralı kullanılır; boş bırakılan alanı genel kuraldan gelir.

## Kargo Ayarları {#kargo-ayarlari}

**Ayarlar › Kargo Yönetimi › Kargo Ayarları**

**Genel kural**: kendi kuralı olmayan bütün bayilere uygulanır.

| Alan | Varsayılan | Açıklama |
|---|---|---|
| **Kargo ücreti** | Alıcı Öder | Kargoyu kim öder: **Alıcı Öder**, **Ücretsiz Kargo**, **Teslimatta Kargoya**. Bkz. [Kargoyu kim öder?](#kim-oder) |
| **Ücretsiz kargo eşiği** | 0 | Sepet bu tutara ulaşırsa (eşit ya da büyük) kargo ücretsiz. Ana para biriminde, KDV dahil sepet tutarıyla karşılaştırılır. 0 = eşik yok. Yalnız **Alıcı Öder**'de anlamlıdır. |
| **Sabit kargo ücreti** | 0 | Yalnız **aktif kargo firması yokken** kullanılır: her siparişe bu ücret eklenir. 0 = ücretsiz. Aktif firma varken alanın altında "Şu an kullanılmıyor" yazar. |
| **Varsayılan ürün desisi** | 1 | Desisi girilmemiş (0) ürünler için **adet başına** kullanılır. 0-1000. |

**Mağaza müşterileri (vitrin)**: yalnız vitrin açıkken görünür. **Kargo ücreti** ve **Ücretsiz
kargo eşiği** alanları boş bırakılırsa genel kural geçerlidir (eşikte 0 = eşik yok, boş = genel
kural).

## Bayi Grubu Kuralları {#bayi-grubu}

**Ayarlar › Kargo Yönetimi › Bayi Grubu Kuralları**: bütün bayi grupları bir tabloda listelenir;
her satırda grubun adı ve bayi sayısı yazar.

- **Kargo ücreti** sütununda seçim yapınca değişiklik **hemen kaydedilir** (satırın sonunda
  onay işareti çıkar). **Genel kural** seçeneği grubun kuralını kaldırır.
- **Ücretsiz kargo eşiği** alandan çıkınca ya da Enter'a basınca kaydedilir. Boş bırakılırsa
  genel kuraldan gelir. Kargo ücreti **Ücretsiz Kargo** ya da **Teslimatta Kargoya** iken eşik
  anlamsız olduğundan kapalıdır.
- Bayi grubu yoksa ekran **Bayiler › Bayi Grupları**'na bağlantı verir.

Aynı alanlar bayi grubu formunda (**Bayiler › Bayi Grupları**) da vardır.

## Bayiye Özel Kurallar {#bayiye-ozel}

**Ayarlar › Kargo Yönetimi › Bayiye Özel Kurallar**: kendi kargo kuralı olan bayilerin listesi.
Bayiye özel kural, bayi grubunun kuralının önüne geçer.

1. Üstteki arama kutusuna bayinin ünvanını, kodunu ya da üye adını / e-postasını yazın (en az
   2 karakter).
2. Bayiyi seçin. Açılan pencerede **Kargo ücreti** ve **Ücretsiz kargo eşiği**'ni girip
   **Kaydet** deyin. Boş bırakılan alan bayi grubundan, grupta da yoksa genel kuraldan gelir.
3. Listedeki bayinin kuralını düzenleyebilir ya da kaldırabilirsiniz. Kural kaldırılınca bayi
   yeniden grubunun ya da genel kuralın kuralını kullanır.

Aynı alanlar bayi düzenleme penceresinde de vardır.

## Ücretsiz Kargolu Ürünler {#ucretsiz-kargolu-urunler}

**Ayarlar › Kargo Yönetimi › Ücretsiz Kargolu Ürünler**: kargo ücretine girmeyen ürünler. Bu
ürünler desi toplamına katılmaz; sepetteki ürünlerin **hepsi** ücretsiz kargoluysa kargo ücreti
alınmaz.

- Ürün adı, SKU ya da barkodla arayın (en az 2 karakter); **Ekle** ile ürün hemen listeye girer.
- Listedeki üründen işareti kaldırmak için satırdaki kaldır düğmesini kullanın.
- Aynı işaret ürün düzenleme ekranındaki **Ücretsiz kargo** alanıdır. Bkz. [Ürünler](/satis/urunler).

## Kargo firmaları

**Ayarlar › Kargo Yönetimi › Kargo Firmaları**. Liste başlığında firma ve aktif firma sayısı yazar.

| Sütun | İçerik |
|---|---|
| **Firma** | Logo, ad, kod. Varsayılan firmada *Varsayılan* etiketi |
| **Desi tablosu** | Tablodaki satır sayısı ya da *Tanımsız* |
| **Ek desi** | Ek desi ücreti |
| **Teslim** | Teslim süresi (gün) |
| **Aktif** | Anahtar: firmayı aktif / pasif yapar |

Hiç aktif firma yoksa **Kargo Ayarları**'ndaki **sabit kargo ücreti** kullanılır; **Genel
Bakış**'taki kart bunu yazar, sabit ücret de 0 ise "Aktif firma yok; kargo ücreti alınmıyor"
uyarısını gösterir. Kurulumla gelen firmalar ve fiyatlar örnektir. Kendi anlaşmanıza göre
düzenleyin.

### Firma eklemek

1. **Yeni firma** (ya da boş listede **Kargo firması ekle**) deyin.
2. **Kod**, **Firma adı**, **Ek desi ücreti (TL)** ve isterseniz **Takip bağlantısı**'nı girin.
3. **Kaydet** deyin. Firma aktif ve "fiyatlar KDV dahil" olarak eklenir, düzenleme ekranı açılır.
4. Desi fiyat tablosunu girin (aşağıda).

### Firma formu {#firma-formu}

**Firma bilgileri**

| Alan | Açıklama |
|---|---|
| **Kod** * | En çok 32 karakter. Harf, rakam, `-` ve `_`. Büyük harfe çevrilir, tekil olmalı. |
| **Sıra** | Sepette firmaların sırası (varsayılan firma her zaman ilk). |
| **Firma adı** * | En çok 255 karakter. Müşteri ödeme adımında bu adı görür. |
| **Logo** | Görsel dosyası, en çok 2 MB. **Logoyu kaldır** ile silinir. |
| **Takip bağlantısı** | Kargo takip sayfasının adresi; `{code}` yerine siparişin takip numarası yazılır. Örn. `https://.../takip?no={code}`. En çok 500 karakter. Tanımlıysa takip numarası sipariş ekranlarında tıklanabilir olur. |
| **Teslim süresi (gün)** | 0-365. Ödeme adımında firmanın yanında gösterilir. |

**Durum**

| Alan | Açıklama |
|---|---|
| **Durum** | *Aktif* / *Pasif*. Pasif firma ödeme adımında sunulmaz. |
| **Varsayılan firma** | Sepette ilk seçili gelen firma. **İsteğe bağlıdır**: hiçbir firma varsayılan değilse sıradaki ilk aktif firma seçili gelir. Bir firmayı varsayılan yapmak diğerinden kaldırır. Pasif firma varsayılan olamaz; varsayılan firma pasif yapılınca işareti kendiliğinden kalkar. |

**Ek desi ücreti ve vergi**

| Alan | Açıklama |
|---|---|
| **Ek desi ücreti (TL)** * | Tablonun en üst desisini aşan her desi için eklenir (başlamış desi tama yuvarlanır). |
| **Fiyatlar KDV dahil** | İşaretli değilse tablo fiyatlarına müşteriye yansıtılırken **%20 KDV** eklenir. |

### Desi fiyat tablosu

Her satır bir desi aralığı ve o aralığın ücretidir (TL). **Bitiş desisi dahildir.**

| Sütun | Açıklama |
|---|---|
| **Başlangıç desi** | Boş bırakılırsa bir önceki satırın bitiş desisi kabul edilir (ilk satırda 0). |
| **Bitiş desi** * | Aralığın üst sınırı. |
| **Fiyat (TL)** * | Bu aralığın ücreti. |

- **Satır ekle** ile satır eklenir, satırdaki sil düğmesiyle silinir. Satırlar kaydederken bitiş
  desisine göre sıralanır. En çok 500 satır.
- Değişiklikler **Tabloyu kaydet** ile kaydedilir. Kayıt tabloyu tamamen değiştirir. Başlangıcı
  bitişinden büyük satır "Desi aralığı hatalı" uyarısı verir.
- **Ücret önizleme** kartında bir desi yazıp **müşteriye yansıyan** ücreti görebilirsiniz
  (kaydedilmemiş satırlarla hesaplanır, KDV ve ek desi dahil).

**Excel'den yükleme:**

1. **Şablon** ile dosyayı indirin. Firmanın tablosu varsa mevcut satırlarla, yoksa örnek
   aralıklarla (0-1, 1-2, 2-3, 3-5, 5-10, 10-15, 15-20, 20-30) iner.
2. Dosyayı doldurun. İlk sayfa okunur, ilk satır başlıktır. Sütunlar
   `Desi Başlangıç | Desi Bitiş | Fiyat` ya da `Desi | Fiyat` olabilir. İkincisinde her satır bir
   üst sınırdır, alt sınır önceki satırın üstüdür. Fiyatta `TL`, `₺` ve `1.250,50` biçimi kabul
   edilir.
3. Dosyayı (yalnız `.xlsx`, en çok 5 MB) yükleyin. Tablo **tamamen** dosyadakiyle değişir.

### Silme

Siparişlerde kullanılmış firma silinemez; pasifleştirin. Pasif firma ödeme adımında sunulmaz,
eski siparişlerde adı görünmeye devam eder.

## Kargo ücreti nasıl hesaplanır? {#hesaplama}

Sırasıyla:

1. Bayinin kuralı bulunur ([Kural sırası](#kural-sirasi)). Kargo ücreti **Ücretsiz Kargo** ya
   da **Teslimatta Kargoya** ise siparişe kargo ücreti **eklenmez**; hesap burada biter.
2. Sepetteki **tüm ürünler** "Ücretsiz kargo" işaretliyse kargo **ücretsiz**.
3. **Ücretsiz kargo eşiği** tanımlıysa ve sepetin KDV dahil ürün toplamı (kampanya indirimleri
   düşülmüş) ana para birimine çevrildiğinde eşiğe ulaşıyorsa kargo **ücretsiz**.
4. **Aktif firma yoksa** sabit kargo ücreti alınır (0 ise ücretsiz).
5. Firma varsa: "Ücretsiz kargo" işaretli ürünler hariç, kalan ürünlerin **toplam desisi**
   hesaplanır: ürün desisi × adet (desisi 0 olan ürün için varsayılan ürün desisi).
6. Toplam desi, müşterinin seçtiği firmanın tablosunda aranır:
   - Desi bir aralığa düşüyorsa o satırın fiyatı.
   - Tablonun en üst desisini aşıyorsa: son satırın fiyatı + her aşan (başlamış) desi için
     **ek desi ücreti**.
   - Firma "Fiyatlar KDV dahil" değilse fiyata %20 KDV eklenir.
7. Tutar sepetin para birimine çevrilir.

**Kampanyalar:** ücretsiz ya da sabit ücretli kargo veren bir kampanya uygulanıyorsa, kampanyanın
kargo ücreti ile yukarıdaki normal ücretten **düşük olanı** alınır (ör. eşik aşıldıysa ücretsiz
kalır). Bkz. [Kampanyalar](/musteriler/kampanyalar).

**Teklifler:** tekliflerde kargo tablosu kullanılmaz; teklifte girdiğiniz kargo ücreti geçerlidir.
Teklifte kargo ücreti yazılmışsa ücret toplama girdiği için sipariş bayinin kuralı **Teslimatta
Kargoya** olsa bile "alıcı ödemeli" işaretlenmez (kargo iki kez ödenmez). Ücret yazılmamışsa
bayinin kuralı geçerlidir. Bkz. [Teklifler](/satis/teklifler).

**Sipariş düzenleme:** alıcı ödemeli bir siparişi düzenlerken kargo ücreti yazarsanız ücret
toplama girer ve sipariş artık "alıcı ödemeli" görünmez. Bkz.
[Sipariş düzenleme](/satis/siparis-detayi#siparisi-duzenle).

**Örnek:** Tablo 0-1: 80 TL, 1-2: 95 TL, 2-3: 110 TL. Ek desi ücreti 15 TL. Fiyatlar KDV dahil.
Sepette desisi 1,5 olan üründen 3 adet var → toplam 4,5 desi. Tablo 3'te biter; 1,5 desi
aşar, 2 desiye yuvarlanır → 110 + 2 × 15 = **140 TL**.

::: warning Aktif firmanın tablosu boş olmasın
Aktif bir firmanın desi tablosu yoksa o firmayla kargo hesaplanamaz ve müşteri "… için desi
fiyat tablosu tanımlı değil." hatası alır. Tablosunu girmediğiniz firmayı pasif tutun.
:::

## Ödeme adımında ve siparişte

- Aktif firma varsa müşteri ödeme adımında **Kargo Firması** seçer (varsayılan firma, yoksa
  sıradaki ilk firma seçili gelir). Her firmanın ücreti ve teslim süresi gösterilir.
- Siparişe firma, toplam desi, kargo ücreti ve kargoyu kimin ödediği yazılır. Teslimatta
  Kargoya kuralındaki bayinin siparişinde kargo satırında "Alıcı ödemeli" yazar.
- Kargoya verirken sipariş detayında **Durumu değiştir** penceresinden kargo firması ve **takip
  numarası** girilir. Müşteriye giden e-postada firma ve takip numarası yer alır. Firmanın takip
  bağlantısı tanımlıysa müşteri siparişinden kargoyu izleyebilir. Bkz.
  [Sipariş detayı](/satis/siparis-detayi#durum).

## REST API

Hesapta (`accounts`) `shipping_payer` (`buyer` / `seller` / `receiver`, boş = gruptan / genel)
ve `free_shipping_threshold` okunur ve yazılır; siparişte `totals.shipping_payer` döner. Bkz.
[REST API](/gelistirici/rest-api).
