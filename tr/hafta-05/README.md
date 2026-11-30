<div align="center">

# Hafta 5: Zaman serisi analizi ve EKG yapay zekâsı

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği

*Sanal klinik, 5. aşama: Ritim ve STEMI alarmı*

[Eğitimin ana sayfası](../../README.tr.md) · [İzlence](../../SYLLABUS.tr.md) · [Kurulum](../../SETUP.tr.md) · [English](../../en/week-05/README.md)

</div>

Haftaya doğrudan başlamak için **[haftanın ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html)**. Haftanın malzemeleri, konuların sırası ve haftanın projesi aşağıda yer almaktadır.

## Hafta hakkında

Bu haftada elektrokardiyogram (EKG) bir zaman serisi olarak modellenmektedir. Herkese açık PTB-XL veri setinin 12 derivasyonlu EKG'lerinde atriyal fibrilasyon (AF) önce RR aralıklarına dayanan bir kuralla, ardından altı ritim etiketini aynı anda öğrenen tek boyutlu evrişimli bir ağla (1D CNN) tespit edilmektedir. RR aralıkları bir GRU ve bir LSTM ile dizi olarak okunmakta, ağın her etiketi için bir eşik doğrulama katında seçilmekte, mini projede ise PhysioNet 2020 Challenge'ın dokuz sınıfı çok etiketli sınıflandırmayla tespit edilmektedir. Haftanın ikinci bölümünde ST segmenti ve QT aralığı medyan atımda ölçülmekte, evrensel tanımın ST yükselmesi ölçütleri bir STEMI alarmı olarak uygulanmakta ve sanal kliniğin yatan dört hastasında QTc uzaması için bir risk skoru hesaplanmaktadır. 24 saatlik sentetik bir Holter kaydı ise pencereler hâlinde okunarak AF yükü ve yanlış alarmlar açısından değerlendirilmektedir. Her konu, Python Notebook'taki bir durakta Python ile adım adım ya da hazır bir prompt (istem) ile bir yapay zekâ (YZ) aracına yazdırılarak uygulanmaktadır. Haftanın projesinde sanal kliniğin EKG odası ritim okumakta ve STEMI alarmı vermektedir.

Oturum 4 saat sürmektedir. Haftanın projesi için yaklaşık 3 saat ayrılmalıdır.

## Malzemeler

| Malzeme | Bağlantı | Ne işe yarar? |
|---|---|---|
| **Ders sayfası** | [Ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html) | Haftanın on konusunun anlatımını içermektedir. Bir konunun sonundaki kutular, o konuya ait etkileşimli lab bölümüne ve Python Notebook'taki durağa yönlendirmektedir. |
| **Etkileşimli lab** | [Etkileşimli labı açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/lab.html) | Kod gerektirmeyen A-E bölümlerinden oluşmaktadır. Öz değerlendirme, yansıtma ve öğrenme günlüğü de labda yer almaktadır. |
| **Python Notebook** | [![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb)<br>[Jupyter Notebook için indiriniz (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.zip) | Haftanın sekiz durağı ve projesi burada çalışılmaktadır. Her durak Python temelleri, Prompt ile uygulama ve Hazır uygulama olmak üzere üç bölümden oluşmaktadır. Python Notebook, Google Colab'da kurulum gerektirmeden ya da [kurulum sayfasında](../../SETUP.tr.md) anlatıldığı gibi kendi bilgisayarınızda çalıştırılabilmektedir. |
| **Promptlar** | [PROMPTLAR.md](PROMPTLAR.md) | Python Notebook'taki bütün prompt metinlerini ve düzeltme promptunu içermektedir. GitHub'da her promptun yanında bir kopyalama düğmesi bulunmaktadır. |
| **PDF ders notu** | [Hafta05_Ders_Notlari.pdf](Hafta05_Ders_Notlari.pdf) | Ders sayfasının yazdırılabilir biçimidir. |

## Haftanın akışı

Her konu ders sayfasında okunmakta, ardından konuya ait etkileşimli lab bölümü yapılmakta ve konu Python Notebook'taki durağında uygulanmaktadır. Her durak üç bölümden oluşmaktadır. **Python temelleri** bölümünde durağın kullandığı Python yapıları küçük örneklerle öğrenilmektedir. **Prompt ile uygulama** bölümünde uygulamanın kodu, hazırlanmış bir promptla bir YZ aracına yazdırılmaktadır. **Hazır uygulama** bölümünde ise uygulamanın tam kodu adım adım verilmektedir. Her bölüm kendi verisini indirip okuyan bir hücreyle başladığı için tek başına çalıştırılabilmektedir. Aşağıdaki süreler, haftayı kendi başına çalışan bir katılımcı içindir.

| Adım | Ders sayfası | Etkileşimli lab | Python Notebook | Süre |
|---|---|---|---|---|
| 1 | [Konu 1: EKG'nin zaman serisi olarak modellenmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-1) |  | **[Durak 1: PTB-XL'in 12 derivasyonlu EKG'leri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-1)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-1-app) | 40 dakika |
| 2 | [Konu 2: 1D CNN ile aritmi tespiti (AF, VT, SVT)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-2) | [A bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/lab.html#part-a) · [B bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/lab.html#part-b) | **[Durak 2: RR kuralı ve altı etiket için tek boyutlu bir evrişimli ağ](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-2)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-2-app) | 60 dakika |
| 3 | [Konu 3: LSTM ile temporal bağımlılıkların yakalanması](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-3) |  | **[Durak 3: RR aralıkları üzerinde GRU ve LSTM](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-3)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-3-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-3-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-3-app) | 40 dakika |
| 4 | [Konu 4: Çok etiketli sınıflandırma (multi-label)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-4) | [C bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/lab.html#part-c) | **[Durak 4: Etiket etiket AUC ve eşikler](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-4)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-4-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-4-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-4-app) | 45 dakika |
| 5 | [Konu 5: Mini proje: PhysioNet 2020 Challenge: 12 derivasyonlu EKG'den 9 ritim bozukluğu tespiti](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-5) |  | **[Durak 5: Mini proje: PhysioNet 2020 Challenge'ın dokuz sınıfı](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-5)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-5-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-5-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-5-app) | 40 dakika |
| 6 | [Konu 6: ST yükselmesi ve çökmesinin otomatik tespiti (AMI)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-6) | [D bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/lab.html#part-d) | **[Durak 6: Medyan atım, J noktası ve STEMI alarmı](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-6)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-6-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-6-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-6-app) | 55 dakika |
| 7 | [Konu 7: QTc uzaması risk algoritması](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-7) |  | **[Durak 7: QT aralığı ve QTc uzaması için bir risk skoru](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-7)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-7-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-7-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-7-app) | 40 dakika |
| 8 | [Konu 8: Holter analizi: Uzun dönem yapay zekâ izlemi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-8) |  | **[Durak 8: 24 saatlik bir Holter kaydı: Pencereler, AF yükü ve yanlış alarmlar](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-8)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-8-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-8-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=stop-8-app) | 40 dakika |
| 9 | [Konu 9: FDA/CE onaylı EKG yapay zekâ ürünlerine genel bakış](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-9) |  |  | 15 dakika |
| 10 | [Konu 10: YZ aracının yazdığı işlem hattının denetlenmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#topic-10) | [E bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/lab.html#part-e) |  | 25 dakika |
| 11 | Öz değerlendirme, yansıtma ve öğrenme günlüğünün dışa aktarılması | [*Kendini sına* sekmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/lab.html#check) | | 20 dakika |
| | **Haftanın projesi dışında toplam** | | | **7 saat** |
| 12 | [Haftanın projesi](#haftan%C4%B1n-projesi-ritim-ve-stemi-alarm%C4%B1) | | [Python Notebook'ta proje](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=project) · [Proje promptu](PROMPTLAR.md#haftan%C4%B1n-projesi-ritim-ve-stemi-alarm%C4%B1) | yaklaşık 3 saat |

## Haftanın veri setleri

Haftada üç veri seti kullanılmaktadır. Ders sayfasında her veri seti, ilk kullanıldığı yerde içeriğini gösteren tablolarla birlikte bir veri kutusunda tanıtılmaktadır; ilk sütundaki adlar bu kutulara gitmektedir. PTB-XL'in dosyaları depoda tutulmamaktadır: Python Notebook bu dosyaları PhysioNet'ten indirmektedir. Sanal kliniğin iki veri setinin dosyaları ise depoda yer almaktadır.

| Veri seti | Türü ve boyutu | Kullanıldığı yer | Dosyalar | Lisans |
|---|---|---|---|---|
| [PTB-XL](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#data-ptbxl) | Gerçek hastalar; 18.869 hastanın 21.799 kaydından 1., 2., 9. ve 10. katlardaki 8.737 kayıt; 10 saniyelik 12 derivasyonlu EKG'ler, 100 Hz | Konu 1-7 (Durak 1-7) ve haftanın projesi | [PhysioNet'teki sayfası](https://physionet.org/content/ptb-xl/1.0.3/) | CC BY 4.0 |
| [Sanal kliniğin yatan dört hastası](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#data-ward) | Sentetik; dört hasta ve 500 Hz'deki 10 saniyelik 12 derivasyonlu EKG'leri | Konu 7 (Durak 7) | [data/virtual-clinic/ward.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/ward.csv) ve [ecg klasöründeki dört dosya](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/ecg) | CC BY 4.0 |
| [VC-0128 numaralı hastanın Holter kaydı](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#data-holter) | Sentetik; 24 saatlik kayıttan 104.314 atım, olaylar ve D2 derivasyonundan dört şerit | Konu 8 (Durak 8) | [data/virtual-clinic/holter/](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/holter) | CC BY 4.0 |

<table>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_a_bolumu_rr_kurali.png" alt="Etkileşimli lab, A bölümü: Histogram, PTB-XL'in test katındaki 2.198 kaydın RR aralıklarının değişim katsayısını göstermektedir; AF'li kayıtlar kırmızı, diğerleri mavidir. Panel, seçilen eşikteki alarmları, duyarlılığı, özgüllüğü ve pozitif öngörü değerini vermektedir." width="100%"></td><td width="50%"><img src="ekran-goruntuleri/defter_holter_rr.png" alt="Python Notebook, 8. durak, Hazır uygulama: VC-0128 numaralı hastanın 24 saatlik Holter kaydındaki RR aralıkları görülmektedir. Turuncu alanlar AF ataklarını, gri alanlar elektrot gürültüsünü göstermektedir." width="100%"></td></tr>
<tr><td>Etkileşimli lab, A bölümü: Histogram, PTB-XL'in test katındaki 2.198 kaydın RR aralıklarının değişim katsayısını göstermektedir; AF'li kayıtlar kırmızı, diğerleri mavidir. Panel, seçilen eşikteki alarmları, duyarlılığı, özgüllüğü ve pozitif öngörü değerini vermektedir.</td><td>Python Notebook, 8. durak, Hazır uygulama: VC-0128 numaralı hastanın 24 saatlik Holter kaydındaki RR aralıkları görülmektedir. Turuncu alanlar AF ataklarını, gri alanlar elektrot gürültüsünü göstermektedir.</td></tr>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_d_bolumu_st.png" alt="Etkileşimli lab, D bölümü: 13913 numaralı kaydın on iki derivasyonunun medyan atımları PR düzeyi ve J noktasıyla birlikte görülmektedir. Panel her derivasyonun ST sapmasını, eşiğine ulaşan derivasyonları ve alarmın çaldığı anterior ve lateral grupları vermektedir." width="100%"></td><td width="50%"><img src="sekiller/w05_scene.png" alt="Ders sayfası, 3B sahne: Anterior bir enfarktüsün ST hasar vektörü ve on iki derivasyon üzerindeki izdüşümleri görülmektedir. Eşiğine ulaşan derivasyonlar kırmızı, 0,5 mm ya da daha fazla çökme gösteren derivasyonlar mavidir." width="100%"></td></tr>
<tr><td>Etkileşimli lab, D bölümü: 13913 numaralı kaydın on iki derivasyonunun medyan atımları PR düzeyi ve J noktasıyla birlikte görülmektedir. Panel her derivasyonun ST sapmasını, eşiğine ulaşan derivasyonları ve alarmın çaldığı anterior ve lateral grupları vermektedir.</td><td>Ders sayfası, 3B sahne: Anterior bir enfarktüsün ST hasar vektörü ve on iki derivasyon üzerindeki izdüşümleri görülmektedir. Eşiğine ulaşan derivasyonlar kırmızı, 0,5 mm ya da daha fazla çökme gösteren derivasyonlar mavidir.</td></tr>
</table>

## Haftanın projesi: Ritim ve STEMI alarmı

Sanal kliniğin 5. aşamasında EKG odası ritim okumakta ve STEMI alarmı vermektedir. Bu projede oda, haftanın konularını bir araya getiren tek bir uygulama olarak kurulmaktadır. Uygulamada 2. konudaki evrişimli ağ PTB-XL'in 9. ve 10. katlarındaki 4.381 kaydın ritmini okumakta, AF olasılığı 9. katta seçilmiş bir eşikle karara dönüştürülmekte, STEMI alarmı ise her kaydın medyan atımında J noktasındaki ST sapmasını ölçüp evrensel tanımın ölçütlerini uygulamaktadır. Alarm, enfarktüs evresi Stadium I ya da Stadium I-II olan akut enfarktüslerle karşılaştırılmaktadır. Odanın ekranı Python Notebook'taki küçük bir arayüzdür: Listeden bir kayıt seçildiğinde ekranda 12 derivasyonun medyan atımı, ST sapmaları, alarmın kararı ve ağın AF olasılığı görüntülenmektedir.

> **Haftanın vakası.** PTB-XL'in test katındaki 13913 numaralı kayıt 68 yaşında bir erkeğe aittir. Kaydı okuyan kardiyologlar sinüs taşikardisi, birinci derece atriyoventriküler blok ve V2 ile V3'te Q dalgaları tanımlamıştır; ST segmentleri D1, D2, aVL ve V2-V6'da yükselmiş, D3'te ise çökmüştür. Bulgular yeni geçirilmiş bir anterior ve lateral miyokard enfarktüsüyle uyumludur. Program hangi ritmi bildirmeli, bir STEMI alarmı vermeli midir ve böyle bir alarm aynı katlardaki diğer kayıtlarda ne sıklıkla doğru çıkmaktadır?

<p align="center"><img src="sekiller/w05_story.png" alt="Haftanın vakası göğüs ağrısı biriminde" width="100%"></p>

*Ders sayfasının [haftanın projesi bölümündeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#weekly-project) 3B animasyonda vaka adım adım izlenmektedir.*

**Ne yapılacak?** EKG odasının uygulamasını Python Notebook'taki proje promptuyla ya da 2, 4 ve 6. durakların kodlarıyla adım adım kurunuz ve çalıştırınız. Ardından [rapor şablonuyla](../sablonlar/Rapor_Sablonu.docx) yazacağınız bir ya da iki sayfalık bir raporda dört soruyu cevaplayınız: Alarmın akut enfarktüslere göre duyarlılığı, özgüllüğü ve pozitif öngörü değeri nedir? Yanlış alarmlar hangi ifadelerden gelmektedir ve kaçırılan enfarktüslerin medyan atımları neyi göstermektedir? Eşikleri büyütmek ya da küçültmek duyarlılığı ve pozitif öngörü değerini nasıl değiştirmektedir ve bir göğüs ağrısı birimi için hangi noktayı seçerdiniz? Ölçütlerin uygulanamadığı kayıtları dışarıda bırakmak sonucu nasıl değiştirmektedir ve 13913 numaralı kayıt için ne bildirilmelidir? Haftanın YZ kullanım günlüğünü de rapora ekleyiniz.

**Ne teslim edilecek?** Projenin kodunu ve çıktılarını içeren Python Notebook, rapor ve YZ kullanım günlüğü teslim edilecektir. PTB-XL EKG'lerini içeren şekiller "PTB-XL, CC BY 4.0" kaynak bilgisini taşımalıdır.

**Prompt ve kod.** Projenin promptu [PROMPTLAR.md](PROMPTLAR.md#haftan%C4%B1n-projesi-ritim-ve-stemi-alarm%C4%B1) dosyasında, projenin tam kodu ise Python Notebook'un sonunda, açılıp görülebilen bir hücrede yer almaktadır. [Projeyi Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=project).

**Teslim.** Haftanın projesi, 6. haftanın oturumundan önce utkukose@sdu.edu.tr ya da utkukose@gmail.com adresine e-postayla gönderilmelidir. E-postaya «Ne teslim edilecek?» başlığında sayılan dosyalar ve etkileşimli labdan dışa aktarılan öğrenme günlüğü eklenmelidir. Haftalık projeler değerlendirmenin yüzde 40'ını oluşturmaktadır; değerlendirme ölçütleri izlencede yer almaktadır.

## Öğrenme çıktıları

Haftanın sonunda katılımcıların bir EKG'yi zaman serisi olarak modelleyebilmeleri, örnekleme frekansını ve etiketlerini açıklayabilmeleri ve bir hastanın kayıtlarını tek bir kümede tutabilmeleri beklenmektedir. AF'yi RR aralıklarına dayanan bir kuralla tespit edebilmeli, tek boyutlu evrişimi ve alıcı alanını açıklayabilmeli ve AF, VT ile SVT'yi RR aralıklarının düzeni, QRS kompleksinin genişliği ve P dalgalarıyla birbirinden ayırabilmelidirler. LSTM ve GRU kapılarının temporal bağımlılıkları nasıl yakaladığını açıklayabilmeli ve çok etiketli bir ağı, PhysioNet 2020 Challenge'ın dokuz sınıfında olduğu gibi, eşikleri bir doğrulama kümesinde seçilmiş olarak etiket etiket değerlendirebilmelidirler. ST segmentini bir medyan atımda ölçebilmeli, evrensel tanımın ST yükselmesi ölçütlerini bir alarm olarak uygulayıp yanlış alarmlarını değerlendirebilmeli, bir QTc uzaması risk skoru hesaplayabilmeli ve 24 saatlik bir kaydı pencereler hâlinde okuyabilmelidirler. Son olarak bir EKG ürününün onayının neyi kapsadığını söyleyebilmeli ve bir YZ aracının yazdığı işlem hattını denetleyebilmelidirler.

## Oturumun eğitim akışı

Oturumun dört saati, konuların sırasını izleyen aşağıdaki plana göre işlenmektedir.

| Süre | Etkinlik |
|---|---|
| 0:00-0:10 | Sanal kliniğin bu haftaki aşaması kısaca tanıtılmaktadır. Python Notebook Google Colab'da açılmakta ve kurulum hücresi çalıştırılmaktadır. |
| 0:10-0:30 | Konu 1'de EKG'nin zaman serisi olarak modellenmesi, örnekleme frekansı ve PTB-XL'in katları anlatılmaktadır. Ardından Python Notebook'taki 1. durakta PTB-XL'in kayıt tablosu okunmakta ve 13913 numaralı kaydın 12 derivasyonu çizilmektedir. |
| 0:30-1:05 | Konu 2'de RR aralıklarına dayanan AF kuralı, tek boyutlu evrişim ve AF, VT ile SVT'yi ayıran özellikler anlatılmaktadır. Ardından etkileşimli labın A ve B bölümleri ve 2. durak çalışılmaktadır. |
| 1:05-1:25 | Konu 3'te LSTM ve GRU kapılarıyla temporal bağımlılıkların yakalanması anlatılmaktadır. Ardından 3. durak çalışılmaktadır. |
| 1:25-1:45 | Konu 4'te çok etiketli sınıflandırma ve her etiketin eşiğinin doğrulama katında seçilmesi anlatılmaktadır. Ardından etkileşimli labın C bölümü ve 4. durak çalışılmaktadır. |
| 1:45-2:00 | Konu 5'te PhysioNet 2020 Challenge'ın dokuz sınıfıyla yapılan mini proje ele alınmaktadır. Ardından 5. durak çalışılmaktadır. |
| 2:00-2:10 | Ara verilmektedir. |
| 2:10-2:40 | Konu 6'da medyan atım, J noktası ve evrensel tanımın ST ölçütleri, ST hasar vektörünü gösteren 3B sahneyle birlikte anlatılmaktadır. Ardından etkileşimli labın D bölümü ve 6. durak çalışılmaktadır. |
| 2:40-3:00 | Konu 7'de QT aralığının ölçümü, Bazett ve Fridericia düzeltmeleri ve QTc uzaması için bir risk skoru anlatılmaktadır. Ardından 7. durak çalışılmaktadır. |
| 3:00-3:20 | Konu 8'de 24 saatlik bir Holter kaydının pencereler hâlinde okunması, AF yükü ve yanlış alarmlar anlatılmaktadır. Ardından 8. durak çalışılmaktadır. |
| 3:20-3:30 | Konu 9'da FDA ve CE onaylı EKG yapay zekâ ürünlerine genel bir bakış sunulmaktadır. |
| 3:30-3:50 | Konu 10'da bir YZ aracının yazdığı işlem hattının denetlenmesi ve haftanın makalesi ele alınmaktadır. Ardından etkileşimli labın E bölümü çalışılmaktadır. |
| 3:50-4:00 | Haftanın projesi olan EKG odasındaki ritim ve STEMI alarmı tanıtılmaktadır. |

## Kendi verinizle

Python Notebook, haftanın yöntemlerinin kendi kurumunuzdaki EKG'lerle nasıl çalıştırılabileceğini anlatan bir bölümle sona ermektedir. Bölümde EKG'lerin bir EKG yönetim sisteminden CSV dosyasına aktarılması, örnekleme frekansı, değerlerin birimi, derivasyonların sırası ve kaydın 100 Hz'e indirilmesi ele alınmaktadır. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmeli, Colab'a, başka bir bulut hizmetine ya da bir YZ aracına yüklenmemelidir. [Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-05/NB05_zaman_serisi_ve_ekg_yapay_zekasi.ipynb#scrollTo=own-data).

## İsteğe bağlı araştırma ödevi

PubMed'de, 2020 ya da sonrasında yayımlanmış ve atriyal fibrilasyonu ya da akut miyokard enfarktüsünü EKG'lerde otomatik olarak tespit edip algoritmayı kardiyologlarla karşılaştıran bir çalışma bulunuz. Çalışmayı yarım sayfada özetleyiniz. Özette hastalar, hastaneler ve cihazlar, referansın nasıl ve kaç okuyucu tarafından verildiği, duyarlılık, özgüllük ve pozitif öngörü değeri, test kümesindeki prevalans ve testin başka bir hastanede yapılıp yapılmadığı yer almalıdır. [Haftanın makalesindeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-05/ders.html#the-paper-of-the-week) üç soru özetinize yol gösterebilir. Bu ödev notlandırılmamaktadır.

## Gelecek hafta

**[Hafta 6: NLP ve klinik metin madenciliği](../../tr/hafta-06/README.md)**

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
