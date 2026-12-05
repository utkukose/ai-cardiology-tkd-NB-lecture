# 5. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[5. hafta](README.md) · [English](../../en/week-05/PROMPTS.md)

Bu dosyada 5. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

1. [Bir promptun kullanımı](#bir-promptun-kullan%C4%B1m%C4%B1)
2. [Durak 1: PTB-XL'de ritim: Kural, 1D CNN ve LSTM](#durak-1-ptb-xlde-ritim-kural-1d-cnn-ve-lstm)
   - [Uygulama 1.1: PTB-XL'in 12 derivasyonlu EKG'leri](#uygulama-11-ptb-xlin-12-derivasyonlu-ekgleri)
   - [Uygulama 1.2: RR kuralı ve altı etiket için tek boyutlu bir evrişimli ağ](#uygulama-12-rr-kural%C4%B1-ve-alt%C4%B1-etiket-i%C3%A7in-tek-boyutlu-bir-evri%C5%9Fimli-a%C4%9F)
   - [Uygulama 1.3: RR aralıkları üzerinde GRU ve LSTM](#uygulama-13-rr-aral%C4%B1klar%C4%B1-%C3%BCzerinde-gru-ve-lstm)
3. [Durak 2: Çok etiketli sınıflandırma ve dokuz ritim sınıfı](#durak-2-%C3%A7ok-etiketli-s%C4%B1n%C4%B1fland%C4%B1rma-ve-dokuz-ritim-s%C4%B1n%C4%B1f%C4%B1)
   - [Uygulama 2.1: Etiket etiket AUC ve eşikler](#uygulama-21-etiket-etiket-auc-ve-e%C5%9Fikler)
   - [Uygulama 2.2: Mini proje: PhysioNet 2020 Challenge'ın dokuz sınıfı](#uygulama-22-mini-proje-physionet-2020-challenge%C4%B1n-dokuz-s%C4%B1n%C4%B1f%C4%B1)
4. [Durak 3: Klinik ölçümler ve alarmlar: ST, QTc ve Holter](#durak-3-klinik-%C3%B6l%C3%A7%C3%BCmler-ve-alarmlar-st-qtc-ve-holter)
   - [Uygulama 3.1: Medyan atım, J noktası ve STEMI alarmı](#uygulama-31-medyan-at%C4%B1m-j-noktas%C4%B1-ve-stemi-alarm%C4%B1)
   - [Uygulama 3.2: QT aralığı ve QTc uzaması için bir risk skoru](#uygulama-32-qt-aral%C4%B1%C4%9F%C4%B1-ve-qtc-uzamas%C4%B1-i%C3%A7in-bir-risk-skoru)
   - [Uygulama 3.3: 24 saatlik bir Holter kaydı: Pencereler, AF yükü ve yanlış alarmlar](#uygulama-33-24-saatlik-bir-holter-kayd%C4%B1-pencereler-af-y%C3%BCk%C3%BC-ve-yanl%C4%B1%C5%9F-alarmlar)
5. [Haftanın projesi: Ritim ve STEMI alarmı](#haftan%C4%B1n-projesi-ritim-ve-stemi-alarm%C4%B1)
6. [Düzeltme promptu](#d%C3%BCzeltme-promptu)

## Bir promptun kullanımı

| Adım | Ne yapılır? |
|---|---|
| 1. Kopyalayınız | Promptu kopyalayınız ve Google Colab'daki Gemini'ye ya da tarayıcının başka bir sekmesinde açacağınız ChatGPT, Claude, Copilot veya Gemini gibi bir YZ aracına gönderiniz. |
| 2. Yapıştırınız ve çalıştırınız | YZ aracının verdiği kodu Python Notebook'ta promptun altındaki boş hücreye yapıştırınız ve çalıştırınız. Kod, verisini kendisi indirmektedir. |
| 3. Denetleyiniz | Kontrol hücresini çalıştırınız. Hücre, sonucun doğru olup olmadığını yazmaktadır. |
| 4. Düzeltiniz | Kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa düzeltme promptunu gönderiniz. Sonuç yine doğru değilse *Hazır kod* hücresini açıp çalıştırınız. |
| 5. Açıklatınız ve kaydediniz | YZ aracından kodu sade bir dille açıklamasını isteyiniz; kullandığınız aracı, promptu ve neyi denetlediğinizi YZ kullanım günlüğünüze yazınız. |

## Durak 1: PTB-XL'de ritim: Kural, 1D CNN ve LSTM

### Uygulama 1.1: PTB-XL'in 12 derivasyonlu EKG'leri

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-1-1-prompt) · [Ders sayfasında Konu 1](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-1)

#### Prompt 1.1: PTB-XL'in kayıtları ve bir kaydın 12 derivasyonu

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PTB-XL veri setinin kayıt tablosunu https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
adresinden ptbxl klasörüne indir; dosya zaten varsa yeniden indirme. Tabloyu ecg_id sütununu indeks
yaparak oku ve yalnızca strat_fold değeri 1, 2, 9 ya da 10 olan kayıtları tut. 1 ve 2 değerleri için
"training", 9 için "validation", 10 için "test" değerini alan bir split sütunu ekle. scp_codes sütunundaki
metinleri ast.literal_eval ile sözlüğe çevir ve codes sütununa yaz.
2. Her kümedeki kayıt sayısını ve farklı hasta (patient_id) sayısını bir tablo olarak yazdır ve
kayıt sayılarını anahtarları training, validation ve test olan n_records sözlüğünde sakla.
3. SR, AFIB, STACH, SBRAD, SARRH ve PVC ifadelerinin her kümede kaç kayıtta geçtiğini bir tablo
olarak yazdır.
4. 13913 numaralı kaydın 100 Hz'deki dosyasını, https://physionet.org/files/ptb-xl/1.0.3/ adresine
filename_lr sütunundaki yolu ve ".dat" ekini ekleyerek ptbxl klasöründeki aynı yola indir. Dosya
küçük sonlu (little-endian) 16 bitlik işaretli tamsayılardan oluşmaktadır: 1.000 örneğin her biri
için I, II, III, aVR, aVL, aVF ve V1-V6 derivasyonlarının değerleri bu sırayla yer almaktadır ve
değerler 1000'e bölündüğünde mV'a dönüşmektedir. Kaydı 12 × 1000 boyutunda bir NumPy dizisi olarak
case_ecg adıyla sakla.
5. case_ecg'nin 12 derivasyonunu, yatay ekseni saniye cinsinden zaman olan 6 × 2'lik alt grafiklerle
çiz ve hastanın yaşını, cinsiyetini ve kaydın raporunu yazdır.
```

**Beklenen sonuç.** n_records sözlüğünde eğitim kümesi için 4.356, doğrulama kümesi için 2.183, test kümesi için 2.198 kayıt bulunmaktadır ve case_ecg 12 × 1000 boyutundadır.

### Uygulama 1.2: RR kuralı ve altı etiket için tek boyutlu bir evrişimli ağ

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-2)

#### Prompt 1.2: Altı ritim etiketi için tek boyutlu bir evrişimli ağ

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PTB-XL veri setinin kayıt tablosunu https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
adresinden ptbxl klasörüne indir (dosya varsa yeniden indirme), ecg_id sütununu indeks yaparak oku
ve strat_fold değeri 1, 2 ya da 9 olan kayıtları tut: 1 ve 2 eğitim, 9 doğrulama kümesidir.
scp_codes sütunundaki metinleri ast.literal_eval ile sözlüğe çevir.
2. Bu kayıtların 100 Hz'deki dosyalarını, https://physionet.org/files/ptb-xl/1.0.3/ adresine
filename_lr sütunundaki yolu ve ".dat" ekini ekleyerek ptbxl klasöründeki aynı yola indir; var olan
dosyaları atla ve indirmeyi 16 iş parçacığıyla (ThreadPoolExecutor) yap. Her dosya küçük sonlu 16
bitlik işaretli tamsayılardan oluşmaktadır: 1.000 örneğin her biri için 12 derivasyon art arda yer
almaktadır ve değerler 1000'e bölündüğünde mV'a dönüşmektedir. Kayıtları kayıt × 12 × 1000 boyutunda bir
float32 dizisine yerleştir ve değerleri −5 ile 5 mV aralığıyla sınırla.
3. Her kayıt için SR, AFIB, STACH, SBRAD, SARRH ve PVC ifadeleri sözlükte varsa 1, yoksa 0 olan altı
etiketi hazırla.
4. PyTorch ile bir ağ kur: Zaman boyunca adımı 2 olan ve her birini batch normalizasyonu ile
ReLU'nun izlediği dört Conv1d katmanı (12 kanaldan 7 örneklik 32 çekirdek, ardından 5 örneklik 64, 5
örneklik 64 ve 3 örneklik 128 çekirdek; padding çekirdek uzunluğunun yarısı, aşağı yuvarlanmış), 128
kanalın her birinin zaman boyunca ortalaması ve altı çıktılı bir doğrusal katman. Parametrelerin
sayısını n_params adıyla sakla.
5. torch.manual_seed(2026) ile başla. Ağı eğitim kayıtlarıyla, her epoch'ta karıştırılan 64 kayıtlık
batch'ler hâlinde 15 epoch boyunca eğit: Kayıp BCEWithLogitsLoss, optimizasyon algoritması Adam,
öğrenme hızı en yüksek değeri 0,003 olan OneCycleLR. Her epoch'un sonunda doğrulama kayıtlarında
altı etiketin AUC değerlerinin ortalamasını yazdır; en yüksek ortalamayı best_auc, bu ortalamanın
elde edildiği epoch'u best_epoch adıyla sakla.
```

**Beklenen sonuç.** Ağın parametre sayısı (n_params) 59.622'dir ve doğrulama kümesindeki en iyi ortalama AUC (best_auc) 0,80 ile 0,97 arasındadır.

### Uygulama 1.3: RR aralıkları üzerinde GRU ve LSTM

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-1-3-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-3)

#### Prompt 1.3: RR aralıklarını okuyan bir GRU

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PTB-XL veri setinin kayıt tablosunu https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
adresinden ptbxl klasörüne indir (dosya varsa yeniden indirme), ecg_id sütununu indeks yaparak oku
ve strat_fold değeri 1, 2, 9 ya da 10 olan kayıtları tut: 1 ve 2 eğitim, 9 doğrulama, 10 test
kümesidir. scp_codes sütunundaki metinleri ast.literal_eval ile sözlüğe çevir; SR, AFIB, STACH,
SBRAD, SARRH ve PVC ifadeleri sözlükte varsa 1, yoksa 0 olan altı etiketi hazırla.
2. Kayıtların 100 Hz'deki dosyalarını, https://physionet.org/files/ptb-xl/1.0.3/ adresine
filename_lr sütunundaki yolu ve ".dat" ekini ekleyerek ptbxl klasöründeki aynı yola 16 iş
parçacığıyla indir; var olan dosyaları atla. Her dosya küçük sonlu 16 bitlik işaretli tamsayılardan
oluşmaktadır: 1.000 örneğin her biri için 12 derivasyon art arda yer almaktadır ve değerler 1000'e
bölündüğünde mV'a dönüşmektedir.
3. Her kaydın R tepelerini bul: Her derivasyonu 5-15 Hz'lik 2. dereceden bir Butterworth süzgeciyle
filtfilt kullanarak süz, np.gradient ile türevini al ve 100 ile çarp, karesini al ve 15 örneklik bir
hareketli ortalamayla düzleştir. Her derivasyonun sonucunu kendi 99. yüzdeliğine böl ve 12
derivasyonu topla. scipy.signal.find_peaks ile toplamın 99. yüzdeliğinin 0,3 katından yüksek ve
birbirinden en az 25 örnek uzak tepelerini bul. RR aralıklarını saniye cinsinden hesapla.
4. Her kaydın ilk 32 RR aralığını (RR - 0,8) / 0,2 ile ölçekle, kısa dizileri sonlarına sıfır
ekleyerek 32'ye tamamla ve her dizinin gerçek uzunluğunu sakla.
5. torch.manual_seed(2026) ile başla. Bir girdisi ve 16 sayıdan oluşan bir gizli durumu olan bir GRU
(batch_first=True) ve son durumundan altı etikete giden doğrusal bir katman kur; dizileri
pack_padded_sequence ile ver. Parametre sayısını n_params adıyla sakla. Ağı eğitim kümesinde 60
epoch boyunca, karıştırılmış 64 kayıtlık batch'lerle, BCEWithLogitsLoss ve öğrenme hızı 0,01 olan
Adam ile eğit; doğrulama kümesinde ortalama AUC'si en yüksek epoch'un ağırlıklarını sakla.
6. Bu ağla test kümesinde her etiketin AUC değerini hesaplayıp bir tablo olarak yazdır ve AFIB
etiketinin AUC değerini auc_af adıyla sakla.
```

**Beklenen sonuç.** GRU'nun parametre sayısı (n_params) 1.014'tür ve test kümesinde AF'nin AUC değeri (auc_af) en az 0,90'dır.

## Durak 2: Çok etiketli sınıflandırma ve dokuz ritim sınıfı

### Uygulama 2.1: Etiket etiket AUC ve eşikler

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-4)

#### Prompt 2.1: Test kümesinde her etiket ve 9. katta seçilen eşikler

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Prompt 1.2'deki ağı 1-5. adımlardaki gibi kur ve eğit; ancak strat_fold değeri 10 olan test
kayıtlarını da tut ve indir. Eğitimden sonra en iyi epoch'un ağırlıklarını ağa geri yükle.
2. Ağın doğrulama (9. kat) ve test (10. kat) kayıtları için altı etiketin olasılıklarını sigmoid
fonksiyonuyla hesapla.
3. Her etiket için doğrulama kayıtlarında duyarlılık ile özgüllüğün toplamının en yüksek olduğu
eşiği sklearn.metrics.roc_curve ile seç. Bu eşiği test kayıtlarına uygula: Olasılık eşiğe
ulaştığında etiket verilir.
4. Her etiket için test kayıtlarındaki AUC değerini, seçilen eşiği ve bu eşikteki duyarlılığı,
özgüllüğü ve pozitif öngörü değerini, indeksi etiket adı olan ve auc, threshold, se, sp ve ppv
sütunlarını içeren label_table tablosunda sakla ve tabloyu yazdır.
5. Altı etiketin test kayıtlarındaki ROC eğrilerini tek bir grafikte, her eğrinin açıklamasında
etiketin AUC değeriyle çiz.
```

**Beklenen sonuç.** label_table tablosunda altı etiketin her biri için bir satır bulunmaktadır. AFIB'in test kümesindeki AUC değeri en az 0,93'tür ve bütün eşikler 0 ile 1 arasındadır.

### Uygulama 2.2: Mini proje: PhysioNet 2020 Challenge'ın dokuz sınıfı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-5)

#### Prompt 2.2: PhysioNet 2020 Challenge'ın dokuz sınıfı

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Prompt 1.2'deki kayıtları 1. ve 2. adımlardaki gibi indir ve oku; ancak strat_fold değeri 10 olan
test kayıtlarını da tut ve indir.
2. PhysioNet 2020 Challenge'ın veri tabanlarından biri olan CPSC 2018'in dokuz sınıfı için her kayda
dokuz etiket ver: Normal için NORM, AF için AFIB, I-AVB için 1AVB, LBBB için CLBBB, RBBB için CRBBB,
PAC için PAC, PVC için PVC, STD için STD_ ve STE için STE_ ifadesi kaydın sözlüğünde varsa 1, yoksa
0.
3. Prompt 1.2'deki ağı dokuz çıktıyla kur ve 5. adımdaki gibi eğit; doğrulama kümesinde dokuz
sınıfın ortalama AUC'si en yüksek epoch'un ağırlıklarını ağa geri yükle.
4. Test kümesinde her sınıfın kayıt sayısını ve AUC değerini, indeksi sınıfın adı olan ve records
ile auc sütunlarını içeren class_table tablosunda sakla ve yazdır. Dokuz AUC değerini en düşükten en
yükseğe sıralanmış yatay bir çubuk grafikle çiz ve 0,5 düzeyine kesikli bir çizgi ekle.
5. Dokuz sınıfın ortalama AUC değerini mean_auc adıyla sakla.
```

**Beklenen sonuç.** class_table tablosunda dokuz sınıfın her biri için bir satır bulunmaktadır. Ortalama AUC (mean_auc) 0,75 ile 0,95 arasındadır ve sol dal bloğunun (LBBB) AUC değeri en az 0,95'tir.

## Durak 3: Klinik ölçümler ve alarmlar: ST, QTc ve Holter

### Uygulama 3.1: Medyan atım, J noktası ve STEMI alarmı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 6](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-6)

#### Prompt 3.1: Medyan atımda ST sapması ve STEMI alarmı

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PTB-XL veri setinin kayıt tablosunu https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
adresinden ptbxl klasörüne indir (dosya varsa yeniden indirme), ecg_id sütununu indeks yaparak oku
ve strat_fold değeri 9 ya da 10 olan kayıtları tut. Tabloda cinsiyet 0 (erkek) ve 1 (kadın), 90 yaş ve
üstü ise 300 olarak saklanmaktadır; 300 olan yaşları 90 yap. infarction_stadium1 ya da
infarction_stadium2 sütunu "Stadium I" ya da "Stadium I-II" olan kayıtları akut enfarktüs say.
2. Bu kayıtların 100 Hz'deki dosyalarını, https://physionet.org/files/ptb-xl/1.0.3/ adresine
filename_lr sütunundaki yolu ve ".dat" ekini ekleyerek ptbxl klasöründeki aynı yola 16 iş
parçacığıyla indir; var olan dosyaları atla. Her dosya küçük sonlu 16 bitlik işaretli tamsayılardan
oluşmaktadır: 1.000 örneğin her biri için I, II, III, aVR, aVL, aVF, V1-V6 derivasyonları art arda
yer almaktadır ve değerler 1000'e bölündüğünde mV'a dönüşmektedir.
3. Her kaydın R tepelerini prompt 1.3'ün 3. adımındaki yöntemle bul. R tepesinden 30 örnek önceden
55 örnek sonrasına kadar uzanan ve kaydın içinde kalan bütün pencerelerin örnek örnek medyanını
alarak medyan atımı (12 × 86) oluştur.
4. Medyan atımda QRS başlangıcını ve J noktasını bul: Her derivasyonu 1-40 Hz'lik 2. dereceden
Butterworth süzgeciyle filtfilt kullanarak süz, np.gradient ile türevini al, mutlak değerlerini
derivasyonlar boyunca toplayıp 100 ile çarp (toplam eğim). R tepesi 30. örnektedir. 18. ile 44.
örnekler arasındaki toplam eğimin en büyük değerinin yüzde 8'i düzeydir. QRS başlangıcı için 18. ile
30. örnekler arasında toplam eğimin en büyük olduğu örnekten geriye doğru git ve düzeyin altına
inilen ilk örnekte dur (en fazla 18. örneğe kadar). J noktası için 30. ile 38. örnekler arasında
toplam eğimin en büyük olduğu örnekten ileriye doğru git ve düzeyin altına inilen ilk örnekte dur
(en fazla 44. örneğe kadar).
5. Her derivasyonun ST sapmasını J noktasındaki değerden, QRS başlangıcından 6 örnek önce başlayıp 2
örnek önce biten aralığın ortalamasını çıkararak hesapla. Bir derivasyonun eşiği V2 ve V3'te 40 yaş
ve üstündeki erkekler için 0,2 mV, 40 yaşın altındaki erkekler için 0,25 mV, kadınlar için 0,15 mV;
diğer derivasyonlarda 0,1 mV'dur. Anterior (V1-V6), inferior (II, III, aVF) ya da lateral (I, aVL)
gruptan en az iki derivasyon eşiğine ulaştığında alarm ver.
6. Her kayıt için bir satırı olan ve akut enfarktüs (acute) ile alarm (alarm) sütunlarını içeren
st_table tablosunu sakla. Alarmın akut enfarktüslere göre duyarlılığını, özgüllüğünü ve pozitif
öngörü değerini yazdır ve 13913 numaralı kaydın alarmını case_alarm adıyla sakla.
```

**Beklenen sonuç.** st_table tablosunda 9. ve 10. katlardaki 4.381 kayda yakın sayıda satır bulunmaktadır. Alarm birkaç yüz kez çalmakta, akut enfarktüslerin en az yüzde 30'unu yakalamakta ve 13913 numaralı kayıtta da çalmaktadır (case_alarm).

### Uygulama 3.2: QT aralığı ve QTc uzaması için bir risk skoru

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-7)

#### Prompt 3.2: Yatan dört hasta için QTc ve risk skoru

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal kliniğin yatan dört hastasının tablosunu
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/ward.csv
adresinden indir (sütunlar: patient_id, age, sex (F ya da M), main_diagnosis (none, CCS, ACS, HFrEF,
HFpEF), loop_diuretic (1 ya da 0), potassium (mmol/L), qt_drugs (QT'yi uzatan ilaç sayısı), sepsis
(1 ya da 0)). Her hastanın EKG'sini aynı adresteki ecg/<patient_id>.csv dosyasından indir: Dosyada
I, II, III, aVR, aVL, aVF, V1-V6 adlı 12 sütun ve 500 Hz'de 10 saniyelik 5.000 satır vardır;
değerler mV cinsindendir.
2. Her EKG'nin R tepelerini prompt 1.3'ün 3. adımındaki yöntemle, sayıları 500 Hz'e göre
ölçekleyerek bul (hareketli ortalama 75 örnek, tepeler arasında en az 125 örnek) ve ortalama RR
aralığını saniye cinsinden hesapla. Medyan atımı, R tepesinden 0,30 s önceden 0,55 s sonrasına kadar
uzanan pencerelerin medyanı olarak oluştur.
3. QRS başlangıcını prompt 3.1'in 4. adımındaki gibi bul (süreleri 500 Hz'e çevirerek: R tepesinden
60 ms önce ile 70 ms sonra arasındaki toplam eğim ve 10 ms'lik bir düzleştirme). T dalgasının sonunu
V5 derivasyonunda teğet yöntemiyle bul: J noktasından 80 ms sonra başlayan ve bir sonraki R tepesine
kalan yolun yüzde 70'inde biten aralıkta taban çizgisinden en uzak noktayı T tepesi say; tepeden
sonraki 200 ms içinde en dik inişin teğetini taban çizgisine kadar uzat. Taban çizgisi, QRS
başlangıcından 60 ms önce başlayıp 20 ms önce biten aralığın ortalamasıdır. QT, QRS başlangıcından T
sonuna kadar geçen süredir.
4. QTc'yi Bazett formülüyle (QT / RR^0,5) hesapla. Tisdale risk skorunu hesapla: 68 yaş ve üstü 1,
kadın 1, kıvrım diüretiği 1, potasyum 3,5 mmol/L ya da altı 2, QTc 450 ms ya da üstü 2, akut
miyokard enfarktüsü (ACS) 2, bir QT ilacı 3, iki ya da daha fazla ilaç 6, sepsis 3, kalp
yetersizliği (HFrEF ya da HFpEF) 3 puan. 6 puan ve altı düşük, 7-10 orta, 11 ve üstü yüksek risktir.
5. İndeksi patient_id olan ve qtc, points ve risk sütunlarını içeren ward_table tablosunu sakla ve
yazdır.
```

**Beklenen sonuç.** ward_table tablosunda dört hasta bulunmaktadır. QTc değerleri 350 ile 550 ms arasındadır ve VC-0335 numaralı hastanın puanı en az 10'dur.

### Uygulama 3.3: 24 saatlik bir Holter kaydı: Pencereler, AF yükü ve yanlış alarmlar

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-3-3-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-8)

#### Prompt 3.3: Holter kaydında pencereler ve AF yükü

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal kliniğin VC-0128 numaralı hastasının 24 saatlik Holter kaydını
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/holter/VC-0128_beats.csv
adresinden indir. Dosyada kayıt cihazının algıladığı her atım için bir satır vardır: time_s (kaydın
başından itibaren saniye), rr_s (bir önceki atımdan bu yana geçen süre, s; ilk satırda boş) ve af
(atım kardiyoloğun doğruladığı bir AF atağının içindeyse 1, değilse 0). Kayıt saat 08:00'de
başlamaktadır. Aynı klasördeki VC-0128_events.csv dosyası, event sütunu "af" olan satırlarda AF
ataklarının start_s ve end_s değerlerini vermektedir.
2. Kaydı 30 saniyelik pencerelere böl. Her pencere için RR aralıklarının değişim katsayısını
(standart sapma / ortalama), pencerenin gerçek durumunu (atımlarının yarısından fazlası AF ise AF)
ve bir kalite kuralını (0,3 s'den kısa ya da 1,6 s'den uzun bir RR aralığı varsa düşük kaliteli) hesapla.
3. Değişim katsayısı 0,10'u aşan ve kalite kuralına göre düşük kaliteli olmayan pencerelerde AF alarmı ver.
Alarm sayısını, yanlış alarmları ve kaçırılan AF pencerelerini yazdır; yanlış alarmları gün saatine
göre say.
4. Alarm verilen pencerelerin toplam süresinin 24 saate oranını burden_est, AF ataklarının toplam
süresinin 24 saate oranını true_burden adıyla, ikisi de yüzde olarak sakla ve yazdır.
5. RR aralıklarını 24 saat boyunca nokta grafiğiyle çiz, AF ataklarını gölgeli alanlarla göster ve
yatay eksende saatleri 08:00'den başlayarak yaz.
```

**Beklenen sonuç.** Gerçek AF yükü (true_burden) yüzde 15,4'tür ve pencerelerden tahmin edilen yük (burden_est) yüzde 10 ile 20 arasındadır.

## Haftanın projesi: Ritim ve STEMI alarmı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Prompt 3.1'deki STEMI alarmını 1-5. adımlardaki gibi PTB-XL'in 9. ve 10. katlarındaki kayıtlar
için kur; her kayıt için J noktasındaki 12 ST sapmasını, QRS başlangıcını, J noktasını, alarmı ve
alarmın çaldığı grupları sakla.
2. Prompt 1.2'deki ağı 1-5. adımlardaki gibi kur ve eğit (eğitim için 1. ve 2. katları da indir).
Her kaydın AF olasılığını hesapla ve 9. katta duyarlılık ile özgüllüğün toplamının en yüksek olduğu
AF eşiğini seç.
3. İndeksi ecg_id olan ve split, sex, age, acute, I-V6 arasındaki 12 ST sütunu, alarm, groups,
af_prob ve af sütunlarını içeren report tablosunu sakla. Alarmın akut enfarktüslere göre
duyarlılığını, özgüllüğünü ve pozitif öngörü değerini yazdır.
4. Yanlış alarm verilen kayıtların ifadelerini sayıp en sık geçen sekiz ifadeyi yazdır.
5. Bütün eşikleri 0,5, 0,75, 1, 1,25, 1,5 ve 2 ile çarparak alarmı yeniden hesapla; her katsayı için
alarm sayısını, duyarlılığı, özgüllüğü ve pozitif öngörü değerini bir tablo olarak yazdır.
6. CLBBB, PACE ya da WPW ifadesi bulunan kayıtları dışarıda bırakarak üç değeri yeniden yazdır.
7. ipywidgets ile bir ekran kur: 13913 ile başlayan ve alarm verilen kayıtları içeren bir Dropdown,
seçilen kaydın yaşını, cinsiyetini, alarmını, alarmın çaldığı grupları, AF olasılığını ve ifadelerini
gösteren bir HTML bileşeni ve kaydın 12 derivasyonunun medyan atımını PR düzeyi ve J noktasıyla
gösteren bir Image bileşeni; başka bir kayıt seçildiğinde iki bileşeni observe ile güncelle. Output
bileşenini kullanma. Şekillere "PTB-XL, CC BY 4.0" notunu ekle.
8. 13913 numaralı kayıtta alarmın çaldığı grupları case_groups adıyla (metin olarak) sakla.
```

**Beklenen sonuç.** report tablosunda 9. ve 10. katlardaki 4.381 kayda yakın sayıda satır bulunmaktadır. Alarm birkaç yüz kayıtta, 13913 numaralı kayıtta da anterior grupta çalmaktadır ve odanın ekranı hücrenin altında görüntülenmektedir.

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
