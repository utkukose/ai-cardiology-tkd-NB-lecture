<div align="center">

# Hafta 1: Python ve kardiyoloji veri temelleri

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği

*Sanal klinik, 1. aşama: Hasta kaydı ve EKG laboratuvarı*

[Eğitim ana sayfası](../../README.tr.md) · [İzlence](../../SYLLABUS.tr.md) · [Kurulum](../../SETUP.tr.md) · [English](../../en/week-01/README.md)

</div>

Haftaya doğrudan başlamak için **[haftanın ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html)**. Haftanın materyalleri, konuların sırası ve haftanın projesi aşağıda yer almaktadır.

## Hafta hakkında

Bu haftada eğitime ve Python'a ilk adım atılmakta ve bir elektrokardiyogramı (EKG) otomatik olarak ölçen bir program yazılmaktadır. İlk konularda 500 sentetik hastadan oluşan sanal kardiyoloji kliniğindeki hasta kaydı ve UCI Heart Disease koleksiyonundaki Cleveland verisi olmak üzere iki tabloyla çalışılmaktadır. Sonraki konularda EKG bir veri olarak ele alınmaktadır: Önce sanal klinikteki sentetik EKG'ler, ardından PhysioNet'teki gerçek kayıtlar okunmakta, R tepeleri bulunmakta, kalp hızı değişkenliği hesaplanmakta, 12 derivasyon çizilmekte ve aralıklar NeuroKit2 ile ölçülmektedir. Her konu, Python Notebook'taki bir durakta Python ile adım adım ya da hazır bir prompt (istem) ile bir yapay zekâ (YZ) aracına yazdırılarak uygulanmaktadır. Haftanın projesinde sanal klinikteki hasta kaydı ve EKG laboratuvarı açılmaktadır.

Oturum 4 saat sürmektedir. Haftanın projesi için yaklaşık 3 saat ayrılmalıdır.

## Materyaller

| Materyal | Bağlantı | Ne işe yarar? |
|---|---|---|
| **Ders sayfası** | [Ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html) | Haftanın sekiz konusunun anlatımını içermektedir. Konulardaki kutular etkileşimli labın ilgili bölümlerine, durak kutuları ise Python Notebook'taki uygulamalara yönlendirmektedir. |
| **Formül rehberi** | [Formül rehberini açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/formuller.html) | Ders sayfasındaki her formül daha ayrıntılı açıklanmaktadır: Formülün neyi hesapladığı, nasıl türetildiği ve kaynakları, formülü sayılarla adım adım çözen bir hesaplayıcıyla birlikte verilmektedir. Ders sayfasında her formülün altındaki düğmeyle ilgili bölüm açılmaktadır. |
| **Etkileşimli lab** | [Etkileşimli labı açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/lab.html) | Kod gerektirmeyen A-E bölümlerinden oluşmaktadır. Öz değerlendirme, yansıtma ve öğrenme günlüğü de labda yer almaktadır. |
| **Python Notebook** | [![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb)<br>[Jupyter Notebook için indiriniz (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.zip) | Python Notebook'ta haftanın üç durağındaki altı uygulama ve haftanın projesi yer almaktadır. Her uygulama Python temelleri, Prompt ile uygulama ve Hazır uygulama olmak üzere üç bölümden oluşmaktadır. Python Notebook, Google Colab'da kurulum gerektirmeden ya da [kurulum sayfasında](../../SETUP.tr.md) anlatıldığı gibi kendi bilgisayarınızda çalıştırılabilmektedir. |
| **Promptlar** | [PROMPTLAR.md](PROMPTLAR.md) | Python Notebook'taki bütün prompt metinlerini ve düzeltme promptunu içermektedir. GitHub'da her promptun yanında bir kopyalama düğmesi bulunmaktadır. |
| **PDF ders notu** | [Hafta01_Ders_Notlari.pdf](Hafta01_Ders_Notlari.pdf) | Ders sayfasının yazdırılabilir biçimidir. |

## Haftanın akışı

Her konu ders sayfasında okunmakta ve varsa konuya ait etkileşimli lab bölümü yapılmaktadır. Konuların uygulamaları Python Notebook'taki duraklarda yer almaktadır. Her durakta birkaç konunun uygulamaları sırasıyla bulunmaktadır ve ders sayfasında her durak, uygulamalarını içerdiği konulardan sonra gelmektedir. Her uygulama, ders sayfasının durak kutularında kendi rengindeki bir düğmeyle açılan üç bölümden oluşmaktadır. <img src="../../assets/readme/button_basics_tr.png" alt="1 · Python temelleri" height="32" align="absmiddle"> bölümünde uygulamada kullanılan Python yapıları küçük örneklerle öğrenilmektedir. <img src="../../assets/readme/button_prompt_tr.png" alt="2 · Prompt ile uygulama" height="32" align="absmiddle"> bölümünde uygulamanın kodu, hazırlanmış bir promptla bir YZ aracına yazdırılmaktadır. <img src="../../assets/readme/button_ready_tr.png" alt="3 · Hazır uygulama" height="32" align="absmiddle"> bölümünde ise uygulamanın kodunun tamamı adım adım verilmektedir. Her bölüm kendi verisini indirip okuyan bir hücreyle başladığı için tek başına çalıştırılabilmektedir. Aşağıdaki süreler, haftayı kendi başına çalışan bir katılımcı içindir.

| Adım | Ders sayfası | Etkileşimli lab | Python Notebook | Süre |
|---|---|---|---|---|
| 1 | [Konu 1: Anaconda, Jupyter Notebook ve Python'a ilk adımlar](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#topic-1) |  |  | 15 dakika |
| 2 | [Konu 2: pandas ile hasta tablosu ve Matplotlib ile ilk kardiyolojik grafik](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#topic-2) |  |  | 15 dakika |
| 3 | [Konu 3: Mini proje: Kaggle Heart Disease veri setini yükleme, istatistiksel özet ve görselleştirme](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#topic-3) |  | **[Durak 1: Mini proje: Kaggle Heart Disease veri seti](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1)**<br>1.1 [Python'a ilk adımlar](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-1-app)<br>1.2 [Sanal klinikteki hasta kaydı](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-2): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-2-app)<br>1.3 [Cleveland verisiyle mini proje](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-3): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-3-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-3-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-1-3-app) | 1 saat 20 dakika |
| 4 | [Konu 4: Veri olarak EKG](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#topic-4) | [A bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/lab.html#part-a) · [B bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/lab.html#part-b) · [C bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/lab.html#part-c) | **[Durak 2: Veri olarak EKG](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-2)**<br>2.1 [VC-0317 numaralı hastanın EKG'si](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-2-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-2-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-2-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-2-1-app) | 1 saat 10 dakika |
| 5 | [Konu 5: PhysioNet, MIT-BIH ve wfdb kütüphanesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#topic-5) |  |  | 15 dakika |
| 6 | [Konu 6: R tepesi tespiti ve kalp hızı değişkenliği](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#topic-6) | [D bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/lab.html#part-d) |  | 20 dakika |
| 7 | [Konu 7: 12 derivasyonun görselleştirilmesi ve aralıkların otomatik ölçümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#topic-7) |  |  | 15 dakika |
| 8 | [Konu 8: YZ aracının yazdığı kodun denetlenmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#topic-8) | [E bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/lab.html#part-e) | **[Durak 3: Gerçek kayıtlar](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-3)**<br>3.1 [MIT-BIH'deki 100 numaralı kayıt](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-3-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-3-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-3-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-3-1-app)<br>3.2 [12 derivasyon ve otomatik ölçüm](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-3-2): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-3-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-3-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=stop-3-2-app) | 1 saat 5 dakika |
| 9 | Öz değerlendirme, yansıtma ve öğrenme günlüğünün dışa aktarılması | [*Kendini sına* sekmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/lab.html#check) | | 20 dakika |
| | **Haftanın projesi dışında toplam** | | | **5 saat 15 dakika** |
| 10 | [Haftanın projesi](#haftan%C4%B1n-projesi-ekg-laboratuvar%C4%B1) | | [Python Notebook'ta proje](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=project) · [Proje promptu](PROMPTLAR.md#haftan%C4%B1n-projesi-ekg-laboratuvar%C4%B1) | yaklaşık 3 saat |

## Haftanın veri setleri

Haftada beş veri seti kullanılmaktadır. Ders sayfasında her veri seti, ilk kullanıldığı yerde içeriğini gösteren tablolarla birlikte bir veri kutusunda tanıtılmaktadır; tablonun ilk sütunundaki adlar bu kutulara bağlantı vermektedir.

| Veri seti | Türü ve boyutu | Kullanıldığı yer | Dosyalar | Lisans |
|---|---|---|---|---|
| [Sanal klinikteki hasta kaydı](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#data-registry) | Sentetik; 500 hasta, 33 sütun | Konu 2 (1.2 uygulaması); Konu 4 ve 7'de (2.1 ve 3.2 uygulamaları) ve haftanın projesinde referans değerler | [data/virtual-clinic/registry.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/registry.csv) | CC BY 4.0 |
| [UCI Heart Disease koleksiyonundaki Cleveland verisi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#data-cleveland) | Gerçek hastalar; 303 hasta, 14 sütun | Konu 3 (1.3 uygulaması) | [data/uci-heart-disease/processed.cleveland.data](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/uci-heart-disease/processed.cleveland.data) | CC BY 4.0 |
| [Sanal klinikteki EKG dosyaları](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#data-ecg) | Sentetik; 24 hasta, 12 derivasyon, 500 Hz, 10 s | Konu 4 (2.1 uygulaması), Konu 7 (3.2 uygulaması) ve haftanın projesi | [data/virtual-clinic/ecg](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/ecg) | CC BY 4.0 |
| [MIT-BIH Aritmi Veri Tabanı'ndaki 100 numaralı kayıt](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#data-mitdb100) | Gerçek hasta; 2 kanal, 360 Hz, 30 dk, atım etiketleri | Konu 5 ve 6 (3.1 uygulaması) | [data/physionet/mitdb](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/physionet/mitdb) | ODC-By 1.0 |
| [PTB Tanısal EKG Veri Tabanı'ndaki s0010_re kaydı](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#data-ptb) | Gerçek hasta; 15 sinyal, 1.000 Hz, 38,4 s | Konu 7 (3.2 uygulaması) | [data/physionet/ptbdb/patient001](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/physionet/ptbdb/patient001) | ODC-By 1.0 |

<table>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_b_bolumu_kalp_vektoru.png" alt="Etkileşimli lab, B bölümü: VC-0317 numaralı hastanın kalp vektörü üç boyutlu bir gövdenin içinde görülmekte, çubuklar ise vektörün on iki derivasyondaki izdüşümlerini göstermektedir. V1 derivasyonunun hesabı adım adım izlenmektedir." width="100%"></td><td width="50%"><img src="ekran-goruntuleri/defter_12_derivasyonlu_ekg.png" alt="Python Notebook, 3. durak, 3.2 uygulaması, Python temelleri: VC-0317 numaralı hastanın 12 derivasyonlu EKG'si standart düzende, EKG kâğıdının ızgarası üzerine çizilmektedir." width="100%"></td></tr>
<tr><td>Etkileşimli lab, B bölümü: VC-0317 numaralı hastanın kalp vektörü üç boyutlu bir gövdenin içinde görülmekte, çubuklar ise vektörün on iki derivasyondaki izdüşümlerini göstermektedir. V1 derivasyonunun hesabı adım adım izlenmektedir.</td><td>Python Notebook, 3. durak, 3.2 uygulaması, Python temelleri: VC-0317 numaralı hastanın 12 derivasyonlu EKG'si standart düzende, EKG kâğıdının ızgarası üzerine çizilmektedir.</td></tr>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_c_bolumu_kaliper.png" alt="Etkileşimli lab, C bölümü: Dijital kaliperin iki çizgisi VC-0317'nin D2 derivasyonunda bir aralığı ölçmekte, aşağıdaki adımlarda da kalp hızı ve iki QTc değeri hesaplanmaktadır." width="100%"></td><td width="50%"><img src="sekiller/w01_scene.png" alt="Ders sayfası, haftanın projesindeki 3B sahne: VC-0317'nin bir atımı bir vektör olarak görülmektedir. Kalp vektörü atım boyunca dönerken seçilen derivasyon yanında çizilmektedir." width="100%"></td></tr>
<tr><td>Etkileşimli lab, C bölümü: Dijital kaliperin iki çizgisi VC-0317'nin D2 derivasyonunda bir aralığı ölçmekte, aşağıdaki adımlarda da kalp hızı ve iki QTc değeri hesaplanmaktadır.</td><td>Ders sayfası, haftanın projesindeki 3B sahne: VC-0317'nin bir atımı bir vektör olarak görülmektedir. Kalp vektörü atım boyunca dönerken seçilen derivasyon yanında çizilmektedir.</td></tr>
</table>

## Haftanın projesi: EKG laboratuvarı

Sanal klinikte 1. aşamada hasta kaydı ve EKG laboratuvarı açılmaktadır. Laboratuvardaki günlük listede VC-0301'den VC-0324'e kadar ardışık 24 hasta bulunmaktadır ve her EKG için kalp hızını, PR, QRS ve QT değerlerini içeren bir rapor hazırlanması gerekmektedir. Bu projede laboratuvar, haftanın konularını bir araya getiren tek bir uygulama olarak kurulmaktadır: EKG dosyaları pandas ile okunmakta, R tepeleri ve aralıklar NeuroKit2 ile ölçülmekte, QT kalp hızına göre düzeltilmekte ve Bland-Altman analiziyle otomatik değerler kayıttaki referans değerlerle karşılaştırılmaktadır. Laboratuvardaki ekran, Python Notebook'taki küçük bir arayüzdür: Listeden bir hasta seçildiğinde ekranda rapor ve 12 derivasyon görüntülenmektedir.

> **Haftanın vakası.** 67 yaşındaki kadın hasta VC-0317, ilacının değiştirilmesinden sonra başlayan çarpıntı şikâyetiyle polikliniğe başvurmuştur. EKG'sinin otomatik raporunda 85 atım/dk'da 391 ms'lik bir QT ve 465 ms'lik bir QTc yazılmış, QTc uzamış olarak işaretlenmiştir. QTc gerçekten uzamış mıdır?

<p align="center"><img src="sekiller/w01_story.png" alt="Haftanın vakası EKG laboratuvarında" width="100%"></p>

*Ders sayfasının [haftanın projesi bölümündeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#weekly-project) 3B animasyonda vaka adım adım izlenmektedir.*

**Ne yapılacak?** EKG laboratuvarı için geliştirilen uygulamayı Python Notebook'taki proje promptuyla ya da durakların kodlarıyla adım adım kurunuz ve çalıştırınız. Ardından [rapor şablonuyla](../sablonlar/Rapor_Sablonu.docx) yazacağınız bir ya da iki sayfalık bir raporda dört soruyu cevaplayınız: PR, QRS ve QT için referansa göre sistematik hata ve uyum sınırları nedir? Hangi hastalarda programın koyduğu işaretler referanstakilerden farklıdır ve neden? VC-0317'nin QTc'si uzamış mıdır? Program hangi EKG'leri ölçememiştir ve laboratuvar bu EKG'leri nasıl raporlamalıdır? Haftanın YZ kullanım günlüğünü de rapora ekleyiniz.

**Ne teslim edilecek?** Projenin kodunu ve çıktılarını içeren Python Notebook, rapor ve YZ kullanım günlüğü teslim edilecektir.

**Prompt ve kod.** Projenin promptu [PROMPTLAR.md](PROMPTLAR.md#haftan%C4%B1n-projesi-ekg-laboratuvar%C4%B1) dosyasında, projenin tam kodu ise Python Notebook'un sonunda, açılıp görülebilen bir hücrede yer almaktadır. [Projeyi Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=project).

**Teslim.** Haftanın projesi, 2. haftanın oturumundan önce utkukose@sdu.edu.tr ya da utkukose@gmail.com adresine e-postayla gönderilmelidir. E-postaya «Ne teslim edilecek?» başlığında sayılan dosyalar ve etkileşimli labdan dışa aktarılan öğrenme günlüğü eklenmelidir. Haftalık projeler değerlendirmenin yüzde 40'ını oluşturmaktadır; değerlendirme ölçütleri izlencede yer almaktadır.

## Öğrenme çıktıları

Haftanın sonunda katılımcıların Google Colab'da ya da Jupyter Notebook'ta bir Python Notebook açabilmeleri ve değişken, liste, döngü, koşul ve fonksiyon içeren ilk Python kodlarını yazıp açıklayabilmeleri beklenmektedir. Cleveland verisiyle yapılan mini projede olduğu gibi bir hasta tablosunu pandas ile okuyabilmeli, sütunlarını seçebilmeli, sayabilmeli, gruplayabilmeli ve özetleyebilmeli, Matplotlib ile histogram ve kutu grafikleri çizebilmelidirler. Bir EKG'yi sayı tablosu olarak ele alabilmeli; örneklemeyi, kalp vektörünü, derivasyonları, Einthoven yasasını ve PR, QRS ve QT aralıklarını açıklayabilmeli, QT'yi Bazett ve Fridericia formülleriyle düzeltebilmelidirler. Bir PhysioNet kaydını wfdb kütüphanesiyle okuyabilmeli, R tepelerini NeuroKit2 ile bulup duyarlılık ve pozitif öngörü değeriyle değerlendirebilmeli, NN aralıklarından SDNN ve RMSSD hesaplayabilmelidirler. Son olarak 12 derivasyonu standart düzende çizebilmeli, aralıkları otomatik olarak ölçebilmeli, ölçümleri Bland-Altman analiziyle bir referansla karşılaştırabilmeli ve bir YZ aracının yazdığı kodu kod güvenlik kontrol listesiyle denetleyebilmelidirler.

## Oturumun eğitim akışı

Dört saatlik oturum, konuların sırasını izleyen aşağıdaki plana göre yürütülmektedir.

| Süre | Etkinlik |
|---|---|
| 0:00-0:10 | Eğitim ve sanal klinik kısaca tanıtılmaktadır. Python Notebook Google Colab'da açılmakta ve kurulum hücresi çalıştırılmaktadır. |
| 0:10-1:00 | Konu 1'de Anaconda ve Jupyter Notebook ortamı ile bir YZ aracının kullanımı tanıtılmakta ve Python'a ilk adımlar atılmaktadır. |
| 1:00-1:25 | Konu 2'de sanal klinikteki hasta kaydı, pandas ile hasta tabloları ve Matplotlib ile ilk grafik anlatılmaktadır. |
| 1:25-2:00 | Konu 3, UCI Heart Disease koleksiyonundaki Cleveland verisiyle yapılan mini projedir. Ardından Python Notebook'taki 1. durağın üç uygulaması çalışılmaktadır. |
| 2:00-2:10 | Ara verilmektedir. |
| 2:10-2:50 | Konu 4'te örnekleme, kalp vektörü, aralıklar ve QT'nin düzeltilmesi başlıklarıyla veri olarak EKG anlatılmaktadır. Ardından etkileşimli labın A, B ve C bölümleri ve 2. durak çalışılmaktadır. |
| 2:50-3:00 | Konu 5'te PhysioNet, MIT-BIH veri tabanı ve wfdb kütüphanesi anlatılmaktadır. |
| 3:00-3:15 | Konu 6'da NeuroKit2 ile R tepesi tespiti ve kalp hızı değişkenliği anlatılmaktadır. Ardından etkileşimli labın D bölümü çalışılmaktadır. |
| 3:15-3:25 | Konu 7'de standart düzende 12 derivasyon ve aralıkların otomatik ölçümü anlatılmaktadır. |
| 3:25-3:35 | Konu 8'de bir YZ aracının yazdığı kod için kod güvenlik kontrol listesi anlatılmaktadır. Ardından etkileşimli labın E bölümü çalışılmaktadır. |
| 3:35-3:50 | Python Notebook'taki 3. durağın iki uygulaması çalışılmaktadır. |
| 3:50-4:00 | Haftanın projesi olan EKG laboratuvarı tanıtılmaktadır. |

## Kendi verinizle

Python Notebook, haftanın uygulamalarının kendi kurumunuzdaki EKG'lerle nasıl çalıştırılabileceğini anlatan bir bölümle sona ermektedir. Bölümde ham sinyallerin elektrokardiyograftan dışa aktarılması, örnekleme frekansı, değerlerin birimi ve dosyanın okunması ele alınmaktadır. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmeli, Colab'a, başka bir bulut hizmetine ya da bir YZ aracına yüklenmemelidir. [Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb#scrollTo=own-data).

## İsteğe bağlı araştırma ödevi

PubMed'de, 2023 ya da sonrasında yayımlanmış ve 12 derivasyonlu EKG için geliştirilmiş bir YZ modelini, modelin geliştirildiği hastanenin dışındaki bir hastaneden alınan verilerle sınayan bir çalışma bulunuz. Çalışmayı yarım sayfada özetleyiniz; özette hasta grubu, referans standart, performans ölçütü ve bir kısıtlılık yer almalıdır. [Haftanın makalesindeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-01/ders.html#the-paper-of-the-week) üç soru özetinize yol gösterebilir. Bu ödev notlandırılmamaktadır.

## Gelecek hafta

**[Hafta 2: Makine öğrenmesi temelleri](../../tr/hafta-02/README.md)**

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
