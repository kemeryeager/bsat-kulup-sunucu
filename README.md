# Kulüp Sunucusu

ISE-209 Bilişim Sistemleri Altyapı ve Teknolojileri dönem ödevi.

- **Hazırlayan:** Ahmet Kerem Karaş
- **Port:** 8060 (http://localhost:8060)

## Adımlar

- **Adım 0:** GitHub'da boş bir depo açıp Ubuntu'da `~/kulup-sunucu` klasörüne klonladım, içine `kanitlar` klasörünü açtım.
- **Adım 1:** `free`, `df`, `nproc` ve `ip` ile makineye baktım: 7.4 GB bellek, diskin %1'i dolu, 12 çekirdek, IP adresim 172.26.64.179.
- **Adım 2:** `kulup` grubunu açıp kendimi ekledim. `/srv/kulup` klasörünün sahibi ben, grubu kulup; izinleri `drwxrwxr-x`.
- **Adım 3:** Nginx'i kurdum, ayar dosyasında portu 8060'a, sayfa klasörünü `/srv/kulup`'a çevirdim. `nginx -t` geçince yeniden başlatıp açılışta başlayacak şekilde ayarladım.
- **Adım 4:** `duyuru.sh`'deki iki boşluğu doldurdum: duyuru sayısı `cat | wc -l` ile, zaman `date` ile geliyor. Betiği cron'a her 5 dakikada bir çalışacak şekilde ekledim; yeni yazdığım duyuru bir sonraki turda sayfaya geldi.
- **Adım 5:** `ss` ile Nginx'in 8060'ı dinlediğini gördüm, `curl -I` ilk satırda `200 OK` verdi. Sayfa tarayıcıda da açılıyor.
- **Adım 6:** `journalctl` ile servisin son olaylarına, `tail` ile erişim günlüğüne baktım. Günlükte her isteğin IP'si, zamanı, istenen sayfa ve yanıt kodu var; `favicon.ico` dosya olmadığı için 404 almış.
- **Adım 7:** `/srv/kulup`'u `~/yedek` altında tarihli bir `tar.gz` arşivine yedekledim ve içini açmadan listeledim.

## Yapay zekâ kullanımı

Ödevi Claude Code ile yaptırdım; komutları benim WSL ortamımda o çalıştırdı, her adımın çıktısının ne anlama geldiği bana ayrıca açıklandı.
