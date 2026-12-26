# Sürüm 24 değişiklikleri (3 ve 4. sınıf soruları, ad kuralları)

| Dosya | Durum |
|---|---|
| `index.html` | Değişti |
| `README.md`, `MEB_KAPSAM.md`, `DEGISIKLIKLER.md` | Güncellendi |
| `FIREBASE_KURULUM.md` | 9. adıma sınıf düzeyi eklendi |
| `firebase_ayar.js` | Yalnız ilk satırdaki açıklama; ayarlar aynı |
| `firebase_kurallari.json` | Aynı. Firebase'de yapılacak bir şey yok |

Seviyeler, elmaslar ve şifreler korunur. 2. sınıfın konuları ve seviyeleri aynı kaldı.

## Yeni dersler

- **3. sınıf:** Türkçe, Matematik, Hayat Bilgisi, Fen Bilimleri, İngilizce (34 konu, 340 seviye).
- **4. sınıf:** Türkçe, Matematik, Fen Bilimleri, Sosyal Bilgiler, İngilizce, İnsan Hakları, Trafik Güvenliği (46 konu, 460 seviye).
- Her konunun konu kartı ve öğretmen için MEB kodu var. Hangi konu MEB'de nereye denk geliyor, ne eksik: `MEB_KAPSAM.md`.
- 3. sınıf Maarif Modeli'ne, 4. sınıf 2026-2027'de hâlâ kullanılan önceki programa göre yazıldı.

## Kaçıncı sınıf?

- Öğretmen sınıf açarken 2, 3, 4 ya da Karışık seçer. Sonradan Ayarlar'dan değiştirir.
- Öğrenci kendi sınıfının derslerini görür. Karışık grupta ve kodsuz oyunda bir kez sorulur.
- Eskiden kaydolan öğrenciye, sınıfın düzeyi belli değilse bir kez sorulur. 2. sınıf derslerindeki ilerlemesi durur.
- Rapor, liste ve Excel tablosu düzeye göre ayrılır. Karışık grupta her düzeyin tablosu ayrıdır.

## Ad kuralları

- Başlıklarda projenin kendi adı önde: **Bilgi Adası**, yanında küçük "afi".
- Standart afi notu ve hazırlayan bilgisi giriş ve ana ekranın en altında, küçük yazıyla ve ayrı satırlarda.
- İndirilen yedek ve rapor dosyalarının adı artık `bilgi_adasi_…` ile başlar. Eski yedekler de yüklenir.
- Site adresi, Firebase proje adı ve kayıt anahtarları değişmedi; paylaşılmış bağlantılar ve karekodlar çalışır.
- "BİLSEM tarzı" ifadesi kaldırıldı, bir kurumun onayı varmış gibi görünmesin diye.

## Düzeltilen hatalar

- Seviye geçilemeyince "en az 7 doğru" yerine `${esik} doğru` yazıyordu.
- Bir eş anlam sorusunda aynı yanlış şık iki kez çıkabiliyordu.
- Dar telefonda (320 piksel) bazı tablo ve resimler ekrandan taşıyordu.
- Eski Windows'ta görünmeyen birkaç emoji değiştirildi. Pusula resminde yazı ibreye değiyordu.

## Denetim

- Matematikte 156.780 soru üretildi, işlem soruları ayrıca yeniden hesaplandı. Öteki derslerde 80.040 soru iki doğru şık, tekrar eden şık ve boş metin için tarandı. Hata çıkmadı.
- Öğretmen ve öğrenci akışı sahte Firebase ile 155 maddede, oturum ve menüler 79, raporlar 46, cihazdaki oyun 44 maddede denendi; hepsi geçti.
- v20, v21, v21.1, v22.1 ve v23 kayıtları kayıpsız geçti. Bir bilgisayarda eski, birinde yeni sürüm açıkken de ilerleme kaybolmadı.
- 15 öğrencinin aynı anda kaydı, kopan internet, rastgele tıklama ve 58 güvenlik kuralı denemesi yeniden geçti.
- Her konudaki bütün soru türleri telefon (320 ve 390 piksel) ve bilgisayar boyunda ölçüldü; taşma yok. Safari'nin motorunda (WebKit) da denendi.
- **Denenmedi:** gerçek iPhone, gerçek sınıf bilgisayarı, gerçek seslendirme, Firefox ve kurum ağı. Soruları henüz bir öğretmen okumadı.

# Sürüm 23 değişiklikleri (sade menüler, sınıf koduyla kolay giriş)

| Dosya | Durum |
|---|---|
| `index.html` | Değişti |
| `README.md`, `FIREBASE_KURULUM.md`, `DEGISIKLIKLER.md` | Güncellendi |
| `MEB_KAPSAM.md` | Yalnız başlık |
| `firebase_ayar.js`, `firebase_kurallari.json` | Aynı |

Soru bankası, kelime kartları ve kayıt biçimi değişmedi. Seviyeler, elmaslar ve şifreler korunur.

## Öğrenci

- **Giriş üç adım:** sınıf, ad, şifre. Hangi adımda olunduğu üstte yazar.
- **Sınıf kodu** altı kutuya yazılır, dolunca sınıf kendiliğinden açılır. Bilgisayar açtığı sınıfları hatırlar; sonraki derste kod gerekmez.
- **Bütün sınıf tek listede.** Öğrenci adına dokunur. Kalabalık sınıfta arama kutusu çıkar.
- **Kayıt:** takma ad (🎲 kendisi bulur) ve resim, sonra 4 rakamlı şifre. En sonda "defterine yaz" kartı çıkar.
- **Rakam tuşları** ekranda. Fareyle, dokunarak ya da klavyeden girilir. Eski harfli şifreler de geçerli.
- **Aynı menü her yerde:** Dersler, Profilim, Sıralama, Ses, Çıkış.
- **▶️ Devam et:** ana ekranda kaldığı seviyeyi açar. Seviye sonunda sonraki seviye ya da sonraki konu düğmesi çıkar.
- **Konu ekranı:** 1 konunu seç, 2 seviyeni seç. MEB kodları konu kartının altına alındı.
- **Sayfa yenilenince şifre sorulmaz**, öğrenci kaldığı konuya döner. Çıkış yapılınca, sekme kapanınca ya da yarım saat boş kalınca sorulur.
- **Tarayıcının ve telefonun geri tuşu** siteden çıkarmaz, bir önceki ekrana döner.

## Öğretmen

- **Sınıflarım** ekranı: her sınıfın kodu, öğrenci sayısı ve düğmeleri.
- **Dört sekme:** Öğrenciler, Rapor, Sınıf kodu, Ayarlar. Yedek, puan sıfırlama ve sınıf silme Ayarlar'da.
- **➕ Öğrenci ekle:** adları öğretmen yazar, öğrenci yalnız adına dokunup şifresini seçer.
- **📺 Tahtada göster:** site adresi, kod ve karekod büyük yazılır.
- **🎒 Öğrenci ekranı** yeni sekmede açılır; öğretmen oturumu öğrenciye geçmez.
- **Şifremi unuttum:** Firebase, öğretmenin e-postasına yeni şifre bağlantısı gönderir.
- Yeni sınıf kodları 3 harf + 3 rakam (KTB 482). Eski kodlar çalışmaya devam eder.
- Sınıfın adı değiştirilebilir. Silme ve sıfırlama önce onay ister. Sayfa yenilenince aynı sınıf ve sekme açılır.

## Düzeltilen hatalar

- Kayıtta şifre sorulmuyor, sayfa yenilenince bilinmeyen bir şifre isteniyordu.
- Dar telefonda şifre kutusundaki 👁️ düğmesi ekranın dışında kalıyordu.
- Tarayıcı ortak bilgisayarda öğrenci şifresini kaydetmeyi önerebiliyordu.

## Denetim

- Öğretmen ve öğrenci akışı, sahte Firebase ile baştan sona 131 maddede denendi. Oturum, geri tuşu ve menüler için 73 madde daha geçti.
- v21, v21.1, v22 ve v22.1 kayıtları v23'e kayıpsız geçti. 15 öğrencinin aynı anda kaydı, kopan internet, rastgele tıklama ve güvenlik kuralları denemeleri yeniden geçti.
- 730 soru türü, Windows'taki Comic Sans ile aynı genişlikteki yazı tipiyle telefon ve bilgisayar boyunda ölçüldü.
- Safari'nin motorunda (WebKit) da denendi. Gerçek iPhone, gerçek sınıf bilgisayarı ve gerçek ses denenmedi.

# Sürüm 22.1 değişiklikleri (MEB'de olup oyunda eksik kalanlar)

| Dosya | Durum |
|---|---|
| `index.html` | Değişti |
| `MEB_KAPSAM.md` | Yeni |
| `README.md`, `DEGISIKLIKLER.md` | Güncellendi |
| `firebase_ayar.js`, `firebase_kurallari.json`, `FIREBASE_KURULUM.md` | Aynı |

Oyun MEB programıyla madde madde karşılaştırıldı. v22'de atlanan şu konular eklendi:

- **Matematik (13 soru türü):** toplanan, eksilen, çarpan, bölünen gibi işlem ögeleri; paylaştırınca kalan; çarpım tablosu; çarpmada yer değiştirme; çarpma ve bölmede zihinden işlem ve tahmin; verilmeyen eksilen ya da çıkan; üç sayıyı toplama; hafta içi ve hafta sonu; zaman ölçme araçları; olayların süresi; standart ölçüye ihtiyaç.
- **Türkçe:** Dinlediğini anlama (40 yeni metin). Bilgisayarda Türkçe ses yoksa bu soru çıkmaz.
- **Hayat Bilgisi:** belirli gün ve haftalar, özel günlerin tarihi, çekirdek ve geniş aile, karınca yuvasıyla yön bulma.
- **İngilizce:** eksik 15 hedef sözcük (bayram adları, Smart Board, bookcase, wall gibi), günlük sözler, İngiliz alfabesi.
- **Kelime Kartları:** 7 yeni sözcük. Toplam 378.

## Düzeltmeler

- **Soru sırası:** Oyun her öğrenciye listedeki ilk görülmemiş cümleyi veriyordu. Bu yüzden v22'de listelerin sonuna eklenen cümle ve sözcükler çok geç geliyordu, yan yana oturan öğrenciler de benzer sırayı görüyordu. Artık görülmemişler arasından rastgele seçiliyor.
- **MEB kodları:** Hayat Bilgisi'nde iki konunun kodu eksik yazılmıştı. Doğrusu HB.2.2.1–4 ve HB.2.4.1–5.

## Denetim

- Yeni matematik sorularının cevapları ayrı bir programla yeniden hesaplandı, hepsi doğru çıktı.
- 336 soru türü dört ekran boyunda çizildi, taşma yok.
- v20, v21, v21.1 ve v22 kayıtları v22.1'e kayıpsız geçti. Bulut, yük, kopan internet ve güvenlik testleri yeniden geçti.
- Dinleme sorusu gerçek sesle denenmedi, ses taklidiyle denendi.

# Sürüm 22 değişiklikleri (MEB sırası, yeni sorular, öğretmen raporu)

| Dosya | Durum |
|---|---|
| `index.html` | Değişti |
| `README.md`, `DEGISIKLIKLER.md` | Güncellendi |
| `firebase_ayar.js`, `firebase_kurallari.json`, `FIREBASE_KURULUM.md` | Aynı |

## Konu sırası

- **Matematik**, MEB ders kitabı sırasında: Nesnelerin Geometrisi (1), Sayılar ve Nicelikler (1), İşlemlerden Cebirsel Düşünmeye, Sayılar ve Nicelikler (2), Nesnelerin Geometrisi (2), Veriye Dayalı Araştırma.
- MEB'de ayrı tema olmayan üç konu altta, **Ek çalışmalar** başlığında: Eşlik ve Benzerlik, Problemler, 10'luk Bozma ve Eldeli Toplama.
- **İngilizce** altı MEB temasıyla: School Life, Classroom Life, Personal Life, Family Life, Homes & Houses & Neighbourhoods, Life in the City & the World.
- Konunun altında ilgili MEB öğrenme çıktısının kodu yazıyor. Akıl-Zekâ MEB dersi olmadığı için orada kod yok.
- Geçilen seviyeler kendi konusunda kaldı; yalnızca ekrandaki sıra değişti.

## Yeni sorular

| Ders | v21.1 soru türü | v22 soru türü |
|---|---|---|
| Türkçe | 12 | 26 |
| Matematik | 93 | 158 |
| Hayat Bilgisi | 11 | 25 |
| İngilizce | 12 | 30 |
| Akıl-Zekâ | 78 | 78 |
| **Toplam** | **206** | **317** |

- **Türkçe:** 550'den fazla yeni cümle, metin ve bilmece. Büyük harf, soru eki, noktalama, kısaltma, neden-sonuç, olay sırası, konu ve başlık bulma, mektup, tablo okuma, satır sonunda bölme.
- **Hayat Bilgisi:** 300'den fazla yeni soru maddesi. 112'yi arama, trafik levhaları, Güneş'e göre yön bulma, afet çantası, planlı olma, internette güvenlik, tarihî yerler, bilim insanları.
- **Matematik:** bütün-yarım-çeyrek, kuruş ve lira, dijital ve ibreli saat, yüzlük tablo, sayı okunuşu, simetri tamamlama, kroki, yön, çetele ve sıklık tablosu, şekil grafiği, sıvı ölçme.
- **İngilizce:** sözcükler ve kalıp cümleler MEB programına göre baştan yazıldı. Yiyecekler eklendi. Harf dizme, resimli cümle, in/on, günler, yaş ve hava durumu soruları geldi.
- **Kelime Kartları:** 6 yeni MEB ünitesi (132 sözcük). Eski 10 ünite **Ek kelimeler** başlığında duruyor. Toplam sözcük 371 olduğu için öğrencinin ilerleme yüzdesi düşük görünür; öğrendiği sözcükler silinmedi.
- Konu kartları yeni konulara göre güncellendi.
- Bir seviyede aynı tür soru daha az yineleniyor. Oyun son 1200 soruyu hatırlıyor, önceden 600'dü.

## Matematikten çıkarılanlar (2. sınıf programında yok)

- Koni, ayrıt, cisimlerde yüz ve köşe sayısı, beşgen, altıgen, tek ve çift sayı.
- Sütun grafiği yerine şekil grafiği, "ağırlık" yerine "kütle".

## Öğretmen raporu

- Öğrenci raporu: konu konu geçilen seviye, çözülen soru, ilk denemede başarı yüzdesi, zorlandığı ve güçlü olduğu soru türleri.
- Sınıf raporu: bütün öğrenciler tek tabloda, sınıfça zorlanılan soru türleri.
- Yazdırma, PDF ve Excel tablosu.

## Düzeltmeler

- **Sesli okuma:** "14 ○ 17" sorusunda boşluk hiç söylenmiyordu, artık "14 boşluk 17" diye okunuyor. "? yerine" de "soru işareti yerine" oldu.
- **Eş ve benzer şekiller:** resimler çok küçüktü, büyütüldü.
- **Mantık sorusu:** elma-muz sorusunun şıklarında "muz" yoktu.
- Windows 10'da görünmeyen üç simge değişti.

## Denetim

- **Denendi (Chromium tarayıcıyla, bilgisayar ortamında):** 317 soru türünün hepsi dört ekran boyunda çizildi. Matematikte 59 yeni türün cevabı ayrı bir programla yeniden hesaplandı, hepsi doğru çıktı. v20, v21 ve v21.1 kayıtları v22'ye kayıpsız geçti. 15 öğrencinin aynı anda oynaması, kopan internet ve güvenlik kuralları Firebase'in deneme sürümünde sınandı.
- **Denenmedi:** gerçek sınıf bilgisayarı, gerçek telefon, gerçek ses, kurum ağı, Firefox ve Safari.
- Soruları henüz bir sınıf öğretmeni okumadı.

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
