# 4. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[4. hafta](README.md) · [English](../../en/week-04/PROMPTS.md)

Bu dosyada 4. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

1. [Bir promptun kullanımı](#bir-promptun-kullan%C4%B1m%C4%B1)
2. [Durak 1: Önceden eğitilmiş bir ağ ve yeni bir son katman](#durak-1-%C3%B6nceden-e%C4%9Fitilmi%C5%9F-bir-a%C4%9F-ve-yeni-bir-son-katman)
   - [Uygulama 1.1: ImageNet'ten EfficientNet-B0 ve DenseNet-121](#uygulama-11-imagenetten-efficientnet-b0-ve-densenet-121)
   - [Uygulama 1.2: ACDC için dondurulmuş öznitelikler ve yeni bir son katman](#uygulama-12-acdc-i%C3%A7in-dondurulmu%C5%9F-%C3%B6znitelikler-ve-yeni-bir-son-katman)
3. [Durak 2: Az sayıda etiketli hastayla öğrenme](#durak-2-az-say%C4%B1da-etiketli-hastayla-%C3%B6%C4%9Frenme)
   - [Uygulama 2.1: Az hasta: Dondurulmuş özniteliklere karşı ince ayar](#uygulama-21-az-hasta-dondurulmu%C5%9F-%C3%B6zniteliklere-kar%C5%9F%C4%B1-ince-ayar)
   - [Uygulama 2.2: Mini proje: CAMUS ekokardiyogramlarında düşük EF](#uygulama-22-mini-proje-camus-ekokardiyogramlar%C4%B1nda-d%C3%BC%C5%9F%C3%BCk-ef)
4. [Durak 3: U-Net, otomatik EF ve klinik doğrulama](#durak-3-u-net-otomatik-ef-ve-klinik-do%C4%9Frulama)
   - [Uygulama 3.1: CAMUS ekokardiyogramları için bir U-Net](#uygulama-31-camus-ekokardiyogramlar%C4%B1-i%C3%A7in-bir-u-net)
   - [Uygulama 3.2: Biplan disk yöntemiyle EF](#uygulama-32-biplan-disk-y%C3%B6ntemiyle-ef)
   - [Uygulama 3.3: Uzmanla uyum: Bland-Altman](#uygulama-33-uzmanla-uyum-bland-altman)
5. [Haftanın projesi: Otomatik ejeksiyon fraksiyonu](#haftan%C4%B1n-projesi-otomatik-ejeksiyon-fraksiyonu)
6. [Düzeltme promptu](#d%C3%BCzeltme-promptu)

## Bir promptun kullanımı

| Adım | Ne yapılır? |
|---|---|
| 1. Kopyalayınız | Promptu kopyalayınız ve Google Colab'daki Gemini'ye ya da tarayıcının başka bir sekmesinde açacağınız ChatGPT, Claude, Copilot veya Gemini gibi bir YZ aracına gönderiniz. |
| 2. Yapıştırınız ve çalıştırınız | YZ aracının verdiği kodu Python Notebook'ta promptun altındaki boş hücreye yapıştırınız ve çalıştırınız. Kod, verisini kendisi indirmektedir. |
| 3. Denetleyiniz | Kontrol hücresini çalıştırınız. Hücre, sonucun doğru olup olmadığını yazmaktadır. |
| 4. Düzeltiniz | Kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa düzeltme promptunu gönderiniz. Sonuç yine doğru değilse *Hazır kod* hücresini açıp çalıştırınız. |
| 5. Açıklatınız ve kaydediniz | YZ aracından kodu sade bir dille açıklamasını isteyiniz; kullandığınız aracı, promptu ve neyi denetlediğinizi YZ kullanım günlüğünüze yazınız. |

## Durak 1: Önceden eğitilmiş bir ağ ve yeni bir son katman

### Uygulama 1.1: ImageNet'ten EfficientNet-B0 ve DenseNet-121

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-1-1-prompt) · [Ders sayfasında Konu 1](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-1)

#### Prompt 1.1: ImageNet ile eğitilmiş iki ağ ve gördükleri

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. ImageNet üzerinde önceden eğitilmiş EfficientNet-B0 ağını kur. Ağdaki bütün ağırlıkların sayısını
bias değerleriyle birlikte effnet_params adıyla sakla. Ağın, 1000 ImageNet sınıfının olasılıklarını
hesaplayan son katmanındaki ağırlıkların sayısını da bias değerleriyle birlikte classifier_params
adıyla sakla.
2. DenseNet-121 ağını önceden eğitilmiş ağırlıklar olmadan kur ve ağırlıklarının sayısını bias
değerleriyle birlikte densenet_params adıyla sakla.
3. ACDC kalp MR veri setindeki dosyaların listesini şu adresten indir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın kümesi (split: training ya da testing) ve
dosyanın adı (file) yer almaktadır. Adı patient134 olan hastanın dosyalarını indir. Bir dosyanın
indirme adresi, listedeki split, patient ve file değerleriyle oluşturulmaktadır; örneğin
patient001_frame01.nii.gz dosyasının adresi şudur:
https://huggingface.co/datasets/MedOtter/ACDC/resolve/main/training/patient001/patient001_frame01.nii.gz
Dosyaları acdc/patient134 klasörüne kaydet ve daha önce indirilmiş dosyaları yeniden indirme.
4. Hastanın diyastol sonundaki kısa eksen kesitleri patient134_frame01.nii.gz dosyasındadır. Bu
dosyada, kesitler 0'dan sayıldığında 6 numaralı olan kesiti EfficientNet-B0'a uygun biçime getir.
Ağın bu kesit için tahmin ettiği en olası beş ImageNet sınıfını adları ve olasılıklarıyla birlikte
yazdır.
5. Üç değeri, yani effnet_params, classifier_params ve densenet_params değerlerini yazdır.
```

**Beklenen sonuç.** effnet_params 5.288.548, classifier_params 1.281.000 ve densenet_params 7.978.856'dır.

### Uygulama 1.2: ACDC için dondurulmuş öznitelikler ve yeni bir son katman

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-3)

#### Prompt 1.2: Normal kalp, DKMP ve HKMP için EfficientNet-B0'ın dondurulmuş öznitelikleri

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. ACDC kalp MR veri setindeki dosyaların listesini şu adresten indir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın grubu (group), hastanın eğitim ya da test
kümesinde olduğu (split: training ya da testing), diyastol sonu ve sistol sonu karelerinin
numaraları (ed_frame ve es_frame), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır.
2. Grubu normal (NOR), dilate kardiyomiyopati (DCM) ya da hipertrofik kardiyomiyopati (HCM) olan 90
hastanın bütün dosyalarını indir. Bir dosyanın indirme adresi, listedeki split, patient ve file
değerleriyle oluşturulmaktadır; örneğin patient001_frame01.nii.gz dosyasının adresi şudur:
https://huggingface.co/datasets/MedOtter/ACDC/resolve/main/training/patient001/patient001_frame01.nii.gz
Her hastanın dosyalarını, acdc klasörünün içinde hastanın adıyla açılan bir klasöre (örneğin
acdc/patient001) kaydet ve daha önce indirilmiş dosyaları yeniden indirme.
3. Her karedeki kısa eksen kesitleri, hastanın adı ve iki basamaklı kare numarasıyla adlandırılmış
bir dosyada yer almaktadır (örneğin patient001_frame01.nii.gz). Uzmanın konturları, adı aynı olup
sonunda _gt bulunan dosyadadır (örneğin patient001_frame01_gt.nii.gz). Konturlarda 1 sağ ventrikülü,
2 miyokardı, 3 sol ventrikül boşluğunu göstermektedir. Piksel boyutu (mm), dosyalardaki başlık
bilgisinde yer almaktadır.
4. Her hasta için diyastol sonunda sol ventrikül boşluğunu içeren kesitlerin ortasındaki üç kesiti
seç. Her kesitte, miyokardın ve sol ventrikül boşluğunun merkezini ortalayan 128 mm × 128 mm'lik bir
kareyi hem diyastol sonu hem sistol sonu görüntüsünden kes. Karelerin parlaklığını, en düşük ve en
yüksek yüzde 1'lik değerleri dışarıda bırakarak 0 ile 1 arasına ölçekle. Diyastol sonu karesini,
sistol sonu karesini ve ikisinin ortalamasını görüntünün üç renk kanalı olarak kullan.
5. ImageNet üzerinde önceden eğitilmiş EfficientNet-B0 ağını ağırlıklarını değiştirmeden
(dondurarak) kullan. Her kesiti 224 × 224 piksele getir ve ImageNet görüntüleri gibi normalleştir.
Ağda sınıflandırma katmanından hemen önce elde edilen 1280 sayıyı kesitin öznitelikleri olarak
hesapla.
6. Eğitim kümesindeki hastaların kesitleriyle, öznitelikleri standartlaştırılmış bir lojistik
regresyon eğit. Test kümesindeki 30 hastanın her biri için üç kesitin olasılıklarının ortalamasını
al ve olasılığı en yüksek grubu hastanın tahmini olarak seç. Test hastalarındaki doğruluğu
frozen_accuracy adıyla sakla.
7. 1280 özniteliği üç gruba dönüştüren yeni bir son katmanın ağırlık sayısını bias değerleriyle
birlikte head_weights adıyla sakla. Bu iki değeri (frozen_accuracy ve head_weights) yazdır.
```

**Beklenen sonuç.** Dondurulmuş özniteliklerle 30 test hastasında elde edilen doğruluk olan frozen_accuracy en az 0,7, head_weights ise 3.843'tür.

## Durak 2: Az sayıda etiketli hastayla öğrenme

### Uygulama 2.1: Az hasta: Dondurulmuş özniteliklere karşı ince ayar

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-4)

#### Prompt 2.1: Dondurulmuş özniteliklerin öğrenme eğrisi

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. ACDC kalp MR veri setindeki dosyaların listesini şu adresten indir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın grubu (group), hastanın eğitim ya da test
kümesinde olduğu (split: training ya da testing), diyastol sonu ve sistol sonu karelerinin
numaraları (ed_frame ve es_frame), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır.
2. Grubu normal (NOR), dilate kardiyomiyopati (DCM) ya da hipertrofik kardiyomiyopati (HCM) olan 90
hastanın bütün dosyalarını indir. Bir dosyanın indirme adresi, listedeki split, patient ve file
değerleriyle oluşturulmaktadır; örneğin patient001_frame01.nii.gz dosyasının adresi şudur:
https://huggingface.co/datasets/MedOtter/ACDC/resolve/main/training/patient001/patient001_frame01.nii.gz
Her hastanın dosyalarını, acdc klasörünün içinde hastanın adıyla açılan bir klasöre (örneğin
acdc/patient001) kaydet ve daha önce indirilmiş dosyaları yeniden indirme.
3. Her karedeki kısa eksen kesitleri, hastanın adı ve iki basamaklı kare numarasıyla adlandırılmış
bir dosyada yer almaktadır (örneğin patient001_frame01.nii.gz). Uzmanın konturları, adı aynı olup
sonunda _gt bulunan dosyadadır (örneğin patient001_frame01_gt.nii.gz). Konturlarda 1 sağ ventrikülü,
2 miyokardı, 3 sol ventrikül boşluğunu göstermektedir. Piksel boyutu (mm), dosyalardaki başlık
bilgisinde yer almaktadır.
4. Her hasta için diyastol sonunda sol ventrikül boşluğunu içeren kesitlerin ortasındaki üç kesiti
seç. Her kesitte, miyokardın ve sol ventrikül boşluğunun merkezini ortalayan 128 mm × 128 mm'lik bir
kareyi hem diyastol sonu hem sistol sonu görüntüsünden kes. Karelerin parlaklığını, en düşük ve en
yüksek yüzde 1'lik değerleri dışarıda bırakarak 0 ile 1 arasına ölçekle. Diyastol sonu karesini,
sistol sonu karesini ve ikisinin ortalamasını görüntünün üç renk kanalı olarak kullan.
5. ImageNet üzerinde önceden eğitilmiş EfficientNet-B0 ağını ağırlıklarını değiştirmeden
(dondurarak) kullan. Her kesiti 224 × 224 piksele getir ve ImageNet görüntüleri gibi normalleştir.
Ağda sınıflandırma katmanından hemen önce elde edilen 1280 sayıyı kesitin öznitelikleri olarak
hesapla.
6. Az sayıda hastayla öğrenmeyi dene: Her k değeri (1, 2, 5, 10 ve 15) için eğitim kümesinin her
grubundan rastgele k hasta seç ve yalnızca bu hastaların kesitleriyle, öznitelikleri
standartlaştırılmış bir lojistik regresyon eğit. Seçimi her k için farklı hastalarla beş kez, k = 15
için bir kez yap. Her seferinde test kümesindeki 30 hastanın doğruluğunu, her hastanın üç kesitinin
olasılıklarını ortalayarak hesapla. Rastgelelik gereken her yerde 2026 sayısını kullan.
7. Her k için doğrulukların ortalamasını, en küçüğünü ve en büyüğünü; satırları k değerleri,
sütunları mean, min ve max olan few_table adlı bir tabloda sakla ve tabloyu yazdır. Ortalama
doğruluğu k'ye göre, en küçük ve en büyük değer arasındaki aralıkla birlikte bir grafikte çiz.
```

**Beklenen sonuç.** few_table tablosunda grup başına 15 hasta için ortalama doğruluk en az 0,7, grup başına tek hasta için ise daha düşüktür.

### Uygulama 2.2: Mini proje: CAMUS ekokardiyogramlarında düşük EF

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-5)

#### Prompt 2.2: İki apikal görüntünün dondurulmuş özniteliklerinden düşük EF

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. CAMUS ekokardiyografi veri setindeki dosyaların listesini şu adresten indir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın kümesi (split: training, validation ya da
testing), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır. Bu uygulamada 300 hasta
kullanılmaktadır: Adları sıralandığında training kümesindeki ilk 200 hasta eğitim, validation
kümesindeki 50 hasta doğrulama, testing kümesindeki 50 hasta da test hastalarıdır.
2. Bu 300 hastanın bütün dosyalarını indir. Bir dosyanın indirme adresi, listedeki patient ve file
değerleriyle oluşturulmaktadır; örneğin patient0001_2CH_ED.nii.gz dosyasının adresi şudur:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Her hastanın dosyalarını, camus klasörünün içinde hastanın adıyla açılan bir klasöre (örneğin
camus/patient0001) kaydet. Daha önce indirilmiş dosyaları yeniden indirme; indirmeyi hızlandırmak
için birkaç dosyayı aynı anda indir. Sunucu 429 yanıtı verirse 30 saniye bekleyip yeniden dene.
3. Her hastanın iki apikal görüntüsü (2CH ve 4CH) bulunmaktadır. Bu görüntülerin diyastol sonu (ED)
ve sistol sonu (ES) kareleri ayrı dosyalarda yer almaktadır; dosyanın adında hastanın adı, görüntü
ve faz bulunmaktadır (örneğin patient0001_2CH_ED.nii.gz). Her hastanın klasöründeki Info_2CH.cfg
dosyasında "EF:" ile başlayan satır, CAMUS veri setinde hasta için verilen ejeksiyon fraksiyonunu
içermektedir (örneğin "EF: 42").
4. Her hastanın her görüntüsü için karelerin parlaklığını 0 ile 1 arasına ölçekle ve diyastol sonu
karesini, sistol sonu karesini ve ikisinin ortalamasını görüntünün üç renk kanalı olarak kullan.
ImageNet üzerinde önceden eğitilmiş EfficientNet-B0 ağını ağırlıklarını değiştirmeden (dondurarak)
kullan: Görüntüyü 224 × 224 piksele getir, ImageNet görüntüleri gibi normalleştir ve ağda
sınıflandırma katmanından hemen önce elde edilen 1280 sayıyı hesapla. Her hastanın 2CH ve 4CH
özniteliklerini art arda ekleyerek 2560 sayı elde et.
5. Ejeksiyon fraksiyonu yüzde 50'nin altında olan hastalar düşük EF grubundadır. 200 eğitim
hastasıyla, öznitelikleri standartlaştırılmış bir lojistik regresyon eğit ve testing kümesindeki 50
hastada düşük EF için AUC değerini mini_auc adıyla sakla. Bu modelin ROC eğrisini çiz.
6. Aynı modeli, eğitim hastalarının her sınıfından rastgele seçilen 20 hastayla on kez eğit ve on
AUC değerinin ortalamasını mini_auc_20 adıyla sakla. Rastgelelik gereken her yerde 2026 sayısını
kullan. mini_auc ve mini_auc_20 değerlerini yazdır.
```

**Beklenen sonuç.** 200 eğitim hastasının hepsiyle eğitilen modelle yüzde 50'nin altındaki EF için hesaplanan AUC değeri olan mini_auc en az 0,7, sınıf başına 20 hastayla elde edilen ortalama AUC olan mini_auc_20 ise daha düşüktür.

## Durak 3: U-Net, otomatik EF ve klinik doğrulama

### Uygulama 3.1: CAMUS ekokardiyogramları için bir U-Net

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-7)

#### Prompt 3.1: SV boşluğu, miyokard ve sol atriyum için bir U-Net

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. CAMUS ekokardiyografi veri setindeki dosyaların listesini şu adresten indir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın kümesi (split: training, validation ya da
testing), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır. Bu uygulamada 300 hasta
kullanılmaktadır: Adları sıralandığında training kümesindeki ilk 200 hasta eğitim, validation
kümesindeki 50 hasta doğrulama, testing kümesindeki 50 hasta da test hastalarıdır.
2. Bu 300 hastanın bütün dosyalarını indir. Bir dosyanın indirme adresi, listedeki patient ve file
değerleriyle oluşturulmaktadır; örneğin patient0001_2CH_ED.nii.gz dosyasının adresi şudur:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Her hastanın dosyalarını, camus klasörünün içinde hastanın adıyla açılan bir klasöre (örneğin
camus/patient0001) kaydet. Daha önce indirilmiş dosyaları yeniden indirme; indirmeyi hızlandırmak
için birkaç dosyayı aynı anda indir. Sunucu 429 yanıtı verirse 30 saniye bekleyip yeniden dene.
3. Her hastanın iki apikal görüntüsünün (2CH ve 4CH) diyastol sonu (ED) ve sistol sonu (ES) kareleri
ayrı dosyalarda yer almaktadır; dosyanın adında hastanın adı, görüntü ve faz bulunmaktadır (örneğin
patient0001_2CH_ED.nii.gz). Uzmanın çizdiği sınırlar, adı aynı olup sonunda _gt bulunan
dosyalardadır (örneğin patient0001_2CH_ED_gt.nii.gz). Sınırlarda 0 arka planı, 1 sol ventrikül (SV)
boşluğunu, 2 miyokardı, 3 sol atriyumu göstermektedir. Her hastanın dört karesini ve sınırlarını 96
× 96 piksele getir. Karelerin parlaklığını 0 ile 1 arasına ölçekle; sınırları küçültürken
etiketlerin değerlerini koru.
4. Dört sınıfı ayıran küçük bir U-Net kur. Kodlayıcıda kanal sayıları 8, 16 ve 32 olan üç düzey, en
altta 64 kanallı bir düzey ve kod çözücüde her düzeyi kodlayıcının aynı düzeyine bağlayan atlama
bağlantıları bulunsun.
5. Ağı eğitim hastalarının kareleriyle 15 epoch boyunca eğit; kayıp, çapraz entropi ile Dice
kaybının toplamı olsun. Her epoch'un sonunda doğrulama hastalarının karelerinde SV boşluğunun
ortalama Dice katsayısını hesapla ve bu değerin en yüksek olduğu epoch'taki ağırlıkları kullan.
Rastgelelik gereken her yerde 2026 sayısını kullan.
6. Test hastalarının 200 karesinde SV boşluğunun ortalama Dice katsayısını unet_test_dice adıyla
sakla ve yazdır. Ağın ağırlıklarını unet_camus.pt adıyla kaydet.
```

**Beklenen sonuç.** SV boşluğunun 200 test karesindeki ortalama Dice katsayısı olan unet_test_dice en az 0,88'dir.

### Uygulama 3.2: Biplan disk yöntemiyle EF

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-8)

#### Prompt 3.2: CAMUS test hastalarında disk yöntemiyle EF

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. CAMUS ekokardiyografi veri setindeki dosyaların listesini şu adresten indir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın kümesi (split: training, validation ya da
testing), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır.
2. Listede split değeri testing olan 50 hastanın bütün dosyalarını indir. Bir dosyanın indirme
adresi, listedeki patient ve file değerleriyle oluşturulmaktadır; örneğin patient0001_2CH_ED.nii.gz
dosyasının adresi şudur:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Her hastanın dosyalarını, camus klasörünün içinde hastanın adıyla açılan bir klasöre (örneğin
camus/patient0001) kaydet ve daha önce indirilmiş dosyaları yeniden indirme.
3. Uzmanın çizdiği sınırlar, adında hastanın adı, görüntü (2CH ya da 4CH) ve faz (ED ya da ES)
bulunan ve sonu _gt ile biten dosyalardadır (örneğin patient0001_2CH_ED_gt.nii.gz). Sınırlarda 1 sol
ventrikül (SV) boşluğunu, 3 sol atriyumu göstermektedir. Piksel boyutları (mm), dosyalardaki başlık
bilgisinde yer almaktadır ve iki eksende farklı olabilir; bütün uzunlukları mm cinsinden hesapla.
Her hastanın klasöründeki Info_2CH.cfg dosyasında "EF:" ile başlayan satır, CAMUS veri setinde hasta
için verilen ejeksiyon fraksiyonunu içermektedir (örneğin "EF: 42").
4. Her karede SV boşluğunun en büyük bağlantılı parçasını, içindeki delikleri doldurarak al. Mitral
halka, SV boşluğunun sol atriyuma komşu pikselleridir; bu pikselleri, sol atriyumu iki piksel
genişleterek bul (hiç piksel bulunamazsa sol atriyumu biraz daha genişlet). Halkanın birbirinden en
uzak iki noktası halkanın uçlarıdır ve bu iki ucun ortası tabandır. Apeks, SV boşluğunun tabana en
uzak noktasıdır.
5. Tabandan apekse uzanan uzun ekseni 20 eşit parçaya böl ve her parçanın ortasında eksene dik bir
disk al. Diskin çapını, eksene dik doğrultuda iki yana 0,25 mm'lik adımlarla SV boşluğundan çıkana
kadar ilerleyerek ölç.
6. Biplan disk yöntemini kullan: Hacim (mL) = π/4 × Σ(a_i × b_i) × disk kalınlığı / 1000; burada a_i
2CH görüntüsündeki, b_i 4CH görüntüsündeki disk çaplarıdır (mm). CAMUS veri setinde olduğu gibi disk
kalınlığı, hem diyastol sonu hem sistol sonu hacminde hastanın dört karesindeki uzun eksenlerin en
uzununun 20'de biridir. EF = 100 × (EDV − ESV) / EDV.
7. Hesapladığın EF ile CAMUS veri setinde verilen EF arasındaki farkın 50 hastadaki ortalama mutlak
değerini disc_mae, patient0201 hastasının EF'sini case_ef adıyla sakla ve ikisini de yazdır.
```

**Beklenen sonuç.** 50 test hastasında CAMUS veri setinde verilen EF'den ortalama mutlak fark olan disc_mae en çok 2 puan, 201 numaralı hastanın EF'si olan case_ef ise yaklaşık yüzde 42'dir.

### Uygulama 3.3: Uzmanla uyum: Bland-Altman

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-3-prompt) · [Ders sayfasında Konu 9](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-9)

#### Prompt 3.3: Uzmana karşı otomatik EF

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. CAMUS ekokardiyografi veri setindeki dosyaların listesini şu adresten indir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın kümesi (split: training, validation ya da
testing), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır. Bu uygulamada 300 hasta
kullanılmaktadır: Adları sıralandığında training kümesindeki ilk 200 hasta eğitim, validation
kümesindeki 50 hasta doğrulama, testing kümesindeki 50 hasta da test hastalarıdır.
2. Bu 300 hastanın bütün dosyalarını indir. Bir dosyanın indirme adresi, listedeki patient ve file
değerleriyle oluşturulmaktadır; örneğin patient0001_2CH_ED.nii.gz dosyasının adresi şudur:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Her hastanın dosyalarını, camus klasörünün içinde hastanın adıyla açılan bir klasöre (örneğin
camus/patient0001) kaydet. Daha önce indirilmiş dosyaları yeniden indirme; indirmeyi hızlandırmak
için birkaç dosyayı aynı anda indir. Sunucu 429 yanıtı verirse 30 saniye bekleyip yeniden dene.
3. Her hastanın iki apikal görüntüsünün (2CH ve 4CH) diyastol sonu (ED) ve sistol sonu (ES) kareleri
ayrı dosyalarda yer almaktadır; dosyanın adında hastanın adı, görüntü ve faz bulunmaktadır (örneğin
patient0001_2CH_ED.nii.gz). Uzmanın çizdiği sınırlar, adı aynı olup sonunda _gt bulunan
dosyalardadır (örneğin patient0001_2CH_ED_gt.nii.gz). Sınırlarda 0 arka planı, 1 sol ventrikül (SV)
boşluğunu, 2 miyokardı, 3 sol atriyumu göstermektedir. Piksel boyutları (mm), dosyalardaki başlık
bilgisinde yer almaktadır ve iki eksende farklı olabilir; bütün uzunlukları mm cinsinden hesapla.
Her hastanın dört karesini ve sınırlarını 96 × 96 piksele getir. Karelerin parlaklığını 0 ile 1
arasına ölçekle; sınırları küçültürken etiketlerin değerlerini koru. Her karenin sınırlarını özgün
boyutuyla da sakla.
4. Dört sınıfı ayıran küçük bir U-Net kur. Kodlayıcıda kanal sayıları 8, 16 ve 32 olan üç düzey, en
altta 64 kanallı bir düzey ve kod çözücüde her düzeyi kodlayıcının aynı düzeyine bağlayan atlama
bağlantıları bulunsun. unet_camus.pt dosyası varsa ve bu ağla uyuşuyorsa ağın ağırlıklarını bu
dosyadan yükle. Dosya yoksa ya da uyuşmuyorsa ağı aşağıdaki gibi eğit ve ağırlıklarını unet_camus.pt
adıyla kaydet: Ağı eğitim hastalarının kareleriyle 15 epoch boyunca eğit; kayıp, çapraz entropi ile
Dice kaybının toplamı olsun. Her epoch'un sonunda doğrulama hastalarının karelerinde SV boşluğunun
ortalama Dice katsayısını hesapla ve bu değerin en yüksek olduğu epoch'taki ağırlıkları kullan.
Rastgelelik gereken her yerde 2026 sayısını kullan.
5. Test hastalarının her karesi için ağın dört sınıf için hesapladığı olasılık haritalarını karenin
özgün boyutuna büyüt ve her pikselde olasılığı en yüksek sınıfı ağın sınırı olarak al.
6. Uzmanın ve ağın sınırlarından EDV, ESV ve EF değerlerini biplan disk yöntemiyle hesapla. Her
karede SV boşluğunun en büyük bağlantılı parçasını, içindeki delikleri doldurarak al. Mitral halka,
SV boşluğunun sol atriyuma komşu pikselleridir; bu pikselleri, sol atriyumu iki piksel genişleterek
bul (hiç piksel bulunamazsa sol atriyumu biraz daha genişlet). Halkanın birbirinden en uzak iki
noktası halkanın uçlarıdır ve bu iki ucun ortası tabandır. Apeks, SV boşluğunun tabana en uzak
noktasıdır. Tabandan apekse uzanan uzun ekseni 20 eşit parçaya böl ve her parçanın ortasında eksene
dik bir disk al. Diskin çapını, eksene dik doğrultuda iki yana 0,25 mm'lik adımlarla SV boşluğundan
çıkana kadar ilerleyerek ölç. Hacim (mL) = π/4 × Σ(a_i × b_i) × disk kalınlığı / 1000; burada a_i
2CH görüntüsündeki, b_i 4CH görüntüsündeki disk çaplarıdır (mm). CAMUS veri setinde olduğu gibi disk
kalınlığı, hem diyastol sonu hem sistol sonu hacminde hastanın dört karesindeki uzun eksenlerin en
uzununun 20'de biridir. EF = 100 × (EDV − ESV) / EDV.
7. Her test hastası için ağın EF'si ile uzmanın EF'si arasındaki farkı (ağ eksi uzman) hesapla.
Farkların ortalamasını ef_bias, ortalama eksi 1,96 standart sapmayı ef_low, ortalama artı 1,96
standart sapmayı ef_high adıyla sakla; standart sapma örneklem standart sapması olsun. Bu üç değeri
yazdır ve EF için bir Bland-Altman grafiği çiz.
8. Uzmanın ve ağın EF değerlerini yüzde 40 ve altı, yüzde 41-49 ve yüzde 50 ve üzeri aralıklarına
ayır ve iki ölçümün çapraz tablosunu yazdır.
```

**Beklenen sonuç.** Ağla ölçülen EF ile uzmanın ölçtüğü EF arasındaki ortalama fark olan ef_bias −10 ile 2 puan arasında, ef_low ve ef_high uyum sınırlarının arası ise 60 puandan azdır.

## Haftanın projesi: Otomatik ejeksiyon fraksiyonu

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. CAMUS ekokardiyografi veri setindeki dosyaların listesini şu adresten indir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın kümesi (split: training, validation ya da
testing), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır. Bu uygulamada 300 hasta
kullanılmaktadır: Adları sıralandığında training kümesindeki ilk 200 hasta eğitim, validation
kümesindeki 50 hasta doğrulama, testing kümesindeki 50 hasta da test hastalarıdır.
2. Bu 300 hastanın bütün dosyalarını indir. Bir dosyanın indirme adresi, listedeki patient ve file
değerleriyle oluşturulmaktadır; örneğin patient0001_2CH_ED.nii.gz dosyasının adresi şudur:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Her hastanın dosyalarını, camus klasörünün içinde hastanın adıyla açılan bir klasöre (örneğin
camus/patient0001) kaydet. Daha önce indirilmiş dosyaları yeniden indirme; indirmeyi hızlandırmak
için birkaç dosyayı aynı anda indir. Sunucu 429 yanıtı verirse 30 saniye bekleyip yeniden dene.
3. Her hastanın iki apikal görüntüsünün (2CH ve 4CH) diyastol sonu (ED) ve sistol sonu (ES) kareleri
ayrı dosyalarda yer almaktadır; dosyanın adında hastanın adı, görüntü ve faz bulunmaktadır (örneğin
patient0001_2CH_ED.nii.gz). Uzmanın çizdiği sınırlar, adı aynı olup sonunda _gt bulunan
dosyalardadır (örneğin patient0001_2CH_ED_gt.nii.gz). Sınırlarda 0 arka planı, 1 sol ventrikül (SV)
boşluğunu, 2 miyokardı, 3 sol atriyumu göstermektedir. Piksel boyutları (mm), dosyalardaki başlık
bilgisinde yer almaktadır ve iki eksende farklı olabilir; bütün uzunlukları mm cinsinden hesapla.
Her hastanın dört karesini ve sınırlarını 96 × 96 piksele getir. Karelerin parlaklığını 0 ile 1
arasına ölçekle; sınırları küçültürken etiketlerin değerlerini koru. Her karenin sınırlarını özgün
boyutuyla da sakla. Her hastanın cinsiyetini (Sex), yaşını (Age) ve iki görüntünün kalitesini
(ImageQuality) hastanın klasöründeki Info_2CH.cfg ve Info_4CH.cfg dosyalarından oku.
4. Dört sınıfı ayıran küçük bir U-Net kur. Kodlayıcıda kanal sayıları 8, 16 ve 32 olan üç düzey, en
altta 64 kanallı bir düzey ve kod çözücüde her düzeyi kodlayıcının aynı düzeyine bağlayan atlama
bağlantıları bulunsun. unet_camus.pt dosyası varsa ve bu ağla uyuşuyorsa ağın ağırlıklarını bu
dosyadan yükle. Dosya yoksa ya da uyuşmuyorsa ağı aşağıdaki gibi eğit ve ağırlıklarını unet_camus.pt
adıyla kaydet: Ağı eğitim hastalarının kareleriyle 15 epoch boyunca eğit; kayıp, çapraz entropi ile
Dice kaybının toplamı olsun. Her epoch'un sonunda doğrulama hastalarının karelerinde SV boşluğunun
ortalama Dice katsayısını hesapla ve bu değerin en yüksek olduğu epoch'taki ağırlıkları kullan.
Rastgelelik gereken her yerde 2026 sayısını kullan.
5. Test hastalarının her karesi için ağın dört sınıf için hesapladığı olasılık haritalarını karenin
özgün boyutuna büyüt ve her pikselde olasılığı en yüksek sınıfı ağın sınırı olarak al. Her hastanın
dört karesinde SV boşluğunun ortalama Dice katsayısını hesapla.
6. Uzmanın ve ağın sınırlarından EDV, ESV ve EF değerlerini biplan disk yöntemiyle hesapla. Her
karede SV boşluğunun en büyük bağlantılı parçasını, içindeki delikleri doldurarak al. Mitral halka,
SV boşluğunun sol atriyuma komşu pikselleridir; bu pikselleri, sol atriyumu iki piksel genişleterek
bul (hiç piksel bulunamazsa sol atriyumu biraz daha genişlet). Halkanın birbirinden en uzak iki
noktası halkanın uçlarıdır ve bu iki ucun ortası tabandır. Apeks, SV boşluğunun tabana en uzak
noktasıdır. Tabandan apekse uzanan uzun ekseni 20 eşit parçaya böl ve her parçanın ortasında eksene
dik bir disk al. Diskin çapını, eksene dik doğrultuda iki yana 0,25 mm'lik adımlarla SV boşluğundan
çıkana kadar ilerleyerek ölç. Hacim (mL) = π/4 × Σ(a_i × b_i) × disk kalınlığı / 1000; burada a_i
2CH görüntüsündeki, b_i 4CH görüntüsündeki disk çaplarıdır (mm). CAMUS veri setinde olduğu gibi disk
kalınlığı, hem diyastol sonu hem sistol sonu hacminde hastanın dört karesindeki uzun eksenlerin en
uzununun 20'de biridir. EF = 100 × (EDV − ESV) / EDV.
7. Her test hastası için bir satırı olan ve satır adları hastaların adları olan report adlı bir
tablo oluştur. Tabloda sex, age, quality, dice, edv_expert, esv_expert, ef_expert, edv_network,
esv_network ve ef_network sütunları ile uzmanın ve ağın EF aralığını ≤40, 41-49 ya da ≥50 olarak
veren range_expert ve range_network sütunları bulunsun.
8. Görüntü kalitesine göre ortalama Dice katsayısını, EF, EDV ve ESV için ağ ile uzman arasındaki
ortalama farkı ve uyum sınırlarını ve iki EF aralığının çapraz tablosunu yazdır.
9. EF'deki mutlak farkı en büyük üç hastanın dört karesini, uzmanın SV boşluğu sınırı yeşil, ağınki
turuncu olacak biçimde ve "CAMUS, CC BY-NC-SA 4.0" notuyla göster.
10. Hücrenin altında etkileşimli bir ekran kur. Ekranda 50 test hastasını içeren ve patient0201 ile
başlayan bir açılır liste, seçilen hastanın report tablosundaki değerlerini gösteren bir metin alanı
ve hastanın dört karesini iki sınırla gösteren bir resim alanı bulunsun. Başka bir hasta
seçildiğinde metin ve resim güncellensin.
11. Adı patient0201 olan hasta için ağın EF aralığını case_range adıyla metin olarak sakla.
```

**Beklenen sonuç.** report tablosunda 50 test hastasının her biri için bir satır bulunmaktadır; uzmana göre patient0201'in EF'si yaklaşık yüzde 42'dir, case_range EF için tanımlanan üç aralıktan biridir ve etkileşimli ekran hücrenin altında görüntülenmektedir.

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
