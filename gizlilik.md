---
lang: tr
layout: default
title: Besidely Gizlilik Politikası
permalink: /gizlilik/
---

[English](../privacy/)

# Besidely Gizlilik Politikası ve KVKK Aydınlatma Metni

Son güncelleme: 20 Aralık 2026

Besidely; işlere küçük adımlarla başlamana, endişelerini sonraya park etmene ve sessiz odalarda başkalarıyla yan yana çalışmana yardım eden bir uygulamadır. Besidely'de yazdıklarının çoğu telefonundan hiç çıkmaz. Bu metin, telefondan çıkan birkaç şeyi, neden çıktığını, nereye gittiğini ve nasıl kontrol edeceğini anlatır.

## 1. Veri sorumlusu

Besidely (bağımsız geliştirici, Türkiye)  
E-posta: besidely.destek@gmail.com

Bir veri koruma irtibat kişisi ya da AB temsilcisi atanırsa bilgileri burada yer alacaktır.

## 2. Telefonunda kalanlar

Aşağıdaki veriler yalnızca cihazında saklanır. Bize gelmez, biz göremeyiz:

- adın (girersen)
- görevlerin, adımların ve rutinlerin
- Defter'deki kazanımların
- park ettiğin endişeler ve onlar hakkında yazdıkların
- akşam notların ("günü kapat")
- check-in'lerin: enerji (1–5), endişe düzeyi ve duygu kelimeleri
- ayarların, hatırlatıcıların ve Rahatla tercihlerin
- telefonuna geldikten sonra Pazar mektubunun metni

Hatırlatıcılar telefonunda kurulan yerel bildirimlerdir. Ana ekran widget'ı ve Canlı Etkinlik yalnızca telefondaki veriyi okur.

Sesle yazma (isteğe bağlı, listeni sesle söylediğinde): telefonun konuşmayı mümkünse cihazın içinde yazıya çevirir; değilse bunu telefonun konuşma tanıma hizmeti (iPhone'da Apple, Android'de Google) o şirketin gizlilik koşullarıyla yapar. Ses kaydı saklanmaz ve Besidely onu hiçbir yere göndermez.

Bunların hepsini dosya olarak dışa aktarabilir (Ben → Gizlilik ve veri → "Verilerimi dışa aktar"), böyle bir dosyadan geri yükleyebilir veya silebilirsin (9. bölüm). Dışa aktarmadan uygulamayı silersen bu veriler gider; bizde kopyası yoktur.

## 3. Neyi, hangi amaçla işliyoruz

### 3.1 Anonim hesap

Uygulama sunucumuza ilk kez ihtiyaç duyduğunda (yapay zekâ yardımcısı, Birlikte odaları, Plus kontrolü) Supabase'te anonim bir hesap açar. E-posta, şifre ya da telefon numarası yoktur. Hesap; rastgele bir kullanıcı kimliği ve telefonun güvenli deposunda (iPhone'da Keychain, Android'de Keystore) tutulan bir oturum anahtarından ibarettir.

Amaç: yapay zekâ kullanımını saymak, odalara katılmanı sağlamak ve Plus aboneliğini sana bağlamak.

**İsteğe bağlı Apple ile giriş (yalnızca iPhone).** "Apple ile giriş yap"ı seçersen aynı anonim hesap Apple Kimliği'ne bağlanır; böylece yeni bir telefonda yeniden bulunabilir. Apple'dan ad ya da e-posta istemeyiz; Supabase yalnızca Apple'ın bu uygulamaya özel hesap tanımlayıcısını saklar. Görevlerin, notların ve Defter'in yine gönderilmez.

**Yedek dosyaları.** "Verilerimi dışa aktar" ve yedek hatırlatması telefonun paylaşım ekranını kullanır. Dosyanın nereye gideceğini (ör. iCloud Drive) sen seçersin; bize gelmez.

### 3.2 Yapay zekâ yardımcısı (yalnızca sen açarsan)

Yapay zekâ yardımcısı sen "evet" diyene kadar kapalıdır ("Yapay zekâ yardımcısını kullan"). Pazar mektubu ayrı, ikinci bir onay ister ("Pazar mektubunu yapay zekâ yazsın"). Açıkken:

- **Görevi adımlara bölme:** Nilo'dan bölmesini istediğin metin (en fazla 1.500 karakter), enerji düzeyin (1–5) ve uygulama dili gönderilir.
- **Pazar mektubu:** bu haftaki kazanımlarının başlıkları (en fazla 20), en fazla 14 enerji ve endişe düzeyi ve uygulama dili gönderilir. Adın gönderilmez.
- **Zor mesaj yardımcısı:** cevap yazmakta zorlandığın mesajın metni (en fazla 1.500 karakter) ve uygulama dili gönderilir. Göndermeden önce isimler, e-posta adresleri ve numaralar telefonda gizlenir ve giden hâlini ekranda görürsün.

Hiç gönderilmeyenler: adın, herhangi bir tanı (Besidely tanı sormaz), park ettiğin endişeler, akşam notların ve check-in'deki duygu kelimeleri.

Yol: telefonun → AB'deki sunucumuz (Supabase Edge Functions) → ABD'deki Anthropic (Claude modelleri) → cevap telefonuna döner.

Sunucumuz yazdıklarını saklamaz ve kaydetmez (loglamaz). Sınırları uygulayabilmek için yalnızca sayaçları tutar (günlük ya da haftalık istek sayısı ve kullandığın ücretsiz hak sayısı). Hatalar yalnızca hata türü ve durum koduyla kaydedilir, içerik asla.

Metninde kendine zarar vermeyle ilgili sözler varsa, metin yapay zekâya hiç gönderilmez (önce telefonda, sonra sunucuda kontrol edilir). Uygulama bunun yerine kriz hatlarını gösteren yardım ekranını açar.

İki anahtarı da istediğin an Ben → Gizlilik ve veri'den kapatabilirsin. O andan itibaren hiçbir şey gönderilmez; Nilo görevleri telefonda böler ve hazır bir mektup gösterir.

### 3.3 Birlikte odaları

Odalar Supabase Realtime kullanır. Bir oda ekranındayken aynı odadaki diğer kişiler şunları görür:

- rastgele kelimelerden oluşan bir takma ad (metin değil, kelime numarası olarak gider)
- hazır bir durum (ör. "odaklanıyor") ve tur kategorisi
- bu turda "Bir şey bitirdim"e dokunup dokunmadığın
- hazır tepkilerden oluşan alkışlar

Serbest metin, sohbet, kamera ya da mikrofon yoktur. Bu canlı durum veritabanında saklanmaz; odadan çıkınca kaybolur. Birini bildirirsen, kötüye kullanımı inceleyebilmek için bildirim saklanır (senin anonim kimliğin, onun anonim kimliği, takma ad, oda ve hazır bir sebep).

Oda hizmeti çalışmıyorsa uygulama odayı tek kişilik modda açar ve kimseyi göstermez. Örnek ya da uydurma kişi asla gösterilmez.

### 3.4 Besidely Plus (abonelik)

Satın almaları iPhone'da Apple, Android'de Google Play yürütür. Etkin bir Plus aboneliği olup olmadığını okumak için RevenueCat kullanırız. RevenueCat'e anonim kullanıcı kimliğin ve mağazanın satın alma verisi (ürün, tarihler, durum, ülke/para birimi) gider. Kart bilgilerin, Apple Kimliği ya da Google hesabı e-postan bize gelmez.

Sunucumuz Plus durumunu RevenueCat'e sorar ve evet/hayır cevabını 10 dakika önbellekte tutar.

### 3.5 Anonim kullanım verisi ve çökme raporları

Bu iki hizmet şu an yayındaki sürümde bağlı değildir; bu nedenle hiçbir kullanım verisi ya da çökme raporu gönderilmez. İleride bağlanırlarsa, yalnızca rızanla ve aşağıdaki sınırlarla şunlar gönderilir:

- **Kullanım olayları (PostHog, AB bulutu):** "uygulama açıldı", "check-in yapıldı", "rahatlama aracı kullanıldı", "ödeme ekranı görüldü" gibi sabit bir olay listesi ve yalnızca izin verilen değerler (ör. hangi araç, hangi plan). Tek tanımlayıcı rastgele bir kurulum kimliğidir, hesabın değil. Yazdığın hiçbir metin, ad, enerji, endişe ya da duygu değeri yoktur; ekran kaydı, otomatik dokunma takibi ve konum tespiti (GeoIP) kapalıdır.
- **Çökme raporları (Sentry):** teknik hata verisi (hata türü, yığın izi, cihaz ve işletim sistemi modeli, uygulama sürümü, ekran adları). Ekran görüntüsü, görünüm hiyerarşisi, kullanıcı verisi ve yazılan metin kapalıdır; hata mesajlarındaki tırnak içi metinler silinir.

İkisi de yalnızca rızanla (opt-in) gönderilir. Sen evet diyene kadar kapalıdır: ya Bugün ekranındaki tek seferlik soruya (ilk adımını bitirdikten sonra bir kez sorulur) ya da Ben → Gizlilik ve veri → "Anonim kullanım verisi paylaş" anahtarıyla. O zamana kadar iki hizmet de başlatılmaz. Rızanı aynı anahtarla Ben'den istediğin an geri alabilirsin; kapatınca ikisi birden durur.

## 4. Hukuki sebepler

**KVKK (6698 sayılı Kanun) kapsamında:**

- Yapay zekâ yardımcısına gönderdiğin metin ve Pazar mektubu verisi sağlığınla ilgili bilgi açığa çıkarabilir (ör. DEHB, kaygı, enerji ve endişe düzeyleri). Bu, özel nitelikli kişisel veridir (md. 6). Bu veriyi yalnızca yapay zekâ yardımcısı ve Pazar mektubu için **ayrı ayrı verdiğin açık rızaya** dayanarak işleriz. Rızanı Ben → Gizlilik ve veri'deki anahtarlarla istediğin an geri alabilirsin.
- Bu verinin yurt dışına (ABD'deki Anthropic'e) aktarılması da açık rızana dayanır (md. 9).
- Anonim hesap, odalar ve abonelik kontrolü: istediğin hizmetin sunulması için zorunlu olması (md. 5/2-c) ve kötüye kullanımı önlemedeki meşru menfaatimiz (md. 5/2-f).
- Kullanım verisi ve çökme raporları: açık rızan (md. 5/1 ve, DEHB ve kaygı uygulamasında kullanım bilgisi sağlıkla ilgili bilgi açığa çıkarabileceği için, md. 6). Ben'den istediğin an geri alabilirsin.

**GDPR (AB/AEA) ve UK GDPR kapsamında:**

- Yapay zekâ yardımcısı ve Pazar mektubu: açık rıza (md. 6(1)(a) ve md. 9(2)(a)).
- Anonim hesap, odalar ve abonelik kontrolü: sözleşmenin ifası (md. 6(1)(b)).
- Odalardaki bildirimler: güvenli bir hizmette meşru menfaat (md. 6(1)(f)).
- Kullanım verisi ve çökme raporları: açık rızan (md. 6(1)(a) ve md. 9(2)(a); kurulum kimliğinin cihazda saklanıp okunması için ePrivacy Direktifi md. 5(3) ve Almanya TDDDG §25). Ben'den istediğin an geri alabilirsin.

## 5. Veri işleyenler (hizmet sağlayıcılar)

| Hizmet | Ne için | Nerede |
|---|---|---|
| Supabase | anonim hesap, yapay zekâ isteklerinin iletilmesi ve sayaçlar, odalar (Realtime), bildirimler | AB bölgesi (Frankfurt, eu-central-1) |
| Anthropic (Claude API) | görev adımlarını, Pazar mektubunu ve zor mesaj taslağını yazmak | ABD |
| RevenueCat | Plus aboneliğini kontrol etmek | ABD |
| Apple | ödeme, abonelik, App Store (iPhone) | dünya geneli |
| Google | ödeme, abonelik, Google Play, konuşma tanıma (Android) | dünya geneli |
| PostHog (AB bulutu) | anonim kullanım olayları (yalnızca rızanla, şu an bağlı değil) | AB (Almanya) |
| Sentry | çökme raporları (yalnızca rızanla, şu an bağlı değil) | AB ya da ABD (bağlanırsa belirtilecek) |

Anthropic, ticari API üzerinden gelen verileri modellerini eğitmek için kullanmaz. Güvenlik ve kötüye kullanım denetimi için API girdi ve çıktılarını sınırlı bir süre tutar, sonra siler.

Verileri yalnızca bu politikayla aynı düzeyde koruyan hizmet sağlayıcılarla paylaşırız. Hizmet sağlayıcılarla, onların standart veri işleme şartları geçerlidir.

## 6. Yurt dışına aktarım

Yapay zekâ yardımcısı veriyi ABD'deki Anthropic'e gönderir; RevenueCat (ve kullanılırsa Sentry) ABD'dedir. Türkiye'den aktarımlarda yapay zekâ yardımcısı için açık rızana, diğer hizmetler için KVKK md. 9'daki güvencelere dayanırız. AB/AEA'dan aktarımlarda, alıcı sertifikalıysa AB-ABD Veri Gizliliği Çerçevesi'ne, değilse Standart Sözleşme Maddelerine dayanırız.

## 7. Saklama süreleri

- **Telefonunda:** uygulamada silene ya da uygulamayı kaldırana kadar.
- **Anonim hesap ve sayaçlar:** hesabını uygulamadan silene kadar.
- **Plus durum önbelleği:** her kontrolde 10 dakika; hesapla birlikte silinir.
- **Yapay zekâ metni:** bizde saklanmaz. Anthropic için 5. bölüme bak.
- **Oda varlığı ve alkışlar:** yalnızca odadayken; saklanmaz.
- **Bildirimler (rapor):** incelenene kadar, en fazla 12 ay; hesap silinince hem senin yaptığın hem senin hakkındaki bildirimler silinir.
- **Apple, Google ve RevenueCat'teki abonelik kayıtları:** faturalama, vergi ve yasal yükümlülükleri için gereken süre.
- **Kullanım olayları ve çökme raporları:** bu sürümde toplanmıyor; ileriki bir sürümde açılırsa en fazla 90 gün saklanır.

## 8. Çocuklar

Besidely çocuklar için değildir; kullanmak için en az 16 yaşında olmalısın. 18 yaşından küçüksen yapay zekâ yardımcısını yalnızca veli ya da vasinin onayıyla kullan. 16 yaşından küçük birinin sunucu özelliklerini kullandığını öğrenirsek ilgili sunucu verisini sileriz.

## 9. Hakların ve uygulamada nasıl kullanacağın

KVKK md. 11 kapsamında; verinin işlenip işlenmediğini öğrenme, bilgi talep etme, amacını ve amaca uygun kullanılıp kullanılmadığını öğrenme, aktarıldığı üçüncü kişileri bilme, düzeltilmesini, silinmesini veya yok edilmesini isteme, bunların aktarılan kişilere bildirilmesini isteme, otomatik sistemlerle analiz sonucu aleyhine bir sonuca itiraz etme ve zararın giderilmesini talep etme haklarına sahipsin. GDPR kapsamında ayrıca veri taşınabilirliği, işlemeyi kısıtlama ve itiraz hakların vardır. Rızanı istediğin an geri alabilirsin. Kişisel Verileri Koruma Kurumu'na (kvkk.gov.tr) veya AB'deki yerel veri koruma otoritene şikâyette bulunabilirsin.

Çoğunu uygulamada, hemen kendin yapabilirsin:

- **Kopya / taşınabilirlik:** Ben → Gizlilik ve veri → "Verilerimi dışa aktar" telefondaki her şeyi tek bir JSON dosyası olarak paylaşır.
- **Geri yükleme:** Ben → Gizlilik ve veri → "Yedekten geri yükle" bu dosyayı geri okur.
- **Silme:** Ben → Gizlilik ve veri → "Verilerimi ve hesabımı sil" anonim hesabını ve sunucudaki verisini (sayaçlar, Plus önbelleği, bildirimler), ardından telefondaki her şeyi siler.
- **Rızayı geri alma:** Ben → Gizlilik ve veri'de "Yapay zekâ yardımcısını kullan", "Pazar mektubunu yapay zekâ yazsın" veya "Anonim kullanım verisi paylaş" anahtarını kapat.
- **Yapay zekânın ne gördüğü:** Ben → Gizlilik ve veri → "Nilo neyi görür?"
- **Abonelik:** iPhone'da Apple Kimliği ayarlarından (Ayarlar → adın → Abonelikler), Android'de Google Play'den (Ödemeler ve abonelikler → Abonelikler) iptal et. Hesabını silmek mağazadaki aboneliği iptal etmez.

Diğer talepler için besidely.destek@gmail.com adresine yaz. En geç 30 gün içinde ücretsiz cevap veririz. Hesap anonim olduğu için verini bulabilmemiz adına sana birkaç soru sorabiliriz. Çoğu talebi (kopya, silme) uygulamada hemen kendin yapabilirsin.

## 10. Tıbbi tavsiye değildir; kriz anında

Besidely bir iyi oluş ve kendine yardım aracıdır. Hiçbir durumu teşhis etmez, tedavi etmez, iyileştirmez ve profesyonel desteğin yerine geçmez. Nilo'nun önerileri ve mektupları yapay zekâ tarafından yazılır ve yanlış olabilir.

Tehlikedeysen ya da kendine zarar vermeyi düşünüyorsan hemen 112'yi ara veya uygulamadaki yardım ekranını aç (Ben → "Şu an yardım lazım"). Besidely'yi insanlar izlemez ve yardım gönderemez.

## 11. Güvenlik

Oturum anahtarın telefonun güvenli deposunda tutulur. Sunucu anahtarlarımız (Anthropic, RevenueCat) yalnızca sunucuda durur, uygulamada asla. Veritabanı erişimi satır düzeyinde güvenlikle (RLS) sınırlıdır. Bağlantılar TLS ile şifrelenir.

## 12. Değişiklikler

Bu metni değiştirirsek yukarıdaki tarihi güncelleriz; önemli değişiklikleri yürürlüğe girmeden önce uygulamada bildiririz.

## 13. İletişim

Besidely · besidely.destek@gmail.com
