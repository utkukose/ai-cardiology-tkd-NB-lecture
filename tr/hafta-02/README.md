<div align="center">

# Hafta 2: Makine öğrenmesi temelleri

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği

*Sanal klinik, 2. aşama: Risk polikliniği*

[Eğitim ana sayfası](../../README.tr.md) · [İzlence](../../SYLLABUS.tr.md) · [Kurulum](../../SETUP.tr.md) · [English](../../en/week-02/README.md)

</div>

Haftaya doğrudan başlamak için **[haftanın ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html)**. Haftanın materyalleri, konuların sırası ve haftanın projesi aşağıda yer almaktadır.

## Hafta hakkında

Bu haftada makine öğrenmesinin ilk modelleri kurulmaktadır. İlk bölümde Cleveland verisi ve 2.000 hastaya ulaşan sanal klinikteki hasta kaydı üzerinde sınıflandırma ve regresyonla çalışılmaktadır. Bu bölümde scikit-learn'ün modelleme pipeline'ı, koroner arter hastalığı (KAH) riski için lojistik regresyon, karışıklık matrisi, ROC eğrisi ve çapraz doğrulama, karar ağacı ve random forest işlenmekte ve Cleveland verisiyle bir mini proje yapılmaktadır. İkinci bölümde kalp yetersizliği olan hastaların alt grupları k-means ile aranmakta, t-SNE ve UMAP haritalarında gösterilmekte, Kaplan-Meier eğrileriyle zaman içinde izlenmekte, nadir bir sonuç için de sınıf ağırlıkları ve SMOTE kullanılmaktadır. Her konu, Python Notebook'taki bir durakta Python ile adım adım ya da hazır bir prompt (istem) ile bir yapay zekâ (YZ) aracına yazdırılarak uygulanmaktadır. Haftanın projesinde sanal klinikte risk polikliniği açılmaktadır.

Oturum 4 saat sürmektedir. Haftanın projesi için yaklaşık 3 saat ayrılmalıdır.

## Materyaller

| Materyal | Bağlantı | Ne işe yarar? |
|---|---|---|
| **Ders sayfası** | [Ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html) | Haftanın on konusunun anlatımını içermektedir. Konulardaki kutular etkileşimli labın ilgili bölümlerine, durak kutuları ise Python Notebook'taki uygulamalara yönlendirmektedir. |
| **Formül rehberi** | [Formül rehberini açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/formuller.html) | Ders sayfasındaki her formül daha ayrıntılı açıklanmaktadır: Formülün neyi hesapladığı, nasıl türetildiği ve kaynakları, formülü sayılarla adım adım çözen bir hesaplayıcıyla birlikte verilmektedir. Ders sayfasında her formülün altındaki düğmeyle ilgili bölüm açılmaktadır. |
| **Etkileşimli lab** | [Etkileşimli labı açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/lab.html) | Kod gerektirmeyen A-E bölümlerinden oluşmaktadır. Öz değerlendirme, yansıtma ve öğrenme günlüğü de labda yer almaktadır. |
| **Python Notebook** | [![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb)<br>[Jupyter Notebook için indiriniz (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.zip) | Python Notebook'ta haftanın üç durağındaki sekiz uygulama ve haftanın projesi yer almaktadır. Her uygulama Python temelleri, Prompt ile uygulama ve Hazır uygulama olmak üzere üç bölümden oluşmaktadır. Python Notebook, Google Colab'da kurulum gerektirmeden ya da [kurulum sayfasında](../../SETUP.tr.md) anlatıldığı gibi kendi bilgisayarınızda çalıştırılabilmektedir. |
| **Promptlar** | [PROMPTLAR.md](PROMPTLAR.md) | Python Notebook'taki bütün prompt metinlerini ve düzeltme promptunu içermektedir. GitHub'da her promptun yanında bir kopyalama düğmesi bulunmaktadır. |
| **PDF ders notu** | [Hafta02_Ders_Notlari.pdf](Hafta02_Ders_Notlari.pdf) | Ders sayfasının yazdırılabilir biçimidir. |

## Haftanın akışı

Her konu ders sayfasında okunmakta ve varsa konuya ait etkileşimli lab bölümü yapılmaktadır. Konuların uygulamaları Python Notebook'taki duraklarda yer almaktadır. Her durakta birkaç konunun uygulamaları sırasıyla bulunmaktadır ve ders sayfasında her durak, uygulamalarını içerdiği konulardan sonra gelmektedir. Her uygulama, ders sayfasının durak kutularında kendi rengindeki bir düğmeyle açılan üç bölümden oluşmaktadır. <img src="../../assets/readme/button_basics_tr.png" alt="1 · Python temelleri" height="32" align="absmiddle"> bölümünde uygulamada kullanılan Python yapıları küçük örneklerle öğrenilmektedir. <img src="../../assets/readme/button_prompt_tr.png" alt="2 · Prompt ile uygulama" height="32" align="absmiddle"> bölümünde uygulamanın kodu, hazırlanmış bir promptla bir YZ aracına yazdırılmaktadır. <img src="../../assets/readme/button_ready_tr.png" alt="3 · Hazır uygulama" height="32" align="absmiddle"> bölümünde ise uygulamanın kodunun tamamı adım adım verilmektedir. Her bölüm kendi verisini indirip okuyan bir hücreyle başladığı için tek başına çalıştırılabilmektedir. Aşağıdaki süreler, haftayı kendi başına çalışan bir katılımcı içindir.

| Adım | Ders sayfası | Etkileşimli lab | Python Notebook | Süre |
|---|---|---|---|---|
| 1 | [Konu 1: scikit-learn ile modelleme pipeline'ı](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-1) |  |  | 15 dakika |
| 2 | [Konu 2: Lojistik regresyon: KAH riskinin tahmini](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-2) | [A bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/lab.html#part-a) |  | 15 dakika |
| 3 | [Konu 3: Çapraz doğrulama, ROC-AUC; duyarlılık ve özgüllüğün yorumu](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-3) | [B bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/lab.html#part-b) |  | 20 dakika |
| 4 | [Konu 4: Mini proje: Cleveland Heart Disease veri setiyle KAH tahmin modeli, ROC eğrisi ve AUC analizi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-4) |  | **[Durak 1: Mini proje: KAH tahmin modeli, ROC eğrisi ve AUC](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1)**<br>1.1 [Cleveland verisinin model için hazırlanması](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-1-app)<br>1.2 [Kayıt verisiyle KAH modeli](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-2): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-2-app)<br>1.3 [KAH modelinin değerlendirilmesi](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-3): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-3-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-3-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-3-app)<br>1.4 [Mini proje: Cleveland verisiyle KAH modeli](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-4): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-4-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-4-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-4-app) | 1 saat 30 dakika |
| 5 | [Konu 5: Karar ağacı ile random forest karşılaştırması](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-5) |  |  | 15 dakika |
| 6 | [Konu 6: Dengesiz veriyle başa çıkma (SMOTE)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-6) |  | **[Durak 2: Bir modelin doğru biçimde sınanması](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-2)**<br>2.1 [Bir karar ağacı ve bir random forest](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-2-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-2-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-2-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-2-1-app)<br>2.2 [Nadir bir sonuç: 12 ay içindeki olay](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-2-2): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-2-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-2-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-2-2-app) | 45 dakika |
| 7 | [Konu 7: k-means ile hasta alt gruplarının bulunması](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-7) | [C bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/lab.html#part-c) |  | 20 dakika |
| 8 | [Konu 8: UMAP / t-SNE görselleştirmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-8) |  |  | 10 dakika |
| 9 | [Konu 9: Sağkalım analizi (survival analysis): Kaplan-Meier eğrisi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-9) | [D bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/lab.html#part-d) |  | 15 dakika |
| 10 | [Konu 10: YZ aracının kurduğu modelin denetlenmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-10) | [E bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/lab.html#part-e) | **[Durak 3: Alt gruplar ve sağkalım](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-3)**<br>3.1 [Kalp yetersizliğinin alt grupları ve haritaları](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-3-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-3-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-3-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-3-1-app)<br>3.2 [Kalp yetersizliğinin Kaplan-Meier eğrileri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-3-2): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-3-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-3-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-3-2-app) | 55 dakika |
| 11 | Öz değerlendirme, yansıtma ve öğrenme günlüğünün dışa aktarılması | [*Kendini sına* sekmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/lab.html#check) | | 20 dakika |
| | **Haftanın projesi dışında toplam** | | | **5 saat 20 dakika** |
| 12 | [Haftanın projesi](#haftan%C4%B1n-projesi-risk-poliklini%C4%9Fi) | | [Python Notebook'ta proje](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=project) · [Proje promptu](PROMPTLAR.md#haftan%C4%B1n-projesi-risk-poliklini%C4%9Fi) | yaklaşık 3 saat |

## Haftanın veri setleri

Haftada dört veri seti kullanılmaktadır. Ders sayfasında her veri seti, ilk kullanıldığı yerde içeriğini gösteren tablolarla birlikte bir veri kutusunda tanıtılmaktadır; tablonun ilk sütunundaki adlar bu kutulara bağlantı vermektedir.

| Veri seti | Türü ve boyutu | Kullanıldığı yer | Dosyalar | Lisans |
|---|---|---|---|---|
| [UCI Heart Disease koleksiyonundaki Cleveland verisi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#data-cleveland) | Gerçek hastalar; 303 hasta, 14 sütun | Konu 1 (1.1 uygulaması), 4. konudaki mini proje (1.4 uygulaması) ve 5. konudaki karşılaştırma (2.1 uygulaması) | [data/uci-heart-disease/processed.cleveland.data](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/uci-heart-disease/processed.cleveland.data) | CC BY 4.0 |
| [Sanal klinikteki 2.000 hastalık kayıt](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#data-registry2000) | Sentetik; 2.000 hasta, 39 sütun | Konu 2, 3 ve 5-9 (1.2, 1.3, 2.1, 2.2, 3.1 ve 3.2 uygulamaları) ve haftanın projesi; Konu 7-9'da kayıttaki kalp yetersizliği olan 407 hasta kullanılmaktadır | [data/virtual-clinic/registry_2000.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/registry_2000.csv) | CC BY 4.0 |
| [Kaydın izlem verisi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#data-followup) | Sentetik; 2.000 hasta, 4 sütun | Konu 6 ve 9 (2.2 ve 3.2 uygulamaları) ve haftanın projesi | [data/virtual-clinic/followup.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/followup.csv) | CC BY 4.0 |
| [Kalp yetersizliği hastalarının fenogrupları](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#data-project) | Sentetik; 407 hasta, 2 sütun | Haftanın projesi | [data/virtual-clinic/phenogroups.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/phenogroups.csv) | CC BY 4.0 |

<table>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_b_bolumu_esik.png" alt="Etkileşimli lab, B bölümü: Kayıt modelinin sınandığı 600 test hastası, KAH olasılıklarına göre iki şerit üzerinde yer almaktadır. En büyük Youden indeksinin eşiği, karışıklık matrisini ve ROC eğrisi üzerindeki noktayı belirlemektedir." width="100%"></td><td width="50%"><img src="ekran-goruntuleri/defter_kaplan_meier.png" alt="Python Notebook, 3. durak, 3.2 uygulaması, Python temelleri: Kayıttaki HFrEF ve HFpEF hastalarının Kaplan-Meier eğrileri, lifelines ile güven bantlarıyla birlikte çizilmektedir." width="100%"></td></tr>
<tr><td>Etkileşimli lab, B bölümü: Kayıt modelinin sınandığı 600 test hastası, KAH olasılıklarına göre iki şerit üzerinde yer almaktadır. En büyük Youden indeksinin eşiği, karışıklık matrisini ve ROC eğrisi üzerindeki noktayı belirlemektedir.</td><td>Python Notebook, 3. durak, 3.2 uygulaması, Python temelleri: Kayıttaki HFrEF ve HFpEF hastalarının Kaplan-Meier eğrileri, lifelines ile güven bantlarıyla birlikte çizilmektedir.</td></tr>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_c_bolumu_k_ortalamalar_3b.png" alt="Etkileşimli lab, C bölümü: k-means, kalp yetersizliği olan 407 hastada, üç standartlaştırılmış değişkenin oluşturduğu üç boyutlu bir uzayda adım adım çalıştırılmaktadır; panelde WCSS değeri, siluet değeri ve gizli fenogruplarla uyum görülmektedir." width="100%"></td><td width="50%"><img src="sekiller/w02_scene.png" alt="Ders sayfası, 3B sahne: Haftanın vakası VC-0303, k-means'in LVEF, E/e' ve TAPSE uzayında üç küme bulmasından sonra kalp yetersizliği hastaları arasında görülmektedir." width="100%"></td></tr>
<tr><td>Etkileşimli lab, C bölümü: k-means, kalp yetersizliği olan 407 hastada, üç standartlaştırılmış değişkenin oluşturduğu üç boyutlu bir uzayda adım adım çalıştırılmaktadır; panelde WCSS değeri, siluet değeri ve gizli fenogruplarla uyum görülmektedir.</td><td>Ders sayfası, 3B sahne: Haftanın vakası VC-0303, k-means'in LVEF, E/e' ve TAPSE uzayında üç küme bulmasından sonra kalp yetersizliği hastaları arasında görülmektedir.</td></tr>
</table>

## Haftanın projesi: Risk polikliniği

Sanal klinikte 2. aşamada risk polikliniği açılmaktadır. Kayıtta artık, ekokardiyografik ayrıntıları ve en çok beş yıllık izlem verisiyle birlikte 2.000 hasta bulunmaktadır. Kalp yetersizliği biriminde, kalp yetersizliği olan 407 hastanın ejeksiyon fraksiyonu kategorilerinin ötesinde, seyri farklı alt gruplar oluşturup oluşturmadığı sorulmaktadır. Bu projede sorunun cevabı için, haftanın ikinci bölümündeki konuları bir araya getiren tek bir uygulama kurulmaktadır: Dokuz değişken standartlaştırılmakta ve k-means ile kümelenmekte, kümeler ortalama değerlerine göre adlandırılmakta, kümelerin prognozu Kaplan-Meier eğrileri ve log-rank testleriyle HFrEF ve HFpEF hastalarının prognozuyla karşılaştırılmakta, kümeler de kayıt üretilirken verilere yerleştirilen gizli fenogruplarla karşılaştırılmaktadır. Kalp yetersizliği birimindeki ekran, Python Notebook'taki küçük bir arayüzdür: Listeden bir hasta seçildiğinde ekranda hastanın değerleri, kümesi ve hastanın kümesinin vurgulandığı Kaplan-Meier eğrileri görüntülenmektedir.

> **Haftanın vakası.** HFpEF tanısı olan 79 yaşındaki kadın hasta VC-0303, kalp yetersizliği birimine başvurmuştur. LVEF değeri yüzde 60, eGFR'si 52 mL/dk/1,73 m², NT-proBNP'si 3.515 pg/mL, sol atriyum hacim indeksi ise 45 mL/m²'dir. Bütün HFpEF hastalarının yüzde 78,8'i 24. ayda ölüm ve kalp yetersizliği nedeniyle yatış olmadan yaşamaktadır. Bu prognoz hastaya uymakta mıdır?

<p align="center"><img src="sekiller/w02_story.png" alt="Haftanın vakası kalp yetersizliği biriminde" width="100%"></p>

*Ders sayfasının [haftanın projesi bölümündeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#weekly-project) 3B animasyonda vaka adım adım izlenmektedir.*

**Ne yapılacak?** Kalp yetersizliği birimi için geliştirilen uygulamayı Python Notebook'taki proje promptuyla ya da durakların kodlarıyla adım adım kurunuz ve çalıştırınız. Ardından [rapor şablonuyla](../sablonlar/Rapor_Sablonu.docx) yazacağınız bir ya da iki sayfalık bir raporda dört soruyu cevaplayınız: Kaç küme seçtiniz ve bu sayıyı neye dayanarak belirlediniz? Her kümeyi klinik terimlerle nasıl tanımlarsınız? Kümelerin Kaplan-Meier eğrileri HFrEF ve HFpEF eğrileriyle karşılaştırıldığında ne görülmektedir ve log-rank testleri neyi göstermektedir? Kümeler gizli fenogruplarla ne ölçüde uyuşmaktadır ve VC-0303'e hangi prognoz uymaktadır? Haftanın YZ kullanım günlüğünü de rapora ekleyiniz.

**Ne teslim edilecek?** Projenin kodunu ve çıktılarını içeren Python Notebook, rapor ve YZ kullanım günlüğü teslim edilecektir.

**Prompt ve kod.** Projenin promptu [PROMPTLAR.md](PROMPTLAR.md#haftan%C4%B1n-projesi-risk-poliklini%C4%9Fi) dosyasında, projenin tam kodu ise Python Notebook'un sonunda, açılıp görülebilen bir hücrede yer almaktadır. [Projeyi Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=project).

**Teslim.** Haftanın projesi, 3. haftanın oturumundan önce utkukose@sdu.edu.tr ya da utkukose@gmail.com adresine e-postayla gönderilmelidir. E-postaya «Ne teslim edilecek?» başlığında sayılan dosyalar ve etkileşimli labdan dışa aktarılan öğrenme günlüğü eklenmelidir. Haftalık projeler değerlendirmenin yüzde 40'ını oluşturmaktadır; değerlendirme ölçütleri izlencede yer almaktadır.

## Öğrenme çıktıları

Haftanın sonunda katılımcıların denetimli ve denetimsiz öğrenmeyi, eğitim ve test kümelerini ve aşırı öğrenmeyi açıklayabilmeleri ve eksik değerleri, kukla değişkenleri, standartlaştırmayı ve scikit-learn pipeline'ını kullanarak bir hasta tablosunu bir model için hazırlayabilmeleri beklenmektedir. Doğrusal ve lojistik regresyon kurabilmeli, katsayıları odds oranı olarak yorumlayabilmeli ve bir modeli karışıklık matrisi, duyarlılık, özgüllük, öngörü değerleri, AUC ile birlikte ROC eğrisi ve çapraz doğrulamayla, veri sızıntısından kaçınarak değerlendirebilmelidirler. Bir karar ağacını ve bir random forest modelini aynı hastalarda lojistik regresyonla karşılaştırabilmeli ve Cleveland verisiyle KAH modelini baştan sona kurabilmelidirler. Hasta alt gruplarını k-means ile bulabilmeli, küme sayısını siluet değerine ve klinik anlama göre seçebilmeli ve kümeleri PCA, t-SNE ve UMAP haritalarında gösterebilmelidirler. Son olarak sansürlenmiş hastaları da hesaba katarak Kaplan-Meier eğrilerini çizebilmeli, bu eğrileri log-rank testiyle karşılaştırabilmeli, nadir bir sonuç için kalibrasyonu gözeterek sınıf ağırlıklarını ve SMOTE'u kullanabilmeli ve bir YZ aracının kurduğu modeli dört soruyla denetleyebilmelidirler.

## Oturumun eğitim akışı

Dört saatlik oturum, konuların sırasını izleyen aşağıdaki plana göre yürütülmektedir.

| Süre | Etkinlik |
|---|---|
| 0:00-0:10 | Haftanın konuları ve veri setleri kısaca tanıtılmaktadır. Python Notebook Google Colab'da açılmakta ve kurulum hücresi çalıştırılmaktadır. |
| 0:10-0:30 | Konu 1'de makine öğrenmesi, regresyon ve scikit-learn'ün modelleme pipeline'ı anlatılmaktadır. |
| 0:30-0:50 | Konu 2'de KAH riski için lojistik regresyon anlatılmaktadır. Ardından etkileşimli labın A bölümü çalışılmaktadır. |
| 0:50-1:15 | Konu 3'te karışıklık matrisi, ROC eğrisi, duyarlılık ve özgüllüğün yorumu ve çapraz doğrulama anlatılmaktadır. Ardından etkileşimli labın B bölümü çalışılmaktadır. |
| 1:15-1:45 | Konu 4, Cleveland verisiyle ROC eğrisi ve AUC ile birlikte bir KAH tahmin modelinin kurulduğu mini projedir. Ardından Python Notebook'taki 1. durağın dört uygulaması çalışılmaktadır. |
| 1:45-2:00 | Konu 5'te karar ağacı ile random forest karşılaştırılmaktadır. |
| 2:00-2:10 | Ara verilmektedir. |
| 2:10-2:40 | Konu 6'da dengesiz veri, sınıf ağırlıkları ve SMOTE anlatılmaktadır. Ardından Python Notebook'taki 2. durağın iki uygulaması çalışılmaktadır. |
| 2:40-3:00 | Konu 7 ve 8'de k-means, siluet değeri ve PCA, t-SNE ve UMAP haritaları anlatılmaktadır. Ardından etkileşimli labın C bölümü çalışılmaktadır. |
| 3:00-3:15 | Konu 9'da sansürleme, Kaplan-Meier eğrisi ve log-rank testi anlatılmaktadır. Ardından etkileşimli labın D bölümü çalışılmaktadır. |
| 3:15-3:25 | Konu 10'da bir YZ aracının kurduğu modelin denetlenmesi anlatılmaktadır. Ardından etkileşimli labın E bölümü çalışılmaktadır. |
| 3:25-3:50 | Python Notebook'taki 3. durağın iki uygulaması çalışılmaktadır. |
| 3:50-4:00 | Haftanın projesi olan risk polikliniği tanıtılmaktadır. |

## Kendi verinizle

Python Notebook, haftanın uygulamalarının kendi kurumunuzun verileriyle nasıl çalıştırılabileceğini anlatan bir bölümle sona ermektedir. Bu bölümde anjiyografi sonucunu içeren bir risk faktörü kaydı, ekokardiyografik ölçümlerden oluşan bir tablo ve olay ve son temas tarihlerini içeren bir kohort izlemi ele alınmaktadır. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmeli, Colab'a, başka bir bulut hizmetine ya da bir YZ aracına yüklenmemelidir. [Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=own-data).

## İsteğe bağlı araştırma ödevi

PubMed'de, 2023 ya da sonrasında yayımlanmış ve kalp yetersizliği hastalarının alt gruplarını denetimsiz kümelemeyle bulup sonlanımlarını karşılaştıran bir çalışma bulunuz. Çalışmayı yarım sayfada özetleyiniz; özette hasta grubu, kümelemenin değişkenleri, yöntem ve küme sayısı, sonlanımlar ve bir kısıtlılık yer almalıdır. [Haftanın makalesindeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#the-paper-of-the-week) üç soru özetinize yol gösterebilir. Bu ödev notlandırılmamaktadır.

## Gelecek hafta

**[Hafta 3: Derin öğrenme ve CNN temelleri](../../tr/hafta-03/README.md)**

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
