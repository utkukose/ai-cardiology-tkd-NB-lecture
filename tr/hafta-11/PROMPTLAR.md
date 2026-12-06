# 11. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[11. hafta](README.md) · [English](../../en/week-11/PROMPTS.md)

Bu dosyada 11. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

1. [Bir promptun kullanımı](#bir-promptun-kullan%C4%B1m%C4%B1)
2. [Durak 1: Soru, veri ve model: Örnek final projesinin ilk üç adımı](#durak-1-soru-veri-ve-model-%C3%B6rnek-final-projesinin-ilk-%C3%BC%C3%A7-ad%C4%B1m%C4%B1)
   - [Uygulama 1.1: Soru ve veri: Yapılandırılmış bir soru ve Cleveland verisi](#uygulama-11-soru-ve-veri-yap%C4%B1land%C4%B1r%C4%B1lm%C4%B1%C5%9F-bir-soru-ve-cleveland-verisi)
   - [Uygulama 1.2: Verinin hazırlanması ve modelin seçimi: Denetim, ayırma, örneklem büyüklüğü ve referans](#uygulama-12-verinin-haz%C4%B1rlanmas%C4%B1-ve-modelin-se%C3%A7imi-denetim-ay%C4%B1rma-%C3%B6rneklem-b%C3%BCy%C3%BCkl%C3%BC%C4%9F%C3%BC-ve-referans)
   - [Uygulama 1.3: Modelin eğitimi, optimizasyonu ve açıklaması: Ayar, bootstrap ve katkılar](#uygulama-13-modelin-e%C4%9Fitimi-optimizasyonu-ve-a%C3%A7%C4%B1klamas%C4%B1-ayar-bootstrap-ve-katk%C4%B1lar)
3. [Durak 2: Klinik geçerlilik ve tekrar üretilebilir pipeline](#durak-2-klinik-ge%C3%A7erlilik-ve-tekrar-%C3%BCretilebilir-pipeline)
   - [Uygulama 2.1: Klinik geçerliliğin değerlendirilmesi: Kalibrasyon, dışlama eşiği ve bir dış doğrulamanın büyüklüğü](#uygulama-21-klinik-ge%C3%A7erlili%C4%9Fin-de%C4%9Ferlendirilmesi-kalibrasyon-d%C4%B1%C5%9Flama-e%C5%9Fi%C4%9Fi-ve-bir-d%C4%B1%C5%9F-do%C4%9Frulaman%C4%B1n-b%C3%BCy%C3%BCkl%C3%BC%C4%9F%C3%BC)
   - [Uygulama 2.2: Mini proje: Kişisel/grup final projesi: Gerçek kardiyoloji problemi üzerinde uçtan uca AI pipeline](#uygulama-22-mini-proje-ki%C5%9Fiselgrup-final-projesi-ger%C3%A7ek-kardiyoloji-problemi-%C3%BCzerinde-u%C3%A7tan-uca-ai-pipeline)
4. [Durak 3: Sunum, değerlendirme ve sertifika](#durak-3-sunum-de%C4%9Ferlendirme-ve-sertifika)
   - [Uygulama 3.1: Final projesinin sunumu: Tek sayfalık şekil ve yedi slayt](#uygulama-31-final-projesinin-sunumu-tek-sayfal%C4%B1k-%C5%9Fekil-ve-yedi-slayt)
   - [Uygulama 3.2: Jürinin ve katılımcıların değerlendirmesi: Rubrik puanları ve değerlendiriciler arasındaki uyum](#uygulama-32-j%C3%BCrinin-ve-kat%C4%B1l%C4%B1mc%C4%B1lar%C4%B1n-de%C4%9Ferlendirmesi-rubrik-puanlar%C4%B1-ve-de%C4%9Ferlendiriciler-aras%C4%B1ndaki-uyum)
   - [Uygulama 3.3: Sertifika: Notların ve koşulların hesaplanması](#uygulama-33-sertifika-notlar%C4%B1n-ve-ko%C5%9Fullar%C4%B1n-hesaplanmas%C4%B1)
5. [Haftanın projesi: Final proje sunumu ve 'Klinik Pratiğimde AI Nasıl Kullanacağım?' kişisel eylem planı](#haftan%C4%B1n-projesi-final-proje-sunumu-ve-klinik-prati%C4%9Fimde-ai-nas%C4%B1l-kullanaca%C4%9F%C4%B1m-ki%C5%9Fisel-eylem-plan%C4%B1)
6. [Düzeltme promptu](#d%C3%BCzeltme-promptu)

## Bir promptun kullanımı

| Adım | Ne yapılır? |
|---|---|
| 1. Kopyalayınız | Promptu kopyalayınız ve Google Colab'daki Gemini'ye ya da tarayıcının başka bir sekmesinde açacağınız ChatGPT, Claude, Copilot veya Gemini gibi bir YZ aracına gönderiniz. |
| 2. Yapıştırınız ve çalıştırınız | YZ aracının verdiği kodu Python Notebook'ta promptun altındaki boş hücreye yapıştırınız ve çalıştırınız. Kod, verisini kendisi indirmektedir. |
| 3. Denetleyiniz | Kontrol hücresini çalıştırınız. Hücre, sonucun doğru olup olmadığını yazmaktadır. |
| 4. Düzeltiniz | Kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa düzeltme promptunu gönderiniz. Sonuç yine doğru değilse *Hazır kod* hücresini açıp çalıştırınız. |
| 5. Açıklatınız ve kaydediniz | YZ aracından kodu sade bir dille açıklamasını isteyiniz; kullandığınız aracı, promptu ve neyi denetlediğinizi YZ kullanım günlüğünüze yazınız. |

## Durak 1: Soru, veri ve model: Örnek final projesinin ilk üç adımı

### Uygulama 1.1: Soru ve veri: Yapılandırılmış bir soru ve Cleveland verisi

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-1-prompt) · [Ders sayfasında Konu 1](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-1)

#### Prompt 1.1: Projenin sorusu ve verisi

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. UCI Heart Disease veri setindeki Cleveland dosyasını şu adresten indir; dosya varsa yeniden
indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
Dosyada başlık satırı yoktur ve her satır bir hastadır; sütunlar sırasıyla age, sex (1 erkek, 0
kadın), cp (göğüs ağrısı tipi: 1 tipik anjina, 2 atipik anjina, 3 anjina dışı ağrı, 4 asemptomatik),
trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal ve num'dur ve eksik değerler
soru işaretiyle (?) yazılmıştır. Hastanın numarası, dosyadaki satırlar 0'dan başlayarak
numaralandığında hastanın satır numarasıdır. Hastalık sütunu (disease), num değeri 0'dan büyükse 1,
değilse 0 olsun.
2. Projenin sorusunu question adlı bir sözlükte sakla: Anahtarlar popülasyon, girdi, çıktı, karar,
zaman ve referans olsun. Değerler, efor testinden sonra anjiyografinin ertelenip ertelenmeyeceğine
karar vermek için anjiyografide anlamlı darlık olasılığını tahmin eden bir modeli tarif etsin;
referans, yaş, cinsiyet ve göğüs ağrısı tipiyle elde edilen ön test olasılığı olsun.
3. Bütün hastalarda hastalığın payını prevalence adıyla sakla. Göğüs ağrısı tipine göre (1'den 4'e
sırayla) hasta sayısını ve hastalığın payını, patients ve share sütunlarıyla by_chest_pain adlı bir
tabloda topla. Payı, tabloyu ve sorunun altı parçasını yazdır.
```

**Beklenen sonuç.** Hastalığın payı 139/303, yani 0,459'dur, soru altı parçasıyla yazılmıştır ve asemptomatik hastalarda pay 105/144, yani 0,729'dur (prevalence, question ve by_chest_pain).

### Uygulama 1.2: Verinin hazırlanması ve modelin seçimi: Denetim, ayırma, örneklem büyüklüğü ve referans

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-2)

#### Prompt 1.2: Denetim, ayırma ve model ailesinin seçimi

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Rastgelelik gereken her yerde 2026
sayısını kullan.
1. UCI Heart Disease veri setindeki Cleveland dosyasını şu adresten indir; dosya varsa yeniden
indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
Dosyada başlık satırı yoktur ve her satır bir hastadır; sütunlar sırasıyla age, sex (1 erkek, 0
kadın), cp (göğüs ağrısı tipi: 1 tipik anjina, 2 atipik anjina, 3 anjina dışı ağrı, 4 asemptomatik),
trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal ve num'dur ve eksik değerler
soru işaretiyle (?) yazılmıştır. Hastanın numarası, dosyadaki satırlar 0'dan başlayarak
numaralandığında hastanın satır numarasıdır. Hastalık sütunu (disease), num değeri 0'dan büyükse 1,
değilse 0 olsun.
2. Değişkenler age, sex, trestbps, chol, thalach, exang, oldpeak ve cp olsun; bu sekiz değişkende
eksik değer yoktur ve hiçbir hasta dışarıda bırakılmasın. Göğüs ağrısı tipini veren cp sütununu
gösterge sütunlarına çevir: 2, 3 ve 4 numaralı tiplerin her biri için, hasta o tipteyse 1, değilse 0
olan bir sütun oluştur; 1 numaralı tip başvuru tipi olsun. Böylece sırasıyla age, sex, trestbps,
chol, thalach, exang, oldpeak ve üç gösterge sütunu olmak üzere on sütun elde edilmektedir.
Hastaların yüzde 25'ini, disease oranını koruyarak test kümesine ayır (227 eğitim ve 76 test
hastası) ve hastaların numaralarını koru. Bu sekiz değişkendeki eksik değerlerin sayısını yazdır.
Eğitim ve test hastalarının on sütunlu tablolarını X_train ve X_test adıyla sakla.
3. Yalnızca eğitim hastalarında, beş katlı ve tabakalı bir çapraz doğrulamayla (hastalar katlara
ayrılmadan önce karıştırılsın) üç modelin AUC değerini hesapla ve beş katın ortalamasını al: Yaş,
cinsiyet ve göğüs ağrısı tipinin üç gösterge sütunuyla bir referans lojistik regresyon; on sütunla
bir lojistik regresyon; on sütunla, 300 ağaçlı ve ağaç derinliği en fazla 4 olan bir rastgele orman.
Lojistik regresyonlarda düzenlileştirme için C = 1 kullan ve sütunları her katta, o katın eğitim
hastalarındaki ortalama ve standart sapmayla z değerine çevir. Ortalama AUC değerlerini cv_auc adlı
bir sözlükte reference, logistic ve forest anahtarlarıyla sakla ve yazdır.
```

**Beklenen sonuç.** Hastalar 227 eğitim ve 76 test hastasına ayrılmıştır; lojistik regresyonun çapraz doğrulanmış AUC değeri 0,84 ile 0,90 arasındadır ve referansınkinden yüksektir (X_train, X_test ve cv_auc; eğitimde verilen kodda referans 0,822, lojistik regresyon 0,869, rastgele orman 0,848).

### Uygulama 1.3: Modelin eğitimi, optimizasyonu ve açıklaması: Ayar, bootstrap ve katkılar

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-3-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-3)

#### Prompt 1.3: Son model, kazancın aralığı ve bir hastanın katkıları

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Rastgelelik gereken her yerde 2026
sayısını kullan.
1. UCI Heart Disease veri setindeki Cleveland dosyasını şu adresten indir; dosya varsa yeniden
indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
Dosyada başlık satırı yoktur ve her satır bir hastadır; sütunlar sırasıyla age, sex (1 erkek, 0
kadın), cp (göğüs ağrısı tipi: 1 tipik anjina, 2 atipik anjina, 3 anjina dışı ağrı, 4 asemptomatik),
trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal ve num'dur ve eksik değerler
soru işaretiyle (?) yazılmıştır. Hastanın numarası, dosyadaki satırlar 0'dan başlayarak
numaralandığında hastanın satır numarasıdır. Hastalık sütunu (disease), num değeri 0'dan büyükse 1,
değilse 0 olsun.
2. Değişkenler age, sex, trestbps, chol, thalach, exang, oldpeak ve cp olsun; bu sekiz değişkende
eksik değer yoktur ve hiçbir hasta dışarıda bırakılmasın. Göğüs ağrısı tipini veren cp sütununu
gösterge sütunlarına çevir: 2, 3 ve 4 numaralı tiplerin her biri için, hasta o tipteyse 1, değilse 0
olan bir sütun oluştur; 1 numaralı tip başvuru tipi olsun. Böylece sırasıyla age, sex, trestbps,
chol, thalach, exang, oldpeak ve üç gösterge sütunu olmak üzere on sütun elde edilmektedir.
Hastaların yüzde 25'ini, disease oranını koruyarak test kümesine ayır (227 eğitim ve 76 test
hastası) ve hastaların numaralarını koru.
3. İki lojistik regresyon kur (düzenlileştirme için C = 1): Referans model age, sex ve göğüs ağrısı
tipinin üç gösterge sütunuyla, tam model ise on sütunla kurulsun. Her modelde sütunları eğitim
hastalarındaki ortalama ve standart sapmayla z değerine çevir, modeli eğitim hastalarıyla eğit ve
test hastalarının hastalık olasılıklarını hesapla. Test hastalarındaki AUC değerlerini auc_reference
ve auc_model adıyla sakla.
4. Test hastalarından, hasta sayısı kadar hastayı yerine koyarak çekerek 2.000 bootstrap örneklemi
oluştur; yalnızca hastalığı olan ya da yalnızca hastalığı olmayan hastalardan oluşan örneklemleri
atla. Her örneklemde iki modelin AUC değerini ve farkını (tam model eksi referans) hesapla;
farkların 2,5. ve 97,5. yüzdelikleri, kazancın yüzde 95'lik aralığıdır. Bu iki sayıyı gain_interval
adıyla sakla.
5. Test hastalarından 172 numaralı hasta için her sütunun tam modelin log-odds değerine katkısını
hesapla: Katkı, sütunun z değeri çarpı katsayısıdır. Katkıları sütunların adlarıyla birlikte
contrib_172 adıyla, tam modelin sabit terimini intercept adıyla ve modelin bu hasta için verdiği
olasılığı p_172 adıyla sakla. Sonuçları yazdır.
```

**Beklenen sonuç.** Modelin test AUC değeri 0,92 ile 0,94 arasındadır, kazancın bootstrap aralığı sıfırı içermektedir ve katkılar sabit terimle birlikte 172 numaralı hastanın olasılığını vermektedir (auc_model, gain_interval, contrib_172, intercept ve p_172; eğitimde verilen kodda 0,900 ve 0,931, [−0,020; 0,094], 0,212 log-odds değeri ve 0,553 olasılık).

## Durak 2: Klinik geçerlilik ve tekrar üretilebilir pipeline

### Uygulama 2.1: Klinik geçerliliğin değerlendirilmesi: Kalibrasyon, dışlama eşiği ve bir dış doğrulamanın büyüklüğü

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-4)

#### Prompt 2.1: Eğitim hastalarında seçilen dışlama eşiği ve test sonuçları

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Rastgelelik gereken her yerde 2026
sayısını kullan.
1. UCI Heart Disease veri setindeki Cleveland dosyasını şu adresten indir; dosya varsa yeniden
indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
Dosyada başlık satırı yoktur ve her satır bir hastadır; sütunlar sırasıyla age, sex (1 erkek, 0
kadın), cp (göğüs ağrısı tipi: 1 tipik anjina, 2 atipik anjina, 3 anjina dışı ağrı, 4 asemptomatik),
trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal ve num'dur ve eksik değerler
soru işaretiyle (?) yazılmıştır. Hastanın numarası, dosyadaki satırlar 0'dan başlayarak
numaralandığında hastanın satır numarasıdır. Hastalık sütunu (disease), num değeri 0'dan büyükse 1,
değilse 0 olsun.
2. Değişkenler age, sex, trestbps, chol, thalach, exang, oldpeak ve cp olsun; bu sekiz değişkende
eksik değer yoktur ve hiçbir hasta dışarıda bırakılmasın. Göğüs ağrısı tipini veren cp sütununu
gösterge sütunlarına çevir: 2, 3 ve 4 numaralı tiplerin her biri için, hasta o tipteyse 1, değilse 0
olan bir sütun oluştur; 1 numaralı tip başvuru tipi olsun. Böylece sırasıyla age, sex, trestbps,
chol, thalach, exang, oldpeak ve üç gösterge sütunu olmak üzere on sütun elde edilmektedir.
Hastaların yüzde 25'ini, disease oranını koruyarak test kümesine ayır (227 eğitim ve 76 test
hastası) ve hastaların numaralarını koru.
3. On sütunla bir lojistik regresyon kur (düzenlileştirme için C = 1): Sütunları eğitim
hastalarındaki ortalama ve standart sapmayla z değerine çevir, modeli eğitim hastalarıyla eğit ve
test hastalarının olasılıklarını hesapla.
4. Dışlama eşiği: Bu tam modelle eğitim hastalarında beş katlı ve tabakalı bir çapraz doğrulama yap
(hastalar katlara ayrılmadan önce karıştırılsın, sütunlar her katta o katın eğitim hastalarıyla z
değerine çevrilsin); her eğitim hastasının olasılığı, hastanın bulunmadığı öteki dört katla eğitilen
modelden gelsin. 0,01 ile 0,50 arasında 0,01'lik adımlarla, hastalığı olan eğitim hastalarının en az
yüzde 95'inde bu olasılık eşiğe eşit ya da eşikten büyük olacak biçimde seçilebilecek en yüksek
eşiği bul. Test hastalarında tam modelin olasılığı eşiğin altında kalan hasta dışlanmış sayılsın.
Eşiği threshold adıyla sakla.
5. Test hastalarında TP (dışlanmayan hastalıklı), FN (dışlanan hastalıklı), TN (dışlanan
hastalıksız) ve FP (dışlanmayan hastalıksız) sayılarını hesapla. Sayıları counts adlı bir sözlükte
TP, FN, TN ve FP anahtarlarıyla sakla; duyarlılığın (TP / (TP + FN)) ve negatif öngörü değerinin (TN
/ (TN + FN)) yüzde 95'lik Wilson aralıklarını üç ondalıkla hesapla ve sensitivity_interval ile
npv_interval adıyla sakla. Sonuçları yazdır.
```

**Beklenen sonuç.** Eşik 0,10 ile 0,30 arasındadır, en fazla 2 hasta kaçırılmaktadır, dörtlü tablo 76 hastayı içermektedir ve negatif öngörü değerinin alt sınırı 1'in altındadır (threshold, counts ve npv_interval; eğitimde verilen kodda 0,18, TP 35, FN 0, TN 27, FP 14).

### Uygulama 2.2: Mini proje: Kişisel/grup final projesi: Gerçek kardiyoloji problemi üzerinde uçtan uca AI pipeline

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-5)

#### Prompt 2.2: Tek fonksiyonda bütün proje

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Bütün projeyi, seed değerini alan ve belge metni (docstring) olan tek bir fonksiyonda topla;
fonksiyonun adı run_pipeline olsun. Fonksiyonda aşağıdaki 2-5. adımlar uygulansın ve rastgelelik
gereken her yerde bu seed değeri kullanılsın.
2. UCI Heart Disease veri setindeki Cleveland dosyasını şu adresten indir; dosya varsa yeniden
indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
Dosyada başlık satırı yoktur ve her satır bir hastadır; sütunlar sırasıyla age, sex (1 erkek, 0
kadın), cp (göğüs ağrısı tipi: 1 tipik anjina, 2 atipik anjina, 3 anjina dışı ağrı, 4 asemptomatik),
trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal ve num'dur ve eksik değerler
soru işaretiyle (?) yazılmıştır. Hastanın numarası, dosyadaki satırlar 0'dan başlayarak
numaralandığında hastanın satır numarasıdır. Hastalık sütunu (disease), num değeri 0'dan büyükse 1,
değilse 0 olsun.
3. Değişkenler age, sex, trestbps, chol, thalach, exang, oldpeak ve cp olsun; bu sekiz değişkende
eksik değer yoktur ve hiçbir hasta dışarıda bırakılmasın. Göğüs ağrısı tipini veren cp sütununu
gösterge sütunlarına çevir: 2, 3 ve 4 numaralı tiplerin her biri için, hasta o tipteyse 1, değilse 0
olan bir sütun oluştur; 1 numaralı tip başvuru tipi olsun. Böylece sırasıyla age, sex, trestbps,
chol, thalach, exang, oldpeak ve üç gösterge sütunu olmak üzere on sütun elde edilmektedir.
Hastaların yüzde 25'ini, disease oranını koruyarak test kümesine ayır (227 eğitim ve 76 test
hastası) ve hastaların numaralarını koru. İki lojistik regresyon kur (düzenlileştirme için C = 1):
Referans model age, sex ve göğüs ağrısı tipinin üç gösterge sütunuyla, tam model ise on sütunla
kurulsun. Her modelde sütunları eğitim hastalarındaki ortalama ve standart sapmayla z değerine
çevir, modeli eğitim hastalarıyla eğit ve test hastalarının hastalık olasılıklarını hesapla.
4. Dışlama eşiği: Bu tam modelle eğitim hastalarında beş katlı ve tabakalı bir çapraz doğrulama yap
(hastalar katlara ayrılmadan önce karıştırılsın, sütunlar her katta o katın eğitim hastalarıyla z
değerine çevrilsin); her eğitim hastasının olasılığı, hastanın bulunmadığı öteki dört katla eğitilen
modelden gelsin. 0,01 ile 0,50 arasında 0,01'lik adımlarla, hastalığı olan eğitim hastalarının en az
yüzde 95'inde bu olasılık eşiğe eşit ya da eşikten büyük olacak biçimde seçilebilecek en yüksek
eşiği bul. Test hastalarında tam modelin olasılığı eşiğin altında kalan hasta dışlanmış sayılsın.
Test hastalarında TP (dışlanmayan hastalıklı), FN (dışlanan hastalıklı), TN (dışlanan hastalıksız)
ve FP (dışlanmayan hastalıksız) sayılarını hesapla.
5. Fonksiyon sonuçları bir sözlük olarak döndürsün: auc_reference ve auc_model (test hastalarındaki
AUC değerleri, üç ondalıkla), threshold (eşik) ve counts (TP, FN, TN ve FP sayıları).
6. Fonksiyonu 2026 seed değeriyle çalıştır ve sonucu results adıyla sakla. Sonucu, seed değeri ile
Python'un ve kullanılan paketlerin sürümleriyle birlikte JSON olarak
final_project/results/results.json dosyasına yaz (klasörü gerekirse oluştur). Fonksiyonu aynı seed
değeriyle ikinci kez çalıştır; iki sonucun aynı olup olmadığını same adıyla sakla ve yazdır.
```

**Beklenen sonuç.** Pipeline'daki model 0,92 ile 0,94 arasında bir AUC değerine ulaşmaktadır, ikinci çalıştırma aynı sonucu vermektedir ve results.json dosyasında seed değeri yer almaktadır (results ve same; eğitimde verilen kodda 0,931, 0,900 ve 0,18).

## Durak 3: Sunum, değerlendirme ve sertifika

### Uygulama 3.1: Final projesinin sunumu: Tek sayfalık şekil ve yedi slayt

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 6](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-6)

#### Prompt 3.1: Projenin tek sayfalık şekli

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Rastgelelik gereken her yerde 2026
sayısını kullan.
1. UCI Heart Disease veri setindeki Cleveland dosyasını şu adresten indir; dosya varsa yeniden
indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
Dosyada başlık satırı yoktur ve her satır bir hastadır; sütunlar sırasıyla age, sex (1 erkek, 0
kadın), cp (göğüs ağrısı tipi: 1 tipik anjina, 2 atipik anjina, 3 anjina dışı ağrı, 4 asemptomatik),
trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal ve num'dur ve eksik değerler
soru işaretiyle (?) yazılmıştır. Hastanın numarası, dosyadaki satırlar 0'dan başlayarak
numaralandığında hastanın satır numarasıdır. Hastalık sütunu (disease), num değeri 0'dan büyükse 1,
değilse 0 olsun.
2. Değişkenler age, sex, trestbps, chol, thalach, exang, oldpeak ve cp olsun; bu sekiz değişkende
eksik değer yoktur ve hiçbir hasta dışarıda bırakılmasın. Göğüs ağrısı tipini veren cp sütununu
gösterge sütunlarına çevir: 2, 3 ve 4 numaralı tiplerin her biri için, hasta o tipteyse 1, değilse 0
olan bir sütun oluştur; 1 numaralı tip başvuru tipi olsun. Böylece sırasıyla age, sex, trestbps,
chol, thalach, exang, oldpeak ve üç gösterge sütunu olmak üzere on sütun elde edilmektedir.
Hastaların yüzde 25'ini, disease oranını koruyarak test kümesine ayır (227 eğitim ve 76 test
hastası) ve hastaların numaralarını koru.
3. İki lojistik regresyon kur (düzenlileştirme için C = 1): Referans model age, sex ve göğüs ağrısı
tipinin üç gösterge sütunuyla, tam model ise on sütunla kurulsun. Her modelde sütunları eğitim
hastalarındaki ortalama ve standart sapmayla z değerine çevir, modeli eğitim hastalarıyla eğit ve
test hastalarının hastalık olasılıklarını hesapla.
4. Test hastalarından, hasta sayısı kadar hastayı yerine koyarak çekerek 2.000 bootstrap örneklemi
oluştur; yalnızca hastalığı olan ya da yalnızca hastalığı olmayan hastalardan oluşan örneklemleri
atla. Her örneklemde iki modelin AUC değerini ve farkını (tam model eksi referans) hesapla;
farkların 2,5. ve 97,5. yüzdelikleri, kazancın yüzde 95'lik aralığıdır.
5. Dışlama eşiği: Bu tam modelle eğitim hastalarında beş katlı ve tabakalı bir çapraz doğrulama yap
(hastalar katlara ayrılmadan önce karıştırılsın, sütunlar her katta o katın eğitim hastalarıyla z
değerine çevrilsin); her eğitim hastasının olasılığı, hastanın bulunmadığı öteki dört katla eğitilen
modelden gelsin. 0,01 ile 0,50 arasında 0,01'lik adımlarla, hastalığı olan eğitim hastalarının en az
yüzde 95'inde bu olasılık eşiğe eşit ya da eşikten büyük olacak biçimde seçilebilecek en yüksek
eşiği bul. Test hastalarında tam modelin olasılığı eşiğin altında kalan hasta dışlanmış sayılsın.
Test hastalarında TP (dışlanmayan hastalıklı), FN (dışlanan hastalıklı), TN (dışlanan hastalıksız)
ve FP (dışlanmayan hastalıksız) sayılarını hesapla.
6. 2 × 2 panelli, 10 × 7,6 inç boyutunda bir şekil çiz: (1) iki modelin test hastalarındaki ROC
eğrileri, AUC değerleriyle; (2) bootstrap farklarının histogramı, sıfırda dikey bir çizgi ve
başlıkta kazancın yüzde 95'lik aralığı; (3) tam modelin olasılığına göre beş eşit büyüklükte gruba
ayrılan test hastalarında her grubun ortalama olasılığına karşı hastalığın payı (kalibrasyon); (4)
dışlanan hastalıklı, dışlanan hastalıksız, yönlendirilen hastalıklı ve yönlendirilen hastalıksız
hasta sayılarını gösteren yatay çubuklar.
7. Şekli final_project/figures/project_one_page.png dosyasına inç başına 300 noktayla kaydet
(klasörü gerekirse oluştur). Kaydedilen dosyayı yeniden okuyarak genişliğini piksel olarak width
adıyla sakla ve yazdır.
```

**Beklenen sonuç.** project_one_page.png dosyası en az 2.400 piksel genişliğindedir (width; eğitimde verilen kodda 3.000 piksel).

### Uygulama 3.2: Jürinin ve katılımcıların değerlendirmesi: Rubrik puanları ve değerlendiriciler arasındaki uyum

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-7)

#### Prompt 3.2: Bir sunumun puanları

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Final projesinin rubriğini rubric adıyla sakla: Soru 15, veri 15, yöntemler 25, sonuçlar 15,
açıklama ve sınırlılıklar 15, sunum ve tekrar üretilebilirlik 15 puan.
2. Üç jüri üyesinin aynı sıradaki puanlarını, satırları ölçütler ve sütunları jüri üyeleri olan jury
adlı bir tabloda sakla: Jüri 1: 14, 13, 22, 13, 12, 14; jüri 2: 13, 14, 20, 14, 13, 13; jüri 3: 15,
12, 23, 12, 11, 14. Hiçbir puanın kendi ölçütünün en yüksek puanını aşmadığını denetle.
3. Her jüri üyesinin toplam puanını totals adıyla, toplamların ortalamasını jury_mean adıyla sakla.
Jüri üyelerinin en büyük ve en küçük puanı arasındaki farkın 2'den büyük olduğu ölçütlerin adlarını
disagreement adlı bir listede sakla.
4. On iki katılımcının toplam puanları 82, 88, 90, 79, 85, 91, 87, 84, 80, 89, 86 ve 83'tür; bu
puanların ortancasını participant_median adıyla sakla. Bütün sonuçları yazdır.
```

**Beklenen sonuç.** Jürinin ortalaması 87,33'tür, jüri yalnızca bir ölçütte 2 puandan fazla ayrışmaktadır ve katılımcıların ortancası 85,5'tir (jury_mean, disagreement ve participant_median; eğitimde verilen kodda ayrışılan ölçüt yöntemlerdir).

### Uygulama 3.3: Sertifika: Notların ve koşulların hesaplanması

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-3-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-8)

#### Prompt 3.3: Üç katılımcının sertifika durumu

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Değerlendirmenin kurallarını tanımla: Genel not, haftalık projelerin ortalamasının yüzde 40'ı,
final projesinin yüzde 40'ı ve katılım puanının yüzde 20'si toplanarak bulunmaktadır. Sertifika için
her haftalık projenin en az 70 puan alması ve 11 oturumun en az 9'una katılılması gerekmektedir.
2. Üç katılımcının bilgilerini sakla:
- A: Haftalık projeler 85, 78, 92, 88, 74, 81, 90, 86, 79, 84; final projesi 87; katılım puanı 95;
katıldığı oturum sayısı 11.
- B: Haftalık projeler 90, 88, 65, 92, 85, 87, 91, 89, 84, 86; final projesi 90; katılım puanı 90;
katıldığı oturum sayısı 10.
- C: Haftalık projeler 80, 82, 79, 85, 88, 76, 81, 83, 80, 78; final projesi 84; katılım puanı 70;
katıldığı oturum sayısı 8.
3. Bir katılımcının bilgilerini alan ve belge metni (docstring) olan bir fonksiyon yaz: Fonksiyon
genel notu (iki ondalıkla), sertifikanın verilip verilmediğini ve karşılanmayan koşulları döndürsün.
4. Üç katılımcının sonuçlarını results adlı bir tabloda topla: Satırlar A, B ve C olsun; sütunlar
grade (genel not), certified (sertifika verildiyse True, verilmediyse False) ve reasons
(karşılanmayan koşullar) olsun. Tabloyu yazdır.
```

**Beklenen sonuç.** A'nın genel notu 87,28'dir ve sertifikayı yalnızca A almaktadır (results; eğitimde verilen kodda B 88,28 genel notla 3. hafta projesindeki 65 puan yüzünden, C ise 80,08 genel notla 11 oturumun yalnızca 8'ine katıldığı için sertifika alamamaktadır).

## Haftanın projesi: Final proje sunumu ve 'Klinik Pratiğimde AI Nasıl Kullanacağım?' kişisel eylem planı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Rastgelelik gereken her yerde 2026
sayısını kullan.
1. UCI Heart Disease veri setindeki Cleveland dosyasını şu adresten indir; dosya varsa yeniden
indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
Dosyada başlık satırı yoktur ve her satır bir hastadır; sütunlar sırasıyla age, sex (1 erkek, 0
kadın), cp (göğüs ağrısı tipi: 1 tipik anjina, 2 atipik anjina, 3 anjina dışı ağrı, 4 asemptomatik),
trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal ve num'dur ve eksik değerler
soru işaretiyle (?) yazılmıştır. Hastanın numarası, dosyadaki satırlar 0'dan başlayarak
numaralandığında hastanın satır numarasıdır. Hastalık sütunu (disease), num değeri 0'dan büyükse 1,
değilse 0 olsun.
2. Değişkenler age, sex, trestbps, chol, thalach, exang, oldpeak ve cp olsun; bu sekiz değişkende
eksik değer yoktur ve hiçbir hasta dışarıda bırakılmasın. Göğüs ağrısı tipini veren cp sütununu
gösterge sütunlarına çevir: 2, 3 ve 4 numaralı tiplerin her biri için, hasta o tipteyse 1, değilse 0
olan bir sütun oluştur; 1 numaralı tip başvuru tipi olsun. Böylece sırasıyla age, sex, trestbps,
chol, thalach, exang, oldpeak ve üç gösterge sütunu olmak üzere on sütun elde edilmektedir.
Hastaların yüzde 25'ini, disease oranını koruyarak test kümesine ayır (227 eğitim ve 76 test
hastası) ve hastaların numaralarını koru.
3. İki lojistik regresyon kur (düzenlileştirme için C = 1): Referans model age, sex ve göğüs ağrısı
tipinin üç gösterge sütunuyla, tam model ise on sütunla kurulsun. Her modelde sütunları eğitim
hastalarındaki ortalama ve standart sapmayla z değerine çevir, modeli eğitim hastalarıyla eğit ve
test hastalarının hastalık olasılıklarını hesapla.
4. Test hastalarından, hasta sayısı kadar hastayı yerine koyarak çekerek 2.000 bootstrap örneklemi
oluştur; yalnızca hastalığı olan ya da yalnızca hastalığı olmayan hastalardan oluşan örneklemleri
atla. Her örneklemde iki modelin AUC değerini ve farkını (tam model eksi referans) hesapla;
farkların 2,5. ve 97,5. yüzdelikleri, kazancın yüzde 95'lik aralığıdır. Test hastalarında tam
modelin kalibrasyon sabitini ve eğimini düzenlileştirme olmadan hesapla: Sabit, modelin log-odds
değerini katsayısı 1'e sabitlenmiş bir terim olarak alan ve yalnızca sabit terimi tahmin edilen
lojistik regresyondan, eğim ise hastalığın modelin log-odds değeriyle açıklandığı lojistik
regresyondaki katsayıdan gelsin.
5. Dışlama eşiği: Bu tam modelle eğitim hastalarında beş katlı ve tabakalı bir çapraz doğrulama yap
(hastalar katlara ayrılmadan önce karıştırılsın, sütunlar her katta o katın eğitim hastalarıyla z
değerine çevrilsin); her eğitim hastasının olasılığı, hastanın bulunmadığı öteki dört katla eğitilen
modelden gelsin. 0,01 ile 0,50 arasında 0,01'lik adımlarla, hastalığı olan eğitim hastalarının en az
yüzde 95'inde bu olasılık eşiğe eşit ya da eşikten büyük olacak biçimde seçilebilecek en yüksek
eşiği bul. Test hastalarında tam modelin olasılığı eşiğin altında kalan hasta dışlanmış sayılsın.
Test hastalarında TP (dışlanmayan hastalıklı), FN (dışlanan hastalıklı), TN (dışlanan hastalıksız)
ve FP (dışlanmayan hastalıksız) sayılarını hesapla. Ardından duyarlılığın (TP / (TP + FN)) ve
negatif öngörü değerinin (TN / (TN + FN)) yüzde 95'lik Wilson aralıklarını üç ondalıkla hesapla.
6. Haftanın vakası, test hastalarındaki 260 numaralı hastadır. Bu hasta için tam modelin olasılığını
p_case adıyla, referans modelin olasılığını p_case_ref adıyla ve hastanın eşiğin altında kalıp
kalmadığını ruled_out_case adıyla sakla. Her sütunun bu hastanın log-odds değerine katkısını
(sütunun z değeri çarpı katsayısı) c260 adıyla sakla ve mutlak değeri en büyük dört katkıyı yazdır.
Test hastalarındaki kadınlarda duyarlılığın Wilson aralığının alt sınırını yazdır.
7. 2 × 2 panelli, 10 × 7,6 inç boyutunda bir şekil çiz: (1) iki modelin test hastalarındaki ROC
eğrileri, AUC değerleriyle; (2) bootstrap farklarının histogramı, sıfırda dikey bir çizgi ve
başlıkta kazancın yüzde 95'lik aralığı; (3) tam modelin olasılığına göre beş eşit büyüklükte gruba
ayrılan test hastalarında her grubun ortalama olasılığına karşı hastalığın payı (kalibrasyon); (4)
dışlanan hastalıklı, dışlanan hastalıksız, yönlendirilen hastalıklı ve yönlendirilen hastalıksız
hasta sayılarını gösteren yatay çubuklar. Şekli final_project/figures/project_one_page.png dosyasına
inç başına 300 noktayla kaydet (klasörü gerekirse oluştur).
8. Kişisel eylem planını action_plan adlı bir sözlükte sakla: Anahtarlar kullanım, ilk adım ve
tarih, veri ve izin ve denetleyen meslektaş olsun. Plan, dışlama modelinin göğüs ağrısı
polikliniğinde hekimin kararını değiştirmeden sessiz olarak çalıştırılmasını tarif etsin. Planı
yazdır.
```

**Beklenen sonuç.** 260 numaralı hastanın olasılığı (p_case) yaklaşık 0,032'dir ve eşiğin altında kalmaktadır; kişisel eylem planı action_plan adlı sözlükte dört parçasıyla yazılmıştır (eğitimde verilen kodda referans 0,049, log-odds değeri −3,417; kadınlarda duyarlılığın alt sınırı 0,646).

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
