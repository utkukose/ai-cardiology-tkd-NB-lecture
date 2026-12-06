# 1. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[1. hafta](README.md) · [English](../../en/week-01/PROMPTS.md)

Bu dosyada 1. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

1. [Bir promptun kullanımı](#bir-promptun-kullan%C4%B1m%C4%B1)
2. [Durak 1: Mini proje: Kaggle Heart Disease veri seti](#durak-1-mini-proje-kaggle-heart-disease-veri-seti)
   - [Uygulama 1.1: Python'a ilk adımlar](#uygulama-11-pythona-ilk-ad%C4%B1mlar)
   - [Uygulama 1.2: Sanal klinikteki hasta kaydı](#uygulama-12-sanal-klini%C4%9Fin-hasta-kayd%C4%B1)
   - [Uygulama 1.3: Cleveland verisiyle mini proje](#uygulama-13-cleveland-verisiyle-mini-proje)
3. [Durak 2: Veri olarak EKG](#durak-2-veri-olarak-ekg)
   - [Uygulama 2.1: VC-0317 numaralı hastanın EKG'si](#uygulama-21-vc-0317-numaral%C4%B1-hastan%C4%B1n-ekgsi)
4. [Durak 3: Gerçek kayıtlar](#durak-3-ger%C3%A7ek-kay%C4%B1tlar)
   - [Uygulama 3.1: MIT-BIH'deki 100 numaralı kayıt](#uygulama-31-mit-bihdeki-100-numaral%C4%B1-kay%C4%B1t)
   - [Uygulama 3.2: 12 derivasyon ve otomatik ölçüm](#uygulama-32-12-derivasyon-ve-otomatik-%C3%B6l%C3%A7%C3%BCm)
5. [Haftanın projesi: EKG laboratuvarı](#haftan%C4%B1n-projesi-ekg-laboratuvar%C4%B1)
6. [Düzeltme promptu](#d%C3%BCzeltme-promptu)

## Bir promptun kullanımı

| Adım | Ne yapılır? |
|---|---|
| 1. Kopyalayınız | Promptu kopyalayınız ve Google Colab'daki Gemini'ye ya da tarayıcının başka bir sekmesinde açacağınız ChatGPT, Claude, Copilot veya Gemini gibi bir YZ aracına gönderiniz. |
| 2. Yapıştırınız ve çalıştırınız | YZ aracının verdiği kodu Python Notebook'ta promptun altındaki boş hücreye yapıştırınız ve çalıştırınız. Kod, verisini kendisi indirmektedir. |
| 3. Denetleyiniz | Kontrol hücresini çalıştırınız. Hücre, sonucun doğru olup olmadığını yazmaktadır. |
| 4. Düzeltiniz | Kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa düzeltme promptunu gönderiniz. Sonuç yine doğru değilse *Hazır kod* hücresini açıp çalıştırınız. |
| 5. Açıklatınız ve kaydediniz | YZ aracından kodu sade bir dille açıklamasını isteyiniz; kullandığınız aracı, promptu ve neyi denetlediğinizi YZ kullanım günlüğünüze yazınız. |

## Durak 1: Mini proje: Kaggle Heart Disease veri seti

### Uygulama 1.1: Python'a ilk adımlar

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-1-prompt) · [Ders sayfasında Konu 1](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#topic-1)

#### Prompt 1.1: İki EKG şeridinin kalp hızları

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. VC-0317 hastasının ardışık 13 atımının milisaniye cinsinden RR aralıkları [686, 676, 694, 714,
712, 702, 684, 702, 722, 744, 732, 712, 708] değerleridir. VC-0316 hastasının ardışık 13 atımının RR
aralıkları ise [652, 802, 622, 732, 826, 910, 608, 938, 656, 450, 586, 448, 406] değerleridir.
2. Bir RR aralığına karşılık gelen kalp hızını dakikadaki atım sayısı olarak veren bir fonksiyon
yaz: 60000'i milisaniye cinsinden aralığa böl.
3. 60 atım/dk'nın altında "bradikardi", 100 atım/dk'nın üzerinde "taşikardi", diğer durumlarda
"normal" sonucunu veren ikinci bir fonksiyon yaz.
4. Her hasta için her atımın bir ondalık basamağa yuvarlanmış kalp hızını ve sınıfını, ayrıca her
sınıftaki atım sayısını yazdır.
5. Her hasta için ortalama kalp hızını 60000'in ortalama RR aralığına bölünmesiyle hesapla ve bir
ondalık basamakla yazdır. VC-0317'nin değerini mean_hr_case adıyla, VC-0316'nın taşikardik atım
sayısını ise tachycardia_af adıyla sakla.
6. VC-0317 numaralı hasta 149 cm boyunda ve 70,7 kg ağırlığındadır. Hastanın beden kitle indeksini
(kg cinsinden ağırlığın m cinsinden boyun karesine bölümü) ve Mosteller formülüyle vücut yüzey
alanını (cm cinsinden boy ile kg cinsinden ağırlığın çarpımının 3600'e bölümünün karekökü) hesapla.
İki değeri iki ondalık basamakla yazdır ve vücut yüzey alanını bsa adıyla sakla.
```

**Beklenen sonuç.** mean_hr_case 84,9 atım/dk, tachycardia_af 4 ve bsa 1,71 m²'dir.

### Uygulama 1.2: Sanal klinikteki hasta kaydı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#topic-2)

#### Prompt 1.2: Tanıya göre sanal klinikteki hasta kaydı

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal bir kardiyoloji kliniğindeki hasta kaydını virtual-clinic klasörüne registry.csv adıyla
indir; dosya varsa yeniden indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry.csv
Her satır sentetik bir hastadır. Burada kullanılan sütunlar main_diagnosis (none, CCS, ACS, HFpEF,
HFrEF), lvef (yüzde cinsinden sol ventrikül ejeksiyon fraksiyonu) ve ntprobnp (pg/mL cinsinden
NT-proBNP) sütunlarıdır.
2. Hasta sayısını ve eksik değer içeren her sütundaki eksik değer sayısını yazdır.
3. Her ana tanı için bir satır içeren summary adlı bir tablo hazırla; satırlar ana tanının adını
taşısın, sütunlar n (hasta sayısı), lvef_mean (bir ondalık basamaklı ortalama LVEF), lvef_median ve
ntprobnp_median olsun. Tabloyu yazdır.
4. Hasta kaydına lvef_group adlı bir sütun ekle: Yüzde 40'ın altında "düşük", yüzde 40 ile 49
arasında "hafif düşük", yüzde 50 ve üzerinde "korunmuş" olsun. Her gruptaki hasta sayısını yazdır.
5. İki panelli bir şekil çiz: Solda bütün hastaların LVEF değerlerinin 20 aralıklı histogramı, sağda
her ana tanı için LVEF kutu grafikleri yer alsın. Eksenleri birimleriyle adlandır.
```

**Beklenen sonuç.** summary tablosunun HFrEF satırında n = 47 ve lvef_mean = 30,0'dır.

### Uygulama 1.3: Cleveland verisiyle mini proje

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-3-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#topic-3)

#### Prompt 1.3: Tek uygulamada Cleveland verisi

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. UCI Heart Disease veri setindeki Cleveland dosyasını uci-heart-disease klasörüne indir; dosya
varsa yeniden indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
Dosyada başlık satırı yoktur; 14 sütun sırasıyla age, sex, cp, trestbps, chol, fbs, restecg,
thalach, exang, oldpeak, slope, ca, thal ve num'dur ve eksik değerler soru işaretiyle (?)
yazılmıştır.
2. Hasta sayısını ve eksik değer içeren her sütundaki eksik değer sayısını yazdır.
3. Hastalık sütunu (disease), num değeri 0'dan büyükse 1, değilse 0 olsun. Hastalığı olan hasta
sayısını disease_count adıyla sakla.
4. Hastalığı olmayan ve olan hastalar için age, trestbps, chol, thalach ve oldpeak ortalamalarını
bir ondalık basamakla yazdır.
5. Göğüs ağrısı tipini veren cp sütunundan (1 tipik anjina, 2 atipik anjina, 3 anjina dışı ağrı, 4
asemptomatik) ve disease sütunundan bir çapraz tablo hazırla; tabloda sayılar ve her satırdaki
hastalık oranı yüzde olarak yer alsın. Asemptomatik hastalardaki hastalık oranını yüzde olarak
asymptomatic_share adıyla sakla.
6. İki panelli bir şekil çiz: Solda iki grubun yaş histogramları aynı panelde, sağda iki grubun
thalach kutu grafikleri yer alsın. Eksenleri birimleriyle adlandır.
```

**Beklenen sonuç.** disease_count 139, asymptomatic_share ise yüzde 72,9'dur.

## Durak 2: Veri olarak EKG

### Uygulama 2.1: VC-0317 numaralı hastanın EKG'si

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#topic-4)

#### Prompt 2.1: Veri olarak VC-0317'nin EKG'si

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. VC-0317 hastasının 12 derivasyonlu EKG'sini virtual-clinic/ecg klasörüne VC-0317.csv adıyla
indir; dosya varsa yeniden indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/ecg/VC-0317.csv
Dosyada her derivasyon için milivolt cinsinden bir sütun (I, II, III, aVR, aVL, aVF, V1-V6) ve her
örnek için bir satır bulunmaktadır; EKG saniyede 500 örnekle 10 saniye boyunca kaydedilmiştir. Hasta
kaydını da virtual-clinic klasörüne registry.csv adıyla indir; dosya varsa yeniden indirme. Dosya şu
adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry.csv
Hasta kaydındaki ecg_qt sütununda her hastanın ms cinsinden referans QT aralığı yer almaktadır
(hasta numarası patient_id sütunundadır).
2. Saniye cinsinden zaman eksenini oluştur ve D2 derivasyonunun (II) 10 saniyesini EKG kâğıdının
ızgarası üzerine çiz: Küçük kareler 0,04 s ve 0,1 mV, büyük kareler 0,2 s ve 0,5 mV olsun; 0,2 s ile
0,5 mV aynı uzunlukta görünsün.
3. D2'de R tepelerini, yüksekliği en az 0,5 mV olan ve birbirinden en az 0,3 s uzak tepeler olarak
bul. Tepeleri grafikte işaretle; tepe sayısını, ms cinsinden RR aralıklarını ve ortalama kalp hızını
(60 bölü saniye cinsinden ortalama RR aralığı) yazdır. Kalp hızını hr adıyla sakla.
4. Einthoven yasasını her örnekte denetle: II − (I + III) farkının en büyük mutlak değerini yazdır
ve einthoven_max adıyla sakla.
5. VC-0317 hastasının referans QT'sini saniye cinsinden ortalama RR aralığıyla Bazett formülü
QT / RR^(1/2) ve Fridericia formülü QT / RR^(1/3) ile düzelt. Sonuçları qtc_bazett ve qtc_fridericia
adlarıyla sakla ve bir ondalık basamakla yazdır.
```

**Beklenen sonuç.** hr 84,9 atım/dk, einthoven_max en çok 0,001 mV, qtc_bazett 465,1 ms ve qtc_fridericia 439,0 ms'dir.

## Durak 3: Gerçek kayıtlar

### Uygulama 3.1: MIT-BIH'deki 100 numaralı kayıt

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 6](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#topic-6)

#### Prompt 3.1: MIT-BIH'deki 100 numaralı kayıtta atım tespiti ve kalp hızı değişkenliği

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. MIT-BIH Aritmi Veri Tabanı'ndaki 100 numaralı kayda ait 100.hea, 100.dat ve 100.atr dosyalarını
physionet/mitdb klasörüne indir; var olan dosyaları yeniden indirme. Bir dosyanın adresi, dosyanın
adı şu adresin sonuna eklenerek oluşturulmaktadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/physionet/mitdb/
Kayıt WFDB biçimindedir ve kardiyologların atım etiketleri .atr dosyasında yer almaktadır. İlk
sinyal (MLII) kullanılacaktır; örnekleme hızı başlık dosyasında yazmaktadır.
2. Kayıtta her sembolden kaç etiket bulunduğunu yazdır ve MLII sinyalinin ilk 10 saniyesini, her
etiket kendi atımının üzerine yazılmış olarak EKG kâğıdının ızgarası üzerine çiz.
3. MLII sinyalinde R tepelerini NeuroKit2 kütüphanesindeki varsayılan EKG temizleme ve R tepesi
bulma adımlarıyla bul. Bulunan tepeleri, sembolü N L R B A a J S V r F e j n E / f Q ? atım
sembollerinden biri olan etiketlerle karşılaştır: 150 ms içinde bir tespit bulunan etiketli atım
bulunmuş, 150 ms içinde etiketli atım bulunmayan tespit ise yanlış sayılsın. TP, FN ve FP
değerlerini yazdır; yüzde olarak duyarlılığı se_pct, pozitif öngörü değerini ppv_pct adıyla sakla.
4. İlk 300 saniyedeki ardışık atımlar arasından, iki atımı da N olarak etiketlenmiş aralıkları ms
cinsinden al. SDNN (N − 1 ile standart sapma) ve RMSSD değerlerini hesapla, sdnn_ms ve rmssd_ms
adlarıyla sakla ve bir ondalık basamakla yazdır. Bu aralıkların takogramını ve Poincaré grafiğini
çiz.
```

**Beklenen sonuç.** se_pct ve ppv_pct yüzde 99,5'in üzerindedir, sdnn_ms 25,4 ms ve rmssd_ms 26,0 ms'dir.

### Uygulama 3.2: 12 derivasyon ve otomatik ölçüm

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#topic-7)

#### Prompt 3.2: 12 derivasyon ve otomatik aralıklar

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PTB Tanısal EKG Veri Tabanı'ndaki 1 numaralı hastaya ait s0010_re.hea, s0010_re.dat ve
s0010_re.xyz dosyalarını physionet/ptbdb/patient001 klasörüne indir; var olan dosyaları yeniden
indirme. Bir dosyanın adresi, dosyanın adı şu adresin sonuna eklenerek oluşturulmaktadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/physionet/ptbdb/patient001/
Kayıt WFDB biçimindedir; ilk 12 sinyal, i, ii, iii, avr, avl, avf ve v1-v6 adlarını taşıyan standart
derivasyonlardır ve saniyede 1000 örnekle kaydedilmiştir.
2. İlk 10 saniyeyi standart düzende EKG kâğıdının ızgarası üzerine çiz: Küçük kareler 0,04 s ve
0,1 mV, büyük kareler 0,2 s ve 0,5 mV olsun; 0,2 s ile 0,5 mV aynı uzunlukta görünsün. Düzende dört
sütunlu üç satır (I, aVR, V1, V4 / II, aVL, V2, V5 / III, aVF, V3, V6) yer alsın, her sütun 2,5
saniye sürsün ve altında bir D2 ritim şeridi bulunsun. II − (I + III) farkının en büyük mutlak
değerini yazdır.
3. VC-0317 hastasının EKG'sini virtual-clinic/ecg klasörüne VC-0317.csv adıyla, hasta kaydını
virtual-clinic klasörüne registry.csv adıyla indir; dosyalar varsa yeniden indirme. Dosyalar şu
adreslerdedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/ecg/VC-0317.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry.csv
EKG'de her derivasyon için saniyede 500 örnekle kaydedilmiş, mV cinsinden bir sütun bulunmaktadır.
Hasta kaydında ise atım/dk cinsinden ecg_hr ile ms cinsinden ecg_pr, ecg_qrs ve ecg_qt referans
değerleri yer almaktadır (hasta numarası patient_id sütunundadır).
4. VC-0317 hastasının D2 derivasyonunu NeuroKit2 kütüphanesiyle ölç: Sinyali bu kütüphanedeki
varsayılan yöntemle temizle; R tepelerini ve dalgaların başlangıç ve bitiş noktalarını temizlenmiş
sinyalde bul. Dalgaların noktaları için yine bu kütüphanedeki dalgacık dönüşümüne (DWT) dayalı
yöntemi kullan. Her atımda PR, P dalgasının başlangıcı ile R dalgasının başlangıcı arasındaki; QRS,
R dalgasının başlangıcı ile bitişi arasındaki; QT ise R dalgasının başlangıcı ile T dalgasının
bitişi arasındaki süredir. Atımların ortancasını eksik değerleri dışarıda bırakarak al ve ms'ye
çevir. Sonuçları pr_auto, qrs_auto ve qt_auto adlarıyla sakla.
5. Otomatik QT'yi saniye cinsinden ortalama RR aralığıyla, referans QT'yi ise RR = 60 / ecg_hr ile
Bazett formülü QT / RR^(1/2) ve Fridericia formülü QT / RR^(1/3) ile düzelt. PR, QRS, QT, Bazett QTc
ve Fridericia QTc için otomatik ve referans değerleri yan yana gösteren bir tablo yazdır.
```

**Beklenen sonuç.** pr_auto, qrs_auto ve qt_auto yaklaşık 178, 108 ve 408 ms'dir.

## Haftanın projesi: EKG laboratuvarı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal bir kardiyoloji kliniğindeki hasta kaydını virtual-clinic klasörüne registry.csv adıyla
indir; dosya varsa yeniden indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry.csv
Hasta kaydında (hasta numarası patient_id sütunundadır) cinsiyet (sex: F ya da M), yaş (age) ve
atım/dk cinsinden ecg_hr ile ms cinsinden ecg_pr, ecg_qrs ve ecg_qt referans değerleri yer
almaktadır; atriyal fibrilasyonda ecg_pr boştur.
2. VC-0301'den VC-0324'e kadar olan 24 hastanın EKG'lerini virtual-clinic/ecg klasörüne indir; var
olan dosyaları yeniden indirme. Bir EKG dosyasının adresi hastanın numarasıyla oluşturulmaktadır;
örneğin VC-0301 numaralı hastanın EKG'si şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/ecg/VC-0301.csv
Her EKG'de her derivasyon için (I, II, III, aVR, aVL, aVF, V1-V6) saniyede 500 örnekle 10 saniye
kaydedilmiş, mV cinsinden bir sütun bulunmaktadır.
3. Bir derivasyonu NeuroKit2 kütüphanesiyle ölçen bir fonksiyon yaz: Sinyali bu kütüphanedeki
varsayılan yöntemle temizle; R tepelerini ve dalgaların başlangıç ve bitiş noktalarını temizlenmiş
sinyalde bul. Dalgaların noktaları için yine bu kütüphanedeki dalgacık dönüşümüne (DWT) dayalı
yöntemi kullan. Fonksiyon ortalama kalp hızını, saniye cinsinden ortalama RR aralığını, RR
aralıklarının değişim katsayısını ve ms cinsinden PR, QRS ve QT ortancalarını eksik değerleri
dışarıda bırakarak versin. Her atımda PR, P dalgasının başlangıcı ile R dalgasının başlangıcı
arasındaki; QRS, R dalgasının başlangıcı ile bitişi arasındaki; QT ise R dalgasının başlangıcı ile T
dalgasının bitişi arasındaki süredir.
4. D2 derivasyonunda ölçülen değerlerle, her satırı bir hasta olan ve satırları hastanın numarasıyla
adlandırılan report adlı bir tablo hazırla: Cinsiyet ve yaş; kalp hızı; değişim katsayısı en çok
0,10 ise "düzenli", değilse "düzensiz" ritim; PR (düzensiz ritimde bildirilmesin), QRS, QT, Bazett
ve Fridericia QTc; referans değerler ve RR = 60 / ecg_hr ile hesaplanan Fridericia referans QTc'si;
otomatik ve referans değerler için PR > 200 ms, QRS ≥ 120 ms ve kadınlarda Fridericia QTc ≥ 460 ms,
erkeklerde ≥ 450 ms işaretleri. QRS ya da QT ölçülemediğinde manuel ölçüm gerektiğini, ritim
düzensiz olduğunda ise PR'nin bildirilmediğini belirten bir not ekle.
5. Ritmi düzenli ve ölçümü tamamlanmış hastalarda PR, QRS ve QT için referansa göre sistematik
hatayı (bias) ve yüzde 95 uyum sınırlarını (bias ± farkların standart sapmasının 1,96 katı) hesapla,
üç Bland-Altman grafiğini çiz ve otomatik işaretleri referans işaretlerinden farklı olan hastaları
yazdır.
6. Küçük bir etkileşimli arayüz hazırla: Bir seçim listesi 24 hastayı içersin ve VC-0317 ile
başlasın; listenin altında seçilen hastanın raporu metin olarak, 12 derivasyonu da EKG kâğıdının
ızgarası üzerinde standart düzende gösterilsin.
```

**Beklenen sonuç.** report tablosunda, aralarında VC-0317'nin de bulunduğu günlük listedeki 24 hastanın her biri için bir satır bulunmaktadır ve laboratuvardaki ekran hücrenin altında görüntülenmektedir.

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
