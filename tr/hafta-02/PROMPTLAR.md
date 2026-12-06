# 2. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[2. hafta](README.md) · [English](../../en/week-02/PROMPTS.md)

Bu dosyada 2. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

1. [Bir promptun kullanımı](#bir-promptun-kullan%C4%B1m%C4%B1)
2. [Durak 1: Mini proje: KAH tahmin modeli, ROC eğrisi ve AUC](#durak-1-mini-proje-kah-tahmin-modeli-roc-e%C4%9Frisi-ve-auc)
   - [Uygulama 1.1: Cleveland verisinin model için hazırlanması](#uygulama-11-cleveland-verisinin-model-i%C3%A7in-haz%C4%B1rlanmas%C4%B1)
   - [Uygulama 1.2: Kayıt verisiyle KAH modeli](#uygulama-12-kay%C4%B1t-verisiyle-kah-modeli)
   - [Uygulama 1.3: KAH modelinin değerlendirilmesi](#uygulama-13-kah-modelinin-de%C4%9Ferlendirilmesi)
   - [Uygulama 1.4: Mini proje: Cleveland verisiyle KAH modeli](#uygulama-14-mini-proje-cleveland-verisiyle-kah-modeli)
3. [Durak 2: Bir modelin doğru biçimde sınanması](#durak-2-bir-modelin-do%C4%9Fru-bi%C3%A7imde-s%C4%B1nanmas%C4%B1)
   - [Uygulama 2.1: Bir karar ağacı ve bir random forest](#uygulama-21-bir-karar-a%C4%9Fac%C4%B1-ve-bir-random-forest)
   - [Uygulama 2.2: Nadir bir sonuç: 12 ay içindeki olay](#uygulama-22-nadir-bir-sonu%C3%A7-12-ay-i%C3%A7indeki-olay)
4. [Durak 3: Alt gruplar ve sağkalım](#durak-3-alt-gruplar-ve-sa%C4%9Fkal%C4%B1m)
   - [Uygulama 3.1: Kalp yetersizliğinin alt grupları ve haritaları](#uygulama-31-kalp-yetersizli%C4%9Finin-alt-gruplar%C4%B1-ve-haritalar%C4%B1)
   - [Uygulama 3.2: Kalp yetersizliğinin Kaplan-Meier eğrileri](#uygulama-32-kalp-yetersizli%C4%9Finin-kaplan-meier-e%C4%9Frileri)
5. [Haftanın projesi: Risk polikliniği](#haftan%C4%B1n-projesi-risk-poliklini%C4%9Fi)
6. [Düzeltme promptu](#d%C3%BCzeltme-promptu)

## Bir promptun kullanımı

| Adım | Ne yapılır? |
|---|---|
| 1. Kopyalayınız | Promptu kopyalayınız ve Google Colab'daki Gemini'ye ya da tarayıcının başka bir sekmesinde açacağınız ChatGPT, Claude, Copilot veya Gemini gibi bir YZ aracına gönderiniz. |
| 2. Yapıştırınız ve çalıştırınız | YZ aracının verdiği kodu Python Notebook'ta promptun altındaki boş hücreye yapıştırınız ve çalıştırınız. Kod, verisini kendisi indirmektedir. |
| 3. Denetleyiniz | Kontrol hücresini çalıştırınız. Hücre, sonucun doğru olup olmadığını yazmaktadır. |
| 4. Düzeltiniz | Kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa düzeltme promptunu gönderiniz. Sonuç yine doğru değilse *Hazır kod* hücresini açıp çalıştırınız. |
| 5. Açıklatınız ve kaydediniz | YZ aracından kodu sade bir dille açıklamasını isteyiniz; kullandığınız aracı, promptu ve neyi denetlediğinizi YZ kullanım günlüğünüze yazınız. |

## Durak 1: Mini proje: KAH tahmin modeli, ROC eğrisi ve AUC

### Uygulama 1.1: Cleveland verisinin model için hazırlanması

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-1-prompt) · [Ders sayfasında Konu 1](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-1)

#### Prompt 1.1: Cleveland verisi, bir regresyon doğrusu ve bir pipeline

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Rastgelelik gereken her yerde 2026
sayısını kullan.
1. UCI Heart Disease veri setindeki Cleveland dosyasını uci-heart-disease klasörüne indir; dosya
varsa yeniden indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
Dosyada başlık satırı yoktur ve her satır bir hastadır; 14 sütun sırasıyla age, sex, cp, trestbps,
chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal ve num'dur ve eksik değerler soru
işaretiyle (?) yazılmıştır. Hastalık sütunu (disease), num değeri 0'dan büyükse 1, değilse 0 olsun.
2. Eksik değer içeren her sütundaki eksik değer sayısını yazdır.
3. Hastaların yüzde 25'ini, disease oranını koruyarak test kümesine, kalanını eğitim kümesine ayır.
4. En yüksek kalp hızını (thalach) yaştan tahmin eden bir doğrusal regresyon modelini eğitim
kümesiyle kur. Eğimi, sabit terimi ve test kümesindeki R² değerini yazdır; eğimi line_slope, R²
değerini ise line_r2 adıyla sakla.
5. Test kümesinde doğrunun ortalama mutlak hatasını, 220 − yaş kuralının ve 208 − 0,7 × yaş
denkleminin ortalama mutlak hatasıyla karşılaştır.
6. En yüksek kalp hızı (thalach) için age, sex, trestbps, chol, ca, exang ve oldpeak değişkenleriyle
üç adımlı bir pipeline kur: Eksik değerler eğitim kümesindeki ortancayla doldurulsun, değişkenler
eğitim kümesindeki ortalama ve standart sapmayla standartlaştırılsın ve bir doğrusal regresyon
modeli kurulsun. Pipeline'ı eğitim kümesiyle eğit ve test kümesindeki R² değerini pipeline_r2 adıyla
sakla.
7. Test hastalarını x ekseninde yaş, y ekseninde thalach olacak biçimde doğru ve iki kuralla
birlikte çiz.
```

**Beklenen sonuç.** line_slope yıl başına −0,964 atım/dk, line_r2 0,164 ve pipeline_r2 0,314'tür.

### Uygulama 1.2: Kayıt verisiyle KAH modeli

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-2)

#### Prompt 1.2: Kayıt verisiyle KAH modeli

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Rastgelelik gereken her yerde 2026
sayısını kullan.
1. Sanal bir kardiyoloji kliniğinde tutulan 2.000 hastalık kaydı virtual-clinic klasörüne
registry_2000.csv adıyla indir; dosya varsa yeniden indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
Kayıtta her hasta için bir satır bulunmaktadır; burada kullanılan sütunlar patient_id (hasta
numarası), age (yıl), sex (F ya da M), smoker, diabetes, hypertension ve family_history (1 evet, 0
hayır), ldl ve hdl (mg/dL) ile cad'dir (anjiyografide koroner arter hastalığı, 1 evet, 0 hayır).
2. Sekiz risk faktöründen bir tablo oluştur; sütunların adları ve kodlamaları şöyle olsun: Yaş için
age_per_10y = (age − 60) / 10, cinsiyet için male (sex M ise 1, değilse 0), smoker, diabetes,
hypertension, LDL için ldl_per_40 = (ldl − 130) / 40, HDL için hdl_per_15 = (hdl − 50) / 15 ve
family_history.
3. Hastaların yüzde 30'unu, cad oranını koruyarak test kümesine, kalanını eğitim kümesine ayır.
4. Bu sekiz değişkenle cezasız (düzenlileştirmesiz) bir lojistik regresyon modelini eğitim kümesiyle
kur ve modelin sabit terimini intercept adıyla sakla.
5. Verinin üretildiği gerçek etkiler şunlardır: Sabit terim −1,15, age_per_10y 0,55, male 0,90,
smoker 0,60, diabetes 0,50, hypertension 0,40, ldl_per_40 0,45, hdl_per_15 −0,35 ve family_history
0,40. Öğrenilen ve gerçek katsayıları odds oranlarıyla birlikte bir tabloda yazdır ve yatay bir
çubuk grafikte yan yana çiz.
6. VC-0246 numaralı hastanın KAH olasılığını modelle hesapla, p_case adıyla sakla ve gerçek
etkilerle hesaplanan olasılık ve bu hastanın cad değeriyle birlikte yazdır.
```

**Beklenen sonuç.** Modelin VC-0246 için hesapladığı olasılık (p_case) 0,779, sabit terim (intercept) ise −1,153'tür.

### Uygulama 1.3: KAH modelinin değerlendirilmesi

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-3-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-3)

#### Prompt 1.3: Karışıklık matrisi, ROC eğrisi ve çapraz doğrulama

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Rastgelelik gereken her yerde 2026
sayısını kullan.
1. Sanal bir kardiyoloji kliniğinde tutulan 2.000 hastalık kaydı virtual-clinic klasörüne
registry_2000.csv adıyla indir; dosya varsa yeniden indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
Kayıtta her hasta için bir satır bulunmaktadır; burada kullanılan sütunlar age (yıl), sex (F ya da
M), smoker, diabetes, hypertension ve family_history (1 evet, 0 hayır), ldl ve hdl (mg/dL) ile
cad'dir (anjiyografide koroner arter hastalığı, 1 evet, 0 hayır).
2. Sekiz risk faktöründen bir tablo oluştur; sütunların adları ve kodlamaları şöyle olsun: Yaş için
age_per_10y = (age − 60) / 10, cinsiyet için male (sex M ise 1, değilse 0), smoker, diabetes,
hypertension, LDL için ldl_per_40 = (ldl − 130) / 40, HDL için hdl_per_15 = (hdl − 50) / 15 ve
family_history. Hastaların yüzde 30'unu, cad oranını koruyarak test kümesine, kalanını eğitim
kümesine ayır ve bu sekiz değişkenle cezasız (düzenlileştirmesiz) bir lojistik regresyon modelini
eğitim kümesiyle kur.
3. Test kümesinde 0,5 eşiğindeki karışıklık matrisini ve duyarlılığı, özgüllüğü, PPV ve NPV
değerlerini yazdır.
4. ROC eğrisini, 0,5 eşiğinin noktası ve Youden indeksinin (duyarlılık + özgüllük − 1) en büyük
olduğu noktayla birlikte çiz; AUC değerini yazdır ve cad_test_auc adıyla sakla.
5. Aynı modeli bütün hastalarda beş katlı ve tabakalı bir çapraz doğrulamayla sına (hastalar katlara
ayrılmadan önce karıştırılsın) ve her katta AUC değerini hesapla. Beş değeri, ortalamalarını ve
standart sapmalarını yazdır; ortalamayı cad_cv_auc adıyla sakla.
```

**Beklenen sonuç.** cad_test_auc 0,733 ve cad_cv_auc 0,753'tür.

### Uygulama 1.4: Mini proje: Cleveland verisiyle KAH modeli

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-1-4-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-4)

#### Prompt 1.4: Cleveland verisiyle KAH tahmin modeli, ROC eğrisi ve AUC analizi

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Rastgelelik gereken her yerde 2026
sayısını kullan.
1. UCI Heart Disease veri setindeki Cleveland dosyasını uci-heart-disease klasörüne indir; dosya
varsa yeniden indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
Dosyada başlık satırı yoktur ve her satır bir hastadır; 14 sütun sırasıyla age, sex, cp, trestbps,
chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal ve num'dur ve eksik değerler soru
işaretiyle (?) yazılmıştır. Hastalık sütunu (disease), num değeri 0'dan büyükse 1, değilse 0 olsun.
2. Model tablosunu age, sex, trestbps, chol, thalach, exang ve oldpeak değişkenleriyle ve göğüs
ağrısı tipini veren cp sütunundan elde edilen üç gösterge sütunuyla oluştur: Gösterge sütunları, cp
sütunundaki 2, 3 ve 4 değerlerinin her biri için hasta o tipteyse 1, değilse 0 olsun; 1 numaralı tip
başvuru tipidir. Hastaların yüzde 25'ini, disease oranını koruyarak test kümesine, kalanını eğitim
kümesine ayır.
3. Değişkenleri eğitim kümesindeki ortalama ve standart sapmayla standartlaştıran ve ardından bir
lojistik regresyon modeli (düzenlileştirme için C = 1) kuran bir pipeline'ı eğitim kümesiyle eğit.
Test kümesinde AUC değerini hesapla ve mini_test_auc adıyla sakla; 0,5 eşiğindeki karışıklık
matrisini duyarlılık, özgüllük, PPV ve NPV değerleriyle birlikte yazdır.
4. ROC eğrisini 0,5 eşiğinin ve Youden indeksinin en büyük olduğu noktalarla birlikte çiz ve
cleveland_roc.png adıyla kaydet.
5. Her değişken için standart sapma başına odds oranını hesapla; oranları büyükten küçüğe
sıralayarak yazdır ve çiz.
6. Pipeline'ı bütün hastalarda beş katlı ve tabakalı bir çapraz doğrulamayla sına (hastalar katlara
ayrılmadan önce karıştırılsın) ve her katta AUC değerini hesapla; ortalamayı mini_cv_auc adıyla
sakla.
```

**Beklenen sonuç.** mini_test_auc 0,931 ve mini_cv_auc 0,871'dir.

## Durak 2: Bir modelin doğru biçimde sınanması

### Uygulama 2.1: Bir karar ağacı ve bir random forest

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-5)

#### Prompt 2.1: KAH için bir ağaç, bir orman ve lojistik regresyon

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Rastgelelik gereken her yerde 2026
sayısını kullan.
1. Sanal bir kardiyoloji kliniğinde tutulan 2.000 hastalık kaydı virtual-clinic klasörüne
registry_2000.csv adıyla indir; dosya varsa yeniden indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
Kayıtta her hasta için bir satır bulunmaktadır; burada kullanılan sütunlar age (yıl), sex (F ya da
M), smoker, diabetes, hypertension ve family_history (1 evet, 0 hayır), ldl ve hdl (mg/dL) ile
cad'dir (anjiyografide koroner arter hastalığı, 1 evet, 0 hayır).
2. Değişken tablosunda age, male (sex M ise 1, değilse 0), smoker, diabetes, hypertension, ldl, hdl
ve family_history sütunları yer alsın; sonuç olarak cad sütununu al. Hastaların yüzde 30'unu, cad
oranını koruyarak test kümesine, kalanını eğitim kümesine ayır.
3. Derinliği en çok 3 olan bir karar ağacını eğitim kümesiyle kur, ağacı düğümlerindeki hasta
sayılarıyla birlikte çiz ve test AUC değerini tree_test_auc adıyla sakla.
4. Derinliği 1, 2, 3, 4, 5, 6, 8 ve 10 olan ve derinliği sınırlanmamış ağaçların eğitim ve test AUC
değerlerini yazdır.
5. 300 ağaçlı ve her yaprağında en az 20 hasta bulunan bir rastgele orman kur, test AUC değerini
forest_test_auc adıyla sakla ve test kümesinde AUC ölçüsüyle permütasyon önemini çiz.
6. Üç modeli tek bir tabloda karşılaştır: Değişkenleri standartlaştıran ve ardından cezasız bir
lojistik regresyon modeli kuran bir pipeline, ağaç ve orman. Her biri için test AUC değerini, 0,5
eşiğindeki duyarlılığı ve özgüllüğü, ayrıca bütün hastalarda beş katlı ve tabakalı bir çapraz
doğrulamadaki (hastalar katlara ayrılmadan önce karıştırılsın) AUC değerlerinin ortalamasını ve
standart sapmasını ver.
```

**Beklenen sonuç.** tree_test_auc 0,695 ve forest_test_auc 0,720'dir.

### Uygulama 2.2: Nadir bir sonuç: 12 ay içindeki olay

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 6](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-6)

#### Prompt 2.2: Nadir bir olay, sınıf ağırlıkları ve SMOTE

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Rastgelelik gereken her yerde 2026
sayısını kullan.
1. Sanal bir kardiyoloji kliniğinde tutulan 2.000 hastalık kaydı (registry_2000.csv) ve izlem dosyasını
(followup.csv) virtual-clinic klasörüne indir; var olan dosyaları yeniden indirme. Bir dosyanın
adresi, dosyanın adı şu adresin sonuna eklenerek oluşturulmaktadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/
İki dosyayı patient_id sütunu üzerinden birleştir. İzlem dosyasında followup_months (ay) ve event
(ölüm ya da kalp yetersizliği nedeniyle yatış için 1, sansürlü hasta için 0) sütunları
bulunmaktadır.
2. Sonuç olarak event_12m sütununu tanımla: Hastanın event değeri 1 ve followup_months değeri en çok
12 ise 1, değilse 0 olsun. Bu sonucun kaç hastada görüldüğünü yazdır.
3. Model için age, egfr, lvef, ntprobnp (doğal logaritmasını kullan), af ve diabetes olmak üzere
altı değişkeni kullan. Hastaların yüzde 30'unu, event_12m oranını koruyarak test kümesine, kalanını
eğitim kümesine ayır.
4. Eğitim kümesiyle kurulan üç modeli karşılaştır. Üçünde de değişkenler önce eğitim kümesindeki
ortalama ve standart sapmayla standartlaştırılsın ve model bir lojistik regresyon olsun
(düzenlileştirme için C = 1). Birinci model düzeltmesiz kurulsun. İkinci modelde iki sınıf,
sıklıklarıyla ters orantılı ağırlıklarla dengelensin. Üçüncü modelde standartlaştırmadan sonra SMOTE
yöntemiyle (5 komşuyla) sentetik hastalar üretilsin ve eğitim kümesindeki olayların sayısı olaysız
hastaların sayısına çıkarılsın; test kümesine SMOTE uygulanmasın. Test kümesinde her model için AUC
değerini, ortalama kesinliği (average precision), doğruluğu, 0,5 eşiğindeki duyarlılık ve PPV
değerlerini ve ortalama tahmini riski ver; sonucun gözlenen oranını da yazdır.
5. SMOTE'lu modelin duyarlılığını smote_sensitivity, ortalama tahmini riskini ise smote_mean_risk
adıyla sakla.
6. Üç modelin kesinlik-duyarlılık eğrilerini, prevalans kesikli bir çizgiyle gösterilecek biçimde
çiz.
```

**Beklenen sonuç.** smote_sensitivity 0,65 ve smote_mean_risk 0,267'dir.

## Durak 3: Alt gruplar ve sağkalım

### Uygulama 3.1: Kalp yetersizliğinin alt grupları ve haritaları

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-8)

#### Prompt 3.1: k-means, PCA, t-SNE ve UMAP ile kalp yetersizliğinin alt grupları

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Rastgelelik gereken her yerde 2026
sayısını kullan.
1. Sanal bir kardiyoloji kliniğinde tutulan 2.000 hastalık kaydı virtual-clinic klasörüne
registry_2000.csv adıyla indir; dosya varsa yeniden indirme. Dosya şu adrestedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
Kalp yetersizliği olan hastaları, yani main_diagnosis değeri HFrEF ya da HFpEF olanları hf adlı bir
tabloda tut.
2. Kalp yetersizliği olan hastalarda age (yıl), bmi (kg/m²), egfr (mL/dk/1,73 m²), lvef (%),
ntprobnp (pg/mL; doğal logaritmasını kullan), lavi (mL/m²), e_e_prime, lv_mass_index (g/m²) ve
tapse_mm (mm) olmak üzere dokuz değişkeni, her birinin ortalaması 0 ve standart sapması 1 olacak
biçimde standartlaştır.
3. Her k değeri için (2'den 6'ya kadar) k-means kümelemesini 10 farklı başlangıçla çalıştır ve en
iyi sonucu al. Kümelerin içindeki uzaklıkların kareleri toplamını (WCSS) ve ortalama siluet değerini
içeren bir tablo yazdır ve ikisini k'ye karşı çiz.
4. Aynı biçimde k = 3 ile k-means kümelemesini çalıştır ve her hastanın kümesini hf tablosunda
cluster adlı bir sütunda sakla. Kümeleri ortalamalarına göre adlandır: Ortalama lvef değeri en düşük
küme "düşük ejeksiyon fraksiyonu", diğer ikisinden daha yaşlı olanı "daha yaşlı, kardiyorenal", daha
genç olanı ise "daha genç, metabolik" olsun; adları hf tablosunda cluster_name adlı bir sütunda
sakla. Üç kümenin hasta sayılarını küçükten büyüğe sıralanmış olarak cluster_sizes adlı bir listede
sakla.
5. Her küme için hasta sayısını, HFpEF olan hasta sayısını, age, bmi, egfr, lvef ve lavi
ortalamalarını, af görülen hastaların yüzde olarak oranını ve ntprobnp ortancasını yazdır.
6. Hastaları cluster_name sütununa göre renklendirilmiş üç haritada yan yana çiz: İki bileşenli PCA;
perplexity değeri 30 olan ve başlangıç konumlarını PCA ile alan t-SNE; komşu sayısı 15 ve en küçük
uzaklığı 0,1 olan UMAP. Her haritanın başlığına o haritadaki siluet değerini yaz.
```

**Beklenen sonuç.** cluster_sizes [104, 127, 176] listesidir.

### Uygulama 3.2: Kalp yetersizliğinin Kaplan-Meier eğrileri

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 9](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-02/ders.html#topic-9)

#### Prompt 3.2: HFrEF ve HFpEF'in Kaplan-Meier eğrileri

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal bir kardiyoloji kliniğinde tutulan 2.000 hastalık kaydı (registry_2000.csv) ve izlem dosyasını
(followup.csv) virtual-clinic klasörüne indir; var olan dosyaları yeniden indirme. Bir dosyanın
adresi, dosyanın adı şu adresin sonuna eklenerek oluşturulmaktadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/
İki dosyayı patient_id sütunu üzerinden birleştir. İzlem dosyasında followup_months (ay), event
(ölüm ya da kalp yetersizliği nedeniyle yatış için 1, sansürlü hasta için 0) ve event_type sütunları
bulunmaktadır.
2. Kalp yetersizliği olan hastaları, yani main_diagnosis değeri HFrEF ya da HFpEF olanları al.
3. Kaplan-Meier eğrilerini lifelines kütüphanesiyle hesapla: HFrEF ve HFpEF hastalarının eğrilerini
güven bantlarıyla birlikte tek bir şekilde çiz ve 12., 24. ve 36. aylardaki tahminleri yazdır. 24.
aydaki tahminleri km24_hfref ve km24_hfpef adlarıyla sakla.
4. İki grubu log-rank testiyle karşılaştır, istatistiği ve p değerini yazdır ve p değerini logrank_p
adıyla sakla.
```

**Beklenen sonuç.** km24_hfref 0,733, km24_hfpef 0,788 ve logrank_p 0,19'dur.

## Haftanın projesi: Risk polikliniği

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-02/NB02_makine_ogrenmesi_temelleri.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Rastgelelik gereken her yerde 2026
sayısını kullan.
1. Sanal bir kardiyoloji kliniğinde tutulan 2.000 hastalık kaydı (registry_2000.csv), izlem dosyasını
(followup.csv) ve fenogrup dosyasını (phenogroups.csv) virtual-clinic klasörüne indir; var olan
dosyaları yeniden indirme. Bir dosyanın adresi, dosyanın adı şu adresin sonuna eklenerek
oluşturulmaktadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/
Kaydı ve izlem verisini patient_id sütunu üzerinden birleştir. İzlem dosyasında followup_months (ay)
ve event (ölüm ya da kalp yetersizliği nedeniyle yatış için 1, sansürlü hasta için 0) sütunları
bulunmaktadır. Kalp yetersizliği olan hastaları, yani main_diagnosis değeri HFrEF ya da HFpEF
olanları hf adlı bir tabloda tut.
2. Kalp yetersizliği olan hastalarda age, bmi, egfr, lvef, ntprobnp (doğal logaritmasını kullan),
lavi, e_e_prime, lv_mass_index ve tapse_mm olmak üzere dokuz değişkeni, her birinin ortalaması 0 ve
standart sapması 1 olacak biçimde standartlaştır. Her k değeri için (2'den 6'ya kadar) k-means
kümelemesini 10 farklı başlangıçla çalıştır ve en iyi sonucu al. Her k için WCSS ve ortalama siluet
değerini yazdır.
3. Aynı biçimde k = 3 ile k-means kümelemesini çalıştır. Kümeleri ortalamalarına göre adlandır:
Ortalama lvef değeri en düşük küme "düşük ejeksiyon fraksiyonu", diğer ikisinden daha yaşlı olanı
"daha yaşlı, kardiyorenal", daha genç olanı ise "daha genç, metabolik" olsun; adları hf tablosunda
cluster_name adlı bir sütunda sakla.
4. Her kümenin Kaplan-Meier eğrisini lifelines kütüphanesiyle tahmin et. Her küme için hasta
sayısını, HFpEF olan hasta sayısını, age, lvef, egfr ve lavi ortalamalarını, af görülen hastaların
yüzde olarak oranını, olay sayısını ve 12. ve 24. aylardaki tahminleri içeren bir tablo yazdır. Üç
kümeyi üç gruplu bir log-rank testiyle, HFrEF ile HFpEF'i de log-rank testiyle karşılaştır.
5. Fenogrup dosyasını (patient_id ve phenogroup sütunları) hf tablosuna bağla. Bu tabloda
cluster_name ve phenogroup sütunlarından bir çapraz tablo oluştur; çapraz tabloyu ve düzeltilmiş
Rand indeksini yazdır ve kümelerin Kaplan-Meier eğrilerini çapraz tablonun yanında çiz.
6. Küçük bir etkileşimli arayüz hazırla: Bir seçim listesi 407 hastayı içersin ve VC-0303 ile
başlasın. Listenin altında seçilen hastanın age, sex, tanı, lvef, egfr, ntprobnp, lavi, e_e_prime,
af ve diabetes değerleri, kümesi ve kümesinin 12. ve 24. aylardaki tahminleri gösterilsin; yanında
üç kümenin Kaplan-Meier eğrileri yer alsın ve hastanın kümesi kalın çizgiyle ve güven bandıyla
gösterilsin.
7. VC-0303 numaralı hastanın kümesinin adını case_cluster_name adıyla sakla.
```

**Beklenen sonuç.** hf tablosunda kalp yetersizliği olan 407 hasta bulunmaktadır, case_cluster_name daha yaşlı, kardiyorenal kümedir ve kalp yetersizliği birimindeki ekran hücrenin altında görüntülenmektedir.

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
