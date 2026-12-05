# 7. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[7. hafta](README.md) · [English](../../en/week-07/PROMPTS.md)

Bu dosyada 7. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

1. [Bir promptun kullanımı](#bir-promptun-kullan%C4%B1m%C4%B1)
2. [Durak 1: Alıcı alandan dikkate](#durak-1-al%C4%B1c%C4%B1-alandan-dikkate)
   - [Uygulama 1.1: Sanal kliniğin anjiyogramları ve bir evrişimli ağın alıcı alanı](#uygulama-11-sanal-klini%C4%9Fin-anjiyogramlar%C4%B1-ve-bir-evri%C5%9Fimli-a%C4%9F%C4%B1n-al%C4%B1c%C4%B1-alan%C4%B1)
   - [Uygulama 1.2: Elle dikkat: Bir anjiyogramın yamaları token olarak](#uygulama-12-elle-dikkat-bir-anjiyogram%C4%B1n-yamalar%C4%B1-token-olarak)
3. [Durak 2: Vision Transformer'ın kurulması ve mini proje](#durak-2-vision-transformer%C4%B1n-kurulmas%C4%B1-ve-mini-proje)
   - [Uygulama 2.1: Yamalar ve ViT-B/16](#uygulama-21-yamalar-ve-vit-b16)
   - [Uygulama 2.2: PyTorch ile küçük bir Vision Transformer ve Hugging Face Hub'dan ViT-B/16](#uygulama-22-pytorch-ile-k%C3%BC%C3%A7%C3%BCk-bir-vision-transformer-ve-hugging-face-hubdan-vit-b16)
   - [Uygulama 2.3: Mini proje: CIFAR-10'dan ekokardiyografiye küçük bir Vision Transformer](#uygulama-23-mini-proje-cifar-10dan-ekokardiyografiye-k%C3%BC%C3%A7%C3%BCk-bir-vision-transformer)
4. [Durak 3: Darlık tespiti: Sentetik yamalardan gerçek anjiyogramlara](#durak-3-darl%C4%B1k-tespiti-sentetik-yamalardan-ger%C3%A7ek-anjiyogramlara)
   - [Uygulama 3.1: Sentetik anjiyogram yamalarında evrişimli ağ, Vision Transformer ve hibrit model](#uygulama-31-sentetik-anjiyogram-yamalar%C4%B1nda-evri%C5%9Fimli-a%C4%9F-vision-transformer-ve-hibrit-model)
   - [Uygulama 3.2: ARCADE'in gerçek anjiyogramlarında darlıklar](#uygulama-32-arcadein-ger%C3%A7ek-anjiyogramlar%C4%B1nda-darl%C4%B1klar)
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

### Uygulama 1.1: Sanal kliniğin anjiyogramları ve bir evrişimli ağın alıcı alanı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-1-1-prompt) · [Ders sayfasında Konu 1](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-1)

#### Prompt 1.1: Kateter laboratuvarının anjiyogramları ve alıcı alan

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal kliniğin anjiyogram dosyalarını
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/
adresinden indir: lesions.csv, VC-2427_left.png, VC-2427_right.png ve VC-2427_stenoses.csv. Dosyalar
varsa
yeniden indirme. lesions.csv her lezyon için bir satır içermektedir (patient_id, split, view,
vessel, territory,
segment, stenosis, kind, significant); significant sütunu anlamlı bir darlık için 1'dir.
2. VC-2427 numaralı hastanın iki anjiyogramını (512 × 512 gri PNG) yan yana çiz.
VC-2427_stenoses.csv dosyasındaki her darlık
için box_x, box_y, box_w ve box_h sütunlarından bir kutu çiz: Anlamlı darlıkları kırmızı, ötekileri
altın
rengiyle göster ve kutunun üstüne damarı ve yüzde darlığı yaz.
3. Lezyonları split, view ve significant sütunlarına göre çapraz olarak say ve tabloyu yazdır. Test
kümesinde
en az bir anlamlı lezyonu olan farklı hasta sayısını n_test_sig adıyla sakla.
4. Bir katman listesinin (ad, çekirdek, adım) her katmanından sonraki alıcı alanı hesaplayan bir
fonksiyon
yaz: Alan 1'den, adım 1'den başlar; her katmanda alan (çekirdek − 1) × adım kadar büyür, ardından
adım
katmanın adımıyla çarpılır. Fonksiyonu dört kez art arda gelen bir 3 × 3 evrişim (adım 1) ve bir 2 ×
2 max
pooling (adım 2) katmanından oluşan ağa uygula, tabloyu yazdır ve son alıcı alanı field_last adıyla
sakla.
```

**Beklenen sonuç.** Test kümesinin 314 hastasında anlamlı bir darlık bulunmaktadır (n_test_sig) ve dört evrişim ve pooling katmanından sonra son konumun alıcı alanı 46 × 46 pikseldir (field_last).

### Uygulama 1.2: Elle dikkat: Bir anjiyogramın yamaları token olarak

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-2)

#### Prompt 1.2: Bir anjiyogramın yamaları arasında öz dikkat

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1.
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
dosyasını indir (dosya varsa yeniden indirme), PIL ile 224 × 224 piksele bilinear olarak küçült ve
255'e bölerek
0 ile 1 arasına getir.
2. Görüntüyü satır satır 16 × 16 piksellik karelere böl; her kare 256 sayılık bir satır olsun (196 ×
256 boyutlu
bir dizi). 40, 41, 54, 120 ve 190 numaralı kareleri beş token olarak al.
3. Seed değeri 2026 olan np.random.default_rng ile, sırasıyla Wq, Wk ve Wv adlı üç 256 × 16 matrisi
ortalaması 0,
standart sapması 0,05 olan normal dağılımdan çek. Q, K ve V matrislerini hesapla ve ölçeklenmiş
nokta çarpımı
dikkatinin 5 × 5 boyutlu ağırlıklarını softmax(Q Kᵀ / √16) ile bul. Ağırlıkları üç ondalık basamakla
yazdır,
weights adıyla sakla ve bir ısı haritası olarak çiz.
4. Q, K ve V'nin 16 sütununu dörder sütunluk dört başa böl ve her başın ağırlıklarını √4 ile
ölçekleyerek ayrı ayrı
hesapla; her baş için ilk sorgunun ağırlıklarını yazdır.
5. ViT-B/16'nın bir Transformer bloğunun ağırlıklarını d = 768 ve d_ff = 3072 ile hesapla: Sorgu,
anahtar, değer ve
çıktı dönüşümleri için 4 (d² + d), iki katmanlı ağ için d · d_ff + d_ff + d_ff · d + d, iki katman
normalleştirmesi
için 4d. Toplamı block_weights adıyla sakla ve binlik basamakları virgülle ayırarak yazdır.
```

**Beklenen sonuç.** Dikkat ağırlıkları tablosunun (weights, 5 × 5) her satırının toplamı 1'dir ve ViT-B/16'nın bir bloğunda 7.087.872 ağırlık bulunmaktadır (block_weights).

## Durak 2: Vision Transformer'ın kurulması ve mini proje

### Uygulama 2.1: Yamalar ve ViT-B/16

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-3)

#### Prompt 2.1: ViT-B/16'nın parçaları ve anjiyogramdaki dikkati

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. torchvision'daki vit_b_16 ağını ViT_B_16_Weights.IMAGENET1K_V1 ağırlıklarıyla kur ve
değerlendirme moduna al.
Ağırlıkları parçalarına göre say ve bir tablo olarak yazdır: Yama gömme (conv_proj), sınıf token'ı
(class_token),
konumlar (encoder.pos_embedding), 12 blok (encoder.layers), son normalleştirme (encoder.ln) ve son
katman (heads).
Bütün ağırlıkların toplamını vit_params adıyla sakla.
2.
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
dosyasını indir (dosya varsa yeniden indirme), PIL ile 224 × 224 piksele bilinear olarak küçült ve
255'e bölerek
0 ile 1 arasına getir. Gri kanalı üç kez yineleyerek 1 × 3 × 224 × 224 boyutlu bir tensör yap ve her
kanalı
ImageNet'in ortalamasıyla (0.485, 0.456, 0.406) ve standart sapmasıyla (0.229, 0.224, 0.225)
normalleştir.
3. Ağın softmax olasılıklarından en olası beş ImageNet sınıfını
ViT_B_16_Weights.IMAGENET1K_V1.meta["categories"]
içindeki adlarla yazdır; ilk sınıfın adını top_class adıyla sakla.
4. Her bloğun dikkatini al: Blokları sırayla çalıştır (x = conv_proj ile yamalar, sınıf token'ı ve
konumlar
eklenmiş olarak; her blokta y = ln_1(x), self_attention(y, y, y, need_weights=True,
average_attn_weights=True),
x = x + çıktı, x = x + mlp(ln_2(x))) ve 12 tane 197 × 197 boyutlu dikkat tablosu topla. Dikkat
aktarımını
hesapla: Birim matrisle başla; her katmanda tabloyu 0,5 · A + 0,5 · I yap, satırlarını 1'e ölçekle
ve önceki
sonucu soldan bu tabloyla çarp. Sonucu roll adıyla sakla.
5. 1. katmanın, 12. katmanın ve aktarımın sınıf token'ı satırını (ilk satırın son 196 değeri) 14 ×
14 boyutlu
bir harita olarak anjiyogramın üzerine yarı saydam çiz.
```

**Beklenen sonuç.** ViT-B/16'da 86.567.656 ağırlık bulunmaktadır (vit_params) ve dikkat aktarımı 197 × 197 boyutlu bir dizidir (roll).

### Uygulama 2.2: PyTorch ile küçük bir Vision Transformer ve Hugging Face Hub'dan ViT-B/16

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-4)

#### Prompt 2.2: PyTorch ile küçük bir Vision Transformer ve Hugging Face Hub'dan hazır model

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. PyTorch ile üç sınıf yaz. Attention: Token başına d sayı ve h baş; tek bir nn.Linear(d, 3d)
sorguları, anahtarları
ve değerleri üretir, ağırlıklar softmax(Q Kᵀ / √(d/h)) ile hesaplanır ve bir nn.Linear(d, d) çıktıyı
verir. Block:
Önce LayerNorm ve Attention, ardından LayerNorm ve GELU'lu iki katmanlı bir ağ (d → 2d → d); ikisi
de kalıntı
bağlantısıyla toplanır. SmallViT: 64 × 64 piksellik tek kanallı yamaları nn.Conv2d(1, 64, 8,
stride=8) ile 64
token'a böler, başlarına öğrenilen bir sınıf token'ı ekler, öğrenilen 65 konumu toplar, 4 baş ile 4
Block uygular,
son bir LayerNorm'dan sonra sınıf token'ını nn.Linear(64, 1) ile tek bir çıktıya dönüştürür.
2. torch.manual_seed(2026) ile bir SmallViT kur, ağırlıklarını parçalarına göre say (yama gömme,
sınıf token'ı,
konumlar, 4 blok, son normalleştirme, son katman), tabloyu yazdır ve toplamı small_params adıyla
sakla.
İki rastgele yamayı ağdan geçir ve token'ların ve çıktının boyutlarını yazdır.
3. transformers paketinden ViTConfig, ViTImageProcessor ve ViTForImageClassification ile Hugging
Face Hub'daki
"google/vit-base-patch16-224" modelinin yapılandırmasını, görüntü hazırlayıcısını ve ağırlıklarını
yükle.
Ağırlıklar indirilemezse ağı aynı yapılandırmayla rastgele ağırlıklarla kur ve bunu yazdır. Görüntü
boyutunu,
yama boyutunu, katman, baş ve sınıf sayılarını yazdır; ağırlıkların toplamını hf_params adıyla
sakla.
4.
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/VC-2427_left.png
dosyasını indir (dosya varsa yeniden indirme), 224 × 224 piksele küçült, üç kanala yinele ve görüntü
hazırlayıcısından geçir. Ağırlıklar Hub'dan geldiyse en yüksek puanlı ImageNet sınıfını
yapılandırmanın
id2label sözlüğüyle yazdır.
```

**Beklenen sonuç.** Küçük Vision Transformer'da 142.465 ağırlık (small_params), Hugging Face Hub'daki ViT-B/16'da ise 86.567.656 ağırlık bulunmaktadır (hf_params).

### Uygulama 2.3: Mini proje: CIFAR-10'dan ekokardiyografiye küçük bir Vision Transformer

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-2-3-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-5)

#### Prompt 2.3: Mini proje: CIFAR-10'dan ekokardiyografiye küçük bir Vision Transformer

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. torchvision.datasets.CIFAR10 ile CIFAR-10'un eğitim ve test fotoğraflarını cifar10 klasörüne
indir. Fotoğrafları
n × 3 × 32 × 32 boyutlu tensörlere dönüştür ve her renk kanalını eğitim fotoğraflarının ortalaması
ve standart
sapmasıyla standartlaştır.
2. Küçük bir Vision Transformer kur: 32 × 32 piksellik üç kanallı görüntüleri nn.Conv2d(3, 64, 4,
stride=4) ile 64
token'a böler, öğrenilen bir sınıf token'ı ve 65 öğrenilen konum ekler, her biri LayerNorm, 4 başlı
dikkat ve
GELU'lu iki katmanlı bir ağdan (64 → 128 → 64) oluşan 4 Transformer bloğu uygular ve sınıf token'ını
son bir
LayerNorm'dan sonra nn.Linear(64, 10) ile on sınıfa dönüştürür. torch.manual_seed(2026) ile kur;
AdamW (öğrenme hızı
0,001, ağırlık bozunumu 0,05), 128 fotoğraflık karıştırılmış gruplar ve çapraz entropiyle 5 epoch
eğit. Her grubu
her yönde en fazla 4 piksel kaydır ve yarı yarıya soldan sağa aynala. Test doğruluğunu
cifar_accuracy adıyla sakla.
3. CAMUS'un dosya listesini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
adresinden indir (sütunlar: patient, split, file, item_id). Eğitim kümesinin ilk 200 hastasını,
doğrulama ve
testing kümelerinin bütün hastalarını al; bu hastaların 2CH ve 4CH görüntülerinin ED ve ES
karelerini
(<patient>_<görüntü>_<faz>.nii.gz) ve Info_2CH.cfg dosyalarını
https://humanheart-project.creatis.insa-lyon.fr/database/api/v1/item/<item_id>/download
adresinden camus/<patient>/<file> yoluna indir; var olan dosyaları atla. Kareleri nibabel ile oku,
.T ile
devrik hâline getir, 32 × 32 piksele küçült ve 255'e böl. Her görüntü için ED karesi, ES karesi ve
ES − ED farkı
üç kanal olsun; etiket, Info_2CH.cfg dosyasındaki EF değerinin 50'nin altında olmasıdır.
4. Ağın iki başlangıcını karşılaştır: Rastgele ağırlıklar ve CIFAR-10 ile eğitilmiş ağın, son
katmanı
nn.Linear(64, 1) ile değiştirilmiş bir kopyası. Her birini Adam (öğrenme hızı 0,0005), 32 çiftlik
gruplar ve ikili
çapraz entropiyle 30 epoch eğit ve doğrulama AUC değeri en iyi olan epoch'taki ağırlıkları tut. İki
test AUC
değerini auc_random ve auc_cifar adlarıyla sakla ve yazdır.
```

**Beklenen sonuç.** Küçük ağın CIFAR-10'un test fotoğraflarındaki doğruluğu yüzde 40'ın üzerindedir (cifar_accuracy; eğitimin kodunda 0,600). İki başlangıcın ekokardiyogramlardaki test AUC değerleri auc_random ve auc_cifar adlarıyla saklanmaktadır (eğitimin kodunda 0,783 ve 0,816).

## Durak 3: Darlık tespiti: Sentetik yamalardan gerçek anjiyogramlara

### Uygulama 3.1: Sentetik anjiyogram yamalarında evrişimli ağ, Vision Transformer ve hibrit model

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-7)

#### Prompt 3.1: Sentetik yamalarda evrişimli ağ, Vision Transformer ve hibrit model

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal kliniğin sentetik anjiyogram yamalarını
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/
adresinden patches_training.npz, patches_validation.npz ve patches_test.npz adlarıyla indir;
dosyalar varsa
yeniden indirme. Her dosyada X (n × 64 × 64, 0-255) ve y (merkezi anlamlı bir darlıkta olan yama
için 1) dizileri
vardır. X'i 255'e böl ve her yamayı kendi içinde standartlaştır: (yama − ortalama) / (standart sapma
+ 0,02).
2. PyTorch ile üç ağ kur. Evrişimli ağ: Her biri 3 × 3 evrişim, batch normalization, ReLU ve 2 × 2
max pooling olan
16, 32, 64 ve 64 kanallı dört blok, her kanalın konumlar üzerinden ortalaması ve tek çıktılı bir
doğrusal katman.
Vision Transformer: 8 × 8 piksellik kareler, token başına 64 sayı, öğrenilen sınıf token'ı ve
konumlar, 4 başlı
4 Transformer bloğu (LayerNorm, dikkat, GELU'lu 64 → 128 → 64 ağ, artık bağlantılar) ve sınıf
token'ından tek
çıktı. Hibrit model: 16, 32 ve 64 kanallı üç evrişim bloğu yamayı 8 × 8 konuma dönüştürür; bu
konumlar sınıf
token'ı ve öğrenilen konumlarla birlikte 2 Transformer bloğunun token'ları olur.
3. Her ağı torch.manual_seed(2026) ile kur ve Adam (öğrenme hızı 0,001), 64 yamalık karıştırılmış
gruplar ve ikili
çapraz entropiyle 8 epoch eğit. Her grubu rastgele bir çeyrek tur döndür ve yarı yarıya aynala. Her
epoch'tan
sonra doğrulama AUC değerini hesapla ve en iyi epoch'taki ağırlıkları tut.
4. Her ağın ağırlık sayısını ve test AUC değerini bir tablo olarak yazdır; üç test AUC değerini
auc_cnn, auc_vit ve
auc_hybrid adlarıyla sakla.
```

**Beklenen sonuç.** Evrişimli ağın sentetik test yamalarındaki AUC değeri 0,9'un (auc_cnn), Vision Transformer'ınki ve hibrit modelinki 0,7'nin üzerindedir (auc_vit ve auc_hybrid); eğitimin kodunda bu değerler 0,965, 0,855 ve 0,968 olmaktadır.

### Uygulama 3.2: ARCADE'in gerçek anjiyogramlarında darlıklar

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-8)

#### Prompt 3.2: Sentetik anjiyogramlardan gerçek anjiyogramlara

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. ARCADE'i https://zenodo.org/records/10390295/files/arcade.zip?download=1 adresinden arcade
klasörüne indir (451,6 MB;
arcade/stenosis/test/annotations/test.json zaten varsa indirme), MD5 özetinin
c5b1973ade06f7dff210f878161e1a76
olduğunu denetle ve yalnızca arcade/stenosis/ ile başlayan dosyaları aç. train, val ve test
kümelerinin her biri
için stenosis/<küme>/annotations/<küme>.json dosyasını oku (COCO biçimi: images ve annotations; bbox
= x, y,
genişlik, yükseklik) ve görüntüleri stenosis/<küme>/images/ klasöründen gri, 0 ile 1 arasında oku.
2. Her anjiyogramdan 64 × 64 piksellik yamalar kes (görüntüyü 64 piksel yansıtarak genişlet): Her
darlığın kutu
merkezinin çevresinde, her yönde en fazla 6 piksel rastgele kaydırılmış iki pozitif yama; her
pozitif için,
skimage.morphology.black_tophat(görüntü, disk(6)) değerinin en yüksek yüzde 3'üne giren, kenardan en
az 48
piksel içerideki ve her darlıktan en az 48 piksel uzaktaki rastgele noktalarda üç negatif yama.
np.random.default_rng(2026)
kullan. Her yamayı kendi içinde standartlaştır: (yama − ortalama) / (standart sapma + 0,02).
3. Sanal kliniğin sentetik yamalarını
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/angiograms/
adresinden patches_training.npz, patches_validation.npz ve patches_test.npz adlarıyla indir (X
0-255, y), aynı
biçimde standartlaştır. 16, 32, 64 ve 64 kanallı dört evrişim bloğundan (3 × 3 evrişim, batch
normalization,
ReLU, 2 × 2 max pooling), kanalların ortalamasından ve tek çıktıdan oluşan bir evrişimli ağı
sentetik yamalarla
eğit: torch.manual_seed(2026), Adam (0,001), 64 yamalık gruplar, rastgele çeyrek tur ve aynalama, 8
epoch ve en iyi
doğrulama AUC değerinin ağırlıkları. Test AUC değerini sentetik test yamalarında ve ARCADE test
yamalarında
hesapla; ikincisini auc_syn_arcade adıyla sakla.
4. Aynı ağı aynı biçimde ARCADE'in eğitim ve doğrulama yamalarıyla eğit ve test AUC değerini
auc_arcade adıyla sakla.
Doğrulama yamalarında 0,90 duyarlılık veren eşiği seç; test yamalarındaki duyarlılığı, özgüllüğü ve
pozitif
öngörü değerini yamaların prevalansında ve yüzde 2 prevalansta yazdır. Yüzde 2'deki değeri ppv_2
adıyla sakla.
```

**Beklenen sonuç.** Sentetik yamalarla eğitilen ağın ARCADE test yamalarındaki AUC değeri 0,7'nin altındadır (auc_syn_arcade; eğitimin kodunda 0,538), ARCADE ile eğitilen ağınki ise 0,75'in üzerindedir (auc_arcade; 0,810). Yüzde 2 prevalanstaki pozitif öngörü değeri 0,5'in altındadır (ppv_2; 0,032).

### Uygulama 3.3: Dikkat haritaları

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-3-3-prompt) · [Ders sayfasında Konu 9](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-9)

#### Prompt 3.3: Vision Transformer nereye bakıyor?

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. ARCADE'in darlık kümesini 3.2 uygulamasındaki gibi hazırla: Arşivi
https://zenodo.org/records/10390295/files/arcade.zip?download=1
adresinden arcade klasörüne indir (arcade/stenosis/test/annotations/test.json zaten varsa indirme),
MD5 özetini
(c5b1973ade06f7dff210f878161e1a76) denetle, yalnızca arcade/stenosis/ dosyalarını aç ve train, val
ve test
kümelerinden 3.2 uygulamasındaki gibi 64 × 64 piksellik pozitif ve negatif yamalar kes
(np.random.default_rng(2026)); her
yamayı (yama − ortalama) / (standart sapma + 0,02) ile standartlaştır.
2. 8 × 8 piksellik karelerden, token başına 64 sayıdan, sınıf token'ından, öğrenilen konumlardan ve
4 başlı 4
Transformer bloğundan oluşan küçük bir Vision Transformer kur; dikkat katmanı son çağrının
ağırlıklarını (yama ×
baş × 65 × 65) saklasın. torch.manual_seed(2026) ile kur ve Adam (0,001), 64 yamalık gruplar,
rastgele çeyrek tur
ve aynalama, 8 epoch ve en iyi doğrulama AUC değerinin ağırlıklarıyla eğit. Test AUC değerini
auc_vit_arcade adıyla sakla.
3. Her test yaması için dikkat aktarımını hesapla: Birim matrisle başla; her blokta başların
ortalamasını al,
0,5 · A + 0,5 · I yap, satırları 1'e ölçekle ve önceki sonucu soldan bu matrisle çarp. Sınıf token'ı
satırının 64
yamaya giden paylarını 8 × 8 boyutlu bir harita yap.
4. Her haritada ortadaki 4 × 4 karenin (satır ve sütun 2-5) payını hesapla; darlık içeren test
yamalarındaki
ortalamayı share_pos, içermeyenlerdeki ortalamayı share_neg adıyla sakla. İki doğru pozitif ve iki
doğru negatif
yamayı haritalarıyla birlikte çiz.
```

**Beklenen sonuç.** Küçük Vision Transformer'ın ARCADE test yamalarındaki AUC değeri 0,8'in üzerindedir (auc_vit_arcade; eğitimin kodunda 0,930). Ortadaki 16 token'ın payı darlık içeren yamalarda share_pos, içermeyen yamalarda share_neg adıyla saklanmaktadır (0,323 ve 0,311).

## Haftanın projesi: Anjiyogramlarda darlık tespiti ve dikkat haritaları

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. ARCADE'in darlık kümesini ve yamalarını Prompt 3.2'deki gibi hazırla. Prompt 3.1'deki üç ağı
(evrişimli ağ, Vision Transformer ve hibrit model) ARCADE'in eğitim ve doğrulama yamalarıyla aynı
biçimde eğit.
2. Her ağın test AUC değerini hesapla. Test anjiyogramlarını yerine koyarak çeken 2.000 bootstrap
örneği (np.random.default_rng(2026)) oluştur; her örnekte üç ağın AUC değerini hesapla ve her ağın
yüzde 95 aralığını, ayrıca Vision Transformer'ın ve hibrit modelin evrişimli ağa göre farkının
ortalamasını ve yüzde 95 aralığını bir tablo olarak yazdır. Test AUC değerlerini aucs adlı bir
sözlükte sakla.
3. Her ağ için doğrulama yamalarında 0,90 duyarlılık veren eşiği seç ve test yamalarındaki
duyarlılığı, özgüllüğü ve pozitif öngörü değerini yamaların prevalansında ve yüzde 2 prevalansta
yazdır.
4. Test AUC değeri en yüksek ağla 300 test anjiyogramının her birini her 32 pikselde bir 64 × 64
piksellik pencereyle tara (görüntüyü 32 piksel yansıtarak genişlet ve her pencereyi standartlaştır).
Merkezi bir darlığın kutu merkezine 32 pikselden yakın bir pencere eşiğe ulaştığında darlığı
bulunmuş say; bulunan darlıkların oranını found_share adıyla sakla ve darlıklardan uzak, eşiği aşan
pencerelerin anjiyogram başına ortalamasını yazdır.
5. 1. adımdaki Vision Transformer'ın ve hibrit modelin her test yaması için dikkat aktarımını Prompt
3.3'teki gibi hesapla (birim matrisle başla; her blokta başların ortalamasını al, 0,5 · A + 0,5 · I
yap, satırları 1'e ölçekle ve önceki sonucu soldan bu matrisle çarp; sınıf token'ının 64 token'a
giden paylarını 8 × 8 boyutlu bir harita yap). Her ağ için ortadaki 4 × 4 token'ın payının darlık
içeren ve içermeyen test yamalarındaki ortalamasını att_share adlı bir sözlükte sakla. Vision
Transformer'ın eşiğine göre iki bulunan darlığı, iki kaçırılan darlığı ve iki yanlış alarmı
haritalarıyla birlikte çiz.
6. Hibrit modeli Prompt 3.1'deki sentetik yamalarla eğit ve eşiğini sentetik doğrulama yamalarında
0,90 duyarlılığa göre seç. VC-2427_left.png ve VC-2427_right.png anjiyogramlarını aynı biçimde tara,
olasılıkları ısı haritası olarak anjiyogramların üzerine çiz ve VC-2427_stenoses.csv dosyasındaki
kutuları ekle. Her darlık için çevresinde eşiğe ulaşan bir pencere olup olmadığını, anahtarı damar
ve yüzde darlık olan case_found adlı bir sözlükte sakla.
```

**Beklenen sonuç.** Üç ağın ARCADE test yamalarındaki AUC değerleri 0,75'in üzerindedir (aucs; eğitimin kodunda evrişimli ağ 0,810, Vision Transformer 0,930, hibrit model 0,936). En iyi ağla bütün test anjiyogramları tarandığında darlıkların yarısından fazlası en az bir alarm penceresiyle bulunmaktadır (found_share; 0,997). Dikkat payları att_share sözlüğünde, VC-2427 numaralı hastanın üç darlığının bulunup bulunmadığı ise case_found sözlüğünde yer almaktadır.

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
