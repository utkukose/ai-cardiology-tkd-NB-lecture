# 4. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[4. hafta](README.md) · [English](../../en/week-04/PROMPTS.md)

Bu dosyada 4. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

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

#### Prompt 1.1: ImageNet'in iki ağı ve gördükleri

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. torchvision'daki EfficientNet-B0 ağını EfficientNet_B0_Weights.IMAGENET1K_V1 ağırlıklarıyla kur
ve değerlendirme moduna al. Bütün parametrelerini say ve sayıyı effnet_params adıyla sakla; son
katmanının (classifier niteliği) parametrelerini say ve classifier_params adıyla sakla.
2. torchvision'daki DenseNet-121 ağını weights=None ile kur ve parametrelerinin sayısını
densenet_params adıyla sakla.
3. ACDC veri setinin dosya listesini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
adresinden acdc_files.csv adıyla indir; dosya zaten varsa yeniden indirme (sütunlar: patient, group,
split, ed_frame, es_frame, file, item_id). patient134 hastasının dosyalarını
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download adresinden
acdc/patient134/<file> yoluna indir; var olan dosyaları atla.
4. patient134_frame01.nii.gz dosyasını nibabel ile oku, üçüncü ekseninin 6 indeksli kesitini al, .T
ile devrik hâline getir, 1. ve 99. yüzdelikleri arasında 0-1 aralığına ölçekle, üç kanal olarak
tekrarla, torch.nn.functional.interpolate (bilinear) ile 224 × 224 boyutuna getir ve her kanalı
ImageNet'in ortalamasıyla (0.485, 0.456, 0.406) ve standart sapmasıyla (0.229, 0.224, 0.225)
normalleştir.
5. Bu görüntü için ImageNet'in en olası beş sınıfını softmax olasılıklarıyla birlikte,
EfficientNet_B0_Weights.IMAGENET1K_V1.meta["categories"] içindeki adları kullanarak yazdır.
6. effnet_params, classifier_params ve densenet_params değerlerini binlik basamakları virgülle
ayırarak yazdır.
```

**Beklenen sonuç.** effnet_params 5.288.548, classifier_params 1.281.000 ve densenet_params 7.978.856'dır.

### Uygulama 1.2: ACDC için dondurulmuş öznitelikler ve yeni bir son katman

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-3)

#### Prompt 1.2: Normal kalp, DKMP ve HKMP için EfficientNet-B0'ın dondurulmuş öznitelikleri

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. ACDC veri setinin dosya listesini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
adresinden acdc_files.csv adıyla indir; dosya zaten varsa yeniden indirme (sütunlar: patient, group,
split, ed_frame, es_frame, file, item_id).
2. group değeri NOR, DCM ya da HCM olan 90 hastanın bütün dosyalarını
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download adresinden
acdc/<patient>/<file> yoluna indir; var olan dosyaları atla. Info.cfg dosyasında, diyastol sonu ve
sistol sonu karelerinin numaraları olan ED ve ES değerlerini içeren "Anahtar: değer" satırları
bulunmaktadır. Görüntüler <patient>_frame<iki basamak>.nii.gz, konturları ise <patient>_frame<iki
basamak>_gt.nii.gz dosyalarıdır (etiket 1 SağV, 2 miyokard, 3 SV).
3. Her hasta için, ED anında etiket 3'ü içeren kesitlerin ortasına en yakın üç kesiti seç. Her
kesitte, ED anındaki etiket 2 ve 3'ün ağırlık merkezi (.T uygulandıktan sonra) çevresinden ED ve ES
görüntülerinden 128 mm'lik bir kare kes; kareyi header.get_zooms() ile alınan piksel boyutunu
kullanarak scipy.ndimage.map_coordinates (order 1) ile 64 × 64 piksele yeniden örnekle ve 0'ın
üzerindeki değerlerin 1. ve 99. yüzdelikleri arasında 0-1 aralığına ölçekle.
4. split değeri testing olan hastalar test kümesidir. Eğitim hastalarının sıralanmış adları içinden
her gruptan 5 hastayı np.random.RandomState(2026).choice ile doğrulama için seç; diğerleri eğitim
içindir.
5. Her kesiti ED, ES ve bunların ortalaması olmak üzere üç kanala dönüştür, 128 × 128 boyutuna getir
(bilinear) ve ImageNet'in ortalamasıyla (0.485, 0.456, 0.406) ve standart sapmasıyla (0.229, 0.224,
0.225) normalleştir.
6. torchvision'daki EfficientNet-B0 ağını EfficientNet_B0_Weights.IMAGENET1K_V1 ağırlıklarıyla
değerlendirme modunda kur ve her kesit için gradyan hesaplamadan avgpool(features(x)) ile 1280
sayıyı hesapla.
7. Eğitim kesitlerinde StandardScaler ve LogisticRegression(C=0.1, max_iter=5000) adımlarından
oluşan bir pipeline eğit. 30 test hastasının her biri için üç kesitin olasılıklarının ortalamasını
al ve ortalaması en büyük grubu seç. 30 test hastasındaki doğruluğu frozen_accuracy adıyla sakla.
8. 1280 özniteliği üç gruba dönüştürecek yeni bir son katmanın ağırlık sayısını, ağırlıklar ve bias
değerleri dâhil, head_weights adıyla sakla; frozen_accuracy ve head_weights değerlerini yazdır.
```

**Beklenen sonuç.** Dondurulmuş özniteliklerle 30 test hastasında elde edilen doğruluk olan frozen_accuracy en az 0,8, head_weights ise 3.843'tür.

## Durak 2: Az sayıda etiketli hastayla öğrenme

### Uygulama 2.1: Az hasta: Dondurulmuş özniteliklere karşı ince ayar

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-4)

#### Prompt 2.1: Dondurulmuş özniteliklerin öğrenme eğrisi

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. ACDC veri setinin dosya listesini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
adresinden acdc_files.csv adıyla indir; dosya zaten varsa yeniden indirme (sütunlar: patient, group,
split, ed_frame, es_frame, file, item_id). group değeri NOR, DCM ya da HCM olan 90 hastanın bütün
dosyalarını https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download
adresinden acdc/<patient>/<file> yoluna indir; var olan dosyaları atla.
2. Her hastanın üç kesitini, test kümesini (split değeri testing) ve grup başına 5 doğrulama
hastasını prompt 1.2'deki gibi hazırla; her kesitin ED, ES ve bunların ortalamasından oluşan, 128 ×
128 boyutundaki ve ImageNet gibi normalleştirilmiş üç kanalından EfficientNet-B0'ın (IMAGENET1K_V1)
1280 dondurulmuş özniteliğini hesapla.
3. rng = np.random.default_rng(2026) ile, k değerleri 1, 2, 5, 10 ve 15 için beşer çekilişte (k = 15
için tek çekilişte), her gruptan k eğitim hastasını grubun sıralanmış adları üzerinde rng.choice ile
tekrarsız olarak NOR, DCM, HCM sırasıyla seç.
4. Her çekilişte seçilen hastaların kesitleri üzerinde StandardScaler ve LogisticRegression(C=0.1,
max_iter=5000) adımlarından oluşan bir pipeline eğit ve her hastanın üç kesitinin olasılıklarının
ortalamasını alarak 30 test hastasındaki doğruluğu hesapla.
5. Her k için bir satırı (indeksi k) ve doğrulukların mean, min ve max sütunlarını içeren bir
tabloyu few_table adıyla sakla, tabloyu yazdır ve ortalamayı k'ye karşı min ile max arasındaki
aralıkla birlikte çiz.
```

**Beklenen sonuç.** few_table tablosunda grup başına 15 hasta için ortalama doğruluk en az 0,8, grup başına tek hasta için ise daha düşüktür.

### Uygulama 2.2: Mini proje: CAMUS ekokardiyogramlarında düşük EF

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-5)

#### Prompt 2.2: İki apikal görüntünün dondurulmuş özniteliklerinden düşük EF

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. CAMUS dosya listesini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
adresinden camus_files.csv adıyla indir; dosya zaten varsa yeniden indirme (sütunlar: patient,
split, file, item_id, bytes). Eğitimin hastaları, sıralanmış adlarıyla split değeri training olan
ilk 200 hasta, split değeri validation olan bütün hastalar ve split değeri testing olan bütün
hastalardır.
2. Bu 300 hastanın bütün dosyalarını
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download adresinden
camus/<patient>/<file> yoluna indir; var olan dosyaları atla ve 8 işçili bir ThreadPoolExecutor
kullan.
3. Bir görüntünün (2CH ya da 4CH) bir fazdaki (ED ya da ES) karesi camus/<patient>/<patient>_<2CH ya da 4CH>_<ED ya da ES>.nii.gz
dosyasıdır; dosyayı nibabel ile oku ve .T ile devrik hâline getir. Info_2CH.cfg dosyasında "Anahtar:
değer" satırları bulunmaktadır; EF anahtarı hastanın ejeksiyon fraksiyonunu vermektedir.
4. Her hasta ve iki görüntünün her biri için ED/255, ES/255 ve bunların ortalamasını üç kanala
yerleştir, 128 × 128 boyutuna getir (bilinear), ImageNet'in ortalaması (0.485, 0.456, 0.406) ve
standart sapmasıyla (0.229, 0.224, 0.225) normalleştir ve gradyan hesaplamadan EfficientNet-B0
ağının (IMAGENET1K_V1, değerlendirme modu) avgpool(features(x)) ile verdiği 1280 sayıyı hesapla. Her
hastanın 2CH ve 4CH özniteliklerini 2560 sayı olarak art arda ekle.
5. EF yüzde 50'nin altındaysa etiket 1'dir. 200 eğitim hastasında StandardScaler ve
LogisticRegression(C=0.1, max_iter=5000) adımlarından oluşan bir pipeline eğit ve 50 test
hastasındaki AUC değerini mini_auc adıyla sakla.
6. rng = np.random.default_rng(2026) ile, her sınıftan rng.choice kullanılarak tekrarsız çekilen 20
eğitim hastasıyla eğitimi on kez tekrarla ve on AUC değerinin ortalamasını mini_auc_20 adıyla sakla.
mini_auc ve mini_auc_20 değerlerini yazdır ve 5. adımdaki modelin ROC eğrisini çiz.
```

**Beklenen sonuç.** 200 eğitim hastasının hepsiyle eğitilen modelin yüzde 50'nin altındaki EF için verdiği AUC değeri olan mini_auc en az 0,75, sınıf başına 20 hastayla elde edilen ortalama AUC olan mini_auc_20 ise daha düşüktür.

## Durak 3: U-Net, otomatik EF ve klinik doğrulama

### Uygulama 3.1: CAMUS ekokardiyogramları için bir U-Net

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-7)

#### Prompt 3.1: SV boşluğu, miyokard ve sol atriyum için bir U-Net

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. CAMUS dosya listesini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
adresinden camus_files.csv adıyla indir; dosya zaten varsa yeniden indirme (sütunlar: patient,
split, file, item_id, bytes). Eğitimin hastaları, sıralanmış adlarıyla split değeri training olan
ilk 200 hasta (eğitim), split değeri validation olan bütün hastalar (doğrulama) ve split değeri
testing olan bütün hastalardır (test).
2. Bu 300 hastanın bütün dosyalarını
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download adresinden
camus/<patient>/<file> yoluna indir; var olan dosyaları atla ve 8 işçili bir ThreadPoolExecutor
kullan.
3. Her hasta için camus/<patient>/<patient>_<2CH ya da 4CH>_<ED ya da ES>.nii.gz dört karesini ve
<...>_gt.nii.gz sınırlarını nibabel ile oku ve .T ile devrik hâline getir. Sınırlardaki etiketler 0
arka plan, 1 SV boşluğu, 2 miyokard ve 3 sol atriyumdur. Görüntüleri PIL ile 96 × 96 boyutuna getir
(bilinear) ve 255'e böl; sınırları en yakın komşuyla yeniden boyutlandır.
4. torch.manual_seed(2026) satırından sonra dört sınıflı bir U-Net kur: Her biri BatchNorm2d ve ReLU
ile devam eden iki Conv2d'den (3 × 3, padding 1) oluşan bloklar; 8, 16 ve 32 kanallı ve max pooling
içeren aşağı doğru üç adım, 64 kanallı bir dip, ConvTranspose2d (2 × 2, stride 2), aynı düzeyin
çıktısıyla birleştirme ve bir bloktan oluşan yukarı doğru üç adım ve 4 kanala giden 1 × 1'lik son
bir Conv2d.
5. Ağı eğitim karelerinde 15 epoch boyunca Adam ve OneCycleLR (bütün adımlar boyunca max_lr 0.003),
seed değeri 2026 olan bir torch.Generator ile karıştırılan 16 karelik mini-batch'ler ve çapraz
entropi + yumuşak Dice kaybı (1 eksi 1-3 sınıflarının ortalama yumuşak Dice değeri; pay ve paydaya 1
eklenmiş) ile eğit. Her epoch'tan sonra değerlendirme modunda doğrulama karelerinde etiket 1'in Dice
katsayısını hesapla ve ortalamanın en yüksek olduğu epoch'un ağırlıklarını sakla.
6. 200 test karesinde etiket 1'in ortalama Dice katsayısını unet_test_dice adıyla sakla, yazdır ve
ağın ağırlıklarını unet_camus.pt adıyla kaydet.
```

**Beklenen sonuç.** SV boşluğunun 200 test karesindeki ortalama Dice katsayısı olan unet_test_dice en az 0,88'dir.

### Uygulama 3.2: Biplan disk yöntemiyle EF

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-8)

#### Prompt 3.2: CAMUS test hastalarında disk yöntemiyle EF

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. CAMUS dosya listesini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
adresinden camus_files.csv adıyla indir; dosya zaten varsa yeniden indirme (sütunlar: patient,
split, file, item_id, bytes). split değeri testing olan hastaların bütün dosyalarını
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download adresinden
camus/<patient>/<file> yoluna indir; var olan dosyaları atla.
2. camus/<patient>/<patient>_<2CH ya da 4CH>_<ED ya da ES>_gt.nii.gz sınırlarını nibabel ile oku ve
.T ile devrik hâline getir; bir pikselin mm cinsinden boyutu (satır, sütun), görüntünün
header.get_zooms() değerinin (zooms[1], zooms[0]) elemanlarıdır. Etiket 1 SV boşluğu, etiket 3 ise
sol atriyumdur. Info_2CH.cfg dosyasında "Anahtar: değer" satırları bulunmaktadır; EF anahtarı
CAMUS'un EF değerini vermektedir.
3. Her karede etiket 1'in en büyük bağlantılı bölgesini delikleri doldurulmuş olarak tut. Halka
olarak, etiket 3'ün iki kez genişletilmesiyle oluşan alanın içinde kalan boşluk piksellerini mm
cinsinden noktalar olarak al; halkanın iki ucu birbirinden en uzak nokta çiftidir, taban noktası da
bu iki ucun ortasıdır. Apeks, boşluğun tabana en uzak noktasıdır.
4. Boşluğu tabandan apekse uzanan eksene dik, 20 eşit parçanın ortalarında 20 diske böl. Her disk
için eksenden dik doğrultu boyunca iki yana 0,25 mm'lik adımlarla boşluktan çıkana kadar ilerle; iki
uzaklığın toplamı çapı vermektedir.
5. Hacim, π/4 × a_i × b_i toplamı (a_i 2CH çapları, b_i 4CH çapları) × kalınlık değerinin mL için
1000'e bölünmesiyle elde edilmektedir. CAMUS'ta olduğu gibi EDV ve ESV'de dört uzun eksenin en
uzununun 20'ye bölümü kalınlık olarak kullanılmaktadır. EF = 100 × (EDV − ESV)/EDV.
6. Bu EF ile CAMUS'un EF'si arasındaki farkın 50 test hastasındaki ortalama mutlak değerini
disc_mae, patient0201 hastasının EF'sini case_ef adıyla sakla ve ikisini de yazdır.
```

**Beklenen sonuç.** 50 test hastasında CAMUS'un EF'sinden ortalama mutlak fark olan disc_mae en çok 2 puan, 201 numaralı hastanın EF'si olan case_ef ise yaklaşık yüzde 42'dir.

### Uygulama 3.3: Uzmanla uyum: Bland-Altman

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-3-prompt) · [Ders sayfasında Konu 9](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-9)

#### Prompt 3.3: Uzmana karşı otomatik EF

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. CAMUS'un eğitimde kullanılan 300 hastasını indir ve dört karelerini prompt 3.1'deki gibi (1-3.
adımlar) 96 × 96 boyutunda hazırla. Her karenin özgün sınırlarını ve bir pikselin mm cinsinden
boyutunu (satır, sütun) = (zooms[1], zooms[0]) sakla.
2. torch.manual_seed(2026) satırından sonra prompt 3.1'deki U-Net'i kur. unet_camus.pt dosyası varsa
ağırlıklarını yükle; yoksa ağı prompt 3.1'deki gibi eğit ve ağırlıkları unet_camus.pt adıyla kaydet.
3. 50 test hastası için ağın softmax olasılıklarını hesapla, bir karenin dört olasılık haritasının
her birini PIL ile karenin özgün boyutuna getir (bilinear) ve olasılığı en büyük sınıfı ağın sınırı
olarak al.
4. Uzmanın ve ağın sınırlarından EDV, ESV ve EF değerlerini prompt 3.2'deki gibi (3-5. adımlar)
biplan disk yöntemiyle hesapla.
5. EF için ağ − uzman farklarını, bunların ortalamasını (bias) ve bias ± 1,96 × SS (SS, ddof=1 ile)
uyum sınırlarını hesapla. Bunları ef_bias, ef_low ve ef_high adlarıyla sakla, yazdır ve EF için bir
Bland-Altman grafiği çiz.
6. Uzmanın ve ağın EF değerlerinin yüzde 40 ve altı, yüzde 41-49 ve yüzde 50 ve üzeri olmak üzere üç
aralıktaki çapraz tablosunu yazdır.
```

**Beklenen sonuç.** Ağın ölçtüğü EF ile uzmanın ölçtüğü EF arasındaki ortalama fark olan ef_bias −8 ile 2 puan arasında, ef_low ve ef_high uyum sınırlarının arası ise 50 puandan azdır.

## Haftanın projesi: Otomatik ejeksiyon fraksiyonu

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. CAMUS'un eğitimde kullanılan 300 hastasını indir, karelerini hazırla ve U-Net'i prompt 3.3'teki
gibi (1. ve 2. adımlar) kur, yükle ya da eğit. Her hastanın cinsiyetini, yaşını ve iki görüntünün
kalitesini Info_2CH.cfg ve Info_4CH.cfg dosyalarından oku.
2. 50 test hastası için ağın sınırlarını özgün boyutta, uzmanın ve ağın sınırlarından EDV, ESV ve EF
değerlerini prompt 3.3'teki gibi (3. ve 4. adımlar) ve her hastanın dört karesinde etiket 1'in
ortalama Dice katsayısını hesapla.
3. Her test hastası için bir satır (indeksi patient) ve sex, age, quality, dice, edv_expert,
esv_expert, ef_expert, edv_network, esv_network, ef_network sütunları ile iki EF'nin aralıklarını
(yüzde 40 ve altı, yüzde 41-49, yüzde 50 ve üzeri) range_expert ve range_network adıyla içeren
report tablosunu sakla.
4. Görüntü kalitesine göre ortalama Dice değerini, EF, EDV ve ESV için ortalama farkı ve uyum
sınırlarını ve iki aralığın çapraz tablosunu yazdır.
5. EF'deki mutlak farkı en büyük üç hastanın dört karesini, uzmanın etiket 1 sınırı yeşil, ağınki
turuncu olarak ve "CAMUS, CC BY-NC-SA 4.0" notuyla göster.
6. ipywidgets ile bir ekran kur: patient0201 ile başlayan 50 test hastalık bir Dropdown, seçilen
hastanın report tablosundaki değerlerini gösteren bir HTML bileşeni ve hastanın dört karesini iki
sınırla gösteren bir Image bileşeni; başka bir hasta seçildiğinde iki bileşeni observe ile güncelle.
Output bileşenini kullanma.
7. patient0201 hastası için ağın EF aralığını case_range adıyla (metin olarak) sakla.
```

**Beklenen sonuç.** report tablosunda 50 test hastasının her biri için bir satır bulunmaktadır; uzmana göre patient0201'in EF'si yaklaşık yüzde 42'dir, case_range EF'nin üç aralığından biridir ve laboratuvarın ekranı hücrenin altında görüntülenmektedir.

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
