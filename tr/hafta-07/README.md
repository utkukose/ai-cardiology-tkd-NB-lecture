<div align="center">

# Hafta 7: Vision Transformer (ViT): Görüntü işlemede yeni nesil

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği

*Sanal klinik, 7. aşama: Kateter laboratuvarı*

[Eğitimin ana sayfası](../../README.tr.md) · [İzlence](../../SYLLABUS.tr.md) · [Kurulum](../../SETUP.tr.md) · [English](../../en/week-07/README.md)

</div>

Haftaya doğrudan başlamak için **[haftanın ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html)**. Haftanın malzemeleri, konuların sırası ve haftanın projesi aşağıda yer almaktadır.

## Hafta hakkında

Bu haftanın konusu, görüntü işlemede evrişimli ağların yanında yer alan Vision Transformer'dır. Konulara, evrişimli bir ağın alıcı alanının katman katman yavaş büyüdüğü ve bir anjiyogramın uzak bölgelerini birlikte görmekte zorlandığı gözlemiyle başlanmaktadır. Öz dikkat bir anjiyogramın yamaları üzerinde elle hesaplanmakta, bir görüntünün 16 × 16 piksellik yamalara bölünüp token'lara dönüştürülmesi ViT-B/16 üzerinde izlenmektedir. PyTorch ile küçük bir Vision Transformer kurulmakta ve Hugging Face Hub'dan hazır bir ViT-B/16 yüklenmektedir. Mini projede küçük bir Vision Transformer CIFAR-10'un fotoğraflarıyla önceden eğitilmekte ve ekokardiyogramlara aktarılmaktadır. Haftanın ikinci bölümünde Swin Transformer'ın kaydırılmış pencere dikkati ile bir CNN omurgası ve bir Transformer başlığından oluşan hibrit mimari anlatılmaktadır. Evrişimli ağ, Vision Transformer ve hibrit model önce sanal kliniğin sentetik anjiyogramlarında, ardından ARCADE'in gerçek anjiyogramlarında darlık aramaktadır. Dikkat haritaları sınırlarıyla birlikte okunmakta ve bir YZ aracının yazdığı görüntü işlem hattı altı soruyla denetlenmektedir. Her konu, Python Notebook'taki bir durakta Python ile adım adım ya da hazır bir prompt (istem) ile bir yapay zekâ (YZ) aracına yazdırılarak uygulanmaktadır. Haftanın projesinde sanal kliniğin kateter laboratuvarı açılmakta ve üç ağ gerçek anjiyogramlarda darlık tespiti için dikkat haritalarıyla birlikte karşılaştırılmaktadır.

Oturum 4 saat sürmektedir. Haftanın projesi için yaklaşık 3 saat ayrılmalıdır.

## Malzemeler

| Malzeme | Bağlantı | Ne işe yarar? |
|---|---|---|
| **Ders sayfası** | [Ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html) | Haftanın on konusunun anlatımını içermektedir. Bir konunun sonundaki kutular, o konuya ait etkileşimli lab bölümüne ve Python Notebook'taki durağa yönlendirmektedir. |
| **Etkileşimli lab** | [Etkileşimli labı açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/lab.html) | Kod gerektirmeyen A-E bölümlerinden oluşmaktadır. Öz değerlendirme, yansıtma ve öğrenme günlüğü de labda yer almaktadır. |
| **Python Notebook** | [![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb)<br>[Jupyter Notebook için indiriniz (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/tr/hafta-07/NB07_vision_transformer.zip) | Haftanın sekiz durağı ve projesi burada çalışılmaktadır. Her durak Python temelleri, Prompt ile uygulama ve Hazır uygulama bölümlerinden oluşmaktadır. |
| **Promptlar** | [PROMPTLAR.md](PROMPTLAR.md) | Python Notebook'taki bütün prompt metinlerini ve düzeltme promptunu içermektedir. GitHub'da her promptun yanında bir kopyalama düğmesi bulunmaktadır. |
| **PDF ders notu** | [Hafta07_Ders_Notlari.pdf](Hafta07_Ders_Notlari.pdf) | Ders sayfasının yazdırılabilir biçimidir. |

## Haftanın akışı

Her konu ders sayfasında okunmakta, ardından konuya ait etkileşimli lab bölümü yapılmakta ve konu Python Notebook'taki durağında uygulanmaktadır. Her durak üç bölümden oluşmaktadır. **Python temelleri** bölümünde durağın kullandığı Python yapıları küçük örneklerle öğrenilmektedir. **Prompt ile uygulama** bölümünde uygulamanın kodu, hazırlanmış bir promptla bir YZ aracına yazdırılmaktadır. **Hazır uygulama** bölümünde ise uygulamanın tam kodu adım adım verilmektedir. Her bölüm kendi verisini indirip okuyan bir hücreyle başladığı için tek başına çalıştırılabilmektedir. 6. konunun durağı bulunmamaktadır; Swin Transformer'ın pencereleri ders sayfasındaki şekille ve hesapla izlenmektedir. Aşağıdaki süreler, haftayı kendi başına çalışan bir katılımcı içindir.

| Adım | Ders sayfası | Etkileşimli lab | Python Notebook | Süre |
|---|---|---|---|---|
| 1 | [Konu 1: CNN'in sınırları: Global bağlam eksikliği](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-1) |  | **[Durak 1: Sanal kliniğin anjiyogramları ve bir evrişimli ağın alıcı alanı](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-1)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-1-app) | 35 dakika |
| 2 | [Konu 2: Self-attention: Görüntünün farklı bölgeleri arası ilişki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-2) | [A bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/lab.html#part-a) | **[Durak 2: Elle dikkat: Bir anjiyogramın yamaları token olarak](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-2)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-2-app) | 45 dakika |
| 3 | [Konu 3: Patch embedding: Görüntüyü 16×16 parçalara ayırma](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-3) | [B bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/lab.html#part-b) | **[Durak 3: Yamalar ve ViT-B/16](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-3)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-3-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-3-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-3-app) | 40 dakika |
| 4 | [Konu 4: ViT PyTorch ile inşa; Hugging Face üzerinden hazır ViT modeli](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-4) |  | **[Durak 4: PyTorch ile küçük bir Vision Transformer ve Hugging Face Hub'dan ViT-B/16](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-4)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-4-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-4-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-4-app) | 45 dakika |
| 5 | [Konu 5: Mini proje: CIFAR-10 üzerinde mini ViT eğitimi; ardından EchoNet'e transfer uygulaması](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-5) |  | **[Durak 5: Mini proje: CIFAR-10'dan ekokardiyografiye küçük bir Vision Transformer](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-5)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-5-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-5-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-5-app) | 60 dakika |
| 6 | [Konu 6: Swin Transformer: Shifted window attention](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-6) |  |  | 20 dakika |
| 7 | [Konu 7: CNN backbone + Transformer head hibrit mimari](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-7) |  | **[Durak 6: Sentetik anjiyogram yamalarında evrişimli ağ, Vision Transformer ve hibrit model](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-6)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-6-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-6-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-6-app) | 45 dakika |
| 8 | [Konu 8: Koroner anjiyografi analizi: Stenoz tespiti](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-8) | [C bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/lab.html#part-c) | **[Durak 7: ARCADE'in gerçek anjiyogramlarında darlıklar](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-7)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-7-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-7-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-7-app) | 55 dakika |
| 9 | [Konu 9: Attention haritalarının görselleştirilmesi ve klinik yorum](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-9) | [D bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/lab.html#part-d) | **[Durak 8: Dikkat haritaları](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-8)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-8-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-8-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=stop-8-app) | 35 dakika |
| 10 | [Konu 10: YZ aracının yazdığı görüntü işlem hattının denetlenmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#topic-10) | [E bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/lab.html#part-e) |  | 20 dakika |
| 11 | Öz değerlendirme, yansıtma ve öğrenme günlüğünün dışa aktarılması | [*Kendini sına* sekmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/lab.html#check) | | 20 dakika |
| | **Haftanın projesi dışında toplam** | | | **7 saat** |
| 12 | [Haftanın projesi](#haftan%C4%B1n-projesi-anjiyogramlarda-darl%C4%B1k-tespiti-ve-dikkat-haritalar%C4%B1) | | [Python Notebook'ta proje](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=project) · [Proje promptu](PROMPTLAR.md#haftan%C4%B1n-projesi-anjiyogramlarda-darl%C4%B1k-tespiti-ve-dikkat-haritalar%C4%B1) | yaklaşık 3 saat |

## Haftanın veri setleri

Haftada sanal kliniğin sentetik anjiyogramları, CIFAR-10, 4. haftanın CAMUS ekokardiyogramları ve ARCADE'in gerçek koroner anjiyogramları kullanılmaktadır. Ders sayfasında sentetik anjiyogramlar 1. konuda, CIFAR-10 5. konuda, ARCADE ise 8. konuda bir veri kutusunda tanıtılmaktadır; ilk sütundaki adlar bu kutulara gitmektedir. Sentetik anjiyogramların dosyaları depoda yer almaktadır; öteki veri setlerini Python Notebook indirmektedir. 3. durakta kullanılan ViT-B/16'nın ImageNet ağırlıkları (yaklaşık 330 MB) torchvision aracılığıyla, 4. durakta kullanılan kopyası (yaklaşık 350 MB) ise Hugging Face Hub'dan indirilmektedir.

| Veri seti | Türü ve boyutu | Kullanıldığı yer | Dosyalar | Lisans |
|---|---|---|---|---|
| [Sanal kliniğin sentetik anjiyogramları](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#data-angiograms) | Sentetik; 6. haftanın kayıt sistemindeki lezyonlardan çizilen anjiyogramlardan kesilmiş 64 × 64 piksellik 8.458 yama, VC-2427 numaralı hastanın iki anjiyogramı ve 5.253 lezyon | Konu 1-3, 7 ve 8 (Durak 1-3, 6 ve 7) ve haftanın projesi | [data/virtual-clinic/angiograms/](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/angiograms) | CC BY 4.0 |
| [CIFAR-10](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#data-cifar) | On sınıftan 32 × 32 piksellik 60.000 renkli fotoğraf | Konu 5 (Durak 5) | Python Notebook'ta torchvision ile indirilmektedir (yaklaşık 170 MB). | Lisans belirtilmemiştir; teknik rapora atıf yapılması istenmektedir. |
| [CAMUS ekokardiyogramları](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#data-camus) | 300 hastanın apikal iki ve dört boşluk görüntülerinin diyastol sonu ve sistol sonu kareleri | Konu 5 (Durak 5) | [camus_files.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/camus/camus_files.csv) dosya listesiyle Human Heart Project'in veri tabanından indirilmektedir. | CC BY-NC-SA 4.0 |
| [ARCADE](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#data-arcade) | 512 × 512 piksellik 1.500 gerçek X ışınlı koroner anjiyogram ve uzmanların çizdiği darlık bölgeleri | Konu 8 ve 9 (Durak 7 ve 8) ve haftanın projesi | Python Notebook'ta Zenodo'dan indirilmektedir (451,6 MB). | CC0 1.0 |

<table>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_a_bolumu_dikkat.png" alt="Etkileşimli lab, A bölümü: Bir sorgunun üç token üzerindeki dikkati elle hesaplanmaktadır. Tablo iç çarpımları, anahtar uzunluğunun kareköküne bölünmüş puanları, softmax ağırlıklarını ve çıktıyı vermektedir." width="100%"></td><td width="50%"><img src="ekran-goruntuleri/defter_dikkat_haritalari.png" alt="Python Notebook, 8. durak: ARCADE ile eğitilen küçük Vision Transformer'ın gerçek test yamalarındaki dikkat aktarımı haritaları görülmektedir. Üst satırda yamalar, alt satırda haritalar yer almaktadır." width="100%"></td></tr>
<tr><td>Etkileşimli lab, A bölümü: Bir sorgunun üç token üzerindeki dikkati elle hesaplanmaktadır. Tablo iç çarpımları, anahtar uzunluğunun kareköküne bölünmüş puanları, softmax ağırlıklarını ve çıktıyı vermektedir.</td><td>Python Notebook, 8. durak: ARCADE ile eğitilen küçük Vision Transformer'ın gerçek test yamalarındaki dikkat aktarımı haritaları görülmektedir. Üst satırda yamalar, alt satırda haritalar yer almaktadır.</td></tr>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_c_bolumu_esikler.png" alt="Etkileşimli lab, C bölümü: Bir ağın ARCADE test yamalarına verdiği olasılıkların histogramı, eşik ve ROC eğrisi görülmektedir. Panel duyarlılığı, özgüllüğü ve pozitif öngörü değerini iki prevalansta vermektedir." width="100%"></td><td width="50%"><img src="sekiller/w07_scene.png" alt="Ders sayfası, 3B sahne: VC-2427 numaralı hastanın sol anjiyogramı ViT-B/16'nın 196 yamasına bölünmüştür. Çubuklar sınıf token'ının dikkat aktarımında her yamaya düşen payı, altın rengi kutular ise darlıkları göstermektedir." width="100%"></td></tr>
<tr><td>Etkileşimli lab, C bölümü: Bir ağın ARCADE test yamalarına verdiği olasılıkların histogramı, eşik ve ROC eğrisi görülmektedir. Panel duyarlılığı, özgüllüğü ve pozitif öngörü değerini iki prevalansta vermektedir.</td><td>Ders sayfası, 3B sahne: VC-2427 numaralı hastanın sol anjiyogramı ViT-B/16'nın 196 yamasına bölünmüştür. Çubuklar sınıf token'ının dikkat aktarımında her yamaya düşen payı, altın rengi kutular ise darlıkları göstermektedir.</td></tr>
</table>

## Haftanın projesi: Anjiyogramlarda darlık tespiti ve dikkat haritaları

Sanal kliniğin 7. aşamasında kateter laboratuvarı açılmaktadır: 6. haftanın anjiyografi raporlarına raporların anlattığı koroner anjiyogramlar eklenmektedir. Bu projede laboratuvar, haftanın konularını bir araya getiren tek bir uygulama olarak kurulmaktadır. Haftanın üç küçük ağı, yani evrişimli ağ, Vision Transformer ve hibrit model, ARCADE'in eğitim yamalarıyla eğitilmekte ve 300 test anjiyogramında karşılaştırılmaktadır; test AUC değerlerinin aralıkları test anjiyogramlarından çekilen bootstrap örnekleriyle hesaplanmaktadır. Eşikler doğrulama yamalarında seçilmekte ve pozitif öngörü değeri iki prevalansta değerlendirilmekte, en iyi ağ bütün test anjiyogramlarını pencerelerle taramaktadır. Vision Transformer ile hibrit modelin dikkat haritaları okunmakta ve sentetik yamalarla eğitilen hibrit model haftanın vakasının iki anjiyogramını taramaktadır.

> **Haftanın vakası.** Test kümesindeki VC-2427 numaralı hasta, 2018 yılında miyokard enfarktüsü geçirmiş, ejeksiyon fraksiyonu yüzde 37 olan 80 yaşında bir erkek kalp yetersizliği hastasıdır. Kalp yetersizliğinin nedenini araştırmak için koroner anjiyografi yapılmıştır. Anjiyografi raporu proksimal LAD'de yüzde 80-90, sirkumfleks arterin orta kesiminde yüzde 60 ve RCA'nın orta kesiminde yüzde 80 darlık bildirmektedir; hastalıklı damar sayısı ikidir. Sentetik yamalarla eğitilen hibrit model bu hastanın iki anjiyogramını taradığında hangi darlıkları bulmakta, kaç yanlış alarm vermekte ve nereye bakmaktadır?

<p align="center"><img src="sekiller/w07_story.png" alt="Haftanın vakası kateter laboratuvarında" width="100%"></p>

*Ders sayfasının [haftanın projesi bölümündeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#weekly-project) 3B animasyonda vaka adım adım izlenmektedir.*

**Ne yapılacak?** Kateter laboratuvarının uygulamasını Python Notebook'taki proje promptuyla ya da 6, 7 ve 8. durakların kodlarıyla adım adım kurunuz ve çalıştırınız. Ardından [rapor şablonuyla](../sablonlar/Rapor_Sablonu.docx) yazacağınız bir ya da iki sayfalık bir raporda beş soruyu cevaplayınız: Üç ağın test AUC değerleri ve aralıkları nedir ve farklar bir ağı ötekinden iyi saymaya yetmekte midir? Seçilen eşiklerde yüzde 2 prevalansta bir alarmın doğru olma olasılığı nedir? Bütün anjiyogramlar tarandığında darlıkların ne kadarı bulunmakta ve anjiyogram başına kaç alarm penceresi çıkmaktadır; böyle bir harita bir kardiyoloğa yardımcı olur mu? Vision Transformer'ın ve hibrit modelin dikkati darlık içeren ve içermeyen yamalarda nasıl dağılmaktadır ve kaçırılan darlıklarla yanlış alarmlarda ağ nereye bakmaktadır? Hibrit model VC-2427 numaralı hastanın hangi darlıklarını bulmaktadır ve böyle bir aracın kateter laboratuvarında neler yapabileceğini ve yapamayacağını bir kalp ekibi için yarım sayfada nasıl anlatırsınız? Haftanın YZ kullanım günlüğünü de rapora ekleyiniz.

**Ne teslim edilecek?** Projenin kodunu ve çıktılarını içeren Python Notebook, rapor ve YZ kullanım günlüğü teslim edilecektir. ARCADE görüntülerini içeren şekillerde "ARCADE, Popov ve ark. 2024, CC0" notu yer almalıdır.

**Prompt ve kod.** Projenin promptu [PROMPTLAR.md](PROMPTLAR.md#haftan%C4%B1n-projesi-anjiyogramlarda-darl%C4%B1k-tespiti-ve-dikkat-haritalar%C4%B1) dosyasında, projenin tam kodu ise Python Notebook'un sonunda, açılıp görülebilen bir hücrede yer almaktadır. [Projeyi Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=project).

**Teslim.** Haftanın projesi, 8. haftanın oturumundan önce utkukose@sdu.edu.tr ya da utkukose@gmail.com adresine e-postayla gönderilmelidir. E-postaya «Ne teslim edilecek?» başlığında sayılan dosyalar ve etkileşimli labdan dışa aktarılan öğrenme günlüğü eklenmelidir. Haftalık projeler değerlendirmenin yüzde 40'ını oluşturmaktadır; değerlendirme ölçütleri izlencede yer almaktadır.

## Öğrenme çıktıları

Haftanın sonunda katılımcıların evrişimli bir ağın alıcı alanını katman katman hesaplayabilmeleri ve bu ağların bir görüntünün uzak bölgelerini birlikte görmekteki sınırını açıklayabilmeleri beklenmektedir. Dikkati sorgular, anahtarlar ve değerlerle anlatabilmeli, birkaç token için elle hesaplayabilmeli ve bir Vision Transformer'ın bir görüntüyü sınıf token'ı ve konumlarla birlikte bir yama dizisine nasıl dönüştürdüğünü gösterebilmelidirler. PyTorch ile küçük bir Vision Transformer kurabilmeli, Hugging Face Hub'dan hazır bir model yükleyebilmeli ve CIFAR-10 ile önceden eğitilen küçük bir ağı ekokardiyogramlara aktararak önceden eğitimin katkısını ölçebilmelidirler. Swin Transformer'ın dikkati kaydırılmış pencerelerde nasıl hesapladığını ve bir CNN omurgası ile bir Transformer başlığından oluşan hibrit modelin ikisini nasıl birleştirdiğini açıklayabilmelidirler. Koroner anjiyogramlardaki darlıklar için evrişimli bir ağı, bir Vision Transformer'ı ve hibrit bir modeli anjiyograma göre bootstrap aralıklarıyla karşılaştırabilmeli, sentetik ve gerçek görüntüler arasındaki alan kaymasını tanıyabilmeli ve bir eşiğin pozitif öngörü değerini prevalansa göre yorumlayabilmelidirler. Son olarak dikkat haritalarını sınırlarıyla birlikte okuyabilmeli ve bir YZ aracının yazdığı görüntü işlem hattını altı soruyla denetleyebilmelidirler.

## Oturumun eğitim akışı

Oturumun dört saati, konuların sırasını izleyen aşağıdaki plana göre işlenmektedir.

| Süre | Etkinlik |
|---|---|
| 0:00-0:10 | Sanal kliniğin bu haftaki aşaması kısaca tanıtılmaktadır. Python Notebook Google Colab'da açılmakta ve kurulum hücresi çalıştırılmaktadır. |
| 0:10-0:30 | Konu 1'de sanal kliniğin anjiyogramları, evrişimli bir ağın alıcı alanı ve global bağlam eksikliği anlatılmaktadır. Ardından 1. durak çalışılmaktadır. |
| 0:30-1:00 | Konu 2'de öz dikkat, sorgular, anahtarlar ve değerler, çok başlı dikkat ve Transformer bloğu anlatılmaktadır. Ardından etkileşimli labın A bölümü ve 2. durak çalışılmaktadır. |
| 1:00-1:25 | Konu 3'te yama gömme, sınıf token'ı, konumlar ve ViT-B/16 anlatılmaktadır. Ardından etkileşimli labın B bölümü ve 3. durak çalışılmaktadır. |
| 1:25-1:50 | Konu 4'te PyTorch ile küçük bir Vision Transformer kurulmakta ve Hugging Face Hub'dan hazır bir ViT-B/16 yüklenmektedir. Ardından 4. durak çalışılmaktadır. |
| 1:50-2:00 | Ara verilmektedir. |
| 2:00-2:25 | Konu 5'te CIFAR-10 ile önceden eğitilen küçük bir Vision Transformer'ın ekokardiyogramlara aktarıldığı mini proje ele alınmaktadır. Ardından 5. durak çalışılmaktadır. |
| 2:25-2:35 | Konu 6'da Swin Transformer'ın kaydırılmış pencere dikkati anlatılmaktadır. |
| 2:35-3:00 | Konu 7'de bir CNN omurgası ve bir Transformer başlığından oluşan hibrit mimari anlatılmakta, üç küçük ağ sentetik yamalarda karşılaştırılmaktadır. Ardından 6. durak çalışılmaktadır. |
| 3:00-3:30 | Konu 8'de ARCADE'in gerçek anjiyogramlarında darlık tespiti, alan kayması, eşik ve prevalans ile bütün bir anjiyogramın taranması anlatılmaktadır. Ardından etkileşimli labın C bölümü ve 7. durak çalışılmaktadır. |
| 3:30-3:45 | Konu 9'da dikkat haritaları, dikkat aktarımı ve sınırları anlatılmaktadır. Ardından etkileşimli labın D bölümü ve 8. durak çalışılmaktadır. |
| 3:45-3:55 | Konu 10'da bir YZ aracının yazdığı görüntü işlem hattının denetlenmesi ve haftanın makalesi ele alınmaktadır. Ardından etkileşimli labın E bölümü çalışılmaktadır. |
| 3:55-4:00 | Haftanın projesi olan anjiyogramlarda darlık tespiti ve dikkat haritaları tanıtılmaktadır. |

## Kendi verinizle

Python Notebook, haftanın yöntemlerinin kendi kateter laboratuvarınızın görüntüleriyle nasıl çalıştırılabileceğini anlatan bir bölümle sona ermektedir. Bölümde DICOM filmlerinden en iyi dolum karesinin seçilmesi, darlıkları iki girişimsel kardiyoloğun birbirinden bağımsız işaretlemesi, başka bir laboratuvarın kareleriyle yapılan bir test ve hem başlığı hem pikselleri temizlemesi gereken kimliksizleştirme ele alınmaktadır. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmeli, Colab'a, başka bir bulut hizmetine ya da bir YZ aracına yüklenmemelidir. [Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-07/NB07_vision_transformer.ipynb#scrollTo=own-data).

## İsteğe bağlı araştırma ödevi

PubMed'de, 2020 ya da sonrasında yayımlanmış ve kalp görüntülerinde (anjiyogram, ekokardiyogram, kardiyak manyetik rezonans ya da bilgisayarlı tomografi) bir Vision Transformer ya da evrişimi ve dikkati birleştiren hibrit bir model kullanmış bir çalışma bulunuz. Çalışmayı yarım sayfada özetleyiniz. Özette görüntülerin türü, sayısı ve merkezleri, görev ve referans, ağın önceden eğitilip eğitilmediği ve neyle eğitildiği, evrişimli bir ağla karşılaştırma, testin başka bir merkezde yapılıp yapılmadığı ve dikkat haritalarının nasıl kullanıldığı yer almalıdır. [Haftanın makalesindeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-07/ders.html#the-paper-of-the-week) üç soru özetinize yol gösterebilir. Bu ödev notlandırılmamaktadır.

## Gelecek hafta

**[Hafta 8: Çok modlu yapay zekâ ve veri füzyonu](../../tr/hafta-08/README.md)**

---

<div align="center">

**Prof. Dr. Utku Köse**

Profesör, Bilgisayar Mühendisliği Bölümü, Süleyman Demirel Üniversitesi, Isparta, Türkiye<br>
Kurucu Müdür, Yapay Zekâ Uygulama ve Araştırma Merkezi (YAZEM), Süleyman Demirel Üniversitesi<br>
Bilgisayar Bilimleri Anabilim Dalı Başkanı, Bilgisayar Mühendisliği Bölümü, Süleyman Demirel Üniversitesi<br>
Diğer kurumlar: University of North Dakota (ABD), Universidad Panamericana (Meksiko, Meksika), Vel Tech University (Chennai, Hindistan)<br>
IEEE Kıdemli Üyesi, ACM Profesyonel Üyesi

[ORCID 0000-0002-9652-6415](https://orcid.org/0000-0002-9652-6415) | [utkukose.com](https://www.utkukose.com) | [github.com/utkukose](https://github.com/utkukose)

[utkukose@sdu.edu.tr](mailto:utkukose@sdu.edu.tr) | [utku.kose@und.edu](mailto:utku.kose@und.edu) | [ukose@up.edu.mx](mailto:ukose@up.edu.mx) | [utkukose@gmail.com](mailto:utkukose@gmail.com)

*İlk sürüm: Kasım 2026. İçerik CC BY 4.0, kod MIT.*

</div>
