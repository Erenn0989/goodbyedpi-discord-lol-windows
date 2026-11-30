# Windows'ta GoodbyeDPI otomatik başlatma ve VAN 293 teşhisi

Bu rehberin hedefi, Windows açıldığında GoodbyeDPI'yi elle çalıştırmadan Discord ses kanalına bağlanmak ve League of Legends oynarken aralıklı VAN 293 hatasını incelemektir. Rehber, Intel/AMD işlemcili 64 bit Windows içindir. Referans profilin sonucu internet sağlayıcısına ve ağ koşullarına göre değişebilir.

## Temiz kurulum ne zaman gerekir?

Servis `AUTO_START` ve `RUNNING` durumundaysa, Windows yeniden başladıktan sonra da çalışıyorsa ve tek GoodbyeDPI örneği varsa [6. adımdan devam et](#6-yeniden-başlat-ve-discord-sesini-doğrula). Yalnızca servis yolu geçersizse [4. adımdaki onarımı](#4-servisi-kur-veya-mevcut-yolu-onar) kullan. VAN 293 tek başına temiz kurulum gerekçesi değildir.

Birden fazla GoodbyeDPI kopyası açılışta devreye giriyorsa veya hangi paketin çalıştığı belirsizse temiz kurulum işe yarayabilir:

1. Maç dışında yönetici PowerShell aç. Mevcut servis ve süreç yollarını kaydet:
   ```powershell
   sc.exe qc GoodbyeDPI
   Get-CimInstance Win32_Process -Filter "Name='goodbyedpi.exe'" |
       Select-Object ProcessId,ExecutablePath,CommandLine
   Get-CimInstance Win32_StartupCommand |
       Where-Object Command -match 'goodbyedpi' |
       Select-Object Name,Command,Location
   ```
2. Görev Zamanlayıcı ve başlangıç klasörlerindeki eski GoodbyeDPI başlatıcılarını da kontrol et. Yalnızca eski kopyayı çalıştırdığı doğrulanan girdileri devre dışı bırak.
3. GoodbyeDPI servisi varsa durdur. Ayrı çalışan GoodbyeDPI pencerelerini kapat. Servisin `STOPPED` olduğunu ve `Get-Process -Name goodbyedpi -ErrorAction SilentlyContinue` komutunun çıktı vermediğini doğrula.
4. Mevcut servisi tamamen değiştirmek istediğinden eminsen `sc.exe delete GoodbyeDPI` komutunu çalıştır. `sc.exe qc GoodbyeDPI` artık `1060` dönmeli. Servis silinmek üzere işaretlendiyse ve hâlâ görünüyorsa Windows'u yeniden başlatıp tekrar sorgula.
5. Eski paket klasörlerini geri dönüş için sakla. WinDivert sürücülerini topluca silme, başka araçlar da kullanıyor olabilir. Ardından [2. adımdan](#2-resmî-paketi-indir-ve-yerel-klasöre-çıkar) başlayıp tek bir yerel kopya kur.

## 1. PowerShell'i aç ve mevcut kurulumu kontrol et

Başlat menüsünde **Windows PowerShell** ara. Servis kurma, başlatma ve durdurma adımları için **Yönetici olarak çalıştır** seç ve Windows izin penceresini onayla. Komutları sırayla çalıştır. `sc.exe` sonundaki `.exe` kısmını koru.

```powershell
sc.exe qc GoodbyeDPI
sc.exe query GoodbyeDPI
Get-Process -Name goodbyedpi -ErrorAction SilentlyContinue
```

| Çıktı | Anlamı |
| --- | --- |
| `1060` | GoodbyeDPI adlı servis kayıtlı değil. |
| `DISABLED` | Servis devre dışı. |
| `DEMAND_START` | Servis elle başlatılıyor. |
| `AUTO_START` | Servis Windows açılışında başlatılacak şekilde ayarlı. |
| `STOPPED` / `RUNNING` | Servisin o anki durumu. |
| Servis `STOPPED`, süreç listesinde `goodbyedpi` var | Ayrı bir GoodbyeDPI örneği çalışıyor. |

Servis varsa mevcut `BINARY_PATH_NAME` ve `START_TYPE` değerlerini geri dönüş için kaydet. Servis zaten `AUTO_START` ve `RUNNING` ise [6. adıma geç](#6-yeniden-başlat-ve-discord-sesini-doğrula).

## 2. Resmî paketi indir ve yerel klasöre çıkar

1. [GoodbyeDPI sürümlerini](https://github.com/ValdikSS/GoodbyeDPI/releases) aç ve **Assets** altından çalıştırılabilir Windows ZIP paketini indir. Kaynak kod arşivi yerine içinde `x86_64\goodbyedpi.exe` bulunan paketi seç.
2. ZIP'i tamamen aç. Paketin içeriğini yönetici yetkisiyle `C:\Program Files\GoodbyeDPI` klasörüne kopyala. `x86_64` klasöründeki DLL ve sürücü dosyaları EXE ile birlikte kalmalı.
3. Dosya yolunu doğrula. Aşağıdaki komutun sonucu `True` olmalı.

```powershell
Test-Path -LiteralPath 'C:\Program Files\GoodbyeDPI\x86_64\goodbyedpi.exe' -PathType Leaf
```

Masaüstü OneDrive'a yönlendirildiyse eski `Desktop` yolu geçersiz kalabilir. Otomatik başlayan servis için yukarıdaki yerel klasörü kullan.

## 3. Referans profili hazırla

Yönetici PowerShell'de aşağıdaki iki satırı çalıştır. Aynı pencereyi açık tut, sonraki adım `$binaryPath` değişkenini kullanacak.

```powershell
$exe = 'C:\Program Files\GoodbyeDPI\x86_64\goodbyedpi.exe'
$binaryPath = '"{0}" -5 --set-ttl 5 --dns-addr 77.88.8.8 --dns-port 1253 --dnsv6-addr 2a02:6b8::feed:0ff --dnsv6-port 1253' -f $exe
```

- `-5` GoodbyeDPI'nin HTTP ve HTTPS parçalama, ters sıra ve TTL tabanlı sahte istek seçeneklerini içeren hazır modudur.
- `--set-ttl 5` sahte istek için TTL 5 ayarını verir.
- `--dns-addr` ve `--dnsv6-addr` IPv4 ve IPv6 UDP DNS sorgularının yönlendirileceği adresleri, port seçenekleri de `1253` portunu belirler. Bu ayarlar GoodbyeDPI argümanlarıdır. [GoodbyeDPI seçenekleri](https://github.com/ValdikSS/GoodbyeDPI)

## 4. Servisi kur veya mevcut yolu onar

Maçta değilken elle açtığın GoodbyeDPI penceresini kapat. Servis zaten çalışıyorsa yapılandırmayı değiştirmeden önce `sc.exe stop GoodbyeDPI` ile durdur ve `sc.exe query GoodbyeDPI` ile `STOPPED` olmasını bekle. Ardından `Get-Process -Name goodbyedpi -ErrorAction SilentlyContinue` ile ayrı bir örnek kalıp kalmadığını kontrol et.

**İlk kurulum.** İlk sorguda `1060` aldıysan şu bloğu çalıştır:

```powershell
$result = Invoke-CimMethod -ClassName Win32_Service -MethodName Create -Arguments @{
    Name = 'GoodbyeDPI'
    DisplayName = 'GoodbyeDPI'
    PathName = $binaryPath
    ServiceType = [byte]16
    ErrorControl = [byte]1
    StartMode = 'Manual'
    StartName = 'LocalSystem'
}
if ($result.ReturnValue -ne 0) { throw "Servis oluşturulamadı ($($result.ReturnValue))" }
```

**Mevcut kurulumu onarma.** Servis kayıtlıysa ve yukarıdaki referans profili yerel dosya yoluyla uygulamak istiyorsan şu bloğu çalıştır:

```powershell
$svc = Get-CimInstance Win32_Service -Filter "Name='GoodbyeDPI'"
$result = Invoke-CimMethod -InputObject $svc -MethodName Change -Arguments @{
    PathName = $binaryPath
    StartMode = 'Manual'
}
if ($result.ReturnValue -ne 0) { throw "Servis değişikliği başarısız ($($result.ReturnValue))" }
```

## 5. Başlat ve otomatik başlangıcı ayarla

```powershell
sc.exe qc GoodbyeDPI
sc.exe start GoodbyeDPI
sc.exe query GoodbyeDPI
```

`qc` çıktısında dosya yolunun ve argümanların doğru olduğunu kontrol et. Servis `START_PENDING` ise birkaç saniye sonra sorguyu tekrarla. `RUNNING` gördükten sonra Discord ses kanalına bağlanmayı dene. Ardından otomatik başlangıcı aç:

```powershell
sc.exe config GoodbyeDPI start= auto
sc.exe qc GoodbyeDPI
```

`AUTO_START` görünmeli. Başlatma sırasında **Hata 2** çıkarsa `BINARY_PATH_NAME` içindeki EXE yolunu ve paketin tamamen çıkarıldığını kontrol et. **Hata 5** çıkarsa PowerShell'i yönetici olarak açtığını doğrula. **Hata 1058** çıkarsa `START_TYPE` değerini kontrol et.

## 6. Yeniden başlat ve Discord sesini doğrula

1. Açık işlerini kaydedip Windows'u yeniden başlat.
2. GoodbyeDPI'yi elle açmadan `sc.exe query GoodbyeDPI` çalıştır. `RUNNING` görünmeli.
3. Discord ses kanalına bağlan. Hem başkasının sesini duyduğunu hem mikrofonunun karşıya gittiğini doğrula.
4. Discord sesi açıkken LoL'ü derecesiz birkaç maç dene. VAN 293 bazen ilk maçın ortasında, bazen birkaç maç sonra çıkabilir. Sorunsuz maç sayısını kaydet.

## 7. VAN 293 çıkarsa

Riot, VAN 293'ü Vanguard'ın başlatma, bağlantıyı sürdürme veya hazır durumunu doğrulama sorunuyla ilişkilendiriyor. Tek hata kodundan GoodbyeDPI'nin sebep olduğu sonucuna varılamaz. [Riot VAN 293 rehberi](https://support.riotgames.com/en-us/riot/performance/error-van-293)

Hata çıkar çıkmaz, yeniden başlatmadan önce tarih ve saati, maçın yaklaşık dakikasını ve Discord sesinin o sırada çalışıp çalışmadığını kaydet. Sonra şunları çalıştır:

```powershell
Get-Service -Name vgc,GoodbyeDPI | Select-Object Name,Status,StartType
Get-Process -Name goodbyedpi -ErrorAction SilentlyContinue
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Service Control Manager'
    StartTime = (Get-Date).AddMinutes(-20)
} -ErrorAction SilentlyContinue |
    Where-Object Message -match '\bvgc\b|Vanguard|GoodbyeDPI|WinDivert' |
    Select-Object TimeCreated,Id,Message
```

Maç bittikten sonra [8. adımdaki](#8-geçici-kapatma-ve-geri-dönüş) komutlarla GoodbyeDPI'yi kapatıp aynı ağda birkaç derecesiz maç dene. Discord bağlanamıyorsa bunu kaydet ve LoL'ü ayrı dene. Hata kapalıyken de tekrarlıyorsa Riot rehberinden ilerle. Riot, Vanguard Pre-Check kullanılmıyorsa `vgc` başlangıç türünün `Automatic` olmasını öneriyor. Hata sürerse rehberdeki Vanguard yeniden kurulum ve Riot Repair Tool ile günlük toplama adımlarını izle.

## 8. Geçici kapatma ve geri dönüş

Maç dışında yönetici PowerShell'de:

```powershell
sc.exe stop GoodbyeDPI
sc.exe config GoodbyeDPI start= disabled
sc.exe query GoodbyeDPI
Get-Process -Name goodbyedpi -ErrorAction SilentlyContinue
```

Kapalı test için servis `STOPPED` olmalı ve süreç sorgusu boş dönmeli. Daha önce kaydettiğin geçerli bir servis yoluna dönmek istersen 4. adımdaki onarım bloğunda `$binaryPath` değerini eski tam `BINARY_PATH_NAME` ile değiştir ve eski başlangıç türünü `auto`, `demand` veya `disabled` olarak geri yükle. Sadece bu rehberle oluşturduğun servisi tamamen kaldırmak istersen durdurduktan sonra `sc.exe delete GoodbyeDPI` çalıştır.

## Codex kullanıyorsan

Bu rehberin bağlantısını Codex'e verip şunu yapıştır:

> Bu rehberi takip ederek önce GoodbyeDPI ve vgc servislerinin mevcut durumunu kendi terminal aracınla sorgula. Çalışan kurulumu koru. Çakışan kopyalar varsa temiz kurulum bölümündeki kontrolleri yap ve servis silmeden önce benden onay al. Mevcut yolu ve başlangıç türünü kaydet, gerekiyorsa dosya yolunu doğrulayıp GoodbyeDPI servisini onar ve otomatik başlangıcı ayarla. Servisin RUNNING ve AUTO_START olduğunu komut çıktısıyla doğrula. Yönetici izni gerekirse hangi adımın takıldığını söyle. Maçta olup olmadığımı kontrol etmeden çalışan servisi durdurma. Windows'u yeniden başlatmadan önce haber ver. Discord sesini ve LoL maçını ben test edeceğim. VAN 293 çıkarsa hata saatiyle birlikte servis durumunu ve olay kayıtlarını kontrol et.
