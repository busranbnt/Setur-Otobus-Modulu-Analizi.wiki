# Teknik Gereksinim Analiz Raporu

**Proje Adı:** Setur Web Kanalı – Otobüs Modülü Entegrasyonu  
**Hazırlayan:** Büşra NALBANT  
**Tarih:** 10.08.2025  
**Versiyon:** 1.0  

---

## 1. Giriş

### 1.1. Amaç  
Bu dokümanın amacı, Setur.com.tr web kanalına entegre edilecek Otobüs Modülü için iş ve teknik gereksinimlerin detaylı şekilde tanımlanmasıdır. Bu analiz, proje geliştirme ve test ekiplerinin ihtiyaç duyacağı tüm bilgileri sağlamak üzere hazırlanmıştır.

### 1.2. Kapsam  
- Otobüs bileti arama, filtreleme, rezervasyon ve ödeme süreçleri  
- Farklı tedarikçi API’leri ile entegrasyon  
- Yönetim paneli üzerinden sefer ve tedarikçi yönetimi  
- Sistem genelinde güvenlik, hata yönetimi ve performans gereksinimleri

### 1.3. Tanımlar ve Kısaltmalar  
- **API:** Application Programming Interface  
- **UI:** User Interface  
- **UX:** User Experience  
- **Tedarikçi:** Otobüs bileti sağlayıcı firmalar  
- **OTBS:** Otobüs Bilet Satış Sistemi (modül adı)  

---

## 2. İş Gereksinimleri

| ID  | İş Gereksinimi Açıklama                                         | Öncelik | Notlar                   |
|------|----------------------------------------------------------------|---------|--------------------------|
| 01   | Kullanıcılar otobüs bileti araması yapabilmelidir.             | Yüksek  | Tarih, kalkış-varış, filtre |
| 02   | Kullanıcılar seçtikleri bileti rezervasyon ve ödeme ile tamamlayabilmeli. | Yüksek  | Güvenli ödeme entegrasyonu |
| 03   | Tedarikçilerden gelen otobüs sefer bilgileri doğru ve güncel olarak listelenmeli. | Yüksek  | Gerçek zamanlı veri çekimi |
| 04   | Yönetim panelinden sefer ve tedarikçi bilgileri yönetilebilmeli | Orta    | Admin yetkilendirme      |
| 05   | Rezervasyon sonrası kullanıcıya onay bildirimi (e-posta/SMS) gönderilmeli. | Orta    |                          |

---

## 3. Fonksiyonel Gereksinimler

### 3.1. Otobüs Bileti Arama  
- Kullanıcı arama kriteri olarak; kalkış yeri, varış yeri, seyahat tarihi ve saat aralığını girebilmeli.  
- Filtre seçenekleri: fiyat aralığı, otobüs tipi, firma tercihi.  
- Arama sonuçları fiyata veya saate göre sıralanabilir.  

### 3.2. Rezervasyon ve Ödeme  
- Seçilen sefer için yolcu bilgileri formu doldurulmalı.  
- Ödeme yöntemleri: kredi kartı, banka kartı, taksit seçenekleri (mevcut Setur ödeme altyapısı ile entegre).  
- Rezervasyon sonrası bilet onayı kullanıcıya SMS ve e-posta ile iletilmeli.  

### 3.3. Yönetim Paneli  
- Yeni sefer ekleme, düzenleme, silme işlemleri yapılabilmeli.  
- Tedarikçi API bağlantıları yönetilebilmeli.  
- Rezervasyon listesi ve raporları görüntülenebilmeli.  

---

## 4. Teknik Gereksinimler

### 4.1. Sistem Entegrasyonu  
- Tedarikçi API’leri RESTful web servisleri üzerinden JSON formatında veri sağlıyor.  
- API endpoint’leri:  
  - `/searchTrips` – Sefer arama  
  - `/bookTicket` – Rezervasyon işlemi  
  - `/cancelBooking` – Rezervasyon iptali  
- API dokümanı ve test ortamı tedarikçiden sağlanacak.  

### 4.2. Performans ve Ölçeklenebilirlik  
- Arama sorguları 3 saniyeden kısa sürede yanıt vermeli.  
- Aynı anda 1000’den fazla kullanıcı modülü kullanabilmeli.  

### 4.3. Güvenlik  
- API çağrıları OAuth 2.0 ile yetkilendirilecek.  
- Kullanıcı bilgileri ve ödeme verileri SSL ile şifrelenerek iletilecek.  
- PCI DSS uyumluluğu zorunludur.  

### 4.4. Hata Yönetimi  
- Tedarikçi API’sinden hata kodları alınmalı ve kullanıcıya anlaşılır mesajlar gösterilmeli.  
- Sistem hata durumlarında otomatik retry mekanizması çalışmalı.  
- Kritik hata durumları anlık olarak ilgili destek ekiplerine bildirilmeli.  

---

## 5. Kullanım Senaryoları

| Senaryo ID | Açıklama                    | Adımlar                                                         | Beklenen Sonuç                         |
|------------|-----------------------------|-----------------------------------------------------------------|--------------------------------------|
| 01         | Kullanıcı otobüs bileti arar | 1. Kalkış-varış ve tarih girilir 2. Filtreler seçilir 3. Arama butonuna tıklanır | Sefer listesi doğru şekilde gösterilir |
| 02         | Kullanıcı bilet rezervasyonu yapar | 1. Sefer seçilir 2. Yolcu bilgileri girilir 3. Ödeme yapılır 4. Onay ekranı görüntülenir | Bilet rezervasyonu tamamlanır ve onay gönderilir |
| 03         | Admin yeni otobüs seferi ekler | 1. Yönetim paneline giriş 2. Yeni sefer ekleme formu doldurulur 3. Kaydet butonuna basılır | Sefer listeye eklenir ve kullanıcı aramalarına yansır |

---

## 6. Mockup Taslakları

### 6.1. Otobüs Bileti Arama Ekranı
Mail üzerinden eklerde iletilmiştir.

### 6.2. Rezervasyon ve Yolcu Bilgileri Ekranı
Mail üzerinden eklerde iletilmiştir.

---

## 7. Test Planı

### 7.1. Fonksiyonel Testler  
- Arama, filtreleme, rezervasyon ve ödeme akışı testleri  
- Yönetim paneli CRUD işlemleri  

### 7.2. Entegrasyon Testleri  
- Tedarikçi API bağlantıları ve veri doğruluğu  
- Hata senaryoları ve mesaj yönetimi  

### 7.3. Performans Testleri  
- Yük testi ile eş zamanlı kullanıcı sınamalarının yapılması  

### 7.4. Güvenlik Testleri  
- Yetkilendirme ve erişim kontrolleri  
- Veri şifreleme doğrulamaları  

---

## 8. Scrum ve Proje Yönetimi

- Proje, 2 haftalık sprintlerle ilerleyecek.  
- Günlük 15 dakikalık stand-up toplantıları düzenlenecek.  
- Sprint planlama ve retrospektif toplantıları ile sürekli iyileştirme sağlanacak.  
- İş birimleri ve teknik ekipler arasında yakın iletişim sağlanacak.  

---

## 9. Riskler ve Öneriler

| Risk                          | Öneri                                               |
|-------------------------------|----------------------------------------------------|
| Tedarikçi API performans sorunları | Ön test ortamında detaylı performans testleri yapılmalı |
| Ödeme altyapısında güvenlik açıkları | PCI DSS uyumluluğu için denetim yapılmalı        |
| Kullanıcı deneyimi karmaşası   | UX tasarım ve kullanılabilirlik testleri yapılmalı |




