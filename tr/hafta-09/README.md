<div align="center">

# Hafta 9: Model güvenilirliği ve açıklanabilir yapay zekâ (XAI)

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği

*Sanal klinik, 9. aşama: Kalite ve güvenlik kurulu*

[Eğitimin ana sayfası](../../README.tr.md) · [İzlence](../../SYLLABUS.tr.md) · [Kurulum](../../SETUP.tr.md) · [English](../../en/week-09/README.md)

</div>

Haftaya doğrudan başlamak için **[haftanın ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html)**. Haftanın malzemeleri, konuların sırası ve haftanın projesi aşağıda yer almaktadır.

## Hafta hakkında

Bu haftada bir modelin tahminlerini neden verdiği ve bu tahminlere ne kadar güvenilebileceği sorulmaktadır. Haftanın ilk bölümünde kara kutu açılmaktadır: Gerekçeleri görülemeyen bir modele klinisyenin neden güvenmediği, bir tahmini özellikler arasında paylaştıran Shapley değerleri (SHAP), yerel açıklamalar yapan LIME ve evrişimli bir ağın bir ekokardiyogramda nereye baktığını gösteren Grad-CAM ele alınmaktadır. Mini projede sanal kliniğin kayıt sisteminde koroner arter hastalığı için kurulan bir modelin Shapley değerleri, LDL, yaş ve ejeksiyon fraksiyonundan hangisinin modeli en çok etkilediğini göstermektedir. Haftanın ikinci bölümünde iki hastane arasındaki distribüsyon kaymasının (data drift) tuzakları ve gözlenen ile beklenen olayların izlenmesi, modelin kalibrasyonu ve güven skoru, cinsiyete, yaşa ve etnik kökene göre önyargının tespiti ile GDPR ve KVKK'nın hukuki ve etik çerçevesi incelenmektedir; bir YZ aracının yazdığı açıklama kodu da yedi soruyla denetlenmektedir. Her konu, Python Notebook'taki bir durakta Python ile adım adım ya da hazır bir prompt (istem) ile bir yapay zekâ (YZ) aracına yazdırılarak uygulanmaktadır. Haftanın projesinde sanal kliniğin kalite ve güvenlik kurulu, bir ekokardiyografi ağının nereye baktığını uzman sınırlarıyla ve rastgeleleştirilmiş ağlarla karşılaştırarak incelemektedir.

Oturum 4 saat sürmektedir. Haftanın projesi için yaklaşık 3 saat ayrılmalıdır.

## Malzemeler

| Malzeme | Bağlantı | Ne işe yarar? |
|---|---|---|
| **Ders sayfası** | [Ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html) | Haftanın on konusunun anlatımını içermektedir. Bir konunun sonundaki kutular, o konuya ait etkileşimli lab bölümüne ve Python Notebook'taki durağa yönlendirmektedir. |
| **Etkileşimli lab** | [Etkileşimli labı açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/lab.html) | Kod gerektirmeyen A-E bölümlerinden oluşmaktadır. Öz değerlendirme, yansıtma ve öğrenme günlüğü de labda yer almaktadır. |
| **Python Notebook** | [![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb)<br>[Jupyter Notebook için indiriniz (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.zip) | Haftanın sekiz durağı ve projesi burada çalışılmaktadır. Her durak Python temelleri, Prompt ile uygulama ve Hazır uygulama bölümlerinden oluşmaktadır. |
| **Promptlar** | [PROMPTLAR.md](PROMPTLAR.md) | Python Notebook'taki bütün prompt metinlerini ve düzeltme promptunu içermektedir. GitHub'da her promptun yanında bir kopyalama düğmesi bulunmaktadır. |
| **PDF ders notu** | [Hafta09_Ders_Notlari.pdf](Hafta09_Ders_Notlari.pdf) | Ders sayfasının yazdırılabilir biçimidir. |

## Haftanın akışı

Her konu ders sayfasında okunmakta, ardından konuya ait etkileşimli lab bölümü yapılmakta ve konu Python Notebook'taki durağında uygulanmaktadır. Her durak üç bölümden oluşmaktadır. **Python temelleri** bölümünde durağın kullandığı Python yapıları küçük örneklerle öğrenilmektedir. **Prompt ile uygulama** bölümünde uygulamanın kodu, hazırlanmış bir promptla bir YZ aracına yazdırılmaktadır. **Hazır uygulama** bölümünde ise uygulamanın tam kodu adım adım verilmektedir. Her bölüm kendi verisini indirip okuyan bir hücreyle başladığı için tek başına çalıştırılabilmektedir. 9. ve 10. konuların durağı bulunmamaktadır; hukuki ve etik çerçeve ile bir YZ aracının yazdığı açıklama kodunun denetlenmesi ders sayfasında ve etkileşimli labın E bölümünde ele alınmaktadır. Aşağıdaki süreler, haftayı kendi başına çalışan bir katılımcı içindir.

| Adım | Ders sayfası | Etkileşimli lab | Python Notebook | Süre |
|---|---|---|---|---|
| 1 | [Konu 1: Kara kutu problemi: Klinisyen neden güvenmez?](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-1) |  | **[Durak 1: Koroner arter hastalığı için iki model: Okunabilen ve kara kutu](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-1)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-1-app) | 35 dakika |
| 2 | [Konu 2: SHAP değerleri: Hangi özellik ne kadar katkı yaptı?](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-2) | [A bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/lab.html#part-a) | **[Durak 2: Bir hastanın Shapley değerleri ve bütün hastalara geçiş](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-2)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-2-app) | 50 dakika |
| 3 | [Konu 3: LIME: Yerel açıklamalar](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-3) | [B bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/lab.html#part-b) | **[Durak 3: 172 numaralı hasta için LIME ve LIME'ın kararlılığı](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-3)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-3-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-3-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-3-app) | 40 dakika |
| 4 | [Konu 4: Grad-CAM: CNN'in nereye baktığını görmek](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-4) | [C bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/lab.html#part-c) | **[Durak 4: Ekokardiyografi ağı nereye bakıyor? Grad-CAM](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-4)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-4-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-4-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-4-app) | 50 dakika |
| 5 | [Konu 5: Mini proje: KAH tahmin modelinde SHAP: Hangi klinik faktör (LDL, yaş, EF?) modeli en çok etkiliyor?](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-5) |  | **[Durak 5: Mini proje: KAH tahmin modelinde SHAP: Hangi klinik faktör (LDL, yaş, EF?) modeli en çok etkiliyor?](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-5)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-5-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-5-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-5-app) | 45 dakika |
| 6 | [Konu 6: Distribüsyon kayması (data drift): Tuzaklar](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-6) |  | **[Durak 6: İki hastane arasındaki distribüsyon kayması ve gözlenen eksi beklenen olaylar](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-6)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-6-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-6-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-6-app) | 45 dakika |
| 7 | [Konu 7: Model kalibrasyonu ve güven skoru](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-7) |  | **[Durak 7: Kalibrasyon ve güven skoru: Model ne zaman tek başına karar vermelidir?](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-7)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-7-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-7-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-7-app) | 40 dakika |
| 8 | [Konu 8: Önyargı (bias) tespiti: Cinsiyet, yaş, etnik köken](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-8) | [D bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/lab.html#part-d) | **[Durak 8: Alt gruplarda performans: Cinsiyet ve yaş](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-8)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-8-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-8-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-8-app) | 45 dakika |
| 9 | [Konu 9: Hukuki ve etik çerçeve (GDPR, KVKK)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-9) |  |  | 25 dakika |
| 10 | [Konu 10: YZ aracının yazdığı açıklama kodunun denetlenmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-10) | [E bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/lab.html#part-e) |  | 25 dakika |
| 11 | Öz değerlendirme, yansıtma ve öğrenme günlüğünün dışa aktarılması | [*Kendini sına* sekmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/lab.html#check) | | 20 dakika |
| | **Haftanın projesi dışında toplam** | | | **7 saat** |
| 12 | [Haftanın projesi](#haftan%C4%B1n-projesi-grad-cam-ile-ekokardiyografi-modelinin-nereye-bakt%C4%B1%C4%9F%C4%B1n%C4%B1-g%C3%B6rselle%C5%9Ftirme-ve-uzman-yorumuyla-kar%C5%9F%C4%B1la%C5%9Ft%C4%B1rma) | | [Python Notebook'ta proje](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=project) · [Proje promptu](PROMPTLAR.md#haftan%C4%B1n-projesi-grad-cam-ile-ekokardiyografi-modelinin-nereye-bakt%C4%B1%C4%9F%C4%B1n%C4%B1-g%C3%B6rselle%C5%9Ftirme-ve-uzman-yorumuyla-kar%C5%9F%C4%B1la%C5%9Ft%C4%B1rma) | yaklaşık 3 saat |

## Haftanın veri setleri

Haftada dört veri seti kullanılmaktadır. Ders sayfasında her biri bir veri kutusunda tanıtılmaktadır; ilk sütundaki adlar bu kutulara gitmektedir. CAMUS görüntüleri depoda saklanmamaktadır: Python Notebook bunları eğitimin dosya listesiyle Human Heart Project veritabanından indirmektedir (yaklaşık 227 MB). Öteki dosyaların hepsi depoda yer almaktadır.

| Veri seti | Türü ve boyutu | Kullanıldığı yer | Dosyalar | Lisans |
|---|---|---|---|---|
| [UCI Heart Disease koleksiyonunun Cleveland verisi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#data-cleveland) | Herkese açık; koroner anjiyografiye gönderilen 303 hasta, 14 değişken | Konu 1-3 (Durak 1-3) | [processed.cleveland.data](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/uci-heart-disease/processed.cleveland.data) | CC BY 4.0 |
| [CAMUS](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#data-camus) | Herkese açık; 300 hastanın uzman sınırları ve EF değerleriyle apikal 2CH ve 4CH görüntüleri | Konu 4 (Durak 4) ve haftanın projesi | [camus_files.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/camus/camus_files.csv) (dosya listesi) | CC BY-NC-SA 4.0 |
| [Sanal kliniğin kayıt sistemi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#data-registry) | Sentetik; 2. haftanın dokuz klinik faktör ve KAH içeren 2.000 hastalık kayıt sistemi | Konu 5 ve 7 (Durak 5 ve 7) | [registry_2000.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/registry_2000.csv) | CC BY 4.0 |
| [Sanal kliniğin göğüs ağrısı ünitesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#data-chest-pain) | Sentetik; A hastanesinde 4.000, B hastanesinde 1.000 başvuru | Konu 6 ve 8 (Durak 6 ve 8) | [presentations_A.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/chest-pain/presentations_A.csv) · [presentations_B.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/chest-pain/presentations_B.csv) | CC BY 4.0 |

<table>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_a_bolumu_shapley.png" alt="Etkileşimli lab, A bölümü: 172 numaralı hastanın üç değişkeninin, katılabilecekleri altı sıradan hesaplanan Shapley değerleri ve toplamlarının tahmine eşit olduğunun kontrolü." width="100%"></td><td width="50%"><img src="ekran-goruntuleri/defter_grad_cam.png" alt="Python Notebook, 4. durak: Ağın en yüksek olasılıkla işaretlediği test görüntüsünün Grad-CAM haritası, diyastol sonu ve sistol sonu kareler üzerinde uzman sınırıyla birlikte. Görüntüler: CAMUS, CC BY-NC-SA 4.0." width="100%"></td></tr>
<tr><td>Etkileşimli lab, A bölümü: 172 numaralı hastanın üç değişkeninin, katılabilecekleri altı sıradan hesaplanan Shapley değerleri ve toplamlarının tahmine eşit olduğunun kontrolü.</td><td>Python Notebook, 4. durak: Ağın en yüksek olasılıkla işaretlediği test görüntüsünün Grad-CAM haritası, diyastol sonu ve sistol sonu kareler üzerinde uzman sınırıyla birlikte. Görüntüler: CAMUS, CC BY-NC-SA 4.0.</td></tr>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_d_bolumu_izlem.png" alt="Etkileşimli lab, D bölümü: A hastanesinin test başvurularında taburculuk eşiğindeki alt gruplar ve B hastanesinde geliş sırasıyla gözlenen eksi beklenen olaylar, sabit terim güncellemesiyle birlikte." width="100%"></td><td width="50%"><img src="sekiller/w09_scene.png" alt="Ders sayfası, 3B sahne: 172 numaralı hastanın göğüs ağrısı tipi, efor anjinası ve cinsiyetinden oluşan sekiz koalisyon bir küpün köşeleridir. Boş köşeden dolu köşeye giden her yol, değişkenlerin katılabileceği bir sıradır." width="100%"></td></tr>
<tr><td>Etkileşimli lab, D bölümü: A hastanesinin test başvurularında taburculuk eşiğindeki alt gruplar ve B hastanesinde geliş sırasıyla gözlenen eksi beklenen olaylar, sabit terim güncellemesiyle birlikte.</td><td>Ders sayfası, 3B sahne: 172 numaralı hastanın göğüs ağrısı tipi, efor anjinası ve cinsiyetinden oluşan sekiz koalisyon bir küpün köşeleridir. Boş köşeden dolu köşeye giden her yol, değişkenlerin katılabileceği bir sıradır.</td></tr>
</table>

## Haftanın projesi: Grad-CAM ile ekokardiyografi modelinin nereye baktığını görselleştirme ve uzman yorumuyla karşılaştırma

Sanal kliniğin 9. aşamasında bir kalite ve güvenlik kurulu oluşturulmaktadır: Kurul, bir model hastalara ulaşmadan önce modelin ne kadar doğru olduğunu ve kararlarını neye dayandırdığını incelemektedir. Bu projede kurul, 4. konudaki ekokardiyografi ağını incelemektedir. Ağın doğruluğu görüntü ve hasta düzeyinde aralıklarıyla ölçülmekte, 100 test görüntüsünün Grad-CAM haritaları uzmanların çizdiği sınırlarla karşılaştırılmakta, ağın ağırlıkları rastgele değiştirildikten sonra haritalar yeniden hesaplanmakta ve haftanın vakasının iki görüntüsü tek tek okunmaktadır.

> **Haftanın vakası.** CAMUS test kümesindeki patient0051, 51 yaşında bir erkektir. Biplan yöntemle ölçülen ejeksiyon fraksiyonu yüzde 29'dur; iki apikal görüntünün kalitesi de iyi olarak işaretlenmiştir. Ağ iki görüntüde de yüzde 45'in altında bir ejeksiyon fraksiyonu tahmin etmektedir. Ağın bu kararı verirken baktığı yer, uzmanın çizdiği sınırla karşılaştırıldığında kurulun bu karara güvenmesi için yeterli midir?

<p align="center"><img src="sekiller/w09_story.png" alt="Kalite ve güvenlik kurulunda haftanın vakası" width="100%"></p>

*Ders sayfasının [haftanın projesi bölümündeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#weekly-project) 3B animasyonda vaka adım adım izlenmektedir.*

**Ne yapılacak?** Kurulun uygulamasını Python Notebook'taki proje promptuyla ya da 4. durağın kodlarıyla adım adım kurunuz ve çalıştırınız. Ardından [rapor şablonuyla](../sablonlar/Rapor_Sablonu.docx) yazacağınız bir ya da iki sayfalık bir raporda beş soruyu cevaplayınız: Ağın test AUC değeri görüntü ve hasta düzeyinde aralıklarıyla nedir? Haritaların ağırlığının ne kadarı uzman sınırının içine düşmektedir ve bu pay düşük ve normal EF'de, doğru ve yanlış tahminlerde ve üç görüntü kalitesinde nasıl değişmektedir? Son bloğu ya da bütün katmanları rastgele ağırlıklar alan kopyaların haritaları eğitilmiş ağınkine ne kadar benzemektedir? patient0051'in iki görüntüsünde harita nereye bakmaktadır? Kurul için yarım sayfada, bu haritaların neyi destekleyebildiğini ve neyi destekleyemediğini nasıl anlatırsınız? Haftanın YZ kullanım günlüğünü de rapora ekleyiniz.

**Ne teslim edilecek?** Projenin kodunu ve çıktılarını içeren Python Notebook, rapor ve YZ kullanım günlüğü teslim edilecektir.

**Prompt ve kod.** Projenin promptu [PROMPTLAR.md](PROMPTLAR.md#haftan%C4%B1n-projesi-grad-cam-ile-ekokardiyografi-modelinin-nereye-bakt%C4%B1%C4%9F%C4%B1n%C4%B1-g%C3%B6rselle%C5%9Ftirme-ve-uzman-yorumuyla-kar%C5%9F%C4%B1la%C5%9Ft%C4%B1rma) dosyasında, projenin tam kodu ise Python Notebook'un sonunda, açılıp görülebilen bir hücrede yer almaktadır. [Projeyi Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=project).

**Teslim.** Haftanın projesi, 10. haftanın oturumundan önce utkukose@sdu.edu.tr ya da utkukose@gmail.com adresine e-postayla gönderilmelidir. E-postaya «Ne teslim edilecek?» başlığında sayılan dosyalar ve etkileşimli labdan dışa aktarılan öğrenme günlüğü eklenmelidir. Haftalık projeler değerlendirmenin yüzde 40'ını oluşturmaktadır; değerlendirme ölçütleri izlencede yer almaktadır.

## Öğrenme çıktıları

Haftanın sonunda katılımcıların yorumlanabilir bir model ile sonradan yapılan bir açıklama arasındaki farkı ve yerel ile genel açıklamayı açıklayabilmeleri beklenmektedir. Shapley değerlerini koalisyonlardan tek tek hesaplayabilmeli, arka planın ve kukla sütunların açıklamayı nasıl etkilediğini gösterebilmeli ve lojistik regresyonun kapalı formunu kullanabilmelidirler. LIME'ı komşu sayısı, çekirdek genişliği ve seed değerleri üzerindeki yayılımıyla çalıştırabilmeli, bir evrişimli ağın Grad-CAM haritasını hesaplayıp uzman sınırıyla karşılaştırabilmeli ve haritayı rastgeleleştirilmiş ağlarla sağlamlık testinden geçirebilmelidirler. Bir alan sınıflandırıcısıyla iki hastanenin girdilerini karşılaştırabilmeli, gözlenen eksi beklenen olayları bir bantla izleyebilmeli, kalibrasyonu ve güven skorunu seçici tahminde kullanabilmeli ve bir modelin başarımını alt gruplarda Wilson aralıklarıyla bildirebilmelidirler. Son olarak bir modelin KVKK, GDPR, MDR ve AB Yapay Zekâ Tüzüğü karşısındaki konumunu tarif edebilmeli ve bir YZ aracının yazdığı açıklama kodunu yedi soruyla denetleyebilmelidirler.

## Oturumun eğitim akışı

Oturumun dört saati, konuların sırasını izleyen aşağıdaki plana göre işlenmektedir.

| Süre | Etkinlik |
|---|---|
| 0:00-0:10 | Sanal kliniğin bu haftaki aşaması kısaca tanıtılmaktadır. Python Notebook Google Colab'da açılmakta ve kurulum hücresi çalıştırılmaktadır. |
| 0:10-0:30 | Konu 1'de kara kutu problemi, yorumlanabilir modeller ve sonradan yapılan açıklamalar anlatılmaktadır. Ardından 1. durak çalışılmaktadır. |
| 0:30-0:55 | Konu 2'de Shapley değerleri, koalisyonlar, arka plan ve lojistik regresyonun kapalı formu anlatılmaktadır. Ardından etkileşimli labın A bölümü ve 2. durak çalışılmaktadır. |
| 0:55-1:15 | Konu 3'te LIME, çekirdek genişliği ve kararlılık anlatılmaktadır. Ardından etkileşimli labın B bölümü ve 3. durak çalışılmaktadır. |
| 1:15-1:40 | Konu 4'te Grad-CAM ve rastgeleleştirmeyle yapılan sağlamlık testleri anlatılmaktadır. Ardından etkileşimli labın C bölümü ve 4. durak çalışılmaktadır. |
| 1:40-1:50 | Ara verilmektedir. |
| 1:50-2:15 | Konu 5'te kayıt sistemindeki KAH modelinde LDL, yaş ve EF'nin Shapley değerlerinin karşılaştırıldığı mini proje ele alınmaktadır. Ardından 5. durak çalışılmaktadır. |
| 2:15-2:40 | Konu 6'da distribüsyon kayması, alan sınıflandırıcısı ve gözlenen eksi beklenen olaylarla izlem anlatılmaktadır. Ardından 6. durak çalışılmaktadır. |
| 2:40-3:00 | Konu 7'de kalibrasyon, güven skoru ve seçici tahmin anlatılmaktadır. Ardından 7. durak çalışılmaktadır. |
| 3:00-3:25 | Konu 8'de alt gruplarda başarım, adalet ölçütleri ve duyarsızlıkla adalet anlatılmaktadır. Ardından etkileşimli labın D bölümü ve 8. durak çalışılmaktadır. |
| 3:25-3:40 | Konu 9'da KVKK, GDPR, MDR ve AB Yapay Zekâ Tüzüğü'nün çerçevesi ele alınmaktadır. |
| 3:40-3:55 | Konu 10'da bir YZ aracının yazdığı açıklama kodunun denetlenmesi ve haftanın makalesi ele alınmaktadır. Ardından etkileşimli labın E bölümü çalışılmaktadır. |
| 3:55-4:00 | Haftanın projesi olan Grad-CAM haritalarının uzman sınırlarıyla karşılaştırılması tanıtılmaktadır. |

## Kendi verinizle

Python Notebook, haftanın yöntemleriyle bir modelin kendi kurumunuzda nasıl incelenebileceğini anlatan bir bölümle sona ermektedir. Bölümde kurumun görüntüleme sisteminden apikal görüntülerin diyastol sonu ve sistol sonu karelerinin dışa aktarılması, uzman ölçümlerinin modelin tahmini görülmeden çizilmesi, hem DICOM başlıklarını hem de görüntünün üstüne yazılmış metinleri kapsayan kimliksizleştirme ve alt grup analizleri için cinsiyetin ve yaşın aynı anahtarla birleştirilmesi ele alınmaktadır. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmeli, Colab'a, başka bir bulut hizmetine ya da bir YZ aracına yüklenmemelidir. [Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=own-data).

## İsteğe bağlı araştırma ödevi

PubMed'de, 2020 ya da sonrasında yayımlanmış ve kardiyolojide bir yapay zekâ modelini SHAP, LIME, Grad-CAM ya da benzeri bir yöntemle açıklayan bir çalışma bulunuz. Çalışmayı yarım sayfada özetleyiniz. Özette model ve veriler, açıklama yöntemi ile arka planı ya da ayarları, bir sağlamlık testinin ya da uzmanlarla bir karşılaştırmanın yapılıp yapılmadığı, sonuçların cinsiyete ve yaşa göre bildirilip bildirilmediği ve yazarların açıklamadan ne sonuç çıkardığı yer almalıdır. [Haftanın makalesindeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#the-paper-of-the-week) üç soru özetinize yol gösterebilir. Bu ödev notlandırılmamaktadır.

## Gelecek hafta

**[Hafta 10: Klinik karar destek sistemleri (CDSS)](../../tr/hafta-10/README.md)**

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
