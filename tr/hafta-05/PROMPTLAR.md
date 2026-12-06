# 5. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[5. hafta](README.md) · [English](../../en/week-05/PROMPTS.md)

Bu dosyada 5. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

1. [Bir promptun kullanımı](#bir-promptun-kullan%C4%B1m%C4%B1)
2. [Durak 1: PTB-XL'de ritim: Kural, 1D CNN ve LSTM](#durak-1-ptb-xlde-ritim-kural-1d-cnn-ve-lstm)
   - [Uygulama 1.1: PTB-XL'deki 12 derivasyonlu EKG'ler](#uygulama-11-ptb-xldeki-12-derivasyonlu-ekgler)
   - [Uygulama 1.2: RR kuralı ve altı etiket için tek boyutlu bir evrişimli ağ](#uygulama-12-rr-kural%C4%B1-ve-alt%C4%B1-etiket-i%C3%A7in-tek-boyutlu-bir-evri%C5%9Fimli-a%C4%9F)
   - [Uygulama 1.3: RR aralıkları üzerinde GRU ve LSTM](#uygulama-13-rr-aral%C4%B1klar%C4%B1-%C3%BCzerinde-gru-ve-lstm)
3. [Durak 2: Çok etiketli sınıflandırma ve dokuz ritim sınıfı](#durak-2-%C3%A7ok-etiketli-s%C4%B1n%C4%B1fland%C4%B1rma-ve-dokuz-ritim-s%C4%B1n%C4%B1f%C4%B1)
   - [Uygulama 2.1: Etiket etiket AUC ve eşikler](#uygulama-21-etiket-etiket-auc-ve-e%C5%9Fikler)
   - [Uygulama 2.2: Mini proje: PhysioNet 2020 Challenge'daki dokuz sınıf](#uygulama-22-mini-proje-physionet-2020-challengedaki-dokuz-s%C4%B1n%C4%B1f)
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

### Uygulama 1.1: PTB-XL'deki 12 derivasyonlu EKG'ler

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-1-1-prompt) · [Ders sayfasında Konu 1](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-1)

#### Prompt 1.1: PTB-XL'deki kayıtlar ve bir kaydın 12 derivasyonu

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PTB-XL veri setindeki kayıtların tablosunu şu adresten ptbxl klasörüne indir; dosya varsa yeniden
indirme:
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
Tabloyu, kayıt numaralarını içeren ecg_id sütunu satır adı olacak biçimde oku ve yalnızca strat_fold
değeri 1, 2, 9 ya da 10 olan kayıtları tut. Değeri 1 ve 2 olan kayıtlar için training, 9 olanlar
için validation, 10 olanlar için test değerini alan bir split sütunu ekle. scp_codes sütunundaki
metin, kayıttaki ifadeleri ve olasılıklarını içeren bir sözlük biçiminde yazılmıştır (örneğin
{'NORM': 100.0, 'SR': 0.0}); bu metinleri sözlüğe çevir ve codes sütununa yaz.
2. Her kümedeki kayıt sayısını ve farklı hasta (patient_id) sayısını bir tablo olarak yazdır. Kayıt
sayılarını, anahtarları training, validation ve test olan n_records adlı bir sözlükte sakla.
3. SR, AFIB, STACH, SBRAD, SARRH ve PVC ifadelerinin her kümede kaç kayıtta geçtiğini bir tablo
olarak yazdır.
4. 13913 numaralı kaydın 100 Hz'deki dosyasını indir. Kayıt dosyalarının adresleri, tablonun
bulunduğu klasörün adresine filename_lr sütunundaki yol ve .dat uzantısı eklenerek
oluşturulmaktadır; bu kaydın dosyası şu adrestedir:
https://physionet.org/files/ptb-xl/1.0.3/records100/13000/13913_lr.dat
Dosyayı ptbxl klasöründe aynı yola kaydet (ptbxl/records100/13000/13913_lr.dat). Her dosyada 1.000
zaman noktasının her biri için 12 derivasyonun (I, II, III, aVR, aVL, aVF, V1-V6) değerleri bu
sırayla ve art arda, 16 bitlik işaretli tamsayılar olarak yer almaktadır; baytların sırası küçük
sonludur (little-endian). Değerler 1000'e bölündüğünde mV'a dönüşmektedir. Kaydı 12 satırlı ve 1000
sütunlu bir sayı dizisi olarak case_ecg adıyla sakla.
5. Bu EKG'deki (case_ecg) 12 derivasyonu, yatay ekseni saniye cinsinden zaman olan 6 × 2'lik bir
grafik düzeninde çiz ve hastanın yaşını, cinsiyetini ve kaydın raporunu (report sütunu) yazdır.
```

**Beklenen sonuç.** n_records sözlüğünde eğitim kümesi için 4.356, doğrulama kümesi için 2.183, test kümesi için 2.198 kayıt bulunmaktadır ve case_ecg 12 × 1000 boyutundadır.

### Uygulama 1.2: RR kuralı ve altı etiket için tek boyutlu bir evrişimli ağ

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-2)

#### Prompt 1.2: Altı ritim etiketi için tek boyutlu bir evrişimli ağ

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. PTB-XL veri setindeki kayıtların tablosunu şu adresten ptbxl klasörüne indir; dosya varsa yeniden
indirme:
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
Tabloyu, kayıt numaralarını içeren ecg_id sütunu satır adı olacak biçimde oku ve yalnızca strat_fold
değeri 1, 2 ya da 9 olan kayıtları tut: 1 ve 2 eğitim, 9 doğrulama kümesidir. Tablodaki scp_codes
sütununda yer alan metin, kayıttaki ifadeleri ve olasılıklarını içeren bir sözlük biçiminde
yazılmıştır (örneğin {'NORM': 100.0, 'SR': 0.0}); bu metinleri sözlüğe çevir.
2. Bu kayıtların 100 Hz'deki dosyalarını indir. Kayıt dosyalarının adresleri, tablonun bulunduğu
klasörün adresine filename_lr sütunundaki yol ve .dat uzantısı eklenerek oluşturulmaktadır; örneğin
13913 numaralı kaydın dosyası şu adrestedir:
https://physionet.org/files/ptb-xl/1.0.3/records100/13000/13913_lr.dat
Dosyaları ptbxl klasöründe aynı yola kaydet (örneğin ptbxl/records100/13000/13913_lr.dat). Daha önce
indirilmiş dosyaları yeniden indirme; indirmeyi hızlandırmak için birkaç dosyayı aynı anda indir.
Her dosyada 1.000 zaman noktasının her biri için 12 derivasyonun (I, II, III, aVR, aVL, aVF, V1-V6)
değerleri bu sırayla ve art arda, 16 bitlik işaretli tamsayılar olarak yer almaktadır; baytların
sırası küçük sonludur (little-endian). Değerler 1000'e bölündüğünde mV'a dönüşmektedir. Kayıtları
kayıt × 12 × 1000 boyutunda bir diziye yerleştir ve değerleri −5 ile 5 mV arasında sınırla.
3. Her kayıt için SR, AFIB, STACH, SBRAD, SARRH ve PVC ifadelerinin kaydın sözlüğünde bulunup
bulunmadığını gösteren altı etiket hazırla: İfade bulunuyorsa etiket 1, bulunmuyorsa 0 olsun.
4. Tek boyutlu bir evrişimli ağ kur. Ağda zaman boyunca adımı 2 olan dört evrişim katmanı bulunsun:
İlk katmanda 12 kanal 7 örneklik çekirdeklerle 32 kanala, ikinci katmanda 5 örneklik çekirdeklerle
64 kanala, üçüncü katmanda yine 5 örneklik çekirdeklerle 64 kanala, dördüncü katmanda da 3 örneklik
çekirdeklerle 128 kanala dönüştürülsün. Her katmanda çekirdek uzunluğunun yarısı kadar (aşağı
yuvarlanmış) dolgu kullanılsın ve her katmandan sonra batch normalizasyonu ve ReLU uygulansın.
Ardından 128 kanalın her birinin zaman boyunca ortalaması alınsın ve altı çıktılı bir doğrusal
katman eklensin. Ağdaki ağırlıkların sayısını bias değerleriyle birlikte n_params adıyla sakla.
5. Ağı eğitim kayıtlarıyla 15 epoch boyunca, her epoch'ta karıştırılan 64 kayıtlık batch'ler hâlinde
eğit. Kayıp, her etiket için ikili çapraz entropi olsun; eğitimde Adam yöntemini ve en yüksek değeri
0,003 olan, önce artıp sonra azalan bir öğrenme hızını kullan. Her epoch'un sonunda doğrulama
kayıtlarında altı etiket için AUC değerlerinin ortalamasını yazdır. Rastgelelik gereken her yerde
2026 sayısını kullan. En yüksek ortalama AUC değerini best_auc, bu değerin elde edildiği epoch'u
best_epoch adıyla sakla.
```

**Beklenen sonuç.** Ağdaki parametre sayısı (n_params) yaklaşık 59.600'dür (derste verilen kodda 59.622) ve doğrulama kümesindeki en iyi ortalama AUC değeri (best_auc) 0,80 ile 0,97 arasındadır.

### Uygulama 1.3: RR aralıkları üzerinde GRU ve LSTM

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-1-3-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-3)

#### Prompt 1.3: RR aralıklarını işleyen bir GRU

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. PTB-XL veri setindeki kayıtların tablosunu şu adresten ptbxl klasörüne indir; dosya varsa yeniden
indirme:
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
Tabloyu, kayıt numaralarını içeren ecg_id sütunu satır adı olacak biçimde oku ve yalnızca strat_fold
değeri 1, 2, 9 ya da 10 olan kayıtları tut: 1 ve 2 eğitim, 9 doğrulama, 10 test kümesidir. Tablodaki
scp_codes sütununda yer alan metin, kayıttaki ifadeleri ve olasılıklarını içeren bir sözlük
biçiminde yazılmıştır (örneğin {'NORM': 100.0, 'SR': 0.0}); bu metinleri sözlüğe çevir. Her kayıt
için SR, AFIB, STACH, SBRAD, SARRH ve PVC ifadelerinin kaydın sözlüğünde bulunup bulunmadığını
gösteren altı etiket hazırla: İfade bulunuyorsa etiket 1, bulunmuyorsa 0 olsun.
2. Bu kayıtların 100 Hz'deki dosyalarını indir. Kayıt dosyalarının adresleri, tablonun bulunduğu
klasörün adresine filename_lr sütunundaki yol ve .dat uzantısı eklenerek oluşturulmaktadır; örneğin
13913 numaralı kaydın dosyası şu adrestedir:
https://physionet.org/files/ptb-xl/1.0.3/records100/13000/13913_lr.dat
Dosyaları ptbxl klasöründe aynı yola kaydet (örneğin ptbxl/records100/13000/13913_lr.dat). Daha önce
indirilmiş dosyaları yeniden indirme; indirmeyi hızlandırmak için birkaç dosyayı aynı anda indir.
Her dosyada 1.000 zaman noktasının her biri için 12 derivasyonun (I, II, III, aVR, aVL, aVF, V1-V6)
değerleri bu sırayla ve art arda, 16 bitlik işaretli tamsayılar olarak yer almaktadır; baytların
sırası küçük sonludur (little-endian). Değerler 1000'e bölündüğünde mV'a dönüşmektedir.
3. Her kaydın R tepelerini bul: Her derivasyonu, 5-15 Hz arasındaki frekansları geçiren 2. dereceden
bir Butterworth süzgeciyle ileri ve geri yönde (faz kaymasız) süz. Süzülmüş sinyalin türevini al ve
100 ile çarp, karesini al ve 15 örneklik bir hareketli ortalamayla düzleştir. Her derivasyonun
sonucunu kendi 99. yüzdeliğine böl ve derivasyonları topla; kayıt boyunca değeri hiç değişmeyen
(düz) bir derivasyon varsa onu toplama katma. Toplamdaki tepelerden, toplamın 99. yüzdeliğinin 0,3
katından yüksek olan ve birbirinden en az 25 örnek uzak olanları R tepeleri olarak al. RR
aralıklarını saniye cinsinden hesapla.
4. Her kaydın ilk 32 RR aralığını (RR − 0,8) / 0,2 ile ölçekle; 32'den kısa dizileri sonlarına sıfır
ekleyerek 32'ye tamamla ve her dizinin gerçek uzunluğunu sakla.
5. Bir GRU kur: Girdi tek bir sayıdan, gizli durum ise 16 sayıdan oluşsun. Son gizli durumdan altı
etikete giden bir doğrusal katman ekle. Ağa her dizinin yalnızca gerçek uzunluğu kadar olan kısmı
verilsin; tamamlamak için eklenen sıfırlar kullanılmasın. Ağdaki ağırlıkların sayısını bias
değerleriyle birlikte n_params adıyla sakla. Ağı eğitim kümesinde 60 epoch boyunca, karıştırılmış 64
kayıtlık batch'lerle eğit; kayıp her etiket için ikili çapraz entropi olsun ve öğrenme hızı 0,01
olan Adam yöntemini kullan. Doğrulama kümesinde ortalama AUC değeri en yüksek olan epoch'taki
ağırlıkları kullan. Rastgelelik gereken her yerde 2026 sayısını kullan.
6. Bu ağla test kümesinde her etiket için AUC değerini hesapla ve bir tablo olarak yazdır. AFIB
etiketi için hesaplanan AUC değerini auc_af adıyla sakla.
```

**Beklenen sonuç.** GRU'daki parametre sayısı (n_params) 1.014'tür ve test kümesinde AF için AUC değeri (auc_af) en az 0,90'dır.

## Durak 2: Çok etiketli sınıflandırma ve dokuz ritim sınıfı

### Uygulama 2.1: Etiket etiket AUC ve eşikler

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-4)

#### Prompt 2.1: Test kümesinde her etiket ve 9. katta seçilen eşikler

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. PTB-XL veri setindeki kayıtların tablosunu şu adresten ptbxl klasörüne indir; dosya varsa yeniden
indirme:
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
Tabloyu, kayıt numaralarını içeren ecg_id sütunu satır adı olacak biçimde oku ve yalnızca strat_fold
değeri 1, 2, 9 ya da 10 olan kayıtları tut: 1 ve 2 eğitim, 9 doğrulama, 10 test kümesidir. Tablodaki
scp_codes sütununda yer alan metin, kayıttaki ifadeleri ve olasılıklarını içeren bir sözlük
biçiminde yazılmıştır (örneğin {'NORM': 100.0, 'SR': 0.0}); bu metinleri sözlüğe çevir.
2. Bu kayıtların 100 Hz'deki dosyalarını indir. Kayıt dosyalarının adresleri, tablonun bulunduğu
klasörün adresine filename_lr sütunundaki yol ve .dat uzantısı eklenerek oluşturulmaktadır; örneğin
13913 numaralı kaydın dosyası şu adrestedir:
https://physionet.org/files/ptb-xl/1.0.3/records100/13000/13913_lr.dat
Dosyaları ptbxl klasöründe aynı yola kaydet (örneğin ptbxl/records100/13000/13913_lr.dat). Daha önce
indirilmiş dosyaları yeniden indirme; indirmeyi hızlandırmak için birkaç dosyayı aynı anda indir.
Her dosyada 1.000 zaman noktasının her biri için 12 derivasyonun (I, II, III, aVR, aVL, aVF, V1-V6)
değerleri bu sırayla ve art arda, 16 bitlik işaretli tamsayılar olarak yer almaktadır; baytların
sırası küçük sonludur (little-endian). Değerler 1000'e bölündüğünde mV'a dönüşmektedir. Kayıtları
kayıt × 12 × 1000 boyutunda bir diziye yerleştir ve değerleri −5 ile 5 mV arasında sınırla.
3. Her kayıt için SR, AFIB, STACH, SBRAD, SARRH ve PVC ifadelerinin kaydın sözlüğünde bulunup
bulunmadığını gösteren altı etiket hazırla: İfade bulunuyorsa etiket 1, bulunmuyorsa 0 olsun.
4. Tek boyutlu bir evrişimli ağ kur. Ağda zaman boyunca adımı 2 olan dört evrişim katmanı bulunsun:
İlk katmanda 12 kanal 7 örneklik çekirdeklerle 32 kanala, ikinci katmanda 5 örneklik çekirdeklerle
64 kanala, üçüncü katmanda yine 5 örneklik çekirdeklerle 64 kanala, dördüncü katmanda da 3 örneklik
çekirdeklerle 128 kanala dönüştürülsün. Her katmanda çekirdek uzunluğunun yarısı kadar (aşağı
yuvarlanmış) dolgu kullanılsın ve her katmandan sonra batch normalizasyonu ve ReLU uygulansın.
Ardından 128 kanalın her birinin zaman boyunca ortalaması alınsın ve altı çıktılı bir doğrusal
katman eklensin.
5. Ağı eğitim kayıtlarıyla 15 epoch boyunca, her epoch'ta karıştırılan 64 kayıtlık batch'ler hâlinde
eğit. Kayıp, her etiket için ikili çapraz entropi olsun; eğitimde Adam yöntemini ve en yüksek değeri
0,003 olan, önce artıp sonra azalan bir öğrenme hızını kullan. Her epoch'un sonunda doğrulama
kayıtlarında altı etiket için AUC değerlerinin ortalamasını yazdır. Rastgelelik gereken her yerde
2026 sayısını kullan. Doğrulama kayıtlarında ortalama AUC değeri en yüksek olan epoch'taki
ağırlıkları kullan.
6. Doğrulama ve test kayıtları için ağı kullanarak altı etiketin olasılıklarını hesapla. Her etiket
için doğrulama kayıtlarında duyarlılık ile özgüllüğün toplamının en yüksek olduğu eşiği seç ve bu
eşiği test kayıtlarına uygula: Olasılık eşiğe ulaştığında etiket verilsin.
7. Her etiket için test kayıtlarındaki AUC değerini, seçilen eşiği ve bu eşikteki duyarlılığı,
özgüllüğü ve pozitif öngörü değerini label_table adlı bir tabloda sakla ve tabloyu yazdır. Tablonun
satır adları etiketlerin adları, sütunları ise auc, threshold, se, sp ve ppv olsun.
8. Altı etiket için test kayıtlarındaki ROC eğrilerini tek bir grafikte çiz; her eğrinin
açıklamasında ilgili etiket için AUC değeri yer alsın.
```

**Beklenen sonuç.** label_table tablosunda altı etiketin her biri için bir satır bulunmaktadır. Test kümesinde AFIB için AUC değeri en az 0,93'tür ve bütün eşikler 0 ile 1 arasındadır.

### Uygulama 2.2: Mini proje: PhysioNet 2020 Challenge'daki dokuz sınıf

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-5)

#### Prompt 2.2: PhysioNet 2020 Challenge'daki dokuz sınıf

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. PTB-XL veri setindeki kayıtların tablosunu şu adresten ptbxl klasörüne indir; dosya varsa yeniden
indirme:
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
Tabloyu, kayıt numaralarını içeren ecg_id sütunu satır adı olacak biçimde oku ve yalnızca strat_fold
değeri 1, 2, 9 ya da 10 olan kayıtları tut: 1 ve 2 eğitim, 9 doğrulama, 10 test kümesidir. Tablodaki
scp_codes sütununda yer alan metin, kayıttaki ifadeleri ve olasılıklarını içeren bir sözlük
biçiminde yazılmıştır (örneğin {'NORM': 100.0, 'SR': 0.0}); bu metinleri sözlüğe çevir.
2. Bu kayıtların 100 Hz'deki dosyalarını indir. Kayıt dosyalarının adresleri, tablonun bulunduğu
klasörün adresine filename_lr sütunundaki yol ve .dat uzantısı eklenerek oluşturulmaktadır; örneğin
13913 numaralı kaydın dosyası şu adrestedir:
https://physionet.org/files/ptb-xl/1.0.3/records100/13000/13913_lr.dat
Dosyaları ptbxl klasöründe aynı yola kaydet (örneğin ptbxl/records100/13000/13913_lr.dat). Daha önce
indirilmiş dosyaları yeniden indirme; indirmeyi hızlandırmak için birkaç dosyayı aynı anda indir.
Her dosyada 1.000 zaman noktasının her biri için 12 derivasyonun (I, II, III, aVR, aVL, aVF, V1-V6)
değerleri bu sırayla ve art arda, 16 bitlik işaretli tamsayılar olarak yer almaktadır; baytların
sırası küçük sonludur (little-endian). Değerler 1000'e bölündüğünde mV'a dönüşmektedir. Kayıtları
kayıt × 12 × 1000 boyutunda bir diziye yerleştir ve değerleri −5 ile 5 mV arasında sınırla.
3. PhysioNet 2020 Challenge'daki veri tabanlarından biri olan CPSC 2018'de dokuz sınıf
bulunmaktadır. Her kayda bu dokuz sınıf için dokuz etiket ver: Normal sınıfı için NORM, AF için
AFIB, I-AVB için 1AVB, LBBB için CLBBB, RBBB için CRBBB, PAC için PAC, PVC için PVC, STD için STD_
ve STE için STE_ ifadesi kaydın sözlüğünde bulunuyorsa etiket 1, bulunmuyorsa 0 olsun.
4. Tek boyutlu bir evrişimli ağ kur. Ağda zaman boyunca adımı 2 olan dört evrişim katmanı bulunsun:
İlk katmanda 12 kanal 7 örneklik çekirdeklerle 32 kanala, ikinci katmanda 5 örneklik çekirdeklerle
64 kanala, üçüncü katmanda yine 5 örneklik çekirdeklerle 64 kanala, dördüncü katmanda da 3 örneklik
çekirdeklerle 128 kanala dönüştürülsün. Her katmanda çekirdek uzunluğunun yarısı kadar (aşağı
yuvarlanmış) dolgu kullanılsın ve her katmandan sonra batch normalizasyonu ve ReLU uygulansın.
Ardından 128 kanalın her birinin zaman boyunca ortalaması alınsın ve dokuz çıktılı bir doğrusal
katman eklensin.
5. Ağı eğitim kayıtlarıyla 15 epoch boyunca, her epoch'ta karıştırılan 64 kayıtlık batch'ler hâlinde
eğit. Kayıp, her etiket için ikili çapraz entropi olsun; eğitimde Adam yöntemini ve en yüksek değeri
0,003 olan, önce artıp sonra azalan bir öğrenme hızını kullan. Her epoch'un sonunda doğrulama
kayıtlarında dokuz sınıf için AUC değerlerinin ortalamasını yazdır. Rastgelelik gereken her yerde
2026 sayısını kullan. Doğrulama kayıtlarında ortalama AUC değeri en yüksek olan epoch'taki
ağırlıkları kullan.
6. Test kümesinde her sınıf için kayıt sayısını ve AUC değerini class_table adlı bir tabloda sakla
ve yazdır. Tablonun satır adları sınıfların adları (Normal, AF, I-AVB, LBBB, RBBB, PAC, PVC, STD ve
STE), sütunları ise records ve auc olsun. Dokuz AUC değerini en düşükten en yükseğe sıralanmış yatay
bir çubuk grafikle çiz ve 0,5 düzeyine kesikli bir çizgi ekle.
7. Dokuz sınıf için AUC değerlerinin ortalamasını mean_auc adıyla sakla.
```

**Beklenen sonuç.** class_table tablosunda dokuz sınıfın her biri için bir satır bulunmaktadır. Ortalama AUC değeri (mean_auc) 0,75 ile 0,95 arasındadır ve sol dal bloğu (LBBB) için AUC değeri en az 0,95'tir.

## Durak 3: Klinik ölçümler ve alarmlar: ST, QTc ve Holter

### Uygulama 3.1: Medyan atım, J noktası ve STEMI alarmı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 6](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-6)

#### Prompt 3.1: Medyan atımda ST sapması ve STEMI alarmı

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PTB-XL veri setindeki kayıtların tablosunu şu adresten ptbxl klasörüne indir; dosya varsa yeniden
indirme:
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
Tabloyu, kayıt numaralarını içeren ecg_id sütunu satır adı olacak biçimde oku ve yalnızca strat_fold
değeri 9 ya da 10 olan kayıtları tut. Tabloda cinsiyet 0 (erkek) ve 1 (kadın) olarak, 90 yaş ve üstü
ise 300 olarak saklanmaktadır; 300 olan yaşları 90 yap. infarction_stadium1 ya da
infarction_stadium2 sütunu "Stadium I" ya da "Stadium I-II" olan kayıtları akut enfarktüs say.
2. Bu kayıtların 100 Hz'deki dosyalarını indir. Kayıt dosyalarının adresleri, tablonun bulunduğu
klasörün adresine filename_lr sütunundaki yol ve .dat uzantısı eklenerek oluşturulmaktadır; örneğin
13913 numaralı kaydın dosyası şu adrestedir:
https://physionet.org/files/ptb-xl/1.0.3/records100/13000/13913_lr.dat
Dosyaları ptbxl klasöründe aynı yola kaydet (örneğin ptbxl/records100/13000/13913_lr.dat). Daha önce
indirilmiş dosyaları yeniden indirme; indirmeyi hızlandırmak için birkaç dosyayı aynı anda indir.
Her dosyada 1.000 zaman noktasının her biri için 12 derivasyonun (I, II, III, aVR, aVL, aVF, V1-V6)
değerleri bu sırayla ve art arda, 16 bitlik işaretli tamsayılar olarak yer almaktadır; baytların
sırası küçük sonludur (little-endian). Değerler 1000'e bölündüğünde mV'a dönüşmektedir.
3. Her kaydın R tepelerini bul: Her derivasyonu, 5-15 Hz arasındaki frekansları geçiren 2. dereceden
bir Butterworth süzgeciyle ileri ve geri yönde (faz kaymasız) süz. Süzülmüş sinyalin türevini al ve
100 ile çarp, karesini al ve 15 örneklik bir hareketli ortalamayla düzleştir. Her derivasyonun
sonucunu kendi 99. yüzdeliğine böl ve derivasyonları topla; kayıt boyunca değeri hiç değişmeyen
(düz) bir derivasyon varsa onu toplama katma. Toplamdaki tepelerden, toplamın 99. yüzdeliğinin 0,3
katından yüksek olan ve birbirinden en az 25 örnek uzak olanları R tepeleri olarak al. Her kayıt
için R tepesinden 30 örnek önceden 55 örnek sonrasına kadar uzanan ve kaydın içinde kalan bütün
pencerelerin örnek örnek medyanını alarak medyan atımı (12 × 86) oluştur.
4. Medyan atımda QRS başlangıcını ve J noktasını bul. Önce toplam eğimi hesapla: Her derivasyonu
1-40 Hz arasındaki frekansları geçiren 2. dereceden bir Butterworth süzgeciyle ileri ve geri yönde
süz, türevini al, türevin mutlak değerlerini derivasyonlar boyunca topla ve 100 ile çarp. R tepesi
medyan atımın 30. örneğindedir. Düzey, 18. ile 44. örnekler arasındaki toplam eğimin en büyük
değerinin yüzde 8'idir. QRS başlangıcı için 18. ile 30. örnekler arasında toplam eğimin en büyük
olduğu örnekten geriye doğru git ve düzeyin altına inilen ilk örnekte dur (en geç 18. örnekte). J
noktası için 30. ile 38. örnekler arasında toplam eğimin en büyük olduğu örnekten ileriye doğru git
ve düzeyin altına inilen ilk örnekte dur (en geç 44. örnekte).
5. Her derivasyonun ST sapmasını, J noktasındaki değerden QRS başlangıcından 6 örnek önce başlayıp 2
örnek önce biten aralığın ortalamasını çıkararak hesapla. Bir derivasyonun eşiği V2 ve V3'te 40 yaş
ve üstündeki erkekler için 0,2 mV, 40 yaşın altındaki erkekler için 0,25 mV, kadınlar için 0,15 mV,
diğer derivasyonlarda 0,1 mV'tur. Anterior (V1-V6), inferior (II, III, aVF) ya da lateral (I, aVL)
gruptan en az iki derivasyon eşiğine ulaştığında alarm ver.
6. Bir tablo oluştur ve st_table adıyla sakla: Tabloda her kayıt için bir satır ile acute (akut
enfarktüs) ve alarm sütunları bulunsun, satır adları ise kayıt numaraları (ecg_id) olsun. Alarmın
akut enfarktüslere göre duyarlılığını, özgüllüğünü ve pozitif öngörü değerini yazdır. 13913 numaralı
kayıtta alarm verilip verilmediğini case_alarm adıyla sakla.
```

**Beklenen sonuç.** st_table tablosunda 9. ve 10. katlardaki 4.381 kayda yakın sayıda satır bulunmaktadır. Alarm birkaç yüz kez çalmaktadır, akut enfarktüslerin en az yüzde 30'u yakalanmaktadır ve alarm 13913 numaralı kayıtta da çalmaktadır (case_alarm).

### Uygulama 3.2: QT aralığı ve QTc uzaması için bir risk skoru

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-7)

#### Prompt 3.2: Yatan dört hasta için QTc ve risk skoru

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal klinikte yatan dört hastanın tablosunu şu adresten indir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/ward.csv
Tabloda patient_id, age, sex (F ya da M), main_diagnosis (none, CCS, ACS, HFrEF ya da HFpEF),
loop_diuretic (kıvrım diüretiği, 1 ya da 0), potassium (mmol/L), qt_drugs (QT'yi uzatan ilaç sayısı)
ve sepsis (1 ya da 0) sütunları bulunmaktadır. Her hastanın EKG'si, aynı klasördeki ecg klasöründe
hastanın numarasıyla adlandırılmış bir CSV dosyasındadır; örneğin VC-0335 numaralı hastanın EKG'si
şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/ecg/VC-0335.csv
Dosyada I, II, III, aVR, aVL, aVF ve V1-V6 adlı 12 sütun ve 500 Hz'de 10 saniyelik 5.000 satır
bulunmaktadır; değerler mV cinsindendir.
2. Her EKG'nin R tepelerini bul: Her derivasyonu, 5-15 Hz arasındaki frekansları geçiren 2.
dereceden bir Butterworth süzgeciyle ileri ve geri yönde süz. Süzülmüş sinyalin türevini al,
karesini al ve 75 örneklik bir hareketli ortalamayla düzleştir. Her derivasyonun sonucunu kendi 99.
yüzdeliğine böl ve 12 derivasyonu topla. Toplamdaki tepelerden, toplamın 99. yüzdeliğinin 0,3
katından yüksek olan ve birbirinden en az 125 örnek uzak olanları R tepeleri olarak al. Ortalama RR
aralığını saniye cinsinden hesapla. Medyan atımı, R tepesinden 0,30 s önceden 0,55 s sonrasına kadar
uzanan ve kaydın içinde kalan pencerelerin örnek örnek medyanı olarak oluştur.
3. Medyan atımda QRS başlangıcını ve J noktasını bul. Önce toplam eğimi hesapla: Her derivasyonu
1-40 Hz arasındaki frekansları geçiren 2. dereceden bir Butterworth süzgeciyle ileri ve geri yönde
süz, türevini al, türevin mutlak değerlerini derivasyonlar boyunca topla ve 10 ms'lik bir hareketli
ortalamayla düzleştir. Düzey, R tepesinden 120 ms önce ile 140 ms sonra arasındaki toplam eğimin en
büyük değerinin yüzde 8'idir. QRS başlangıcı için R tepesinden 120 ms önce ile R tepesi arasında
toplam eğimin en büyük olduğu noktadan geriye doğru git ve düzeyin altına inilen ilk noktada dur (en
geç R tepesinden 120 ms önceki noktada). J noktası için R tepesi ile R tepesinden 80 ms sonrası
arasında toplam eğimin en büyük olduğu noktadan ileriye doğru git ve düzeyin altına inilen ilk
noktada dur (en geç R tepesinden 140 ms sonraki noktada).
4. T dalgasının sonunu V5 derivasyonunda teğet yöntemiyle bul. Taban çizgisi, QRS başlangıcından 60
ms önce başlayıp 20 ms önce biten aralığın ortalamasıdır. Bir sonraki R tepesi, R tepesinden
ortalama RR aralığı kadar sonradır. J noktasından 80 ms sonra başlayan ve J noktasından bir sonraki
R tepesine kalan yolun yüzde 70'inde biten aralıkta taban çizgisinden en uzak noktayı T tepesi say;
aralık medyan atımın sonunu aşıyorsa medyan atımın sonunda bitsin. Tepeden sonraki 200 ms içindeki
en dik inişin (T dalgası negatifse en dik çıkışın) teğetini taban çizgisine kadar uzat; teğetin
taban çizgisini kestiği nokta T dalgasının sonudur. QT, QRS başlangıcından T dalgasının sonuna kadar
geçen süredir.
5. QTc'yi Bazett formülüyle (QT / √RR) hesapla. Tisdale risk skorunu hesapla: 68 yaş ve üstü 1,
kadın 1, kıvrım diüretiği 1, potasyumun 3,5 mmol/L ya da altında olması 2, QTc'nin 450 ms ya da
üstünde olması 2, akut miyokard enfarktüsü (ACS) 2, bir QT ilacı 3, iki ya da daha fazla QT ilacı 6,
sepsis 3, kalp yetersizliği (HFrEF ya da HFpEF) 3 puandır. 6 puan ve altı düşük, 7-10 puan orta, 11
puan ve üstü yüksek risktir.
6. Satır adları patient_id değerleri olan ve qtc, points ve risk sütunlarını içeren ward_table adlı
bir tablo oluştur ve yazdır.
```

**Beklenen sonuç.** ward_table tablosunda dört hasta bulunmaktadır. QTc değerleri 350 ile 550 ms arasındadır ve VC-0335 numaralı hastanın puanı en az 10'dur.

### Uygulama 3.3: 24 saatlik bir Holter kaydı: Pencereler, AF yükü ve yanlış alarmlar

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-3-3-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-8)

#### Prompt 3.3: Holter kaydında pencereler ve AF yükü

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal klinikteki VC-0128 numaralı hastanın 24 saatlik Holter kaydını şu adresten indir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/holter/VC-0128_beats.csv
Dosyada kayıt cihazıyla algılanan her atım için bir satır bulunmaktadır: time_s sütununda kaydın
başından itibaren geçen süre (s), rr_s sütununda bir önceki atımdan bu yana geçen süre (s; ilk
satırda boş), af sütununda ise atımın kardiyoloğun doğruladığı bir AF atağının içinde olup olmadığı
(1 ya da 0) yer almaktadır. Kayıt saat 08:00'de başlamaktadır. AF ataklarının başlangıç ve bitiş
zamanları (start_s ve end_s, s), şu dosyada event sütunu af olan satırlarda verilmektedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/holter/VC-0128_events.csv
2. Kaydı 30 saniyelik pencerelere böl. Her pencere için RR aralıklarının değişim katsayısını
(standart sapma / ortalama) hesapla. Atımların yarısından fazlasının AF olduğu pencereleri gerçekte
AF say. 0,3 s'den kısa ya da 1,6 s'den uzun bir RR aralığı içeren pencereleri düşük kaliteli say.
3. Değişim katsayısı 0,10'u aşan ve düşük kaliteli olmayan pencerelerde AF alarmı ver. Alarm
sayısını, yanlış alarm sayısını ve kaçırılan AF penceresi sayısını yazdır; yanlış alarmları günün
saatlerine göre say.
4. Alarm verilen pencerelerin toplam süresinin 24 saate oranını burden_est, AF ataklarının toplam
süresinin 24 saate oranını true_burden adıyla, ikisini de yüzde olarak sakla ve yazdır.
5. RR aralıklarını 24 saat boyunca nokta grafiğiyle çiz, AF ataklarını gölgeli alanlarla göster ve
yatay eksende saatleri 08:00'den başlayarak yaz.
```

**Beklenen sonuç.** Gerçek AF yükü (true_burden) yüzde 15,4'tür ve pencerelerden tahmin edilen yük (burden_est) yüzde 10 ile 20 arasındadır.

## Haftanın projesi: Ritim ve STEMI alarmı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. PTB-XL veri setindeki kayıtların tablosunu şu adresten ptbxl klasörüne indir; dosya varsa yeniden
indirme:
https://physionet.org/files/ptb-xl/1.0.3/ptbxl_database.csv
Tabloyu, kayıt numaralarını içeren ecg_id sütunu satır adı olacak biçimde oku ve yalnızca strat_fold
değeri 1, 2, 9 ya da 10 olan kayıtları tut: 1 ve 2 eğitim, 9 doğrulama, 10 test kümesidir. Tablodaki
scp_codes sütununda yer alan metin, kayıttaki ifadeleri ve olasılıklarını içeren bir sözlük
biçiminde yazılmıştır (örneğin {'NORM': 100.0, 'SR': 0.0}); bu metinleri sözlüğe çevir. Tabloda
cinsiyet 0 (erkek) ve 1 (kadın) olarak, 90 yaş ve üstü ise 300 olarak saklanmaktadır; 300 olan
yaşları 90 yap. infarction_stadium1 ya da infarction_stadium2 sütunu "Stadium I" ya da "Stadium
I-II" olan kayıtları akut enfarktüs say.
2. Bu kayıtların 100 Hz'deki dosyalarını indir. Kayıt dosyalarının adresleri, tablonun bulunduğu
klasörün adresine filename_lr sütunundaki yol ve .dat uzantısı eklenerek oluşturulmaktadır; örneğin
13913 numaralı kaydın dosyası şu adrestedir:
https://physionet.org/files/ptb-xl/1.0.3/records100/13000/13913_lr.dat
Dosyaları ptbxl klasöründe aynı yola kaydet (örneğin ptbxl/records100/13000/13913_lr.dat). Daha önce
indirilmiş dosyaları yeniden indirme; indirmeyi hızlandırmak için birkaç dosyayı aynı anda indir.
Her dosyada 1.000 zaman noktasının her biri için 12 derivasyonun (I, II, III, aVR, aVL, aVF, V1-V6)
değerleri bu sırayla ve art arda, 16 bitlik işaretli tamsayılar olarak yer almaktadır; baytların
sırası küçük sonludur (little-endian). Değerler 1000'e bölündüğünde mV'a dönüşmektedir.
3. STEMI alarmını 9. ve 10. katlardaki kayıtlar için kur. Her kaydın R tepelerini bul: Her
derivasyonu, 5-15 Hz arasındaki frekansları geçiren 2. dereceden bir Butterworth süzgeciyle ileri ve
geri yönde (faz kaymasız) süz. Süzülmüş sinyalin türevini al ve 100 ile çarp, karesini al ve 15
örneklik bir hareketli ortalamayla düzleştir. Her derivasyonun sonucunu kendi 99. yüzdeliğine böl ve
derivasyonları topla; kayıt boyunca değeri hiç değişmeyen (düz) bir derivasyon varsa onu toplama
katma. Toplamdaki tepelerden, toplamın 99. yüzdeliğinin 0,3 katından yüksek olan ve birbirinden en
az 25 örnek uzak olanları R tepeleri olarak al. Her kayıt için R tepesinden 30 örnek önceden 55
örnek sonrasına kadar uzanan ve kaydın içinde kalan bütün pencerelerin örnek örnek medyanını alarak
medyan atımı (12 × 86) oluştur.
4. Medyan atımda QRS başlangıcını ve J noktasını bul. Önce toplam eğimi hesapla: Her derivasyonu
1-40 Hz arasındaki frekansları geçiren 2. dereceden bir Butterworth süzgeciyle ileri ve geri yönde
süz, türevini al, türevin mutlak değerlerini derivasyonlar boyunca topla ve 100 ile çarp. R tepesi
medyan atımın 30. örneğindedir. Düzey, 18. ile 44. örnekler arasındaki toplam eğimin en büyük
değerinin yüzde 8'idir. QRS başlangıcı için 18. ile 30. örnekler arasında toplam eğimin en büyük
olduğu örnekten geriye doğru git ve düzeyin altına inilen ilk örnekte dur (en geç 18. örnekte). J
noktası için 30. ile 38. örnekler arasında toplam eğimin en büyük olduğu örnekten ileriye doğru git
ve düzeyin altına inilen ilk örnekte dur (en geç 44. örnekte).
5. Her derivasyonun ST sapmasını, J noktasındaki değerden QRS başlangıcından 6 örnek önce başlayıp 2
örnek önce biten aralığın ortalamasını çıkararak hesapla. Bir derivasyonun eşiği V2 ve V3'te 40 yaş
ve üstündeki erkekler için 0,2 mV, 40 yaşın altındaki erkekler için 0,25 mV, kadınlar için 0,15 mV,
diğer derivasyonlarda 0,1 mV'tur. Anterior (V1-V6), inferior (II, III, aVF) ya da lateral (I, aVL)
gruptan en az iki derivasyon eşiğine ulaştığında alarm ver. Her kayıt için J noktasındaki 12 ST
sapmasını, QRS başlangıcını, J noktasını, alarmı ve alarmın çaldığı grupları sakla.
6. AF olasılığını hesaplamak için tek boyutlu bir evrişimli ağ kur. Ağda zaman boyunca adımı 2 olan
dört evrişim katmanı bulunsun: İlk katmanda 12 kanal 7 örneklik çekirdeklerle 32 kanala, ikinci
katmanda 5 örneklik çekirdeklerle 64 kanala, üçüncü katmanda yine 5 örneklik çekirdeklerle 64
kanala, dördüncü katmanda da 3 örneklik çekirdeklerle 128 kanala dönüştürülsün. Her katmanda
çekirdek uzunluğunun yarısı kadar (aşağı yuvarlanmış) dolgu kullanılsın ve her katmandan sonra batch
normalizasyonu ve ReLU uygulansın. Ardından 128 kanalın her birinin zaman boyunca ortalaması alınsın
ve altı çıktılı bir doğrusal katman eklensin. Ağa girdi olarak vermek için kayıtları kayıt × 12 ×
1000 boyutunda bir diziye yerleştir ve değerleri −5 ile 5 mV arasında sınırla. Her kayıt için SR,
AFIB, STACH, SBRAD, SARRH ve PVC ifadelerinin kaydın sözlüğünde bulunup bulunmadığını gösteren altı
etiket hazırla: İfade bulunuyorsa etiket 1, bulunmuyorsa 0 olsun.
7. Ağı eğitim kayıtlarıyla 15 epoch boyunca, her epoch'ta karıştırılan 64 kayıtlık batch'ler hâlinde
eğit. Kayıp, her etiket için ikili çapraz entropi olsun; eğitimde Adam yöntemini ve en yüksek değeri
0,003 olan, önce artıp sonra azalan bir öğrenme hızını kullan. Her epoch'un sonunda doğrulama
kayıtlarında altı etiket için AUC değerlerinin ortalamasını yazdır. Rastgelelik gereken her yerde
2026 sayısını kullan. Doğrulama kayıtlarında ortalama AUC değeri en yüksek olan epoch'taki
ağırlıkları kullan. Her kayıt için AF olasılığını hesapla ve 9. katta duyarlılık ile özgüllüğün
toplamının en yüksek olduğu AF eşiğini seç.
8. Bir tablo oluştur ve report adıyla sakla: Tabloda 9. ve 10. katlardaki her kayıt için bir satır
bulunsun ve satır adları kayıt numaraları (ecg_id) olsun. Tablonun sütunları split, sex, age, acute,
I'den V6'ya kadar 12 ST sütunu, alarm, groups, af_prob ve af olsun. Alarmın akut enfarktüslere göre
duyarlılığını, özgüllüğünü ve pozitif öngörü değerini yazdır.
9. Yanlış alarm verilen kayıtların ifadelerini say ve en sık geçen sekiz ifadeyi yazdır.
10. Bütün eşikleri 0,5, 0,75, 1, 1,25, 1,5 ve 2 ile çarparak alarmı yeniden hesapla; her katsayı
için alarm sayısını, duyarlılığı, özgüllüğü ve pozitif öngörü değerini bir tablo olarak yazdır.
11. CLBBB, PACE ya da WPW ifadesi bulunan kayıtları dışarıda bırakarak bu üç değeri yeniden yazdır.
12. Hücrenin altında etkileşimli bir ekran kur. Ekranda üç bölüm bulunsun: Alarm verilen kayıtları
içeren ve ilk olarak 13913 numaralı kaydın seçili olduğu bir açılır liste, seçilen kayıttaki
hastanın yaşını ve cinsiyetini, alarm kararını, alarmın çaldığı grupları, AF olasılığını ve kaydın
ifadelerini gösteren bir metin alanı ve seçilen kaydın 12 derivasyondaki medyan atımını PR düzeyi ve
J noktasıyla birlikte gösteren bir resim alanı. Başka bir kayıt seçildiğinde metin ve resim
güncellensin. Şekillere "PTB-XL, CC BY 4.0" notunu ekle.
13. 13913 numaralı kayıtta alarmın çaldığı grupları case_groups adıyla metin olarak sakla.
```

**Beklenen sonuç.** report tablosunda 9. ve 10. katlardaki 4.381 kayda yakın sayıda satır bulunmaktadır. Alarm birkaç yüz kayıtta, 13913 numaralı kayıtta da anterior grupta çalmaktadır ve etkileşimli ekran hücrenin altında görüntülenmektedir.

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
