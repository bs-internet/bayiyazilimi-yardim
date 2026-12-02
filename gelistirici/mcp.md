# MCP sunucusu

Bayi Yazılımı, yapay zekâ asistanlarının (Claude, ChatGPT, Cursor gibi **Model Context Protocol**
destekleyen istemciler) sisteminize bağlanması için bir **MCP sunucusu** içerir. Asistana "B-120 kodlu
üründen depoda kaç adet var?", "ACME bayisinin bakiyesi ne?" ya da "ACME için 10 adet B-120 siparişi
aç" diyebilirsiniz. Bayiler de kendi anahtarlarıyla aynı adrese bağlanabilir (bkz. [Bayi
asistanı](#bayi-asistani)).

| | |
|---|---|
| Adres | `https://{alan-adınız}/api/mcp` |
| Taşıma | Streamable HTTP (oturumsuz, JSON yanıt) |
| Kimlik | REST API anahtarı: `Authorization: Bearer <anahtar>` |

MCP araçları REST API'nin uç noktalarını çağırır: doğrulama, yetki ve sonuç API ile aynıdır.
Anahtara verilmeyen yetkinin araçları asistana **hiç listelenmez**. Asistana yalnız okuma yaptırmak
için anahtara yalnız okuma yetkilerini verin (bkz. [Yetkiler](/gelistirici/rest-api#yetkiler)).

## Bağlanma {#baglanma}

1. Panelde **Ayarlar › API Anahtarları** ekranından asistan için ayrı bir anahtar oluşturun.
   Adres aynı ekranın üstünde "MCP adresi" olarak yazar.
2. İstemciye ekleyin.

**Claude Code:**

```bash
claude mcp add --transport http bayiyazilimi https://bayi.ornek.com/api/mcp \
  --header "Authorization: Bearer 9d6c2a4e-…|bayi_kL3x…"
```

**Claude Desktop / Cursor** (`mcpServers` ayarı):

```json
{
  "mcpServers": {
    "bayiyazilimi": {
      "type": "http",
      "url": "https://bayi.ornek.com/api/mcp",
      "headers": { "Authorization": "Bearer 9d6c2a4e-…|bayi_kL3x…" }
    }
  }
}
```

## Araçlar {#araclar}

| Araç | Yetki | Ne yapar |
|---|---|---|
| `get_api_info` | — | Sistem adı, sürüm, ana para birimi, anahtarın yetkileri |
| `search_products` | `products:read` | Ad, stok kodu ya da barkodla ürün arama |
| `get_product` | `products:read` | Stok koduyla ürün, fiyat ve depo stokları |
| `get_stock` | `products:read` | Depo bazında stok |
| `list_categories`, `list_brands`, `list_warehouses`, `list_currencies` | `products:read` | Tanımlar (para birimlerinde güncel kur) |
| `create_product`, `update_product`, `update_prices` | `products:write` | Ürün ekleme, güncelleme, toplu fiyat |
| `create_category`, `update_category`, `create_brand`, `update_brand` | `catalog:write` | Kategori ve marka ekleme / güncelleme (slug ile) |
| `set_stock` | `stock:write` | Depo stoğunu mutlak miktar olarak yazma |
| `list_orders`, `get_order`, `list_carriers` | `orders:read` | Siparişler; kargo firmaları (durumu kargoya verirken `carrier` kodu) |
| `create_order`, `update_order_status` | `orders:write` | Sipariş açma (bayi fiyatıyla), durum değiştirme |
| `record_invoice` | `orders:write` | Siparişi "faturalandı" işaretleyip fatura numarasını yazma (sistem fatura kesmez; boş numara işareti kaldırır) |
| `update_order_lines` | `orders:write` | Siparişin ürünlerini düzenleme (panelde sipariş düzenleme yetkisi de gerekir) |
| `send_order_payment_link` | `orders:write` | Bayiye kartla ödeme bağlantısı e-postalama (ödeme bağlantısı yetkisi de gerekir) |
| `collect_order_payment` | `ledger:write` | Siparişe bağlı tahsilat yazma (tahsilat yetkisi de gerekir; `idempotency_key` zorunlu) |
| `list_accounts`, `get_account`, `list_account_transactions`, `list_dealer_groups` | `accounts:read` | Cari hesaplar, bakiye ve kredi, hareketler; bayi grupları ve iskontoları |
| `create_account`, `update_account` | `accounts:write` | Cari hesap (bayi / müşteri) açma, yalnız verilen alanları güncelleme. Bayinin giriş kullanıcısı bu araçla açılmaz, panelden davet edilir |
| `record_account_transaction` | `ledger:write` | Tahsilat ya da dekont |

Yazan araçlar gerçek kayıt oluşturur; istemciler bu araçları kullanıcıya sormadan çağırmamalıdır
(araç tanımlarında `readOnlyHint` bu ayrımı belirtir). Her araç çağrısı API istek sınırına sayılır.

## Bayi asistanı {#bayi-asistani}

Aynı `/api/mcp` adresi **bayinin kendi anahtarını** da kabul eder ve araç setini anahtarın sahibine göre
seçer: yönetici anahtarı yukarıdaki araçları, bayi anahtarı yalnız bayi araçlarını görür. Bayi asistanı
yalnız bayinin **kendi hesabını** görür; başka bayinin verisine, yönetici uç noktalarına ve eklenti
araçlarına erişemez.

- **Açmak:** yönetici **Ayarlar › API Anahtarları** ekranındaki **Bayi asistanı (MCP)** anahtarını açar
  (varsayılan kapalı; bkz. [API Anahtarları](/yonetim/api-anahtarlari#bayi-asistani)).
- **Anahtar:** bayi, bayi panelinde **Hesabım › Yapay Zekâ Asistanı** ekranından kendi anahtarını
  oluşturur. Anahtar en çok **1 yıl** geçerlidir; bayi onu aynı ekrandan iptal eder. Kullanıcı rehberi:
  [Yapay Zekâ Asistanı](/bayi-paneli/yapay-zeka-asistani).
- **Kapatmak:** panelde anahtar kapatılınca bayi anahtarları hemen çalışmaz (anahtarlar silinmez, yeniden
  açılınca çalışır). Kısıtlı (taslak) bayinin anahtarı yalnız okur.

Araçlar bayi API'sini (`/api/v1/me`) çağırır:

| Araç | Yetki | Ne yapar |
|---|---|---|
| `get_my_account` | `dealer:read` | Cari bakiye (borçlu / alacaklı), çalışma şekli; vadeli hesapta kredi limiti (gösterim açıksa), kullanılabilir limit, vadesi geçen borç |
| `search_products` | `dealer:read` | Ad, stok kodu ya da barkodla ürün arama; bayinin kendi fiyatı (KDV hariç ve dahil), stok, sipariş adetleri |
| `list_my_orders`, `get_my_order` | `dealer:read` | Bayinin siparişleri; durum, kalemler, ödeme, kargo takibi, fatura |
| `get_my_statement` | `dealer:read` | Cari ekstre, açılış / kapanış bakiyesi, yaklaşan ve geçen vadeler (tarih aralığıyla) |
| `prepare_cart` | `dealer:cart` | Stok kodu / barkod ve adetlerden **kayıtlı sepet** hazırlar; eklenemeyen satırlar sebebiyle döner |

::: warning Bayi asistanı sipariş vermez
Sipariş veren bayi aracı yoktur. `prepare_cart` yalnız kayıtlı sepet açar; bayi siparişi panelde
**Kayıtlı Sepetler**'den sepete yükleyip kendisi tamamlar. Böylece fiyat, ödeme yöntemi ve teslimat
bilgisi her zaman bayinin gözü önünde onaylanır.
:::

Eklentiler bayi araçları eklemek için `mcp.dealer_tools` filtresini kullanır (`mcp.tools` ile aynı biçim).

## Eklenti araçları {#eklenti-araclari}

Kurulu ve etkin eklentiler kendi araçlarını ekler. Bunlar yalnız **yönetici anahtarıyla** görünür ve
anahtarda eklentinin yetkisi varsa listelenir; ayrıca anahtarın sahibinin panelde aynı işi yapma izni
denetlenir. Eklenti yetkileri **Ayarlar › API Anahtarları** ekranındaki yetki listesine eklenir.

**Sevkiyat** (1.1.0+):

| Araç | Yetki | Ne yapar |
|---|---|---|
| `list_shipments` | `shipments:read` | Dağıtım turları; tarih (aralığı), durum, personel ve araca göre |
| `get_shipment` | `shipments:read` | Sevkiyat numarasıyla duraklar, sonuçları ve siparişleri |
| `list_delivery_vehicles`, `list_delivery_drivers` | `shipments:read` | Araçlar ve dağıtım personeli (kimlikleri sevkiyat açarken gerekir) |
| `create_shipment` | `shipments:write` | "Hazırlanıyor" durumundaki siparişlerden planlanmış sevkiyat açar (teslimat sırası verilen sıra) |
| `start_shipment` | `shipments:write` | Sevkiyatı yola çıkarır: siparişler "Kargoya Verildi" olur, müşteriye bildirim gider |
| `cancel_shipment` | `shipments:write` | Yola çıkmamış sevkiyatı iptal eder; siparişlere dokunmaz |

**Plasiyer** (1.1.0+):

| Araç | Yetki | Ne yapar |
|---|---|---|
| `list_reps`, `get_rep` | `reps:read` | Plasiyerler, aylık hedef, prim oranı (prim açıksa), atanmış bayiler |
| `list_rep_visits` | `reps:read` | Ziyaret notları; plasiyer, bayi ve tarih aralığına göre |
| `list_rep_collections` | `reps:read` | Sahada alınan tahsilatlar; durum (onay bekliyor / onaylandı / reddedildi), plasiyer, bayi, tarih |
| `get_rep_performance` | `reps:read` | Seçilen ayda plasiyer başına net satış, hedef ve gerçekleşme, onaylı tahsilat, ziyaret, prim |
| `approve_rep_collection` | `rep-collections:approve` | Bekleyen tahsilatı onaylar ve bayinin carisine işler |
| `reject_rep_collection` | `rep-collections:approve` | Bekleyen tahsilatı nedeniyle reddeder (cariye işlenmez) |

**Vitrin** (1.3.0+):

| Araç | Yetki | Ne yapar |
|---|---|---|
| `list_pages`, `get_page` | `storefront:read` | İçerik sayfaları (Hakkımızda, Teslimat …), HTML içeriğiyle |
| `create_page`, `update_page` | `storefront:write` | İçerik sayfası ekleme (varsayılan taslak) ve güncelleme |
| `list_menu_items` | `storefront:read` | Üst menü ya da "Tüm Kategoriler" menüsünün öğeleri |
| `list_home_sections` | `storefront:read` | Ana sayfa bölümleri (slider, ürün şeridi, banner …) |
| `list_customers`, `get_customer` | `customers:read` | Vitrinden kayıt olan bireysel müşteriler |

Eklenti araçlarının karşılığı olan REST uç noktaları [api.bayiyazilimi.com](https://api.bayiyazilimi.com)
belgesinde eklenti başlıkları altındadır.

## Eklentiler için {#eklentiler-icin}

Eklenti kendi aracını `mcp.tools` filtresiyle ekler; araç bir API uç noktasına iç istek tanımlar:

```php
hooks()->filter('mcp.tools', fn (array $value) => [...$value, 'list_shipments' => [
    'title' => 'Sevkiyatlar',
    'description' => 'Açık sevkiyatlar.',
    'ability' => 'shipments:read',
    'readOnly' => true,
    'schema' => ['type' => 'object', 'properties' => (object) []],
    'request' => fn (array $args) => ['GET', 'v1/shipments'],
]]);
```
