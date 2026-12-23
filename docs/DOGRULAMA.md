# Yerel doğrulama — 19 Kasım 2026

İncelenen kaynak commit: `ff28b0e8b2442ebb81b74507cddf85ebda1f9b7f`.
Sonuçlar bu commit üzerine yapılan yerel düzeltmelere aittir; yeni commit veya push yapılmadı.

| Kontrol | Sonuç |
| --- | --- |
| `npm run lint` | Başarılı |
| `npm run lint:translations` | Başarılı |
| `CI=true npm run build` | Başarılı; JS ve yerel CSS üretildi |
| `CI=true npm run test:e2e -- --workers=1 --retries=0` | **14 geçti, 0 başarısız, 0 atlanan; 19,2 saniye; çıkış kodu 0** |
| CircleCI YAML sözdizimi ve gerekli dosya yolları | Yerelde doğrulandı; CircleCI hizmetinde henüz çalıştırılmadı |

Ortam: Windows, Node.js v24.16.0, Yarn 1.22.22, Playwright 1.65.1,
Chromium 159.0.8154.6. CircleCI yapılandırması Linux/Node.js 22.12.0 kullanır;
yerel sonuç bu ortamın çevrimiçi çalıştırıldığını göstermez.

Kanıt: `../test-results/junit.xml`, `../playwright-report/index.html`.
JUnit: 14 test, 0 hata, 0 başarısızlık, 0 atlanan. HTML raporunda dört
ekran genişliği için sepet ekran görüntüleri bulunur. 320 px ve 1280 px
sepet görüntüleri ayrıca görsel olarak incelendi.

İlk denemede uyumlu Chromium kurulmamıştı; kuruldu. Durum bildirimi eklendikten
sonra bir ürün metni iki öğeyle eşleşti; test ürün başlığını seçecek şekilde
düzeltildi. Yukarıdaki sonuç bu düzeltmelerden sonraki tam çalıştırmadır.

Çevrimiçi CircleCI run bağlantısı **henüz yok**. Varsayılan workflow testleri
çalıştırır; dağıtım ancak `run_deploy=true` ile etkinleşir. Dağıtım, GitHub
release ve Slack bildirim adımları bu incelemede çalıştırılmadı.
