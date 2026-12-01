# 10. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[10. hafta](README.md) · [English](../../en/week-10/PROMPTS.md)

Bu dosyada 10. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her prompt, verinin indirilmesinden sonuca kadar uygulamanın tamamını bir YZ aracına yazdırmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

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
1. Bellekte bu bölümün ilk hücresinin tanımladığı şunlar bulunmaktadır: RECORDS (AFDB'nin 25
kaydının adları),
SET (her kaydın training, validation ya da test kümesi), beats(record) (vuruların zamanları, saniye)
ve
af_episodes(record) (uzmanların işaretlediği AF ataklarının başlangıç ve bitiş zamanları, saniye).
2. Her kaydı, ilk vurudan başlayarak bir dakikalık pencerelere böl ve her pencerede sonu o dakikada
olan RR
aralıklarını al. 20'den az aralığı olan ya da 3 saniyeden uzun bir aralık içeren dakikaları dışarıda
bırak.
Dakikanın yarısından fazlası bir AF atağının içindeyse af 1, değilse 0 olsun.
3. Her dakika için dört sayı hesapla: hr = 60 / ortalama aralık, cv = standart sapma (ddof=1) /
ortalama,
rmssd = ardışık farkların karelerinin ortalamasının karekökü / ortalama ve pnn50 = 0,05 saniyeden
büyük ardışık
farkların payı.
4. Eğitim dakikalarında bir LogisticRegression(max_iter=3000) kur: cv ve rmssd'nin logaritmasını al,
dört sayıyı
eğitim dakikalarının ortalaması ve standart sapmasıyla z değerine çevir.
5. Doğrulama dakikalarında, AF dakikalarının en az yüzde 95'ini bulan en yüksek eşiği 0,05 ile 0,95
arasında
0,01'lik adımlarla seç ve threshold adıyla sakla. Doğrulama AUC değerini auc_validation adıyla
sakla.
6. Her doğrulama kaydı için alarm dakikalarının ardışık dizilerini, yani alarm ataklarını say;
içinde hiç AF
dakikası olmayan atakları yanlış alarm atağı olarak ayrıca say ve kayıt başına bir tablo yazdır.
```

**Beklenen sonuç.** Eşik 0,30 ile 0,45 arasındadır ve doğrulama kayıtlarındaki AUC değeri 0,93 ile 0,96 arasındadır (threshold ve auc_validation; eğitimin kodunda 0,37 ve 0,945).

### Uygulama 1.2: Model dosyası, parmak izi ve Streamlit ile web arayüzü

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-2)

#### Prompt 1.2: Model dosyasını okuyan bir web arayüzü

```text
Streamlit ile bir web arayüzü yazan tek bir kod hücresi yaz; hücre %%writefile app_af.py satırıyla
başlasın.
1. Çalışma klasöründe af_model_v1.0.0.json dosyası vardır: Bir JSON sözlüğüdür; anahtarları name,
version, features
(["hr", "cv", "rmssd", "pnn50"]), mean ve sd (her sayının ortalaması ve standart sapması), coef (her
sayının
katsayısı), intercept ve threshold'dur. Dosyayı oku ve metninin SHA-256 özetini hesapla.
2. Kenar çubuğunda bir selectbox, beats klasöründeki beats_KAYIT.csv dosyalarının KAYIT kısmını
listelesin.
Dosyalarda time_s sütunu vuruların zamanlarını saniye olarak içermektedir. Kenar çubuğunda sürümü,
eşiği ve
SHA-256 özetinin ilk 12 basamağını da yaz.
3. Seçilen kaydı ilk vurudan başlayarak bir dakikalık pencerelere böl; her pencerede sonu o dakikada
olan RR
aralıklarını al ve 20'den az aralığı olan ya da 3 saniyeden uzun bir aralık içeren dakikaları
dışarıda bırak.
4. Her dakika için hr = 60 / ortalama, cv = standart sapma (ddof=1) / ortalama, rmssd = ardışık
farkların
karelerinin ortalamasının karekökü / ortalama ve pnn50 = 0,05 saniyeden büyük ardışık farkların payı
sayılarını
hesapla. cv ve rmssd'nin logaritmasını al, z değerlerini dosyadaki mean ve sd ile bul ve olasılığı
1 / (1 + exp(−(intercept + katsayılar · z))) ile hesapla. Olasılığı eşiğe eşit ya da eşikten büyük
olan dakikalar alarm
dakikasıdır; ardışık alarm dakikaları bir alarm atağıdır.
5. Sayfada sırasıyla üç st.metric göster: "AF yükü" (alarm dakikalarının yüzdesi, bir ondalıkla ve
"%" ile),
"Alarm atakları" ve "İncelenen dakika". Altında olasılığı ve eşiği bir st.line_chart ile, alarm
ataklarını da bir
tablo olarak göster.
```

**Beklenen sonuç.** Sayfa hatasız çalışmaktadır ve kenar çubuğunda 08219 kaydı seçildiğinde ilk metrik AF yükünü yüzde 62,4 olarak göstermektedir (app_af.py; eğitimin kodunda da yüzde 62,4).

## Durak 2: Prototipin iş akışına bağlanması: FHIR raporu, tahmin servisi ve mini proje

### Uygulama 2.1: Raporun HL7 FHIR kaynakları olarak yazılması

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-3)

#### Prompt 2.1: Raporun dört kaynağı

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Bellekte bu bölümün ilk hücresinin tanımladığı şunlar bulunmaktadır: model (name ve version
anahtarları olan bir
sözlük), digest (model dosyasının SHA-256 parmak izi, metin) ve result (start, end, burden_percent
ve text
anahtarları olan bir sözlük).
2. HL7 FHIR R4 kurallarına uyan ve bundle adıyla saklanan bir Bundle sözlüğü oluştur: resourceType
"Bundle",
type "collection", entry listesinde dört kaynak; her girdinin fullUrl'si
"http://example.org/fhir/Tür/kimlik" olsun.
3. Device (id "af-rr"): deviceName'de modelin adı, version'da sürümü, note'ta "SHA-256 " ve parmak
izi.
4. Observation (id "af-burden"): status "preliminary", code metni "AF yükü", subject
"Patient/AFDB-07910",
valueQuantity'de result["burden_percent"] değeri, unit "%", system "http://unitsofmeasure.org", code
"%",
device referansı "Device/af-rr" ve effectivePeriod'da result'taki start ile end.
5. DiagnosticReport (id "af-report"): status "preliminary", aynı subject, issued olarak şimdiki
zaman (ISO 8601),
result listesinde "Observation/af-burden" referansı ve conclusion olarak result["text"].
6. Provenance (id "af-provenance"): target "DiagnosticReport/af-report", recorded şimdiki zaman,
agent listesinde
type metni "author" ve who referansı "Device/af-rr" olan bir öğe. Paketi json.dumps ile girintili
yazdır.
```

**Beklenen sonuç.** Bundle Device, Observation, DiagnosticReport ve Provenance kaynaklarından oluşmaktadır, bütün referanslar çözülmektedir ve preliminary durumundaki Observation AF yükünü UCUM birimiyle taşımaktadır (bundle; eğitimin kodunda yüzde 13,7).

### Uygulama 2.2: Gerçek zamanlı tahmin servisi

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-4)

#### Prompt 2.2: Bir tahmin servisi ve ilk isteği

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Bellekte bu bölümün ilk hücresinin tanımladığı şunlar bulunmaktadır: predict(request, model,
digest) fonksiyonu
(request, patient_id ve beat_times_s anahtarları olan bir sözlüktür; fonksiyon cevabı bir sözlük
olarak
döndürmektedir), model, digest ve beats_07910 (07910 kaydının vuru zamanları, saniye, liste).
2. Python'un standart kütüphanesindeki http.server ile bir tahmin servisi yaz: POST /predict
isteğinin gövdesini
JSON olarak oku, predict ile cevabı hesapla ve cevabı JSON olarak, Content-Type application/json
başlığıyla geri
gönder. Başka bir adrese gelen istek 404, okunamayan bir istek 400 durum kodu alsın.
3. Sunucuyu 127.0.0.1 adresinde, 0 portuyla (boş bir port) ThreadingHTTPServer olarak bir thread
içinde başlat.
4. urllib.request ile servise {"patient_id": "AFDB-07910", "beat_times_s": beats_07910} isteğini
gönder; istek bu
bilgisayarda kalsın diye urllib.request.build_opener(urllib.request.ProxyHandler({})) ile
oluşturulan bir açıcı kullan.
Cevabı service_answer adıyla sakla ve episodes dışındaki alanlarını yazdır. Sonunda sunucuyu
server.shutdown() ile durdur.
```

**Beklenen sonuç.** Servis 07910 kaydı için yüzde 13,7 AF yükü, 3 alarm atağı ve modelin parmak izini döndürmektedir (service_answer; eğitimin kodunda 4, 29 ve 49 dakikalık ataklar).

### Uygulama 2.3: Mini proje: AF tespit CDSS: EKG yükle → model tahmin eder → SHAP açıklama gösterir → rapor üretir

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-2-3-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-5)

#### Prompt 2.3: Yüklenen bir EKG'den alarm ataklarına ve açıklamaya

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Bellekte bu bölümün ilk hücresinin tanımladığı şunlar bulunmaktadır: r_peaks(signal, fs) (R
tepelerinin örnek
numaraları), minutes_of(beat_s, episodes, record) (bir dakikalık pencereler: start_s, rr, af_share
sütunları),
four_numbers(rr), af_probability(model, table), alarm_episodes(alarm), af_episodes(record),
design(table, names),
model (features, mean, sd, coef, intercept ve threshold anahtarlarıyla), FS = 250 ve
read_strip(record, start_s, seconds).
2. read_strip("08219", 10800, 3600) ile kaydın üçüncü saatini oku, ikinci sinyali (sütun 1) üç
ondalıkla mV sütunlu
ecg_08219_0300.csv dosyasına yaz ve dosyayı yeniden oku: Bu, yüklenen EKG'dir.
3. r_peaks ile vuruları bul ve 10800 saniyeyi ekle. minutes_of(beats, af_episodes("08219"), "08219")
ile dakikaları,
four_numbers ile sayıları, af_probability ile olasılıkları hesapla; af_share 0,5'ten büyükse af 1
olsun. Tabloyu
upload_minutes adıyla sakla ve alarm ataklarını başlangıç saati ve uzunluklarıyla yazdır.
4. Başlangıcı 3,38 saate en yakın dakika için her sayının katkısını hesapla: design ile
logaritmaları al,
model["mean"] ve model["sd"] ile z değerini bul, katsayıyla çarp. Katkıları contributions adlı bir
sözlükte sakla,
sabit terimle toplamlarını ve dakikanın olasılığını yazdır.
```

**Beklenen sonuç.** Yüklenen saatte 50 ile 60 arasında dakika incelenmektedir ve katkılar sabit terimle birlikte dakikanın log-odds değerini vermektedir (upload_minutes ve contributions; eğitimin kodunda 56 dakika, 3,38. saatteki dakika için 4,02 log-odds değeri ve 0,982 olasılık).

## Durak 3: Sürümler, hekimin kararı ve veri gizliliği

### Uygulama 3.1: Sürümler: Örnek entropisi ve 1.1 sürümü

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 6](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-6)

#### Prompt 3.1: Sürüm 1.1 ve iki sürümün karşılaştırması

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Bellekte bu bölümün ilk hücresinin tanımladığı şunlar bulunmaktadır: minutes tablosu (her dakika
için record, rr
(RR aralıkları dizisi), af, set ve hr, cv, rmssd, pnn50 sütunları), sample_entropy(rr),
fit_model(names, version,
training), af_probability(model, table), choose_threshold(p, y) ve by_record(table, p, threshold)
(her kayıt için
episodes ve false_episodes sütunları olan bir tablo) fonksiyonları ve sürüm 1.0 olan model.
2. Her dakikanın örnek entropisini sample_entropy ile hesaplayıp sampen sütununa yaz; eğitim,
doğrulama ve test
tablolarını yeniden oluştur.
3. fit_model(["hr", "cv", "rmssd", "pnn50", "sampen"], "1.1.0", training) ile sürüm 1.1'i kur;
eşiğini doğrulama
dakikalarında choose_threshold ile seç ve threshold_11 adıyla sakla.
4. İki sürümü önce doğrulama, sonra test dakikalarında AUC, duyarlılık, özgüllük, pozitif öngörü
değeri, alarm
atakları ve yanlış alarm ataklarıyla yan yana bir tabloda karşılaştır. Sürüm 1.1'in doğrulama
kayıtlarındaki yanlış
alarm atağı sayısını false_11 adıyla sakla.
```

**Beklenen sonuç.** 1.1 sürümünün eşiği 0,20 ile 0,35 arasındadır ve doğrulama kayıtlarındaki yanlış alarm atakları 99'un altına inmektedir (threshold_11 ve false_11; eğitimin kodunda 0,28 ve 69).

### Uygulama 3.2: Hekimin kararı: Alarm atakları, otomasyon yanlılığı ve karar günlüğü

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-7)

#### Prompt 3.2: Karar günlüğü ve şeritsiz onaylar

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Bellekte bu bölümün ilk hücresinin tanımladığı şunlar bulunmaktadır: review tablosu (doğrulama
kayıtlarının alarm
atakları: record, start_h, minutes, highest_p, af_minutes ve false sütunları; false, atakta hiç AF
dakikası yoksa True),
model (version anahtarıyla) ve digest (model dosyasının parmak izi).
2. Hekimin her atağın şeridini açtığını ve notasyonla aynı kararı verdiğini varsay: İçinde AF
dakikası olan atak
"confirmed", olmayan "rejected" kararını alsın; nedeni sırasıyla "P dalgası olmayan düzensiz RR" ya
da "AF değil"
olsun.
3. Her karar için time (ISO 8601, saat dilimiyle), record, start_h, decision, reason, physician
("dr-demo"), version ve
sha256 alanlarını taşıyan bir satır oluştur; satırları decision_log.csv dosyasına yaz ve tabloyu
decision_log adıyla sakla.
4. Her kayıt için reddedilen atakların payını yazdır. Ayrıca, hekim yalnızca en yüksek olasılığı
0,9'un altında olan
atakların şeridini açıp ötekileri şeritsiz onaylasaydı, kaç yanlış alarm atağının onaylanacağını
blind_confirmed
adıyla sakla ve yazdır.
```

**Beklenen sonuç.** Karar günlüğünde her alarm atağı için bir satır bulunmaktadır, reddedilen ataklar yanlış ataklarla aynı sayıdadır ve şeritsiz onaylanan yanlış ataklar doğru sayılmıştır (decision_log ve blind_confirmed; eğitimin kodunda 178 karar, 99 ret ve 32 atak).

### Uygulama 3.3: Takma adlar, verilerin en aza indirilmesi ve erişim kaydı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-3-3-prompt) · [Ders sayfasında Konu 9](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-9)

#### Prompt 3.3: Takma adlı ve en aza indirilmiş istek

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Bellekte bu bölümün ilk hücresinin tanımladığı şunlar bulunmaktadır: export sözlüğü (name,
national_id,
birth_date, ward, bed, recording_start ve beats_unix_s anahtarları; sonuncusu Unix zamanıyla vuru
zamanlarının
listesidir), KEY (bayt olarak bir anahtar) ve identifiers_in(text) fonksiyonu (bir metinde kalan ad,
11 haneli
numara ve tarihlerin listesini döndürmektedir).
2. Hastanın takma adını hmac ve hashlib.sha256 ile national_id'nin KEY ile anahtarlı özetinin ilk 12
onaltılık
basamağından, başına "P-" ekleyerek oluştur ve pseudonym adıyla sakla.
3. Servisin isteğini yalnızca iki alanla oluştur: patient_id olarak takma ad ve beat_times_s olarak
ilk vuruya göre
saniye cinsinden vuru zamanları (üç ondalıkla). İsteği service_request adıyla sakla.
4. json.dumps(service_request) metnini identifiers_in ile denetle ve sonucu yazdır; dışa aktarımın
kimlik alanlarının JSON
metnini de aynı fonksiyonla denetleyip iki sonucu yan yana göster.
```

**Beklenen sonuç.** İstek yalnızca takma adı ve sıfırdan başlayan vuru zamanlarını taşımaktadır ve denetim fonksiyonu istekte hiçbir tanımlayıcı bulmamaktadır (service_request; eğitimin kodunda P-00855e31e93e takma adı ve 36.599 vuru zamanı).

## Haftanın projesi: Kullanıcı test oturumu: Geri bildirimlerle CDSS prototipini iyileştirme

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. AFDB'nin 25 kaydının notasyon dosyalarını 1.1 uygulamasındaki gibi indir, dakikaları ve dört sayıyı
hesapla, her dakikanın örnek entropisini (m = 1, r = 0,03 s) ekle. Sürüm 1.0'ı (hr, cv, rmssd,
pnn50) ve sürüm 1.1'i (aynı dört sayı ve sampen) eğitim kayıtlarında kur; eşiklerini doğrulama
kayıtlarında, AF dakikalarının en az yüzde 95'ini bulan en yüksek eşik olarak seç; iki modeli JSON
dosyalarına yaz ve parmak izlerini hesapla.
2. Eğitimin deposundan data/virtual-clinic/telemetry/ward.csv, events.csv ve ward.csv'deki
beats_file sütununun gösterdiği dört vuru dosyasını indir (adres:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/).
Her hastanın vurularından dakikaları hesapla; af değeri, events.csv'deki event = af satırlarının
zamanlarından gelsin.
3. Her sürüm ve her hasta için AF dakikalarını, alarm dakikalarını, alarm ataklarını, yanlış alarm
ataklarını ve yanlış alarm dakikalarını workload tablosunda topla. Her alarm atağı için bir karar
satırı yaz: Atakta AF dakikası varsa confirmed, yoksa rejected; reddin nedeni hastanın tanısıdır
(VC-0347 atriyal erken vurular, VC-0733 elektrot gürültüsü).
4. VC-0128_ecg_1300.csv dosyasındaki 13:00-14:00 EKG'sinde (250 Hz, mV sütunu) R tepelerini 2.3
uygulamasındaki dedektörle bul, kayıt cihazının vurularıyla karşılaştır ve sürüm 1.1 ile ilk alarm
dakikasının saatini yazdır. VC-0128'in 24 saatlik sonucunu 2.1 uygulamasındaki gibi HL7 FHIR raporu olarak,
kardiyoloğun onayıyla final durumunda case_report adıyla oluştur.
5. İyileştirme: Aralarında en fazla iki alarmsız dakika olan alarm ataklarını tek atak olarak göster
(sürüm 1.2). Sürüm 1.1 ve 1.2'nin alarm ataklarını, yanlış alarm ataklarını ve gösterilen
ataklardaki AF dakikalarının payını doğrulama kayıtlarında, serviste ve test kayıtlarında
karşılaştır.
```

**Beklenen sonuç.** Hekimin 24 saatte incelediği alarm atakları workload adlı tabloda, VC-0128'in raporu da case_report adlı Bundle'da yer almaktadır (eğitimin kodunda 1.0 sürümüyle 81, 1.1 sürümüyle 15 alarm atağı; rapor final durumundadır).

## Düzeltme promptu

Bir promptun kodu hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
