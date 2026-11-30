<div align="center">

# Hafta 8: Çok modlu yapay zekâ ve veri füzyonu

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği

*Sanal klinik, 8. aşama: Kalp ekibi*

[Eğitimin ana sayfası](../../README.tr.md) · [İzlence](../../SYLLABUS.tr.md) · [Kurulum](../../SETUP.tr.md) · [English](../../en/week-08/README.md)

</div>

Haftaya doğrudan başlamak için **[haftanın ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html)**. Haftanın malzemeleri, konuların sırası ve haftanın projesi aşağıda yer almaktadır.

## Hafta hakkında

Bu haftanın konusu, önceki haftalarda tek tek ele alınan modalitelerin tek bir kararda birleştirilmesidir. Konulara erken, geç ve hibrit füzyonun karşılaştırılmasıyla başlanmaktadır. Klinik tablo, troponin, ekokardiyogram, EKG'nin medyan atımı ve triyaj notu kendi yollarıyla sayılara dönüştürülmekte, modaliteler dikkat tabanlı bir ağda token olarak ele alınmakta ve eksik modalitelerin klinik gerçekliği incelenmektedir. Mini projede sanal kliniğin kayıt sistemindeki hastalar için EKG sinyali, ekokardiyogram ve laboratuvar değerlerinden bir kalp yetersizliği risk modeli kurulmaktadır. Haftanın ikinci bölümünde SCORE2 ve Framingham'a alternatif bir yapay zekâ modelinin tasarımı, şüpheli akut koroner sendrom (AKS) için HEART skoru ve gelişteki bir erken uyarı modeli, biyobelirteçlerin, klinik değişkenlerin ve görüntülemenin füzyonu ve kalibrasyonla güven aralıklarının önemi ele alınmaktadır; bir YZ aracının yazdığı füzyon işlem hattı da yedi soruyla denetlenmektedir. Her konu, Python Notebook'taki bir durakta Python ile adım adım ya da hazır bir prompt (istem) ile bir yapay zekâ (YZ) aracına yazdırılarak uygulanmaktadır. Haftanın projesinde sanal kliniğin göğüs ağrısı ünitesi bir kalp ekibine dönüşmekte ve başvuruları gelişte ve bir saat sonra karara bağlayan gerçek zamanlı bir triyaj senaryosu kurulmaktadır.

Oturum 4 saat sürmektedir. Haftanın projesi için yaklaşık 3 saat ayrılmalıdır.

## Malzemeler

| Malzeme | Bağlantı | Ne işe yarar? |
|---|---|---|
| **Ders sayfası** | [Ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html) | Haftanın on konusunun anlatımını içermektedir. Bir konunun sonundaki kutular, o konuya ait etkileşimli lab bölümüne ve Python Notebook'taki durağa yönlendirmektedir. |
| **Etkileşimli lab** | [Etkileşimli labı açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/lab.html) | Kod gerektirmeyen A-E bölümlerinden oluşmaktadır. Öz değerlendirme, yansıtma ve öğrenme günlüğü de labda yer almaktadır. |
| **Python Notebook** | [![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb)<br>[Jupyter Notebook için indiriniz (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.zip) | Haftanın sekiz durağı ve projesi burada çalışılmaktadır. Her durak Python temelleri, Prompt ile uygulama ve Hazır uygulama bölümlerinden oluşmaktadır. |
| **Promptlar** | [PROMPTLAR.md](PROMPTLAR.md) | Python Notebook'taki bütün prompt metinlerini ve düzeltme promptunu içermektedir. GitHub'da her promptun yanında bir kopyalama düğmesi bulunmaktadır. |
| **PDF ders notu** | [Hafta08_Ders_Notlari.pdf](Hafta08_Ders_Notlari.pdf) | Ders sayfasının yazdırılabilir biçimidir. |

## Haftanın akışı

Her konu ders sayfasında okunmakta, ardından konuya ait etkileşimli lab bölümü yapılmakta ve konu Python Notebook'taki durağında uygulanmaktadır. Her durak üç bölümden oluşmaktadır. **Python temelleri** bölümünde durağın kullandığı Python yapıları küçük örneklerle öğrenilmektedir. **Prompt ile uygulama** bölümünde uygulamanın kodu, hazırlanmış bir promptla bir YZ aracına yazdırılmaktadır. **Hazır uygulama** bölümünde ise uygulamanın tam kodu adım adım verilmektedir. Her bölüm kendi verisini indirip okuyan bir hücreyle başladığı için tek başına çalıştırılabilmektedir. 6. konunun durağı bulunmamaktadır; SCORE2 ve Framingham'a alternatif bir modelin tasarımı ders sayfasındaki tabloyla ve örneklerle ele alınmaktadır. Aşağıdaki süreler, haftayı kendi başına çalışan bir katılımcı içindir.

| Adım | Ders sayfası | Etkileşimli lab | Python Notebook | Süre |
|---|---|---|---|---|
| 1 | [Konu 1: Erken füzyon vs geç füzyon vs hibrit füzyon](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-1) | [A bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/lab.html#part-a) | **[Durak 1: Göğüs ağrısı ünitesi ve üç modalitenin erken ve geç füzyonu](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-1)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-1-app) | 45 dakika |
| 2 | [Konu 2: Farklı veri tiplerini tek modelde birleştirme](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-2) |  | **[Durak 2: Beş veri türü, beş model: Tablo, sayılar, metin ve EKG sinyali](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-2)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-2-app) | 45 dakika |
| 3 | [Konu 3: Attention tabanlı füzyon mekanizmaları](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-3) | [B bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/lab.html#part-b) | **[Durak 3: Dikkat tabanlı füzyon: Modaliteler token olarak](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-3)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-3-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-3-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-3-app) | 45 dakika |
| 4 | [Konu 4: Eksik veri yönetimi: Klinik gerçeklik](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-4) |  | **[Durak 4: Eksik modaliteler: İkinci troponin ve yatak başı ekokardiyogram](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-4)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-4-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-4-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-4-app) | 40 dakika |
| 5 | [Konu 5: Mini proje: EKG sinyali + ekokardiyografi + lab değerleri füzyon modeli ile KY risk sınıflandırması](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-5) |  | **[Durak 5: Mini proje: EKG sinyali, ekokardiyogram ve laboratuvarla kalp yetersizliği riski](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-5)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-5-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-5-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-5-app) | 50 dakika |
| 6 | [Konu 6: SCORE2, Framingham alternatifi AI modeli tasarımı](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-6) |  |  | 20 dakika |
| 7 | [Konu 7: Şüpheli AKS erken uyarı modeli](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-7) | [D bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/lab.html#part-d) | **[Durak 6: HEART skoru ve gelişteki erken uyarı modeli](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-6)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-6-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-6-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-6-app) | 45 dakika |
| 8 | [Konu 8: Biyobelirteçler + klinik değişkenler + görüntüleme füzyonu](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-8) |  | **[Durak 7: Biyobelirteç, klinik tablo ve görüntüleme: Füzyon HEART skoruna karşı](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-7)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-7-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-7-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-7-app) | 45 dakika |
| 9 | [Konu 9: Kalibrasyon ve güven aralıklarının önemi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-9) | [C bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/lab.html#part-c) | **[Durak 8: Kalibrasyon, aralıklar ve başka bir hastane](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-8)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-8-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-8-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-8-app) | 45 dakika |
| 10 | [Konu 10: YZ aracının yazdığı füzyon işlem hattının denetlenmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-10) | [E bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/lab.html#part-e) |  | 20 dakika |
| 11 | Öz değerlendirme, yansıtma ve öğrenme günlüğünün dışa aktarılması | [*Kendini sına* sekmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/lab.html#check) | | 20 dakika |
| | **Haftanın projesi dışında toplam** | | | **7 saat** |
| 12 | [Haftanın projesi](#haftan%C4%B1n-projesi-ger%C3%A7ek-zamanl%C4%B1-mace-tahmini-triyaj-senaryosu-sim%C3%BClasyonu) | | [Python Notebook'ta proje](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=project) · [Proje promptu](PROMPTLAR.md#haftan%C4%B1n-projesi-ger%C3%A7ek-zamanl%C4%B1-mace-tahmini-triyaj-senaryosu-sim%C3%BClasyonu) | yaklaşık 3 saat |

## Haftanın veri setleri

Haftada sanal kliniğin göğüs ağrısı ünitesi ile 2. haftanın kayıt sistemi, izlemi ve dinlenme EKG'leri kullanılmaktadır. Ders sayfasında göğüs ağrısı ünitesi 1. konuda, kayıt sistemi 5. konuda bir veri kutusunda tanıtılmaktadır; ilk sütundaki adlar bu kutulara gitmektedir. Bütün dosyalar depoda yer almaktadır; Python Notebook bu dosyaları depodan indirmektedir (yaklaşık 12 MB).

| Veri seti | Türü ve boyutu | Kullanıldığı yer | Dosyalar | Lisans |
|---|---|---|---|---|
| [Sanal kliniğin göğüs ağrısı ünitesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#data-chest-pain) | Sentetik; A hastanesinde 4.000, B hastanesinde 1.000 başvuru: Klinik tablo, triyaj notu, gelişteki EKG'nin 12 derivasyonlu medyan atımı, iki troponin ve yatak başı ekokardiyogram | Konu 1-4 ve 7-9 (Durak 1-4 ve 6-8) ve haftanın projesi | [data/virtual-clinic/chest-pain/](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/chest-pain) | CC BY 4.0 |
| [Kayıt sistemi, izlemi ve dinlenme EKG'leri](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#data-registry) | Sentetik; 2. haftanın 2.000 hastalık kayıt sistemi, izlem süresi ve olayları ve her hastanın dinlenme EKG'sinin 12 derivasyonlu medyan atımı | Konu 5 (Durak 5) | [registry_2000.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/registry_2000.csv) · [followup.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/followup.csv) · ecg_beats_2000.npz | CC BY 4.0 |

<table>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_a_bolumu_gec_fuzyon.png" alt="Etkileşimli lab, A bölümü: Bir test başvurusunun beş modalite olasılığı elle birleştirilmektedir. Tablo her modalitenin olasılığını, logitini ve istiflemedeki ağırlığını, panel ise logitlerin ortalamasını ve istiflemeyi vermektedir." width="100%"></td><td width="50%"><img src="ekran-goruntuleri/defter_kalibrasyon.png" alt="Python Notebook, 8. durak: A hastanesinin 800 test başvurusunda erken füzyonun, logitlerin ortalamasıyla yapılan geç füzyonun ve istiflemenin güvenilirlik eğrileri görülmektedir." width="100%"></td></tr>
<tr><td>Etkileşimli lab, A bölümü: Bir test başvurusunun beş modalite olasılığı elle birleştirilmektedir. Tablo her modalitenin olasılığını, logitini ve istiflemedeki ağırlığını, panel ise logitlerin ortalamasını ve istiflemeyi vermektedir.</td><td>Python Notebook, 8. durak: A hastanesinin 800 test başvurusunda erken füzyonun, logitlerin ortalamasıyla yapılan geç füzyonun ve istiflemenin güvenilirlik eğrileri görülmektedir.</td></tr>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_d_bolumu_taburculuk.png" alt="Etkileşimli lab, D bölümü: Test başvuruları tahmin edilen risklerine göre dizilmiştir ve bir taburculuk eşiği kaydırılmaktadır. Panel eve gönderilen başvuruları, bunlardaki MACE'i, duyarlılığı ve net yararı HEART 0-3 ile birlikte vermektedir." width="100%"></td><td width="50%"><img src="sekiller/w08_scene.png" alt="Ders sayfası, 3B sahne: A hastanesinin 800 test başvurusu klinik tablonun, troponinin ve EKG ağının logitlerine göre yerleştirilmiştir. Düzlem, geç füzyonun seçilen eşikte yüksek riskli saydığı başvuruları ayırmaktadır." width="100%"></td></tr>
<tr><td>Etkileşimli lab, D bölümü: Test başvuruları tahmin edilen risklerine göre dizilmiştir ve bir taburculuk eşiği kaydırılmaktadır. Panel eve gönderilen başvuruları, bunlardaki MACE'i, duyarlılığı ve net yararı HEART 0-3 ile birlikte vermektedir.</td><td>Ders sayfası, 3B sahne: A hastanesinin 800 test başvurusu klinik tablonun, troponinin ve EKG ağının logitlerine göre yerleştirilmiştir. Düzlem, geç füzyonun seçilen eşikte yüksek riskli saydığı başvuruları ayırmaktadır.</td></tr>
</table>

## Haftanın projesi: Gerçek zamanlı MACE tahmini: Triyaj senaryosu simülasyonu

Sanal kliniğin 8. aşamasında göğüs ağrısı ünitesi bir kalp ekibine dönüşmektedir: Önceki aşamaların tablolarını, sinyallerini, notlarını ve görüntüleme bulgularını aynı hasta için bir araya getiren ekip, her başvuru için bir karar vermektedir. Bu projede ekip, haftanın konularını bir araya getiren tek bir uygulama olarak kurulmaktadır. Başvurular A hastanesinin test kümesinde geliş sırasıyla ele alınmaktadır. Gelişte yalnızca klinik tablo, triyaj notu, EKG ve ilk troponin bilinmekte, bir saat sonra ikinci troponin ve bazı hastalarda yatak başı ekokardiyogram eklenmektedir. Gelişteki model ve bir saat sonraki model her başvuruya bir risk vermekte, doğrulama kümesinde seçilen eşikler de bu riskleri dört karara çevirmektedir: Gelişte eve gönderme, bir saat sonra eve gönderme, gözlem ve yatış. Eve gönderilen başvurulardaki MACE oranı Wilson aralığıyla HEART 0-3 ile karşılaştırılmakta, yatış kararı net yararla değerlendirilmekte ve aynı senaryo, modellerin sabit terimleri güncellendikten sonra B hastanesinde tekrarlanmaktadır.

> **Haftanın vakası.** Göğüs ağrısı ünitesinin test kümesindeki CP-3304 numaralı başvuru, sigara içen ve ailesinde koroner arter hastalığı öyküsü bulunan 58 yaşında bir kadına aittir. Hasta, baskı tarzındaki göğüs ağrısı başladıktan 2 saat sonra terlemeyle başvurmuştur. Gelişteki EKG normal olarak okunmuştur. Yüksek duyarlıklı troponin T gelişte 58,2 ng/L, bir saat sonra 82,1 ng/L'dir; testin üst referans sınırı 14 ng/L'dir. Yatak başı ekokardiyogramda ejeksiyon fraksiyonu yüzde 62'dir ve bölgesel bir duvar hareket bozukluğu görülmektedir. HEART skoru 5 puandır. Gelişte ve bir saat sonra bu hasta için nasıl bir karar verilmelidir?

<p align="center"><img src="sekiller/w08_story.png" alt="Haftanın vakası göğüs ağrısı ünitesinde" width="100%"></p>

*Ders sayfasının [haftanın projesi bölümündeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#weekly-project) 3B animasyonda vaka adım adım izlenmektedir.*

**Ne yapılacak?** Kalp ekibinin uygulamasını Python Notebook'taki proje promptuyla ya da 6, 7 ve 8. durakların kodlarıyla adım adım kurunuz ve çalıştırınız. Ardından [rapor şablonuyla](../sablonlar/Rapor_Sablonu.docx) yazacağınız bir ya da iki sayfalık bir raporda beş soruyu cevaplayınız: Gelişteki modelin ve bir saat sonraki modelin test AUC değerleri ve aralıkları nedir? Eşikler hangi kümede ve hangi ilkeyle seçilmiştir ve gelişte eve gönderilen başvurularda kaç olay kaçırılmaktadır? Eve gönderilen başvurulardaki MACE oranı Wilson aralığıyla HEART 0-3 ile karşılaştırıldığında nasıldır ve yatış kararında model net yarar sağlamakta mıdır? B hastanesinde sabit terim güncellemesinden sonra aynı eşikler nasıl davranmaktadır? CP-3304 numaralı hasta için model gelişte ve bir saat sonra ne söylemektedir ve böyle bir aracın göğüs ağrısı ünitesinde neler yapabileceğini ve yapamayacağını bir kalp ekibi için yarım sayfada nasıl anlatırsınız? Haftanın YZ kullanım günlüğünü de rapora ekleyiniz.

**Ne teslim edilecek?** Projenin kodunu ve çıktılarını içeren Python Notebook, rapor ve YZ kullanım günlüğü teslim edilecektir.

**Prompt ve kod.** Projenin promptu [PROMPTLAR.md](PROMPTLAR.md#haftan%C4%B1n-projesi-ger%C3%A7ek-zamanl%C4%B1-mace-tahmini-triyaj-senaryosu-sim%C3%BClasyonu) dosyasında, projenin tam kodu ise Python Notebook'un sonunda, açılıp görülebilen bir hücrede yer almaktadır. [Projeyi Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=project).

**Teslim.** Haftanın projesi, 9. haftanın oturumundan önce utkukose@sdu.edu.tr ya da utkukose@gmail.com adresine e-postayla gönderilmelidir. E-postaya «Ne teslim edilecek?» başlığında sayılan dosyalar ve etkileşimli labdan dışa aktarılan öğrenme günlüğü eklenmelidir. Haftalık projeler değerlendirmenin yüzde 40'ını oluşturmaktadır; değerlendirme ölçütleri izlencede yer almaktadır.

## Öğrenme çıktıları

Haftanın sonunda katılımcıların erken, geç ve hibrit füzyonu formülleriyle açıklayabilmeleri ve logitlerin ortalamasıyla istiflemenin aynı modalitelerden neden farklı olasılıklar verdiğini gösterebilmeleri beklenmektedir. Bir klinik tabloyu, troponini, EKG'nin medyan atımını ve bir triyaj notunu bir modelin sayılarına dönüştürebilmeli ve modaliteleri token olarak ele alan maskeli dikkati hesaplayabilmelidirler. Eksik modalitelerin riskle ilişkisini tanıyabilmeli, tam olgu analizinin yanlılığını açıklayabilmeli ve eksiklik göstergeleriyle, maskelerle ve modalite dropout'uyla çalışabilmelidirler. Bir füzyon modelini HEART skoruyla ve en iyi tek modaliteyle aynı bootstrap örneklerinde karşılaştırabilmeli, kalibrasyonu sabit, eğim, Brier skoru ve güvenilirlik eğrisiyle değerlendirebilmeli, Wilson aralığını hesaplayabilmeli ve bir modeli başka bir hastanede yeniden kalibre edebilmelidirler. Son olarak bir taburculuk eşiğini doğrulama kümesinde seçebilmeli, yatış kararını net yararla değerlendirebilmeli ve bir YZ aracının yazdığı füzyon işlem hattını yedi soruyla denetleyebilmelidirler.

## Oturumun eğitim akışı

Oturumun dört saati, konuların sırasını izleyen aşağıdaki plana göre işlenmektedir.

| Süre | Etkinlik |
|---|---|
| 0:00-0:10 | Sanal kliniğin bu haftaki aşaması kısaca tanıtılmaktadır. Python Notebook Google Colab'da açılmakta ve kurulum hücresi çalıştırılmaktadır. |
| 0:10-0:35 | Konu 1'de göğüs ağrısı ünitesi, modaliteler ve erken, geç ve hibrit füzyon anlatılmaktadır. Ardından etkileşimli labın A bölümü ve 1. durak çalışılmaktadır. |
| 0:35-0:55 | Konu 2'de klinik tablonun, troponinin, EKG'nin medyan atımının ve triyaj notunun sayılara dönüştürülmesi anlatılmaktadır. Ardından 2. durak çalışılmaktadır. |
| 0:55-1:20 | Konu 3'te maskeli dikkat, modalite dropout'u ve dikkat tabanlı füzyon ağı anlatılmaktadır. Ardından etkileşimli labın B bölümü ve 3. durak çalışılmaktadır. |
| 1:20-1:40 | Konu 4'te eksik modalitelerin riskle ilişkisi, tam olgu analizi, eksiklik göstergeleri ve maskeler anlatılmaktadır. Ardından 4. durak çalışılmaktadır. |
| 1:40-1:50 | Ara verilmektedir. |
| 1:50-2:15 | Konu 5'te EKG sinyali, ekokardiyogram ve laboratuvar değerleriyle kalp yetersizliği riskinin tahmin edildiği mini proje ele alınmaktadır. Ardından 5. durak çalışılmaktadır. |
| 2:15-2:25 | Konu 6'da SCORE2 ve Framingham'a alternatif bir yapay zekâ modelinin tasarımı anlatılmaktadır. |
| 2:25-2:55 | Konu 7'de HEART skoru, gelişteki erken uyarı modeli, taburculuk eşiği ve net yarar anlatılmaktadır. Ardından etkileşimli labın D bölümü ve 6. durak çalışılmaktadır. |
| 2:55-3:20 | Konu 8'de troponinin kinetiği ve biyobelirteçlerin, klinik değişkenlerin ve görüntülemenin füzyonu HEART skoruna karşı anlatılmaktadır. Ardından 7. durak çalışılmaktadır. |
| 3:20-3:45 | Konu 9'da kalibrasyon, aralıklar ve başka bir hastanede yeniden kalibrasyon anlatılmaktadır. Ardından etkileşimli labın C bölümü ve 8. durak çalışılmaktadır. |
| 3:45-3:55 | Konu 10'da bir YZ aracının yazdığı füzyon işlem hattının denetlenmesi ve haftanın makalesi ele alınmaktadır. Ardından etkileşimli labın E bölümü çalışılmaktadır. |
| 3:55-4:00 | Haftanın projesi olan gerçek zamanlı MACE tahmini ve triyaj senaryosu tanıtılmaktadır. |

## Kendi verinizle

Python Notebook, haftanın yöntemlerinin kendi göğüs ağrısı ünitenizin verileriyle nasıl çalıştırılabileceğini anlatan bir bölümle sona ermektedir. Bölümde bir başvurunun hastane bilgi yönetim sistemi, acil servis, EKG, laboratuvar ve görüntüleme sistemlerindeki parçalarının aynı başvuruya bağlanması, her değerin zamanının karar anına göre denetlenmesi, 30 günlük sonlanımın tanımlanması ve hem tabloları hem notları kapsayan kimliksizleştirme ele alınmaktadır. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmeli, Colab'a, başka bir bulut hizmetine ya da bir YZ aracına yüklenmemelidir. [Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=own-data).

## İsteğe bağlı araştırma ödevi

PubMed'de, 2020 ya da sonrasında yayımlanmış ve kardiyolojide en az iki modaliteyi (örneğin EKG ile klinik değişkenleri, görüntüleme ile biyobelirteçleri ya da notlarla tabloları) birleştiren bir çalışma bulunuz. Çalışmayı yarım sayfada özetleyiniz. Özette modaliteler ve füzyonun türü, eksik modalitelerin nasıl ele alındığı, en iyi tek modaliteyle ya da yerleşik bir klinik skorla aynı hastalarda yapılan karşılaştırma, kalibrasyonun bildirilip bildirilmediği ve testin başka bir merkezde yapılıp yapılmadığı yer almalıdır. [Haftanın makalesindeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#the-paper-of-the-week) üç soru özetinize yol gösterebilir. Bu ödev notlandırılmamaktadır.

## Gelecek hafta

**[Hafta 9: Model güvenilirliği ve açıklanabilir yapay zekâ (XAI)](../../tr/hafta-09/README.md)**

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
