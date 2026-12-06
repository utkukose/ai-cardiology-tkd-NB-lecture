# 10. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[10. hafta](README.md) · [English](../../en/week-10/PROMPTS.md)

Bu dosyada 10. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

1. [Bir promptun kullanımı](#bir-promptun-kullan%C4%B1m%C4%B1)
2. [Durak 1: Prototipin AF modeli ve web arayüzü](#durak-1-prototipin-af-modeli-ve-web-aray%C3%BCz%C3%BC)
   - [Uygulama 1.1: Prototipin AF modeli: RR aralıklarından dakika dakika AF](#uygulama-11-prototipin-af-modeli-rr-aral%C4%B1klar%C4%B1ndan-dakika-dakika-af)
   - [Uygulama 1.2: Model dosyası, parmak izi ve Streamlit ile web arayüzü](#uygulama-12-model-dosyas%C4%B1-parmak-izi-ve-streamlit-ile-web-aray%C3%BCz%C3%BC)
3. [Durak 2: Prototipin iş akışına bağlanması: FHIR raporu, tahmin servisi ve mini proje](#durak-2-prototipin-i%C5%9F-ak%C4%B1%C5%9F%C4%B1na-ba%C4%9Flanmas%C4%B1-fhir-raporu-tahmin-servisi-ve-mini-proje)
   - [Uygulama 2.1: Raporun HL7 FHIR kaynakları olarak yazılması](#uygulama-21-raporun-hl7-fhir-kaynaklar%C4%B1-olarak-yaz%C4%B1lmas%C4%B1)
   - [Uygulama 2.2: Gerçek zamanlı tahmin servisi](#uygulama-22-ger%C3%A7ek-zamanl%C4%B1-tahmin-servisi)
   - [Uygulama 2.3: Mini proje: AF tespit CDSS: EKG yükle → model tahmin eder → SHAP açıklama gösterir → rapor üretir](#uygulama-23-mini-proje-af-tespit-cdss-ekg-y%C3%BCkle--model-tahmin-eder--shap-a%C3%A7%C4%B1klama-g%C3%B6sterir--rapor-%C3%BCretir)
4. [Durak 3: Sürümler, hekimin kararı ve veri gizliliği](#durak-3-s%C3%BCr%C3%BCmler-hekimin-karar%C4%B1-ve-veri-gizlili%C4%9Fi)
   - [Uygulama 3.1: Sürümler: Örnek entropisi ve 1.1 sürümü](#uygulama-31-s%C3%BCr%C3%BCmler-%C3%B6rnek-entropisi-ve-11-s%C3%BCr%C3%BCm%C3%BC)
   - [Uygulama 3.2: Hekimin kararı: Alarm atakları, otomasyon yanlılığı ve karar günlüğü](#uygulama-32-hekimin-karar%C4%B1-alarm-ataklar%C4%B1-otomasyon-yanl%C4%B1l%C4%B1%C4%9F%C4%B1-ve-karar-g%C3%BCnl%C3%BC%C4%9F%C3%BC)
   - [Uygulama 3.3: Takma adlar, verilerin en aza indirilmesi ve erişim kaydı](#uygulama-33-takma-adlar-verilerin-en-aza-indirilmesi-ve-eri%C5%9Fim-kayd%C4%B1)
5. [Haftanın projesi: Kullanıcı test oturumu: Geri bildirimlerle CDSS prototipini iyileştirme](#haftan%C4%B1n-projesi-kullan%C4%B1c%C4%B1-test-oturumu-geri-bildirimlerle-cdss-prototipini-iyile%C5%9Ftirme)
6. [Düzeltme promptu](#d%C3%BCzeltme-promptu)

## Bir promptun kullanımı

| Adım | Ne yapılır? |
|---|---|
| 1. Kopyalayınız | Promptu kopyalayınız ve Google Colab'daki Gemini'ye ya da tarayıcının başka bir sekmesinde açacağınız ChatGPT, Claude, Copilot veya Gemini gibi bir YZ aracına gönderiniz. |
| 2. Yapıştırınız ve çalıştırınız | YZ aracının verdiği kodu Python Notebook'ta promptun altındaki boş hücreye yapıştırınız ve çalıştırınız. Kod, verisini kendisi indirmektedir. |
| 3. Denetleyiniz | Kontrol hücresini çalıştırınız. Hücre, sonucun doğru olup olmadığını yazmaktadır. |
| 4. Düzeltiniz | Kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa düzeltme promptunu gönderiniz. Sonuç yine doğru değilse *Hazır kod* hücresini açıp çalıştırınız. |
| 5. Açıklatınız ve kaydediniz | YZ aracından kodu sade bir dille açıklamasını isteyiniz; kullandığınız aracı, promptu ve neyi denetlediğinizi YZ kullanım günlüğünüze yazınız. |

## Durak 1: Prototipin AF modeli ve web arayüzü

### Uygulama 1.1: Prototipin AF modeli: RR aralıklarından dakika dakika AF

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-1-1-prompt) · [Ders sayfasında Konu 1](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-1)

#### Prompt 1.1: Dört sayı, bir model ve bir eşik

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PhysioNet'teki MIT-BIH Atriyal Fibrilasyon Veri Tabanı'ndan (AFDB) 25 kaydın başlık (.hea), vuru
(.qrs) ve ritim notasyonu (.atr) dosyalarını afdb klasörüne indir; dosyalar varsa yeniden indirme.
Kayıtların numaraları ve kümeleri şöyledir:
- Eğitim: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215, 08405,
08434 ve 08455
- Doğrulama: 04043, 04908, 06995, 08219 ve 08378
- Test: 04015, 04936, 05121, 06426 ve 07910
Bir dosyanın adresi kaydın numarası ve dosyanın uzantısıyla oluşturulmaktadır; örneğin 04015
kaydının vuru dosyası şu adrestedir:
https://physionet.org/files/afdb/1.0.0/04015.qrs
Dosyalar, PhysioNet'te kullanılan WFDB biçimindedir ve örnekleme hızı saniyede 250 örnektir. Vuru
dosyasındaki her notasyon, kayıt cihazıyla bulunan bir vurudur. Ritim notasyonunda ritmin değiştiği
yerler (AFIB, (AFL, (J ve (N metinleriyle işaretlenmiştir; bir AF atağı (AFIB notasyonundan bir
sonraki ritim notasyonuna, sonraki notasyon yoksa son vuruya kadar sürmektedir.
2. Her kaydı ilk vurudan başlayarak 60 saniyelik pencerelere böl; son pencere son vurudan en az 60
saniye önce başlasın. Her pencerede, ikinci vurusu pencerenin içinde kalan RR aralıklarını (ardışık
iki vurunun zaman farkı, saniye) al. 20'den az aralığı olan ya da 3 saniyeden uzun bir aralık içeren
dakikaları dışarıda bırak. Dakikanın yarısından fazlası AF atakları içinde kalıyorsa dakika AF
sayılsın (1), değilse 0.
3. Her dakika için dört sayı hesapla: Kalp hızı = 60 / ortalama aralık; CV = aralıkların standart
sapması (n − 1 ile) / ortalama aralık; RMSSD/RR = ardışık farkların karelerinin ortalamasının
karekökü / ortalama aralık; pNN50 = mutlak değeri 0,05 saniyeden büyük ardışık farkların payı.
4. Model (sürüm 1.0): Eğitim kayıtlarındaki dakikalarla bir lojistik regresyon kur (düzenlileştirme
için C = 1). Girdiler kalp hızı, CV'nin doğal logaritması, RMSSD/RR'nin doğal logaritması ve pNN50
olsun; her girdiyi eğitim dakikalarındaki ortalama ve standart sapmayla z değerine çevir.
5. Eşik: Doğrulama dakikalarında, AF dakikalarının en az yüzde 95'inin olasılığı eşiğe eşit ya da
eşikten büyük olacak biçimde, 0,05 ile 0,95 arasında 0,01'lik adımlarla seçilebilecek en yüksek
eşiği bul. Eşiği threshold, doğrulama dakikalarındaki AUC değerini auc_validation adıyla sakla.
6. Olasılığı eşiğe eşit ya da eşikten büyük olan dakikalar alarm vermektedir; dakikalar sırasıyla
ele alındığında art arda gelen alarm dakikaları bir alarm atağı oluşturmaktadır. İçinde hiç AF
dakikası olmayan atak, yanlış alarm atağıdır. Her doğrulama kaydı için alarm ataklarını ve yanlış
alarm ataklarını say ve kayıt başına bir tablo yazdır.
```

**Beklenen sonuç.** Eşik 0,30 ile 0,45 arasındadır ve doğrulama kayıtlarındaki AUC değeri 0,93 ile 0,96 arasındadır (threshold ve auc_validation; eğitimde verilen kodda 0,37 ve 0,945).

### Uygulama 1.2: Model dosyası, parmak izi ve Streamlit ile web arayüzü

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-2)

#### Prompt 1.2: Model dosyasını okuyan bir web arayüzü

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Hücre ayrıca Streamlit ile yazılmış bir
web arayüzünü app_af.py adlı bir dosyaya kaydetsin.
1. PhysioNet'teki MIT-BIH Atriyal Fibrilasyon Veri Tabanı'ndan (AFDB) 25 kaydın başlık (.hea), vuru
(.qrs) ve ritim notasyonu (.atr) dosyalarını afdb klasörüne indir; dosyalar varsa yeniden indirme.
Kayıtların numaraları ve kümeleri şöyledir:
- Eğitim: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215, 08405,
08434 ve 08455
- Doğrulama: 04043, 04908, 06995, 08219 ve 08378
- Test: 04015, 04936, 05121, 06426 ve 07910
Bir dosyanın adresi kaydın numarası ve dosyanın uzantısıyla oluşturulmaktadır; örneğin 04015
kaydının vuru dosyası şu adrestedir:
https://physionet.org/files/afdb/1.0.0/04015.qrs
Dosyalar, PhysioNet'te kullanılan WFDB biçimindedir ve örnekleme hızı saniyede 250 örnektir. Vuru
dosyasındaki her notasyon, kayıt cihazıyla bulunan bir vurudur. Ritim notasyonunda ritmin değiştiği
yerler (AFIB, (AFL, (J ve (N metinleriyle işaretlenmiştir; bir AF atağı (AFIB notasyonundan bir
sonraki ritim notasyonuna, sonraki notasyon yoksa son vuruya kadar sürmektedir.
2. Her kaydı ilk vurudan başlayarak 60 saniyelik pencerelere böl; son pencere son vurudan en az 60
saniye önce başlasın. Her pencerede, ikinci vurusu pencerenin içinde kalan RR aralıklarını (ardışık
iki vurunun zaman farkı, saniye) al. 20'den az aralığı olan ya da 3 saniyeden uzun bir aralık içeren
dakikaları dışarıda bırak. Dakikanın yarısından fazlası AF atakları içinde kalıyorsa dakika AF
sayılsın (1), değilse 0. Her dakika için dört sayı hesapla: Kalp hızı = 60 / ortalama aralık; CV =
aralıkların standart sapması (n − 1 ile) / ortalama aralık; RMSSD/RR = ardışık farkların karelerinin
ortalamasının karekökü / ortalama aralık; pNN50 = mutlak değeri 0,05 saniyeden büyük ardışık
farkların payı. Model (sürüm 1.0): Eğitim kayıtlarındaki dakikalarla bir lojistik regresyon kur
(düzenlileştirme için C = 1). Girdiler kalp hızı, CV'nin doğal logaritması, RMSSD/RR'nin doğal
logaritması ve pNN50 olsun; her girdiyi eğitim dakikalarındaki ortalama ve standart sapmayla z
değerine çevir. Eşik: Doğrulama dakikalarında, AF dakikalarının en az yüzde 95'inin olasılığı eşiğe
eşit ya da eşikten büyük olacak biçimde, 0,05 ile 0,95 arasında 0,01'lik adımlarla seçilebilecek en
yüksek eşiği bul.
3. Modeli af_model_v1.0.0.json adlı bir JSON dosyasına yaz. Dosyadaki sözlüğün anahtarları şunlar
olsun: name ("RR aralıklarından AF"), version ("1.0.0"), features (["hr", "cv", "rmssd", "pnn50"]),
mean ve sd (her sayının eğitim dakikalarındaki ortalaması ve standart sapması; cv ve rmssd için
logaritmanın), coef (her sayının katsayısı), intercept ve threshold. Anahtarları alfabetik sıraya
koy ve dosyanın metninin SHA-256 özetini (64 onaltılık basamak) hesapla.
4. Doğrulama ve test kayıtlarının her biri için vuru zamanlarını beats klasörüne, kaydın numarasıyla
adlandırılan bir CSV dosyasına (örneğin beats/beats_08219.csv) time_s sütunu olarak yaz.
5. Web arayüzü: Arayüz af_model_v1.0.0.json dosyasını okusun. Kenar çubuğunda bir seçim listesi
beats klasöründeki kayıtların numaralarını göstersin; kenar çubuğunda modelin sürümü, eşiği ve
dosyanın SHA-256 özetinin ilk 12 basamağı da yazsın. Seçilen kaydın vuru zamanlarından dakikaları ve
dört sayıyı yukarıdaki gibi hesapla; olasılığı model dosyasındaki ortalama, standart sapma,
katsayılar ve sabit terimle hesapla. Olasılığı eşiğe eşit ya da eşikten büyük olan dakikalar alarm
vermektedir; dakikalar sırasıyla ele alındığında art arda gelen alarm dakikaları bir alarm atağı
oluşturmaktadır.
6. Sayfada sırasıyla üç büyük sayı (metrik) göster: "AF yükü" (alarm dakikalarının yüzdesi, bir
ondalıkla ve % işaretiyle), "Alarm atakları" ve "İncelenen dakika". Altında her dakikanın
olasılığını eşikle birlikte bir çizgi grafiğinde, alarm ataklarını da bir tabloda göster. Sayfaya,
bunun eğitimde geliştirilen bir prototip olduğunu ve klinik kullanım için olmadığını yazan
bir not ekle.
```

**Beklenen sonuç.** Sayfa hatasız çalışmaktadır ve kenar çubuğunda 08219 kaydı seçildiğinde ilk metrik AF yükünü yüzde 62,4 olarak göstermektedir (app_af.py; eğitimde verilen kodda da yüzde 62,4).

## Durak 2: Prototipin iş akışına bağlanması: FHIR raporu, tahmin servisi ve mini proje

### Uygulama 2.1: Raporun HL7 FHIR kaynakları olarak yazılması

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-3)

#### Prompt 2.1: Raporun dört kaynağı

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PhysioNet'teki MIT-BIH Atriyal Fibrilasyon Veri Tabanı'ndan (AFDB) 25 kaydın başlık (.hea), vuru
(.qrs) ve ritim notasyonu (.atr) dosyalarını afdb klasörüne indir; dosyalar varsa yeniden indirme.
Kayıtların numaraları ve kümeleri şöyledir:
- Eğitim: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215, 08405,
08434 ve 08455
- Doğrulama: 04043, 04908, 06995, 08219 ve 08378
- Test: 04015, 04936, 05121, 06426 ve 07910
Bir dosyanın adresi kaydın numarası ve dosyanın uzantısıyla oluşturulmaktadır; örneğin 04015
kaydının vuru dosyası şu adrestedir:
https://physionet.org/files/afdb/1.0.0/04015.qrs
Dosyalar, PhysioNet'te kullanılan WFDB biçimindedir ve örnekleme hızı saniyede 250 örnektir. Vuru
dosyasındaki her notasyon, kayıt cihazıyla bulunan bir vurudur. Ritim notasyonunda ritmin değiştiği
yerler (AFIB, (AFL, (J ve (N metinleriyle işaretlenmiştir; bir AF atağı (AFIB notasyonundan bir
sonraki ritim notasyonuna, sonraki notasyon yoksa son vuruya kadar sürmektedir.
2. Her kaydı ilk vurudan başlayarak 60 saniyelik pencerelere böl; son pencere son vurudan en az 60
saniye önce başlasın. Her pencerede, ikinci vurusu pencerenin içinde kalan RR aralıklarını (ardışık
iki vurunun zaman farkı, saniye) al. 20'den az aralığı olan ya da 3 saniyeden uzun bir aralık içeren
dakikaları dışarıda bırak. Dakikanın yarısından fazlası AF atakları içinde kalıyorsa dakika AF
sayılsın (1), değilse 0. Her dakika için dört sayı hesapla: Kalp hızı = 60 / ortalama aralık; CV =
aralıkların standart sapması (n − 1 ile) / ortalama aralık; RMSSD/RR = ardışık farkların karelerinin
ortalamasının karekökü / ortalama aralık; pNN50 = mutlak değeri 0,05 saniyeden büyük ardışık
farkların payı. Model (sürüm 1.0): Eğitim kayıtlarındaki dakikalarla bir lojistik regresyon kur
(düzenlileştirme için C = 1). Girdiler kalp hızı, CV'nin doğal logaritması, RMSSD/RR'nin doğal
logaritması ve pNN50 olsun; her girdiyi eğitim dakikalarındaki ortalama ve standart sapmayla z
değerine çevir. Eşik: Doğrulama dakikalarında, AF dakikalarının en az yüzde 95'inin olasılığı eşiğe
eşit ya da eşikten büyük olacak biçimde, 0,05 ile 0,95 arasında 0,01'lik adımlarla seçilebilecek en
yüksek eşiği bul.
3. Modeli af_model_v1.0.0.json adlı bir JSON dosyasına yaz. Dosyadaki sözlüğün anahtarları şunlar
olsun: name ("RR aralıklarından AF"), version ("1.0.0"), features (["hr", "cv", "rmssd", "pnn50"]),
mean ve sd (her sayının eğitim dakikalarındaki ortalaması ve standart sapması; cv ve rmssd için
logaritmanın), coef (her sayının katsayısı), intercept ve threshold. Anahtarları alfabetik sıraya
koy ve dosyanın metninin SHA-256 özetini (64 onaltılık basamak) hesapla. Özeti digest adıyla sakla.
4. 07910 numaralı test kaydının bütün dakikalarında olasılıkları hesapla ve sonucu result adlı bir
sözlükte sakla: start ("2026-11-17T21:00:00+03:00"), end ("2026-11-18T07:00:00+03:00"),
burden_percent (alarm dakikalarının incelenen dakikalara oranının yüzdesi, bir ondalıkla) ve text
(AF yükünü, incelenen dakika sayısını ve alarm ataklarının sayısını veren kısa bir Türkçe cümle).
5. HL7 FHIR R4 kurallarına uyan bir Bundle kaynağı oluştur ve bundle adıyla sakla: resourceType
"Bundle", type "collection" ve entry listesinde dört kaynak. Her girdinin fullUrl alanı,
http://example.org/fhir/ adresine kaynağın türü ve kimliği eklenerek oluşturulsun (örneğin
http://example.org/fhir/Device/af-rr). Her referans, reference alanı olan bir nesne olsun (örneğin
{"reference": "Patient/AFDB-07910"}). Kaynaklar şunlardır:
- Device (id "af-rr"): deviceName alanında modelin adı, version alanında sürümü, note alanında
"SHA-256 " ve dosyanın özeti.
- Observation (id "af-burden"): status "preliminary", code metni "AF yükü", subject
"Patient/AFDB-07910", valueQuantity alanında result sözlüğündeki burden_percent değeri, unit "%",
system "http://unitsofmeasure.org" ve code "%", device "Device/af-rr" ve effectivePeriod alanında
result sözlüğündeki start ile end.
- DiagnosticReport (id "af-report"): status "preliminary", aynı subject, issued olarak şimdiki zaman
(ISO 8601, saat dilimiyle), result listesinde "Observation/af-burden" ve conclusion olarak result
sözlüğündeki text.
- Provenance (id "af-provenance"): target "DiagnosticReport/af-report", recorded olarak şimdiki
zaman ve agent listesinde type metni "author", who referansı "Device/af-rr" olan bir öğe.
6. Paketi girintili JSON olarak yazdır.
```

**Beklenen sonuç.** Bundle Device, Observation, DiagnosticReport ve Provenance kaynaklarından oluşmaktadır, bütün referanslar çözülmektedir ve preliminary durumundaki Observation AF yükünü UCUM birimiyle taşımaktadır (bundle ve result; eğitimde verilen kodda yüzde 13,7).

### Uygulama 2.2: Gerçek zamanlı tahmin servisi

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-4)

#### Prompt 2.2: Bir tahmin servisi ve ilk isteği

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PhysioNet'teki MIT-BIH Atriyal Fibrilasyon Veri Tabanı'ndan (AFDB) 25 kaydın başlık (.hea), vuru
(.qrs) ve ritim notasyonu (.atr) dosyalarını afdb klasörüne indir; dosyalar varsa yeniden indirme.
Kayıtların numaraları ve kümeleri şöyledir:
- Eğitim: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215, 08405,
08434 ve 08455
- Doğrulama: 04043, 04908, 06995, 08219 ve 08378
- Test: 04015, 04936, 05121, 06426 ve 07910
Bir dosyanın adresi kaydın numarası ve dosyanın uzantısıyla oluşturulmaktadır; örneğin 04015
kaydının vuru dosyası şu adrestedir:
https://physionet.org/files/afdb/1.0.0/04015.qrs
Dosyalar, PhysioNet'te kullanılan WFDB biçimindedir ve örnekleme hızı saniyede 250 örnektir. Vuru
dosyasındaki her notasyon, kayıt cihazıyla bulunan bir vurudur. Ritim notasyonunda ritmin değiştiği
yerler (AFIB, (AFL, (J ve (N metinleriyle işaretlenmiştir; bir AF atağı (AFIB notasyonundan bir
sonraki ritim notasyonuna, sonraki notasyon yoksa son vuruya kadar sürmektedir.
2. Her kaydı ilk vurudan başlayarak 60 saniyelik pencerelere böl; son pencere son vurudan en az 60
saniye önce başlasın. Her pencerede, ikinci vurusu pencerenin içinde kalan RR aralıklarını (ardışık
iki vurunun zaman farkı, saniye) al. 20'den az aralığı olan ya da 3 saniyeden uzun bir aralık içeren
dakikaları dışarıda bırak. Dakikanın yarısından fazlası AF atakları içinde kalıyorsa dakika AF
sayılsın (1), değilse 0. Her dakika için dört sayı hesapla: Kalp hızı = 60 / ortalama aralık; CV =
aralıkların standart sapması (n − 1 ile) / ortalama aralık; RMSSD/RR = ardışık farkların karelerinin
ortalamasının karekökü / ortalama aralık; pNN50 = mutlak değeri 0,05 saniyeden büyük ardışık
farkların payı. Model (sürüm 1.0): Eğitim kayıtlarındaki dakikalarla bir lojistik regresyon kur
(düzenlileştirme için C = 1). Girdiler kalp hızı, CV'nin doğal logaritması, RMSSD/RR'nin doğal
logaritması ve pNN50 olsun; her girdiyi eğitim dakikalarındaki ortalama ve standart sapmayla z
değerine çevir. Eşik: Doğrulama dakikalarında, AF dakikalarının en az yüzde 95'inin olasılığı eşiğe
eşit ya da eşikten büyük olacak biçimde, 0,05 ile 0,95 arasında 0,01'lik adımlarla seçilebilecek en
yüksek eşiği bul.
3. Modeli af_model_v1.0.0.json adlı bir JSON dosyasına yaz. Dosyadaki sözlüğün anahtarları şunlar
olsun: name ("RR aralıklarından AF"), version ("1.0.0"), features (["hr", "cv", "rmssd", "pnn50"]),
mean ve sd (her sayının eğitim dakikalarındaki ortalaması ve standart sapması; cv ve rmssd için
logaritmanın), coef (her sayının katsayısı), intercept ve threshold. Anahtarları alfabetik sıraya
koy ve dosyanın metninin SHA-256 özetini (64 onaltılık basamak) hesapla. Özeti digest adıyla sakla.
4. Bir tahmin fonksiyonu yaz: Fonksiyon, patient_id ve beat_times_s (vuru zamanları, saniye)
alanları olan bir isteği alsın; dakikaları, dört sayıyı ve olasılıkları yukarıdaki gibi hesaplasın
ve şu alanları taşıyan bir cevap döndürsün: patient_id, model (modelin adı), version, sha256
(dosyanın özeti), minutes (incelenen dakika sayısı), alarm_minutes, burden_percent (bir ondalıkla)
ve episodes (her alarm atağı için saniye cinsinden başlangıç, start_s, ve dakika cinsinden uzunluk,
minutes). İstekte beat_times_s yoksa ya da okunamıyorsa fonksiyon bir hata nedeni döndürsün.
5. Python'un standart kütüphanesindeki web sunucusuyla bir tahmin servisi yaz: POST /predict
isteğinin gövdesini JSON olarak oku, cevabı tahmin fonksiyonuyla hesapla ve JSON olarak geri gönder.
Başka bir adrese gelen istek 404, okunamayan bir istek 400 durum kodu alsın. Sunucuyu yalnızca bu
bilgisayarın 127.0.0.1 adresinde, boş bir portta ve ayrı bir iş parçacığında başlat.
6. Servise patient_id olarak "AFDB-07910", beat_times_s olarak 07910 kaydının vuru zamanlarını
içeren bir istek gönder. İstek bilgisayarın dışına çıkmasın diye vekil sunucu (proxy) kullanma.
Cevabı service_answer adıyla sakla ve episodes dışındaki alanlarını yazdır. Sonunda sunucuyu durdur.
```

**Beklenen sonuç.** Servis 07910 kaydı için yüzde 13,7 AF yükü, 3 alarm atağı ve modelin parmak izini döndürmektedir (service_answer ve digest; eğitimde verilen kodda 4, 29 ve 49 dakikalık ataklar).

### Uygulama 2.3: Mini proje: AF tespit CDSS: EKG yükle → model tahmin eder → SHAP açıklama gösterir → rapor üretir

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-2-3-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-5)

#### Prompt 2.3: Yüklenen bir EKG'den alarm ataklarına ve açıklamaya

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PhysioNet'teki MIT-BIH Atriyal Fibrilasyon Veri Tabanı'ndan (AFDB) 25 kaydın başlık (.hea), vuru
(.qrs) ve ritim notasyonu (.atr) dosyalarını afdb klasörüne indir; dosyalar varsa yeniden indirme.
Kayıtların numaraları ve kümeleri şöyledir:
- Eğitim: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215, 08405,
08434 ve 08455
- Doğrulama: 04043, 04908, 06995, 08219 ve 08378
- Test: 04015, 04936, 05121, 06426 ve 07910
Bir dosyanın adresi kaydın numarası ve dosyanın uzantısıyla oluşturulmaktadır; örneğin 04015
kaydının vuru dosyası şu adrestedir:
https://physionet.org/files/afdb/1.0.0/04015.qrs
Dosyalar, PhysioNet'te kullanılan WFDB biçimindedir ve örnekleme hızı saniyede 250 örnektir. Vuru
dosyasındaki her notasyon, kayıt cihazıyla bulunan bir vurudur. Ritim notasyonunda ritmin değiştiği
yerler (AFIB, (AFL, (J ve (N metinleriyle işaretlenmiştir; bir AF atağı (AFIB notasyonundan bir
sonraki ritim notasyonuna, sonraki notasyon yoksa son vuruya kadar sürmektedir.
2. Her kaydı ilk vurudan başlayarak 60 saniyelik pencerelere böl; son pencere son vurudan en az 60
saniye önce başlasın. Her pencerede, ikinci vurusu pencerenin içinde kalan RR aralıklarını (ardışık
iki vurunun zaman farkı, saniye) al. 20'den az aralığı olan ya da 3 saniyeden uzun bir aralık içeren
dakikaları dışarıda bırak. Dakikanın yarısından fazlası AF atakları içinde kalıyorsa dakika AF
sayılsın (1), değilse 0. Her dakika için dört sayı hesapla: Kalp hızı = 60 / ortalama aralık; CV =
aralıkların standart sapması (n − 1 ile) / ortalama aralık; RMSSD/RR = ardışık farkların karelerinin
ortalamasının karekökü / ortalama aralık; pNN50 = mutlak değeri 0,05 saniyeden büyük ardışık
farkların payı. Model (sürüm 1.0): Eğitim kayıtlarındaki dakikalarla bir lojistik regresyon kur
(düzenlileştirme için C = 1). Girdiler kalp hızı, CV'nin doğal logaritması, RMSSD/RR'nin doğal
logaritması ve pNN50 olsun; her girdiyi eğitim dakikalarındaki ortalama ve standart sapmayla z
değerine çevir. Eşik: Doğrulama dakikalarında, AF dakikalarının en az yüzde 95'inin olasılığı eşiğe
eşit ya da eşikten büyük olacak biçimde, 0,05 ile 0,95 arasında 0,01'lik adımlarla seçilebilecek en
yüksek eşiği bul.
3. 08219 kaydının sinyal dosyasını da afdb klasörüne indir (yaklaşık 27,6 MB; dosya varsa yeniden
indirme):
https://physionet.org/files/afdb/1.0.0/08219.dat
Dosya WFDB biçimindedir: İki EKG sinyali, saniyede 250 örnek ve 212 biçiminde 12 bitlik değerler;
200 birim 1 mV'tur. Kaydın başlangıcından itibaren 10.800. ile 14.400. saniyeler arasındaki ikinci
sinyali milivolt olarak oku, mV adlı tek bir sütunla ve üç ondalıkla ecg_08219_0300.csv dosyasına
yaz ve dosyayı yeniden oku: Bu, yüklenen EKG'dir.
4. Yüklenen EKG'de R tepelerini şu adımlarla bul: 5-15 Hz bant geçiren, 2. dereceden Butterworth
filtresi (ileri ve geri uygulanan, sıfır fazlı); filtrelenmiş sinyalin eğiminin (saniye başına)
karesi; 150 ms'lik hareketli ortalama; yüksekliği bu ortalamanın yüzde 99'luk değerinin 0,3 katını
aşan ve birbirinden en az 250 ms uzak tepeler. Her tepeyi, filtrelenmiş sinyalde 75 ms içindeki en
büyük mutlak değerin yerine taşı. Tepelerin zamanlarına 10.800 saniye ekle.
5. Bu vuru zamanlarından dakikaları ve dört sayıyı hesapla; AF atakları 08219 kaydının ritim
notasyonundan gelsin. Her dakikanın olasılığını sürüm 1.0 ile hesapla, dakikaların başlangıç
saniyesini (start_s), dört sayıyı, AF değerini ve olasılığı içeren tabloyu upload_minutes adıyla
sakla ve alarm ataklarını başlangıç saatleri ve uzunluklarıyla yazdır.
6. Başlangıcı 12.168. saniyeye (3,38 saat) en yakın dakika için her sayının katkısını hesapla:
Katkı, sayının z değeri çarpı katsayısıdır (CV ve RMSSD/RR için logaritmanın z değeri). Katkıları
sayıların adlarıyla contributions adlı bir sözlükte, modelin sabit terimini intercept adıyla ve
dakikanın olasılığını p_minute adıyla sakla; katkıların sabit terimle toplamını ve olasılığı yazdır.
```

**Beklenen sonuç.** Yüklenen saatte 50 ile 60 arasında dakika incelenmektedir ve katkılar sabit terimle birlikte dakikanın log-odds değerini vermektedir (upload_minutes, contributions, intercept ve p_minute; eğitimde verilen kodda 56 dakika, 3,38. saatteki dakika için 4,02 log-odds değeri ve 0,982 olasılık).

## Durak 3: Sürümler, hekimin kararı ve veri gizliliği

### Uygulama 3.1: Sürümler: Örnek entropisi ve 1.1 sürümü

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 6](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-6)

#### Prompt 3.1: Sürüm 1.1 ve iki sürümün karşılaştırması

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PhysioNet'teki MIT-BIH Atriyal Fibrilasyon Veri Tabanı'ndan (AFDB) 25 kaydın başlık (.hea), vuru
(.qrs) ve ritim notasyonu (.atr) dosyalarını afdb klasörüne indir; dosyalar varsa yeniden indirme.
Kayıtların numaraları ve kümeleri şöyledir:
- Eğitim: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215, 08405,
08434 ve 08455
- Doğrulama: 04043, 04908, 06995, 08219 ve 08378
- Test: 04015, 04936, 05121, 06426 ve 07910
Bir dosyanın adresi kaydın numarası ve dosyanın uzantısıyla oluşturulmaktadır; örneğin 04015
kaydının vuru dosyası şu adrestedir:
https://physionet.org/files/afdb/1.0.0/04015.qrs
Dosyalar, PhysioNet'te kullanılan WFDB biçimindedir ve örnekleme hızı saniyede 250 örnektir. Vuru
dosyasındaki her notasyon, kayıt cihazıyla bulunan bir vurudur. Ritim notasyonunda ritmin değiştiği
yerler (AFIB, (AFL, (J ve (N metinleriyle işaretlenmiştir; bir AF atağı (AFIB notasyonundan bir
sonraki ritim notasyonuna, sonraki notasyon yoksa son vuruya kadar sürmektedir.
2. Her kaydı ilk vurudan başlayarak 60 saniyelik pencerelere böl; son pencere son vurudan en az 60
saniye önce başlasın. Her pencerede, ikinci vurusu pencerenin içinde kalan RR aralıklarını (ardışık
iki vurunun zaman farkı, saniye) al. 20'den az aralığı olan ya da 3 saniyeden uzun bir aralık içeren
dakikaları dışarıda bırak. Dakikanın yarısından fazlası AF atakları içinde kalıyorsa dakika AF
sayılsın (1), değilse 0. Her dakika için dört sayı hesapla: Kalp hızı = 60 / ortalama aralık; CV =
aralıkların standart sapması (n − 1 ile) / ortalama aralık; RMSSD/RR = ardışık farkların karelerinin
ortalamasının karekökü / ortalama aralık; pNN50 = mutlak değeri 0,05 saniyeden büyük ardışık
farkların payı. Her dakikanın örnek entropisini de hesapla (m = 1 aralık, tolerans r = 0,03 saniye):
B, dakikanın son aralığı dışındaki aralıklar arasında farkı en fazla r olan aralık çiftlerinin
sayısıdır (bir aralık kendisiyle karşılaştırılmaz, her çift bir kez sayılır). A, art arda iki
aralıktan oluşan bütün diziler arasında, birinci aralıkları da ikinci aralıkları da en fazla r
farklı olan dizi çiftlerinin sayısıdır. Örnek entropisi ln(B / A) olsun; A sıfırsa A yerine 1
kullan, B sıfırsa değer dakikadaki aralık sayısının doğal logaritması olsun.
3. Model (sürüm 1.0): Eğitim kayıtlarındaki dakikalarla bir lojistik regresyon kur (düzenlileştirme
için C = 1). Girdiler kalp hızı, CV'nin doğal logaritması, RMSSD/RR'nin doğal logaritması ve pNN50
olsun; her girdiyi eğitim dakikalarındaki ortalama ve standart sapmayla z değerine çevir. Eşik:
Doğrulama dakikalarında, AF dakikalarının en az yüzde 95'inin olasılığı eşiğe eşit ya da eşikten
büyük olacak biçimde, 0,05 ile 0,95 arasında 0,01'lik adımlarla seçilebilecek en yüksek eşiği bul.
Ardından sürüm 1.1'i aynı biçimde kur; tek fark, girdilere örnek entropisinin (doğrudan, logaritması
alınmadan) eklenmesidir. Sürüm 1.1 için eşiği aynı kuralla seç ve threshold_11 adıyla sakla.
4. Olasılığı eşiğe eşit ya da eşikten büyük olan dakikalar alarm vermektedir; dakikalar sırasıyla
ele alındığında art arda gelen alarm dakikaları bir alarm atağı oluşturmaktadır. İçinde hiç AF
dakikası olmayan atak, yanlış alarm atağıdır. İki sürümü önce doğrulama, sonra test dakikalarında
yan yana bir tabloda karşılaştır: AUC, duyarlılık, özgüllük, pozitif öngörü değeri, alarm atakları
ve yanlış alarm atakları (atakları her kayıtta ayrı say ve topla). Sürüm 1.1 ile doğrulama
kayıtlarında görülen yanlış alarm ataklarının toplamını false_11 adıyla sakla.
```

**Beklenen sonuç.** 1.1 sürümünün eşiği 0,20 ile 0,35 arasındadır ve doğrulama kayıtlarındaki yanlış alarm atakları 99'un altına inmektedir (threshold_11 ve false_11; eğitimde verilen kodda 0,28 ve 69).

### Uygulama 3.2: Hekimin kararı: Alarm atakları, otomasyon yanlılığı ve karar günlüğü

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-7)

#### Prompt 3.2: Karar günlüğü ve şeritsiz onaylar

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PhysioNet'teki MIT-BIH Atriyal Fibrilasyon Veri Tabanı'ndan (AFDB) 25 kaydın başlık (.hea), vuru
(.qrs) ve ritim notasyonu (.atr) dosyalarını afdb klasörüne indir; dosyalar varsa yeniden indirme.
Kayıtların numaraları ve kümeleri şöyledir:
- Eğitim: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215, 08405,
08434 ve 08455
- Doğrulama: 04043, 04908, 06995, 08219 ve 08378
- Test: 04015, 04936, 05121, 06426 ve 07910
Bir dosyanın adresi kaydın numarası ve dosyanın uzantısıyla oluşturulmaktadır; örneğin 04015
kaydının vuru dosyası şu adrestedir:
https://physionet.org/files/afdb/1.0.0/04015.qrs
Dosyalar, PhysioNet'te kullanılan WFDB biçimindedir ve örnekleme hızı saniyede 250 örnektir. Vuru
dosyasındaki her notasyon, kayıt cihazıyla bulunan bir vurudur. Ritim notasyonunda ritmin değiştiği
yerler (AFIB, (AFL, (J ve (N metinleriyle işaretlenmiştir; bir AF atağı (AFIB notasyonundan bir
sonraki ritim notasyonuna, sonraki notasyon yoksa son vuruya kadar sürmektedir.
2. Her kaydı ilk vurudan başlayarak 60 saniyelik pencerelere böl; son pencere son vurudan en az 60
saniye önce başlasın. Her pencerede, ikinci vurusu pencerenin içinde kalan RR aralıklarını (ardışık
iki vurunun zaman farkı, saniye) al. 20'den az aralığı olan ya da 3 saniyeden uzun bir aralık içeren
dakikaları dışarıda bırak. Dakikanın yarısından fazlası AF atakları içinde kalıyorsa dakika AF
sayılsın (1), değilse 0. Her dakika için dört sayı hesapla: Kalp hızı = 60 / ortalama aralık; CV =
aralıkların standart sapması (n − 1 ile) / ortalama aralık; RMSSD/RR = ardışık farkların karelerinin
ortalamasının karekökü / ortalama aralık; pNN50 = mutlak değeri 0,05 saniyeden büyük ardışık
farkların payı. Model (sürüm 1.0): Eğitim kayıtlarındaki dakikalarla bir lojistik regresyon kur
(düzenlileştirme için C = 1). Girdiler kalp hızı, CV'nin doğal logaritması, RMSSD/RR'nin doğal
logaritması ve pNN50 olsun; her girdiyi eğitim dakikalarındaki ortalama ve standart sapmayla z
değerine çevir. Eşik: Doğrulama dakikalarında, AF dakikalarının en az yüzde 95'inin olasılığı eşiğe
eşit ya da eşikten büyük olacak biçimde, 0,05 ile 0,95 arasında 0,01'lik adımlarla seçilebilecek en
yüksek eşiği bul.
3. Modeli af_model_v1.0.0.json adlı bir JSON dosyasına yaz. Dosyadaki sözlüğün anahtarları şunlar
olsun: name ("RR aralıklarından AF"), version ("1.0.0"), features (["hr", "cv", "rmssd", "pnn50"]),
mean ve sd (her sayının eğitim dakikalarındaki ortalaması ve standart sapması; cv ve rmssd için
logaritmanın), coef (her sayının katsayısı), intercept ve threshold. Anahtarları alfabetik sıraya
koy ve dosyanın metninin SHA-256 özetini (64 onaltılık basamak) hesapla. Özeti digest adıyla sakla.
4. Olasılığı eşiğe eşit ya da eşikten büyük olan dakikalar alarm vermektedir; dakikalar sırasıyla
ele alındığında art arda gelen alarm dakikaları bir alarm atağı oluşturmaktadır. İçinde hiç AF
dakikası olmayan atak, yanlış alarm atağıdır. Doğrulama kayıtlarındaki bütün alarm ataklarını,
hekimin inceleyeceği bir tabloda review adıyla sakla. Tabloda şu sütunlar yer alsın: record, start_h
(atağın ilk dakikasının başlangıcı, saat cinsinden), minutes (atağın dakika sayısı), highest_p
(ataktaki en yüksek olasılık), af_minutes (ataktaki AF dakikaları) ve false (atakta hiç AF dakikası
yoksa True).
5. Hekimin her atağın EKG şeridini açtığını ve notasyonla aynı kararı verdiğini varsay: İçinde AF
dakikası olan atak "confirmed", olmayan atak "rejected" kararını alsın; gerekçe sırasıyla "P dalgası
olmayan düzensiz RR" ya da "AF değil" olsun.
6. Her karar için şu alanları taşıyan bir satır oluştur: time (kararın zamanı, ISO 8601 ve saat
dilimiyle), record, start_h, decision, reason, physician ("dr-demo"), version (modelin sürümü) ve
sha256 (dosyanın özeti). Satırları decision_log.csv dosyasına yaz ve tabloyu decision_log adıyla
sakla.
7. Her kayıt için reddedilen atakların payını yazdır. Ayrıca hekim yalnızca en yüksek olasılığı
0,9'un altında olan atakların şeridini açıp ötekileri şeritsiz onaylasaydı, kaç yanlış alarm
atağının onaylanacağını hesapla ve blind_confirmed adıyla sakla.
```

**Beklenen sonuç.** Karar günlüğünde her alarm atağı için bir satır bulunmaktadır, reddedilen ataklar yanlış ataklarla aynı sayıdadır ve şeritsiz onaylanan yanlış ataklar doğru sayılmıştır (review, decision_log ve blind_confirmed; eğitimde verilen kodda 178 karar, 99 ret ve 32 atak).

### Uygulama 3.3: Takma adlar, verilerin en aza indirilmesi ve erişim kaydı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-3-3-prompt) · [Ders sayfasında Konu 9](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-9)

#### Prompt 3.3: Takma adlı ve en aza indirilmiş istek

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PhysioNet'teki MIT-BIH Atriyal Fibrilasyon Veri Tabanı'ndan (AFDB) 07910 numaralı kaydın başlık
ve vuru dosyalarını afdb klasörüne indir; dosyalar varsa yeniden indirme. Vuru dosyası şu
adrestedir; başlık dosyasının adresi aynıdır, yalnızca uzantısı .hea'dır:
https://physionet.org/files/afdb/1.0.0/07910.qrs
Dosyalar, PhysioNet'te kullanılan WFDB biçimindedir ve örnekleme hızı saniyede 250 örnektir. Vuru
dosyasındaki her notasyon bir vurudur; vuruların zamanlarını saniye olarak oku.
2. Merkezi istasyonun dışa aktardığı bir dosyayı taklit eden ve uydurma kimlik bilgileri taşıyan bir
sözlük oluştur ve export adıyla sakla. Alanları şunlardır: name ("Örnek Hasta"), national_id
("12345678901"), birth_date ("1950-03-14"), ward ("Kardiyoloji, telemetri"), bed ("T-4"),
recording_start ("2026-11-17T21:00:00+03:00") ve beats_unix_s (vuru zamanlarına 1763402400 eklenerek
elde edilen Unix zamanları, üç ondalıkla).
3. Anahtar olarak course-example-key metninin baytlarını kullan ve KEY adıyla sakla. Hastanın takma
adını, national_id değerinin bu anahtarla hesaplanan HMAC-SHA256 özetinin ilk 12 onaltılık
basamağının başına "P-" ekleyerek oluştur ve pseudonym adıyla sakla.
4. Servisin isteğini yalnızca iki alanla oluştur: patient_id olarak takma ad ve beat_times_s olarak
ilk vuruya göre saniye cinsinden vuru zamanları (üç ondalıkla). İsteği service_request adıyla sakla.
5. Bir metinde doğrudan tanımlayıcı arayan bir denetim yaz: Dışa aktarımdaki ad, art arda 11 rakam
ve 19 ya da 20 ile başlayan, yıl-ay-gün biçiminde bir tarih (örneğin 1950-03-14). İsteğin JSON
metnini ve dışa aktarımın kimlik alanlarının (beats_unix_s dışındaki alanlar) JSON metnini bu
denetimle tara ve iki sonucu yan yana yazdır.
```

**Beklenen sonuç.** İstekte yalnızca takma ad ve sıfırdan başlayan vuru zamanları bulunmaktadır; yapılan denetimde istekte hiçbir tanımlayıcıya rastlanmamaktadır (service_request, export ve KEY; eğitimde verilen kodda P-00855e31e93e takma adı ve 36.599 vuru zamanı).

## Haftanın projesi: Kullanıcı test oturumu: Geri bildirimlerle CDSS prototipini iyileştirme

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PhysioNet'teki MIT-BIH Atriyal Fibrilasyon Veri Tabanı'ndan (AFDB) 25 kaydın başlık (.hea), vuru
(.qrs) ve ritim notasyonu (.atr) dosyalarını afdb klasörüne indir; dosyalar varsa yeniden indirme.
Kayıtların numaraları ve kümeleri şöyledir:
- Eğitim: 00735, 03665, 04048, 04126, 04746, 05091, 05261, 06453, 07162, 07859, 07879, 08215, 08405,
08434 ve 08455
- Doğrulama: 04043, 04908, 06995, 08219 ve 08378
- Test: 04015, 04936, 05121, 06426 ve 07910
Bir dosyanın adresi kaydın numarası ve dosyanın uzantısıyla oluşturulmaktadır; örneğin 04015
kaydının vuru dosyası şu adrestedir:
https://physionet.org/files/afdb/1.0.0/04015.qrs
Dosyalar, PhysioNet'te kullanılan WFDB biçimindedir ve örnekleme hızı saniyede 250 örnektir. Vuru
dosyasındaki her notasyon, kayıt cihazıyla bulunan bir vurudur. Ritim notasyonunda ritmin değiştiği
yerler (AFIB, (AFL, (J ve (N metinleriyle işaretlenmiştir; bir AF atağı (AFIB notasyonundan bir
sonraki ritim notasyonuna, sonraki notasyon yoksa son vuruya kadar sürmektedir.
2. Her kaydı ilk vurudan başlayarak 60 saniyelik pencerelere böl; son pencere son vurudan en az 60
saniye önce başlasın. Her pencerede, ikinci vurusu pencerenin içinde kalan RR aralıklarını (ardışık
iki vurunun zaman farkı, saniye) al. 20'den az aralığı olan ya da 3 saniyeden uzun bir aralık içeren
dakikaları dışarıda bırak. Dakikanın yarısından fazlası AF atakları içinde kalıyorsa dakika AF
sayılsın (1), değilse 0. Her dakika için dört sayı hesapla: Kalp hızı = 60 / ortalama aralık; CV =
aralıkların standart sapması (n − 1 ile) / ortalama aralık; RMSSD/RR = ardışık farkların karelerinin
ortalamasının karekökü / ortalama aralık; pNN50 = mutlak değeri 0,05 saniyeden büyük ardışık
farkların payı. Her dakikanın örnek entropisini de hesapla (m = 1 aralık, tolerans r = 0,03 saniye):
B, dakikanın son aralığı dışındaki aralıklar arasında farkı en fazla r olan aralık çiftlerinin
sayısıdır (bir aralık kendisiyle karşılaştırılmaz, her çift bir kez sayılır). A, art arda iki
aralıktan oluşan bütün diziler arasında, birinci aralıkları da ikinci aralıkları da en fazla r
farklı olan dizi çiftlerinin sayısıdır. Örnek entropisi ln(B / A) olsun; A sıfırsa A yerine 1
kullan, B sıfırsa değer dakikadaki aralık sayısının doğal logaritması olsun.
3. Model (sürüm 1.0): Eğitim kayıtlarındaki dakikalarla bir lojistik regresyon kur (düzenlileştirme
için C = 1). Girdiler kalp hızı, CV'nin doğal logaritması, RMSSD/RR'nin doğal logaritması ve pNN50
olsun; her girdiyi eğitim dakikalarındaki ortalama ve standart sapmayla z değerine çevir. Eşik:
Doğrulama dakikalarında, AF dakikalarının en az yüzde 95'inin olasılığı eşiğe eşit ya da eşikten
büyük olacak biçimde, 0,05 ile 0,95 arasında 0,01'lik adımlarla seçilebilecek en yüksek eşiği bul.
Ardından sürüm 1.1'i aynı biçimde kur; tek fark, girdilere örnek entropisinin (doğrudan, logaritması
alınmadan) eklenmesidir. Sürüm 1.1 için eşiği aynı kuralla seç. Her modeli bir JSON dosyasına yaz
(af_model_v1.0.0.json ve af_model_v1.1.0.json). Dosyadaki sözlüğün anahtarları şunlar olsun: name
("RR aralıklarından AF"), version ("1.0.0" ya da "1.1.0"), features (sayıların adları: hr, cv,
rmssd, pnn50 ve sürüm 1.1'de sampen), mean ve sd (her sayının eğitim dakikalarındaki ortalaması ve
standart sapması; cv ve rmssd için logaritmanın), coef (her sayının katsayısı), intercept ve
threshold. Anahtarları alfabetik sıraya koy ve dosyanın metninin SHA-256 özetini (64 onaltılık
basamak) her dosya için hesapla.
4. Sanal klinikte telemetri servisindeki hasta tablosunu ve olay tablosunu indir; dosyalar varsa
yeniden indirme. Tablolar şu adreslerdedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/telemetry/ward.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/telemetry/events.csv
Hasta tablosunda her satır bir hastadır (patient_id) ve beats_file sütunu hastanın vuru dosyasının
yolunu vermektedir. Bir vuru dosyasının adresi, bu yolun şu adresin sonuna eklenmesiyle
oluşturulmaktadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/
Örneğin VC-0347 numaralı hastanın vuru dosyası şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/telemetry/VC-0347_beats.csv
Dört vuru dosyasını indir. Vuru dosyalarında time_s sütunu, kaydın 08:00'deki başlangıcından
itibaren saniye cinsinden vuru zamanlarını vermektedir. Olay tablosunda her satır bir dönemdir:
patient_id, event (af ya da noise), start_s ve end_s (saniye) ile start_clock ve end_clock (saat).
Her hastanın dakikalarını yukarıdaki gibi hesapla; AF atakları olay tablosunda event değeri af olan
dönemlerden gelsin.
5. Olasılığı eşiğe eşit ya da eşikten büyük olan dakikalar alarm vermektedir; dakikalar sırasıyla
ele alındığında art arda gelen alarm dakikaları bir alarm atağı oluşturmaktadır. İçinde hiç AF
dakikası olmayan atak, yanlış alarm atağıdır. Her sürüm (version sütununda "1.0.0" ya da "1.1.0") ve
her hasta için AF dakikalarını, alarm dakikalarını, alarm ataklarını (episodes), yanlış alarm
ataklarını ve yanlış alarm dakikalarını bir tabloda topla ve workload adıyla sakla. Her alarm atağı
için bir karar satırı oluştur ve satırları decision_log_ward.csv dosyasına yaz: Atakta AF dakikası
varsa "confirmed", yoksa "rejected"; reddin gerekçesi VC-0347 için "atriyal erken vurular", VC-0733
için "elektrot gürültüsü" olsun.
6. VC-0128 numaralı hastanın 13:00 ile 14:00 arasındaki EKG'sini indir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/telemetry/VC-0128_ecg_1300.csv
Dosyada saniyede 250 örnekle mV adlı tek bir sütun bulunmaktadır. R tepelerini şu adımlarla bul:
5-15 Hz bant geçiren, 2. dereceden Butterworth filtresi (ileri ve geri uygulanan, sıfır fazlı);
filtrelenmiş sinyalin eğiminin (saniye başına) karesi; 150 ms'lik hareketli ortalama; yüksekliği bu
ortalamanın yüzde 99'luk değerinin 0,3 katını aşan ve birbirinden en az 250 ms uzak tepeler. Her
tepeyi, filtrelenmiş sinyalde 75 ms içindeki en büyük mutlak değerin yerine taşı ve tepelerin
zamanlarına 18.000 saniye ekle. Bu vuruların kaçının kayıt cihazıyla bulunan bir vuruya 50 ms'den
yakın olduğunu yazdır; bu saatin dakikalarını hesapla ve sürüm 1.1 ile ilk alarm dakikasının saatini
yazdır.
7. VC-0128 numaralı hastanın 24 saatlik sonucunu sürüm 1.1 ile hesapla ve HL7 FHIR R4 kurallarına
uyan bir Bundle olarak case_report adıyla sakla: resourceType "Bundle", type "collection" ve entry
listesinde sırasıyla Device (model, sürümü ve dosyasının özeti), Observation (AF yükü, % birimiyle
ve http://unitsofmeasure.org sistemiyle), DiagnosticReport ve Provenance. Kardiyoloğun onayından
sonraki raporu yaz: Observation ve DiagnosticReport kaynaklarının status alanı "final" olsun,
DiagnosticReport kaynağında performer ve Provenance kaynağında doğrulayıcı (verifier) olarak
"Practitioner/dr-demo" yer alsın ve DiagnosticReport, SNOMED CT'deki 49436004 koduyla (atriyal
fibrilasyon) bir conclusionCode taşısın.
8. İyileştirme (sürüm 1.2): Sürüm 1.1'deki modeli ve eşiği koru; aralarında en fazla iki alarmsız
dakika bulunan alarm ataklarını tek bir atak olarak göster. Sürüm 1.1 ile 1.2'yi doğrulama
kayıtlarında, serviste ve test kayıtlarında alarm atakları, yanlış alarm atakları ve gösterilen
atakların içinde kalan AF dakikalarının payı bakımından karşılaştır.
```

**Beklenen sonuç.** Hekimin 24 saatte incelediği alarm atakları workload adlı tabloda, VC-0128 numaralı hastanın raporu da case_report adlı Bundle'da yer almaktadır (eğitimde verilen kodda 1.0 sürümüyle 81, 1.1 sürümüyle 15 alarm atağı; rapor final durumundadır).

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
