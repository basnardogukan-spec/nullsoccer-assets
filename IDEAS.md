# NullGame & Proje Fikir Defteri (IDEAS.md)

---

## 1. NullGame — Mevcut Temel & Teknik Kurallar (`v0.9-E`)
- **Platform & Mimari:** Android (Kotlin + Jetpack Compose), Google AI Studio ile geliştirme, zero-allocation oyun döngüsü, `GameFeelEngine`, `UiSoundSynth`, GitHub hibrit asset pipeline'ı (haritalar, karakterler, `audio/`).
- **Görsel Kimlik:** Graphic Novel / Manga tarzı (kalın siyah mürekkep konturlar, cel-shading, `Mürekkep Novel` temasında offset çizgi roman gölgeleri ve halftone dokusu).
- **Harita Kuralları:**
  - Futbol haritalarında PNG'nin içinde **kesinlikle kale olmaz** (kaleleri kod çizer).
  - Voleybol ve Tenis haritalarında PNG'nin içinde **kesinlikle file/direk olmaz** (kod çizer).
  - İleride olası marka/isim çakışması yaşamamak için üzerinde `NullSoccer` yazısı bulunan eski haritalar yazısız ve temiz hâlleriyle değiştirilecek.
- **Aktif Modlar:**
  - **NullSoccer:** `Paslı`, `Canlı`, `Kaos` (2D tepeden bakış).
  - **NullVolley:** Otomatik yatay tam ekran (Immersive), tuşsuz ekran, sol yarı hedef-takipli hız limitli serbest hareket, sağ yarı zıplama + sarkaç güç barlı smaç, oto-manşet, 3 dokunuş kuralı.
  - **NullTennis:** 2.5D perspektif, tuşsuz ekran, `Tek El (Akıllı)` ve `Çift El` modları, sarkaç güç barı, 3/4 arka/ön karakterler.

---

## 2. Sıradaki Hazır Yama (`v0.9-E.1` — Sırada Bekleyenler)
- [ ] **Öncelikli Anlık Harita Yükleyici:** Aktif haritanın kuyruk beklemeden paralel inmesi, inince çık-gir yapmadan anında ekrana gelmesi (`StateFlow` / `SnapshotStateMap`) ve RAM'de max 3 harita tutulması.
- [ ] **Cozy `Orman Evi` Serisi (3 Mod):** `map_forest_house.png`, `tennis_forest_house.png`, `volley_forest_house.png` + ince yağmur, göl halkaları, ateşböcekleri ve %50 yumuşatılmış ekran sarsıntısı.
- [ ] **Mad Max `Çöl Hurdalığı` Arenası:** `map_wasteland.png` (özellikle Kaos modu için paslı bariyerler, tepede seyirciler, yanan variller ve kıvılcım efektleri).
- [ ] **Sakinlik Ayarları (Ayarlar + Maç İçi Duraklat):**
  - `Karakter Sesleri` (`Açık / Kapalı` — kedi, köpek, Kıvılcım ve gelecek tüm karakter seslerini kapatır).
  - `Görsel Efektler` (`Tam` / `Sadece Skin` / `Kapalı` — top izleri, patlamalar, ekran sarsıntısı ve isteğe bağlı olarak skin auralarını kapatır).
- [ ] **Görsel Düzeltmeler:** NullVolley'de tek direkli temiz yan-görünüş filesi; NullSoccer kalecisindeki (`#1`) dışarı taşan sarı eldiven/ayak çıkıntısının silinmesi.
- [ ] **Ortam Sesleri & Rastgele Chill Müzik:** `amb_forest_house`, `amb_aquarium`, `amb_beach`, `amb_outdoor` + maç başında `bgm_cozy_1..4` arasından rastgele parça çalma ve `onPause`/`onDispose` temizliği.

---

## 3. NullGame — Raflarda Duran & Gelecek Fikirler

### Oynanış & Yeni Mod Fikirleri
- [ ] **2.5D Futbol Geçişi (veya Modu):** Tenis ve Voleybol'daki derinliği futbola taşıma.
- [ ] **Nostaljik Ahşap Ev İçi Haritası (2.5D Futbol için):** Ahşap evin içinde top oynayan 2 çocuk, yandan onları izleyen anne-baba, sol köşede yanan şömine, dışarıda ahşaba vuran hafif yağmur ambiyansı ve chill klasik/ambient müzik.
- [ ] **Aynı Telefonda 2 Kişilik Voleybol:** Dikey ekranda (alt/üst veya sol mavi - sağ kırmızı) ya da geniş açıda iki kişinin tek telefondan karşılıklı oynayabileceği yerel mod.
- [ ] **Kaos Modu Ekstra Mekanikler:** Saha içi dönen rüzgâr türbini gibi çevresel etkenler ve yeni dinamik olaylar.
- [ ] **Hub "Yeni Modlar Yolda" Genişlemesi:** Mevcut 3 sporun altına yeni arcade mini sporlar/modlar.

### Haritalar, Canlılık & Performans
- [ ] **Canlı Harita Katmanları:** `Akvaryum` (yüzen vatoz, köpekbalığı gölgesi, tropik balıklar, şuta tepki veren baloncuklar) ve `Orman Evi` mantığını diğer haritalara da yayma.
- [ ] **Harita Sıkıştırma (İndirme Hızı):** 2–2.5 MB boyutundaki harita PNG'lerini optimize JPG/WebP formatına çekerek ilk indirme süresini hızlandırma.
- [ ] **Eski Futbol Haritalarını Yenileme:** Üzerinde `NullSoccer` yazısı kalan sahaları temiz, yazısız ve daha canlı (seyirci/eşya/gölgelendirme detaylı) sürümlerle değiştirme.

### Kozmetik, Karakter & Efekt Fikirleri
- [ ] **Yeni Karakter Skinleri:** Mevcut `Klasik Sporcu`, `Comic Basic`, `Şişko Kedi`, `Şişko Köpek`, `Kıvılcım` (Anime Aura) ve `Sokak Savaşçısı` (yırtık tişörtlü comic) serisini yeni temalı karakterlerle genişletme.
- [ ] **Yeni Gol / Büyük Sayı Efektleri:** `Klasik Comic` ve `Mantar Bulutu` (`BOOM!`) yanına yeni çizgi roman patlama/kutlama efektleri.
- [ ] **Efektli Toplar:** `Akvaryum Küresi` ve `Mürekkep Topu` gibi kendine has iz/parçacık bırakan yeni toplar.
- [ ] **Yeni Arayüz Temaları:** `Mürekkep Novel` gibi farklı çizgi roman/minimal/loş gece temaları.

### Ekonomi, İlerleme & Yayınlama (Gelecek Faz)
- [ ] **Adil Kozmetik Ekonomisi:** Parlama/aura efektleri, özel skinler, toplar ve gol efektleri için çoklu açma yolu:
  - Doğrudan satın alma,
  - Oyun içi **Coin** biriktirme,
  - **Ücretsiz Sandıklar (Chest)**,
  - Belirli **Oynama Görevleri**,
  - İsteğe bağlı **Ödüllü Reklam**.
- [ ] **Google Play Console:** Geliştirici hesabı açıp imzalı `.aab` ile Dahili Test → Üretim yayınına çıkma.

---

## 4. Survivor Projesi / Modu (`Nema Survivor` / `NemaArcade`)
- **Tür:** 2D roguelite hayatta kalma oyunu (bağımsız oyun veya NullGame içinde büyük mod).
- **İlham Kaynakları:** *Vampire Survivors*, *Brotato* ve *Call of Duty: Mobile* mekanik/hissiyat esintileri.
- **Temel Yapı:**
  - [ ] **Aşamalı Bölüm Sistemi:** `1-1`'den `4-1`'e kadar ilerleyen çok aşamalı harita/dalga düzeni.
  - [ ] **Açılabilir Karakterler:** Her biri kendine özgü aktif/pasif yeteneğe (skill) sahip karakter kadrosu.
  - [ ] **Kaynak Toplama & Gelişim:** Maç içi tecrübe/kaynak toplama, silah ve eşya sinerjileri, kalıcı geliştirme döngüsü.
- **Eklenilecek Özel Detaylar (Silah / Perk / Düşman Notları):**
  - *(CoD: Mobile ve Brotato'dan beğendiğin spesifik silah, perk, draw/sandık veya dalga fikirlerini buraya ekleyebilirsin.)*

---

## 5. Diğer Android Uygulama & Yan Proje Fikirleri
- [ ] **Özel Mobil Klavye Uygulaması:** 5 aşamalı güncelleme planı, 60–100 arası özel ses efekti ve görsel asset içeren kişiselleştirilebilir klavye.
- [ ] **Dosya Yöneticisi:** Sade ve hızlı özel Android dosya yöneticisi.
- [ ] **Film-Grain & Duvar Kâğıdı Karartıcı:** Ekrana hafif film-grain dokusu veren ve MIUI/HyperOS karanlık moduyla uyumlu çalışan duvar kâğıdı karartma aracı.
- [ ] **Canlı Yayın Ses Perdesi (Pitch) Değiştirici:** Canlı yayın/medya sesinin tonunu ve hızını anlık değiştiren yardımcı uygulama.

---

## 6. Yeni Fikirler (Hızlı Not Alanı)
- [ ] 
