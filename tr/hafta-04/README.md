<div align="center">

# Hafta 4: Transfer learning: Hazır gücü kardiyolojiye uyarla

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği

*Sanal klinik, 4. aşama: Otomatik ejeksiyon fraksiyonu*

[Eğitim ana sayfası](../../README.tr.md) · [İzlence](../../SYLLABUS.tr.md) · [Kurulum](../../SETUP.tr.md) · [English](../../en/week-04/README.md)

</div>

Haftaya doğrudan başlamak için **[haftanın ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html)**. Haftanın materyalleri, konuların sırası ve haftanın projesi aşağıda yer almaktadır.

## Hafta hakkında

Bu haftada fotoğraflarla eğitilmiş ağlar kardiyolojiye uyarlanmaktadır. ImageNet ile eğitilmiş EfficientNet-B0 ve DenseNet-121 ağlarıyla, herkese açık ACDC veri setindeki sine manyetik rezonans (MR) kesitlerinden önce dondurulmuş ağırlıklarla, ardından ince ayarla öznitelikler elde edilmektedir. Birkaç çekiliş üzerinden çizilen öğrenme eğrileri, her yaklaşımın az sayıda etiketli hastayla ne kadar başarılı olduğunu göstermektedir. Haftanın ikinci bölümünde bir U-Net ile herkese açık CAMUS veri setindeki apikal ekokardiyogramlarda sol ventrikülün sınırları çizilmekte, biplan disk yöntemiyle bu sınırlardan ejeksiyon fraksiyonu (EF) hesaplanmakta ve Bland-Altman analiziyle otomatik ölçüm uzmanın ölçümüyle karşılaştırılmaktadır. Her konu, Python Notebook'taki bir durakta Python ile adım adım ya da hazır bir prompt (istem) ile bir yapay zekâ (YZ) aracına yazdırılarak uygulanmaktadır. Haftanın projesinde sanal klinikteki ekokardiyografi laboratuvarında EF otomatik olarak ölçülmektedir.

Oturum 4 saat sürmektedir. Haftanın projesi için yaklaşık 3 saat ayrılmalıdır.

## Materyaller

| Materyal | Bağlantı | Ne işe yarar? |
|---|---|---|
| **Ders sayfası** | [Ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html) | Haftanın on konusunun anlatımını içermektedir. Konulardaki kutular etkileşimli labın ilgili bölümlerine, durak kutuları ise Python Notebook'taki uygulamalara yönlendirmektedir. |
| **Formül rehberi** | [Formül rehberini açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/formuller.html) | Ders sayfasındaki her formül daha ayrıntılı açıklanmaktadır: Formülün neyi hesapladığı, nasıl türetildiği ve kaynakları, formülü sayılarla adım adım çözen bir hesaplayıcıyla birlikte verilmektedir. Ders sayfasında her formülün altındaki düğmeyle ilgili bölüm açılmaktadır. |
| **Etkileşimli lab** | [Etkileşimli labı açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/lab.html) | Kod gerektirmeyen A-E bölümlerinden oluşmaktadır. Öz değerlendirme, yansıtma ve öğrenme günlüğü de labda yer almaktadır. |
| **Python Notebook** | [![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb)<br>[Jupyter Notebook için indiriniz (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/tr/hafta-04/NB04_transfer_ogrenme.zip) | Python Notebook'ta haftanın üç durağındaki yedi uygulama ve haftanın projesi yer almaktadır. Her uygulama Python temelleri, Prompt ile uygulama ve Hazır uygulama olmak üzere üç bölümden oluşmaktadır. Python Notebook, Google Colab'da kurulum gerektirmeden ya da [kurulum sayfasında](../../SETUP.tr.md) anlatıldığı gibi kendi bilgisayarınızda çalıştırılabilmektedir. |
| **Promptlar** | [PROMPTLAR.md](PROMPTLAR.md) | Python Notebook'taki bütün prompt metinlerini ve düzeltme promptunu içermektedir. GitHub'da her promptun yanında bir kopyalama düğmesi bulunmaktadır. |
| **PDF ders notu** | [Hafta04_Ders_Notlari.pdf](Hafta04_Ders_Notlari.pdf) | Ders sayfasının yazdırılabilir biçimidir. |

## Haftanın akışı

Her konu ders sayfasında okunmakta ve varsa konuya ait etkileşimli lab bölümü yapılmaktadır. Konuların uygulamaları Python Notebook'taki duraklarda yer almaktadır. Her durakta birkaç konunun uygulamaları sırasıyla bulunmaktadır ve ders sayfasında her durak, uygulamalarını içerdiği konulardan sonra gelmektedir. Her uygulama, ders sayfasının durak kutularında kendi rengindeki bir düğmeyle açılan üç bölümden oluşmaktadır. <img src="../../assets/readme/button_basics_tr.png" alt="1 · Python temelleri" height="32" align="absmiddle"> bölümünde uygulamada kullanılan Python yapıları küçük örneklerle öğrenilmektedir. <img src="../../assets/readme/button_prompt_tr.png" alt="2 · Prompt ile uygulama" height="32" align="absmiddle"> bölümünde uygulamanın kodu, hazırlanmış bir promptla bir YZ aracına yazdırılmaktadır. <img src="../../assets/readme/button_ready_tr.png" alt="3 · Hazır uygulama" height="32" align="absmiddle"> bölümünde ise uygulamanın kodunun tamamı adım adım verilmektedir. Her bölüm kendi verisini indirip okuyan bir hücreyle başladığı için tek başına çalıştırılabilmektedir. Aşağıdaki süreler, haftayı kendi başına çalışan bir katılımcı içindir.

| Adım | Ders sayfası | Etkileşimli lab | Python Notebook | Süre |
|---|---|---|---|---|
| 1 | [Konu 1: ImageNet üzerinde önceden eğitilmiş modeller (EfficientNet, DenseNet)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-1) |  |  | 20 dakika |
| 2 | [Konu 2: Öznitelik çıkarımı mı, ince ayar mı: Ne zaman?](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-2) |  |  | 15 dakika |
| 3 | [Konu 3: Kardiyak hedefler için son katmanların değiştirilmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-3) |  | **[Durak 1: Önceden eğitilmiş bir ağ ve yeni bir son katman](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-1)**<br>1.1 [ImageNet'ten EfficientNet-B0 ve DenseNet-121](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-1-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-1-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-1-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-1-1-app)<br>1.2 [ACDC için dondurulmuş öznitelikler ve yeni bir son katman](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-1-2): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-1-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-1-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-1-2-app) | 1 saat 10 dakika |
| 4 | [Konu 4: Az veriyle yüksek performansa ulaşmanın yolları](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-4) | [A bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/lab.html#part-a) |  | 25 dakika |
| 5 | [Konu 5: Mini proje: EfficientNet-B0 ile az sayıda etiketli görüntüden kardiyomiyopati sınıflandırması](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-5) |  | **[Durak 2: Az sayıda etiketli hastayla öğrenme](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-2)**<br>2.1 [Az hasta: Dondurulmuş özniteliklere karşı ince ayar](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-2-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-2-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-2-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-2-1-app)<br>2.2 [Mini proje: CAMUS ekokardiyogramlarında düşük EF](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-2-2): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-2-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-2-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-2-2-app) | 1 saat 15 dakika |
| 6 | [Konu 6: U-Net mimarisi: Kardiyak segmentasyon](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-6) |  |  | 15 dakika |
| 7 | [Konu 7: Piksel düzeyinde segmentasyon eğitimi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-7) | [B bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/lab.html#part-b) |  | 25 dakika |
| 8 | [Konu 8: Sol ventrikül EF'sinin otomatik ölçümü (Simpson)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-8) | [C bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/lab.html#part-c) |  | 30 dakika |
| 9 | [Konu 9: Klinik doğrulama metodolojisi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-9) | [D bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/lab.html#part-d) | **[Durak 3: U-Net, otomatik EF ve klinik doğrulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3)**<br>3.1 [CAMUS ekokardiyogramları için bir U-Net](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-1-app)<br>3.2 [Biplan disk yöntemiyle EF](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-2): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-2-app)<br>3.3 [Uzmanla uyum: Bland-Altman](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-3): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-3-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-3-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=stop-3-3-app) | 1 saat 40 dakika |
| 10 | [Konu 10: YZ aracının yazdığı ölçüm kodunun denetlenmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#topic-10) | [E bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/lab.html#part-e) |  | 25 dakika |
| 11 | Öz değerlendirme, yansıtma ve öğrenme günlüğünün dışa aktarılması | [*Kendini sına* sekmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/lab.html#check) | | 20 dakika |
| | **Haftanın projesi dışında toplam** | | | **7 saat** |
| 12 | [Haftanın projesi](#haftan%C4%B1n-projesi-otomatik-ejeksiyon-fraksiyonu) | | [Python Notebook'ta proje](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=project) · [Proje promptu](PROMPTLAR.md#haftan%C4%B1n-projesi-otomatik-ejeksiyon-fraksiyonu) | yaklaşık 3 saat |

## Haftanın veri setleri

Haftada iki veri seti kullanılmaktadır. Ders sayfasında her veri seti, ilk kullanıldığı yerde içeriğini gösteren tablolarla birlikte bir veri kutusunda tanıtılmaktadır; tablonun ilk sütunundaki adlar bu kutulara bağlantı vermektedir. İki veri setindeki dosyalar da depoda tutulmamaktadır: Python Notebook'ta bu dosyalar, depodaki dosya listeleriyle indirilmektedir.

| Veri seti | Türü ve boyutu | Kullanıldığı yer | Dosyalar | Lisans |
|---|---|---|---|---|
| [ACDC (Automated Cardiac Diagnosis Challenge)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#data-acdc) | Gerçek hastalar; üç gruptaki 90 hastanın sine MR incelemesi (3. haftadan) | Konu 1-4 (1. durak ve 2.1 uygulaması) | [data/acdc/acdc_files.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/acdc/acdc_files.csv) | CC BY-NC-SA 4.0 |
| [CAMUS (Cardiac Acquisitions for Multi-structure Ultrasound Segmentation)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#data-camus) | Gerçek hastalar; 500 hastadan 300'ünün apikal 2CH ve 4CH ekokardiyogramları | Konu 5-10 (2.2 uygulaması ve 3. durak) ve haftanın projesi | [data/camus/camus_files.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/camus/camus_files.csv) | CC BY-NC-SA 4.0 |

<table>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_c_bolumu_diskler.png" alt="Etkileşimli lab, C bölümü: Tabloda CAMUS'taki 201 numaralı hastanın diyastol sonundaki 20 diski yer almaktadır. Alttaki adımlarda diskler toplanarak EDV, ESV ve EF hesaplanmakta, 8. diskin hesabı da gösterilmektedir." width="100%"></td><td width="50%"><img src="ekran-goruntuleri/defter_bland_altman.png" alt="Python Notebook, 3. durak, 3.3 uygulaması, Hazır uygulama: Bland-Altman grafiklerinde U-Net'in EF, EDV ve ESV değerleri, CAMUS veri setindeki 50 test hastasında uzmanın değerleriyle karşılaştırılmaktadır." width="100%"></td></tr>
<tr><td>Etkileşimli lab, C bölümü: Tabloda CAMUS'taki 201 numaralı hastanın diyastol sonundaki 20 diski yer almaktadır. Alttaki adımlarda diskler toplanarak EDV, ESV ve EF hesaplanmakta, 8. diskin hesabı da gösterilmektedir.</td><td>Python Notebook, 3. durak, 3.3 uygulaması, Hazır uygulama: Bland-Altman grafiklerinde U-Net'in EF, EDV ve ESV değerleri, CAMUS veri setindeki 50 test hastasında uzmanın değerleriyle karşılaştırılmaktadır.</td></tr>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_b_bolumu_dice.png" alt="Etkileşimli lab, B bölümü: Uzman sınırının üç piksel kaydırılmış bir kopyası, 201 numaralı hastanın 4CH karesinin üzerinde görülmektedir. Sağdaki adımlarda pikseller sayılmakta ve Dice katsayısı hesaplanmaktadır." width="100%"></td><td width="50%"><img src="sekiller/w04_scene.png" alt="Ders sayfası, 3B sahne: 201 numaralı hastanın sol ventrikülü, uzmanın çizdiği sınırlardan oluşturulan 20 disk olarak görülmektedir; 8. disk seçilmiştir ve çapları ile hacmi panelde yer almaktadır." width="100%"></td></tr>
<tr><td>Etkileşimli lab, B bölümü: Uzman sınırının üç piksel kaydırılmış bir kopyası, 201 numaralı hastanın 4CH karesinin üzerinde görülmektedir. Sağdaki adımlarda pikseller sayılmakta ve Dice katsayısı hesaplanmaktadır.</td><td>Ders sayfası, 3B sahne: 201 numaralı hastanın sol ventrikülü, uzmanın çizdiği sınırlardan oluşturulan 20 disk olarak görülmektedir; 8. disk seçilmiştir ve çapları ile hacmi panelde yer almaktadır.</td></tr>
</table>

## Haftanın projesi: Otomatik ejeksiyon fraksiyonu

Sanal klinikte 4. aşamada ekokardiyografi laboratuvarında ejeksiyon fraksiyonu otomatik olarak ölçülmektedir. Bu projede ölçüm, haftanın ikinci bölümündeki konuları bir araya getiren tek bir uygulama olarak kurulmaktadır. Uygulamada U-Net ile her hastanın dört karesinde SV boşluğunun, miyokardın ve sol atriyumun sınırları çizilmekte, biplan disk yöntemiyle bu sınırlardan EDV, ESV ve EF değerleri hesaplanmakta, Bland-Altman analiziyle de sonuçlar CAMUS veri setindeki 50 test hastasında uzmanın çizdiği sınırlardan elde edilen değerlerle karşılaştırılmaktadır. Laboratuvardaki ekran Python Notebook'taki küçük bir arayüzdür: Listeden bir test hastası seçildiğinde ekranda iki sınırla birlikte dört kare, hacimler, EF ve EF'nin aralığı görüntülenmektedir.

> **Haftanın vakası.** CAMUS test kümesindeki 201 numaralı hasta 56 yaşında bir kadındır ve iki görüntüsünün kalitesi de iyidir. Uzmanın çizdiği sınırlardan elde edilen EF'si yüzde 42,1'dir. Laboratuvar bu hasta için EF'nin hangi aralığını bildirmelidir ve otomatik ölçüme ne kadar güvenilebilir?

<p align="center"><img src="sekiller/w04_story.png" alt="Haftanın vakası ekokardiyografi laboratuvarında" width="100%"></p>

*Ders sayfasının [haftanın projesi bölümündeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#weekly-project) 3B animasyonda vaka adım adım izlenmektedir.*

**Ne yapılacak?** Ekokardiyografi laboratuvarı için geliştirilen uygulamayı Python Notebook'taki proje promptuyla ya da 3. durağın kodlarıyla adım adım kurunuz ve çalıştırınız. Ardından [rapor şablonuyla](../sablonlar/Rapor_Sablonu.docx) yazacağınız bir ya da iki sayfalık bir raporda dört soruyu cevaplayınız: U-Net SV boşluğunun sınırlarını görüntü türüne, faza ve görüntü kalitesine göre ne kadar iyi çizmektedir? Ağın EF, EDV ve ESV değerleri uzmanınkilerle ne kadar uyuşmaktadır ve bu uyum sınırlarını kendi laboratuvarınızda kabul eder misiniz? Kaç hastanın EF aralığı değişmektedir ve laboratuvar 201 numaralı hasta için ne bildirmelidir? EF farkı en büyük üç hastanın sınırları neyi göstermektedir ve ölçümün kullanıma alınmasından önce dış doğrulamasını nasıl planlarsınız? Haftanın YZ kullanım günlüğünü de rapora ekleyiniz.

**Ne teslim edilecek?** Projenin kodunu ve çıktılarını içeren Python Notebook, rapor ve YZ kullanım günlüğü teslim edilecektir. CAMUS görüntülerini içeren şekillerde, verinin kullanım koşullarının gerektirdiği gibi "CAMUS, CC BY-NC-SA 4.0" ibaresi yer almalı ve şekiller yalnızca ticari olmayan amaçlarla kullanılmalıdır.

**Prompt ve kod.** Projenin promptu [PROMPTLAR.md](PROMPTLAR.md#haftan%C4%B1n-projesi-otomatik-ejeksiyon-fraksiyonu) dosyasında, projenin tam kodu ise Python Notebook'un sonunda, açılıp görülebilen bir hücrede yer almaktadır. [Projeyi Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=project).

**Teslim.** Haftanın projesi, 5. haftanın oturumundan önce utkukose@sdu.edu.tr ya da utkukose@gmail.com adresine e-postayla gönderilmelidir. E-postaya «Ne teslim edilecek?» başlığında sayılan dosyalar ve etkileşimli labdan dışa aktarılan öğrenme günlüğü eklenmelidir. Haftalık projeler değerlendirmenin yüzde 40'ını oluşturmaktadır; değerlendirme ölçütleri izlencede yer almaktadır.

## Öğrenme çıktıları

Haftanın sonunda katılımcıların ImageNet'ten transfer learning'i açıklayabilmeleri ve EfficientNet-B0 ile DenseNet-121'i bileşik ölçekleme ve yoğun bloklar üzerinden karşılaştırabilmeleri beklenmektedir. Önceden eğitilmiş bir ağı dondurulmuş bir öznitelik çıkarıcı olarak kullanabilmeli, son katmanını kardiyak bir görev için değiştirebilmeli ve ağın ince ayarını yapabilmeli, her yaklaşımın az sayıda etiketli hastayla ne kadar başarılı olduğunu da birkaç çekiliş üzerinden çizilen öğrenme eğrileriyle değerlendirebilmelidirler. CAMUS ekokardiyogramlarında çapraz entropi ve Dice kaybıyla bir U-Net eğitebilmeli ve ağın çizdiği sınırları görüntü türüne, faza ve görüntü kalitesine göre Dice katsayısıyla değerlendirebilmelidirler. EDV, ESV ve EF değerlerini kullanılan disk kalınlığı kuralını belirterek biplan disk yöntemiyle hesaplayabilmeli ve otomatik bir ölçümün uzmanın ölçümüyle uyumunu Bland-Altman analizi ve EF aralıklarıyla değerlendirebilmelidirler. Son olarak otomatik bir ölçümün dış doğrulamasını planlayabilmeli ve bir YZ aracının yazdığı ölçüm kodunu denetleyebilmelidirler.

## Oturumun eğitim akışı

Dört saatlik oturum, konuların sırasını izleyen aşağıdaki plana göre yürütülmektedir.

| Süre | Etkinlik |
|---|---|
| 0:00-0:10 | Sanal klinikte bu haftaki aşama kısaca tanıtılmaktadır. Python Notebook Google Colab'da açılmakta ve kurulum hücresi çalıştırılmaktadır. |
| 0:10-0:25 | Konu 1'de ImageNet ile EfficientNet-B0 ve DenseNet-121 mimarileri anlatılmaktadır. |
| 0:25-0:40 | Konu 2'de öznitelik çıkarımı ve ince ayar ile her birinin uygun olduğu durumlar anlatılmaktadır. |
| 0:40-1:15 | Konu 3'te kardiyak hedefler için son katmanların değiştirilmesi ve ImageNet normalleştirmesi anlatılmaktadır. Ardından Python Notebook'taki 1. durağın iki uygulaması çalışılmaktadır. |
| 1:15-1:35 | Konu 4'te az veriyle yüksek performansa ulaşmanın yolları anlatılmaktadır. Ardından etkileşimli labın A bölümü çalışılmaktadır. |
| 1:35-2:05 | Konu 5'te CAMUS ekokardiyogramlarıyla yapılan mini proje ele alınmaktadır. Ardından Python Notebook'taki 2. durağın iki uygulaması çalışılmaktadır. |
| 2:05-2:15 | Ara verilmektedir. |
| 2:15-2:30 | Konu 6'da kardiyak segmentasyon için U-Net mimarisi anlatılmaktadır. |
| 2:30-2:45 | Konu 7'de çapraz entropi ve Dice kaybıyla piksel düzeyinde segmentasyon eğitimi anlatılmaktadır. Ardından etkileşimli labın B bölümü çalışılmaktadır. |
| 2:45-3:00 | Konu 8'de biplan disk yöntemiyle EF'nin otomatik ölçümü, 201 numaralı hastanın sol ventrikülünü gösteren 3B sahneyle birlikte anlatılmaktadır. Ardından etkileşimli labın C bölümü çalışılmaktadır. |
| 3:00-3:40 | Konu 9'da Bland-Altman analizi ve klinik doğrulamanın planlanması anlatılmaktadır. Ardından etkileşimli labın D bölümü ve Python Notebook'taki 3. durağın üç uygulaması çalışılmaktadır. |
| 3:40-3:50 | Konu 10'da bir YZ aracının yazdığı ölçüm kodunun denetlenmesi ve haftanın makalesi ele alınmaktadır. Ardından etkileşimli labın E bölümü çalışılmaktadır. |
| 3:50-4:00 | Haftanın projesi olan ekokardiyografi laboratuvarındaki otomatik ejeksiyon fraksiyonu ölçümü tanıtılmaktadır. |

## Kendi verinizle

Python Notebook, haftanın ölçümünün kendi kurumunuzdaki ekokardiyogramlarla nasıl çalıştırılabileceğini anlatan bir bölümle sona ermektedir. Bölümde apikal görüntülerin DICOM dosyaları olarak dışa aktarılması, pydicom ile okunması, sınırlar ve piksel boyutları ele alınmaktadır. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmeli, Colab'a, başka bir bulut hizmetine ya da bir YZ aracına yüklenmemelidir. [Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-04/NB04_transfer_ogrenme.ipynb#scrollTo=own-data).

## İsteğe bağlı araştırma ödevi

PubMed'de, 2020 ya da sonrasında yayımlanmış ve ejeksiyon fraksiyonunu ekokardiyogramlardan derin öğrenmeyle otomatik olarak ölçüp uzmanlarla karşılaştıran bir çalışma bulunuz. Çalışmayı yarım sayfada özetleyiniz; özette hastalar ve cihazlar, referans ölçüm ve bu ölçümü kimin yaptığı, ağ, ortalama fark ve uyum sınırları ile modelin başka bir hastanedeki hastalarda sınanıp sınanmadığı yer almalıdır. [Haftanın makalesindeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-04/ders.html#the-paper-of-the-week) üç soru özetinize yol gösterebilir. Bu ödev notlandırılmamaktadır.

## Gelecek hafta

**[Hafta 5: Zaman serisi analizi ve EKG yapay zekâsı](../../tr/hafta-05/README.md)**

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
