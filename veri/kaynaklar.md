# Veri dosyaları ve kaynakları

FTEK 503 Finansal Programlama (İbn Haldun Üniversitesi, Güz 2026) dersinin Colab defterlerinin okuduğu veri dosyaları. Bu repoda yalnız kamuya açık ve yeniden yayımı serbest kaynaklardan alınan veri durur; ders materyali bu repoda değildir.

Bu klasördeki her dosya kaynağı, lisansı ve yapılan dönüşümlerle birlikte aşağıda listelenir. Dosyalar virgül ayraçlı, nokta ondalıklı, UTF-8 CSV'dir; günlük dosyalarda tarih `YYYY-MM-DD`, aylık dosyalarda ay `YYYY-MM` biçimindedir. Tek istisna Türkçe biçim alıştırması için hazırlanan `-tr-bicim` dosyasıdır (aşağıda). Dosya adındaki tarih çekim tarihidir. Grafik ve tablolarda ilgili atıf satırı birebir kullanılır. Veri dosyaları Canvas'a konmaz.

Colab'da okuma adresi: `https://raw.githubusercontent.com/alperozpinar/ftek503-veri/main/veri/{dosya adı}`

## 2026-10-18-tcmb-kur-gunluk.csv

- **Sütunlar:** Tarih (YYYY-MM-DD, kurun belirlendiği gün), USD (TL, döviz alış), EUR (TL, döviz alış), Yil
- **Birim ve sıklık:** TL; iş günü (TCMB'nin kur yayımladığı günler)
- **Dönem ve satır:** 2025-01-02 .. 2026-10-16, 445 satır
- **Çekim tarihi:** 2026-10-18
- **Lisans ve dağıtım yolu:** TCMB internet sitesi Kullanım Şartları: kaynak gösterilerek yayım serbest, ticari kullanım yazılı izne tabi; açık repo
- **Atıf satırı:** `Kaynak: TCMB, gösterge niteliğindeki döviz kurları (https://www.tcmb.gov.tr/kurlar/), USD ve EUR döviz alış (ForexBuying), çekim tarihi 2026-10-18.`
- **Dönüşümler:** tarih -> Tarih; usd_doviz_alis -> USD; eur_doviz_alis -> EUR; bülten numarası ve satış sütunları çıkarıldı; Yil sütunu eklendi (Tarih'in yılı); aralık seçimi: 2025-01-01 .. son
- **Çıkarılan satırlar:** yok. Hafta sonu ve resmi tatil satırı yoktur: TCMB o günlerde kur yayımlamaz.
- **Not:** EVDS'deki karşılık serileri TP.DK.USD.A.YTL ve TP.DK.EUR.A.YTL'dir; EVDS aynı kuru Resmi Gazete tarihiyle verir.
- **Kullanıldığı oturumlar:** 5. oturum (20 Ekim), 9. oturum, 11. oturum

## 2026-10-18-coinmetrics-btc-gunluk.csv

- **Sütunlar:** Tarih (YYYY-MM-DD, Coin Metrics gün damgası), BTC (PriceUSD, USD), Yil
- **Birim ve sıklık:** USD; günlük, haftanın 7 günü
- **Dönem ve satır:** 2025-01-01 .. 2026-10-17, 655 satır
- **Çekim tarihi:** 2026-10-18
- **Lisans ve dağıtım yolu:** CC BY-NC 4.0 (https://creativecommons.org/licenses/by-nc/4.0/); atıf, lisans bağlantısı ve "değiştirilmiştir" notu zorunlu; açık repo
- **Atıf satırı:** `Kaynak: Coin Metrics Community Data, CC BY-NC 4.0 (https://creativecommons.org/licenses/by-nc/4.0/), değiştirilmiştir: asset sütunu çıkarıldı; time -> Tarih (YYYY-MM-DD; Coin Metrics gün damgası); PriceUSD -> BTC; Yil sütunu eklendi; aralık seçimi: 2025-01-01 .. son, çekim tarihi 2026-10-18.`
- **Dönüşümler:** asset sütunu çıkarıldı; time -> Tarih (YYYY-MM-DD; Coin Metrics gün damgası); PriceUSD -> BTC; Yil sütunu eklendi; aralık seçimi: 2025-01-01 .. son
- **Çıkarılan satırlar:** yok
- **Not:** Zirve ve dip tarihleri Coin Metrics gün damgasıyla yazılır.
- **Kullanıldığı oturumlar:** 5. oturum (20 Ekim), 9. oturum

## 2026-09-30-fred-brent-gunluk.csv

- **Sütunlar:** Tarih (YYYY-MM-DD), Brent (DCOILBRENTEU, $/varil)
- **Birim ve sıklık:** $/varil; iş günü
- **Dönem ve satır:** 2026-01-02 .. 2026-09-22, 183 satır
- **Çekim tarihi:** 2026-09-30
- **Lisans ve dağıtım yolu:** FRED "Public Domain: Citation Requested" (https://fred.stlouisfed.org/legal/); açık repo
- **Atıf satırı:** `U.S. Energy Information Administration, Crude Oil Prices: Brent - Europe [DCOILBRENTEU], retrieved from FRED, Federal Reserve Bank of St. Louis; https://fred.stlouisfed.org/series/DCOILBRENTEU, September 30, 2026.`
- **Dönüşümler:** observation_date -> Tarih; DCOILBRENTEU -> Brent; gözlemi olmayan (tatil) günlerin satırları çıkarıldı
- **Çıkarılan satırlar:** 5: 2026-04-03, 2026-04-06, 2026-05-04, 2026-05-25, 2026-08-31
- **Not:** EIA'nın tablo tanımı alt kaynak olarak Refinitiv (LSEG) yazar. Dosya 2025 başından başlayan yeni bir çekimle değiştirilecektir.
- **Kullanıldığı oturumlar:** 9. oturum

## 2026-10-06-tcmb-tufe-aylik.csv

- **Sütunlar:** Ay (YYYY-MM), TUFE (endeks, 2025 ortalaması = 100, türetilmiş), TUFE_aylik (%, bir önceki aya göre değişim), TUFE_yillik (%, bir önceki yılın aynı ayına göre değişim)
- **Birim ve sıklık:** endeks ve yüzde; aylık
- **Dönem ve satır:** 2005-01 .. 2026-09, 261 satır
- **Çekim tarihi:** 2026-10-06
- **Lisans ve dağıtım yolu:** TCMB internet sitesi Kullanım Şartları: kaynak gösterilerek yayım serbest, ticari kullanım yazılı izne tabi; TÜİK verisi kaynak gösterilerek kullanılır; açık repo; türetilmiştir
- **Atıf satırı:** `Kaynak: TCMB, Tüketici Fiyatları tablosu (TÜİK verisi), https://www.tcmb.gov.tr/wps/wcm/connect/TR/TCMB+TR/Main+Menu/Istatistikler/Enflasyon+Verileri/Tuketici+Fiyatlari , erişim 2026-10-06.`
- **Dönüşümler:** ay -> Ay; tufe_aylik_yuzde -> TUFE_aylik; tufe_yillik_yuzde -> TUFE_yillik (tablodaki yüzdeler, değiştirilmedi). TUFE sütunu: aylık yüzde değişimler 2004-12 = 1'den zincirlendi, 2025 ortalaması 100 olacak biçimde ölçeklendi, dört ondalığa yuvarlandı
- **Çıkarılan satırlar:** yok
- **Not:** TUFE sütunu resmi endeks düzeyi değildir (TÜİK'in 2025=100 endeksi EVDS'de TP.TUKFIY2025.GENEL koduyla yayımlanır). Aylık oranlar iki ondalığa yuvarlandığı için zincirlenmiş endeksin 12 aylık değişimi yayımlanan yıllık orandan en çok yaklaşık 0,04 puan sapar.
- **Kullanıldığı oturumlar:** 10. oturum, 11. oturum, 13. oturum, final projesi

## 2026-10-06-tcmb-tufe-aylik-tr-bicim.csv

- **Sütunlar:** Tarih (GG.AA.YYYY, ayın ilk günü), TÜFE (2025=100) (virgül ondalık), Not ("eksik" ya da boş)
- **Birim ve sıklık:** endeks; aylık
- **Dönem ve satır:** 01.01.2021 .. 01.09.2026, 69 satır
- **Çekim tarihi:** 2026-10-06
- **Lisans ve dağıtım yolu:** TCMB internet sitesi Kullanım Şartları: kaynak gösterilerek yayım serbest, ticari kullanım yazılı izne tabi; TÜİK verisi kaynak gösterilerek kullanılır; açık repo; türetilmiştir
- **Atıf satırı:** `Kaynak: TCMB, Tüketici Fiyatları tablosu (TÜİK verisi), https://www.tcmb.gov.tr/wps/wcm/connect/TR/TCMB+TR/Main+Menu/Istatistikler/Enflasyon+Verileri/Tuketici+Fiyatlari , erişim 2026-10-06.`
- **Dönüşümler:** `2026-10-06-tcmb-tufe-aylik.csv` dosyasındaki TUFE sütununun 2021-01 sonrası; Türkçe biçim (`;` ayraç, virgül ondalık, GG.AA.YYYY tarih, Türkçe karakterli başlık)
- **Öğretim amacıyla yapılan değişiklik:** 4 değer silinmiştir: 2022-07, 2025-07 ve 2026-02 boş, 2023-11 `-`. Dosya, Türkçe biçimli veriyi okuma ve eksik veri alıştırması içindir; analiz için temiz sürüm kullanılır.
- **Kullanıldığı oturumlar:** 10. oturum

## 2026-10-21-tcmb-kur-aylik.csv

- **Sütunlar:** Ay (YYYY-MM), USD_AyBasi, USD_Ort, EUR_AyBasi, EUR_Ort (TL, döviz alış)
- **Birim ve sıklık:** TL; aylık
- **Dönem ve satır:** 2021-01 .. 2026-09, 69 satır
- **Çekim tarihi:** 2026-10-21
- **Lisans ve dağıtım yolu:** TCMB internet sitesi Kullanım Şartları: kaynak gösterilerek yayım serbest, ticari kullanım yazılı izne tabi; açık repo; türetilmiştir
- **Atıf satırı:** `Kaynak: TCMB, gösterge niteliğindeki döviz kurları (https://www.tcmb.gov.tr/kurlar/), USD ve EUR döviz alış (ForexBuying), çekim tarihi 2026-10-21.`
- **Dönüşümler:** günlük döviz alış kurlarından aylık değer: AyBasi = ayın ilk yayım günü, Ort = ayın yayım günlerinin aritmetik ortalaması, dört ondalık; tamamlanmamış son ay (Ekim 2026) çıkarıldı
- **Çıkarılan satırlar:** yok
- **Not:** XML tarihi kurun belirlendiği gündür; ay başı değeri ayın ilk yayım günüdür (1 Ocak gibi tatillerde 2 Ocak).
- **Kullanıldığı oturumlar:** 10. oturum, 11. oturum, final projesi

## 2026-10-21-varliklar-aylik.csv

- **Sütunlar:** Ay (YYYY-MM), Altin ($/troy ons), Brent ($/varil), BTC ($), USD (TL, döviz alış aylık ortalama)
- **Birim ve sıklık:** aylık ortalama
- **Dönem ve satır:** 2021-01 .. 2026-09, 69 satır
- **Çekim tarihi:** 2026-10-21
- **Lisans ve dağıtım yolu:** World Bank Pink Sheet CC BY 4.0 (üçüncü taraf uyarısı); Coin Metrics CC BY-NC 4.0; TCMB kaynak gösterilerek; açık repo; değiştirilmiştir
- **Atıf satırı:** `Kaynak: World Bank, Commodity Price Data (The Pink Sheet), Monthly Prices (Updated on October 02, 2026), CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Seçili sütunlar; değiştirilmiştir. Bazı seriler üçüncü taraf kaynaklıdır (dosyanın Description sayfası). Kaynak: Coin Metrics Community Data, CC BY-NC 4.0 (https://creativecommons.org/licenses/by-nc/4.0/), değiştirilmiştir: günlük PriceUSD'nin aylık aritmetik ortalaması, iki ondalık, çekim tarihi 2026-10-21. Kaynak: TCMB, gösterge niteliğindeki döviz kurları (https://www.tcmb.gov.tr/kurlar/), USD döviz alış (ForexBuying), aylık ortalama, çekim tarihi 2026-10-21.`
- **Dönüşümler:** Altin ve Brent Pink Sheet aylık ortalamaları ($); BTC = Coin Metrics günlük PriceUSD değerlerinin aylık ortalaması ($); USD = TCMB günlük döviz alış kurlarının aylık ortalaması (TL); dönem: üç kaynağın ortak tam ayları, 2021-01 sonrası. TL bazlı değerler derste kurla çarpılarak üretilir.
- **Çıkarılan satırlar:** yok
- **Not:** Pink Sheet altın serisinde Haziran 2025'te yöntem değişikliği vardır (öncesi Londra öğleden sonra fiksinin aylık ortalaması). Pink Sheet Brent ile FRED aylık Brent aynı ay için farklı olabilir.
- **Kullanıldığı oturumlar:** 11. oturum, 12. oturum, final projesi

## 2026-10-21-coinmetrics-btc-gunluk.csv

- **Sütunlar:** Tarih (YYYY-MM-DD, Coin Metrics gün damgası), BTC (PriceUSD, USD), Yil
- **Birim ve sıklık:** USD; günlük, haftanın 7 günü
- **Dönem ve satır:** 2021-01-01 .. 2026-10-20, 2119 satır
- **Çekim tarihi:** 2026-10-21
- **Lisans ve dağıtım yolu:** CC BY-NC 4.0 (https://creativecommons.org/licenses/by-nc/4.0/); atıf, lisans bağlantısı ve "değiştirilmiştir" notu zorunlu; açık repo
- **Atıf satırı:** `Kaynak: Coin Metrics Community Data, CC BY-NC 4.0 (https://creativecommons.org/licenses/by-nc/4.0/), değiştirilmiştir: asset sütunu çıkarıldı; time -> Tarih (YYYY-MM-DD; Coin Metrics gün damgası); PriceUSD -> BTC; Yil sütunu eklendi; aralık seçimi: 2021-01-01 .. son, çekim tarihi 2026-10-21.`
- **Dönüşümler:** asset sütunu çıkarıldı; time -> Tarih (YYYY-MM-DD; Coin Metrics gün damgası); PriceUSD -> BTC; Yil sütunu eklendi; aralık seçimi: 2021-01-01 .. son
- **Çıkarılan satırlar:** yok
- **Not:** Uzun dönem (2021 sonrası) BTC serisidir. Zirve ve dip tarihleri Coin Metrics gün damgasıyla yazılır. 5. ve 9. oturum defterleri 2025 başından başlayan `2026-10-18-coinmetrics-btc-gunluk.csv` dosyasını okur.
