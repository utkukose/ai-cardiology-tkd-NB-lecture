# 7. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[7. hafta](README.md) · [English](../../en/week-07/PROMPTS.md)

Bu dosyada 7. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

1. [Bir promptun kullanımı](#bir-promptun-kullan%C4%B1m%C4%B1)
2. [Durak 1: Alıcı alandan dikkate](#durak-1-al%C4%B1c%C4%B1-alandan-dikkate)
   - [Uygulama 1.1: Sanal klinikteki anjiyogramlar ve bir evrişimli ağın alıcı alanı](#uygulama-11-sanal-klini%C4%9Fin-anjiyogramlar%C4%B1-ve-bir-evri%C5%9Fimli-a%C4%9F%C4%B1n-al%C4%B1c%C4%B1-alan%C4%B1)
   - [Uygulama 1.2: Manuel dikkat: Bir anjiyogramın yamaları token olarak](#uygulama-12-manuel-dikkat-bir-anjiyogram%C4%B1n-yamalar%C4%B1-token-olarak)
3. [Durak 2: Vision Transformer'ın kurulması ve mini proje](#durak-2-vision-transformer%C4%B1n-kurulmas%C4%B1-ve-mini-proje)
   - [Uygulama 2.1: Yamalar ve ViT-B/16](#uygulama-21-yamalar-ve-vit-b16)
   - [Uygulama 2.2: PyTorch ile küçük bir Vision Transformer ve Hugging Face Hub'dan ViT-B/16](#uygulama-22-pytorch-ile-k%C3%BC%C3%A7%C3%BCk-bir-vision-transformer-ve-hugging-face-hubdan-vit-b16)
   - [Uygulama 2.3: Mini proje: CIFAR-10'dan ekokardiyografiye küçük bir Vision Transformer](#uygulama-23-mini-proje-cifar-10dan-ekokardiyografiye-k%C3%BC%C3%A7%C3%BCk-bir-vision-transformer)
4. [Durak 3: Darlık tespiti: Sentetik yamalardan gerçek anjiyogramlara](#durak-3-darl%C4%B1k-tespiti-sentetik-yamalardan-ger%C3%A7ek-anjiyogramlara)
   - [Uygulama 3.1: Sentetik anjiyogram yamalarında evrişimli ağ, Vision Transformer ve hibrit model](#uygulama-31-sentetik-anjiyogram-yamalar%C4%B1nda-evri%C5%9Fimli-a%C4%9F-vision-transformer-ve-hibrit-model)
   - [Uygulama 3.2: ARCADE'deki gerçek anjiyogramlarda darlıklar](#uygulama-32-arcadedeki-ger%C3%A7ek-anjiyogramlarda-darl%C4%B1klar)
   - [Uygulama 3.3: Dikkat haritaları](#uygulama-33-dikkat-haritalar%C4%B1)
5. [Haftanın projesi: Anjiyogramlarda darlık tespiti ve dikkat haritaları](#haftan%C4%B1n-projesi-anjiyogramlarda-darl%C4%B1k-tespiti-ve-dikkat-haritalar%C4%B1)
6. [Düzeltme promptu](#d%C3%BCzeltme-promptu)

## Bir promptun kullanımı

| Adım | Ne yapılır? |
|---|---|
| 1. Kopyalayınız | Promptu kopyalayınız ve Google Colab'daki Gemini'ye ya da tarayıcının başka bir sekmesinde açacağınız ChatGPT, Claude, Copilot veya Gemini gibi bir YZ aracına gönderiniz. |
| 2. Yapıştırınız ve çalıştırınız | YZ aracının verdiği kodu Python Notebook'ta promptun altındaki boş hücreye yapıştırınız ve çalıştırınız. Kod, verisini kendisi indirmektedir. |
| 3. Denetleyiniz | Kontrol hücresini çalıştırınız. Hücre, sonucun doğru olup olmadığını yazmaktadır. |
| 4. Düzeltiniz | Kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa düzeltme promptunu gönderiniz. Sonuç yine doğru değilse *Hazır kod* hücresini açıp çalıştırınız. |
| 5. Açıklatınız ve kaydediniz | YZ aracından kodu sade bir dille açıklamasını isteyiniz; kullandığınız aracı, promptu ve neyi denetlediğinizi YZ kullanım günlüğünüze yazınız. |

## Durak 1: Alıcı alandan dikkate

### Uygulama 1.1: Sanal klinikteki anjiyogramlar ve bir evrişimli ağın alıcı alanı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-1-1-prompt) · [Ders sayfasında Konu 1](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-1)

#### Prompt 1.1: Kateter laboratuvarındaki anjiyogramlar ve alıcı alan

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal klinikte kateter laboratuvarındaki dört dosyayı indir; dosyalar varsa yeniden indirme.
Lezyon tablosu şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/lesions.csv
VC-2427 numaralı hastanın sol ve sağ koroner anjiyogramları şu adreslerdedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_right.png
Bu hastanın darlıkları ise şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_stenoses.csv
Lezyon tablosunda her lezyon için bir satır bulunmaktadır; patient_id, split, view (left ya da
right), vessel, territory, segment, stenosis (yüzde darlık), kind ve significant (anlamlı bir darlık
için 1) sütunları yer almaktadır.
2. VC-2427 numaralı hastanın iki anjiyogramını (512 × 512 piksellik gri görüntüler) yan yana çiz.
Darlık tablosundaki her darlık için, view sütununun gösterdiği anjiyogramın üzerine box_x, box_y,
box_w ve box_h sütunlarındaki kutuyu (sol üst köşe, genişlik ve yükseklik) çiz: Anlamlı darlıkları
kırmızı, ötekileri altın rengiyle göster ve kutunun üstüne damarı ve yüzde darlığı yaz.
3. Lezyonları split, view ve significant sütunlarına göre çapraz olarak say ve tabloyu yazdır. Test
kümesinde en az bir anlamlı lezyonu bulunan farklı hasta sayısını n_test_sig adıyla sakla.
4. Bir katman listesindeki (ad, çekirdek boyu, adım) her katmandan sonraki alıcı alanı hesapla: Alan
1'den, toplam adım da 1'den başlamaktadır; her katmanda alan (çekirdek boyu − 1) × toplam adım kadar
büyümekte, ardından toplam adım katmanın adımıyla çarpılmaktadır. Hesabı, dört kez art arda gelen
bir 3 × 3 evrişim (adım 1) ve bir 2 × 2 max pooling (adım 2) katmanından oluşan ağa uygula; her
katmandan sonraki alanı bir tablo olarak yazdır ve son alıcı alanı field_last adıyla sakla.
```

**Beklenen sonuç.** Test kümesindeki 314 hastada anlamlı bir darlık bulunmaktadır (n_test_sig) ve dört evrişim ve pooling katmanından sonra son konumun alıcı alanı 46 × 46 pikseldir (field_last).

### Uygulama 1.2: Manuel dikkat: Bir anjiyogramın yamaları token olarak

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-2)

#### Prompt 1.2: Bir anjiyogramın yamaları arasında öz dikkat

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. VC-2427 numaralı hastanın sol koroner anjiyogramını şu adresten indir; dosya varsa yeniden
indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
Görüntüyü 224 × 224 piksele çift doğrusal aradeğerlemeyle (bilinear) küçült ve değerleri 255'e
bölerek 0 ile 1 arasına getir.
2. Görüntüyü satır satır 16 × 16 piksellik karelere böl; her kare 256 sayılık bir satır olsun (196 ×
256 boyutlu bir dizi). 40, 41, 54, 120 ve 190 numaralı kareleri (0'dan başlayarak) beş token olarak
al.
3. 2026 sayısıyla başlatılan bir rastgele sayı üretecinden sırasıyla Wq, Wk ve Wv adlı üç 256 × 16
matrisi, ortalaması 0 ve standart sapması 0,05 olan normal dağılımdan çek. Token'ları bu matrislerle
çarparak Q, K ve V matrislerini hesapla ve ölçeklenmiş nokta çarpımı dikkatinin 5 × 5 boyutlu
ağırlıklarını softmax(Q Kᵀ / √16) ile bul (softmax her satıra ayrı ayrı uygulansın). Ağırlıkları üç
ondalık basamakla yazdır, weights adıyla sakla ve bir ısı haritası olarak çiz.
4. Q, K ve V'deki 16 sütunu dörder sütunluk dört başa böl ve her başın ağırlıklarını √4 ile
ölçekleyerek ayrı ayrı hesapla; her baş için ilk sorgunun ağırlıklarını yazdır.
5. ViT-B/16 ağındaki bir Transformer bloğunun ağırlık sayısını d = 768 ve d_ff = 3072 ile hesapla:
Sorgu, anahtar, değer ve çıktı dönüşümleri için 4 (d² + d), iki katmanlı ağ için d · d_ff + d_ff +
d_ff · d + d, iki katman normalleştirmesi için 4d. Toplamı block_weights adıyla sakla ve binlik
basamakları noktayla ayırarak yazdır.
```

**Beklenen sonuç.** Dikkat ağırlıkları tablosunun (weights, 5 × 5) her satırının toplamı 1'dir ve ViT-B/16'daki bir blokta 7.087.872 ağırlık bulunmaktadır (block_weights).

## Durak 2: Vision Transformer'ın kurulması ve mini proje

### Uygulama 2.1: Yamalar ve ViT-B/16

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-3)

#### Prompt 2.1: ViT-B/16'nın parçaları ve anjiyogramdaki dikkati

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. ImageNet-1K veri setiyle eğitilmiş ağırlıklarıyla birlikte ViT-B/16 ağını yükle ve ağı tahmin
yapmak için değerlendirme durumuna al. Ağırlıkları parçalara göre say ve bir tablo olarak yazdır:
Yama gömme katmanı, sınıf token'ı, konumlar, 12 blok, son katman normalleştirmesi ve son katman.
Bütün ağırlıkların toplamını vit_params adıyla sakla.
2. VC-2427 numaralı hastanın sol koroner anjiyogramını şu adresten indir; dosya varsa yeniden
indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
Görüntüyü 224 × 224 piksele çift doğrusal aradeğerlemeyle (bilinear) küçült ve değerleri 255'e
bölerek 0 ile 1 arasına getir. Gri kanalı üç kez yineleyerek 1 × 3 × 224 × 224 boyutlu bir girdi
oluştur ve her kanalı ImageNet görüntülerinin ortalamasıyla (0,485, 0,456, 0,406) ve standart
sapmasıyla (0,229, 0,224, 0,225) normalleştir.
3. Ağın softmax olasılıklarından en olası beş ImageNet sınıfını, ağırlıklarla birlikte gelen sınıf
adlarıyla yazdır; ilk sınıfın adını top_class adıyla sakla.
4. Her bloktaki dikkat ağırlıklarını al. Bunun için görüntüyü yama gömme katmanından geçir, sınıf
token'ını başa ekle ve konumları topla; ardından 12 bloğu sırayla kendin çalıştır. Her blokta
token'ları birinci katman normalleştirmesinden geçir, öz dikkati bu token'larla hesapla ve 12 başın
ortalaması olan 197 × 197 boyutlu dikkat tablosunu sakla; dikkatin çıktısını token'lara ekle,
ardından ikinci katman normalleştirmesinden geçen token'lara uygulanan iki katmanlı ağın çıktısını
da token'lara ekle. Böylece 12 dikkat tablosu topla. Dikkat aktarımını hesapla: Birim matrisle
başla; her blokta tabloyu (A) 0,5 · A + 0,5 · I yap, satırlarını toplamları 1 olacak biçimde ölçekle
ve önceki sonucu soldan bu tabloyla çarp. Sonucu roll adıyla sakla.
5. Sınıf token'ının satırını (ilk satırın son 196 değeri) birinci blok, on ikinci blok ve aktarım
için 14 × 14 boyutlu haritalar olarak anjiyogramın üzerine yarı saydam çiz.
```

**Beklenen sonuç.** ViT-B/16'da 86.567.656 ağırlık bulunmaktadır (vit_params) ve dikkat aktarımı 197 × 197 boyutlu bir dizidir (roll).

### Uygulama 2.2: PyTorch ile küçük bir Vision Transformer ve Hugging Face Hub'dan ViT-B/16

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-4)

#### Prompt 2.2: PyTorch ile küçük bir Vision Transformer ve Hugging Face Hub'dan hazır model

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. 64 × 64 piksellik tek kanallı yamalar için küçük bir Vision Transformer kur. Yama gömme:
Çekirdeği 8 × 8, adımı 8 olan ve 1 kanalı 64 kanala dönüştüren bir evrişim, yamayı 64 token'a (8 ×
8) bölsün. Token'ların başına öğrenilen bir sınıf token'ı eklensin ve token'lara öğrenilen 65 konum
vektörü toplansın. Ardından 4 Transformer bloğu gelsin; her blokta önce katman normalleştirmesi
(LayerNorm) ve 4 başlı öz dikkat, ardından katman normalleştirmesi ve iki katmanlı bir ağ (64 → 128
→ 64, arada GELU) yer alsın; iki bölümün çıktısı da artık bağlantıyla girdisine eklensin. Öz
dikkatte sorgular, anahtarlar ve değerler tek bir doğrusal katmanla (64 → 192) üretilsin, ağırlıklar
softmax(Q Kᵀ / √16) ile hesaplansın ve bir doğrusal katman (64 → 64) çıktıyı versin. Son bloktan
sonra bir katman normalleştirmesi uygulansın ve sınıf token'ı bir doğrusal katmanla tek bir çıktıya
dönüştürülsün.
2. Rastgelelik gereken her yerde 2026 sayısını kullan. Ağdaki ağırlıkları parçalara göre say (yama
gömme, sınıf token'ı, konumlar, 4 blok, son katman normalleştirmesi ve son katman), tabloyu yazdır
ve toplamı small_params adıyla sakla. İki rastgele yamayı ağdan geçir ve token'ların ve çıktının
boyutlarını yazdır.
3. Hugging Face Hub'dan şu modelin yapılandırmasını, görüntü hazırlayıcısını ve görüntü
sınıflandırma için eğitilmiş ağırlıklarını yükle:
google/vit-base-patch16-224
Ağırlıklar indirilemezse ağı aynı yapılandırmayla rastgele ağırlıklarla kur ve bunu yazdır. Görüntü
boyutunu, yama boyutunu, katman, baş ve sınıf sayılarını yazdır; ağırlıkların toplamını hf_params
adıyla sakla.
4. VC-2427 numaralı hastanın sol koroner anjiyogramını şu adresten indir; dosya varsa yeniden
indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
Görüntüyü 224 × 224 piksele küçült, gri kanalı üç kez yinele ve görüntü hazırlayıcısından geçir.
Ağırlıklar Hub'dan geldiyse en yüksek puanlı ImageNet sınıfını yapılandırmadaki sınıf adlarıyla
yazdır.
```

**Beklenen sonuç.** Küçük Vision Transformer'da 142.465 ağırlık (small_params), Hugging Face Hub'daki ViT-B/16'da ise 86.567.656 ağırlık bulunmaktadır (hf_params).

### Uygulama 2.3: Mini proje: CIFAR-10'dan ekokardiyografiye küçük bir Vision Transformer

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-2-3-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-5)

#### Prompt 2.3: Mini proje: CIFAR-10'dan ekokardiyografiye küçük bir Vision Transformer

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. CIFAR-10 veri setindeki eğitim ve test fotoğraflarını cifar10 klasörüne indir. Fotoğrafları n × 3
× 32 × 32 boyutlu dizilere dönüştür ve her renk kanalını eğitim fotoğraflarının ortalaması ve
standart sapmasıyla standartlaştır.
2. Küçük bir Vision Transformer kur: 32 × 32 piksellik üç kanallı görüntüler, çekirdeği 4 × 4, adımı
4 olan ve 3 kanalı 64 kanala dönüştüren bir evrişimle 64 token'a bölünsün; öğrenilen bir sınıf
token'ı ve öğrenilen 65 konum eklensin. Ardından 4 Transformer bloğu uygulansın; her blokta önce
katman normalleştirmesi (LayerNorm) ve 4 başlı öz dikkat, ardından katman normalleştirmesi ve iki
katmanlı bir ağ (64 → 128 → 64, arada GELU) yer alsın; iki bölümün çıktısı da artık bağlantıyla
girdisine eklensin. Sınıf token'ı son bir katman normalleştirmesinden sonra bir doğrusal katmanla on
sınıfa dönüştürülsün. Ağı AdamW yöntemiyle (öğrenme hızı 0,001, ağırlık bozunumu 0,05), her epoch'ta
karıştırılan 128 fotoğraflık batch'ler ve çapraz entropiyle 5 epoch eğit. Her batch'teki
fotoğrafları her yönde en fazla 4 piksel rastgele kaydır ve yarısını soldan sağa aynala. Test
doğruluğunu cifar_accuracy adıyla sakla. Rastgelelik gereken her yerde 2026 sayısını kullan.
3. CAMUS ekokardiyografi veri setindeki dosyaların listesini şu adresten indir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın kümesi (split: training, validation ya da
testing), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır. Adları sıralandığında
training kümesindeki ilk 200 hastayı, validation ve testing kümelerindeki bütün hastaları al. Bu
hastaların 2CH ve 4CH görüntülerindeki diyastol sonu (ED) ve sistol sonu (ES) karelerini (örneğin
patient0001_2CH_ED.nii.gz) ve Info_2CH.cfg dosyalarını indir. Bir dosyanın indirme adresi, listedeki
patient ve file değerleriyle oluşturulmaktadır; örneğin patient0001_2CH_ED.nii.gz dosyasının
adresi şudur:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Her hastanın dosyalarını, camus klasörünün içinde hastanın adıyla açılan bir klasöre (örneğin
camus/patient0001) kaydet; daha önce indirilmiş dosyaları yeniden indirme. Kareleri NIfTI biçiminde
oku, devrik hâline getir (satırlar ve sütunlar yer değiştirsin), 32 × 32 piksele küçült ve 255'e
böl. Her görüntü (2CH ya da 4CH) için ED karesi, ES karesi ve ES − ED farkı üç kanal olsun. Etiket,
hastanın Info_2CH.cfg dosyasında "EF:" ile başlayan satırdaki değerin 50'nin altında olmasıdır.
4. Ağın iki başlangıcını karşılaştır: Rastgele ağırlıklar ve CIFAR-10 ile eğitilmiş ağın, son
katmanı tek çıktılı yeni bir doğrusal katmanla değiştirilmiş bir kopyası. Her birini Adam yöntemiyle
(öğrenme hızı 0,0005), 32 görüntülük batch'ler ve ikili çapraz entropiyle 30 epoch eğit ve doğrulama
AUC değerinin en yüksek olduğu epoch'taki ağırlıkları kullan. İki test AUC değerini auc_random ve
auc_cifar adlarıyla sakla ve yazdır.
```

**Beklenen sonuç.** CIFAR-10 veri setindeki test fotoğraflarında küçük ağla elde edilen doğruluk yüzde 40'ın üzerindedir (cifar_accuracy; eğitimde verilen kodda 0,600). İki başlangıçla ekokardiyogramlarda elde edilen test AUC değerleri auc_random ve auc_cifar adlarıyla saklanmaktadır (eğitimde verilen kodda 0,783 ve 0,816).

## Durak 3: Darlık tespiti: Sentetik yamalardan gerçek anjiyogramlara

### Uygulama 3.1: Sentetik anjiyogram yamalarında evrişimli ağ, Vision Transformer ve hibrit model

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-7)

#### Prompt 3.1: Sentetik yamalarda evrişimli ağ, Vision Transformer ve hibrit model

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. Sanal klinikteki kateter laboratuvarında hazırlanan sentetik anjiyogram yamalarını indir;
dosyalar varsa yeniden indirme. Eğitim, doğrulama ve test yamaları şu üç dosyadadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_training.npz
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_validation.npz
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_test.npz
Her dosyada X (yama × 64 × 64, değerler 0-255 arasında) ve y (merkezi anlamlı bir darlıkta olan yama
için 1, öteki yamalar için 0) dizileri bulunmaktadır. X'teki değerleri 255'e böl. Her yamayı kendi
içinde standartlaştır: (yama − ortalama) / (standart sapma + 0,02).
2. Üç ağ kur. Evrişimli ağ: Her biri 3 × 3 evrişim, batch normalizasyonu, ReLU ve 2 × 2 max pooling
içeren, kanal sayıları 16, 32, 64 ve 64 olan dört blok; ardından her kanalın konumlar üzerinden
ortalaması ve tek çıktılı bir doğrusal katman. Vision Transformer: Çekirdeği 8 × 8, adımı 8 olan bir
evrişim yamayı 8 × 8 piksellik karelere bölsün ve her kareyi 64 sayılık bir token'a dönüştürsün;
token'ların başına öğrenilen bir sınıf token'ı eklensin ve öğrenilen konumlar toplansın. Ardından 4
Transformer bloğu gelsin; her blokta önce katman normalleştirmesi (LayerNorm) ve 4 başlı öz dikkat,
ardından katman normalleştirmesi ve iki katmanlı bir ağ (64 → 128 → 64, arada GELU) yer alsın; iki
bölümün çıktısı da artık bağlantıyla girdisine eklensin. Son bloktan sonra bir katman
normalleştirmesi uygulansın ve sınıf token'ı tek çıktılı bir doğrusal katmana verilsin. Hibrit
model: Evrişimli ağdaki gibi kanal sayıları 16, 32 ve 64 olan üç blok yamayı 8 × 8 konuma
dönüştürsün; bu 64 konum, sınıf token'ı ve öğrenilen konumlarla birlikte Vision Transformer'daki
gibi 2 Transformer bloğunun token'ları olsun; son katman normalleştirmesinden sonra sınıf token'ı
tek bir çıktıya dönüştürülsün.
3. Her ağı Adam yöntemiyle (öğrenme hızı 0,001), her epoch'ta karıştırılan 64 yamalık batch'ler ve
ikili çapraz entropiyle 8 epoch eğit. Her batch'teki yamaları rastgele bir çeyrek tur döndür ve
yarısını aynala. Her epoch'tan sonra doğrulama AUC değerini hesapla ve bu değerin en yüksek olduğu
epoch'taki ağırlıkları kullan. Rastgelelik gereken her yerde 2026 sayısını kullan. Her ağı kurmadan
önce rastgeleliği yeniden 2026 ile başlat.
4. Her ağdaki ağırlık sayısını ve test AUC değerini bir tablo olarak yazdır; üç test AUC değerini
auc_cnn, auc_vit ve auc_hybrid adlarıyla sakla.
```

**Beklenen sonuç.** Sentetik test yamalarında evrişimli ağla elde edilen AUC değeri 0,9'un (auc_cnn), Vision Transformer ve hibrit modelle elde edilen değerler 0,7'nin üzerindedir (auc_vit ve auc_hybrid); eğitimde verilen kodda bu değerler 0,965, 0,855 ve 0,968 olmaktadır.

### Uygulama 3.2: ARCADE'deki gerçek anjiyogramlarda darlıklar

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-8)

#### Prompt 3.2: Sentetik anjiyogramlardan gerçek anjiyogramlara

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. ARCADE veri setini içeren arşivi (451,6 MB) arcade klasörüne şu adresten indir:
https://zenodo.org/records/10390295/files/arcade.zip?download=1
Klasörde arcade/stenosis/test/annotations/test.json dosyası zaten varsa arşivi yeniden indirme.
Arşivin MD5 özetinin c5b1973ade06f7dff210f878161e1a76 olduğunu denetle ve arşivden yalnızca adı
arcade/stenosis/ ile başlayan dosyaları çıkar. Arşivdeki stenosis klasöründe train, val ve test
kümelerinin her biri için kümenin adını taşıyan bir klasör bulunmaktadır. Her kümenin klasöründeki
annotations klasöründe yer alan JSON dosyasını oku (örneğin stenosis/train/annotations/train.json):
Dosya COCO biçimindedir; images listesinde görüntüler, annotations listesinde darlıklar yer
almaktadır ve her darlığın bbox değeri x, y, genişlik ve yükseklikten oluşmaktadır. Görüntüleri aynı
kümenin images klasöründen (örneğin stenosis/train/images) gri ve değerleri 0 ile 1 arasında olacak
biçimde oku.
2. Her anjiyogramdan 64 × 64 piksellik yamalar kes; bunun için görüntüyü kenarlarından 64 piksel
yansıtarak genişlet. Pozitif yamalar: Her darlık için, merkezi darlığın kutusunun merkezinden her
yönde en fazla 6 piksel rastgele kaydırılmış iki yama. Negatif yamalar: Her pozitif yama için üç
yama; merkezleri, yarıçapı 6 piksel olan disk biçimli bir yapı elemanıyla uygulanan siyah top-hat
dönüşümünde en yüksek yüzde 3'e giren, görüntünün kenarından en az 48 piksel içeride ve her
darlıktan en az 48 piksel uzakta olan noktalar arasından rastgele seçilsin. Rastgelelik için 2026
sayısıyla başlatılan bir üreteç kullan. Her yamayı kendi içinde standartlaştır: (yama − ortalama) /
(standart sapma + 0,02).
3. Sanal klinikteki kateter laboratuvarında hazırlanan sentetik anjiyogram yamalarını indir;
dosyalar varsa yeniden indirme. Eğitim, doğrulama ve test yamaları şu üç dosyadadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_training.npz
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_validation.npz
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_test.npz
Her dosyada X (yama × 64 × 64, değerler 0-255 arasında) ve y (merkezi anlamlı bir darlıkta olan yama
için 1, öteki yamalar için 0) dizileri bulunmaktadır. X'teki değerleri 255'e böl. Her yamayı kendi
içinde standartlaştır: (yama − ortalama) / (standart sapma + 0,02). Bir evrişimli ağ kur: Her biri 3
× 3 evrişim, batch normalizasyonu, ReLU ve 2 × 2 max pooling içeren, kanal sayıları 16, 32, 64 ve 64
olan dört blok; ardından her kanalın konumlar üzerinden ortalaması ve tek çıktılı bir doğrusal
katman. Ağı sentetik eğitim yamalarıyla, Adam yöntemiyle (öğrenme hızı 0,001), her epoch'ta
karıştırılan 64 yamalık batch'ler ve ikili çapraz entropiyle 8 epoch eğit. Her batch'teki yamaları
rastgele bir çeyrek tur döndür ve yarısını aynala. Her epoch'tan sonra doğrulama AUC değerini
hesapla ve bu değerin en yüksek olduğu epoch'taki ağırlıkları kullan. Rastgelelik gereken her yerde
2026 sayısını kullan. Her ağı kurmadan önce rastgeleliği yeniden 2026 ile başlat. Test AUC değerini
hem sentetik test yamalarında hem de ARCADE test yamalarında hesapla; ikincisini auc_syn_arcade
adıyla sakla.
4. Aynı ağı aynı biçimde ARCADE eğitim yamalarıyla eğit (eğitimde en iyi epoch'u ARCADE doğrulama
yamalarıyla seç) ve test AUC değerini auc_arcade adıyla sakla. Doğrulama yamalarında 0,90 duyarlılık
veren eşiği seç; test yamalarındaki duyarlılığı, özgüllüğü ve pozitif öngörü değerini hem
yamalardaki prevalansta hem de yüzde 2 prevalansta yazdır (p prevalans olmak üzere PPV = Se · p /
(Se · p + (1 − Sp) · (1 − p))). Yüzde 2 prevalanstaki pozitif öngörü değerini ppv_2 adıyla sakla.
```

**Beklenen sonuç.** ARCADE test yamalarında, sentetik yamalarla eğitilen ağla elde edilen AUC değeri 0,7'nin altındadır (auc_syn_arcade; eğitimde verilen kodda 0,538), ARCADE ile eğitilen ağla elde edilen değer ise 0,75'in üzerindedir (auc_arcade; 0,810). Yüzde 2 prevalanstaki pozitif öngörü değeri 0,5'in altındadır (ppv_2; 0,032).

### Uygulama 3.3: Dikkat haritaları

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-3-3-prompt) · [Ders sayfasında Konu 9](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-9)

#### Prompt 3.3: Vision Transformer nereye bakıyor?

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. ARCADE veri setini içeren arşivi (451,6 MB) arcade klasörüne şu adresten indir:
https://zenodo.org/records/10390295/files/arcade.zip?download=1
Klasörde arcade/stenosis/test/annotations/test.json dosyası zaten varsa arşivi yeniden indirme.
Arşivin MD5 özetinin c5b1973ade06f7dff210f878161e1a76 olduğunu denetle ve arşivden yalnızca adı
arcade/stenosis/ ile başlayan dosyaları çıkar. Arşivdeki stenosis klasöründe train, val ve test
kümelerinin her biri için kümenin adını taşıyan bir klasör bulunmaktadır. Her kümenin klasöründeki
annotations klasöründe yer alan JSON dosyasını oku (örneğin stenosis/train/annotations/train.json):
Dosya COCO biçimindedir; images listesinde görüntüler, annotations listesinde darlıklar yer
almaktadır ve her darlığın bbox değeri x, y, genişlik ve yükseklikten oluşmaktadır. Görüntüleri aynı
kümenin images klasöründen (örneğin stenosis/train/images) gri ve değerleri 0 ile 1 arasında olacak
biçimde oku.
2. Her anjiyogramdan 64 × 64 piksellik yamalar kes; bunun için görüntüyü kenarlarından 64 piksel
yansıtarak genişlet. Pozitif yamalar: Her darlık için, merkezi darlığın kutusunun merkezinden her
yönde en fazla 6 piksel rastgele kaydırılmış iki yama. Negatif yamalar: Her pozitif yama için üç
yama; merkezleri, yarıçapı 6 piksel olan disk biçimli bir yapı elemanıyla uygulanan siyah top-hat
dönüşümünde en yüksek yüzde 3'e giren, görüntünün kenarından en az 48 piksel içeride ve her
darlıktan en az 48 piksel uzakta olan noktalar arasından rastgele seçilsin. Rastgelelik için 2026
sayısıyla başlatılan bir üreteç kullan. Her yamayı kendi içinde standartlaştır: (yama − ortalama) /
(standart sapma + 0,02).
3. Küçük bir Vision Transformer kur. Çekirdeği 8 × 8, adımı 8 olan bir evrişim yamayı 8 × 8
piksellik karelere bölsün ve her kareyi 64 sayılık bir token'a dönüştürsün; token'ların başına
öğrenilen bir sınıf token'ı eklensin ve öğrenilen konumlar toplansın. Ardından 4 Transformer bloğu
gelsin; her blokta önce katman normalleştirmesi (LayerNorm) ve 4 başlı öz dikkat, ardından katman
normalleştirmesi ve iki katmanlı bir ağ (64 → 128 → 64, arada GELU) yer alsın; iki bölümün çıktısı
da artık bağlantıyla girdisine eklensin. Son bloktan sonra bir katman normalleştirmesi uygulansın ve
sınıf token'ı tek çıktılı bir doğrusal katmana verilsin. Her dikkat katmanı, son çağrıdaki dikkat
ağırlıklarını (yama × baş × 65 × 65) saklasın. Ağı ARCADE eğitim yamalarıyla, Adam yöntemiyle
(öğrenme hızı 0,001), her epoch'ta karıştırılan 64 yamalık batch'ler ve ikili çapraz entropiyle 8
epoch eğit. Her batch'teki yamaları rastgele bir çeyrek tur döndür ve yarısını aynala. Her epoch'tan
sonra ARCADE doğrulama yamalarındaki AUC değerini hesapla ve bu değerin en yüksek olduğu epoch'taki
ağırlıkları kullan. Rastgelelik gereken her yerde 2026 sayısını kullan. Her ağı kurmadan önce
rastgeleliği yeniden 2026 ile başlat. Test AUC değerini auc_vit_arcade adıyla sakla.
4. Her test yaması için dikkat aktarımını hesapla: Birim matrisle başla; her blokta başların dikkat
ağırlıklarının ortalamasını al (A), 0,5 · A + 0,5 · I matrisini kur, satırlarını toplamları 1 olacak
biçimde ölçekle ve önceki sonucu soldan bu matrisle çarp. Sonuçta sınıf token'ının satırından 64
token'a giden payları al ve 8 × 8 boyutlu bir harita yap.
5. Her haritada ortadaki 4 × 4 karenin (satır ve sütun 2-5, 0'dan başlayarak) payını hesapla; darlık
içeren test yamalarındaki ortalamayı share_pos, içermeyenlerdeki ortalamayı share_neg adıyla sakla.
İki doğru pozitif ve iki doğru negatif yamayı haritalarıyla birlikte çiz.
```

**Beklenen sonuç.** ARCADE test yamalarında küçük Vision Transformer'la elde edilen AUC değeri 0,8'in üzerindedir (auc_vit_arcade; eğitimde verilen kodda 0,930). Ortadaki 16 token'ın payı darlık içeren yamalarda share_pos, içermeyen yamalarda share_neg adıyla saklanmaktadır (0,323 ve 0,311).

## Haftanın projesi: Anjiyogramlarda darlık tespiti ve dikkat haritaları

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. ARCADE veri setini içeren arşivi (451,6 MB) arcade klasörüne şu adresten indir:
https://zenodo.org/records/10390295/files/arcade.zip?download=1
Klasörde arcade/stenosis/test/annotations/test.json dosyası zaten varsa arşivi yeniden indirme.
Arşivin MD5 özetinin c5b1973ade06f7dff210f878161e1a76 olduğunu denetle ve arşivden yalnızca adı
arcade/stenosis/ ile başlayan dosyaları çıkar. Arşivdeki stenosis klasöründe train, val ve test
kümelerinin her biri için kümenin adını taşıyan bir klasör bulunmaktadır. Her kümenin klasöründeki
annotations klasöründe yer alan JSON dosyasını oku (örneğin stenosis/train/annotations/train.json):
Dosya COCO biçimindedir; images listesinde görüntüler, annotations listesinde darlıklar yer
almaktadır ve her darlığın bbox değeri x, y, genişlik ve yükseklikten oluşmaktadır. Görüntüleri aynı
kümenin images klasöründen (örneğin stenosis/train/images) gri ve değerleri 0 ile 1 arasında olacak
biçimde oku.
2. Her anjiyogramdan 64 × 64 piksellik yamalar kes; bunun için görüntüyü kenarlarından 64 piksel
yansıtarak genişlet. Pozitif yamalar: Her darlık için, merkezi darlığın kutusunun merkezinden her
yönde en fazla 6 piksel rastgele kaydırılmış iki yama. Negatif yamalar: Her pozitif yama için üç
yama; merkezleri, yarıçapı 6 piksel olan disk biçimli bir yapı elemanıyla uygulanan siyah top-hat
dönüşümünde en yüksek yüzde 3'e giren, görüntünün kenarından en az 48 piksel içeride ve her
darlıktan en az 48 piksel uzakta olan noktalar arasından rastgele seçilsin. Rastgelelik için 2026
sayısıyla başlatılan bir üreteç kullan. Her yamayı kendi içinde standartlaştır: (yama − ortalama) /
(standart sapma + 0,02).
3. ARCADE yamaları için üç ağ kur. Evrişimli ağ: Her biri 3 × 3 evrişim, batch normalizasyonu, ReLU
ve 2 × 2 max pooling içeren, kanal sayıları 16, 32, 64 ve 64 olan dört blok; ardından her kanalın
konumlar üzerinden ortalaması ve tek çıktılı bir doğrusal katman. Vision Transformer: Çekirdeği 8 ×
8, adımı 8 olan bir evrişim yamayı 8 × 8 piksellik karelere bölsün ve her kareyi 64 sayılık bir
token'a dönüştürsün; token'ların başına öğrenilen bir sınıf token'ı eklensin ve öğrenilen konumlar
toplansın. Ardından 4 Transformer bloğu gelsin; her blokta önce katman normalleştirmesi (LayerNorm)
ve 4 başlı öz dikkat, ardından katman normalleştirmesi ve iki katmanlı bir ağ (64 → 128 → 64, arada
GELU) yer alsın; iki bölümün çıktısı da artık bağlantıyla girdisine eklensin. Son bloktan sonra bir
katman normalleştirmesi uygulansın ve sınıf token'ı tek çıktılı bir doğrusal katmana verilsin.
Hibrit model: Evrişimli ağdaki gibi kanal sayıları 16, 32 ve 64 olan üç blok yamayı 8 × 8 konuma
dönüştürsün; bu 64 konum, sınıf token'ı ve öğrenilen konumlarla birlikte Vision Transformer'daki
gibi 2 Transformer bloğunun token'ları olsun; son katman normalleştirmesinden sonra sınıf token'ı
tek bir çıktıya dönüştürülsün. Her ağı ARCADE eğitim yamalarıyla, Adam yöntemiyle (öğrenme hızı
0,001), her epoch'ta karıştırılan 64 yamalık batch'ler ve ikili çapraz entropiyle 8 epoch eğit. Her
batch'teki yamaları rastgele bir çeyrek tur döndür ve yarısını aynala. Her epoch'tan sonra ARCADE
doğrulama yamalarındaki AUC değerini hesapla ve bu değerin en yüksek olduğu epoch'taki ağırlıkları
kullan. Rastgelelik gereken her yerde 2026 sayısını kullan. Her ağı kurmadan önce rastgeleliği
yeniden 2026 ile başlat.
4. Her ağın test AUC değerini hesapla. Test anjiyogramlarını yerine koyarak çeken 2.000 bootstrap
örneği oluştur (2026 sayısıyla başlatılan bir üreteçle); her örnekte, seçilen anjiyogramların
yamalarıyla üç ağın AUC değerini hesapla. Her ağın yüzde 95 aralığını, ayrıca Vision Transformer ve
hibrit model için evrişimli ağa göre farkın ortalamasını ve yüzde 95 aralığını bir tablo olarak
yazdır. Test AUC değerlerini aucs adlı bir sözlükte sakla.
5. Her ağ için ayrı ayrı: Doğrulama yamalarında 0,90 duyarlılık veren eşiği seç; test yamalarındaki
duyarlılığı, özgüllüğü ve pozitif öngörü değerini hem yamalardaki prevalansta hem de yüzde 2
prevalansta yazdır (p prevalans olmak üzere PPV = Se · p / (Se · p + (1 − Sp) · (1 − p))).
6. Test AUC değeri en yüksek olan ağla 300 test anjiyogramının her birini 64 × 64 piksellik bir
pencereyle her 32 pikselde bir tara (görüntüyü kenarlarından 32 piksel yansıtarak genişlet ve her
pencereyi kendi içinde standartlaştır). Merkezi bir darlığın kutu merkezine 32 pikselden yakın olan
bir pencere eşiğe ulaştığında darlığı bulunmuş say; bulunan darlıkların oranını found_share adıyla
sakla. Bütün darlıklardan 32 pikselden daha uzak olup eşiğe ulaşan pencerelerin anjiyogram başına
ortalamasını yazdır.
7. Vision Transformer ve hibrit model için her test yamasında dikkat aktarımını hesapla: Birim
matrisle başla; her blokta başların dikkat ağırlıklarının ortalamasını al (A), 0,5 · A + 0,5 · I
matrisini kur, satırlarını toplamları 1 olacak biçimde ölçekle ve önceki sonucu soldan bu matrisle
çarp. Sonuçta sınıf token'ının satırından 64 token'a giden payları al ve 8 × 8 boyutlu bir harita
yap. Her ağ için ortadaki 4 × 4 token'ın (satır ve sütun 2-5) payının darlık içeren ve içermeyen
test yamalarındaki ortalamalarını att_share adlı bir sözlükte sakla. Vision Transformer'ın eşiğine
göre bulunan iki darlığı, kaçırılan iki darlığı ve iki yanlış alarmı haritalarıyla birlikte çiz.
8. Sanal klinikteki kateter laboratuvarında hazırlanan sentetik anjiyogram yamalarını indir;
dosyalar varsa yeniden indirme. Eğitim, doğrulama ve test yamaları şu üç dosyadadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_training.npz
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_validation.npz
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/patches_test.npz
Her dosyada X (yama × 64 × 64, değerler 0-255 arasında) ve y (merkezi anlamlı bir darlıkta olan yama
için 1, öteki yamalar için 0) dizileri bulunmaktadır. X'teki değerleri 255'e böl. Her yamayı kendi
içinde standartlaştır: (yama − ortalama) / (standart sapma + 0,02).
Yeni bir hibrit modeli bu sentetik yamalarla aynı biçimde eğit ve eşiğini sentetik doğrulama
yamalarında 0,90 duyarlılık verecek biçimde seç.
9. VC-2427 numaralı hastanın iki anjiyogramını ve darlık tablosunu indir; dosyalar varsa yeniden
indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_right.png
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_stenoses.csv
Darlık tablosunda her darlık için view (left ya da right), vessel, stenosis (yüzde darlık), darlığın
merkezi (x, y) ve kutusu (box_x, box_y, box_w, box_h) yer almaktadır. İki anjiyogramı 8. adımdaki
hibrit modelle, 6. adımdaki gibi tara, olasılıkları ısı haritası olarak anjiyogramların üzerine çiz
ve darlıkların kutularını ekle. Her darlık için merkezine 32 pikselden yakın ve eşiğe ulaşan bir
pencere olup olmadığını, anahtarları "LAD %90" biçiminde damar ve yüzde darlık olan case_found adlı
bir sözlükte sakla.
```

**Beklenen sonuç.** ARCADE test yamalarında üç ağla elde edilen AUC değerleri 0,75'in üzerindedir (aucs; eğitimde verilen kodda evrişimli ağ 0,810, Vision Transformer 0,930, hibrit model 0,936). En iyi ağla bütün test anjiyogramları tarandığında darlıkların yarısından fazlası en az bir alarm penceresiyle bulunmaktadır (found_share; 0,997). Dikkat payları att_share sözlüğünde, VC-2427 numaralı hastadaki üç darlığın bulunup bulunmadığı ise case_found sözlüğünde yer almaktadır.

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
