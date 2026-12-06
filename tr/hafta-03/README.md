<div align="center">

# Hafta 3: Derin öğrenme ve CNN temelleri

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği

*Sanal klinik, 3. aşama: Görüntüleme laboratuvarı*

[Eğitim ana sayfası](../../README.tr.md) · [İzlence](../../SYLLABUS.tr.md) · [Kurulum](../../SETUP.tr.md) · [English](../../en/week-03/README.md)

</div>

Haftaya doğrudan başlamak için **[haftanın ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html)**. Haftanın materyalleri, konuların sırası ve haftanın projesi aşağıda yer almaktadır.

## Hafta hakkında

Bu hafta kapsamında ilk olarak yapay sinir ağlarının en küçük yapı taşı olan nörona değinilmekte, ardından sinir ağ yapıları ele alınarak, sine kardiyak manyetik rezonans (MR) görüntülerini okuyabilen evrişimli sinir ağı (CNN) mimari yapısına kadar ilerleme gerçekleştirilmektedir. Uygulamalarda, herkese açık ACDC veri setindeki normal kalp, dilate kardiyomiyopati (DKMP) ve hipertrofik kardiyomiyopati (HKMP) gruplarından 90 hastanın incelemeleri kullanılmaktadır. Ağın kararları, uzman konturlarından yapılan ölçümlerle ve ACDC kurallarıyla karşılaştırılmaktadır. Her konu, Python Notebook'taki bir durakta Python ile adım adım ya da hazır bir prompt (istem) ile bir yapay zekâ (YZ) aracına yazdırılarak uygulanmaktadır. Haftanın projesinde sanal klinikte görüntüleme laboratuvarı kurulmaktadır.

Oturum 4 saat sürmektedir. Haftanın projesi için yaklaşık 3 saat ayrılmalıdır.

## Materyaller

| Materyal | Bağlantı | Ne işe yarar? |
|---|---|---|
| **Ders sayfası** | [Ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html) | Haftanın yedi konusunun anlatımını içermektedir. Konulardaki kutular etkileşimli labın ilgili bölümlerine, durak kutuları ise Python Notebook'taki uygulamalara yönlendirmektedir. |
| **Formül rehberi** | [Formül rehberini açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/formuller.html) | Ders sayfasındaki her formül daha ayrıntılı açıklanmaktadır: Formülün neyi hesapladığı, nasıl türetildiği ve kaynakları, formülü sayılarla adım adım çözen bir hesaplayıcıyla birlikte verilmektedir. Ders sayfasında her formülün altındaki düğmeyle ilgili bölüm açılmaktadır. |
| **Etkileşimli lab** | [Etkileşimli labı açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/lab.html) | Kod gerektirmeyen A-E bölümlerinden oluşmaktadır. Öz değerlendirme, yansıtma ve öğrenme günlüğü de labda yer almaktadır. |
| **Python Notebook** | [![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb)<br>[Jupyter Notebook için indiriniz (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.zip) | Python Notebook'ta haftanın üç durağındaki beş uygulama ve haftanın projesi yer almaktadır. Her uygulama Python temelleri, Prompt ile uygulama ve Hazır uygulama olmak üzere üç bölümden oluşmaktadır. Python Notebook, Google Colab'da kurulum gerektirmeden ya da [kurulum sayfasında](../../SETUP.tr.md) anlatıldığı gibi kendi bilgisayarınızda çalıştırılabilmektedir. |
| **Promptlar** | [PROMPTLAR.md](PROMPTLAR.md) | Python Notebook'taki bütün prompt metinlerini ve düzeltme promptunu içermektedir. GitHub'da her promptun yanında bir kopyalama düğmesi bulunmaktadır. |
| **PDF ders notu** | [Hafta03_Ders_Notlari.pdf](Hafta03_Ders_Notlari.pdf) | Ders sayfasının yazdırılabilir biçimidir. |

## Haftanın akışı

Her konu ders sayfasında okunmakta ve varsa konuya ait etkileşimli lab bölümü yapılmaktadır. Konuların uygulamaları Python Notebook'taki duraklarda yer almaktadır. Her durakta birkaç konunun uygulamaları sırasıyla bulunmaktadır ve ders sayfasında her durak, uygulamalarını içerdiği konulardan sonra gelmektedir. Her uygulama, ders sayfasının durak kutularında kendi rengindeki bir düğmeyle açılan üç bölümden oluşmaktadır. <img src="../../assets/readme/button_basics_tr.png" alt="1 · Python temelleri" height="32" align="absmiddle"> bölümünde uygulamada kullanılan Python yapıları küçük örneklerle öğrenilmektedir. <img src="../../assets/readme/button_prompt_tr.png" alt="2 · Prompt ile uygulama" height="32" align="absmiddle"> bölümünde uygulamanın kodu, hazırlanmış bir promptla bir YZ aracına yazdırılmaktadır. <img src="../../assets/readme/button_ready_tr.png" alt="3 · Hazır uygulama" height="32" align="absmiddle"> bölümünde ise uygulamanın kodunun tamamı adım adım verilmektedir. Her bölüm kendi verisini indirip okuyan bir hücreyle başladığı için tek başına çalıştırılabilmektedir. Aşağıdaki süreler, haftayı kendi başına çalışan bir katılımcı içindir.

| Adım | Ders sayfası | Etkileşimli lab | Python Notebook | Süre |
|---|---|---|---|---|
| 1 | [Konu 1: Sine kardiyak MR ve ACDC veri seti](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-1) |  |  | 20 dakika |
| 2 | [Konu 2: Yapay sinir ağları: Nöron, katman ve aktivasyon fonksiyonu](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-2) | [A bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/lab.html#part-a) | **[Durak 1: ACDC ölçümleri ve bir sinir ağı](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-1)**<br>1.1 [ACDC'den ölçümlere](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-1-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-1-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-1-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-1-1-app)<br>1.2 [Bir nöron ve küçük bir ağ](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-1-2): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-1-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-1-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-1-2-app) | 2 saat |
| 3 | [Konu 3: Görüntüler ve konvolüsyon işlemi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-3) | [B bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/lab.html#part-b) |  | 25 dakika |
| 4 | [Konu 4: Sine MR için bir evrişimli sinir ağı](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-4) | [C bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/lab.html#part-c) · [D bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/lab.html#part-d) | **[Durak 2: Sine MR görüntüleri ve bir evrişimli sinir ağı](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-2)**<br>2.1 [Görüntüler ve konvolüsyon işlemi](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-2-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-2-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-2-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-2-1-app)<br>2.2 [Sine MR için bir evrişimli sinir ağı](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-2-2): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-2-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-2-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-2-2-app) | 2 saat 10 dakika |
| 5 | [Konu 5: VGG16 ve ResNet50 mimarileri (kavramsal)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-5) |  |  | 15 dakika |
| 6 | [Konu 6: YZ aracının yazdığı eğitim kodunun denetlenmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-6) | [E bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/lab.html#part-e) |  | 25 dakika |
| 7 | [Konu 7: Mini proje: EchoNet-Dynamic veri setinden normal/anormal ekokardiyografi sınıflandırması](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#topic-7) |  | **[Durak 3: Mini proje: EchoNet-Dynamic (isteğe bağlı)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-3)**<br>3.1 [Mini proje: EchoNet-Dynamic ile normal ve anormal ekokardiyografi (isteğe bağlı)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-3-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-3-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-3-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=stop-3-1-app) | 20 dakika; isteğe bağlı 3. durak için 45 dakika daha |
| 8 | Öz değerlendirme, yansıtma ve öğrenme günlüğünün dışa aktarılması | [*Kendini sına* sekmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/lab.html#check) | | 20 dakika |
| | **Haftanın projesi dışında toplam** | | | **6 saat 15 dakika** |
| 9 | [Haftanın projesi](#haftan%C4%B1n-projesi-g%C3%B6r%C3%BCnt%C3%BCleme-laboratuvar%C4%B1) | | [Python Notebook'ta proje](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=project) · [Proje promptu](PROMPTLAR.md#haftan%C4%B1n-projesi-g%C3%B6r%C3%BCnt%C3%BCleme-laboratuvar%C4%B1) | yaklaşık 3 saat |

## Haftanın veri setleri

Haftada ACDC ve EchoNet-Dynamic olmak üzere iki veri seti ve Python Notebook'ta ACDC'den hazırlanan iki tablo kullanılmaktadır. Ders sayfasında her biri, ilk kullanıldığı yerde içeriğini gösteren tablolarla birlikte bir veri kutusunda tanıtılmaktadır; tablonun ilk sütunundaki adlar bu kutulara bağlantı vermektedir. ACDC ve EchoNet-Dynamic dosyaları depoda tutulmamaktadır.

| Veri seti | Türü ve boyutu | Kullanıldığı yer | Dosyalar | Lisans |
|---|---|---|---|---|
| [ACDC (Automated Cardiac Diagnosis Challenge)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#data-acdc) | Gerçek hastalar; üç gruptaki 90 hastanın sine MR incelemesi | Konu 1-4 (Durak 1 ve 2) ve haftanın projesi | [data/acdc/acdc_files.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/acdc/acdc_files.csv) | CC BY-NC-SA 4.0 |
| [90 hastanın ölçüm tablosu](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#data-measurements) | ACDC konturlarından hesaplanmıştır; 90 hasta, 9 sütun | Konu 2 (1.2 uygulaması) ve haftanın projesi | Python Notebook'ta hesaplanmaktadır | CC BY-NC-SA 4.0 |
| [Ağın veri seti (90 hastanın kesitleri)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#data-slices) | ACDC görüntülerinden hazırlanmıştır; 2 × 64 × 64 boyutunda 270 kesit | Konu 4 (2.2 uygulaması) ve haftanın projesi | Python Notebook'ta hazırlanmaktadır | CC BY-NC-SA 4.0 |
| [EchoNet-Dynamic](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#data-echonet) | Gerçek hastalar; 10.030 ekokardiyografi videosu | Konu 7, isteğe bağlı mini proje (Durak 3) | [Stanford AIMI'den kişisel kopya](https://aimi.stanford.edu/datasets/echonet-dynamic-cardiac-ultrasound) | Stanford AIMI araştırma kullanım sözleşmesi |

<table>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_b_bolumu_evrisim.png" alt="Etkileşimli lab, B bölümü: 3 × 3'lük bir filtre, ACDC'deki bir kısa eksen kesitinin üzerinde kaydırılmaktadır. Tabloda bir konumdaki çarpımlar, sağda ise oluşan öznitelik haritası görülmektedir." width="100%"></td><td width="50%"><img src="ekran-goruntuleri/defter_ogrenme_egrileri.png" alt="Python Notebook, 2. durak, 2.2 uygulaması, Hazır uygulama: Derste kurulan ağ için dört eğitim biçiminde elde edilen öğrenme eğrileri ve test doğrulukları görülmektedir." width="100%"></td></tr>
<tr><td>Etkileşimli lab, B bölümü: 3 × 3'lük bir filtre, ACDC'deki bir kısa eksen kesitinin üzerinde kaydırılmaktadır. Tabloda bir konumdaki çarpımlar, sağda ise oluşan öznitelik haritası görülmektedir.</td><td>Python Notebook, 2. durak, 2.2 uygulaması, Hazır uygulama: Derste kurulan ağ için dört eğitim biçiminde elde edilen öğrenme eğrileri ve test doğrulukları görülmektedir.</td></tr>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_c_bolumu_asiri_ogrenme.png" alt="Etkileşimli lab, C bölümü: Aşırı öğrenmeye karşı dört eğitim biçiminin öğrenme eğrileri ve çeyrek tur adımlarla döndürülen bir kesit görülmektedir." width="100%"></td><td width="50%"><img src="sekiller/w03_scene_mri3d.png" alt="Ders sayfası, 3B sahne: 134 numaralı hastanın görüntüleme laboratuvarındaki incelemesi görülmektedir. Sahnede ağın kullandığı kesitler ve en kalın duvarın bulunduğu kesit işaretlenmiştir." width="100%"></td></tr>
<tr><td>Etkileşimli lab, C bölümü: Aşırı öğrenmeye karşı dört eğitim biçiminin öğrenme eğrileri ve çeyrek tur adımlarla döndürülen bir kesit görülmektedir.</td><td>Ders sayfası, 3B sahne: 134 numaralı hastanın görüntüleme laboratuvarındaki incelemesi görülmektedir. Sahnede ağın kullandığı kesitler ve en kalın duvarın bulunduğu kesit işaretlenmiştir.</td></tr>
</table>

## Haftanın projesi: Görüntüleme laboratuvarı

Sanal klinikte 3. aşamada görüntüleme laboratuvarı açılmaktadır ve laboratuvara gelen her sine MR incelemesi için bir ön rapor hazırlanması gerekmektedir. Bu projede laboratuvar, haftanın iki yaklaşımını bir araya getiren tek bir uygulama olarak kurulmaktadır. Bu yaklaşımlardan ilki uzman konturlarından yapılan ölçümler ve ACDC kuralları, ikincisi ise görüntüleri sınıflandıran evrişimli ağdır. Uygulama, 30 test hastasının her biri için ölçümleri, kuralların kararını ve ağın kararını yan yana koymaktadır. İki karar birbirinden farklı olduğunda rapor, incelemeyi uzman değerlendirmesine yönlendirmektedir. Laboratuvardaki ekran, Python Notebook'taki küçük bir arayüzdür: Listeden bir hasta seçildiğinde ekranda kesitler, ağın olasılıkları ve rapor görüntülenmektedir.

> **Haftanın vakası.** ACDC test kümesindeki 134 numaralı hasta 185 cm boyunda, 104 kg ağırlığındadır ve HKMP grubunda yer almaktadır. Laboratuvar bu hasta için nasıl bir rapor yazmaktadır ve neden?

<p align="center"><img src="sekiller/w03_story.png" alt="Haftanın vakası görüntüleme laboratuvarında" width="100%"></p>

*Ders sayfasının [haftanın projesi bölümündeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#weekly-project) 3B animasyonda vaka adım adım izlenmektedir.*

**Ne yapılacak?** Görüntüleme laboratuvarı için geliştirilen uygulamayı Python Notebook'taki proje promptuyla ya da durakların kodlarıyla adım adım kurunuz ve çalıştırınız. Ardından [rapor şablonuyla](../sablonlar/Rapor_Sablonu.docx) yazacağınız bir ya da iki sayfalık bir raporda dört soruyu cevaplayınız: Kurallar ve ağ 30 hastanın kaçını doğru gruba ayırmaktadır ve hangi hastalarda hata yapmaktadır? İki kararın farklı olduğu hastalar hangileridir? Laboratuvarda 134 numaralı hasta için hazırlanan raporda ne yazmaktadır ve ağ bu hastada neden hata yapmaktadır? Laboratuvarda yapılabilecek hangi hata klinikte en çok önem taşırdı ve neden? Haftanın YZ kullanım günlüğünü de rapora ekleyiniz.

**Ne teslim edilecek?** Projenin kodunu ve çıktılarını içeren Python Notebook, rapor ve YZ kullanım günlüğü teslim edilecektir.

**Prompt ve kod.** Projenin promptu [PROMPTLAR.md](PROMPTLAR.md#haftan%C4%B1n-projesi-g%C3%B6r%C3%BCnt%C3%BCleme-laboratuvar%C4%B1) dosyasında, projenin tam kodu ise Python Notebook'un sonunda, açılıp görülebilen bir hücrede yer almaktadır. [Projeyi Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=project).

**Teslim.** Haftanın projesi, 4. haftanın oturumundan önce utkukose@sdu.edu.tr ya da utkukose@gmail.com adresine e-postayla gönderilmelidir. E-postaya «Ne teslim edilecek?» başlığında sayılan dosyalar ve etkileşimli labdan dışa aktarılan öğrenme günlüğü eklenmelidir. Haftalık projeler değerlendirmenin yüzde 40'ını oluşturmaktadır; değerlendirme ölçütleri izlencede yer almaktadır.

## Öğrenme çıktıları

Haftanın sonunda katılımcıların ACDC'deki uzman konturlarından sol ventrikül hacimlerini, ejeksiyon fraksiyonunu ve en kalın duvarı hesaplayabilmeleri ve ACDC kurallarını bu ölçümlere uygulayabilmeleri beklenmektedir. Bir nöronun, bir katmanın ve bir ağın çıktılarını nasıl hesapladığını tıbbi bir analojiyle, bir ağın kayıp, gradyanlar ve ağırlık güncellemeleriyle nasıl eğitildiğini ise sayılarla açıklayabilmelidirler. Bir sine MR kesitini sayı dizisi olarak ele alabilmeli, konvolüsyon ve pooling işlemlerini izleyebilmeli ve dropout ile batch normalization içeren küçük bir evrişimli ağı hastalara göre ayrılmış kümelerle eğitebilmelidirler. Bu ağı VGG16 ve ResNet50 mimarileriyle karşılaştırabilmeli, öğrenme eğrilerinde aşırı öğrenmeyi tanıyıp önleyebilmeli, anatomiyi koruyan veri artırma yöntemlerini seçebilmeli ve sonucu karışıklık matrisi, kesinlik, duyarlılık ve F1 skoruyla yorumlayabilmelidirler. Son olarak bir YZ aracının yazdığı eğitim kodunu denetleyebilmeli ve EchoNet-Dynamic gibi kayıt gerektiren bir veri setini kullanım koşullarına uygun biçimde elde edebilmelidirler.

## Oturumun eğitim akışı

Dört saatlik oturum, konuların sırasını izleyen aşağıdaki plana göre yürütülmektedir.

| Süre | Etkinlik |
|---|---|
| 0:00-0:10 | Sanal klinikte bu haftaki aşama kısaca tanıtılmaktadır. Python Notebook Google Colab'da açılmakta ve kurulum hücresi çalıştırılmaktadır. |
| 0:10-0:30 | Konu 1'de sine kardiyak MR ve ACDC veri seti anlatılmaktadır. |
| 0:30-1:20 | Konu 2'de nöron, katman, aktivasyon fonksiyonu, öğrenme ve Keras Sequential API anlatılmaktadır. Ardından etkileşimli labın A bölümü ve Python Notebook'taki 1. durağın iki uygulaması çalışılmaktadır. |
| 1:20-1:45 | Konu 3'te sayı dizisi olarak görüntüler, konvolüsyon işlemi ve pooling anlatılmaktadır. Ardından etkileşimli labın B bölümü çalışılmaktadır. |
| 1:45-1:55 | Ara verilmektedir. |
| 1:55-3:05 | Konu 4'te dropout ve batch normalization, derste kurulan ağ, eğitim, aşırı öğrenme, veri artırma, karışıklık matrisi ve F1 skoru anlatılmaktadır. Ardından etkileşimli labın C ve D bölümleri ve Python Notebook'taki 2. durağın iki uygulaması çalışılmaktadır. |
| 3:05-3:20 | Konu 5'te VGG16 ve ResNet50 mimarileri anlatılmaktadır. |
| 3:20-3:40 | Konu 6'da bir YZ aracının yazdığı eğitim kodunun denetlenmesi anlatılmaktadır. Ardından etkileşimli labın E bölümü çalışılmaktadır. |
| 3:40-3:50 | Konu 7'de EchoNet-Dynamic ile mini proje ve haftanın makalesi ele alınmaktadır. 3. durak, kişisel kaydı olan katılımcılar için isteğe bağlıdır; eğitmen bu durağı ortak ekranda çalıştırmaktadır. |
| 3:50-4:00 | Haftanın projesi olan görüntüleme laboratuvarı tanıtılmaktadır. |

## Kendi verinizle

Python Notebook, haftanın uygulamalarının kendi kurumunuzdaki sine MR incelemeleriyle nasıl çalıştırılabileceğini anlatan bir bölümle sona ermektedir. Bölümde incelemelerin NIfTI biçimine dönüştürülmesi, konturların çizilmesi ve dosyaların okunması ele alınmaktadır. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmeli, Colab'a, başka bir bulut hizmetine ya da bir YZ aracına yüklenmemelidir. [Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-03/NB03_derin_ogrenme_ve_evrisimli_aglar.ipynb#scrollTo=own-data).

## İsteğe bağlı araştırma ödevi

PubMed'de, 2020 ya da sonrasında yayımlanmış ve ekokardiyogramlar ya da kardiyak MR görüntüleri üzerinde bir hastalığı saptamak için derin öğrenme modeli eğiten bir çalışma bulunuz. Çalışmayı yarım sayfada özetleyiniz; özette görüntülerin türü ve kaç hastaya ait olduğu, etiketler ve etiketleri kimin belirlediği, kullanılan ağ, her sınıf için bildirilen ölçütler ve model başka bir hastanedeki hastalarda sınandıysa bunun nasıl yapıldığı yer almalıdır. [Haftanın makalesindeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-03/ders.html#paper-of-the-week) üç soru özetinize yol gösterebilir. Bu ödev notlandırılmamaktadır.

## Gelecek hafta

**[Hafta 4: Transfer learning: Hazır gücü kardiyolojiye uyarla](../../tr/hafta-04/README.md)**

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
