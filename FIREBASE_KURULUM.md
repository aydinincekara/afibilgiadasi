# Firebase kurulumu, adım adım

Yaklaşık 9 kısa adım. Kredi kartı istenmez, yönetici izni ve program kurulumu gerekmez, hepsi tarayıcıda yapılır.
Firebase ekranı İngilizce olabilir; düğme adlarını o yüzden İngilizce yazdım. Google düğmelerin yerini zaman zaman değiştirir, adı ara.

**Firebase nedir?** Google'ın internetteki kayıt defteri. Oyun öğrencinin ilerlemesini oraya yazar, öğrenci başka bilgisayarda da kaldığı yerden sürer.

## 1. Proje aç
1. https://console.firebase.google.com adresine Google hesabınla gir.
2. Yeni proje oluştur düğmesine bas, ad: `afi-bilgi-adasi`.
3. Google Analytics sorarsa kapat (gerekmiyor). **Create project**'e bas.
4. Planın **Spark** (ücretsiz) kalsın. Blaze'e geçme.

## 2. Veritabanını aç
1. Sol menü: **Databases & Storage > Realtime Database**. (Firestore değil, **Realtime Database**.)
2. **Create Database**'e bas.
3. Konum: **Belgium (europe-west1)**. Sonradan değiştirilemez.
4. **Locked mode** seç, bitir.

## 3. Giriş türlerini aç
1. Sol menü: **Security > Authentication**. İlk kez açılıyorsa **Get started**'a bas.
2. **Sign-in method** sekmesinde şu ikisini aç (Enable) ve kaydet:
   - **Email/Password**: öğretmen girişi için. (Altındaki "Email link" kapalı kalsın.)
   - **Anonymous**: öğrenci bilgisayarları için. Öğrenciden e-posta istenmez.

## 4. Öğretmen hesabını ekle
1. Aynı yerde **Users** sekmesi > **Add user**.
2. E-postanı ve güçlü bir şifre yaz (en az 10 karakter). Bu şifreyi kimseye gönderme, hiçbir dosyaya yazma.

## 5. Güvenlik kurallarını yapıştır
**Kural nedir?** Kimin neyi okuyup yazabileceğini Firebase'e söyleyen metin. Öğrenci yalnız kendi kaydına, öğretmen bütün sınıflara erişir.
1. Paketteki `firebase_kurallari.json` dosyasına sağ tıkla > Birlikte aç > Not Defteri.
2. Ctrl+A, Ctrl+C ile hepsini kopyala.
3. Firebase: **Realtime Database > Rules** sekmesi. İçindekilerin hepsini sil, Ctrl+V ile yapıştır, **Publish**'e bas.

## 6. İki bilgiyi al
1. Dişli simgesi > **Project settings > General**. En altta **Your apps** bölümünde **Web** (`</>`) simgesine bas.
2. Ad: `bilgi-adasi`. "Firebase Hosting" kutusunu işaretleme. **Register app**'e bas.
3. Ekranda çıkan `firebaseConfig` içinden iki satır gerekli:
   - `apiKey`: `AIza` ile başlar.
   - `databaseURL`: `https://` ile başlar, `firebasedatabase.app` ile biter. Listede yoksa Realtime Database > Data sekmesinin üstünde yazar.
4. `firebase_ayar.js` dosyasını Not Defteri ile aç, iki tırnak arasına yapıştır, kaydet.

Bu iki bilgi gizli değildir; korumayı 5. adımdaki kurallar yapar. GitHub "API key bulundu" diye e-posta atarsa bu yüzden endişelenme.
**Asla paylaşma:** öğretmen şifren ve "service account / private key" dosyası.

## 7. GitHub'a yükle
1. Deponu aç: **Add file > Upload files**. `index.html` ve `firebase_ayar.js` dosyalarını birlikte sürükle, **Commit changes**'e bas.
2. **Settings > Pages**: Source "Deploy from a branch", Branch `main`, klasör `/ (root)`, **Save**.
3. 1-2 dakika sonra sitenin adresi aynı sayfada çıkar.
4. Sitenin adresinin sonuna `#kurulum` ekleyip aç. Denetim ekranı eksik adımı söyler; hepsi yeşil olmalı.

## 8. Kendini öğretmen listesine ekle
1. Sitede sağ üstteki **👩‍🏫 Öğretmen** düğmesi > 4. adımdaki e-posta ve şifreyle gir.
2. Ekranda uzun bir kod çıkar, **📋 Kodu kopyala**'ya bas.
3. Firebase: **Realtime Database > Data**. En üst satırın yanındaki **+** > anahtara `ogretmenler` yaz.
4. O satırın yanındaki **+** > anahtara kodu yapıştır, değere `true` yaz, **Add**.
5. Siteye dön, **🔄 Ekledim, tekrar dene**'ye bas.

Başka öğretmen eklemek için 4. ve 8. adımı onun için tekrarla. Eklediğin öğretmen bütün sınıfları görür.

## 9. Sınıf aç, kodu dağıt
1. Sınıf adını yaz, kaçıncı sınıf olduğunu seç, **Sınıfı aç**. Kod çıkar (örnek: KTB 482).
2. **📺 Tahtada göster** ya da **🔗 Öğrenci bağlantısını kopyala** ile öğrencilere ver. Adları sen yazmak istersen: **Öğrenciler > ➕ Öğrenci ekle**.
3. Herkes listeye girince **Sınıf kodu > 🔒 Yeni kaydı kapat**.

## Sorun çıkarsa

| Belirti | Çözüm |
|---|---|
| Ne yapacağını bilmiyorsan | Site adresinin sonuna `#kurulum` ekle; kırmızı satır hangi adıma döneceğini yazar |
| Evde çalışıyor, kurumda çalışmıyor | Kurum ağı engelliyor olabilir. Bilgi işlemden şu adreslere izin iste: `*.firebasedatabase.app`, `identitytoolkit.googleapis.com`, `securetoken.googleapis.com` |
| Yeni dosya yükledim, site eski | 2 dakika bekle, Ctrl+F5. Giriş ekranının altında sürüm numarası yazar |
| Cevaplar ya da ses geç geliyor | README'deki "Geç kalıyorsa" bölümü |
| Öğretmen şifresini unuttum ya da değiştireceğim | Sitede öğretmen giriş ekranı > e-postanı yaz > **Şifremi unuttum ya da değiştireceğim**. E-postana gelen bağlantıdan yeni şifreni belirle |
| Öğrenci şifresini unuttu | Öğrenciler > adına dokun > **🔑 Şifresini 123 yap** |
