# 3. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[3. hafta](README.md) · [English](../../en/week-03/PROMPTS.md)

Bu dosyada 3. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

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
1. ACDC kalp MR veri setindeki dosyaların listesini acdc_files.csv adıyla indir; dosya varsa yeniden
indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın grubu (group), hastanın eğitim ya da test
kümesinde olduğu (split: training ya da testing), diyastol sonu ve sistol sonu karelerinin
numaraları (ed_frame ve es_frame), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır.
2. Grubu normal (NOR), dilate kardiyomiyopati (DCM) ya da hipertrofik kardiyomiyopati (HCM) olan 90
hastanın bilgi dosyalarını (Info.cfg) ve adı _gt.nii.gz ile biten kontur dosyalarını indir. Bir
dosyanın indirme adresi, listedeki split, patient ve file değerleriyle oluşturulmaktadır; örneğin
patient001_frame01.nii.gz dosyasının adresi şudur:
https://huggingface.co/datasets/MedOtter/ACDC/resolve/main/training/patient001/patient001_frame01.nii.gz
Her hastanın dosyalarını, acdc klasörünün içinde hastanın adıyla açılan bir klasöre (örneğin
acdc/patient001) kaydet ve daha önce indirilmiş dosyaları yeniden indirme.
3. Bilgi dosyasındaki (Info.cfg) her satır "Anahtar: değer" biçimindedir; ED ve ES değerleri
diyastol sonu ve sistol sonu karelerinin numaralarını, Group hastanın grubunu, Height boyunu (cm),
Weight ise kilosunu (kg) vermektedir.
4. Dosyalar NIfTI biçimindedir. Bir karenin kısa eksen kesitleri, hastanın adını ve iki basamaklı
kare numarasını taşıyan dosyada (örneğin patient001_frame01.nii.gz), uzmanın konturları ise adı aynı
olup sonunda _gt bulunan dosyada (örneğin patient001_frame01_gt.nii.gz) yer almaktadır. Konturlarda
2 miyokardı, 3 sol ventrikül boşluğunu göstermektedir. Bir vokselin mm cinsinden boyutları, dosyanın
başlık bilgisinde yer almaktadır.
5. Her hasta için EDV ve ESV değerlerini diyastol sonu ve sistol sonu konturlarından mL cinsinden
(sol ventrikül boşluğundaki voksel sayısı × bir vokselin hacmi / 1000), EF'yi yüzde olarak, vücut
yüzey alanını (VYA) Mosteller formülüyle (boy × kilo / 3600 değerinin karekökü) ve
LVEDVI = EDV / VYA değerini hesapla.
6. Sonuçları measurements adlı bir tabloda topla; sütunlar patient, group, split, edv, esv, ef, bsa
ve lvedvi olsun. Sütunlardan bsa üç, diğerleri bir ondalık basamağa yuvarlansın.
7. Her grup için ortalama LVEDVI ve ortalama EF değerini yazdır.
```

**Beklenen sonuç.** measurements tablosunda 90 satır bulunmaktadır; 101 numaralı hastanın EF değeri yaklaşık yüzde 29,9, LVEDVI değeri yaklaşık 115,6 mL/m²'dir.

### Uygulama 1.2: Bir nöron ve küçük bir ağ

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-2)

#### Prompt 1.2: Kardiyomiyopati için bir nöron ve küçük bir ağ

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
Rastgelelik gereken her yerde 2026 sayısını kullan.
1. ACDC kalp MR veri setindeki dosyaların listesini acdc_files.csv adıyla indir; dosya varsa yeniden
indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın grubu (group), hastanın eğitim ya da test
kümesinde olduğu (split: training ya da testing), diyastol sonu ve sistol sonu karelerinin
numaraları (ed_frame ve es_frame), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır.
2. Grubu normal (NOR), dilate kardiyomiyopati (DCM) ya da hipertrofik kardiyomiyopati (HCM) olan 90
hastanın bilgi dosyalarını (Info.cfg) ve adı _gt.nii.gz ile biten kontur dosyalarını indir. Bir
dosyanın indirme adresi, listedeki split, patient ve file değerleriyle oluşturulmaktadır; örneğin
patient001_frame01.nii.gz dosyasının adresi şudur:
https://huggingface.co/datasets/MedOtter/ACDC/resolve/main/training/patient001/patient001_frame01.nii.gz
Her hastanın dosyalarını, acdc klasörünün içinde hastanın adıyla açılan bir klasöre (örneğin
acdc/patient001) kaydet ve daha önce indirilmiş dosyaları yeniden indirme.
3. Bilgi dosyasındaki (Info.cfg) her satır "Anahtar: değer" biçimindedir; ED ve ES değerleri
diyastol sonu ve sistol sonu karelerinin numaralarını, Group hastanın grubunu, Height boyunu (cm),
Weight ise kilosunu (kg) vermektedir.
4. Dosyalar NIfTI biçimindedir. Bir karenin kısa eksen kesitleri, hastanın adını ve iki basamaklı
kare numarasını taşıyan dosyada (örneğin patient001_frame01.nii.gz), uzmanın konturları ise adı aynı
olup sonunda _gt bulunan dosyada (örneğin patient001_frame01_gt.nii.gz) yer almaktadır. Konturlarda
2 miyokardı, 3 sol ventrikül boşluğunu göstermektedir. Bir vokselin mm cinsinden boyutları, dosyanın
başlık bilgisinde yer almaktadır.
5. Her hasta için diyastol sonu hacmini (EDV, mL), vücut yüzey alanını (VYA) Mosteller formülüyle
(boy × kilo / 3600 değerinin karekökü) ve LVEDVI = EDV / VYA değerini hesapla.
6. Diyastol sonundaki en kalın duvarı mm cinsinden hesapla: En az 20 piksel miyokard içeren her
kesitte, sol ventrikül boşluğunun miyokarda komşu kenar piksellerinin her birinden, boşluk ve
miyokarddan oluşan bölgenin dışındaki en yakın piksele olan uzaklığı, iki eksendeki piksel
boyutlarını kullanarak mm cinsinden bul. Kesitin duvarı, bu uzaklıkların en büyüğünden bir piksel
boyutu çıkarılarak bulunsun; en kalın duvar, kesitlerdeki en büyük değerdir.
7. Listedeki split değeri training olan hastalar eğitim, testing olan hastalar test hastalarıdır.
LVEDVI ve en kalın duvarı, eğitim hastalarındaki ortalama ve standart sapmayla (hasta sayısına
bölünerek hesaplanan standart sapma) standartlaştır. Etiket DCM ya da HCM için 1, NOR için 0 olsun.
8. Sigmoid etkinleştirmeli tek bir nöronu eğitim hastalarında gradyan inişiyle eğit: Ağırlıklar ve
bias 0'dan başlasın; 200 adım boyunca, öğrenme hızı 0,5 ile, ortalama ikili çapraz entropinin
gradyanlarını kullan. Nöronun 0,5 eşiğindeki test doğruluğunu yazdır ve neuron_accuracy adıyla
sakla.
9. İki girdili, ReLU etkinleştirmeli 8 nöronluk bir gizli katmanı ve iki çıktısı olan küçük bir
sinir ağı kur. Ağı bütün eğitim hastalarını tek seferde kullanarak 300 epoch boyunca Adam
optimizasyonuyla (öğrenme hızı 0,01) ve çapraz entropi kaybıyla eğit. Ağın test doğruluğunu yazdır
ve network_accuracy adıyla sakla.
```

**Beklenen sonuç.** Nöron da ağ da 30 test hastasının en az 27'sini doğru sınıflandırmakta, yani neuron_accuracy ve network_accuracy en az 0,9 olmaktadır.

## Durak 2: Sine MR görüntüleri ve bir evrişimli sinir ağı

### Uygulama 2.1: Görüntüler ve konvolüsyon işlemi

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-3)

#### Prompt 2.1: Bir sine MR kesitinde kenar filtresi

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. ACDC kalp MR veri setindeki dosyaların listesini acdc_files.csv adıyla indir; dosya varsa yeniden
indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın grubu (group), hastanın eğitim ya da test
kümesinde olduğu (split: training ya da testing), diyastol sonu ve sistol sonu karelerinin
numaraları (ed_frame ve es_frame), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır.
2. Adı patient101 olan hastanın listedeki bütün dosyalarını indir. Bir dosyanın indirme adresi,
listedeki split, patient ve file değerleriyle oluşturulmaktadır; örneğin patient001_frame01.nii.gz
dosyasının adresi şudur:
https://huggingface.co/datasets/MedOtter/ACDC/resolve/main/training/patient001/patient001_frame01.nii.gz
Dosyaları acdc/patient101 klasörüne kaydet ve daha önce indirilmiş dosyaları yeniden indirme. Bilgi
dosyasındaki (Info.cfg) her satır "Anahtar: değer" biçimindedir; ED, diyastol sonu karesinin
numarasıdır.
3. Dosyalar NIfTI biçimindedir. Bir karenin kısa eksen kesitleri, hastanın adını ve iki basamaklı
kare numarasını taşıyan dosyada (örneğin patient101_frame01.nii.gz), uzmanın konturları ise adı aynı
olup sonunda _gt bulunan dosyada (örneğin patient101_frame01_gt.nii.gz) yer almaktadır. Konturlarda
2 miyokardı, 3 sol ventrikül boşluğunu göstermektedir. Bir vokselin mm cinsinden boyutları, dosyanın
başlık bilgisinde yer almaktadır. Diyastol sonu görüntüsünü ve konturlarını oku. Sol ventrikül
boşluğunu içeren kesitlerin ortadakini al; bu kesitte görüntünün ve konturların satırlarıyla
sütunlarının yerini değiştir (transpoz).
4. Bu kesitte miyokardın ve sol ventrikül boşluğunun ağırlık merkezini ortalayan 128 mm × 128 mm'lik
bir kareyi, doğrusal aradeğerlemeyle 64 × 64 piksele yeniden örnekleyerek kes. Karenin parlaklığını,
en düşük ve en yüksek yüzde 1'lik değerleri dışarıda bırakarak 0 ile 1 arasına ölçekle.
5. Dikey kenarları bulan 3 × 3'lük bir filtre kur: Filtrenin sol sütunu yukarıdan aşağıya −1, −2,
−1, orta sütunu 0, 0, 0, sağ sütunu 1, 2, 1 olsun. Filtreyi PyTorch'taki iki boyutlu konvolüsyonla,
kenarlara birer piksel sıfır ekleyerek uygula ve sonucu feature_map adıyla 64 × 64 boyutlu bir dizi
olarak sakla. Sonuca 2 × 2'lik max pooling uygula ve 32 × 32 boyutlu sonucu pooled adıyla sakla.
6. Dört panel çiz: Kesilen kare, filtre, 0 merkezli kırmızı-mavi bir renk ölçeğiyle feature_map ve
pooled. Üç dizinin boyutlarını yazdır.
```

**Beklenen sonuç.** feature_map pozitif ve negatif değerler içeren 64 × 64'lük, pooled ise 32 × 32'lik bir dizidir.

### Uygulama 2.2: Sine MR için bir evrişimli sinir ağı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-4)

#### Prompt 2.2: Normal kalp, DKMP ve HKMP için bir evrişimli ağ

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
Rastgelelik gereken her yerde 2026 sayısını kullan.
1. ACDC kalp MR veri setindeki dosyaların listesini acdc_files.csv adıyla indir; dosya varsa yeniden
indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın grubu (group), hastanın eğitim ya da test
kümesinde olduğu (split: training ya da testing), diyastol sonu ve sistol sonu karelerinin
numaraları (ed_frame ve es_frame), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır.
2. Grubu normal (NOR), dilate kardiyomiyopati (DCM) ya da hipertrofik kardiyomiyopati (HCM) olan 90
hastanın listedeki bütün dosyalarını indir. Bir dosyanın indirme adresi, listedeki split, patient ve
file değerleriyle oluşturulmaktadır; örneğin patient001_frame01.nii.gz dosyasının adresi şudur:
https://huggingface.co/datasets/MedOtter/ACDC/resolve/main/training/patient001/patient001_frame01.nii.gz
Her hastanın dosyalarını, acdc klasörünün içinde hastanın adıyla açılan bir klasöre (örneğin
acdc/patient001) kaydet ve daha önce indirilmiş dosyaları yeniden indirme.
3. Bilgi dosyasındaki (Info.cfg) her satır "Anahtar: değer" biçimindedir; ED ve ES değerleri
diyastol sonu ve sistol sonu karelerinin numaralarını, Group hastanın grubunu, Height boyunu (cm),
Weight ise kilosunu (kg) vermektedir. Dosyalar NIfTI biçimindedir. Bir karenin kısa eksen kesitleri,
hastanın adını ve iki basamaklı kare numarasını taşıyan dosyada (örneğin patient001_frame01.nii.gz),
uzmanın konturları ise adı aynı olup sonunda _gt bulunan dosyada (örneğin
patient001_frame01_gt.nii.gz) yer almaktadır. Konturlarda 2 miyokardı, 3 sol ventrikül boşluğunu
göstermektedir. Bir vokselin mm cinsinden boyutları, dosyanın başlık bilgisinde yer almaktadır.
4. Her hasta için diyastol sonunda sol ventrikül boşluğunu içeren kesitlerin ortadakine en yakın üç
kesiti seç. Her kesitte görüntülerin ve konturların satırlarıyla sütunlarının yerini değiştir
(transpoz). Diyastol sonu konturlarında miyokardın ve sol ventrikül boşluğunun ağırlık merkezini
ortalayan 128 mm × 128 mm'lik bir kareyi hem diyastol sonu hem sistol sonu görüntüsünden, doğrusal
aradeğerlemeyle 64 × 64 piksele yeniden örnekleyerek kes. Her karenin parlaklığını, en düşük ve en
yüksek yüzde 1'lik değerleri dışarıda bırakarak 0 ile 1 arasına ölçekle. Diyastol sonu ve sistol
sonu karelerini iki kanal olarak üst üste koy.
5. Listedeki split değeri testing olan 30 hasta test hastalarıdır. Eğitim hastalarının adları
sıralandığında her gruptan 5 hastayı doğrulama için rastgele seç; kalan 45 hasta eğitim içindir.
Bütün görüntüleri, eğitim görüntülerindeki ortalama ve standart sapmayla normalleştir.
6. Ağı kur: Filtre sayıları 8, 16 ve 32 olan, 3 × 3'lük filtreli ve kenarlara birer piksel sıfır
eklenen üç konvolüsyon katmanı olsun; her konvolüsyondan sonra batch normalization, ReLU ve
2 × 2'lik max pooling gelsin. Ardından çıktıyı düzleştir, yüzde 30 oranında dropout uygula ve üç
çıktılı bir tam bağlı katman ekle.
7. Ağı 40 epoch boyunca Adam optimizasyonuyla (öğrenme hızı 0,003), çapraz entropi kaybıyla ve 16
kesitlik mini-batch'lerle eğit; her epoch'ta kesitlerin sırasını karıştır. Her epoch'tan sonra
değerlendirme modunda doğrulama kesitlerindeki kaybı hesapla ve doğrulama kaybının en düşük olduğu
epoch'taki ağırlıkları kullan.
8. Değerlendirme modunda test kesitleri için üç grubun olasılıklarını hesapla, her hastanın üç
kesitindeki olasılıkların ortalamasını al ve ortalaması en büyük grubu ağın kararı olarak seç. 30
test hastasındaki doğruluğu patient_accuracy adıyla sakla. Karışıklık matrisini (satırlar gerçek
grup, sütunlar ağın kararı), her grubun kesinlik, duyarlılık ve F1 değerlerini ve makro F1 değerini
yazdır.
```

**Beklenen sonuç.** 30 test hastasındaki doğruluk olan patient_accuracy en az 0,8'dir.

## Durak 3: Mini proje: EchoNet-Dynamic (isteğe bağlı)

### Uygulama 3.1: Mini proje: EchoNet-Dynamic ile normal ve anormal ekokardiyografi (isteğe bağlı)

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-7)

Bu durak isteğe bağlıdır, çünkü durak için kişisel kayıtla indirilmiş bir EchoNet-Dynamic kopyası gerekmektedir.

#### Prompt 3.1: İki kareden normal ya da anormal EF

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
Rastgelelik gereken her yerde 2026 sayısını kullan.
1. Kişisel kayıtla indirilen EchoNet-Dynamic.zip dosyası, kodun çalıştığı klasörde bulunmaktadır.
Dosyayı içindekileri diske çıkarmadan aç ve adı FileList.csv ile biten dosyayı bul; adın
FileList.csv'den önceki bölümü, arşivde veri setinin bulunduğu klasördür. Bu klasördeki FileList.csv
(FileName, EF ve Split sütunları) ve VolumeTracings.csv (FileName ve Frame sütunları) dosyalarını
oku. Videolar bu klasörün içindeki Videos klasöründedir; FileName değeri .avi ile bitmiyorsa sonuna
.avi ekle.
2. Uzman çizimi bulunan videoları, yani VolumeTracings.csv dosyasında yer alan videoları tut. Split
değeri TRAIN olan videolardan 1000, TEST olan videolardan 400 videoyu rastgele seç.
3. Her videoyu arşivden geçici bir dosyaya yazarak oku ve karelerini gri tona çevir. Uzman çizimi
bulunan iki kareyi al: Bir videonun VolumeTracings.csv dosyasındaki ilk karesi sistol sonu, son
karesi diyastol sonu karesidir. İki kareyi alan ortalamasıyla 64 × 64 piksele küçült, 255'e böl ve
önce diyastol sonu karesi olmak üzere iki kanal olarak üst üste koy.
4. EF 50'nin altındaysa etiket 1, değilse 0 olsun. Görüntüleri, eğitim görüntülerindeki ortalama ve
standart sapmayla normalleştir.
5. Ağı kur: Filtre sayıları 8, 16 ve 32 olan, 3 × 3'lük filtreli ve kenarlara birer piksel sıfır
eklenen üç konvolüsyon katmanı olsun; her konvolüsyondan sonra batch normalization, ReLU ve
2 × 2'lik max pooling gelsin. Ardından çıktıyı düzleştir, yüzde 30 oranında dropout uygula ve iki
çıktılı bir tam bağlı katman ekle. Ağı 15 epoch boyunca Adam optimizasyonuyla (öğrenme hızı 0,003),
çapraz entropi kaybıyla ve 32 videoluk mini-batch'lerle eğit; her epoch'ta videoların sırasını
karıştır.
6. Değerlendirme modunda test videoları için anormal EF olasılığını hesapla. AUC değerini yazdır ve
echo_auc adıyla sakla.
```

**Beklenen sonuç.** Yüzde 50'nin altındaki EF'yi ayırt etmedeki başarıyı gösteren echo_auc değeri en az 0,75'tir.

## Haftanın projesi: Görüntüleme laboratuvarı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
Rastgelelik gereken her yerde 2026 sayısını kullan.
1. ACDC kalp MR veri setindeki dosyaların listesini acdc_files.csv adıyla indir; dosya varsa yeniden
indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/acdc/acdc_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın grubu (group), hastanın eğitim ya da test
kümesinde olduğu (split: training ya da testing), diyastol sonu ve sistol sonu karelerinin
numaraları (ed_frame ve es_frame), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır.
2. Grubu normal (NOR), dilate kardiyomiyopati (DCM) ya da hipertrofik kardiyomiyopati (HCM) olan 90
hastanın listedeki bütün dosyalarını indir. Bir dosyanın indirme adresi, listedeki split, patient ve
file değerleriyle oluşturulmaktadır; örneğin patient001_frame01.nii.gz dosyasının adresi şudur:
https://huggingface.co/datasets/MedOtter/ACDC/resolve/main/training/patient001/patient001_frame01.nii.gz
Her hastanın dosyalarını, acdc klasörünün içinde hastanın adıyla açılan bir klasöre (örneğin
acdc/patient001) kaydet ve daha önce indirilmiş dosyaları yeniden indirme.
3. Bilgi dosyasındaki (Info.cfg) her satır "Anahtar: değer" biçimindedir; ED ve ES değerleri
diyastol sonu ve sistol sonu karelerinin numaralarını, Group hastanın grubunu, Height boyunu (cm),
Weight ise kilosunu (kg) vermektedir.
4. Dosyalar NIfTI biçimindedir. Bir karenin kısa eksen kesitleri, hastanın adını ve iki basamaklı
kare numarasını taşıyan dosyada (örneğin patient001_frame01.nii.gz), uzmanın konturları ise adı aynı
olup sonunda _gt bulunan dosyada (örneğin patient001_frame01_gt.nii.gz) yer almaktadır. Konturlarda
1 sağ ventrikülü, 2 miyokardı, 3 sol ventrikül boşluğunu göstermektedir. Bir vokselin mm cinsinden
boyutları, dosyanın başlık bilgisinde yer almaktadır.
5. Her hasta için EDV ve ESV değerlerini diyastol sonu ve sistol sonu konturlarından mL cinsinden
(sol ventrikül boşluğundaki voksel sayısı × bir vokselin hacmi / 1000), EF'yi yüzde olarak, vücut
yüzey alanını (VYA) Mosteller formülüyle (boy × kilo / 3600 değerinin karekökü) ve
LVEDVI = EDV / VYA değerini hesapla.
6. Diyastol sonundaki en kalın duvarı mm cinsinden hesapla: En az 20 piksel miyokard içeren her
kesitte, sol ventrikül boşluğunun miyokarda komşu kenar piksellerinin her birinden, boşluk ve
miyokarddan oluşan bölgenin dışındaki en yakın piksele olan uzaklığı, iki eksendeki piksel
boyutlarını kullanarak mm cinsinden bul. Kesitin duvarı, bu uzaklıkların en büyüğünden bir piksel
boyutu çıkarılarak bulunsun; en kalın duvar, kesitlerdeki en büyük değerdir.
7. ACDC kurallarıyla bir karar ver: LVEDVI 100 mL/m²'den büyük ve EF yüzde 40'ın altındaysa karar
DCM olsun; değilse en kalın duvar 15 mm'den kalın ve EF en az yüzde 50 ise HCM olsun; bunların
dışında karar NOR olsun.
8. Bir evrişimli sinir ağı için görüntüleri hazırla. Her hasta için diyastol sonunda sol ventrikül
boşluğunu içeren kesitlerin ortadakine en yakın üç kesiti seç. Her kesitte görüntülerin ve
konturların satırlarıyla sütunlarının yerini değiştir (transpoz). Diyastol sonu konturlarında
miyokardın ve sol ventrikül boşluğunun ağırlık merkezini ortalayan 128 mm × 128 mm'lik bir kareyi
hem diyastol sonu hem sistol sonu görüntüsünden, doğrusal aradeğerlemeyle 64 × 64 piksele yeniden
örnekleyerek kes. Her karenin parlaklığını, en düşük ve en yüksek yüzde 1'lik değerleri dışarıda
bırakarak 0 ile 1 arasına ölçekle. Diyastol sonu ve sistol sonu karelerini iki kanal olarak üst üste
koy.
9. Listedeki split değeri testing olan 30 hasta test hastalarıdır. Eğitim hastalarının adları
sıralandığında her gruptan 5 hastayı doğrulama için rastgele seç; kalan 45 hasta eğitim içindir.
Bütün görüntüleri, eğitim görüntülerindeki ortalama ve standart sapmayla normalleştir.
10. Ağı kur: Filtre sayıları 8, 16 ve 32 olan, 3 × 3'lük filtreli ve kenarlara birer piksel sıfır
eklenen üç konvolüsyon katmanı olsun; her konvolüsyondan sonra batch normalization, ReLU ve
2 × 2'lik max pooling gelsin. Ardından çıktıyı düzleştir, yüzde 30 oranında dropout uygula ve üç
çıktılı bir tam bağlı katman ekle.
11. Ağı 40 epoch boyunca Adam optimizasyonuyla (öğrenme hızı 0,003), çapraz entropi kaybıyla ve 16
kesitlik mini-batch'lerle eğit; her epoch'ta kesitlerin sırasını karıştır. Her epoch'tan sonra
değerlendirme modunda doğrulama kesitlerindeki kaybı hesapla ve doğrulama kaybının en düşük olduğu
epoch'taki ağırlıkları kullan. Değerlendirme modunda test kesitleri için üç grubun olasılıklarını
hesapla, her hastanın üç kesitindeki olasılıkların ortalamasını al ve ortalaması en büyük grubu ağın
kararı olarak seç.
12. Her satırı bir test hastası olan ve satırları hastanın adıyla (örneğin patient134) adlandırılan
report adlı bir tablo hazırla. Tabloda gerçek grup (group), edv, esv, ef, lvedvi, en kalın duvar
(wall), kuralların kararı, ağın üç olasılığı, ağın kararı ve iki kararın aynı olup olmadığını
belirten bir not yer alsın. Kuralların ve ağın kaç hastayı doğru gruba ayırdığını yazdır.
13. Küçük bir etkileşimli arayüz hazırla: Bir seçim listesi test hastalarını içersin ve patient134
ile başlasın. Listenin altında seçilen hastanın orta kesitindeki diyastol sonu ve sistol sonu
kareleri, ağın üç olasılığını gösteren bir çubuk grafik ve hastanın ön raporu metin olarak
gösterilsin.
```

**Beklenen sonuç.** report tablosunda, aralarında patient134'ün de bulunduğu 30 test hastasının her biri için bir satır bulunmaktadır ve laboratuvardaki ekran hücrenin altında görüntülenmektedir.

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
