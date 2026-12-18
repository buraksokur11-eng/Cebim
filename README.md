# Cebim — ücretsiz, cihaz içi finans takip uygulaması

## Özellikler
- Gelir, gider ve hesaplar arası transfer kaydı
- Hesap ve kredi kartı tanımlama
- Aylık özet ve kategori bazlı harcama raporu
- JSON yedeği dışa aktarma ve geri yükleme
- Veriler tarayıcının yerel hafızasında tutulur; uygulamanın sunucusuna gönderilmez.
- Service worker ile çevrimdışı kullanım desteği

## iPhone'a kurulum
Bu paket bir PWA'dır. iPhone'da ana ekrana uygulama olarak eklemek için HTTPS üzerinden yayınlanması gerekir.
Ücretsiz seçenek: GitHub Pages.
1. ZIP'i açıp içindeki dosyaları bir GitHub deposuna yükle.
2. Repository Settings > Pages > Deploy from a branch > main / root seç.
3. GitHub Pages'in verdiği HTTPS adresini iPhone Safari'de aç.
4. Paylaş > Ana Ekrana Ekle seç.
5. Cebim'i açıp Ayarlar bölümünden düzenli olarak yedek al.

## Gizlilik ve önemli notlar
- Veriler cihazdaki tarayıcı depolamasında tutulur (localStorage).
- Safari web sitesi verileri silinirse veya cihaz değişirse kayıtlar silinebilir; JSON yedeğini güvenli bir yerde sakla.
- Bu prototip banka entegrasyonu yapmaz ve finansal hesaplara erişmez.
- Kredi kartı alışverişlerini gider, kart borcu ödemelerini transfer olarak gir. Böylece aynı harcama iki kez gider yazılmaz.
- İlk sürümde kart borcu ve limit alanları manuel girilir; kart borcu ödemesi sonrasında kart bakiyesini de elle güncellemek gerekir. Otomatik kart borcu mutabakatı sonraki geliştirme adımıdır.
