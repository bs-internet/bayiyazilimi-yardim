# Yapay Zekâ Asistanı

**Hesabım › Yapay Zekâ Asistanı**: Claude, ChatGPT gibi bir yapay zekâ asistanını bayi hesabınıza
bağlarsınız. Sonra panele girmeden asistana "B-120 kaç lira, stokta var mı?", "bakiyem ne kadar?",
"geçen ayki siparişlerim" diye sorabilir, istediğiniz ürünlerle sepet hazırlatabilirsiniz.

::: info Ekranı göremiyorsanız
Bu ekran yalnız firmamız bayi asistanını açtığında **Hesabım** bölümünde (Adreslerim'in yanında)
görünür. Menüde yoksa
bizimle iletişime geçin.
:::

## Asistan neler yapar? {#neler-yapar}

Asistan **yalnız sizin hesabınızı** görür. Başka bayilerin bilgisine erişemez.

| Asistana sorabilirsiniz | Asistanın baktığı |
|---|---|
| Hesabım | Cari bakiyeniz (borçlu / alacaklı), çalışma şekliniz; vadeli çalışıyorsanız kredi limitiniz (gösteriliyorsa), kullanılabilir limit ve vadesi geçen borç |
| Ürün arama | Ad, stok kodu ya da barkodla ürün; **size özel fiyat** (KDV hariç ve dahil), stok, en az / en çok sipariş adedi |
| Siparişlerim | Siparişleriniz, durumları, kalemleri, ödeme, kargo takibi ve fatura bilgisi |
| Cari ekstrem | Cari hareketleriniz, açılış / kapanış bakiyesi, yaklaşan ve geçen vadeler (tarih aralığıyla) |
| Sepet hazırlama | Söylediğiniz ürün ve adetlerle bir **kayıtlı sepet** |

::: warning Asistan sipariş vermez
Asistan sizin adınıza **sipariş veremez**. "Şu ürünlerden sipariş ver" derseniz bir **kayıtlı sepet**
hazırlar. Siparişi [Kayıtlı Sepetler](/bayi-paneli/kayitli-sepetler) ekranından sepeti açıp
**Sipariş ver** ile **siz** tamamlarsınız. Böylece fiyatı, ödeme yöntemini ve teslimat bilgisini her
zaman kendiniz görüp onaylarsınız.
:::

Asistanın hazırladığı sepetin adı, siz bir ad söylemezseniz "Asistan sepeti *tarih saat*" olur.
Sepete eklenemeyen ürünleri (bulunamayan, satışta olmayan, adedi uygun olmayan) asistan sebebiyle
size söyler. Hiçbir ürün eklenemezse sepet açılmaz.

## Anahtar oluşturmak {#anahtar-olusturmak}

Asistanın hesabınıza bağlanmak için kullandığı şifreye **anahtar** denir.

1. Sağ üstte adınıza tıklayıp **Hesabım**'ı açın, bölüm menüsünden **Yapay Zekâ Asistanı**'nı
   seçin.
2. **Yeni anahtar** bölümünü doldurun:

   | Alan | Açıklama |
   |---|---|
   | **Ad** | Anahtarı tanımanız için bir ad (ör. "Claude (telefon)") |
   | **Asistan neler yapabilsin?** | **Hesabımı, siparişlerimi, cari hareketlerimi, ürün fiyat ve stoklarını okuma** ve **Kayıtlı sepet hazırlama (sipariş vermez)**. İkisi de işaretli gelir. Asistanın yalnız bilgi vermesini istiyorsanız sepet hazırlamayı kaldırın |

3. **Anahtar oluştur**'a basın.
4. Üstte **Yeni asistan anahtarınız** kutusu açılır. Anahtarı **Kopyala** ile kopyalayın.

::: danger Anahtar yalnız bir kez gösterilir
Bu sayfadan ayrıldığınızda anahtar bir daha gösterilmez. Kaybederseniz eskisini iptal edip yeni bir
anahtar oluşturun. Anahtarı şifreniz gibi saklayın; kimseyle paylaşmayın.
:::

Anahtar en çok **1 yıl** geçerlidir. Süresi dolunca yeni anahtar oluşturursunuz. Aynı anda en çok **10** etkin anahtarınız olabilir; fazlası için kullanmadığınızı silin. Ekranın üstünde
asistana vereceğiniz **MCP adresi** yazar (ör. `https://bayi.ornek.com/api/mcp`).

## Asistanı bağlamak {#baglamak}

Aşağıdaki örneklerde `https://bayi.ornek.com/api/mcp` yerine ekranınızdaki **MCP adresi**ni,
`9d6c2a4e-…|bayi_kL3x…` yerine kopyaladığınız anahtarı yazın.

**Claude Code:** anahtarı oluşturunca kutuda hazır komut da çıkar (**Claude Code için:**). Kopyalayıp
terminalde çalıştırın:

```bash
claude mcp add --transport http bayi https://bayi.ornek.com/api/mcp \
  --header "Authorization: Bearer 9d6c2a4e-…|bayi_kL3x…"
```

**Claude Desktop / Cursor** (`mcpServers` ayarı):

```json
{
  "mcpServers": {
    "bayi": {
      "type": "http",
      "url": "https://bayi.ornek.com/api/mcp",
      "headers": { "Authorization": "Bearer 9d6c2a4e-…|bayi_kL3x…" }
    }
  }
}
```

Başka bir asistan kullanıyorsanız, **MCP** (Model Context Protocol) bağlantısı ekleme ayarına aynı
adresi ve `Authorization: Bearer <anahtar>` başlığını girin.

## Örnek sorular {#ornek-sorular}

- "B-120 kodlu ürün kaç lira, stokta var mı?"
- "Vida ile ilgili ürünleri fiyatlarıyla listele."
- "Cari bakiyem ne kadar? Vadesi geçen borcum var mı?"
- "Kasım ayı ekstremi çıkar."
- "Geçen ay verdiğim siparişler hangileri, kargoya verilenlerin takip numarası ne?"
- "S2611150007 numaralı siparişimin durumu ne?"
- "B-120'den 10, B-125'ten 5 adet için 'Haftalık sipariş' adlı bir sepet hazırla."

Sepeti hazırlattıktan sonra **Kayıtlı Sepetler**'e girip sepeti kontrol edin ve siparişi verin.

## Anahtarlarım {#anahtarlarim}

**Anahtarlarım** listesinde oluşturduğunuz anahtarlar, verdiğiniz izinler, son kullanım zamanı ve
geçerlilik sonu görünür. Bir anahtarı artık kullanmıyorsanız ya da başkasının eline geçtiğinden
şüpheleniyorsanız **İptal et** ile onaylayıp iptal edin: o anahtarı kullanan asistan **hemen**
erişimini kaybeder. İptal geri alınamaz.

::: info Erişim firmamızca kapatılabilir
Firmamız bayi asistanını kapatırsa anahtarlarınız çalışmaz ve ekran menüden kalkar. Yeniden
açıldığında süresi dolmamış anahtarlarınız tekrar çalışır.
:::
