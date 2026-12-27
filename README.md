# Agrotech Farm — GitHub Pages

## Yayınlama
1. GitHub'da `agrotech-farm` adlı bir repository oluştur.
2. Bu klasördeki `index.html` dosyasını repository'nin kök dizinine yükle.
3. Repository > Settings > Pages bölümüne gir.
4. Build and deployment altında `Deploy from a branch` seç.
5. Branch olarak `main`, klasör olarak `/ (root)` seçip Save'e bas.
6. Birkaç dakika sonra `https://KULLANICI_ADIN.github.io/agrotech-farm/` adresinden aç.

## Kayıt sistemi
- Oyun mevcut LocalStorage kayıt anahtarını korur.
- Otomatik kayıt yaklaşık 60 saniyede bir çalışır.
- Son sağlam kayıt ayrı bir yedek anahtarda tutulur.
- Ana kayıt okunamazsa yedekten geri yükleme denenir.
- JSON dışa/içe aktarma özellikleri korunmuştur.

## Önemli kayıt notu
LocalStorage tarayıcı ve alan adına bağlıdır. Oyuncu Netlify adresinden GitHub Pages adresine geçerse tarayıcı bunu farklı site sayar; eski kayıt otomatik taşınmaz. Geçişten önce eski sitede Kayıt Yönetimi > Yedeği İndir (.JSON) yapılmalı, yeni GitHub Pages sitesinde Kayıt Yönetimi > Yedek Yükle (.JSON) ile içe aktarılmalıdır.

Bu sürümde bulut senkronizasyonu yoktur. Farklı cihazlar arasında otomatik kayıt paylaşımı yapılmaz.

## Teknik not
Tailwind CDN ve Google Fonts kullanımı korunmuştur; ilk açılışta bu kaynaklar için internet bağlantısı gerekir.
