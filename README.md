# Bilişim Kulübü Web Sunucusu

**Ders:** Bilişim Sistemleri Altyapı ve Teknolojileri
**Dönem:** 2026-2027 Güz
**Hazırlayan:** Halil Yılmaz
**Port:** 8302

## Projenin Amacı

Bu çalışmada Bilişim Kulübünün etkinlik duyurularını yayınlamak
amacıyla Linux ortamında bir web sunucusu kurdum. Duyuruların
bir metin dosyasından okunarak web sayfasına aktarılmasını ve
belirli aralıklarla otomatik olarak güncellenmesini sağladım.

## Gerçekleştirilen İşlemler

### Adım 0 – Çalışma ortamının hazırlanması

Windows 11 üzerinde WSL aracılığıyla Ubuntu ortamını kurdum.
GitHub'da oluşturduğum depoyu SSH bağlantısı kullanarak
bilgisayarıma klonladım ve kanıt dosyaları için bir klasör oluşturdum.

### Adım 1 – Sistem bilgilerinin incelenmesi

Ubuntu ortamının bellek kapasitesini, disk kullanımını, kullanılabilir
işlemci sayısını ve ağ arayüzlerini inceledim. Elde ettiğim komut
çıktılarını ilgili kanıt dosyasına kaydettim.

### Adım 2 – Kulüp klasörünün oluşturulması

`kulup` isimli bir grup oluşturarak kendi kullanıcımı bu gruba ekledim.
`/srv/kulup` klasörünün sahiplik bilgilerini düzenledim ve erişim
izinlerini 775 olarak ayarladım.

### Adım 3 – Nginx web sunucusunun kurulması

Nginx web sunucusunu kurarak IPv4 ve IPv6 için dinleme portunu 8302,
web sayfasının kök dizinini ise `/srv/kulup` olarak belirledim.
Yapılandırmayı test ettikten sonra servisi yeniden başlattım ve
sistem açılışında otomatik çalışmasını etkinleştirdim.

### Adım 4 – Duyuru betiği ve zamanlanmış görev

`duyurular.txt` dosyasındaki etkinlikleri okuyarak duyuru sayısını
ve güncelleme zamanını içeren bir HTML sayfası oluşturan Bash
betiğini tamamladım. Cron ile betiğin her beş dakikada bir
çalışmasını sağladım ve dördüncü duyuruyu ekleyerek otomatik
güncellemeyi doğruladım.

### Adım 5 – Ağ bağlantısının kontrol edilmesi

`ss` ve `grep` komutlarını kullanarak 8302 portunun dinlendiğini
kontrol ettim. `curl` komutuyla HTTP 200 OK yanıtını aldım ve
web sayfasına tarayıcı üzerinden eriştim.

### Adım 6 – Günlük kayıtlarının incelenmesi

Nginx servis günlüğünün ve erişim günlüğünün son beşer satırını
inceledim. Erişim kayıtları üzerinden istemci IP adresi, istek
zamanı, HTTP yöntemi ve yanıt kodu bilgilerini değerlendirdim.

### Adım 7 – Yedekleme

`/srv/kulup` klasörünü tar ve gzip kullanarak tarih bilgisi içeren
sıkıştırılmış bir arşive yedekledim. Arşivi çıkartmadan içeriğini
listeleyerek `index.html` dosyasının yedeklendiğini doğruladım.

### Adım 8 – Dokümantasyon ve sürüm kontrolü

Gerçekleştirdiğim işlemleri README dosyasında özetledim. Proje
dosyalarını ve komut çıktılarını her aşamada ayrı Git kayıtları
oluşturarak GitHub deposuna aktardım.

## Kullanılan Teknolojiler

- Windows 11 ve WSL
- Ubuntu 26.04.1 LTS
- Nginx
- Bash
- Cron
- Git ve GitHub

## Yapay Zekâ Kullanımı

Ödev sürecinde ChatGPT'den Linux komutlarının ve parametrelerinin
açıklanması, kurulum ve yapılandırma adımlarının planlanması,
Bash betiğindeki eksik satırların tamamlanması, örnek duyuru
metinlerinin hazırlanması, komut çıktılarının yorumlanması ve
README dosyasının düzenlenmesi konularında destek aldım.
Komutları kendi Ubuntu ortamımda çalıştırdım ve elde ettiğim
sonuçları kontrol ederek kanıt dosyalarını oluşturdum.
