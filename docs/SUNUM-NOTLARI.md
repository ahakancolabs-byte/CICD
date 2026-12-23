# 24 Kasım sunumu için anlatım

## 1 — Amaç

"React e-ticaret uygulamasının arayüzünü ve temel kullanıcı görevlerini Playwright ile test ettim. CircleCI bu testleri otomatik çalıştırmak için yapılandırıldı."

Doğru depo: https://github.com/ffnobari/sistem-analizi-ui-ux-testler2

UI örneği: Türkçe başlık, görünür alışveriş düğmesi ve yüklenen stiller.
Kullanılabilirlik örneği: klavyeyle filtreleme, sepete ekleme ve kaldırma.
Otomatik kontroller gerçek kullanıcı araştırmasının tamamı değildir.

## 2 — Yapı ve pipeline

`.circleci/config.yml` → bağımlılıklar → Chromium → ESLint → dil/başlık kontrolü → production build → Playwright → HTML ve JUnit raporları.

Uygulama `src/`, HTML `public/`, testler `tests/` altında. Tailwind yerel build çıktısına dahildir. Boş unit test komutu başarı kanıtı olarak kullanılmaz.

## 3 — Kapsam

14 test: ana sayfa ve alışverişe geçiş; ilk kategori testi; adet/toplam/kaldırma; üç kategori ve sıfırlama; boş sepet; farklı ürünlerle toplam; demo sipariş mesajı; klavye akışı; dört ekran genişliği.

320, 375, 768 ve 1280 px genişliklerde ana sayfa, ürün listesi ve dolu sepet kontrol edilir. Bunlar Chromium görünüm testleridir; gerçek cihaz veya Safari testi değildir.

## 4 — Gösterim

1. `tests/example.spec.js` içindeki bir testi açıklayın.
2. `npm run test:e2e` çalıştırın.
3. `npx playwright show-report` ile raporu açın.
4. CircleCI'da gerçek pipeline'ı, test sonuçlarını ve Artifacts altındaki HTML raporunu gösterin.

Hata örneği istenirse beklenen bir metni yerelde geçici değiştirip yalnızca o testi çalıştırın; başarısızlık raporunu gösterdikten sonra değişikliği geri alın.

## 5 — Sonuç

Yerel sonucu `DOGRULAMA.md` dosyasından aktarın; eski sunumdaki 4/4 bu sürümün sonucu değildir. Sipariş testi yalnızca demo mesajını doğrular; gerçek ödeme yapılmaz.

CircleCI tamamlandıktan sonra doldurun:

- Run bağlantısı: **henüz yok**
- Commit: **çalıştırılan commit ile doldurulacak**
- Tarih: **gerçek çalışma tarihiyle doldurulacak**
- Sonuç: **CircleCI sonucu ile doldurulacak**

Şu aşamada yalnızca yerel kontroller doğrulanabilir. CircleCI başarısı ancak çevrimiçi çalışma tamamlanınca söylenmelidir. Ramazan Hoca'nın dokümanı ayrıca incelenmelidir.
