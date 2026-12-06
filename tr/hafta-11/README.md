<div align="center">

# Hafta 11: Final projesi ve eğitim sonu

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği

*Sanal klinik, 11. aşama: Katılımcıların klinikleri*

[Eğitim ana sayfası](../../README.tr.md) · [İzlence](../../SYLLABUS.tr.md) · [Kurulum](../../SETUP.tr.md) · [English](../../en/week-11/README.md)

</div>

Haftaya doğrudan başlamak için **[haftanın ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html)**. Haftanın materyalleri, konuların sırası ve haftanın projesi aşağıda yer almaktadır.

## Hafta hakkında

Bu hafta final projelerinin atölyesidir. Haftanın ilk bölümünde bir final projesi, Cleveland verisi üzerindeki örnek bir projeyle baştan sona izlenmektedir: Efor testinden sonra rutin değişkenlerle kurulan bir model koroner anjiyografiyi güvenle önleyebilir mi ve model, yaş, cinsiyet ve göğüs ağrısı tipiyle kurulan referanstan daha iyisini yapabilir mi? Kişinin kendi kliniğinden bir problemin seçilmesi, verinin denetlenmesi ve Riley ve ark.'nın ölçütleriyle büyüklüğünün sınanması, modelin bir referansa karşı seçilmesi, modelin eğitimi, optimizasyonu ve değişkenlerin katkılarıyla açıklanması, bootstrap aralıkları, kalibrasyon, bir dışlama eşiği ve klinik değerlendirmenin aşamaları bu bölümde ele alınmaktadır. Mini projede bu adımlar, raporu TRIPOD+AI'ye uyan tekrar üretilebilir bir pipeline'da birleştirilmektedir. Haftanın ikinci bölümünde final projelerinin sunumları, jürinin ve katılımcıların değerlendirmesi, sertifika töreni ve kardiyoloji AI alanındaki kariyer yolları ve kaynaklar yer almaktadır; bir YZ aracının yazdığı final projesi de yedi soruyla denetlenmektedir. On konunun sekizi, Python Notebook'taki bir durakta Python ile adım adım ya da hazır bir prompt (istem) ile bir yapay zekâ (YZ) aracına yazdırılarak uygulanmaktadır. Haftanın projesinde sanal klinik yerini katılımcıların kliniklerine bırakmaktadır: Her katılımcı final projesini sunmakta ve kendi kliniği için kişisel bir eylem planı yazmaktadır.

Oturum 4 saat sürmektedir. Final projesinin tamamlanması için ayrıca zaman ayrılmalıdır.

## Materyaller

| Materyal | Bağlantı | Ne işe yarar? |
|---|---|---|
| **Ders sayfası** | [Ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html) | Haftanın on konusunun anlatımını içermektedir. Konulardaki kutular etkileşimli labın ilgili bölümlerine, durak kutuları ise Python Notebook'taki uygulamalara yönlendirmektedir. |
| **Formül rehberi** | [Formül rehberini açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/formuller.html) | Ders sayfasındaki her formül daha ayrıntılı açıklanmaktadır: Formülün neyi hesapladığı, nasıl türetildiği ve kaynakları, formülü sayılarla adım adım çözen bir hesaplayıcıyla birlikte verilmektedir. Ders sayfasında her formülün altındaki düğmeyle ilgili bölüm açılmaktadır. |
| **Etkileşimli lab** | [Etkileşimli labı açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/lab.html) | Kod gerektirmeyen A-E bölümlerinden oluşmaktadır. Öz değerlendirme, yansıtma ve öğrenme günlüğü de labda yer almaktadır. |
| **Python Notebook** | [![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb)<br>[Jupyter Notebook için indiriniz (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/tr/hafta-11/NB11_final_projesi_atolyesi.zip) | Python Notebook'ta haftanın üç durağındaki sekiz uygulama ve haftanın projesi yer almaktadır. Her uygulama Python temelleri, Prompt ile uygulama ve Hazır uygulama bölümlerinden oluşmaktadır. |
| **Promptlar** | [PROMPTLAR.md](PROMPTLAR.md) | Python Notebook'taki bütün prompt metinlerini ve düzeltme promptunu içermektedir. GitHub'da her promptun yanında bir kopyalama düğmesi bulunmaktadır. |
| **PDF ders notu** | [Hafta11_Ders_Notlari.pdf](Hafta11_Ders_Notlari.pdf) | Ders sayfasının yazdırılabilir biçimidir. |
| **Final projesi** | [Final projesi sayfası](../final-projesi/README.md) | Final projesinin seçeneklerini, rubriğini ve teslim kurallarını içermektedir. |

## Haftanın akışı

Her konu ders sayfasında okunmakta ve varsa konuya ait etkileşimli lab bölümü yapılmaktadır. Konuların uygulamaları Python Notebook'taki duraklarda yer almaktadır. Her durakta birkaç konunun uygulamaları sırasıyla bulunmaktadır ve ders sayfasında her durak, uygulamalarını içerdiği konulardan sonra gelmektedir. Her uygulama, ders sayfasının durak kutularında kendi rengindeki bir düğmeyle açılan üç bölümden oluşmaktadır. <img src="../../assets/readme/button_basics_tr.png" alt="1 · Python temelleri" height="32" align="absmiddle"> bölümünde uygulamada kullanılan Python yapıları küçük örneklerle öğrenilmektedir. <img src="../../assets/readme/button_prompt_tr.png" alt="2 · Prompt ile uygulama" height="32" align="absmiddle"> bölümünde uygulamanın kodu, hazırlanmış bir promptla bir YZ aracına yazdırılmaktadır. <img src="../../assets/readme/button_ready_tr.png" alt="3 · Hazır uygulama" height="32" align="absmiddle"> bölümünde ise uygulamanın kodunun tamamı adım adım verilmektedir. Her bölüm kendi verisini indirip okuyan bir hücreyle başladığı için tek başına çalıştırılabilmektedir. 9. ve 10. konuların Python Notebook'ta bir uygulaması bulunmamaktadır: Kariyer yolları ve kaynaklar ders sayfasında, bir YZ aracının yazdığı final projesinin denetlenmesi ise ders sayfasında ve etkileşimli labın E bölümünde ele alınmaktadır. Aşağıdaki süreler, haftayı kendi başına çalışan bir katılımcı içindir.

| Adım | Ders sayfası | Etkileşimli lab | Python Notebook | Süre |
|---|---|---|---|---|
| 1 | [Konu 1: Problem seçimi: Kendi kliniğinizden gerçek bir soru](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-1) | [A bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/lab.html#part-a) |  | 20 dakika |
| 2 | [Konu 2: Veri hazırlığı ve model seçimi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-2) | [B bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/lab.html#part-b) |  | 30 dakika |
| 3 | [Konu 3: Model eğitimi, optimizasyonu ve XAI entegrasyonu](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-3) | [C bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/lab.html#part-c) | **[Durak 1: Soru, veri ve model: Örnek final projesinin ilk üç adımı](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1)**<br>1.1 [Soru ve veri: Yapılandırılmış bir soru ve Cleveland verisi](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-1-app)<br>1.2 [Verinin hazırlanması ve modelin seçimi: Denetim, ayırma, örneklem büyüklüğü ve referans](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-2): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-2-app)<br>1.3 [Modelin eğitimi, optimizasyonu ve açıklaması: Ayar, bootstrap ve katkılar](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-3): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-3-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-3-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-3-app) | 1 saat 30 dakika |
| 4 | [Konu 4: Klinik geçerlilik değerlendirme tasarımı](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-4) | [D bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/lab.html#part-d) |  | 30 dakika |
| 5 | [Konu 5: Mini proje: Kişisel/grup final projesi: Gerçek kardiyoloji problemi üzerinde uçtan uca AI pipeline](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-5) |  | **[Durak 2: Klinik geçerlilik ve tekrar üretilebilir pipeline](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-2)**<br>2.1 [Klinik geçerliliğin değerlendirilmesi: Kalibrasyon, dışlama eşiği ve bir dış doğrulamanın büyüklüğü](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-2-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-2-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-2-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-2-1-app)<br>2.2 [Mini proje: Kişisel/grup final projesi: Gerçek kardiyoloji problemi üzerinde uçtan uca AI pipeline](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-2-2): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-2-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-2-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-2-2-app) | 1 saat 5 dakika |
| 6 | [Konu 6: Final proje sunumları (5–7 dakika/kişi)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-6) |  |  | 20 dakika |
| 7 | [Konu 7: Jüri ve katılımcı değerlendirmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-7) |  |  | 15 dakika |
| 8 | [Konu 8: Sertifika töreni](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-8) |  | **[Durak 3: Sunum, değerlendirme ve sertifika](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3)**<br>3.1 [Final projesinin sunumu: Tek sayfalık şekil ve yedi slayt](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-1): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-1-app)<br>3.2 [Jürinin ve katılımcıların değerlendirmesi: Rubrik puanları ve değerlendiriciler arasındaki uyum](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-2): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-2-app)<br>3.3 [Sertifika: Notların ve koşulların hesaplanması](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-3): [Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-3-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-3-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-3-app) | 55 dakika |
| 9 | [Konu 9: Kardiyoloji AI alanında kariyer yolları ve kaynaklar](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-9) |  |  | 30 dakika |
| 10 | [Konu 10: YZ aracının yazdığı final projesinin denetlenmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-10) | [E bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/lab.html#part-e) |  | 45 dakika |
| 11 | Öz değerlendirme, yansıtma ve öğrenme günlüğünün dışa aktarılması | [*Kendini sına* sekmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/lab.html#check) | | 20 dakika |
| | **Haftanın projesi dışında toplam** | | | **7 saat** |
| 12 | [Haftanın projesi](#haftan%C4%B1n-projesi-final-proje-sunumu-ve-klinik-prati%C4%9Fimde-ai-nas%C4%B1l-kullanaca%C4%9F%C4%B1m-ki%C5%9Fisel-eylem-plan%C4%B1) | [D bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/lab.html#part-d) | [Python Notebook'ta proje](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=project) · [Proje promptu](PROMPTLAR.md#haftan%C4%B1n-projesi-final-proje-sunumu-ve-klinik-prati%C4%9Fimde-ai-nas%C4%B1l-kullanaca%C4%9F%C4%B1m-ki%C5%9Fisel-eylem-plan%C4%B1) | final projesiyle birlikte |

## Haftanın veri seti

Haftanın örnek projesinde 1. ve 2. haftalarda kullanılan Cleveland verisi kullanılmaktadır; dosya depoda yer almaktadır (yaklaşık 18 kB). Ders sayfasında veri bir veri kutusunda tanıtılmaktadır; ilk sütundaki ad bu kutuya gitmektedir. Final projelerinde, final projesi sayfasındaki seçeneklerde yer alan veriler kullanılmaktadır.

| Veri seti | Türü ve boyutu | Kullanıldığı yer | Dosya | Lisans |
|---|---|---|---|---|
| [UCI Heart Disease, Cleveland](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#data-cleveland) | Herkese açık; koroner anjiyografiye yönlendirilmiş 303 hasta, 14 sütun | Konu 1-6 (1. ve 2. duraklar, 3.1 uygulaması) ve haftanın projesi | [processed.cleveland.data](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/uci-heart-disease/processed.cleveland.data) | CC BY 4.0 |

<table>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_a_bolumu_kanvas.png" alt="Etkileşimli lab, A bölümü: Final projesinin kanvası; örnek projenin sorusu altı parçasıyla, denetimleriyle ve öneri metni için tek bir blokta." width="100%"></td><td width="50%"><img src="ekran-goruntuleri/defter_tek_sayfa_sekil.png" alt="Python Notebook, 3. durak, 3.1 uygulaması: Örnek projenin tek sayfalık şekli; ROC eğrileri, kazancın bootstrap aralığı, kalibrasyon ve eşiğin test hastalarına etkisi. Veri: UCI Heart Disease, Cleveland, CC BY 4.0." width="100%"></td></tr>
<tr><td>Etkileşimli lab, A bölümü: Final projesinin kanvası; örnek projenin sorusu altı parçasıyla, denetimleriyle ve öneri metni için tek bir blokta.</td><td>Python Notebook, 3. durak, 3.1 uygulaması: Örnek projenin tek sayfalık şekli; ROC eğrileri, kazancın bootstrap aralığı, kalibrasyon ve eşiğin test hastalarına etkisi. Veri: UCI Heart Disease, Cleveland, CC BY 4.0.</td></tr>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_c_bolumu_bootstrap.png" alt="Etkileşimli lab, C bölümü: 76 test hastasında manuel bootstrap; iki modelin AUC farkının histogramı, yüzdelik aralığı ve sıfırın altında kalan pay. Veri: UCI Heart Disease, Cleveland, CC BY 4.0." width="100%"></td><td width="50%"><img src="sekiller/w11_scene.png" alt="Ders sayfası, 3B sahne: Yaşa, en yüksek kalp hızına ve ST çökmesine göre yerleştirilmiş 76 test hastası ve 0,18'lik dışlama eşiğinin altında kalan hastalar. Veri: UCI Heart Disease, Cleveland, CC BY 4.0." width="100%"></td></tr>
<tr><td>Etkileşimli lab, C bölümü: 76 test hastasında manuel bootstrap; iki modelin AUC farkının histogramı, yüzdelik aralığı ve sıfırın altında kalan pay. Veri: UCI Heart Disease, Cleveland, CC BY 4.0.</td><td>Ders sayfası, 3B sahne: Yaşa, en yüksek kalp hızına ve ST çökmesine göre yerleştirilmiş 76 test hastası ve 0,18'lik dışlama eşiğinin altında kalan hastalar. Veri: UCI Heart Disease, Cleveland, CC BY 4.0.</td></tr>
</table>

## Haftanın projesi: Final proje sunumu ve 'Klinik Pratiğimde AI Nasıl Kullanacağım?' kişisel eylem planı

Sanal klinikte 11. aşamada klinik yerini katılımcıların kliniklerine bırakmaktadır: Her final projesi, bir katılımcının kendi kliniğinden gelen bir soruyla kurulan yeni bir birimdir. Projede örnek final projesi uçtan uca çalıştırılmakta, haftanın vakası olan 260 numaralı hastanın sonucu okunmakta, sunum için tek sayfalık bir şekil hazırlanmakta ve kişisel eylem planı yazılmaktadır. Kendi final projenizde de aynı adımlar kendi sorunuz ve verinizle izlenmektedir.

> **Haftanın vakası.** Cleveland verisindeki 260 numaralı hasta, göğüs ağrısı hekimince anjina dışı ağrı olarak sınıflandırılmış 44 yaşında bir kadındır. İstirahat kan basıncı 118 mmHg, kolesterolü 242 mg/dL'dir. Efor testinde kalp hızı dakikada 149'a ulaşmakta, anjina ortaya çıkmamakta ve ST çökmesi neredeyse hiç görülmemektedir (0,3 mm). Verideki bütün hastalar gibi bu hasta da koroner anjiyografiye yönlendirilmiştir. Efor testinden sonra rutin değişkenlerle kurulan bir model bu yönlendirmeyi güvenle önleyebilir mi ve model, hekimin testten önce bildiği yaştan, cinsiyetten ve göğüs ağrısı tipinden daha iyisini yapabilir mi?

<p align="center"><img src="sekiller/w11_story.png" alt="Final sunumunda haftanın vakası" width="100%"></p>

*Ders sayfasının [haftanın projesi bölümündeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#weekly-project) 3B animasyonda örnek projenin final sunumu adım adım izlenmektedir.*

**Ne yapılacak?** Final projenizi [final projesi sayfasındaki](../final-projesi/README.md) seçeneklerden biriyle ve bu haftaki örnek projede izlenen adımlarla tamamlayınız ve oturumda beş ile yedi dakikada sununuz. Ardından [rapor şablonuyla](../sablonlar/Rapor_Sablonu.docx) yazacağınız bir ya da iki sayfalık bir raporda beş soruyu cevaplayınız: Projenizdeki soru altı parçasıyla nedir? Veri denetiminiz ve Riley ve ark.'nın ölçütleri ne göstermektedir? Modeliniz referansa göre ne kazandırmaktadır ve sonuçlarınızın aralıkları nedir? Model neyi kullanmakta, nerede yanılabilmekte ve modelin klinik değerlendirmesinde bir sonraki aşama nedir? Kişisel eylem planınız nedir: Kliniğinizde hangi yapay zekâ kullanımını başlatacaksınız, ilk adımı ne zaman atacaksınız, hangi veriye ve izne ihtiyaç duyacaksınız ve sonucu hangi meslektaşınız denetleyecek? Haftanın YZ kullanım günlüğünü de rapora ekleyiniz.

**Ne teslim edilecek?** Sunumun slaytları oturumdan önce; rapor, projenin kodunu ve çıktılarını içeren Python Notebook ve YZ kullanım günlüğü oturumdan sonraki bir hafta içinde teslim edilecektir.

**Prompt ve kod.** Projenin promptu [PROMPTLAR.md](PROMPTLAR.md#haftan%C4%B1n-projesi-final-proje-sunumu-ve-klinik-prati%C4%9Fimde-ai-nas%C4%B1l-kullanaca%C4%9F%C4%B1m-ki%C5%9Fisel-eylem-plan%C4%B1) dosyasında, projenin tam kodu ise Python Notebook'un sonunda, açılıp görülebilen bir hücrede yer almaktadır. [Projeyi Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=project).

**Teslim.** Slaytlar oturumdan önce, öteki dosyalar oturumdan sonraki bir hafta içinde utkukose@sdu.edu.tr ya da utkukose@gmail.com adresine e-postayla gönderilmelidir. E-postaya etkileşimli labdan dışa aktarılan öğrenme günlüğü de eklenmelidir. Final projesi değerlendirmenin yüzde 40'ını oluşturmaktadır; değerlendirme ölçütleri final projesi sayfasında ve izlencede yer almaktadır.

## Öğrenme çıktıları

Haftanın sonunda katılımcıların kendi kliniklerinden bir soruyu popülasyonu, girdisi, çıktısı, kararı, zamanı ve referansıyla yazabilmeleri beklenmektedir. Bir veri setini herhangi bir modelden önce denetleyebilmeli, büyüklüğünü Riley ve ark.'nın ölçütleriyle sınayabilmeli, bir modeli klinikte zaten kullanılan bir referansa karşı eğitim verisinde seçebilmeli ve ayarlarını çapraz doğrulamayla belirleyebilmelidirler. Test sonuçlarını bootstrap ve Wilson aralıklarıyla raporlayabilmeli, kalibrasyonu sabit ve eğimle değerlendirebilmeli, bir dışlama eşiğini eğitim hastalarında seçebilmeli, modelin neyi kullandığını katkılarla açıklayabilmeli ve modelin yanılabileceği grupları ve klinik değerlendirmesinin bir sonraki aşamasını adlandırabilmelidirler. Son olarak tekrar üretilebilir bir pipeline kurabilmeli, raporunu TRIPOD+AI ile yazabilmeli, sonuçlarını tek sayfalık bir şekil ve yedi slaytla beş ile yedi dakikada sunabilmeli, bir projeyi rubrikle değerlendirebilmeli, bir YZ aracının yazdığı bir final projesini yedi soruyla denetleyebilmeli ve kendi klinikleri için küçük ve denetlenebilir bir eylem planı yazabilmelidirler.

## Oturumun eğitim akışı

Oturumun ilk iki saati final projesinin geliştirilmesine, son iki saati sunumlara, değerlendirmeye ve kapanışa ayrılmaktadır.

| Süre | Etkinlik |
|---|---|
| 0:00-0:10 | Sanal klinikteki son aşama kısaca tanıtılmaktadır. Python Notebook Google Colab'da açılmakta ve kurulum hücresi çalıştırılmaktadır. |
| 0:10-0:20 | Konu 1'de bir final projesinin sorusu ve Cleveland verisi anlatılmaktadır. Ardından etkileşimli labın A bölümü çalışılmaktadır. |
| 0:20-0:35 | Konu 2'de veri denetimi, Riley ve ark.'nın ölçütleri ve referansa karşı model seçimi anlatılmaktadır. Ardından etkileşimli labın B bölümü çalışılmaktadır. |
| 0:35-1:20 | Konu 3'te modelin eğitimi, optimizasyonu, bootstrap ve katkılar anlatılmaktadır. Ardından etkileşimli labın C bölümü ve Python Notebook'taki 1. durağın üç uygulaması çalışılmaktadır. |
| 1:20-1:35 | Konu 4'te kalibrasyon, dışlama eşiği ve klinik değerlendirmenin aşamaları anlatılmaktadır. Ardından etkileşimli labın D bölümü çalışılmaktadır. |
| 1:35-2:00 | Konu 5'te tekrar üretilebilir pipeline ve TRIPOD+AI ile raporlama ele alınmaktadır. Ardından Python Notebook'taki 2. durağın iki uygulaması çalışılmaktadır. |
| 2:00-2:10 | Ara verilmektedir. |
| 2:10-3:10 | Konu 6'da final projeleri sunulmaktadır: Her sunum beş ile yedi dakika sürmekte, ardından üç dakikalık sorular gelmektedir. Python Notebook'taki 3.1 uygulaması sunumların hazırlığı için oturumdan önce çalışılmaktadır. |
| 3:10-3:25 | Konu 7'de jüri ve katılımcılar sunumları rubrikle değerlendirmektedir. Ardından Python Notebook'taki 3.2 uygulaması çalışılmaktadır. |
| 3:25-3:35 | Konu 9'da kardiyoloji AI alanındaki kariyer yolları ve kaynaklar ele alınmaktadır. |
| 3:35-3:45 | Konu 10'da bir YZ aracının yazdığı final projesinin denetlenmesi ve haftanın makalesi ele alınmaktadır. Ardından etkileşimli labın E bölümü çalışılmaktadır. |
| 3:45-4:00 | Konu 8'deki koşullarla sertifika töreni yapılmakta ve Python Notebook'taki 3.3 uygulaması çalışılmaktadır. Oturum, her katılımcının kişisel eylem planını tek bir cümleyle söylemesiyle kapanmaktadır. |

## Kendi verinizle

Python Notebook, kendi kliniğinizden bir final projesine geçişi anlatan bir bölümle sona ermektedir. Kendi kliniğinizdeki verilerle yapılan bir final projesinde, örnek projenin adımları iki ekle izlenmektedir: Verinin kurumdan çıkmaması ve her adımın kurum kurallarına uyması. Bir model kurulmadan önce veri denetlenmelidir: Eksik değerler, yinelenen hastalar, sonlanımın payı ve verinin Riley ve ark.'nın ölçütleri karşısındaki büyüklüğü. Bölümdeki hücre bu denetimi bir CSV dosyası üzerinde yapmaktadır. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmeli, Colab'a, başka bir bulut hizmetine ya da bir YZ aracına yüklenmemelidir. [Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=own-data).

## İsteğe bağlı araştırma ödevi

PubMed'de, 2020 ya da sonrasında yayımlanmış, kardiyovasküler bir tahmin modelini bildiren ve TRIPOD ya da TRIPOD+AI'ye atıf yapan bir çalışma bulunuz. Çalışmayı TRIPOD+AI'deki beş maddeyle denetleyiniz: Verinin kaynağı, çalışmanın büyüklüğü, eksik değerlerin ele alınışı, aralıklarıyla birlikte başarım ölçüleri ve kalibrasyon. Çalışmanın neyi iyi raporladığını ve neyin eksik kaldığını yarım sayfada özetleyiniz. Bu ödev notlandırılmamaktadır ve final projesinin raporunun yazılmasına yardımcı olmaktadır.

## Eğitimden sonra

Materyaller eğitimden sonra da açık kalmaktadır. Her hafta, haftanın akışı izlenerek yeniden çalışılabilmekte, eğitim de alandaki güncel gelişmelere göre güncellenmektedir. Ayrıntılar için [eğitim planına](../../README.tr.md#on-bir-hafta) bakabilirsiniz.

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
