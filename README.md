# Bilgi Adası v24

2, 3 ve 4. sınıflar için öğrenme oyunu. Her sınıf kendi derslerini görür.

| Sınıf | Dersler |
|---|---|
| 2. sınıf | Türkçe, Matematik, Hayat Bilgisi, İngilizce |
| 3. sınıf | Türkçe, Matematik, Hayat Bilgisi, Fen Bilimleri, İngilizce |
| 4. sınıf | Türkçe, Matematik, Fen Bilimleri, Sosyal Bilgiler, İngilizce, İnsan Hakları, Trafik Güvenliği |
| Hepsi | Akıl, Zeka ve Algoritma |

| Kim | Adres |
|---|---|
| Öğrenci | https://aydinincekara.github.io/afibilgiadasi/ |
| Öğretmen | https://aydinincekara.github.io/afibilgiadasi/#ogretmen |
| Bağlantı denetimi | https://aydinincekara.github.io/afibilgiadasi/#kurulum |

## İlk ders

1. Öğretmen adresini aç, giriş yap.
2. **➕ Yeni sınıf aç** bölümüne sınıfın adını yaz (örnek: 3-A) ve kaçıncı sınıf olduğunu seç. Sınıf kodu kendiliğinden çıkar (örnek: KTB 482).
3. **📺 Tahtada göster**'e bas. Öğrenciler siteyi açıp kodu yazar ya da karekodu okutur.
4. Öğrenciler listeye iki yoldan girer:
   - **Kendileri kaydolur:** ➕ İlk kez oynuyorum > takma ad > 4 rakamlı şifre.
   - **Sen eklersin:** Öğrenciler > ➕ Öğrenci ekle, her satıra bir ad. Öğrenci yalnız adına dokunur ve şifresini seçer. Küçük sınıflarda en kolayı budur.
5. Herkes listeye girince **Sınıf kodu > 🔒 Yeni kaydı kapat**.

## Kaçıncı sınıf?

| Durum | Öğrencinin gördüğü |
|---|---|
| 2, 3 ya da 4 seçtin | O sınıfın dersleri. Öğrenci ana ekrandan öteki sınıfların derslerine de bakabilir; yeniden girince kendi sınıfı açılır |
| **Karışık** seçtin | Öğrenciye bir kez "Kaçıncı sınıftasın?" diye sorulur |
| Eskiden açılmış sınıf | Adı 3-A gibiyse sınıf adından anlaşılır. Adından anlaşılmıyorsa sen seçene kadar öğrenciye sorulur |

Sonradan değiştirmek için: sınıfı aç > **⚙️ Ayarlar > 🎓 Kaçıncı sınıf?** İlerleme silinmez.

## Sonraki dersler

Bilgisayar sınıfı hatırlar. Öğrenci adına dokunur, şifresini girer. Bilgisayarı başka sınıf kullanacaksa üstteki sınıf adına (**değiştir**) dokunup kendi sınıfını seçer.

## Sık gerekenler

| Durum | Yapılacak |
|---|---|
| Öğrenci şifresini unuttu | Öğrenciler > adına dokun > 🔑 Şifresini 123 yap. Öğrenci 123 ile girer, yeni şifre seçer |
| Bilgisayarı başka öğrenci kullanacak | Oyunda 🚪 Çıkış |
| Senin bilgisayarını öğrenci kullanacak | Önce panelde 🚪 Çıkış. Çıkmazsan aynı sekmede panel açık kalır |
| Öğrencinin gördüğü ekrana bakmak istiyorum | Öğrenciler > 🎒 Öğrenci ekranı (yeni sekmede açılır) |
| Öğretmen şifremi unuttum ya da değiştireceğim | Öğretmen giriş ekranı > e-postanı yaz > Şifremi unuttum ya da değiştireceğim |
| Sayfa yenilendi (F5) | Aynı sekmede yarım saat içinde şifre sorulmaz, öğrenci kaldığı konuya döner |

## Rapor

| Ne | Nerede |
|---|---|
| Sınıfın raporu | Sınıfı aç > 📊 Rapor |
| Bir öğrencinin raporu | Raporda ada dokun ya da Öğrenciler > ad > 📊 Ayrıntılı rapor |
| Kâğıda ya da PDF'ye alma, Excel | Raporda 🖨️ Yazdır, ⬇️ Tabloyu indir (Excel) |

- Karışık grupta her sınıf düzeyinin tablosu ayrıdır.
- Başarı yüzdesi, öğrencinin **ilk denemede** doğru yaptığı soruların oranıdır. v22 ile birikmeye başladı.
- Zorlanılan soru türü, yeterince soru çözülünce görünür. Az soruyla çıkan yüzdeye bakıp karar verme.
- Rapor not vermek için değil, hangi konuyu tekrar edeceğini görmek içindir.

## Yeni sürüm yükleme

1. GitHub deposunda **Add file > Upload files** ile `index.html` dosyasını yükle, **Commit changes**'e bas.
2. 2 dakika bekle. Her bilgisayarda siteyi açıp bir kez **Ctrl+F5**'e bas. Giriş ekranının altında sürüm numarası yazar.

Geçilen seviyeler, elmaslar ve şifreler korunur. Geri dönmek için önceki sürümün `index.html` dosyasını yükle.

## Üç çalışma biçimi

| Nasıl açıldı | Kayıt nerede |
|---|---|
| Siteden, sınıf koduyla | Senin Firebase hesabında. Öğrenci her bilgisayarda kaldığı yerden sürer |
| Siteden, "Kodum yok" ile | Yalnızca o bilgisayarda |
| `index.html` dosyasına çift tıklayarak | Yalnızca o bilgisayarda, internet gerekmez |

## Dosyalar

- `index.html`: oyunun tamamı.
- `firebase_ayar.js`: senin iki Firebase bilgin. Boşsa oyun Firebase'siz çalışır.
- `firebase_kurallari.json`: Firebase'e yapıştırılan güvenlik kuralları.
- `FIREBASE_KURULUM.md`: adım adım kurulum.
- `MEB_KAPSAM.md`: hangi MEB öğrenme çıktısı oyunda nerede, ne eksik.
- `DEGISIKLIKLER.md`: sürümlerde ne değişti.

## Ses

Türkçe ses yoksa Windows'ta ekle: **Ayarlar > Zaman ve dil > Konuşma > Ses ekle > Türkçe** (Microsoft Tolga). İnternet gerekir, kurum bilgisayarında yönetici izni isteyebilir. Sonra tarayıcıyı kapatıp aç.

Türkçe ses olunca **Dinlediğini anlama** soruları da çıkar. Ses hiç yoksa oyun yine oynanır: dinleme soruları sorulmaz ya da metin yazıyla gösterilir.

## Geç kalıyorsa

1. Giriş ekranının altında **v24** yazmalı. Yazmıyorsa Ctrl+F5.
2. Oyunda 🔊 **Ses** düğmesiyle sesi kapatıp dene. Düzeliyorsa neden ses, yukarıdaki Türkçe sesi ekle.
3. Bağlantı denetimini aç; satırların yeşil olması saniyeler sürüyorsa neden ağ.

## Bilmen gerekenler

- İnternet kesilirse oyun durmaz; ilerleme o bilgisayarda bekler, bağlantı gelince gönderilir.
- **Öğretmen şifreni kimseye gönderme, dosyalara yazma.** Site herkese açık; dosyaya yazılan şifreyi herkes görür.
- Şifresi 123 olarak kalan öğrencinin hesabına, sınıf kodunu ve adını bilen biri girebilir. Oyun bu yüzden yeni şifre seçtirir.
- Sınıf kodunu bilen herkes takma adları, resimleri ve puanları görür. Kodu herkese açık yerde paylaşma. Raporu yalnızca öğretmen görür.
- Kayıtlar Google'ın Belçika'daki sunucusunda durur. **Gerçek ad-soyad yazdırma**, takma ad kullandır. Öğrenci bilgisi yurt dışında tutulacağı için kurumundan önceden onay al.
- Puanlar öğrencinin bilgisayarında hesaplanır; teknik bilen biri kendi puanını değiştirebilir.
- Ayda bir sınıf yedeği indir: Ayarlar > ⬇️ Yedek indir.
- **Sorular yapay zekâ yardımıyla yazıldı ve programla denetlendi; henüz bir öğretmen okumadı.** Derste kullanmadan önce bir sınıf öğretmeni, İngilizceyi de bir İngilizce öğretmeni okumalıdır.
- Din Kültürü ve Ahlak Bilgisi eklenmedi: soruları alan öğretmeni yazmalı, dersten muaf öğrenciler de var.

## Kaynak ve izin

Hazırlayan: Aydın İncekara

| Parça | Kaynak | İzin |
|---|---|---|
| Oyunun ilk hâli | https://github.com/aydinzeren/bilgiadasi (25 Aralık 2026 tarihli son hâli) | Depoda lisans yok. Yayımlamak için depo sahibinden yazılı izin al |
| Konular, sıra, sayı sınırları, İngilizce sözcükler | MEB 2, 3 ve 4. sınıf öğretim programları, 2. sınıf ders kitapları (ayrıntı: `MEB_KAPSAM.md`) | MEB kitaplarından metin veya soru kopyalanmadı |
| Sonradan eklenen sorular, metinler, çizimler, karekod | Bu proje için yazıldı ve kodla çizildi | Hazır görsel, ses, yazı tipi ya da kod kütüphanesi yok |
| Emojiler, yazı tipi, seslendirme | Öğrencinin bilgisayarında ne varsa o kullanılır | Dosyalara eklenmedi |
| Bulut kaydı | Google Firebase, ücretsiz Spark planı | Kendi hesabın, Google'ın hizmet şartları |

- Bu bir eğitim projesidir. MEB'in resmî uygulaması değildir, MEB onayı yoktur.
- Değiştirilmiş sürümler "afi" adı ve bu projedeki afi çizimleriyle dağıtılamaz.

---

afi, bu eğitim projelerinin ve maskot robotunun adıdır. Bu proje ücretsiz bir eğitim çalışmasıdır, ticari amaç taşımaz. Benzer adlı firma ve markalarla bağlantısı yoktur.
