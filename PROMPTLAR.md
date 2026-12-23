# Claude Code promptları (sırayla, her biri ayrı oturum veya ayrı adım)

Kullanım: Her promptu Claude Code'a yapıştır. Bir aşama bitip testler geçmeden
sonrakine geçme. Her aşamanın sonunda `git commit` yap.

---

## Prompt 0 — Başlangıç ve plan (Plan modunda çalıştır)

```
CLAUDE.md dosyasını baştan sona oku. reference/ klasöründeki eski kodu da incele
(firmware/wifi_csi_node.ino, recorder/*.py); bunlar çalışan bir başlangıç ama sıfırdan,
daha temiz bir yapı kurmak istiyorum.

Henüz kod yazma. Şunları çıkar:
1. CLAUDE.md'deki hedef depo yapısına göre dosya dosya plan.
2. Her modülün girdisi/çıktısı ve veri formatları (CSI satırı, oturum klasörü, eğitim penceresi).
3. Aşamalar ve her aşamanın "bitti" kriteri (hangi test geçecek, hangi çıktı oluşacak).
4. Riskler: senkronizasyon, paket kaybı, AGC, oda bağımlılığı, MM-Fi ile ESP32 farkı.
5. Benden eksik bilgi varsa (GPU, MM-Fi yolu vb.) sor.

Planı docs/PLAN.md olarak kaydet ve onayımı bekle.
```

---

## Prompt 1 — Firmware

```
Aşama 1: firmware/wifi_csi_node/wifi_csi_node.ino

CLAUDE.md'deki "Doğrulanmış teknik gerçekler"e birebir uy.
- Tek sketch, #define NODE_ROLE (TX/RX) ve NODE_ID.
- TX: ESP-NOW broadcast, sabit MAC, HT20 MCS0, vTaskDelayUntil ile 100 Hz, payload = magic + seq.
- RX: promiscuous + CSI callback → FreeRTOS kuyruğu → ayrı yazıcı görevi → seri satır:
  CSI,<node>,<seq>,<esp_us>,<rssi>,<noise_floor>,<rate>,<sig_mode>,<cwb>,<channel>,<fwi>,<len>,<hex>
  5 sn'de bir STAT satırı (alınan, kuyruk taşması, seq boşluğu).
- Kanal, hız, baud, HT-LTF açık/kapalı en üstte ayar olarak.

Sonra:
- arduino-cli ile esp32:esp32:esp32s3 için TX ve RX rollerini derle, uyarıları temizle.
  Derleyemezsen nedenini yaz.
- docs/FIRMWARE.md: Arduino IDE kurulumu, kart ayarı, hangi karta hangi ayar, yerleşim çizimi,
  "Seri Monitörde ne görmeliyim" ve sorun giderme.
Donanımda test edilmediğini raporda açıkça belirt.
```

---

## Prompt 2 — CSI ayrıştırma + simülatör + testler

```
Aşama 2: host/csi/ ve host/record/simulator.py

- parse_line(), hex → kompleks, alt taşıyıcı yeniden sıralama, geçerli taşıyıcı maskesi,
  genlik + (isteğe bağlı) faz temizleme (doğrusal faz eğimi ve ofset giderme),
  paket bazında normalizasyon, kayan pencere hareket indeksi (vektörize, cumsum ile).
- Simülatör: firmware ile birebir aynı satır formatı; boş oda / yürüme / oturma / yere düşme
  senaryoları; paket kaybı ve zaman sarsıntısı (jitter) parametreli.
- tests/: ayrıştırıcı (bozuk satır, yanlış uzunluk), sıralama, maske, normalizasyon,
  simülatör → ayrıştırıcı gidiş-dönüş testi. Hepsini çalıştır, sonucu göster.
```

---

## Prompt 3 — Kaydedici

```
Aşama 3: host/record/record_session.py ve view_session.py

- Birden çok seri port (veya sim:N) paralel okuma, host zamanı time.monotonic_ns.
- Kamera + MediaPipe Tasks PoseLandmarker (VIDEO modu): 33 eklem dünya + görüntü koordinatı.
  Model dosyası yoksa indir. Ham video varsayılan KAPALI.
- Etiket tuşları: 0 bos_oda, 1 ayakta, 2 yuruyor, 3 oturuyor, 4 yerde_yatiyor, 5 dusme, q çıkış.
  Kamerasız modda konsoldan etiket.
- Oturum klasörü: csi_node{N}.csv, pose.csv, labels.csv, device_stats.csv, meta.json, summary.json.
- Ekranda canlı: paket hızı, kayıp %, etiket.
- view_session.py: genlik ısı haritası, hareket indeksi + etiket aralıkları, kayıp/hız raporu,
  iskelet algılama oranı → overview.png.
- Simülatörle uçtan uca test et (kamerasız). Kamera kısmını test edemiyorsan söyle.
- docs/VERI_TOPLAMA.md: oturum protokolü (60 sn boş oda, hareket sırası, şilte üzerinde düşme),
  kalite kontrol eşikleri, mahremiyet/izin notu.
```

---

## Prompt 4 — MM-Fi ile 3D iskelet temel modeli

```
Aşama 4: host/dataset/mmfi.py ve host/models/pose_wifi.py

MM-Fi E01 yolu: CLAUDE.md'de. Önce 1 kişi/1 hareket klasörünü açıp gerçek şekilleri yazdır,
varsayım yapma.

- Yükleyici: wifi-csi (CSIamp) + ground_truth.npy, kare hizalı. inf/nan temizliği.
  Diskte hızlı erişim için ön işlenmiş .npz önbelleği.
- Bölme: eğitim S01–S08, test S09–S10 (kişiler arası). Rastgele kare bölmesi kullanma.
- Taban çizgileri: (a) ortalama poz, (b) küçük MLP, (c) küçük 1D/2D CNN.
- Metrikler: MPJPE (mm), PA-MPJPE, PCK@50mm, eklem bazında hata tablosu.
- Görselleştirme: test kişisinden rastgele 6 kare, tahmin vs gerçek iskelet yan yana 3D.
- GPU yoksa CPU'da makul sürede eğitilecek boyutta tut.
- Sonuçları docs/SONUCLAR_MMFI.md'ye yaz: ne işe yaradı, ne yaramadı, ortalama pozdan ne kadar iyi.
```

---

## Prompt 5 — Kendi ESP32 verimizden eğitim seti ve modeller

```
Aşama 5: host/dataset/sessions.py ve host/models/

- Oturum klasörlerinden: CSI (2 alıcı) → ortak zaman ızgarasına yeniden örnekleme (ör. 50 Hz),
  kayıp paket doldurma/maske, pose.csv ile en yakın zaman eşleşmesi, labels.csv'den durum etiketi.
- Pencereler: 2 sn, 0.5 sn kaydırma. Girdi: (alıcı × alt taşıyıcı × zaman). Çıktı: 17 eklem + durum.
  MediaPipe 33 → COCO-17 eşlemesini açıkça yaz.
- Modeller:
  1) Durum sınıflandırıcı (bos_oda / hareketli / ayakta-durağan / oturuyor / yerde).
  2) Düşme dedektörü: kısa pencerede ani değişim + ardından yerde/hareketsizlik.
  3) İskelet regresyonu (MM-Fi'deki en iyi mimariyle, kendi verimizle eğitim).
- Değerlendirme: oturum/kişi bazında bölme (aynı oturum hem eğitim hem testte olmasın).
  Karışıklık matrisi, düşme duyarlılığı, saat başına yanlış alarm, MPJPE.
- Veri azsa bunu açıkça söyle ve kaç saat daha veri gerektiğini tahmin et.
```

---

## Prompt 6 — Canlı sistem ve 3D görselleştirme

```
Aşama 6: host/realtime/

- Seri portlardan canlı CSI → aynı ön işleme → modeller → durum + iskelet, ~10 Hz güncelleme.
- Otomatik kalibrasyon: başlangıçta "boş oda" referansı (kullanıcı onaylı, 60 sn),
  oda boşken yavaş güncellenen referans.
- 3D görünüm: tarayıcıda Three.js (yerel küçük web sunucusu + WebSocket) veya matplotlib 3D;
  oda kutusu, alıcı/verici konumları, iskelet, durum metni.
- Alarm: düşme sonrası N sn hareketsizlik → ekranda kırmızı uyarı + log dosyası.
- Simülatörle uçtan uca çalıştığını göster. Gerçek donanım testini bana bırak, kontrol listesi ver.
```

---

## Prompt 7 — Bağımsız inceleme

```
Tüm projeyi baştan incele, sanki başkası yazmış gibi:
- CLAUDE.md'deki teknik gerçeklere aykırı bir şey var mı (CSI sırası, imag/real, ofset, oran ayarı)?
- Veri sızıntısı var mı (aynı kişi/oturum hem eğitimde hem testte)?
- Zaman hizalaması doğru mu, birim hataları (mm/m, ns/ms) var mı?
- Test edilmeden "çalışıyor" denen yer var mı?
Bulguları önem sırasıyla docs/INCELEME.md'ye yaz, kritik olanları düzelt, testleri tekrar çalıştır.
```

---

## Genel ipuçları

- Büyük işi parçalara böl: her prompt bir aşama. Sonuç beğenmezsen aynı oturumda düzelttir.
- Claude Code bir şeyi "varsaydım" derse, o varsayımı CLAUDE.md'ye kural olarak ekle.
- Gerçek donanımla ilk testte çıkan seri çıktıyı ve hataları olduğu gibi yapıştır.
- Her aşama sonunda: `git add -A && git commit -m "asama N"`.
