# afi Bilgi Adası v21.1

2. sınıf öğrencileri için öğrenme oyunu: Türkçe, Matematik, Hayat Bilgisi, İngilizce ve Akıl-Zekâ.

## İki çalışma biçimi

| Nasıl açıldı | Kayıt nerede |
|---|---|
| GitHub sitesinden, sınıf koduyla | Senin Firebase hesabında. Öğrenci her bilgisayarda kaldığı yerden sürer |
| GitHub sitesinden, "Kodum yok" ile | Yalnızca o bilgisayarda |
| `index.html` dosyasına çift tıklayarak | Yalnızca o bilgisayarda (v20'deki gibi, internet gerekmez) |

## Dosyalar

- `index.html`: oyunun tamamı.
- `firebase_ayar.js`: senin iki Firebase bilgin. Boşsa oyun Firebase'siz çalışır.
- `firebase_kurallari.json`: Firebase'e yapıştırılacak güvenlik kuralları. Siteye yüklenmesi gerekmez.
- `FIREBASE_KURULUM.md`: adım adım kurulum.

**v21'den v21.1'e geçiş:** siteye yalnızca `index.html` dosyasını yükle, 2 dakika bekle, bilgisayarlarda Ctrl+F5'e bas. Firebase'de ve `firebase_ayar.js` dosyasında değişiklik yok. Öğrencilerin ilerlemesi korunur.

**v21'e geri dönme:** v21.1 bilgisayardaki kayıtları yeni düzende saklar, v21 bunları göremez. Buluttaki kayıtlar iki sürümde de görünür.

## Eski kayıtları taşıma

v20'de Öğretmen > Yedek indir. Sitede sınıfı aç > Yedek yükle > Birleştir.

## Ses

Oyun önce bilgisayarın kendi sesini kullanır; internetten gelen ses yavaş ağda geç kalır. Türkçe ses yoksa Windows'ta ekle: **Ayarlar > Zaman ve dil > Konuşma > Ses ekle > Türkçe** (Microsoft Tolga). İnternet gerekir, kurum bilgisayarında yönetici izni isteyebilir. Sonra tarayıcıyı kapatıp aç.

Ses hiç yoksa oyun yine oynanır: dinleme soruları sorulmaz ya da kelime yazıyla gösterilir.

## Hâlâ geç kalıyorsa

1. Giriş ekranının altında **v21.1** yazmalı. v21 yazıyorsa Ctrl+F5.
2. Geç gelen ses mi, ekrandaki cevap mı, giriş mi? Hangisi olduğunu not al.
3. Sesi 🔇 ile kapatıp dene. Düzeliyorsa neden ses, yukarıdaki Türkçe sesi ekle.
4. Site adresinin sonuna `#kurulum` ekle; satırların yeşil olması saniyeler sürüyorsa neden ağ.

## Bilmen gerekenler

- İnternet kesilirse oyun durmaz; ilerleme o bilgisayarda bekler, bağlantı gelince gönderilir.
- Öğrenci şifresi `123` ile başlar. Sınıf kodunu ve adı bilen biri `123` olarak kalan hesaba girebilir; öğrencilere şifre değiştirt.
- Sınıf kodunu bilen herkes takma adları, avatarları ve puanları görür. Kodu herkese açık yerde paylaşma.
- Kayıtlar Google'ın Belçika'daki sunucusunda durur. **Gerçek ad-soyad yazdırma**, takma ad kullandır. Öğrenci bilgisi yurt dışında tutulacağı için kurumundan önceden onay al.
- Puanlar öğrencinin bilgisayarında hesaplanır; teknik bilen biri kendi puanını değiştirebilir. Not vermek için kullanma.
- Ayda bir sınıf yedeği indir.
- Sorular derste kullanılmadan önce bir sınıf öğretmenince okunmalıdır.

## Kaynak ve izin

- Temel alınan proje: https://github.com/aydinzeren/bilgiadasi (25 Aralık 2026 tarihli son hâli). Depoda lisans yok; yayımlamadan önce depo sahibinden yazılı izin al.
- Matematik sınırları MEB 2. sınıf öğretim programına göre ayarlandı. MEB kitaplarından metin veya soru kopyalanmadı.
- Bu bir eğitim projesidir. MEB'in resmî uygulaması değildir, MEB onayı yoktur.
