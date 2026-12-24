---
title: "Linux'un Yanına Windows 11 Kurmak Ne Kadar Zor Olabilir ki?"
date: 2026-12-24T10:00:00+03:00
draft: false
tags: ["linux", "cachyos", "windows", "dual boot", "grub"]
categories: ["Teknik"]
summary: "4K Netflix uğruna laptopumdaki Ubuntu'yu silip yerine Windows 11 kurarken karşılaştığım sorunlar ve onları nasıl çözdüğüm."
showToc: true
TocOpen: false
---

## Giriş

İlk yazımda bundan sonra daha teknik konulara dalacağımı söylemiştim, işte o yazılardan ilki. Konumuz da birçok Linux kullanıcısının en az bir kere yaşadığı bir dert: aynı bilgisayarda hem Linux hem de Windows kullanmak, yani dual boot.

Laptopum MSI GF65, içinde iki tane NVMe disk var. Birinde günlük kullandığım **CachyOS**, diğerinde ise Ubuntu ve iki sistemin ortak kullandığı dosyalar duruyordu. Ben de Ubuntu'yu silip yerine Windows 11 kurmaya karar verdim.

Kulağa basit geliyor değil mi? Sil, kur, bitti. Tabii ki öyle olmadı :)

## Neden Windows?

Uzun zamandır CachyOS kullanıyorum ve halimden de memnunum. Peki Windows nereden çıktı? Cevap: Netflix.

Maalesef Netflix gibi lisanslı yayın servislerinde premium paket alsanız dahi Linux'ta 4K izleyemiyorsunuz. Netflix'in kendi [yardım sayfasına](https://help.netflix.com/en/node/30081) göre Linux'ta en fazla 1080p mümkün, 4K ise sadece Windows ve Mac'te var. Sebebi de korsan koruması, yani **DRM**. Servisler en yüksek kaliteyi, görüntünün şifresi işlemcinin veya ekran kartının içindeki korumalı bir alanda çözülüyorsa veriyor. Böylece işletim sistemi bile çözülmüş görüntüye ulaşamıyor. Windows ve Mac'te bu zincir, donanımından ekran kablosuna kadar üreticiler tarafından kurulmuş ve onaylanmış durumda.

Peki Linux'ta neden yok? Aslında teknik olarak imkansız değil, Android telefonlar da Linux çekirdeği kullanıyor ve birçoğunda bu koruma var. Ama orada cihazı da yazılımı da belirli bir üretici kontrol ediyor. Masaüstü Linux'ta ise çekirdek dahil her şeyi kendiniz değiştirebiliyorsunuz, yüzlerce farklı dağıtım var ve bu zincirin tamamına kefil olacak tek bir firma yok. Yani Linux'u sevmemizin sebebi olan özgürlük, burada bize karşı çalışıyor.

Dolayısıyla arada bir 4K dizi, film izlemek istediğimde açacağım, hafif ve az yer kaplayan ek bir Windows kurmak istedim. Ama Windows 11'in minimum 64 GB depolama alanı istediğini görünce çok şaşırdım. Linux'un hafifliğine ve esnekliğine alışmış birisi için bu, sadece işletim sistemine ayrılacak çok büyük bir alan. Güncellemelere ve kullanacağım birkaç araca da yer kalsın diye sonunda yaklaşık 150 GB ayırdım. Hafif Windows hayalim de böylece daha kurulum başlamadan bitmiş oldu.

## Önce Yedek

Daha önce de dual boot kullandığım için başıma ne geleceğini az çok biliyordum. Her Windows güncellemesi geldiğinde GRUB (açılışta hangi sistemi başlatacağımızı seçtiğimiz menü) bozuluyordu. Dolayısıyla bu sefer iki sistemi baştan ayırmak istedim: CachyOS'un açılış dosyaları bir diskte, Windows'unkiler diğer diskte. İki sistemden de erişmek istediğim dosyalar için de NTFS formatında ortak bir alan ayırdım.

Diske dokunmadan önce dosyalarımı, bölüm tablolarını ve açılış dosyalarını yedekledim. Bu süreçteki betikleri de Claude Code yardımıyla hazırladım. Bir önceki yazımda yapay zekayı işimi kolaylaştırmak için kullanmaya karar verdiğimi söylemiştim, bu da tam öyle bir işti. Ama söz konusu olan kendi diskim olunca körü körüne güvenmek olmaz. Bu yüzden bölümleri değiştiren komutlar gerçek diskten önce aynı boyuttaki sahte bir disk dosyasında denendi, yedekler de asıllarıyla tek tek karşılaştırıldı.

## Yer Değiştiren Diskler

İlk sürpriz daha Windows'u kurmadan geldi. Yedek alan betik, bilgisayarı yeniden başlattıktan sonra hata verip durdu. Sebebi ne olabilir? Linux'un disklere verdiği `nvme0n1` ve `nvme1n1` isimleri meğer sabit değilmiş! Bir önceki açılışta `nvme1n1` olan disk, bu açılışta `nvme0n1` olmuştu. Betikte ise bu isimler sabit yazılıydı.

Neyse ki o sırada sadece yedek alınıyordu, yani hiçbir şey kaybolmadı. Ama aynı hata disk silen bir betikte olsaydı yanlış diski silmek işten bile değildi. Çözümü ise basit: diskleri ismiyle değil, değişmeyen kimliğiyle, yani **UUID** ile bulmak. Bunun faydasını sonradan bir kez daha gördüm, çünkü Windows kurulumu bölümlerin numaralarını da değiştirdi. Linux tarafındaki ayarlar UUID kullandığı için hiçbiri bozulmadı.

## Windows'u Kurmak

Sıra kuruluma geldi ama bu sefer de bilgisayar kurulum USB'sini açmadı, "No media present" diyordu. Çözümü BIOS'taymış: Fast Boot'u kapattım, girmişken açılış sırasında da UEFI SanDisk'i, yani USB'mi birinci sıraya aldım. İkisini birden yapınca tek seferde çözüldü.

Kurulumun kendisi ise bana Microsoft'a neden gıcık olduğumu tekrar hatırlattı. Kendi bilgisayarıma bir işletim sistemi kuruyorum ama benden Microsoft hesabı ve internet bağlantısı istiyor. Yerel hesapla kurmanın yolları var ama çok zahmetli ve Microsoft bu yolları zamanla kapatıyor. Linux'ta ise bir kullanıcı adı ve şifre yazıp geçiyorsunuz, bu kadar.

Masaüstüne ulaşınca da iş bitmiyor. Hiç istemediğim uygulamalar yüklü geliyor, reklam ve veri toplama ayarlarının birçoğu da varsayılan olarak açık. Yani istemiyorsanız tek tek bulup sizin kapatmanız gerekiyor. Ben de GitHub'daki açık kaynaklı [Win11Debloat](https://github.com/Raphire/Win11Debloat) aracını kullandım ve Windows'u anca öyle rahatlatabildim. Yeni kurulmuş bir işletim sistemini kullanabilmek için önce temizlemek zorunda kalmak size de garip gelmiyor mu?

## Windows Kuruldu Ama Açılmıyor

Her şey bitti derken GRUB menüsündeki Windows 11 seçeneği çalışmadı. Bir süre Windows'a sadece kurulum USB'sindeki Ventoy üzerinden girebildim. Menüyü baştan düzenledim, eski Ubuntu kalıntılarını temizledim, tekrar denedim ve bu sefer de şu hatayla karşılaştım:

```text
no such device
```

İşin garip tarafı, menüdeki disk kimliği doğruydu, Windows'un açılış dosyası da yerindeydi. GRUB, Windows'un kurulu olduğu diski hiç görmüyordu. Bunun sebebini kesin olarak bulamadım ama neyse ki çözmek için bulmam da gerekmedi.

Çözüm olarak menüye iki yolu olan bir Windows seçeneği ekledim. GRUB diski görürse Windows'u doğrudan açıyor. Göremezse bilgisayara "bir sonraki açılışta Windows'u başlat" diyor ve yeniden başlatıyor. Kısaltılmış hali şöyle:

```text
menuentry "Windows 11" {
    insmod part_gpt
    insmod fat
    insmod chain
    if search --no-floppy --fs-uuid --set=root XXXX-XXXX; then
        chainloader /EFI/Microsoft/Boot/bootmgfw.efi
    else
        insmod efibootnext
        if bootnext 0000; then
            reboot
        fi
    fi
}
```

Buradaki `XXXX-XXXX` Windows'un EFI bölümünün UUID'si, `0000` ise Windows'un UEFI'deki kayıt numarası. İkisi de her bilgisayarda farklı olabilir, yani kopyalayıp yapıştırmadan önce kendi değerlerinize bakmanız lazım (`lsblk -f` ve `efibootmgr` komutları gösteriyor). Bu değişiklikten sonra Windows nihayet menüden açıldı.

## Windows Güncellemeleri

Gelelim yıllardır süren derdime. GRUB artık ayrı bir diskte olduğu için Windows'un onun dosyalarını bozmasını beklemiyorum. Ama Windows hala açılış sırasında kendini en başa alabilir ve bu durumda GRUB menüsünü hiç göremeden Windows'a düşersiniz.

Bunun için de CachyOS her açıldığında çalışan küçük bir servis kurdum. Açılış sırasına bakıyor, CachyOS başta değilse onu tekrar başa alıyor. Yani bir güncelleme sırayı bozarsa benim yapmam gereken tek şey, bir kereliğine F11'e basıp CachyOS'u seçmek. Servisi farklı senaryolarla denedim ve çalıştı ama henüz gerçek bir Windows güncellemesiyle sınanmadı. Onu da zaman gösterecek.

## Hata Vermeyen Hata

En çok şaşırtan sorun ise bu oldu. Ubuntu'nun açılış dosyalarını silecek olan betik, "yedek eksik" diyerek durdu. Yedeğe baktım, eksik falan yok, her şey yerinde. Peki sorun neydi? Kontrolün kendisi!

```bash
set -o pipefail

# Hatalı olan
tar -tf yedek.tar | grep -q "aranan-dosya"

# Doğrusu
liste=$(tar -tf yedek.tar)
grep -q "aranan-dosya" <<< "$liste"
```

`grep -q` aradığını bulduğu anda işini bitirip çıkıyor. `tar` ise o sırada hala listeyi yazmaya çalışıyor ve karşısında kimseyi bulamayınca hata veriyor. `pipefail` açık olduğu için de betik bunu "komut başarısız oldu" diye yorumluyor. Yani dosya bulunduğu için "dosya yok" hatası alıyorsunuz, komik ama gerçek. Listeyi önce bir değişkene alınca sorun çözüldü.

## Kulaklığı Her Seferinde Yeniden Eşlemek

Dual boot kullananlar bilir, Bluetooth kulaklığınızı Windows'ta eşlersiniz, Linux'a geçince bağlanmaz. Linux'ta eşlersiniz, bu sefer de Windows'ta bağlanmaz. Çünkü kulaklık iki sistemi de aynı bilgisayar olarak görüyor ama her sistem kendi bağlantı anahtarını oluşturuyor.

Çözüm, iki sistemin de aynı anahtarı kullanması. Windows'un kayıt defterindeki anahtarları alıp Linux'taki Bluetooth kayıtlarına yazdım (tabii ki önce yedeğini alarak). Sonuç: AirPods'um artık iki sistemde de yeniden eşlemeden bağlanıyor. Hoparlörümün anahtarını da aktardım ama o sırada başka bir laptopa bağlı olduğu için onu henüz deneyemedim.

## Sonuç

Şu an açılışta sade bir menüm var: CachyOS, yedek çekirdekler, snapshotlar ve Windows 11. En son hangisini seçtiysem bir sonraki açılışta da o geliyor.

"Sil, kur, bitti" diye düşündüğüm iş beklediğimden uzun sürdü ama bilgisayarın açılırken aslında neler yaptığını da bu sayede öğrendim. Siz de benzer bir şey deneyecekseniz tavsiyem, önce yedek alın, sonra o yedeğin gerçekten çalıştığından emin olun. Gerisi bir şekilde hallediliyor.
