# BlackArch Araç Seti

BlackArch ve Arch Linux üzerinde seçilmiş güvenlik araçlarını öğrenmek, kurmak ve kullanmak için hazırlanmış, düzenlenmiş bir komut başvuru kaynağı.

## 📦 İçerik

| Dosya | Açıklama |
|---|---|
| `HACKKOMUT.txt` | Araç kullanım komutları, örnekler ve önemli notlar |
| `HACKTOOLS.txt` | Araçların kısa açıklamaları ve kategorileri |
| `blackarch.txt` | Kurulum sırasında kullanılan paket listesi |
| `install.sh` | Araç setini otomatik olarak kuran betik |
| `uninstall.sh` | Paketleri ve BlackArch depo yapılandırmasını ayrı ayrı kaldıran betik |
| `LICENSE` | MIT lisansı |

## 🚀 Kurulum

Bu proje Arch Linux ve BlackArch tabanlı sistemler için hazırlanmıştır.

### 1. Depoyu klonlayın

```bash
git clone https://github.com/Praxis1071/blackarch-toolset.git
cd blackarch-toolset
```

### 2. Araçları kurun

```bash
chmod +x install.sh uninstall.sh
sudo ./install.sh
```

`install.sh` betiği:

- `pacman` ve gerekli yardımcı komutların mevcut olup olmadığını denetler.
- BlackArch deposunun sistemde zaten yapılandırılmış olup olmadığını kontrol eder.
- BlackArch deposu eksikse resmî `strap.sh` betiğini çalıştırmadan önce doğrular ve sizden onay ister.
- Paket listesinde bulunan araçları `pacman` kullanarak kurar.
- Zaten kurulu paketleri gereksiz yere yeniden kurmaktan kaçınır.

**Sistem yükseltmeleri hakkında:** Arch Linux üzerinde kısmi yükseltmeyi önlemek için kurulum betiği onayınızı aldıktan sonra `pacman -Syu` çalıştırır. Bu komut yalnızca araç seti paketlerini değil, sisteminizde güncellenebilir durumdaki diğer paketleri de yükseltebilir. Devam etmeden önce önemli verilerinizi yedekleyin ve pacman tarafından gösterilen işlem özetini dikkatlice inceleyin. Betik kendi başına `pacman -Sy` çalıştırmaz; bu şekilde yapılan kısmi yükseltmeler Arch Linux tarafından desteklenmez.

> **Not:** BlackArch deposunu eklemeden önce sisteminizdeki mevcut paketleri ve depo yapılandırmasını inceleyin.

## 🧹 Kaldırma

Kurulan araç setini kaldırmak için:

```bash
chmod +x uninstall.sh
sudo ./uninstall.sh
```

Betik şu iki işlem için **ayrı ayrı** onay ister:

1. Araç seti paketlerinin kaldırılması.
2. BlackArch depo yapılandırmasının kaldırılması.

Her iki sorunun da varsayılan yanıtı **Hayır**dır. Depo yapılandırmasını kaldırmadan önce betik, `/etc/pacman.conf` dosyasının zaman damgalı bir yedeğini oluşturur.

> **Uyarı:** Paket kaldırma seçeneği, artık gerekli olmayan bağımlılıkları da kaldırabilen `pacman -Rns` komutunu kullanır. Devam etmeden önce gösterilen paket listesini inceleyin.

## 🛠️ Araçları kullanma

Bir aracı öğrenirken önerilen sıra şöyledir:

1. Aracın ne yaptığını anlamak için **`HACKTOOLS.txt`** dosyasını okuyun.
2. Kullanım örnekleri için **`HACKKOMUT.txt`** dosyasına bakın.
3. Aracın kendi yardım çıktısını inceleyin:
   ```bash
   tool --help
   ```
4. Kendi sisteminizde veya yalıtılmış bir laboratuvar ortamında güvenli bir testle başlayın.

Örneğin Nmap için:

```bash
nmap --help
```

Komut satırı seçenekleri araç sürümlerine göre değişebilir. Bu nedenle kurulu sürümün yardım çıktısı öncelikli kabul edilmelidir.

## 🔎 Araç kapsamı

Araç seti aşağıdaki alanlardan seçilmiş araçları içerir:

- 🕸️ Web uygulaması güvenlik testleri ve proxy iş akışları
- 🔎 Etki alanı, alt etki alanı, URL ve uç nokta keşfi
- 🧪 HTTP parametre keşfi, fuzzing ve güvenlik açığı taraması
- 🔐 XSS, CORS, GraphQL ve komut enjeksiyonu testleri
- 🌐 Yetkilendirilmiş bug bounty kapsamı için yardımcı ağ keşfi ve OSINT

Bu proje, **bug bounty odaklı bir araç seçkisidir**; BlackArch araç kataloğunun tamamı değildir. Web uygulaması testlerine, kapsam dâhilindeki keşif çalışmalarına, uç nokta tespitine, fuzzing'e ve güvenlik açığı doğrulamasına öncelik verir. Kablosuz ağ saldırıları, kimlik avı, parola listesi üretimi ve genel istismar çerçeveleri kurulum paket listesinin dışında özellikle tutulmuştur.

## 📚 Dosyaları kullanma

**Yeni başlıyorsanız:**

`HACKTOOLS.txt` → aracın ne yaptığını öğrenin  
↓  
`HACKKOMUT.txt` → temel komutları inceleyin  
↓  
`tool --help` → kullanılabilir seçenekleri öğrenin  
↓  
Kendi laboratuvarınızda güvenli biçimde pratik yapın

**Araçları kurmak istiyorsanız:**

`blackarch.txt` → kurulacak paketleri inceleyin  
↓  
`install.sh` → otomatik kurulumu başlatın

## 🔐 Yetkili kullanım

Bu projedeki bazı araçlar etkin tarama, trafik manipülasyonu, yük veya stres testi, kablosuz saldırı simülasyonu ya da kimlik doğrulama testi gerçekleştirebilir.

Bu araçları yalnızca şu ortamlarda kullanın:

- Sahibi olduğunuz sistemlerde,
- Kendi laboratuvar ortamlarınızda,
- CTF ve eğitim ortamlarında veya
- Açıkça yetkilendirildiğiniz sistemlerde.

Yetkiniz olmadan sistemleri ya da ağları taramayın, test etmeyin veya trafiklerini değiştirmeyin.

Örneklerde gerçek parolalar, API anahtarları, belirteçler (token), çerezler veya başka gizli bilgiler kullanmayın.

## ⚠️ Bilgileri güncel tutma

BlackArch paketleri ve upstream projeler zaman içinde değişebilir. Bir komut beklendiği gibi çalışmıyorsa önce şunu kontrol edin:

```bash
tool --help
```

Sürüme özgü komut satırı değişikliklerini belirlemek için aracın güncel upstream belgelerine başvurmak da en güvenilir yöntemlerden biridir.

## 📄 Lisans

Bu proje MIT Lisansı kapsamında lisanslanmıştır. Ayrıntılar için `LICENSE` dosyasına bakın.
