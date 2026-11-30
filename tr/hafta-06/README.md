<div align="center">

# Hafta 6: NLP ve klinik metin madenciliği

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği

*Sanal klinik, 6. aşama: Rapor arşivi*

[Eğitimin ana sayfası](../../README.tr.md) · [İzlence](../../SYLLABUS.tr.md) · [Kurulum](../../SETUP.tr.md) · [English](../../en/week-06/README.md)

</div>

Haftaya doğrudan başlamak için **[haftanın ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html)**. Haftanın malzemeleri, konuların sırası ve haftanın projesi aşağıda yer almaktadır.

## Hafta hakkında

Bu haftada sanal kliniğin klinik metinleri, yani epikrizleri ve koroner anjiyografi raporları, bir programın sayabileceği ve öğrenebileceği veriye dönüştürülmektedir. İki hastanenin 3.600 sentetik epikrizinde altı kronik tanı önce anahtar kelimelerle, ardından olumsuzluğu, aile öyküsünü ve belirsizliği ayıran bir durum kuralıyla ve ilaçlarla laboratuvar değerlerinin eklenmesiyle bulunmaktadır. Epikrizler TF-IDF vektörlerine ve kelime vektörlerine dönüştürülmekte, Hugging Face Hub'dan BioBERT ve küçük bir Türkçe BERT modeli yüklenmekte ve Türkçe model tanılar, ilaçlar ve işlemler için adlandırılmış varlık tanımaya ince ayarla uyarlanmaktadır. Mini projede bir NER işlem hattı epikrizlerden STEMI, AF ve kalp yetersizliğini çıkarmaktadır. Haftanın ikinci bölümünde koroner anjiyografi raporları bir kayıt sisteminin okuyacağı tablolara ve sonuç cümlelerine dönüştürülmekte, bir YZ aracının yazdığı bir özet kaynağına karşı denetlenmekte ve arşiv bir klinik çalışmanın ölçütleriyle taranmaktadır. Büyük dil modelleriyle kurulan bir klinik asistan kavramsal olarak ele alınmaktadır. Her konu, Python Notebook'taki bir durakta Python ile adım adım ya da hazır bir prompt (istem) ile bir yapay zekâ (YZ) aracına yazdırılarak uygulanmaktadır. Haftanın projesinde sanal kliniğin rapor arşivi açılmakta ve anjiyografi raporlarından darlık derecesi ve etkilenen damar okunmaktadır.

Oturum 4 saat sürmektedir. Haftanın projesi için yaklaşık 3 saat ayrılmalıdır.

## Malzemeler

| Malzeme | Bağlantı | Ne işe yarar? |
|---|---|---|
| **Ders sayfası** | [Ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html) | Haftanın on konusunun anlatımını içermektedir. Bir konunun sonundaki kutular, o konuya ait etkileşimli lab bölümüne ve Python Notebook'taki durağa yönlendirmektedir. |
| **Etkileşimli lab** | [Etkileşimli labı açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/lab.html) | Kod gerektirmeyen A-E bölümlerinden oluşmaktadır. Öz değerlendirme, yansıtma ve öğrenme günlüğü de labda yer almaktadır. |
| **Python Notebook** | [![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb)<br>[Jupyter Notebook için indiriniz (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/tr/hafta-06/NB06_klinik_metin_madenciligi.zip) | Haftanın sekiz durağı ve projesi burada çalışılmaktadır. Her durak Python temelleri, Prompt ile uygulama ve Hazır uygulama olmak üzere üç bölümden oluşmaktadır. Python Notebook, Google Colab'da kurulum gerektirmeden ya da [kurulum sayfasında](../../SETUP.tr.md) anlatıldığı gibi kendi bilgisayarınızda çalıştırılabilmektedir. |
| **Promptlar** | [PROMPTLAR.md](PROMPTLAR.md) | Python Notebook'taki bütün prompt metinlerini ve düzeltme promptunu içermektedir. GitHub'da her promptun yanında bir kopyalama düğmesi bulunmaktadır. |
| **PDF ders notu** | [Hafta06_Ders_Notlari.pdf](Hafta06_Ders_Notlari.pdf) | Ders sayfasının yazdırılabilir biçimidir. |

## Haftanın akışı

Her konu ders sayfasında okunmakta, ardından konuya ait etkileşimli lab bölümü yapılmakta ve konu Python Notebook'taki durağında uygulanmaktadır. Her durak üç bölümden oluşmaktadır. **Python temelleri** bölümünde durağın kullandığı Python yapıları küçük örneklerle öğrenilmektedir. **Prompt ile uygulama** bölümünde uygulamanın kodu, hazırlanmış bir promptla bir YZ aracına yazdırılmaktadır. **Hazır uygulama** bölümünde ise uygulamanın tam kodu adım adım verilmektedir. Her bölüm kendi verisini indirip okuyan bir hücreyle başladığı için tek başına çalıştırılabilmektedir. Aşağıdaki süreler, haftayı kendi başına çalışan bir katılımcı içindir.

| Adım | Ders sayfası | Etkileşimli lab | Python Notebook | Süre |
|---|---|---|---|---|
| 1 | [Konu 1: Tokenizasyon, lemmatizasyon](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-1) | [A bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/lab.html#part-a) · [B bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/lab.html#part-b) | **[Durak 1: Epikrizlerin kelimeleri ve altı tanı için bir kural](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-1)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-1-app) | 60 dakika |
| 2 | [Konu 2: TF-IDF ve word embedding kavramları](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-2) | [C bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/lab.html#part-c) | **[Durak 2: TF-IDF, lojistik regresyon ve kelime vektörleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-2)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-2-app) | 50 dakika |
| 3 | [Konu 3: BERT / BioBERT: Hugging Face Hub üzerinden yükleme](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-3) |  | **[Durak 3: Hugging Face Hub'dan BERT ve BioBERT](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-3)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-3-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-3-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-3-app) | 35 dakika |
| 4 | [Konu 4: Türkçe tıbbi dil modelleri (BERTurk)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-4) |  | **[Durak 4: Türkçe bir dil modeli: Token'lar ve maskeli dil modeli](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-4)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-4-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-4-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-4-app) | 35 dakika |
| 5 | [Konu 5: Named Entity Recognition (NER): İlaç, tanı, prosedür](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-5) |  | **[Durak 5: Varlıklar için ince ayar: Tanı, ilaç ve işlem](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-5)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-5-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-5-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-5-app) | 45 dakika |
| 6 | [Konu 6: Mini proje: Sentetik Türkçe epikrizlerden tanı (STEMI, AF, KY) otomatik çıkarımı: NER pipeline](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-6) |  | **[Durak 6: Mini proje: NER işlem hattıyla STEMI, AF ve kalp yetersizliği](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-6)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-6-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-6-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-6-app) | 40 dakika |
| 7 | [Konu 7: Radyoloji raporu otomatik özetleme](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-7) | [D bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/lab.html#part-d) | **[Durak 7: Anjiyografi raporlarının özeti: Damar, darlık ve sonuç](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-7)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-7-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-7-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-7-app) | 50 dakika |
| 8 | [Konu 8: Klinik trial uygunluk tespiti](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-8) |  | **[Durak 8: Bir eğitim çalışması için arşivin taranması](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-8)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-8-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-8-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-8-app) | 30 dakika |
| 9 | [Konu 9: Büyük dil modelleri (LLM) ile klinik asistan (kavramsal)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-9) |  |  | 25 dakika |
| 10 | [Konu 10: YZ aracının yazdığı metin işlem hattının denetlenmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-10) | [E bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/lab.html#part-e) |  | 30 dakika |
| 11 | Öz değerlendirme, yansıtma ve öğrenme günlüğünün dışa aktarılması | [*Kendini sına* sekmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/lab.html#check) | | 20 dakika |
| | **Haftanın projesi dışında toplam** | | | **7 saat** |
| 12 | [Haftanın projesi](#haftan%C4%B1n-projesi-anjiyografi-raporlar%C4%B1nda-darl%C4%B1k-ve-damar) | | [Python Notebook'ta proje](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=project) · [Proje promptu](PROMPTLAR.md#haftan%C4%B1n-projesi-anjiyografi-raporlar%C4%B1nda-darl%C4%B1k-ve-damar) | yaklaşık 3 saat |

## Haftanın veri setleri

Haftada sanal kliniğin rapor arşivi kullanılmaktadır. Ders sayfasında arşivin epikrizleri 1. konuda, anjiyografi raporları ise 7. konuda, içeriklerini gösteren tablolar ve örnek raporlarla birlikte bir veri kutusunda tanıtılmaktadır; ilk sütundaki adlar bu kutulara gitmektedir. Arşivin dosyaları depoda yer almaktadır. 3-6. duraklarda kullanılan iki dil modeli, BioBERT (yaklaşık 436 MB) ve küçük Türkçe BERT modeli (yaklaşık 19 MB), Hugging Face Hub'dan indirilmektedir.

| Veri seti | Türü ve boyutu | Kullanıldığı yer | Dosyalar | Lisans |
|---|---|---|---|---|
| [Rapor arşivinin epikrizleri](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#data-archive) | Sentetik; 3.600 hastanın epikrizi (A hastanesi Türkçe ve İngilizce, B hastanesi Türkçe), kayıt sisteminin değerleri ve açıklanmış varlıklar | Konu 1-6, 8 (Durak 1-6, 8) ve haftanın projesi | [data/virtual-clinic/reports/](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/reports) | CC BY 4.0 |
| [Rapor arşivinin anjiyografi raporları](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#data-angiography) | Sentetik; 2.311 koroner anjiyografi raporu, dört bölgenin kayıt sistemindeki darlıkları ve açıklanmış varlıklar | Konu 7 (Durak 7) ve haftanın projesi | [angiography_reports.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/reports/angiography_reports.csv) | CC BY 4.0 |

<table>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_a_bolumu_durum.png" alt="Etkileşimli lab, A bölümü: B hastanesinden bir cümlede altı tanının geçişleri işaretlenmiştir. Panel, dersin kapsamının ve seçilen boydaki bir pencerenin her geçiş için verdiği kararı ve iki kuralın iki hastanenin test kümelerinde ayrıştığı geçişleri göstermektedir." width="100%"></td><td width="50%"><img src="ekran-goruntuleri/defter_tfidf_agirliklari.png" alt="Python Notebook, 2. durak: A hastanesinin eğitim epikrizleriyle öğrenilen lojistik regresyonun AF, hipertansiyon (HT) ve kronik böbrek hastalığı (CKD) için en ağır terimleri görülmektedir. Terimlerin bir bölümü tanıya değil, A hastanesinin üslubuna aittir." width="100%"></td></tr>
<tr><td>Etkileşimli lab, A bölümü: B hastanesinden bir cümlede altı tanının geçişleri işaretlenmiştir. Panel, dersin kapsamının ve seçilen boydaki bir pencerenin her geçiş için verdiği kararı ve iki kuralın iki hastanenin test kümelerinde ayrıştığı geçişleri göstermektedir.</td><td>Python Notebook, 2. durak: A hastanesinin eğitim epikrizleriyle öğrenilen lojistik regresyonun AF, hipertansiyon (HT) ve kronik böbrek hastalığı (CKD) için en ağır terimleri görülmektedir. Terimlerin bir bölümü tanıya değil, A hastanesinin üslubuna aittir.</td></tr>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_d_bolumu_anjiyografi.png" alt="Etkileşimli lab, D bölümü: Sentetik bir koroner anjiyografi raporu arterleri, segmentleri ve darlıklarıyla birlikte görülmektedir. Cümleler işlem hattının okuduğu biçimde, dört bölge ise kayıt sistemiyle yan yana gösterilmektedir." width="100%"></td><td width="50%"><img src="sekiller/w06_scene.png" alt="Ders sayfası, 3B sahne: Sentetik rapor arşivinin kırk kelimesi, kelime vektörlerine göre üç boyutta yerleştirilmiştir. Bağlam olarak bütün epikriz alındığında kelimeler hastalıklara göre toplanmakta, apiksaban öteki antikoagülanların ve düzensiz ritmin yanında durmaktadır." width="100%"></td></tr>
<tr><td>Etkileşimli lab, D bölümü: Sentetik bir koroner anjiyografi raporu arterleri, segmentleri ve darlıklarıyla birlikte görülmektedir. Cümleler işlem hattının okuduğu biçimde, dört bölge ise kayıt sistemiyle yan yana gösterilmektedir.</td><td>Ders sayfası, 3B sahne: Sentetik rapor arşivinin kırk kelimesi, kelime vektörlerine göre üç boyutta yerleştirilmiştir. Bağlam olarak bütün epikriz alındığında kelimeler hastalıklara göre toplanmakta, apiksaban öteki antikoagülanların ve düzensiz ritmin yanında durmaktadır.</td></tr>
</table>

## Haftanın projesi: Anjiyografi raporlarında darlık ve damar

Sanal kliniğin 6. aşamasında rapor arşivi açılmaktadır: Kliniğin koroner anjiyografi raporları bir koroner arter hastalığı kayıt sisteminin okuyacağı biçimde tablolara dönüştürülmektedir. Bu projede arşiv, haftanın konularını bir araya getiren tek bir uygulama olarak kurulmaktadır. Raporlar Türkçe küçük harfe çevrilmekte ve cümlelere bölünmekte, 7. konudaki işlem hattı A hastanesinin 394 test raporunda ve büyük harfli, kısa bir üslupla yazan B hastanesinin 373 raporunda dört bölgenin en büyük darlığını okumakta ve sonuç kayıt sistemiyle bölge bölge karşılaştırılmaktadır. Her anjiyografi aynı hastanın epikriziyle de birleştirilmektedir. Arşivin ekranı Python Notebook'taki küçük bir arayüzdür: Listeden bir rapor seçildiğinde ekranda arterleri ve darlıkları işaretlenmiş rapor, dört bölgenin tablosu ve iki sonuç cümlesi görüntülenmektedir.

> **Haftanın vakası.** Test kümesindeki VC-2914 numaralı hasta, ejeksiyon fraksiyonu yüzde 34 olan, kalp yetersizliği ve atriyal fibrilasyonu bulunan 79 yaşında bir erkektir. Düşük ejeksiyon fraksiyonlu kalp yetersizliğinin nedenini araştırmak için koroner anjiyografi yapılmıştır. Rapor LAD'nin proksimalinde yüzde 95'lik ve sirkumfleks arterin orta kesiminde yüzde 100'lük bir darlık ile RCA'nın proksimalinde "ileri derecede" bir darlık bildirmekte ve kalp ve damar cerrahisi konsültasyonu önermektedir. Program bu raporu nasıl okumaktadır ve kayıt sistemi bu hasta için hangi bölgeleri ve kaç damar hastalığını kaydetmelidir?

<p align="center"><img src="sekiller/w06_story.png" alt="Haftanın vakası kateter laboratuvarında ve rapor arşivinde" width="100%"></p>

*Ders sayfasının [haftanın projesi bölümündeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#weekly-project) 3B animasyonda vaka adım adım izlenmektedir.*

**Ne yapılacak?** Rapor arşivinin uygulamasını Python Notebook'taki proje promptuyla ya da 1. ve 7. durakların kodlarıyla adım adım kurunuz ve çalıştırınız. Ardından [rapor şablonuyla](../sablonlar/Rapor_Sablonu.docx) yazacağınız bir ya da iki sayfalık bir raporda dört soruyu cevaplayınız: İşlem hattı dört bölgenin darlık kategorisini ve hastalıklı damar sayısını iki hastanede ne kadar doğru okumaktadır? Sol ana koroner arter hastalığında duyarlılık ve pozitif öngörü değeri nedir ve işlem hattını cerrahiyi stentten ayıran bir kayıt sisteminde kullanır mıydınız? İşlem hattını yanıltan cümleler hangileridir ve hangi değişiklikler bu hataları giderir? Anlamlı darlığı olduğu hâlde epikrizinde koroner arter hastalığı bulunmayan kaç hasta vardır ve VC-2914 numaralı hasta için kayıt sistemine ne yazılmalıdır? Haftanın YZ kullanım günlüğünü de rapora ekleyiniz.

**Ne teslim edilecek?** Projenin kodunu ve çıktılarını içeren Python Notebook, rapor ve YZ kullanım günlüğü teslim edilecektir.

**Prompt ve kod.** Projenin promptu [PROMPTLAR.md](PROMPTLAR.md#haftan%C4%B1n-projesi-anjiyografi-raporlar%C4%B1nda-darl%C4%B1k-ve-damar) dosyasında, projenin tam kodu ise Python Notebook'un sonunda, açılıp görülebilen bir hücrede yer almaktadır. [Projeyi Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=project).

**Teslim.** Haftanın projesi, 7. haftanın oturumundan önce utkukose@sdu.edu.tr ya da utkukose@gmail.com adresine e-postayla gönderilmelidir. E-postaya «Ne teslim edilecek?» başlığında sayılan dosyalar ve etkileşimli labdan dışa aktarılan öğrenme günlüğü eklenmelidir. Haftalık projeler değerlendirmenin yüzde 40'ını oluşturmaktadır; değerlendirme ölçütleri izlencede yer almaktadır.

## Öğrenme çıktıları

Haftanın sonunda katılımcıların bir klinik metni Türkçe küçük harfle token'lara bölebilmeleri, bir anahtar kelime kuralının tuzaklarını sayabilmeleri ve bir tanı geçişinin durumunu olumsuzluk, aile öyküsü ve belirsizlik açısından değerlendirebilmeleri beklenmektedir. Bir yöntemi F1 ve makro F1 ile ölçebilmeli, lemmatizasyonu ve WordPiece tokenizasyonunu açıklayabilmeli, TF-IDF ağırlıklarını hesaplayabilmeli ve kelime vektörlerinin anlamı nasıl taşıdığını anlatabilmelidirler. Hugging Face Hub'dan önceden eğitilmiş bir modeli yükleyip yapılandırmasını ve sözlüğünü okuyabilmeli, BioBERT ile Türkçe bir BERT modelini karşılaştırabilmeli ve bir modele adlandırılmış varlık tanıma için ince ayar yapılmasını BIO etiketleri ve tam eşleşme üzerinden açıklayabilmelidirler. Varlıklardan STEMI, AF ve kalp yetersizliğini çıkaran bir işlem hattını değerlendirebilmeli, bir anjiyografi raporunu bölge tablosuna ve çıkarıcı bir sonuca dönüştürebilmeli, üretken bir özeti kaynağına karşı denetleyebilmeli ve bir klinik çalışmanın ölçütleriyle arşivi tarayabilmelidirler. Son olarak büyük dil modelleriyle kurulan bir klinik asistanın kullanım alanlarını ve sınırlarını söyleyebilmeli ve bir YZ aracının yazdığı metin işlem hattını altı soruyla denetleyebilmelidirler.

## Oturumun eğitim akışı

Oturumun dört saati, konuların sırasını izleyen aşağıdaki plana göre işlenmektedir.

| Süre | Etkinlik |
|---|---|
| 0:00-0:10 | Sanal kliniğin bu haftaki aşaması kısaca tanıtılmaktadır. Python Notebook Google Colab'da açılmakta ve kurulum hücresi çalıştırılmaktadır. |
| 0:10-0:45 | Konu 1'de rapor arşivi, Türkçe küçük harf, anahtar kelime kuralı, F1, geçişlerin durumu, adı geçmeyen kanıt, lemmatizasyon ve WordPiece anlatılmaktadır. Ardından etkileşimli labın A ve B bölümleri ve 1. durak çalışılmaktadır. |
| 0:45-1:15 | Konu 2'de TF-IDF ağırlıkları, lojistik regresyon ve kelime vektörleri, kırk kelimeyi gösteren 3B sahneyle birlikte anlatılmaktadır. Ardından etkileşimli labın C bölümü ve 2. durak çalışılmaktadır. |
| 1:15-1:35 | Konu 3'te maskeli dil modeli, ince ayar, Hugging Face Hub ve BioBERT anlatılmaktadır. Ardından 3. durak çalışılmaktadır. |
| 1:35-1:50 | Konu 4'te Türkçe BERT modelleri, Türkçe küçük harfin sözlükle ilişkisi ve maskeli dil modelinin öğrendikleri anlatılmaktadır. Ardından 4. durak çalışılmaktadır. |
| 1:50-2:00 | Ara verilmektedir. |
| 2:00-2:25 | Konu 5'te adlandırılmış varlıklar, BIO etiketleri, tam eşleşme ve ince ayar anlatılmaktadır. Ardından 5. durak çalışılmaktadır. |
| 2:25-2:40 | Konu 6'da epikrizlerden STEMI, AF ve kalp yetersizliğini çıkaran mini proje ele alınmaktadır. Ardından 6. durak çalışılmaktadır. |
| 2:40-3:10 | Konu 7'de anjiyografi raporlarının bölge tablosuna ve çıkarıcı bir sonuca dönüştürülmesi ile üretken özetlerin denetimi anlatılmaktadır. Ardından etkileşimli labın D bölümü ve 7. durak çalışılmaktadır. |
| 3:10-3:25 | Konu 8'de bir klinik çalışmanın ölçütleriyle arşivin taranması anlatılmaktadır. Ardından 8. durak çalışılmaktadır. |
| 3:25-3:35 | Konu 9'da büyük dil modelleriyle kurulan bir klinik asistan kavramsal olarak ele alınmaktadır. |
| 3:35-3:55 | Konu 10'da bir YZ aracının yazdığı metin işlem hattının denetlenmesi ve haftanın makalesi ele alınmaktadır. Ardından etkileşimli labın E bölümü çalışılmaktadır. |
| 3:55-4:00 | Haftanın projesi olan anjiyografi raporlarındaki darlık ve damar tanıtılmaktadır. |

## Kendi verinizle

Python Notebook, haftanın yöntemlerinin kendi kurumunuzdaki raporlarla nasıl çalıştırılabileceğini anlatan bir bölümle sona ermektedir. Bölümde raporların bir CSV dosyasına her rapor için bir satır olacak biçimde aktarılması, bölümlerin yazma biçiminin incelenmesi, iki klinisyenin bağımsız okumasıyla bir referansın kurulması ve serbest metnin kimliksizleştirilmesinin güçlüğü ele alınmaktadır. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmeli, Colab'a, başka bir bulut hizmetine ya da bir YZ aracına yüklenmemelidir. [Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=own-data).

## İsteğe bağlı araştırma ödevi

PubMed'de, 2020 ya da sonrasında yayımlanmış ve kardiyoloji raporlarından ya da epikrizlerden doğal dil işleme ya da bir büyük dil modeliyle tanı, ölçüm ya da bulgu çıkaran bir çalışma bulunuz. Çalışmayı yarım sayfada özetleyiniz. Özette raporların türü, dili ve sayısı, referansın nasıl ve kaç okuyucu tarafından verildiği, duyarlılık, pozitif öngörü değeri ve F1, yöntemin başka bir hastanenin raporlarında sınanıp sınanmadığı ve raporların bir bulut hizmetine gönderilip gönderilmediği yer almalıdır. [Haftanın makalesindeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#the-paper-of-the-week) üç soru özetinize yol gösterebilir. Bu ödev notlandırılmamaktadır.

## Gelecek hafta

**[Hafta 7: Vision Transformer (ViT): Görüntü işlemede yeni nesil](../../tr/hafta-07/README.md)**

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
