# Kış Kalkanı — Modül 2: Risk Motoru ve Rota

Bitlis AKOM senaryosu için saatlik hava verilerinden yol riskini hesaplayan, araç tipine göre hastane rotası bulan ve yol durumlarını harita üzerinde gösteren FastAPI uygulaması.

## Özellikler

- Saatlik kar, rüzgâr ve sıcaklık verisiyle yol durumunu hesaplar: açık, riskli veya kapalı.
- Her risk skorunu yol tipi, kar, rüzgâr, rakım, buzlanma ve varsa manuel karar gerekçeleriyle açıklar.
- 24 saatlik risk takvimi sunar. İlçe/bölge filtresiyle görüntülenebilir; bir saate tıklamak harita saatini değiştirir.
- 4x4 ve standart araçlar için farklı rota kuralları uygular. Kapalı yollar kullanılmaz; standart araç riskli yolları kullanmaz.
- Yerleşim, yol, hava durumu, hastane erişimi ve değişiklik geçmişi API’leri sağlar.
- S1 kapatma senaryosunu uygulama ve yolları `yollar.json` varsayılan durumuna döndürme uç noktaları içerir.

## Kurulum ve çalıştırma

Python 3.10 veya üstü gerekir.

```bash
python -m pip install fastapi uvicorn pydantic
python -m uvicorn app:app --reload
```

Komutları bu klasörde çalıştırın. Uygulama:

- Arayüz: http://127.0.0.1:8000
- API/Swagger: http://127.0.0.1:8000/docs

## Risk puanlama kuralları

Bileşen puanları toplanır:

- Yol tipi: asfalt 0, stabilize 1, toprak 2
- Kar: 10/30/50 cm eşiklerinde 1/2/3 puan
- Rüzgâr: 40/60 km/sa eşiklerinde 1/2 puan
- Rakım: 1800 m ve üzeri 1 puan
- Sıcaklık: -10 °C veya altı 1 puan

Toplam skor 0–2 ise açık, 3–4 ise riskli, 5 veya üzeriyse kapalıdır. Manuel risk/kapama kararı hesaplanan riski düşürmez.

Rota API’sindeki `maliyet`, para birimi değil optimizasyon ağırlığıdır: standart araç yalnızca açık yolları kullanır; 4x4 riskli yolları kullanabilir ve bu yolların uzunluğu 1,5 katsayısıyla ağırlıklandırılır.

## Önemli API uçları

- `GET /hava?ilce=Merkez&saat=07` — Bölge/saat hava kaydı
- `GET /api/risk?saat=07` — Saatlik yol skorları, durumlar ve gerekçeler
- `GET /api/risk-takvimi?hava_bolgesi=Mutki` — 24 saatlik risk özeti (`Tümü` de kullanılabilir)
- `GET /api/analiz/rota/K06?arac=4x4&saat=07` — Yerleşimden hastaneye araç/saat duyarlı rota
- `GET /api/analiz/hastane-erisim` — İzole köyler ve kritik yollar
- `PATCH /api/yollar/Y01/durum` — Yol durumunu güncelleme ve audit kaydı
- `POST /api/operasyon/s1-kapatma-uygula` — S1 kapatmalarını uygulama
- `POST /api/operasyon/s1-sifirla` — Yol durumlarını varsayılan JSON verisine döndürme

Tam parametreler ve yanıt şemaları için `/docs` sayfasına bakın.

## Dosyalar

- `app.py` — Uygulama, API, risk ve rota hesaplamaları, web arayüzü
- `hava.json` — İlçe ve saat bazında hava girdileri
- `yollar.json` — Yol ağı ve başlangıç durumları
- `yerlesimler.json` — Hastaneler ve yerleşim bilgileri
- `S1_kapatma_listesi.json` — S1 senaryo kapanışları
- `kis_kalkani.db` — SQLite veritabanı
- `ornek_testler.json` — Örnek beklenen sonuçlar
- `tests/test_risk_features.py` — Risk açıklaması ve 24 saat takvimi testleri

## Testler

```bash
python -m unittest discover -s tests -v
```

Risk ve rota çıktıları senaryo verilerine dayalı karar destek sonuçlarıdır; resmî yol kapanışlarının ve saha koşullarının teyidi yerine geçmez.
