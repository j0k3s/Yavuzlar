# Yavuzlar Siber Güvenlik Bootcamp

Yavuzlar Siber Güvenlik Bootcamp kapsamında tamamladığım görev, lab ve uygulamaların arşivi. Web geliştirme, güvenlik açığı analizi (OWASP Top 10), pentest araçları ve Docker konularını kapsar.

> ⚠️ **Not:** Bu repodaki bazı uygulamalar (web shell, SSH brute-force, zafiyetli loglar) **yalnızca eğitim ve yetkili test amaçlıdır**. İçlerindeki `admin:admin` gibi kullanıcı bilgileri bilerek konulmuş demo/lab verileridir. Kendi sisteminiz dışında kullanmayın.

## İçindekiler

| Klasör | Açıklama | Teknoloji |
|--------|----------|-----------|
| `QuizApp` | Basit quiz uygulamasının ilk sürümü | HTML, JS, CSS |
| `TASK2-QuizApp 1.1` | Quiz uygulamasının PHP + SQLite ile geliştirilmiş sürümü (giriş, soru yönetimi, skor tablosu) | PHP, SQLite |
| `TASK2-owasp_top10_lab` | OWASP Top 10 zafiyet lab çalışması | — |
| `TASK5-webshell` | Eğitim amaçlı web tabanlı sistem yönetim aracı (komut çalıştırma, dosya yöneticisi) | PHP |
| `TASK6-GOlogin` | Go ile rol tabanlı (admin/customer) giriş sistemi | Go |
| `TASK6-GOloginv2` | Giriş sisteminin JSON tabanlı geliştirilmiş sürümü | Go |
| `TASK7-webScraper` | Go ile yazılmış web veri kazıma (scraping) aracı | Go |
| `TASK-8 sshBrute` | Eğitim amaçlı SSH brute-force aracı | Go |
| `tezgahsepeti` | Çok rollü (admin/dükkan/müşteri) restoran & sipariş platformu, Docker ile çalışır | PHP, Docker, MySQL |
| `tezgahsepetidockersız` | Aynı platformun Docker'sız (yerel MySQL) sürümü | PHP, MySQL |
| `Hackviser` | Hackviser lab ve warmup çözümleri | — |

Ayrıca `OWASPtop10.pdf`, `Task4Pentest.pdf` gibi görev rapor/dokümanları bulunur.

## tezgahsepeti'yi Docker ile çalıştırma

```bash
cd tezgahsepeti
docker-compose up --build
```

Ardından tarayıcıdan `http://localhost` adresine gidin. Varsayılan demo hesapları (`db.php` içinde oluşturulur):

| Rol | Kullanıcı adı | Şifre |
|-----|---------------|-------|
| Admin | `admin` | `admin` |
| Dükkan | `dukkan1` | `dukkan1` |
| Müşteri | `musteri1` | `musteri1` |

## Go projelerini çalıştırma

```bash
cd TASK7-webScraper   # ya da ilgili TASK klasörü
go run .
```

## Lisans

Eğitim amaçlı kişisel çalışma arşividir.
