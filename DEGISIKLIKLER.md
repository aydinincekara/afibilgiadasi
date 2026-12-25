# Sürüm 21.1 değişiklikleri (hız, kararlılık, doğruluk)

| Dosya | Durum |
|---|---|
| `index.html` | Değişti |
| `README.md`, `DEGISIKLIKLER.md`, `FIREBASE_KURULUM.md` | Güncellendi |
| `firebase_ayar.js`, `firebase_kurallari.json` | Aynı |

## Geç kalmanın nedenleri

- **Ses:** övgü ve okuma, internetten gelen sesi tercih ediyordu; yavaş ağda geç başlıyor, bazen sonraki soruda duyuluyordu. Artık önce bilgisayarın kendi sesi kullanılıyor, 0,9 saniyede başlamayan övgü söylenmiyor, Devam'a basınca eski ses susuyor.
- **Kayıt:** her kayıtta bilgisayardaki bütün öğrenciler yeniden yazılıyordu. Artık yalnız oynayan öğrenci yazılıyor.
- **Firebase:** her yazmadan önce tarayıcı bir de izin sorusu gönderiyordu. Artık tek istek gidiyor.
- **Giriş:** önceki öğrencinin kaydı giderken yeni öğrenci onu bekliyordu. Artık beklemiyor.
- **Robot:** adım başına 0,32 saniye bekletiyordu. Artık yolun tamamı en çok 1,5 saniye kadar.

Ölçüm (yavaşlatılmış işlemci ve 0,4 saniye gecikmeli ağ benzetimiyle; gerçek sınıfta sayılar farklı olur):

| Durum | v21 | v21.1 |
|---|---|---|
| Cevaba basınca sonucun görünmesi | 0,07 sn | 0,02 sn |
| Seviye bitişi (bilgisayarda 12 öğrenci kayıtlı) | 0,19 sn | 0,03 sn |
| Yeni oyuncu açma | 1,7 sn | 0,9 sn |
| Giriş | 1,3 sn | 0,9 sn |
| Seviye sonunda buluta ulaşma | 2,4 sn | 0,7 sn |
| Önceki öğrencinin kaydı takılıyken giriş | 11,6 sn | 1,3 sn |

## Kararlılık

- Dizüstü ekranında Devam'a çift tıklayınca, görülmeyen sonraki soru cevaplanmış sayılıyordu.
- Aynı soru iki kez sayılabiliyordu.
- Kelime Kartları'nda tur biterken başka ekrana geçen öğrenci eşleştirmeye geri çekiliyordu.
- Sınıf listesi ilk denemede gelmezse boş kalıyordu; artık kendiliğinden yeniden deniyor.
- Büyük kayıtlar yavaş hatta 9 saniyede yarıda kesiliyordu; süre artık kaydın boyutuna göre uzuyor ve kayıtlar küçüldü.
- Çok nadir bir durumda (yanıt kaybolur, araya başka bilgisayar girer) elmas iki kez sayılabiliyordu.
- Seviye sonunda "Kaydediliyor / Kaydedildi" yazısı görünüyor.
- Hafıza sorularına "Hazırım, soruyu göster" düğmesi eklendi; süreyi beklemek zorunlu değil.
- Eşleştirmede iki yandan da başlanabiliyor, yanlış eşleşme kırmızı görünüyor.

## Soru ve cevap düzeltmeleri

- **İki doğru cevabı olan sorular:** "Öğrencilere destek olur" hem öğretmene hem rehber öğretmene uyuyordu; bunun gibi çakışan 20 kavram artık aynı soruda çıkmıyor. "Resme uygun sözcük" sorularında resmi birbirine benzeyenler (hand-finger, ship-boat, rain-storm gibi) ayrıldı. Kelime Kartları'nda da aynı ayrım yapıldı.
- **Resimden bilinemeyen sözcükler** (tall, kind, office gibi) resim sorusundan çıkarıldı.
- **Türkçe:** "tatlı-tuzlu" yerine "tatlı-acı", "resim=çizim" yerine "sözcük=kelime", "bayram=şenlik" yerine "konuk=misafir" gibi tartışmalı 9 çift değişti. "Bir çocuk yolda düşüp canı yandı" gibi bozuk cümleler düzeltildi. Üç cümlenin doğru olan diğer dizilişi de kabul ediliyor.
- **Hayat Bilgisi:** karşıya geçerken "önce sola, sonra sağa, tekrar sola". Bayrak töreni sırası, istek listesindeki ayakkabı, arı/kedi/kuş "bacağı", göçmen kuşlar düzeltildi. Yaşlı birine yol tarifinde çocuk yanındaki büyüğüyle yardım ediyor.
- **İngilizce:** "Good night, teacher!" ve "It is snowy. I am happy." gibi başka şıkkı da doğru olabilen boşluk doldurmalar değişti. Electric: Elektrikli, Quiz: Kısa sınav, Head: Baş, Cock yerine Rooster.
- **Matematik:** "33 sayısındaki 3" gibi iki basamağı aynı olan sayılar basamak sorusunda çıkmıyor. "Önce gelir" sorusu "bir önceki sayı" oldu. Çarpma resmindeki gruplar çerçeveli.
- **Okuma:** 23 + 9 = ▢ artık "23 artı 9 kaç eder" diye okunuyor.

# Sürüm 21 değişiklikleri (Firebase)

| Dosya | Durum |
|---|---|
| `index.html` | Değişti |
| `firebase_ayar.js` | Yeni |
| `firebase_kurallari.json` | Yeni |
| `FIREBASE_KURULUM.md` | Yeni |
| `README.md`, `DEGISIKLIKLER.md` | Güncellendi |

- Site üzerinden açılınca kayıtlar Firebase'de tutuluyor; öğrenci farklı bilgisayarlarda kaldığı yerden sürüyor.
- Sınıflar ve 6 haneli sınıf kodları geldi. Kodu bilmeyen, sınıfı ve öğrencileri göremiyor.
- Öğretmen girişi Firebase hesabıyla yapılıyor. Sınıf açma, kodu tahtada gösterme, yeni kaydı kapatma, şifre sıfırlama, silme, yedek alma ve yükleme eklendi.
- Güvenlik kuralları: öğrenci yalnız kendi kaydını okuyup yazabiliyor, şifreleri kimse göremiyor.
- İki bilgisayarda aynı anda oynanırsa ilerlemeler birleşiyor, elmas iki kez sayılmıyor.
- İnternet kesilince oyun sürüyor, bağlantı gelince kayıt gönderiliyor.
- `#kurulum` ekranı eksik kurulum adımını söylüyor.
- Dosyaya çift tıklayarak açma v20'deki gibi çalışıyor.
- Sorularda değişiklik yok. MEB sırası ve yeni içerik v22'ye kaldı.

# Sürüm 20 değişiklikleri

## Değişen dosyalar

| Dosya | Durum |
|---|---|
| `index.html` | Değişti (oyunun tamamı bu dosyada) |
| `README.md` | Yeniden yazıldı |
| `DEGISIKLIKLER.md` | Yeni |

Pakete konmayanlar: `index_19.html` (`index.html` ile birebir aynıydı), `kelime_kartlari.js` ve `kelime_verisi.json` (oyun bunları hiç okumuyordu; kelimeler `index.html` içinde).

## Kayıt ve güvenlik

- Firebase bağlantısı kaldırıldı. Oyun dışarıya hiçbir istek göndermiyor.
- Kayıt cihazda tutuluyor; yedek indirme, yedek yükleme ve birleştirme eklendi.
- Öğrenci şifreleri açık yazı olarak saklanmıyor. Öğretmen şifresi koddan çıkarıldı, ilk girişte belirleniyor.
- Öğretmen paneli konsoldan şifresiz açılamıyor. 5 yanlış denemede 30 saniye bekletiyor.
- Hazır oyuncu adları (Aybüke, Akif, İkra) çıkarıldı. Yalnızca Misafir var.
- Yedekten gelen veriler temizleniyor; içine kod gizlenmiş dosya zarar veremiyor.
- Tarayıcı deposu dolarsa ilerleme korunuyor, yalnızca eski tekrar soruları siliniyor.

## Geçilemeyen temalar

- Şifreleme, Sudoku ve Hafıza temalarında yalnızca 2-3 soru çıkıyordu, geçmek için 7 doğru gerekiyordu. 29 yeni soru türü eklendi; her seviyede 10 soru var.
- Yanlış yapılan robot sorusu tekrar geldiğinde oyunu kilitliyordu, düzeltildi.
- Bir soru çizilemezse oyun durmuyor, o soruyu atlıyor.

## Yanlış cevap anahtarı veya bilinemeyen sorular

- Terazi: aşağı inen (ağır) taraf hafif sayılıyordu.
- Sağdan görünüş: cevap aynadaki gibi tersti. Resme ÖN ve SAĞ yazıları eklendi.
- Küp sayma ve görünüş soruları: arkada tamamen gizli sütunlar yüzünden doğru sayı resimden bilinemiyordu. Böyle yapılar artık çıkmıyor.
- Eksik parça: beş sorudan birinde doğru parça döndürerek yerine oturmuyordu.
- Simetri çizgisi: üç şekil varken dördüncü şık (D) çıkıyordu.
- Yıldız sayma: robotun üstündeki ★ işareti sayımı karıştırıyordu.
- Sıralama bulmacaları: çözmek için gereken ipuçları ekranda yoktu.
- İşlem eşleştirme: iki işlemin sonucu aynı çıkabiliyordu.
- Dört haneli şifre cevabı tuş takımına sığmıyordu.
- Cümle kurma: Türkçede doğru olan diğer dizilişler de kabul ediliyor.

## Matematik sınırları (MEB 2. sınıf)

- Ritmik sayma: 2'şer 20'ye, 3'er 30'a, 4'er 40'a, 5'er ve 10'ar 100'e kadar.
- Bölme: bölünen en çok 20, bölen 2-5. Önceden 72'ye ve 9'a kadar çıkıyordu.
- Çarpma problemleri: bir çarpan en çok 5, diğeri en çok 10.
- Sıvı ölçme litre yerine bardakla soruluyor.

## Yazım ve içerik

- Apricot: Şeftali değil Kayısı. Wagoon: Wagon. Okey: Okay. Afedersiniz: Affedersiniz. Kağıt: Kâğıt. Boy/Girl: Erkek çocuk/Kız çocuk.
- KEDI, SUT, GUL: KEDİ, SÜT, GÜL. "Can'nin", "Muz de" gibi yanlış ekler düzeltildi.
- "Turkey" yerine "Türkiye", "Mr. Ali" yerine "Mr. Kaya".
- Ekmek, süt ve simit fiyatları güncellendi.
- Yangında adım sırası: önce güvenli yere gidilir, büyüklere haber verilir, 112 aranır.

## Görünüm

- Harfli şıklar A-B-C-D sırasıyla geliyor.
- Blok çıkarmada üst üste binen yazılar ayrıldı.
- Ad "afi Bilgi Adası" oldu, en alta küçük eğitim projesi notu eklendi.

## v20 yazıldığında sonraki sürüme kalanlar

- Matematik temalarını MEB ders kitabı sırasına almak.
- İngilizce temalarını ve kelimelerini MEB sırasına uydurmak.
- MEB temalarına göre yeni, özgün sorular.
- Öğretmen için öğrenci raporu.
