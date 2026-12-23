# Nabız Canlı – BLM3007 Grup-22

İnternet Üzerinden Kalp Atışı İzleme Programı'nın telefon ekranı. ThingSpeak'teki son nabız değerini okur, kalbi o hızda attırır ve ekran rengini duruma göre değiştirir. Ziyaretçiler "Efor testi" bölümünde dinlenme ve hareket sonrası nabızlarını karşılaştırabilir.

## Dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Uygulamanın tamamı (tasarım + kod tek dosyada) |
| `manifest.webmanifest` | "Ana Ekrana Ekle" için uygulama bilgileri |
| `sw.js` | Uygulama gibi açılmasını sağlayan küçük önbellek dosyası |
| `icons/` | Ana ekran simgeleri |

## 1. ThingSpeak kanal numarasını bulun

1. thingspeak.com'a girin → **Channels → My Channels** → kanalınıza tıklayın.
2. Sayfanın üstünde **Channel ID: 1234567** gibi bir numara yazar. Bunu not edin.
3. **Sharing** sekmesinde **"Share channel view with everyone"** seçerseniz başka anahtar gerekmez.
   Kanal gizli kalacaksa **API Keys** sekmesindeki **Read API Key**'i not edin.

> ⚠ **Write API Key'i asla bu sayfaya yazmayın.** O anahtar Arduino'nun içinde kalmalı; sayfaya konursa herkes kanala sahte veri yazabilir.

## 2. Kanal numarasını sayfaya yazın

`index.html` dosyasını Not Defteri ile açın, en üstteki `CONFIG` bölümünü bulun:

```js
const CONFIG = {
  kanal: "1234567",      // kendi Channel ID'niz
  okumaAnahtari: "",     // kanal herkese açıksa boş bırakın
```

Kaydedin. (Bunu yapmazsanız sayfa demo verisiyle açılır; kanal numarası telefondan ⚙ Ayarlar ile de girilebilir.)

## 3. GitHub Pages'te ücretsiz yayınlayın

1. github.com'da ücretsiz hesap açın (varsa giriş yapın).
2. Sağ üstteki **+ → New repository**. Ad: `nabiz` → **Public** → **Create repository**.
3. Açılan sayfada **"uploading an existing file"** bağlantısına tıklayın.
4. Bu klasördeki **tüm dosyaları ve `icons` klasörünü** sürükleyip bırakın → **Commit changes**.
5. **Settings → Pages** → *Branch* kısmında **main** ve **/(root)** seçin → **Save**.
6. 1–2 dakika sonra adres hazır olur:
   `https://KULLANICI-ADINIZ.github.io/nabiz/`

Adres HTTPS olduğu için iPhone'da "Ana Ekrana Ekle" ve uygulama modu çalışır.

## 4. QR kod

Sayfayı telefonda açın → alttaki **QR kod** sekmesi → **QR'ı indir (PNG)**. Bu resmi posterinize veya sunum slaytına koyun. Okutan herkes sayfayı açar.

## 5. Telefona uygulama gibi ekleme

- **iPhone (Safari):** Paylaş düğmesi (kare + yukarı ok) → **Ana Ekrana Ekle**.
- **Android (Chrome):** Sağ üst menü → **Uygulamayı yükle** / **Ana ekrana ekle**.

## Nasıl çalışır?

- Sayfa her 20 saniyede `https://api.thingspeak.com/channels/ID/feeds.json?results=20` adresinden son 20 ölçümü okur (field1 = BPM).
- Kalp, `60 / BPM` saniyede bir atar: 70 BPM'de sakin, 120+ BPM'de hızlı.
- Renkler: **yeşil** normal (50–120), **kırmızı** yüksek (>120), **mavi** düşük (<50), **gri** son ölçüm 90 saniyeden eskiyse.
- Arduino veriyi ~20 saniyede bir gönderdiği için ekran, sensörün 20–30 saniye gerisinden gelir. Bu normaldir.
- Efor testi sonuçları yalnızca o telefonun tarayıcısında (localStorage) saklanır, hiçbir yere gönderilmez.

## Sunum ipucu

Efor testinde 2. adım butonu, buluta **yeni** bir ölçüm gelene kadar kapalı kalır. Böylece dinlenme değeri yanlışlıkla iki kez kaydedilmez. Ziyaretçi hareket ettikten sonra parmağını sensörde 20–30 saniye tutmalıdır.

*Eğitim amaçlı prototiptir, tıbbi cihaz değildir.*
