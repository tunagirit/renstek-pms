# Değişiklik Günlüğü

## [0.10.2] – 2026-12-26

### Değişenler
- **Yeni uygulama simgesi biçimi:** bütün Renstek uygulamalarının simgesi aynı yuvarlak köşeli biçimde

## [0.10.1] – 2026-12-26

### Düzeltmeler
- Masaüstü uygulamasında sağ tıklayınca tarayıcı (Microsoft Edge) menüsü açılmıyor. Yazı alanlarında kes, kopyala, yapıştır için kalır

## [0.10.0] – 2026-12-26

### Eklenenler
- **Renstek Launcher ile çalışma (Windows):** uygulama Launcher ile kurulduysa güncellemeyi Launcher yapar, uygulama içi "Güncelle" bildirimi çıkmaz. Launcher kaldırılırsa bildirim geri gelir. Doğrudan kurulan uygulamada değişiklik yok
- Launcher ile kurulan uygulama sunucu adresini ilk açılışta Launcher'dan alır

## [0.9.2] – 2026-12-26

### Değişenler
- **Yeni sürüm numarası:** uygulama artık yeni sıradaki numarasını gösteriyor. Yeni özellik yok

## [0.9.1] – 2026-12-26

### Değişenler
- **Yeni sürüm numaralarına hazırlık:** sürümler bundan sonra 0.1.0'dan başlayan sırayla numaralanacak. Uygulama bu sürümle yeni numaraları da güncelleme olarak tanır; bu yüzden bu sürümü atlamadan kurun

## [0.9.0] – 2026-12-15

### Eklenenler
- **Demo sürüm:** Renstek Server'da lisans yoksa uygulama demo olarak çalışır. Ekranın sol kenarında **DEMO** etiketi görünür; dokununca kalan gün ve sınırlar açılır
  - 30 günlük deneme; süre dolunca kayıtlar görüntülenebilir, yeni kayıt girilemez
  - En fazla 10 oda, 5 masa, 3 personel ve aynı anda 2 cihaz
  - Yazdırılan belgelerde "DEMO SÜRÜM — geçerli belge değildir" yazar
  - Yedek alma, dışa ve içe aktarma kapalıdır
  - Sınıra gelince "Tam sürüm için Renstek ile iletişime geçin" uyarısı çıkar
- Sunucuya lisans kodu girilince demo kısıtları kendiliğinden kalkar

## [0.8.0] – 2026-12-15

> Sürüm numaraları baştan sıralı hale getirildi (1.0.0 → 1.0.9 → 1.1.0 …). Bu sürüm önce v1.4.1 olarak yayımlanmıştı.

### Eklenenler
- **Yeni sürüm bildirimi her cihazda:** Renstek Server güncellenince açık ekranlarda (tarayıcı, ana ekran uygulaması, iPhone/iPad dahil) "Yeni sürüm yüklendi · **Yenile**" bildirimi çıkar; uzun süre açık kalan kasa ve telefonlar da yeni sürüme geçer
- Windows, macOS ve Linux uygulamasında sunucuda yeni kurulum dosyası varsa "**Güncelle**" bildirimi; uygulama kendini günceller
- **macOS:** güncelleme artık uygulamanın içinden kurulur; disk görüntüsünü açıp sürüklemek gerekmez
- **Linux (deb):** güncelleme sistemin yönetici şifresi penceresiyle uygulamanın içinden kurulur
## [0.7.0] – 2026-12-15

### Eklenenler
- **Renstek PMSM ile çalışma:** otel personelinin telefondan yaptığı temizlik, kontrol, arıza, minibar ve kayıp eşya kayıtları PMS'te anında görünür. Kat hizmetleri sayfasında odanın üzerine gelince kimin ne zaman temizlediği, temizlenmekte olan odalar **Temizleniyor** olarak görünür
- **Kayıp eşya** listesi (Kat hizmetleri sayfasında); **Teslim edildi** ile kapatılır
- Minibar harcamaları POS harcamaları gibi misafirin folyosuna ve bakiyesine işlenir
- Otel personeli (ad, görev) sunucudaki kurulumdan gelir; kat sorumluları bu listeden seçilir

### Düzeltmeler
- Kurulum demo verileri silinmeden uygulandığında, kurulumdan kaldırılan ama rezervasyonu süren odalar hata veriyordu

## [0.6.0] – 2026-12-15

### Eklenenler
- **macOS ve Linux uygulamaları:** Renstek PMS artık Windows'un yanında macOS (`renstek-pms-<sürüm>-macos.dmg`, Apple Silicon ve Intel) ve Linux (`-linux.AppImage`, `-linux.deb`) için de kurulur. Hepsi sunucunun ana sayfasındaki **Cihaz uygulamaları** bölümünden indirilir; macOS ve Linux (AppImage) uygulaması da **Yeni sürüm bulundu** deyip kendini günceller

## [0.5.0] – 2026-12-15

### Eklenenler
- **Uygulama içinden güncelleme:** sunucuya yeni sürüm gelince (sunucuda `update.sh`) uygulama açılışta **Yeni sürüm bulundu** der; **Güncelle** ile yeni kurulum indirilir, kendiliğinden kurulur ve Renstek PMS yeniden açılır. Uygulama açıkken de yarım saatte bir denetlenir, üstte bildirim çıkar
- **Sunucu** → **Güncellemeleri kontrol et**

## [0.4.0] – 2026-12-15

### Eklenenler
- **Windows uygulaması:** `renstek-pms-<sürüm>-setup.exe` ile Renstek PMS kendi uygulaması olarak kurulur (Rust/Tauri). İlk açılışta sunucu ağda otomatik aranır ya da IP adresi yazılır; adres saklanır, sonraki açılışlarda doğrudan bağlanır. Dosya Renstek Server ana sayfasındaki **Cihaz uygulamaları** bölümünden indirilebilir
- Uygulamanın içinde üstte **Sunucu** düğmesi: bağlı sunucuyu değiştirir

## [0.3.0] – 2026-12-15

### Eklenenler
- **Renstek Server kurulumu:** sunucudan açıldığında otel adı, oda tipleri (kapasite, gecelik fiyat), katlar ve odalar sunucudaki işletme kurulumundan gelir; değişiklikler sayfa yenilemeden uygulanır
- **Blok blok kat planı:** kurulumda çizilen katlar **Kat planı** sayfasında aynen görünür: odalar çizildikleri şekil ve boyutta, koridor, merdiven, asansör ve ortak alanlarla. Doluluk, bakım, kirli oda ve özellik simgeleri plan üzerinde gösterilir
- Kurulumdan kaldırılan ama rezervasyonu süren odalar listede kalır, rezervasyonlar silinmez
- Ayarlar → Bina yapısı kartından kurulum sayfası açılır

## [0.2.2] – 2026-12-14

### Düzeltilenler
- **Yükleme penceresi düzeltmesi artık hemen geçerli:** önceki sürümde düzeltilen “her tıklamada yükleme penceresi açılması” sorunu, tarayıcının önbelleğindeki eski dosya yüzünden bazı bilgisayarlarda sürmeye devam ediyordu. Uygulama dosyaları artık her açılışta önce ağdan alınır (bağlantı yoksa önbellekten), güncellemeler ilk açılışta gelir

## [0.2.1] – 2026-12-14

### Düzeltilenler
- **Tarayıcıda kullanım:** sayfa tarayıcıda açıldığında hangi düğmeye basılırsa basılsın uygulamayı yükleme penceresi açılıyordu; artık yalnızca **Uygulamayı yükle** düğmesi yükleme penceresini açar. Yüklemek isteğe bağlıdır, uygulama tarayıcıda da normal çalışır

## [0.2.0] – 2026-12-14

### Eklenenler
- **Uygulama olarak yükleme (PWA):** Windows, macOS veya Linux'ta Chrome / Edge adres çubuğundaki yükle simgesiyle ya da üst çubuktaki **Uygulamayı yükle** düğmesiyle masaüstüne ve başlat menüsüne eklenir; kendi penceresinde açılır
- **Çevrimdışı açılış:** uygulama bir kez açıldıktan sonra internet ya da sunucu bağlantısı olmadan da açılır; bağlantı gelince en güncel sürüm kendiliğinden yüklenir
- Uygulama simgeleri (192, 512 px ve Android için uyarlanabilir simge)

## [0.1.0] – 2026-12-14

İlk sürüm.

### Eklenenler
- **Renstek Server ile yerel ağda çalışma:** [Renstek Server](https://github.com/tunagirit/renstek-server) (ör. Raspberry Pi) üzerinden açıldığında veriler sunucuda saklanır ve cihazlar arasında anında eşitlenir; bağlantı koparsa değişiklikler cihazda bekler
- **Genel bakış:** doluluk, ADR, RevPAR, aylık gelir, 14 günlük doluluk grafiği, oda durumu, bugünkü giriş/çıkış, kanal geliri, son işlemler
- **Örnek otel:** 8 kat, 192 oda, 7 oda tipi ve oda özellikleri (deniz manzarası, balkon, jakuzi, engelli erişimi vb.)
- **Kat planı:** bina kesiti, özellik filtreleri, birden fazla odayı tek seferde ayırma
- **Doluluk takvimi:** oda × gün şerit görünümü, bakım blokları
- **Rezervasyonlar:** arama ve filtreler, tahsilat, tarih/oda değiştirme, iptal, no-show, VIP
- **Odalar:** oda düzenleme, toplu bakım planlama ve tip değiştirme
- **Bakım & arıza:** tarih aralığıyla bakım, çakışma uyarısı, kayıp gelir, misafirleri otomatik taşıma
- **Kat hizmetleri:** temizlik durumları, kat sorumlusu atama, toplu onay
- **Fiyat & sezon:** taban fiyatlar, sezonlar, hafta sonu farkı, pansiyon fiyatları, 60 günlük önizleme
- **Misafirler:** konaklama geçmişi, harcama, VIP, uyruk dağılımı
- **Ayarlar:** bina yapısı, personel, tema (açık / karanlık / otomatik), animasyon, veri dışa/içe aktarma
- **Renstek POS bağlantısı:** odaya yazılan restoran ve bar harcamaları rezervasyonda “Ekstralar (POS)” olarak görünür ve bakiyeye eklenir
- Renstek kurumsal kimliği: logo, turuncu vurgu rengi, Inter yazı tipi
