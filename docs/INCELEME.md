# Ödev incelemesi — 19 Kasım 2026

Paylaşılan öğretmen mesajı UI/UX için ilave testlerin CircleCI'da çalıştırılmasını ve Fatime Hanım'ın 24 Kasım'da sunmasını istiyor. Ramazan Hoca'nın eğitim dokümanı depoda yok; o dokümana özel koşullar ayrıca karşılaştırılmalıdır.

| Sorun | Düzeltme |
| --- | --- |
| CircleCI dosyası kökte; varsayılan konumda bulunamıyor | `.circleci/config.yml` konumuna taşındı |
| React Scripts'in beklediği `src/index.js` ve `public/index.html` yok | React kaynakları `src/`, HTML şablonu `public/` altına taşındı |
| Test dosyası kökte; `testDir` ise `./tests` | `tests/example.spec.js` konumuna taşındı |
| Dil kontrol komutu mevcut olmayan `scripts/` yolunu çağırıyor | Dosya doğru konuma taşındı |
| Stiller Tailwind CDN bağlantısına bağımlı | Yerel CSS build çıktısına dahil edildi; lockfile güncellendi |
| Dört test; sınırlı kategori, sepet ve mobil kapsam | Toplam 14 senaryo; klavye, sipariş mesajı, karma sepet ve dört ekran genişliği eklendi |
| CircleCI test sonuçları için JUnit yok | JUnit reporter ve `store_test_results` eklendi |
| Main pipeline ödev testlerinden sonra yayın anahtarları bekliyor | Varsayılan test workflow'u ayrıldı; mevcut yayın işi yalnızca `run_deploy=true` ile çalışır |
| Unit test dosyası yokken boş test komutu başarılı gösteriliyor | CI'da production build ve gerçek E2E senaryoları çalıştırılıyor |
| Başlık yalnızca fareyle tıklanabiliyor | Gerçek düğme ve görünür klavye odağı eklendi |
| Filtre ve sepet değişikliği programatik olarak bildirilmiyor | `aria-pressed`, `role=status` eklendi |
| Dar ekranda sepet satırının sarma davranışı eksik | Satır sarma ve uzun metin kırılması eklendi |
| YAML ortamında token literal `${CLOUDFLARE_API_TOKEN}` ile ezilebiliyor | Token doğrudan CircleCI ortamından okunuyor |
| Release işi CircleCI'da varsayılan olmayan `GITHUB_REPOSITORY` bekliyor | CircleCI proje değişkenlerinden varsayılan değer sağlandı |
| Eski sunum `ahakancolabs-byte/CICD` deposunu ve eski 4/4 sonucunu gösteriyor | Güncel Türkçe sunum notları hazırlandı; orijinal PPTX değiştirilmedi |

Nihai yerel sonuçlar `DOGRULAMA.md` dosyasındadır. Çevrimiçi CircleCI çalıştırılmadı; run ID yok. GitHub'a push, deploy, release ve Slack bildirimi yapılmadı.

Sunumdan önce düzeltmeleri GitHub'a yükleyip CircleCI'ı çalıştırın. Run bağlantısı, test sayısı, tarih ve commit'i kaydedin. Eski PPTX'teki depo adı, 4/4 ve boş unit test başarısı ifadelerini `SUNUM-NOTLARI.md` ile güncelleyin. Ramazan Hoca'nın dokümanını ayrıca karşılaştırın.

Sınırlar: ürün resimleri Unsplash'tan gelir; ödeme, hesap, kalıcı sepet ve sipariş servisi yoktur. Chromium'da farklı ekran boyutları kontrol edilir; gerçek cihaz/Safari uyumluluğu, tam erişilebilirlik ve görsel regresyon testi yapıldığı iddia edilmez. Kullanıcılarla ürün bulma ve kaldırma görevleri ayrıca değerlendirilmelidir.
