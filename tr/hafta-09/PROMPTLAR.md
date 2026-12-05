# 9. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[9. hafta](README.md) · [English](../../en/week-09/PROMPTS.md)

Bu dosyada 9. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

1. [Bir promptun kullanımı](#bir-promptun-kullan%C4%B1m%C4%B1)
2. [Durak 1: Kara kutuyu açıklamak: SHAP ve LIME](#durak-1-kara-kutuyu-a%C3%A7%C4%B1klamak-shap-ve-lime)
   - [Uygulama 1.1: Koroner arter hastalığı için iki model: Okunabilen ve kara kutu](#uygulama-11-koroner-arter-hastal%C4%B1%C4%9F%C4%B1-i%C3%A7in-iki-model-okunabilen-ve-kara-kutu)
   - [Uygulama 1.2: Bir hastanın Shapley değerleri ve bütün hastalara geçiş](#uygulama-12-bir-hastan%C4%B1n-shapley-de%C4%9Ferleri-ve-b%C3%BCt%C3%BCn-hastalara-ge%C3%A7i%C5%9F)
   - [Uygulama 1.3: 172 numaralı hasta için LIME ve LIME'ın kararlılığı](#uygulama-13-172-numaral%C4%B1-hasta-i%C3%A7in-lime-ve-lime%C4%B1n-kararl%C4%B1l%C4%B1%C4%9F%C4%B1)
3. [Durak 2: Görüntüde ve tabloda açıklama: Grad-CAM ve SHAP](#durak-2-g%C3%B6r%C3%BCnt%C3%BCde-ve-tabloda-a%C3%A7%C4%B1klama-grad-cam-ve-shap)
   - [Uygulama 2.1: Ekokardiyografi ağı nereye bakıyor? Grad-CAM](#uygulama-21-ekokardiyografi-a%C4%9F%C4%B1-nereye-bak%C4%B1yor-grad-cam)
   - [Uygulama 2.2: Mini proje: KAH tahmin modelinde SHAP: Hangi klinik faktör (LDL, yaş, EF?) modeli en çok etkiliyor?](#uygulama-22-mini-proje-kah-tahmin-modelinde-shap-hangi-klinik-fakt%C3%B6r-ldl-ya%C5%9F-ef-modeli-en-%C3%A7ok-etkiliyor)
4. [Durak 3: Güvenilirlik: Kayma, kalibrasyon ve alt gruplar](#durak-3-g%C3%BCvenilirlik-kayma-kalibrasyon-ve-alt-gruplar)
   - [Uygulama 3.1: İki hastane arasındaki distribüsyon kayması ve gözlenen eksi beklenen olaylar](#uygulama-31-iki-hastane-aras%C4%B1ndaki-distrib%C3%BCsyon-kaymas%C4%B1-ve-g%C3%B6zlenen-eksi-beklenen-olaylar)
   - [Uygulama 3.2: Kalibrasyon ve güven skoru: Model ne zaman tek başına karar vermelidir?](#uygulama-32-kalibrasyon-ve-g%C3%BCven-skoru-model-ne-zaman-tek-ba%C5%9F%C4%B1na-karar-vermelidir)
   - [Uygulama 3.3: Alt gruplarda performans: Cinsiyet ve yaş](#uygulama-33-alt-gruplarda-performans-cinsiyet-ve-ya%C5%9F)
5. [Haftanın projesi: Grad-CAM ile ekokardiyografi modelinin nereye baktığını görselleştirme ve uzman yorumuyla karşılaştırma](#haftan%C4%B1n-projesi-grad-cam-ile-ekokardiyografi-modelinin-nereye-bakt%C4%B1%C4%9F%C4%B1n%C4%B1-g%C3%B6rselle%C5%9Ftirme-ve-uzman-yorumuyla-kar%C5%9F%C4%B1la%C5%9Ft%C4%B1rma)
6. [Düzeltme promptu](#d%C3%BCzeltme-promptu)

## Bir promptun kullanımı

| Adım | Ne yapılır? |
|---|---|
| 1. Kopyalayınız | Promptu kopyalayınız ve Google Colab'daki Gemini'ye ya da tarayıcının başka bir sekmesinde açacağınız ChatGPT, Claude, Copilot veya Gemini gibi bir YZ aracına gönderiniz. |
| 2. Yapıştırınız ve çalıştırınız | YZ aracının verdiği kodu Python Notebook'ta promptun altındaki boş hücreye yapıştırınız ve çalıştırınız. Kod, verisini kendisi indirmektedir. |
| 3. Denetleyiniz | Kontrol hücresini çalıştırınız. Hücre, sonucun doğru olup olmadığını yazmaktadır. |
| 4. Düzeltiniz | Kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa düzeltme promptunu gönderiniz. Sonuç yine doğru değilse *Hazır kod* hücresini açıp çalıştırınız. |
| 5. Açıklatınız ve kaydediniz | YZ aracından kodu sade bir dille açıklamasını isteyiniz; kullandığınız aracı, promptu ve neyi denetlediğinizi YZ kullanım günlüğünüze yazınız. |

## Durak 1: Kara kutuyu açıklamak: SHAP ve LIME

### Uygulama 1.1: Koroner arter hastalığı için iki model: Okunabilen ve kara kutu

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-1-1-prompt) · [Ders sayfasında Konu 1](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-1)

#### Prompt 1.1: Okunabilen bir model ve bir kara kutu

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. UCI Heart Disease veri setinin Cleveland dosyasını
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
adresinden indir (dosya varsa yeniden indirme). Dosyada başlık satırı yoktur; sütunlar sırasıyla
age, sex, cp,
trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal ve num'dur, eksik değerler ?
ile yazılmıştır.
num 0'dan büyükse disease 1, değilse 0 olsun.
2. age, sex, trestbps, chol, thalach, exang, oldpeak ve cp sütunlarını kullan; cp'yi pd.get_dummies
ile
drop_first=True ve dtype=int seçenekleriyle gösterge sütunlarına çevir. Hastaların yüzde 25'ini
disease oranını
koruyarak teste ayır (random_state=2026).
3. İki model kur: StandardScaler ve LogisticRegression(max_iter=1000) içeren bir pipeline ile 300
ağaçlı bir
RandomForestClassifier (random_state=2026). İki modelin test AUC değerlerini yazdır ve auc_logistic
ile
auc_forest adlarıyla sakla.
4. Lojistik regresyonun katsayılarını np.exp ile bir standart sapma başına odds oranlarına çevir ve
yazdır.
Ormanın feature_importances_ değerlerini, cp'nin üç sütununu tek bir değişkende toplayarak, büyükten
küçüğe yazdır.
```

**Beklenen sonuç.** Lojistik regresyonun ve ormanın test AUC değerleri 0,85 ile 0,97 arasındadır (auc_logistic ve auc_forest; eğitimin kodunda 0,931 ve 0,904).

### Uygulama 1.2: Bir hastanın Shapley değerleri ve bütün hastalara geçiş

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-2)

#### Prompt 1.2: 172 numaralı hastanın Shapley değerleri

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Bellekte, 1.1 uygulamasındaki Cleveland verisinden oluşturulmuş X_train ve X_test tabloları (sütunlar:
age, sex,
trestbps, chol, thalach, exang, oldpeak, cp_2.0, cp_3.0, cp_4.0) ve eğitilmiş bir
RandomForestClassifier olan
forest bulunmaktadır. Hasta, X_test.loc[172] satırıdır.
2. Sekiz değişken kullan: age, sex, trestbps, chol, thalach, exang, oldpeak ve göğüs ağrısı tipi;
göğüs ağrısı tipinin
üç cp sütunu birlikte tek bir değişkendir.
3. Sekiz değişkenin 256 koalisyonunun her birinin değerini hesapla: Koalisyondaki değişkenler
hastanın değerlerini
korurken öteki değişkenler X_train'deki her hastanın değerlerini alsın; değer, ormanın bu satırlar
için verdiği
olasılıkların ortalamasıdır.
4. Her değişkenin kesin Shapley değerini, onu içermeyen her koalisyona kattığının |S|! (n − |S| −
1)! / n!
ağırlıklı toplamı olarak hesapla ve phi_forest adlı sekiz öğeli bir NumPy dizisinde sakla.
5. Değerleri büyükten küçüğe yazdır ve toplamlarının, hastanın tahmini ile X_train için verilen
tahminlerin
ortalamasının farkına eşit olduğunu göster.
```

**Beklenen sonuç.** Ormanın 172 numaralı hasta için verdiği sekiz Shapley değerinin toplamı, hastanın tahmini ile eğitim hastaları için ortalama tahmin arasındaki farka eşittir ve en büyük değer 0,12 ile 0,19 arasındadır (phi_forest; eğitimin kodunda göğüs ağrısı tipi için 0,155).

### Uygulama 1.3: 172 numaralı hasta için LIME ve LIME'ın kararlılığı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-1-3-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-3)

#### Prompt 1.3: 172 numaralı hasta için LIME

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Bellekte, 1.1 uygulamasındaki Cleveland verisinden oluşturulmuş X_train ve X_test tabloları (sütunlar:
age, sex,
trestbps, chol, thalach, exang, oldpeak, cp_2.0, cp_3.0, cp_4.0), eğitilmiş bir
RandomForestClassifier olan forest
ve 172 numaralı hastanın 1.2 uygulamasındaki sekiz Shapley değerini içeren phi_forest dizisi
bulunmaktadır. Hasta,
X_test.loc[172] satırıdır. Sekiz değişken age, sex, trestbps, chol, thalach, exang, oldpeak ve göğüs
ağrısı tipidir;
üç cp sütunu birlikte tek bir değişkendir.
2. LIME'ı uygula: np.random.default_rng(2026) ile 2.000 komşu üret; her komşuda her değişken ya
hastanın değerini
korusun ya da X_train'den rastgele seçilen bir hastanın değerini alsın (olasılık yarı yarıya). Orman
her komşuya bir
olasılık versin. Uzaklık, değiştirilen değişken sayısının karekökü; ağırlık exp(−uzaklık² /
genişlik²), genişlik
0,75 × √8 olsun.
3. Komşuların 0/1 koruma tablosuna, bu ağırlıklarla Ridge(alpha=1.0) kur. Sekiz katsayıyı lime_coef
adıyla sakla,
phi_forest ile yan yana yazdır ve iki vektörün korelasyonunu lime_corr adıyla sakla.
4. Aynı hesabı 1'den 20'ye kadar seed değerleriyle, 2.000 ve 100 komşu için tekrarla ve her durumda
mutlak değeri en
büyük katsayının hangi değişkene ait olduğunu say.
```

**Beklenen sonuç.** LIME'ın sekiz katsayısı ile ormanın Shapley değerleri arasındaki korelasyon 0,9'un üstündedir (lime_coef ve lime_corr; eğitimin kodunda 0,995).

## Durak 2: Görüntüde ve tabloda açıklama: Grad-CAM ve SHAP

### Uygulama 2.1: Ekokardiyografi ağı nereye bakıyor? Grad-CAM

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-4)

#### Prompt 2.1: Bir EF ağı ve Grad-CAM haritaları

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Bellekte CAMUS'un 300 hastasından oluşturulmuş şu diziler bulunmaktadır: echo_x (600 × 2 × 96 ×
96, float32;
her görüntünün diyastol sonu ve sistol sonu karesi, 0 ile 1 arası), echo_y (600; hastanın EF değeri
yüzde 45'in
altındaysa 1), outline (600 × 96 × 96; uzmanın sol ventrikül boşluğu ve miyokard sınırının içi True)
ve echo_set
(600; "training", "validation" ya da "test").
2. PyTorch ile küçük bir evrişimli ağ kur: Kanal sayıları 2 → 16 → 32 → 64 → 64 olan dört blok; her
blok
Conv2d(3 × 3, padding=1), BatchNorm2d, ReLU ve MaxPool2d(2); ardından AdaptiveAvgPool2d(1),
Dropout(0.3) ve
Linear(64, 1). torch.manual_seed(2026) ile kur; Adam (öğrenme hızı 0,001, weight_decay 1e-4), 32
görüntülük
karıştırılmış gruplar ve BCEWithLogitsLoss ile 30 epoch eğit; her grubu her yönde en fazla 4 piksel
torch.roll ile
kaydır. Doğrulama AUC değeri en iyi olan epoch'taki ağırlıkları tut ve test AUC değerini auc_echo
adıyla sakla.
3. Grad-CAM'i son bloğun ReLU katmanı için uygula: Bir kancayla katmanın çıktısını yakala, ağın
çıktısının bu
çıktıya göre gradyanını hesapla, her kanalın gradyanlarının ortalamasını ağırlık olarak kullan,
ağırlıklı toplamı
ReLU'dan geçir ve 96 × 96'ya çift doğrusal yöntemle büyüt.
4. Test görüntülerinin her biri için haritanın ağırlığının outline içine düşen payını hesapla.
Payların ortalamasını
inside_mean, outline alanının (maskenin ortalaması) test görüntülerindeki ortalamasını area_mean
adıyla sakla ve yazdır.
```

**Beklenen sonuç.** Ağın test AUC değeri 0,70 ile 0,95 arasındadır ve haritaların sınır içindeki payı sınırın alanından büyüktür (auc_echo, inside_mean ve area_mean; eğitimin kodunda 0,800, 0,319 ve 0,213).

### Uygulama 2.2: Mini proje: KAH tahmin modelinde SHAP: Hangi klinik faktör (LDL, yaş, EF?) modeli en çok etkiliyor?

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-5)

#### Prompt 2.2: Kayıt sisteminin KAH modelinde LDL, yaş ve EF

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal kliniğin kayıt sistemini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
adresinden indir (dosya varsa yeniden indirme) ve oku. cad sütunu koroner arter hastalığını (1 ya da
0) vermektedir.
2. Dokuz faktör kullan: age, sex (erkekler için 1 olan male sütunu), smoker, diabetes, hypertension,
family_history,
ldl, hdl ve lvef. Hastaların yüzde 25'ini cad oranını koruyarak teste ayır (random_state=2026). 200
ağaçlı ve
min_samples_leaf=10 olan bir RandomForestClassifier kur (random_state=2026); test AUC değerini
auc_reg adıyla sakla.
3. Eğitim hastalarından 100 arka plan hastası ve test hastalarından 100 hasta seç (sample,
random_state=2026). Her test
hastası için dokuz faktörün 512 koalisyonunun değerini (koalisyondakiler hastanın, ötekiler her arka
plan hastasının
değerini alır; değer ormanın olasılıklarının ortalamasıdır) ve kesin Shapley değerlerini hesapla.
4. Her faktörün 100 hastadaki ortalama mutlak Shapley değerini büyükten küçüğe sıralanmış bir pandas
serisi olarak
ranking adıyla sakla ve yazdır.
```

**Beklenen sonuç.** Ormanın test AUC değeri 0,75 ile 0,88 arasındadır ve sıralama EF ile başlamaktadır (auc_reg ve ranking; eğitimin kodunda 0,816 ve 0,177 ile EF).

## Durak 3: Güvenilirlik: Kayma, kalibrasyon ve alt gruplar

### Uygulama 3.1: İki hastane arasındaki distribüsyon kayması ve gözlenen eksi beklenen olaylar

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 6](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-6)

#### Prompt 3.1: İki hastane ayrılabiliyor mu ve model ne zaman kayıyor?

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Bellekte göğüs ağrısı ünitesinin A ve B hastanelerinin girdileri olan XA (4.000 satır) ve XB
(1.000 satır)
tabloları (aynı 19 sütun), B'nin sonlanımları yB (30 gün içinde MACE, 1 ya da 0) ve A'nın eğitim
başvurularıyla
kurulmuş risk modelinin B için verdiği riskler pB bulunmaktadır. B'nin satırları geliş sırasındadır.
2. Alan sınıflandırıcısı: XA ve XB'yi alt alta birleştir; A için 0, B için 1 olan bir hedef oluştur.
StandardScaler
ve LogisticRegression(max_iter=5000) içeren bir pipeline ile, StratifiedKFold(5, shuffle=True,
random_state=2026)
katlarında cross_val_predict kullanarak B olma olasılıklarını tahmin et ve AUC değerini domain_auc
adıyla sakla.
Her sütun tek başına kullanıldığında AUC değeri en büyük olan beş sütunu A ve B ortalamalarıyla
birlikte yazdır.
3. Gözlenen eksi beklenen olaylar: D_m = (yB − pB)'nin ilk m başvurudaki toplamı, bant ±1,96 ×
√(pB(1 − pB)'nin ilk m
başvurudaki toplamı). |D_m| değerinin bandı ilk kez aştığı başvurunun sıra numarasını (1'den
başlayarak) alarm_at
adıyla sakla; D ve bandı başvuru sırasına göre bir grafikte çiz.
```

**Beklenen sonuç.** Alan sınıflandırıcısının AUC değeri 0,60 ile 0,80 arasındadır ve gözlenen eksi beklenen olaylar banttan 100 ile 800. başvurular arasında çıkmaktadır (domain_auc ve alarm_at; eğitimin kodunda 0,687 ve 344. başvuru).

### Uygulama 3.2: Kalibrasyon ve güven skoru: Model ne zaman tek başına karar vermelidir?

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-7)

#### Prompt 3.2: Ormanın kalibrasyonu ve seçici tahmin

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Bellekte 2.2 uygulamasındaki kayıt sisteminin KAH ormanı forest_reg, test hastalarının girdileri Xr_test
ve sonuçları
yr_test (koroner arter hastalığı, 1 ya da 0) bulunmaktadır.
2. Ormanın test olasılıklarını hesapla. Brier skorunu brier adıyla sakla. Kalibrasyon eğimini,
logit(p) tek
girdi olan bir lojistik regresyonun katsayısı olarak; kalibrasyon sabitini, eğim 1'e sabitken
logit(p)'ye eklenen
ve olasılığı en çok artıran sabit olarak hesapla (p'yi 0,0001 ile 0,9999 arasında sınırla).
3. Olasılıkları 10 eşit aralığa böl; her aralıkta ortalama olasılığı ve gözlenen oranı yazdır.
4. Güven skoru max(p, 1 − p) olsun ve 0,5 eşiğinde karar verilsin. 0,5, 0,6, 0,7, 0,8 ve 0,9 güven
düzeylerinin her
biri için güveni bu düzeye ulaşan hastaların oranını ve bu hastalardaki doğruluğu bir pandas
tablosunda coverage
adıyla sakla ve yazdır.
```

**Beklenen sonuç.** Brier skoru 0,15 ile 0,20 arasındadır ve 0,8 güvendeki doğruluk bütün hastalardakinden yüksektir (brier ve coverage; eğitimin kodunda 0,176, 0,885 ve 0,736).

### Uygulama 3.3: Alt gruplarda performans: Cinsiyet ve yaş

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-3-3-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-8)

#### Prompt 3.3: Bir taburculuk eşiğinde alt gruplar

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Bellekte göğüs ağrısı ünitesinin A hastanesi başvurularını içeren A tablosu (sütunlar arasında
sex, age, heart ve
mace30 bulunmaktadır), doğrulama ve test kümelerinin mantıksal dizileri va ve te, sonuçlar y ve risk
modelinin A için
verdiği riskler pA bulunmaktadır.
2. Taburculuk eşiğini doğrulama kümesinde seç: Doğrulama başvurularında HEART skoru 3 ya da altında
olanların oranını
bul ve pA'nın doğrulama değerlerinin bu orandaki yüzdelik değerini eşik olarak al. Riski eşikte ya
da altında olan
başvurular eve gönderilmektedir.
3. Test başvurularında yedi grup için bir tablo oluştur: hepsi, kadınlar, erkekler, 65 yaş altı, 65
yaş ve üstü, 65 yaş
altı kadınlar ve 65 yaş altı erkekler. Her grup için başvuru ve olay sayısı, AUC, ortalama risk,
gözlenen olay oranı,
yüzde 95 Wilson aralığıyla duyarlılık (eşiğin üstündeki olayların oranı), özgüllük ve eve gönderilen
oran yer alsın.
Tabloyu subgroups adıyla, grup adları satır adı olacak biçimde sakla ve yazdır.
```

**Beklenen sonuç.** Alt grup tablosunda en az beş grup bulunmaktadır, bütün test başvurularındaki duyarlılık 0,85 ile 0,97 arasındadır ve en az bir alt grubun duyarlılığı daha düşüktür (subgroups; eğitimin kodunda bütün başvurularda 0,918, 65 yaş altındaki erkeklerde 0,800).

## Haftanın projesi: Grad-CAM ile ekokardiyografi modelinin nereye baktığını görselleştirme ve uzman yorumuyla karşılaştırma

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. CAMUS'un 300 hastasının görüntülerini, uzman sınırlarını ve bilgi dosyalarını 2.1 uygulamasındaki gibi
indir ve echo_x, echo_y, outline, echo_set, views (hasta, görüntü) ve info (EF ve ImageQuality
sütunlarıyla) dizilerini oluştur. 2.1 uygulamasındaki küçük ağı Prompt 2.1'deki gibi eğit.
2. Test AUC değerini 100 görüntüde ve iki görüntünün olasılıkları ortalanarak 50 hastada hesapla;
hastaları yerine koyarak çeken 2.000 bootstrap örneğinden yüzde 95 aralıklarını yazdır.
3. 100 test görüntüsünün son bloğun ReLU katmanı için Grad-CAM haritalarını hesapla. Her harita için
ağırlığının outline içine düşen payını, en güçlü pikselinin outline içinde olup olmadığını ve
outline alanını bul. Bu üç ölçünün ortalamasını hepsi, düşük EF, normal EF, doğru tahmin, yanlış
tahmin ve Good, Medium, Poor görüntü kalitesi grupları için bir tabloda yazdır.
4. Sağlamlık testi: Ağın iki kopyasını 1'den 20'ye kadar seed değerleriyle oluştur; birinde son blok
ve çıkış katmanı ("top"), ötekinde bütün katmanlar ("all") reset_parameters ile yeni rastgele
ağırlıklar alsın. Her kopyanın haritalarının eğitilmiş ağınkilerle Spearman sıra korelasyonunu ve
sınırın içindeki payını hesapla; sonuçları part, seed, rho ve inside sütunlu draws tablosunda sakla
ve her part için medyanı, en küçüğü ve en büyüğü yazdır.
5. patient0051'in iki test görüntüsü için ağın olasılığını, haritanın sınırın içindeki payını ve en
güçlü pikselin yerini yazdır; payları görüntü adı anahtar olan case_inside sözlüğünde sakla. İki
görüntünün sistol sonu karesini harita ve uzman sınırıyla birlikte çiz.
```

**Beklenen sonuç.** patient0051'in iki görüntüsündeki haritaların sınır içindeki payları case_inside adlı sözlükte, sağlamlık testinin 40 satırı da draws adlı tabloda yer almaktadır (eğitimin kodunda 2CH için 0,426, 4CH için 0,150).

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
