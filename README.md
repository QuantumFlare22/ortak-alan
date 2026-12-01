# 📂 Ortak Alan

Tek dosyadan oluşan, kurulum gerektirmeyen, modern ve animasyonlu arayüze sahip yerel ağ dosya paylaşım sunucusu. Bir klasör seçin, aynı ağdaki telefon, tablet ve bilgisayarlardan tarayıcı üzerinden dosya yükleyin, indirin ve yönetin.

Yalnızca Python standart kütüphanesini kullanır. `pip install` gerekmez.

## Özellikler

- **Klasör seçim ekranı:** Program açılışında paylaşılacak klasör sorulur. Seçimler kaydedilir, sonraki açılışlarda kayıtlı klasörlerden biri seçilir ya da yenisi eklenir.
- **Sürükle-bırak yükleme:** Dosyaları sayfaya bırakın. İlerleme çubuğu ve hız göstergesiyle yüklemeleri izleyin.
- **Klasör yönetimi:** Alt klasörlere girin, yeni klasör oluşturun, dosya ve klasörleri yeniden adlandırın ya da silin.
- **Önizleme:** Resim, video, ses, PDF ve metin dosyaları sayfa içinde açılır. Resimler küçük resim olarak görünür.
- **Büyük dosya desteği:** Yükleme ve indirme parça parça (akış olarak) yapılır, dosya belleğe yüklenmez. Video ve ses için `Range` isteklerini destekler (ileri sarma çalışır).
- **Arayüz:** Izgara/liste görünümü, arama, ada/tarihe/boyuta göre sıralama, açık/koyu tema. Sistemde "hareketi azalt" açıksa animasyonlar kapanır.
- **Otomatik kurulum:** Boş port bulma, yerel ağ adreslerini yazdırma, tarayıcıyı açma.
- **İsteğe bağlı şifre:** Basic Auth ile kullanıcı adı ve şifre koruması.

## Gereksinimler

- Python 3.8 veya üstü (Yüklü değilse CMD'den "winget install -e --id Python.Python.3.14" komutu ile yükleyebilirsiniz.)
- Klasör seçim penceresi için `tkinter` (Windows'ta Python ile birlikte gelir). Yoksa seçim konsoldan yapılır.

## Kullanım

```bash
"python ortak_alan.py" komutu veya calistir.bat ile calistirin
```

1. **İlk açılış:** Paylaşılacak klasörün yolunu girin ya da **Gözat…** ile seçin. Klasör yoksa oluşturulur.
2. **Sonraki açılışlar:** Kayıtlı klasörlerden birini seçin ya da yeni bir klasör ekleyin.
3. Sunucu başlar ve tarayıcı otomatik açılır. Konsolda şu şekilde adresler görünür:

```
  Ortak Alan çalışıyor
  Klasör : C:\Users\kullanici\Desktop\Ortak Alan
  Bu bilgisayar : http://localhost:8080
  Ağdaki cihazlar: http://192.168.1.20:8080
```

Aynı Wi-Fi/ağdaki diğer cihazlar, "Ağdaki cihazlar" satırındaki adresi tarayıcıya yazarak bağlanır.

Durdurmak için konsolda `Ctrl+C`.

### Kayıtlı klasörler

Seçilen klasörler şu dosyada tutulur:

```
%APPDATA%\OrtakAlan\config.json
```

(`APPDATA` tanımlı değilse kullanıcının ana dizini kullanılır.) Ayarları sıfırlamak için bu dosyayı silmeniz yeterlidir. Seçim ekranındaki **Listeden kaldır** düğmesi yalnızca kaydı siler, klasöre ve dosyalara dokunmaz.

## Ayarlar

Ayarlar `ortak_alan.py` dosyasının başındadır:

| Ayar | Varsayılan | Açıklama |
|---|---|---|
| `DEFAULT_FOLDER` | `C:\Users\umutd\OneDrive\Desktop\Ortak Alan` | İlk açılışta önerilen klasör yolu |
| `START_PORT` | `8080` | Denenecek ilk port. Doluysa sonraki 19 port denenir |
| `OPEN_BROWSER` | `True` | Başlangıçta tarayıcıyı otomatik aç |
| `USERNAME` / `PASSWORD` | boş | İkisini de doldurursanız tarayıcı giriş ister |

## Güvenlik

- **Varsayılan olarak şifre yoktur.** Aynı ağdaki herkes dosya yükleyebilir, indirebilir ve silebilir. Güvenmediğiniz ağlarda (kafe, otel, okul vb.) `USERNAME` ve `PASSWORD` ayarlayın ya da sunucuyu çalıştırmayın.
- Bağlantı **HTTP** üzerindendir, şifreleme yoktur. Basic Auth şifresi ağ üzerinde şifrelenmeden gider. Bu yüzden internete açmak için uygun değildir, yalnızca güvendiğiniz yerel ağlarda kullanın.
- Tüm yollar seçilen klasöre sınırlanır. `..` ile klasör dışına çıkma denemeleri reddedilir.
- Dosya adlarındaki Windows'ta geçersiz karakterler (`< > : " / \ | ? *`) `_` ile değiştirilir.
- Aynı isimde dosya yüklenirse üzerine yazılmaz, adın sonuna `(1)`, `(2)` eklenir.
- Windows güvenlik duvarı ilk çalıştırmada izin isteyebilir. Diğer cihazların bağlanabilmesi için **Özel ağlar** için izin verin.

## HTTP arayüzü

Arayüz aşağıdaki uç noktaları kullanır. İsterseniz başka araçlardan da çağırabilirsiniz.

| Yöntem | Yol | Açıklama |
|---|---|---|
| `GET` | `/api/list?path=<klasör>` | Klasör içeriğini JSON olarak döndürür |
| `GET` | `/files/<yol>` | Dosyayı açar. `?dl=1` eklenirse indirir |
| `POST` | `/api/upload?path=<klasör>&name=<ad>` | İstek gövdesindeki ham dosya verisini kaydeder |
| `POST` | `/api/mkdir` | `{"path": "...", "name": "..."}` ile klasör oluşturur |
| `POST` | `/api/rename` | `{"path": "...", "name": "..."}` ile yeniden adlandırır |
| `POST` | `/api/delete` | `{"path": "..."}` ile dosya veya klasörü siler |

Komut satırından yükleme örneği:

```bash
curl -X POST --data-binary @rapor.pdf "http://localhost:8080/api/upload?path=&name=rapor.pdf"
```

Şifre ayarlıysa `-u kullanici:sifre` ekleyin.

## Bilinen sınırlamalar

- Klasör yükleme desteklenmez, yalnızca dosyalar yüklenebilir.
- HTTPS ve kullanıcı bazlı yetkilendirme yoktur. Tek bir ortak kullanıcı adı/şifre vardır.
- Silme işlemi kalıcıdır (geri dönüşüm kutusuna gitmez).
- OneDrive içindeki bir klasörü paylaşıyorsanız, büyük yüklemeler sırasında OneDrive senkronizasyonu yavaşlayabilir. Gerekirse OneDrive dışında bir klasör seçin.

## Sorun giderme

| Sorun | Çözüm |
|---|---|
| Başka cihazdan bağlanılamıyor | Güvenlik duvarında Python için özel ağ iznini kontrol edin, iki cihazın aynı ağda olduğundan emin olun |
| Seçim penceresi açılmıyor | `tkinter` yoksa seçim konsolda yapılır. Konsoldaki yönergeleri izleyin |
| Port kullanımda | Program otomatik olarak sonraki boş portu seçer, konsoldaki adrese bakın |
| Yüklenen dosya adı değişti | Aynı isimli dosya vardı. Ad sonuna `(1)` eklenir |
