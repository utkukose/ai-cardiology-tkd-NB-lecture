# 3. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[3. hafta](README.md) · [English](../../en/week-03/PROMPTS.md)

Bu dosyada 3. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

1. [Bir promptun kullanımı](#bir-promptun-kullan%C4%B1m%C4%B1)
2. [Durak 1: ACDC ölçümleri ve bir sinir ağı](#durak-1-acdc-%C3%B6l%C3%A7%C3%BCmleri-ve-bir-sinir-a%C4%9F%C4%B1)
   - [Uygulama 1.1: ACDC'den ölçümlere](#uygulama-11-acdcden-%C3%B6l%C3%A7%C3%BCmlere)
   - [Uygulama 1.2: Bir nöron ve küçük bir ağ](#uygulama-12-bir-n%C3%B6ron-ve-k%C3%BC%C3%A7%C3%BCk-bir-a%C4%9F)
3. [Durak 2: Sine MR görüntüleri ve bir evrişimli sinir ağı](#durak-2-sine-mr-g%C3%B6r%C3%BCnt%C3%BCleri-ve-bir-evri%C5%9Fimli-sinir-a%C4%9F%C4%B1)
   - [Uygulama 2.1: Görüntüler ve konvolüsyon işlemi](#uygulama-21-g%C3%B6r%C3%BCnt%C3%BCler-ve-konvol%C3%BCsyon-i%C5%9Flemi)
   - [Uygulama 2.2: Sine MR için bir evrişimli sinir ağı](#uygulama-22-sine-mr-i%C3%A7in-bir-evri%C5%9Fimli-sinir-a%C4%9F%C4%B1)
4. [Durak 3: Mini proje: EchoNet-Dynamic (isteğe bağlı)](#durak-3-mini-proje-echonet-dynamic-iste%C4%9Fe-ba%C4%9Fl%C4%B1)
   - [Uygulama 3.1: Mini proje: EchoNet-Dynamic ile normal ve anormal ekokardiyografi (isteğe bağlı)](#uygulama-31-mini-proje-echonet-dynamic-ile-normal-ve-anormal-ekokardiyografi-iste%C4%9Fe-ba%C4%9Fl%C4%B1)
5. [Haftanın projesi: Görüntüleme laboratuvarı](#haftan%C4%B1n-projesi-g%C3%B6r%C3%BCnt%C3%BCleme-laboratuvar%C4%B1)
6. [Düzeltme promptu](#d%C3%BCzeltme-promptu)

## Bir promptun kullanımı

| Adım | Ne yapılır? |
|---|---|
| 1. Kopyalayınız | Promptu kopyalayınız ve Google Colab'daki Gemini'ye ya da tarayıcının başka bir sekmesinde açacağınız ChatGPT, Claude, Copilot veya Gemini gibi bir YZ aracına gönderiniz. |
| 2. Yapıştırınız ve çalıştırınız | YZ aracının verdiği kodu Python Notebook'ta promptun altındaki boş hücreye yapıştırınız ve çalıştırınız. Kod, verisini kendisi indirmektedir. |
| 3. Denetleyiniz | Kontrol hücresini çalıştırınız. Hücre, sonucun doğru olup olmadığını yazmaktadır. |
| 4. Düzeltiniz | Kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa düzeltme promptunu gönderiniz. Sonuç yine doğru değilse *Hazır kod* hücresini açıp çalıştırınız. |
| 5. Açıklatınız ve kaydediniz | YZ aracından kodu sade bir dille açıklamasını isteyiniz; kullandığınız aracı, promptu ve neyi denetlediğinizi YZ kullanım günlüğünüze yazınız. |

## Durak 1: ACDC ölçümleri ve bir sinir ağı

### Uygulama 1.1: ACDC'den ölçümlere

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-1-1-prompt) · [Ders sayfasında Konu 1](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-1)

#### Prompt 1.1: 90 hastanın ölçüm tablosu

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. ACDC veri setinin dosya listesini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
adresinden acdc_files.csv adıyla indir; dosya zaten varsa yeniden indirme. Listede her satır bir
dosyadır ve patient, group, split, ed_frame, es_frame, file ve item_id sütunları bulunmaktadır.
2. group değeri NOR, DCM ya da HCM olan 90 hastanın Info.cfg dosyalarını ve adı _gt.nii.gz ile biten
kontur dosyalarını indir. Bir dosyanın adresi
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download
biçimindedir. Her dosyayı acdc/<patient>/<file> yoluna kaydet ve var olan dosyaları atla.
3. Info.cfg dosyasındaki her satır "Anahtar: değer" biçimindedir; ED, ES, Group, Height (cm) ve
Weight (kg) değerlerini oku.
4. Kontur dosyalarını nibabel ile oku: get_fdata() etiket dizisini, header.get_zooms() bir vokselin
mm cinsinden boyutlarını vermektedir. Etiket 3 sol ventrikül boşluğudur.
5. Her hasta için ED ve ES karelerinden EDV ve ESV değerlerini mL cinsinden (voksel sayısı × voksel
hacmi / 1000), EF'yi yüzde olarak, vücut yüzey alanını (VYA) Mosteller formülüyle (sqrt(boy × kilo /
3600)) ve LVEDVI = EDV / VYA değerini hesapla.
6. Sonuçları measurements adlı bir pandas tablosunda topla; sütunlar patient, group, split, edv,
esv, ef, bsa ve lvedvi olsun. bsa değerini üç, diğer değerleri bir ondalık basamağa yuvarla.
7. Her grubun ortalama LVEDVI ve ortalama EF değerini yazdır.
```

**Beklenen sonuç.** measurements tablosunda 90 satır bulunmaktadır; 101 numaralı hastanın EF değeri yaklaşık yüzde 29,9, LVEDVI değeri yaklaşık 115,6 mL/m²'dir.

### Uygulama 1.2: Bir nöron ve küçük bir ağ

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-2)

#### Prompt 1.2: Kardiyomiyopati için bir nöron ve küçük bir ağ

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. ACDC veri setinin dosya listesini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
adresinden acdc_files.csv adıyla indir; dosya zaten varsa yeniden indirme. Her satır bir dosyadır ve
patient, group, split, ed_frame, es_frame, file ve item_id sütunları bulunmaktadır.
2. group değeri NOR, DCM ya da HCM olan 90 hastanın Info.cfg dosyalarını ve adı _gt.nii.gz ile biten
kontur dosyalarını
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download adresinden
acdc/<patient>/<file> yoluna indir; var olan dosyaları atla. Info.cfg dosyasında ED, ES, Group,
Height ve Weight değerlerini taşıyan "Anahtar: değer" satırları bulunmaktadır.
3. Konturları nibabel ile oku (get_fdata; voksel boyutu için header.get_zooms, mm). Etiket 3 sol
ventrikül boşluğu, etiket 2 miyokarddır. Her hasta için diyastol sonu hacmini mL cinsinden, vücut
yüzey alanını (VYA) sqrt(boy × kilo / 3600) formülüyle ve LVEDVI = EDV / VYA değerini hesapla.
4. Diyastol sonundaki en kalın duvarı mm cinsinden hesapla: En az 20 piksel miyokard içeren her
kesitte, (boşluk veya miyokard) maskesine sampling değeri piksel boyutu olacak biçimde
scipy.ndimage.distance_transform_edt uygula; boşluğun kenarı cavity & ~binary_erosion(cavity) &
binary_dilation(myocardium) ifadesidir; kesitin duvarı, bu kenardaki en büyük uzaklıktan bir piksel
boyutu çıkarılarak bulunmaktadır. En kalın duvar, kesitlerdeki en büyük değerdir.
5. split sütununu kullan: training hastaları eğitim, testing hastaları test içindir. LVEDVI ve en
kalın duvarı eğitim hastalarının ortalaması ve standart sapmasıyla (numpy std) standartlaştır.
Etiket DCM ya da HCM için 1, NOR için 0 olsun.
6. Sigmoid kullanan tek bir nöronu eğitim hastalarında gradyan inişiyle eğit: Ağırlıklar ve bias
0'dan başlasın, 200 adım, öğrenme hızı 0,5, ortalama ikili çapraz entropinin gradyanları. Nöronun
0,5 eşiğindeki test doğruluğunu yazdır ve neuron_accuracy adıyla sakla.
7. PyTorch ile torch.manual_seed(2026) satırından sonra nn.Sequential(nn.Linear(2, 8), nn.ReLU(),
nn.Linear(8, 2)) ağını kur ve bütün eğitim hastalarını birlikte kullanarak 300 epoch boyunca Adam
(öğrenme hızı 0,01) ve nn.CrossEntropyLoss ile eğit. Ağın test doğruluğunu yazdır ve
network_accuracy adıyla sakla.
```

**Beklenen sonuç.** Nöron da ağ da 30 test hastasının en az 27'sini doğru sınıflandırmakta, yani neuron_accuracy ve network_accuracy en az 0,9 olmaktadır.

## Durak 2: Sine MR görüntüleri ve bir evrişimli sinir ağı

### Uygulama 2.1: Görüntüler ve konvolüsyon işlemi

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-3)

#### Prompt 2.1: Bir sine MR kesitinde kenar filtresi

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. ACDC veri setinin dosya listesini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
adresinden acdc_files.csv adıyla indir; dosya zaten varsa yeniden indirme (sütunlar: patient, group,
split, ed_frame, es_frame, file, item_id).
2. patient101 hastasının bütün dosyalarını
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download adresinden
acdc/patient101/<file> yoluna indir; var olan dosyaları atla. Info.cfg dosyasında "Anahtar: değer"
satırları bulunmaktadır; ED, diyastol sonu karesinin numarasıdır.
3. Diyastol sonu görüntüsünü (patient101_frame<ED, iki basamaklı>.nii.gz) ve konturlarını
(..._gt.nii.gz) nibabel ile oku. Etiket 3'ü (sol ventrikül boşluğu) içeren kesitlerin
ortadakini al ve .T ile çevir.
4. Bu kesitte etiket 2 ve 3'ün ağırlık merkezi çevresinden 128 mm'lik bir kare kes ve
scipy.ndimage.map_coordinates (order 1) ile 64 × 64 piksele yeniden örnekle; piksel boyutu
header.get_zooms() ile alınmaktadır. Değerleri 1. ve 99. yüzdelikleri arasında 0 ile 1 aralığına
ölçekle.
5. Dikey kenar filtresini ([[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]]) torch.nn.functional.conv2d ile ve
padding 1 kullanarak uygula; sonucu feature_map adlı 64 × 64 boyutlu bir NumPy dizisi olarak sakla.
2 × 2'lik max pooling'i torch.nn.functional.max_pool2d ile uygula ve 32 × 32 boyutlu sonucu pooled
adıyla sakla.
6. matplotlib ile dört panel göster: kesilen kare bölge, filtre, 0 merkezli kırmızı-mavi renk ölçeğiyle
feature_map ve pooled. Üç dizinin boyutlarını yazdır.
```

**Beklenen sonuç.** feature_map pozitif ve negatif değerler içeren 64 × 64'lük, pooled ise 32 × 32'lik bir dizidir.

### Uygulama 2.2: Sine MR için bir evrişimli sinir ağı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-4)

#### Prompt 2.2: Normal kalp, DKMP ve HKMP için bir evrişimli ağ

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. ACDC veri setinin dosya listesini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
adresinden acdc_files.csv adıyla indir; dosya zaten varsa yeniden indirme (sütunlar: patient, group,
split, ed_frame, es_frame, file, item_id).
2. group değeri NOR, DCM ya da HCM olan 90 hastanın bütün dosyalarını
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download adresinden
acdc/<patient>/<file> yoluna indir; var olan dosyaları atla. Info.cfg dosyasında, diyastol sonu ve
sistol sonu karelerinin numaraları olan ED ve ES değerlerini taşıyan "Anahtar: değer" satırları
bulunmaktadır. Görüntüler <patient>_frame<iki basamak>.nii.gz, konturları ise <patient>_frame<iki
basamak>_gt.nii.gz adını taşımaktadır; dosyaları nibabel ile oku. Etiket 3 sol ventrikül boşluğu,
etiket 2 miyokarddır.
3. Her hasta için, ED anında etiket 3'ü içeren kesitlerin ortasına en yakın üç kesiti seç. Her
kesitte, ED anındaki etiket 2 ve 3'ün ağırlık merkezi (.T uygulandıktan sonra) çevresinden ED ve ES
görüntülerinden 128 mm'lik bir kare kes; kareyi header.get_zooms() ile alınan piksel boyutunu
kullanarak scipy.ndimage.map_coordinates (order 1) ile 64 × 64 piksele yeniden örnekle ve 1. ile 99.
yüzdelikleri arasında 0 ile 1 aralığına ölçekle. ED ve ES karelerini iki kanal olarak üst üste koy.
4. split değeri testing olan hastalar test kümesidir. Eğitim hastalarının sıralanmış adları içinden
her gruptan 5 hastayı np.random.RandomState(2026).choice ile doğrulama için seç; diğerleri eğitim
içindir. Bütün görüntüleri eğitim görüntülerinin ortalaması ve standart sapmasıyla normalleştir.
5. torch.manual_seed(2026) satırından sonra ağı kur: 8, 16 ve 32 filtreli, 3 × 3 ve padding 1 olan
Conv2d katmanlarından oluşan üç blok; her konvolüsyondan sonra BatchNorm2d, ReLU ve MaxPool2d(2);
ardından Flatten, Dropout(0.3) ve Linear(2048, 3).
6. Ağı 40 epoch boyunca Adam (öğrenme hızı 0,003), nn.CrossEntropyLoss ve 16 kesitlik
mini-batch'lerle eğit; kesitlerin sırası, seed değeri 2026 olan bir torch.Generator ile
karıştırılsın. Her epoch'tan sonra değerlendirme modunda doğrulama kesitlerindeki kaybı hesapla ve
doğrulama kaybının en düşük olduğu epoch'un ağırlıklarını sakla.
7. Değerlendirme modunda ve torch.no_grad() içinde test kesitlerinin softmax olasılıklarını hesapla,
her hastanın üç kesitinin olasılıklarının ortalamasını al ve ortalaması en büyük grubu ağın kararı
olarak seç. 30 test hastasındaki doğruluğu patient_accuracy adıyla sakla; karışıklık matrisini
(satırlar: gerçek grup, sütunlar: ağın kararı), her grubun kesinlik, duyarlılık ve F1 değerlerini ve
makro F1 değerini yazdır.
```

**Beklenen sonuç.** 30 test hastasındaki doğruluk olan patient_accuracy en az 0,8'dir.

## Durak 3: Mini proje: EchoNet-Dynamic (isteğe bağlı)

### Uygulama 3.1: Mini proje: EchoNet-Dynamic ile normal ve anormal ekokardiyografi (isteğe bağlı)

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-7)

Bu durak isteğe bağlıdır, çünkü durak için kişisel kayıtla indirilmiş bir EchoNet-Dynamic kopyası gerekmektedir.

#### Prompt 3.1: İki kareden normal ya da anormal EF

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. EchoNet-Dynamic.zip dosyasını zipfile ile, içindekileri çıkarmadan aç. Adı FileList.csv ile biten
dosyayı bul; adın FileList.csv'den önceki bölümü veri setinin klasörüdür. FileList.csv (FileName,
EF, Split) ve VolumeTracings.csv (FileName, Frame) dosyalarını pandas ile oku. Videolar Videos
klasöründedir; FileName değerinde yoksa sonuna .avi ekle.
2. Uzman çizimi bulunan videoları tut. random_state 2026 ile TRAIN kümesinden 1000, TEST kümesinden
400 video seç.
3. Her videonun karelerini geçici bir dosyadan cv2.VideoCapture ile oku, cv2.cvtColor ile gri tona
çevir ve uzman çizimleri bulunan iki kareyi al: Bir videonun VolumeTracings.csv dosyasındaki ilk
karesi sistol sonu, son karesi diyastol sonu karesidir. İki kareyi cv2.INTER_AREA ile 64 × 64
boyutuna getir, 255'e böl ve önce ED olmak üzere iki kanal olarak üst üste koy.
4. EF 50'nin altındaysa etiket 1, değilse 0 olsun. Görüntüleri eğitim görüntülerinin ortalaması ve
standart sapmasıyla normalleştir.
5. torch.manual_seed(2026) satırından sonra 8, 16 ve 32 filtreli, 3 × 3 ve padding 1 olan Conv2d
katmanlarından oluşan üç blok kur; her konvolüsyondan sonra BatchNorm2d, ReLU ve MaxPool2d(2)
gelsin, ardından Flatten, Dropout(0.3) ve Linear(2048, 2). Ağı 15 epoch boyunca Adam (öğrenme hızı
0,003), nn.CrossEntropyLoss ve 32'lik mini-batch'lerle eğit.
6. Değerlendirme modunda test videoları için anormal EF'nin softmax olasılığını hesapla; AUC
değerini (sklearn roc_auc_score) yazdır ve echo_auc adıyla sakla.
```

**Beklenen sonuç.** Yüzde 50'nin altındaki EF'yi ayırt etmedeki başarıyı gösteren echo_auc değeri en az 0,75'tir.

## Haftanın projesi: Görüntüleme laboratuvarı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. ACDC veri setinin dosya listesini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
adresinden acdc_files.csv adıyla indir; dosya zaten varsa yeniden indirme (sütunlar: patient, group,
split, ed_frame, es_frame, file, item_id). group değeri NOR, DCM ya da HCM olan 90 hastanın bütün
dosyalarını https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download
adresinden acdc/<patient>/<file> yoluna indir; var olan dosyaları atla. Info.cfg dosyasında ED, ES,
Group, Height ve Weight değerlerini taşıyan "Anahtar: değer" satırları bulunmaktadır; görüntüler
<patient>_frame<iki basamak>.nii.gz, konturlar <patient>_frame<iki basamak>_gt.nii.gz adını
taşımaktadır (etiket 3: sol ventrikül boşluğu, etiket 2: miyokard). Dosyaları nibabel ile oku.
2. Her hastanın ölçümlerini hesapla: mL cinsinden EDV ve ESV, yüzde olarak EF, vücut yüzey alanı VYA
= sqrt(boy × kilo / 3600), LVEDVI = EDV / VYA ve ED anındaki en kalın duvar (mm). Duvar için, en az
20 piksel miyokard içeren her kesitte (boşluk veya miyokard) maskesine sampling değeri piksel boyutu
olacak biçimde scipy.ndimage.distance_transform_edt uygula; boşluğun kenarı cavity &
~binary_erosion(cavity) & binary_dilation(myocardium) ifadesidir; kesitin duvarı, bu kenardaki en
büyük uzaklıktan bir piksel boyutu çıkarılarak bulunur; kesitlerdeki en büyük değeri al.
3. ACDC kurallarını uygula: LVEDVI > 100 ve EF < 40 ise DCM; değilse en kalın duvar > 15 ve EF >= 50
ise HCM; bunların dışında NOR.
4. Evrişimli ağı şu adımlarla eğit: Her hasta için, ED anında etiket 3'ü içeren kesitlerin ortasına
en yakın üç kesiti seç. Her kesitte, ED anındaki etiket 2 ve 3'ün ağırlık merkezi (.T uygulandıktan
sonra) çevresinden ED ve ES görüntülerinden 128 mm'lik bir kare kes; kareyi header.get_zooms() ile
alınan piksel boyutunu kullanarak scipy.ndimage.map_coordinates (order 1) ile 64 × 64 piksele
yeniden örnekle ve 1. ile 99. yüzdelikleri arasında 0 ile 1 aralığına ölçekle; ED ve ES karelerini
iki kanal olarak üst üste koy. split değeri testing olan hastalar test kümesidir; eğitim
hastalarının sıralanmış adları içinden her gruptan 5 hastayı np.random.RandomState(2026).choice ile
doğrulama için seç. Bütün görüntüleri eğitim görüntülerinin ortalaması ve standart sapmasıyla
normalleştir. torch.manual_seed(2026) satırından sonra 8, 16 ve 32 filtreli, 3 × 3 ve padding 1 olan
Conv2d katmanlarından oluşan üç blok kur; her konvolüsyondan sonra BatchNorm2d, ReLU ve MaxPool2d(2)
gelsin; ardından Flatten, Dropout(0.3) ve Linear(2048, 3) ekle. Ağı 40 epoch boyunca Adam (öğrenme
hızı 0,003), nn.CrossEntropyLoss ve sırası seed değeri 2026 olan bir torch.Generator ile
karıştırılan 16 kesitlik mini-batch'lerle eğit ve doğrulama kaybının en düşük olduğu epoch'un
ağırlıklarını sakla. Değerlendirme modunda ve torch.no_grad() içinde her test hastasının üç
kesitinin softmax olasılıklarının ortalamasını al.
5. Her satırı bir test hastası olan report adlı bir tablo hazırla: group, edv, esv, ef, lvedvi,
wall, kuralların kararı, ağın üç olasılığı, ağın kararı ve iki kararın aynı olup olmadığını belirten
bir not. Kuralların ve ağın kaç hastayı doğru gruba ayırdığını yazdır.
6. ipywidgets ile küçük bir arayüz hazırla: Test hastalarını içeren ve patient134 ile başlayan bir
Dropdown ve seçilen hastanın orta kesitinin ED ve ES karelerini, ağın üç olasılığını gösteren bir
çubuk grafiği ve ön raporunu metin olarak gösteren bir Output alanı.
```

**Beklenen sonuç.** report tablosunda, aralarında patient134'ün de bulunduğu 30 test hastasının her biri için bir satır bulunmaktadır ve laboratuvarın ekranı hücrenin altında görüntülenmektedir.

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
