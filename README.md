# Manav Etiket

Manavlar için sesli fiyat etiketi uygulaması. Ürünü ve fiyatı söyle (“patates kilo 20 lira”), etiket hazır. Termal yazıcıda (beyaz ya da sarı kağıt) veya A4’te yazdırılır.

**Uygulama:** https://ilica-manav.ckayain.workers.dev  
**Kaynak kodu:** https://github.com/Dr--Feelgood/manav-etiket

## Özellikler
- Türkçe sesli giriş, istersen yazarak giriş
- 131 meyve ve sebzelik liste (`urunler.json`): yanlış duyulan kelimeleri düzeltir (ör. “tv” → Kivi)
- Etikette 100 g’daki yaklaşık besin değerleri (≈), yıldızlarla (İçerir / İyi kaynak / Çok zengin) ve neye iyi geldiği
- Çanakkale domatesi, Antalya üzümü, çeri domates gibi çeşitler ana ürünün besin değerlerini alır
- Etikette ürünün kendi çizimi, yazının olmadığı boş yerde (82 çizim)
- Termal kağıtta sadece siyah, normal kağıtta renkli baskı
- Telefona uygulama olarak yüklenebilir, internetsiz çalışır (sesli giriş hariç)

## Gizlilik
- Hesap yok, reklam yok, takip yok.
- Ürünler ve fiyatlar sadece telefonun tarayıcı hafızasında (`localStorage`) saklanır, hiçbir sunucuya gönderilmez.
- Sesli girişte konuşma, telefonun kendi ses tanıma servisiyle yazıya çevrilir (Android’de Google, iPhone’da Apple). Uygulama ses kaydetmez.
- Dış bağlantılar: Google Fonts (yazı tipleri) ve cdnjs (PDF aracı jsPDF).

## Dosyalar
| Dosya | Görevi |
|---|---|
| `index.html` | Uygulamanın tamamı: ekran, sesli giriş, etiket çizimi, yazdırma |
| `urunler.json` | Meyve ve sebze listesi, birimleri ve çizimleri |
| `sw.js` | İnternetsiz çalışma |
| `manifest.json`, `icon-192.png`, `icon-512.png` | Uygulama adı ve simgesi |
| `kod.html` | Uygulama içinde kaynak kodunu gösteren sayfa |

Derleme gerekmez: dosyalar herhangi bir statik sunucuya (Cloudflare, GitHub Pages vb.) konup açılır.

## Lisans
MIT, bkz. `LICENSE`.
