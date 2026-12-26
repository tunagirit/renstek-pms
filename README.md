<p align="center">
  <img src="docs/afis.png" alt="Renstek PMS">
</p>

<p align="center">
  <a href="https://tunagirit.github.io/renstek-pms/"><img src="https://img.shields.io/badge/▶_Live_demo-F26B1F?style=for-the-badge" alt="▶ Live demo"></a>
  &nbsp;
  <a href="https://github.com/tunagirit/renstek-pms/releases/latest"><img src="https://img.shields.io/badge/⬇_Download-111827?style=for-the-badge" alt="⬇ Download"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Tauri-24C8DB?style=for-the-badge&logo=tauri&logoColor=white" alt="Tauri">
</p>

<p align="center">
  <a href="https://github.com/tunagirit/renstek-pms/releases/latest"><img src="https://img.shields.io/github/v/release/tunagirit/renstek-pms?label=version&color=F26B1F" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Windows_%7C_macOS_%7C_Linux_%7C_Web-455a64" alt="Windows | macOS | Linux | Web">
  <img src="https://img.shields.io/badge/license-All%20rights%20reserved-b71c1c" alt="All rights reserved">
</p>

<p align="center"><a href="#english">English</a> · <a href="#türkçe">Türkçe</a></p>

<p align="center">
  <img src="docs/panel.png" width="49%" alt="Overview">
  <img src="docs/kat-plani.png" width="49%" alt="Floor plan">
</p>

---

<a id="english"></a>

## 🇬🇧 English

### What is it?
**Renstek PMS** is a property management system for large hotels, developed by **Renstek**. Instead of long room lists, the front desk books straight from the hotel's floor plan: pick the dates, the guests and the room features, tap the rooms, done. The owner gets a live overview of occupancy and revenue; maintenance, housekeeping, pricing and guest history live in the same panel.

The live demo opens with a sample 8-floor, 192-room hotel. Changes you make stay in your own browser only.

### 🧩 Modules
| | |
|---|---|
| 📊 **Owner overview** | Tonight's occupancy, ADR, RevPAR, monthly revenue, guests in house, 14-day occupancy chart, today's arrivals and departures, revenue by channel, open balances. |
| 🗺️ **Floor plan & booking** | Floor sketch and a cross-section of the whole building; filter by sea view, balcony, jacuzzi, accessibility, connecting rooms and more; book several rooms at once with board type, channel and deposit. |
| 📅 **Occupancy calendar** | Rooms × 3 weeks timeline with stays and maintenance blocks; tap an empty cell to start a booking. |
| 🧾 **Reservations** | Search and filters, check-in / check-out, payments, change dates or room, cancel, no-show, VIP. |
| 🛠️ **Maintenance** | Take rooms out of sale for a date range, with category, priority and technician; shows clashing bookings and lost revenue and moves affected guests to free rooms automatically. |
| 🧹 **Housekeeping** | Clean, dirty, inspection and do-not-disturb states; floor supervisors; bulk approval. |
| 💶 **Rates & seasons** | Base rates per room type, seasons, weekend difference, child rate, board prices and a 60-day preview. |
| 👤 **Guests** | Stays, nights, total spend, VIP flag and nationality breakdown. |

### 🧾 Renstek POS & POSM
The hotel's restaurant and bar point of sale lives in its own repository: **[Renstek-POS](https://github.com/tunagirit/renstek-pos)**. Waiters take orders on their phones with **[Renstek-POSM](https://github.com/tunagirit/renstek-posm)**. Room charges from the POS appear on the guest's reservation in the PMS and are added to the balance.

### 📱 Renstek PMSM
Housekeeping, inspection, maintenance, minibar and lost & found on staff phones: **[Renstek-PMSM](https://github.com/tunagirit/renstek-pmsm)**. Every change appears live in the PMS.

### ▶️ Live demo
- PMS: **https://tunagirit.github.io/renstek-pms/**
- POS: **https://tunagirit.github.io/renstek-pos/**

<p align="center">
  <img src="docs/bakim.png" width="32%" alt="Maintenance">
  <img src="docs/takvim.png" width="32%" alt="Occupancy calendar">
  <img src="docs/kat-hizmetleri.png" width="32%" alt="Housekeeping">
</p>

### 📲 Install as an app
**Desktop app (Windows, macOS, Linux):** download `renstek-pms-<version>-setup.exe` (Windows), `-macos.dmg` (macOS) or `-linux.AppImage` / `-linux.deb` (Linux) from the Renstek Server home page (*Cihaz uygulamaları*) or from [Releases](https://github.com/tunagirit/renstek-pms/releases/latest) and install it (macOS: the first time, right-click the app → **Open**). On first start the app finds the server on the network by itself (*Ağda ara*) or you type its IP address; the **Sunucu** button at the top changes it later.

**Without installing:** Open the live demo (or your Renstek Server address) in **Chrome or Edge** and click the install icon in the address bar — or the **Install app** button at the top. Renstek PMS is added to the desktop and Start menu and opens in its own window.

### 🖥️ Local server
Install **[Renstek Server](https://github.com/tunagirit/renstek-server)** on a small in-house server (mini PC, Raspberry Pi, Linux or Windows) and open the app from it: data is stored on the server and every device on the same Wi-Fi sees changes instantly.

Design your business on the server's **setup** page (`http://<server>:3000/kurulum`): floors are drawn block by block, rooms and room types are defined there and the app picks it up automatically.

---

<a id="türkçe"></a>

## 🇹🇷 Türkçe

### Nedir?
**Renstek PMS**, **Renstek** tarafından büyük oteller için geliştirilen bir otel yönetim sistemi. Resepsiyon uzun oda listeleri yerine doğrudan otelin kat planı üzerinden rezervasyon yapar: tarihleri, misafirleri ve oda özelliklerini seç, odalara dokun, bitti. Otel sahibi doluluk ve geliri canlı olarak görür; bakım, kat hizmetleri, fiyatlar ve misafir geçmişi aynı panelde yönetilir.

Canlı demo, 8 katlı ve 192 odalı örnek bir otelle açılır. Yaptığın değişiklikler yalnızca senin tarayıcında saklanır.

### 🧩 Modüller
| | |
|---|---|
| 📊 **Sahip paneli** | Bu geceki doluluk, ADR, RevPAR, aylık gelir, oteldeki misafir, 14 günlük doluluk grafiği, bugünkü giriş ve çıkışlar, kanal geliri, tahsil edilmemiş bakiye. |
| 🗺️ **Kat planı ve rezervasyon** | Kat krokisi ve tüm binanın kesiti; deniz manzarası, balkon, jakuzi, engelli erişimi, bağlantılı oda gibi filtreler; pansiyon, kanal ve kapora ile birden fazla odayı tek seferde ayırma. |
| 📅 **Doluluk takvimi** | Oda × 3 hafta şerit görünümü, konaklamalar ve bakım blokları; boş hücreye dokunarak rezervasyon başlatma. |
| 🧾 **Rezervasyonlar** | Arama ve filtreler, giriş / çıkış, tahsilat, tarih ya da oda değiştirme, iptal, gelmedi, VIP. |
| 🛠️ **Bakım ve arıza** | Odaları tarih aralığıyla satışa kapatma; kategori, öncelik ve teknik sorumlu; çakışan rezervasyonları ve kayıp geliri gösterir, etkilenen misafirleri boş odalara otomatik taşır. |
| 🧹 **Kat hizmetleri** | Temiz, kirli, kontrol bekliyor, rahatsız etmeyin durumları; kat sorumluları; toplu onay. |
| 💶 **Fiyat ve sezon** | Oda tipi taban fiyatları, sezonlar, hafta sonu farkı, çocuk oranı, pansiyon fiyatları ve 60 günlük önizleme. |
| 👤 **Misafirler** | Konaklama sayısı, geceleme, toplam harcama, VIP işareti ve uyruğa göre dağılım. |

### 🧾 Renstek POS ve POSM
Otelin restoran ve bar satış noktası ayrı bir repoda: **[Renstek-POS](https://github.com/tunagirit/renstek-pos)**. Garsonlar siparişi telefondan **[Renstek-POSM](https://github.com/tunagirit/renstek-posm)** ile alır. POS'ta odaya yazılan harcamalar PMS'te misafirin rezervasyonunda görünür ve bakiyeye eklenir.

### 📱 Renstek PMSM
Kat hizmetleri, kontrol, arıza, minibar ve kayıp eşya personelin telefonunda: **[Renstek-PMSM](https://github.com/tunagirit/renstek-pmsm)**. Her değişiklik PMS'te anında görünür.

### 🛣️ Yol haritası
- Çok kullanıcılı çalışma ve rol bazlı yetki (resepsiyon, kat hizmetleri, teknik servis)
- Fatura ve folyo yönetimi
- Kanal yöneticisi entegrasyonu
- PDF / Excel raporları

### 📲 Uygulama olarak yükleme
**Masaüstü uygulaması (Windows, macOS, Linux):** `renstek-pms-<sürüm>-setup.exe` (Windows), `-macos.dmg` (macOS) ya da `-linux.AppImage` / `-linux.deb` (Linux) dosyasını Renstek Server ana sayfasından (*Cihaz uygulamaları*) ya da [Releases](https://github.com/tunagirit/renstek-pms/releases/latest) sayfasından indirip kurun (macOS'ta ilk seferde uygulamaya sağ tıklayıp **Aç** deyin). İlk açılışta uygulama sunucuyu ağda kendisi bulur (*Ağda ara*) ya da IP adresini yazarsınız; sonradan üstteki **Sunucu** düğmesiyle değiştirilir.

**Kurmadan:** Canlı demoyu (veya Renstek Server adresini) **Chrome ya da Edge** ile açın, adres çubuğundaki yükle simgesine ya da üstteki **Uygulamayı yükle** düğmesine tıklayın. Renstek PMS masaüstüne ve başlat menüsüne eklenir, kendi penceresinde açılır.

### 🖥️ Yerel sunucu
**[Renstek Server](https://github.com/tunagirit/renstek-server)**'ı işletmedeki küçük bir sunucuya (mini PC, Raspberry Pi; Linux veya Windows) kurup uygulamayı oradan açın: veriler sunucuda saklanır, aynı Wi-Fi ağındaki tüm cihazlar değişiklikleri anında görür.

İşletmenizi sunucunun **kurulum** sayfasında (`http://<sunucu>:3000/kurulum`) tasarlayın: katları, odaları ve oda tiplerini oradan tanımlarsınız, katlar blok blok çizilir; uygulama kurulumu kendiliğinden alır.

### ▶️ Canlı demo
- PMS: **https://tunagirit.github.io/renstek-pms/**
- POS: **https://tunagirit.github.io/renstek-pos/**

---

<p align="center">
  © 2026 Renstek · <b>All rights reserved / Tüm hakları saklıdır.</b><br/>
  The source is public for viewing only — see <a href="LICENSE">LICENSE</a>. · Kaynak kodu yalnızca incelenmek için açıktır — <a href="LICENSE">LICENSE</a>.
</p>
