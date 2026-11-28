# Kulüp Sunucusu

Bilişim Sistemleri Altyapı ve Teknolojileri dersi dönem ödevi.

- **Ad Soyad:** Ahmet Kerem Karaş
- **Port:** 8060
- **Ortam:** Windows 11 üzerinde WSL2, Ubuntu 26.04 LTS, Nginx 1.28

Sayfa `http://localhost:8060` adresinde açılıyor.

## Adımlar

**Adım 0 · Depo.** GitHub'da `bsat-kulup-sunucu` adıyla boş, herkese açık bir depo açtım ve Ubuntu'da `~/kulup-sunucu` klasörüne klonladım. Kanıtlar için `kanitlar/` klasörünü oluşturdum.

**Adım 1 · Makine.** `free -h`, `df -h /`, `nproc` ve `ip -br a` ile makineye baktım. 7.4 GB bellek var, kök diskin yalnızca %1'i dolu, 12 çekirdek var, `eth0` arayüzünün IP adresi 172.26.64.179/20.

**Adım 2 · Klasör.** `kulup` grubunu açıp kendi kullanıcımı ekledim. `/srv/kulup` klasörünün sahibini ben, grubunu `kulup` yaptım; izinleri 775 (`drwxrwxr-x`) oldu: ben ve grup okuyup yazabiliyoruz, diğerleri yalnız okuyup girebiliyor.

**Adım 3 · Nginx.** Nginx'i `apt` ile kurdum. Ayar dosyasında iki `listen` satırını 8060'a, `root` satırını `/srv/kulup`'a çevirdim. `nginx -t` sorunsuz geçince servisi yeniden başlattım ve açılışta kendiliğinden başlaması için `enable` ettim.

**Adım 4 · Duyuru betiği.** Duyuruları `duyurular.txt` dosyasına satır satır yazdım. `duyuru.sh` içinde boş bırakılan iki satırı tamamladım: duyuru sayısını `cat` ile okuyup boruyla `wc -l`'e verdim (doğrudan `wc -l dosya` dosya adını da yazdığı için), zamanı `date` ile aldım. Betiğe çalıştırma izni verdim ve cron'a tam yoluyla her 5 dakikada bir çalışacak şekilde ekledim. Dosyaya dördüncü bir duyuru ekledim, cron'un bir sonraki turunda sayfaya geldi.

**Adım 5 · Ağ.** `ss -tln` çıktısını `grep 8060` ile süzdüm: Nginx 8060'ı hem IPv4 hem IPv6'da dinliyor. `curl -I` ile yalnız başlıkları aldım, ilk satır `HTTP/1.1 200 OK`. Sayfayı Windows'taki tarayıcıda da açtım.

**Adım 6 · Günlükler.** `journalctl -u nginx` ile servisin son 5 olayına baktım (durdurma ve yeniden başlatma). Erişim günlüğünün son satırlarında her isteğin IP adresi, zamanı, istenen sayfa ve yanıt kodu görünüyor. Örneğin `::1 - - [28/Nov/2026:15:00:11 +0300] "GET / HTTP/1.1" 200` satırı: istek makinenin kendisinden (IPv6 localhost `::1`) 15:00:11'de geldi, ana sayfayı (`/`) istedi ve yanıt 200 oldu. Hemen ardından tarayıcının istediği `/favicon.ico` için 404 var, çünkü klasörde böyle bir dosya yok.

**Adım 7 · Yedek.** `~/yedek` klasörünü açıp `/srv/kulup`'u bugünün tarihini taşıyan bir `.tar.gz` arşivine yedekledim ve içini açmadan `tar -tzf` ile listeledim.

## Yapay zekâ kullanımı

Bu ödevde Claude Code (yapay zekâ kodlama ajanı) kullandım. Ajan, benim bilgisayarımdaki WSL ortamında adımlardaki komutları çalıştırdı, kanıt dosyalarını oluşturdu, her adımı ayrı kayıt olarak gönderdi ve bu README'nin taslağını yazdı. `sudo` gerektiren komutlar, ajan parolamı kullanamadığı için `wsl -u root` ile root olarak çalıştırıldı.
