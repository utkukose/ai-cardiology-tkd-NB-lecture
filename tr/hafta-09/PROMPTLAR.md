# 9. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[9. hafta](README.md) · [English](../../en/week-09/PROMPTS.md)

Bu dosyada 9. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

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
1. UCI Heart Disease veri setindeki Cleveland dosyasını şu adresten indir; dosya varsa yeniden
indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
Dosyada başlık satırı yoktur; sütunlar sırasıyla age, sex, cp, trestbps, chol, fbs, restecg,
thalach, exang, oldpeak, slope, ca, thal ve num'dur ve eksik değerler soru işaretiyle (?)
yazılmıştır. Hastalık sütunu (disease), num değeri 0'dan büyükse 1, değilse 0 olsun.
2. Değişkenler age, sex, trestbps, chol, thalach, exang, oldpeak ve cp olsun. Göğüs ağrısı tipini
veren cp sütununu (1, 2, 3 ya da 4) gösterge sütunlarına çevir: 2, 3 ve 4 numaralı tiplerin her biri
için, hasta o tipteyse 1, değilse 0 olan bir sütun oluştur; 1 numaralı tip başvuru tipi olsun.
Hastaların yüzde 25'ini, disease oranını koruyarak test kümesine ayır.
3. İki model kur: Sütunları eğitim kümesindeki ortalama ve standart sapmayla standartlaştıran bir
lojistik regresyon ve 300 ağaçlı bir rastgele orman (random forest). İki modelle elde edilen test
AUC değerlerini yazdır; lojistik regresyonla hesaplanan değeri auc_logistic, rastgele ormanla
hesaplanan değeri auc_forest adıyla sakla. Rastgelelik gereken her yerde 2026 sayısını kullan.
4. Lojistik regresyondaki katsayıları üstel fonksiyonla (e üzeri katsayı) bir standart sapma başına
odds oranlarına çevir ve yazdır. Rastgele ormanda her değişkene verilen önem değerlerini
(ağaçlardaki ortalama safsızlık azalması), göğüs ağrısı tipinin üç gösterge sütununu tek bir
değişkende toplayarak büyükten küçüğe yazdır.
```

**Beklenen sonuç.** Lojistik regresyonla ve rastgele ormanla elde edilen test AUC değerleri 0,85 ile 0,97 arasındadır (auc_logistic ve auc_forest; eğitimde verilen kodda 0,931 ve 0,904).

### Uygulama 1.2: Bir hastanın Shapley değerleri ve bütün hastalara geçiş

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-2)

#### Prompt 1.2: 172 numaralı hastanın Shapley değerleri

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. UCI Heart Disease veri setindeki Cleveland dosyasını şu adresten indir; dosya varsa yeniden
indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
Dosyada başlık satırı yoktur; sütunlar sırasıyla age, sex, cp, trestbps, chol, fbs, restecg,
thalach, exang, oldpeak, slope, ca, thal ve num'dur ve eksik değerler soru işaretiyle (?)
yazılmıştır. Hastalık sütunu (disease), num değeri 0'dan büyükse 1, değilse 0 olsun.
2. Değişkenler age, sex, trestbps, chol, thalach, exang, oldpeak ve cp olsun. Göğüs ağrısı tipini
veren cp sütununu (1, 2, 3 ya da 4) gösterge sütunlarına çevir: 2, 3 ve 4 numaralı tiplerin her biri
için, hasta o tipteyse 1, değilse 0 olan bir sütun oluştur; 1 numaralı tip başvuru tipi olsun.
Hastaların yüzde 25'ini, disease oranını koruyarak test kümesine ayır. 300 ağaçlı bir rastgele orman
(random forest) eğit. Rastgelelik gereken her yerde 2026 sayısını kullan.
3. Hasta, dosyadaki satırlar 0'dan başlayarak numaralandığında 172 numaralı satırdaki hastadır
(dosyanın 173. satırı). Sekiz değişken kullan: age, sex, trestbps, chol, thalach, exang, oldpeak ve
göğüs ağrısı tipi; göğüs ağrısı tipinin üç gösterge sütunu birlikte tek bir değişkendir.
4. Bu hasta için sekiz değişkenin oluşturabileceği 256 koalisyonun her birinin değerini hesapla:
Koalisyondaki değişkenler hastanın değerlerini korurken öteki değişkenler eğitim kümesindeki her
hastanın değerlerini alsın; koalisyonun değeri, rastgele ormanın bu satırlar için verdiği
olasılıkların ortalamasıdır. Her değişkenin kesin Shapley değerini, değişkeni içermeyen her S
koalisyonu için değişken eklendiğinde değerde oluşan artışın |S|! (n − |S| − 1)! / n! ağırlıklı
toplamı olarak hesapla (n = 8) ve phi_forest adlı sekiz öğeli bir dizide sakla.
5. Değerleri büyükten küçüğe yazdır. Rastgele ormanın hasta için verdiği olasılığı pred_172, eğitim
kümesindeki hastalar için verdiği olasılıkların ortalamasını pred_mean adıyla sakla ve sekiz değerin
toplamının pred_172 − pred_mean farkına eşit olduğunu göster.
```

**Beklenen sonuç.** Rastgele ormanla 172 numaralı hasta için hesaplanan sekiz Shapley değerinin toplamı, hastanın tahmini ile eğitim hastaları için ortalama tahmin arasındaki farka eşittir ve en büyük değer 0,12 ile 0,19 arasındadır (phi_forest, pred_172 ve pred_mean; eğitimde verilen kodda göğüs ağrısı tipi için 0,155).

### Uygulama 1.3: 172 numaralı hasta için LIME ve LIME'ın kararlılığı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-1-3-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-3)

#### Prompt 1.3: 172 numaralı hasta için LIME

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. UCI Heart Disease veri setindeki Cleveland dosyasını şu adresten indir; dosya varsa yeniden
indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
Dosyada başlık satırı yoktur; sütunlar sırasıyla age, sex, cp, trestbps, chol, fbs, restecg,
thalach, exang, oldpeak, slope, ca, thal ve num'dur ve eksik değerler soru işaretiyle (?)
yazılmıştır. Hastalık sütunu (disease), num değeri 0'dan büyükse 1, değilse 0 olsun.
2. Değişkenler age, sex, trestbps, chol, thalach, exang, oldpeak ve cp olsun. Göğüs ağrısı tipini
veren cp sütununu (1, 2, 3 ya da 4) gösterge sütunlarına çevir: 2, 3 ve 4 numaralı tiplerin her biri
için, hasta o tipteyse 1, değilse 0 olan bir sütun oluştur; 1 numaralı tip başvuru tipi olsun.
Hastaların yüzde 25'ini, disease oranını koruyarak test kümesine ayır. 300 ağaçlı bir rastgele orman
(random forest) eğit. Rastgelelik gereken her yerde 2026 sayısını kullan.
3. Hasta, dosyadaki satırlar 0'dan başlayarak numaralandığında 172 numaralı satırdaki hastadır
(dosyanın 173. satırı). Sekiz değişken kullan: age, sex, trestbps, chol, thalach, exang, oldpeak ve
göğüs ağrısı tipi; göğüs ağrısı tipinin üç gösterge sütunu birlikte tek bir değişkendir. Bu hasta
için sekiz değişkenin oluşturabileceği 256 koalisyonun her birinin değerini hesapla: Koalisyondaki
değişkenler hastanın değerlerini korurken öteki değişkenler eğitim kümesindeki her hastanın
değerlerini alsın; koalisyonun değeri, rastgele ormanın bu satırlar için verdiği olasılıkların
ortalamasıdır. Her değişkenin kesin Shapley değerini, değişkeni içermeyen her S koalisyonu için
değişken eklendiğinde değerde oluşan artışın |S|! (n − |S| − 1)! / n! ağırlıklı toplamı olarak
hesapla (n = 8) ve bu sekiz değeri phi_forest adıyla sakla.
4. LIME'ı uygula: 2.000 komşu üret; her komşuda her değişken ya hastanın değerini korusun ya da
eğitim kümesinden rastgele seçilen bir hastanın değerini alsın (her değişken için olasılık yarı
yarıya). Rastgele orman her komşu için bir olasılık versin. Bir komşunun uzaklığı, değiştirilen
değişken sayısının karekökü; ağırlığı exp(−uzaklık² / genişlik²) olsun; genişlik 0,75 × √8'dir.
Komşuların, korunan değişken için 1 ve değiştirilen değişken için 0 olan koruma tablosu üzerinde, bu
ağırlıklarla bir ridge regresyonu (L2 düzenlileştirme katsayısı 1) kur. Sekiz katsayıyı lime_coef
adıyla sakla, Shapley değerleriyle yan yana yazdır ve iki dizinin korelasyonunu lime_corr adıyla
sakla. Rastgelelik gereken her yerde 2026 sayısını kullan.
5. Aynı LIME hesabını, rastgelelik için 1'den 20'ye kadar her sayıyla, 2.000 ve 100 komşu için
tekrarla ve her durumda mutlak değeri en büyük katsayının hangi değişkende olduğunu say.
```

**Beklenen sonuç.** LIME ile elde edilen sekiz katsayı ile rastgele ormanın Shapley değerleri arasındaki korelasyon 0,9'un üstündedir (lime_coef ve lime_corr; eğitimde verilen kodda 0,995).

## Durak 2: Görüntüde ve tabloda açıklama: Grad-CAM ve SHAP

### Uygulama 2.1: Ekokardiyografi ağı nereye bakıyor? Grad-CAM

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-4)

#### Prompt 2.1: Bir EF ağı ve Grad-CAM haritaları

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. CAMUS ekokardiyografi veri setindeki dosyaların listesini şu adresten indir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın kümesi (split: training, validation ya da
testing), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır. Adları sıralandığında
training kümesindeki ilk 200 hastayı, validation ve testing kümelerindeki bütün hastaları al. Bu
hastaların 2CH ve 4CH görüntülerindeki diyastol sonu (ED) ve sistol sonu (ES) karelerini (örneğin
patient0001_2CH_ED.nii.gz), uzmanların bu karelerde çizdiği sınırları (adı _gt ile biten dosyalar,
örneğin patient0001_2CH_ED_gt.nii.gz) ve Info_2CH.cfg ile Info_4CH.cfg dosyalarını indir. Bir
dosyanın indirme adresi, listedeki patient ve file değerleriyle oluşturulmaktadır; örneğin
patient0001_2CH_ED.nii.gz dosyasının adresi şudur:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Her hastanın dosyalarını, camus klasörünün içinde hastanın adıyla açılan bir klasöre (örneğin
camus/patient0001) kaydet; daha önce indirilmiş dosyaları yeniden indirme.
2. Kareleri ve sınırları NIfTI biçiminde oku ve devrik hâline getir (satırlar ve sütunlar yer
değiştirsin). Kareleri çift doğrusal aradeğerlemeyle (bilinear) 96 × 96 piksele küçült ve 255'e böl;
sınırları en yakın komşu yöntemiyle 96 × 96 piksele küçült. Sınır dosyalarında 1 sol ventrikül
boşluğunu, 2 miyokardı, 3 sol atriyumu göstermektedir. Her hastanın her görüntüsü (2CH ya da 4CH)
bir örnektir: ED ve ES kareleri iki kanal olsun. Her örnekte uzman sınırının içi, ED ya da ES sınır
dosyasında değeri 1 ya da 2 olan piksellerden oluşsun. Etiket, görüntünün bilgi dosyasında
(Info_2CH.cfg ya da Info_4CH.cfg) "EF:" ile başlayan satırdaki değerin 45'in altında olmasıdır.
Örnekleri hastanın kümesine göre eğitim, doğrulama ve test kümelerine ayır.
3. Evrişimli bir ağ kur: Her biri boyutu koruyan 3 × 3 evrişim, batch normalizasyonu, ReLU ve 2 × 2
max pooling içeren, kanal sayıları 16, 32, 64 ve 64 olan dört blok; ardından her kanalın konumlar
üzerinden ortalaması, 0,3 oranında dropout ve tek çıktılı bir doğrusal katman. Ağı Adam yöntemiyle
(öğrenme hızı 0,001, ağırlık bozunumu 0,0001), her epoch'ta karıştırılan 32 görüntülük batch'ler ve
ikili çapraz entropiyle 30 epoch eğit. Her batch'teki görüntüleri her yönde en fazla 4 piksel
rastgele ve döngüsel olarak kaydır. Her epoch'tan sonra doğrulama AUC değerini hesapla ve bu değerin
en yüksek olduğu epoch'taki ağırlıkları kullan. Test AUC değerini auc_echo adıyla sakla. Rastgelelik
gereken her yerde 2026 sayısını kullan.
4. Test görüntülerinin Grad-CAM haritalarını hesapla. Grad-CAM'i son bloktaki ReLU katmanının
çıktısı için uygula: Bu çıktıyı ve ağın çıktısının (logit) bu çıktıya göre gradyanını al; her
kanalda gradyanların konumlar üzerindeki ortalamasını o kanalın ağırlığı olarak kullan; kanalların
ağırlıklı toplamını ReLU'dan geçir ve 96 × 96 piksele çift doğrusal aradeğerlemeyle büyüt.
5. Her haritada toplam ağırlığın uzman sınırının içine düşen payını hesapla. Test görüntülerinde bu
payların ortalamasını inside_mean, uzman sınırının kapladığı alanın (sınırın içindeki piksellerin
oranı) ortalamasını area_mean adıyla sakla ve yazdır.
```

**Beklenen sonuç.** Ağla elde edilen test AUC değeri 0,70 ile 0,95 arasındadır ve haritalarda sınırın içine düşen pay sınırın kapladığı alandan büyüktür (auc_echo, inside_mean ve area_mean; eğitimde verilen kodda 0,800, 0,319 ve 0,213).

### Uygulama 2.2: Mini proje: KAH tahmin modelinde SHAP: Hangi klinik faktör (LDL, yaş, EF?) modeli en çok etkiliyor?

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-5)

#### Prompt 2.2: Kayıt sisteminin KAH modelinde LDL, yaş ve EF

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal klinikteki kayıt sisteminde yer alan hastaların tablosunu şu adresten indir; dosya varsa
yeniden indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
Tabloda her satır bir hastadır; cad sütunu koroner arter hastalığını (1 ya da 0) vermektedir.
2. Dokuz faktör kullan: age, sex sütunu M olan erkekler için 1 ve kadınlar için 0 olan bir cinsiyet
sütunu, smoker, diabetes, hypertension, family_history, ldl, hdl ve lvef. Hastaların yüzde 25'ini,
cad oranını koruyarak test kümesine ayır. Yapraklarında en az 10 hasta bulunan 200 ağaçlı bir
rastgele orman (random forest) eğit. Rastgelelik gereken her yerde 2026 sayısını kullan. Test AUC
değerini auc_reg adıyla sakla.
3. Eğitim kümesinden rastgele 100 arka plan hastası ve test kümesinden rastgele 100 hasta seç. Her
test hastası için dokuz faktörün oluşturabileceği 512 koalisyonun her birinin değerini hesapla:
Koalisyondaki faktörler hastanın değerlerini korurken öteki faktörler arka plandaki her hastanın
değerlerini alsın; koalisyonun değeri, rastgele ormanın bu satırlar için verdiği olasılıkların
ortalamasıdır. Her faktörün kesin Shapley değerini, faktörü içermeyen her S koalisyonu için faktör
eklendiğinde değerde oluşan artışın |S|! (n − |S| − 1)! / n! ağırlıklı toplamı olarak hesapla (n =
9).
4. Her faktör için 100 hastadaki mutlak Shapley değerlerinin ortalamasını hesapla. Bu ortalamaları
faktörlerin adlarıyla (age, sex, smoker, diabetes, hypertension, family_history, ldl, hdl ve lvef)
etiketlenmiş ve büyükten küçüğe sıralanmış bir seri olarak ranking adıyla sakla ve yazdır.
```

**Beklenen sonuç.** Rastgele ormanla elde edilen test AUC değeri 0,75 ile 0,88 arasındadır ve sıralama EF ile başlamaktadır (auc_reg ve ranking; eğitimde verilen kodda 0,816 ve 0,177 ile EF).

## Durak 3: Güvenilirlik: Kayma, kalibrasyon ve alt gruplar

### Uygulama 3.1: İki hastane arasındaki distribüsyon kayması ve gözlenen eksi beklenen olaylar

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 6](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-6)

#### Prompt 3.1: İki hastane ayrılabiliyor mu ve model ne zaman kayıyor?

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Göğüs ağrısı ünitesine A ve B hastanelerinde yapılan başvuruların tablolarını indir; dosyalar
varsa yeniden indirme. Tablolar şu adreslerdedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_B.csv
Her satır bir başvurudur; set sütununda kümenin adı (training, validation ya da test), mace30
sütununda ise 30 gün içinde MACE gelişip gelişmediği (1 ya da 0) yer almaktadır. B hastanesindeki
bütün başvurular dış doğrulama içindir ve tabloda geliş sırasıyla yer almaktadır.
2. Her başvuru için 19 girdi oluştur. Klinik tablo: age, sex sütunu M olan erkekler için 1 ve
kadınlar için 0 olan bir cinsiyet sütunu, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp ve egfr. Troponin: troponin_0h ve troponin_1h değerlerini
troponin_url değerine bölerek üst referans sınırının katlarına çevir ve dört sütun oluştur:
Gelişteki katın doğal logaritması, bir saat sonraki katın doğal logaritması (bir saat sonraki değer
eksikse gelişteki kat kullanılsın), bir saat sonraki kat eksi gelişteki kat (eksikse 0) ve bir saat
sonraki değerin ölçülüp ölçülmediği (1 ya da 0). Ekokardiyogram: echo_done, lvef (eksikse 60) ve
rwma (eksikse 0). Girdileri iki hastane için aynı kurallarla oluştur.
3. Risk modeli: A hastanesindeki eğitim kümesinde, 19 girdiyi eğitim kümesindeki ortalama ve
standart sapmayla standartlaştıran ve düzenlileştirme için C = 0,1 kullanan bir lojistik regresyon
kur. Modelle B hastanesindeki başvuruların risklerini hesapla.
4. Alan sınıflandırıcısı: İki hastanedeki başvuruların girdilerini alt alta birleştir ve A hastanesi
için 0, B hastanesi için 1 olan bir hedef oluştur. Girdileri standartlaştıran bir lojistik
regresyonla, beş katlı ve katmanlı çapraz doğrulamada (katlar karıştırılarak) her başvurunun B
hastanesinden gelme olasılığını, başvurunun yer almadığı katlarla eğitilen modelden tahmin et. Bu
olasılıklarla AUC değerini hesapla ve domain_auc adıyla sakla. Her girdi tek başına kullanıldığında
iki hastaneyi ayırma AUC değerini hesapla (değer 0,5'ten küçükse 1 eksi değeri al); AUC değeri en
büyük beş girdiyi, iki hastanedeki ortalamalarıyla birlikte yazdır. Rastgelelik gereken her yerde
2026 sayısını kullan.
5. Gözlenen eksi beklenen olaylar: B hastanesindeki ilk m başvuruda gözlenen MACE sayısı eksi
risklerin toplamı D_m olsun; bant ±1,96 × √(ilk m başvuruda p(1 − p) değerlerinin toplamı) olsun (p
risk). |D_m| değerinin bandı ilk kez aştığı başvurunun sıra numarasını (1'den başlayarak) alarm_at
adıyla sakla. D_m değerlerini ve bandı başvuru sırasına göre bir grafikte çiz.
```

**Beklenen sonuç.** Alan sınıflandırıcısıyla elde edilen AUC değeri 0,60 ile 0,80 arasındadır ve gözlenen eksi beklenen olaylar banttan 100 ile 800. başvurular arasında çıkmaktadır (domain_auc ve alarm_at; eğitimde verilen kodda 0,687 ve 344. başvuru).

### Uygulama 3.2: Kalibrasyon ve güven skoru: Model ne zaman tek başına karar vermelidir?

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-7)

#### Prompt 3.2: Ormanın kalibrasyonu ve seçici tahmin

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal klinikteki kayıt sisteminde yer alan hastaların tablosunu şu adresten indir; dosya varsa
yeniden indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
Tabloda her satır bir hastadır; cad sütunu koroner arter hastalığını (1 ya da 0) vermektedir.
2. Dokuz faktör kullan: age, sex sütunu M olan erkekler için 1 ve kadınlar için 0 olan bir cinsiyet
sütunu, smoker, diabetes, hypertension, family_history, ldl, hdl ve lvef. Hastaların yüzde 25'ini,
cad oranını koruyarak test kümesine ayır. Yapraklarında en az 10 hasta bulunan 200 ağaçlı bir
rastgele orman (random forest) eğit. Rastgelelik gereken her yerde 2026 sayısını kullan.
3. Rastgele ormanın test kümesindeki hastalar için verdiği olasılıkları (p) hesapla ve p'yi 0,0001
ile 0,9999 arasında sınırla. Brier skorunu brier adıyla sakla. Kalibrasyon eğimi, logit(p) = ln(p /
(1 − p)) değerinin tek girdi olduğu ve düzenlileştirme kullanılmayan bir lojistik regresyondaki
katsayıdır. Kalibrasyon sabiti, eğim 1'e sabitken logit(p) değerine eklendiğinde olabilirliği
(likelihood) en büyük yapan sabittir. İkisini hesapla ve yazdır.
4. Olasılıkları 0 ile 1 arasında 10 eşit aralığa böl; her aralıkta ortalama olasılığı ve gözlenen
oranı yazdır.
5. Güven skoru max(p, 1 − p) olsun ve karar 0,5 eşiğiyle verilsin. 0,5, 0,6, 0,7, 0,8 ve 0,9 güven
düzeylerinin her biri için güveni bu düzeye ulaşan hastaların oranını ve bu hastalarda kararın
doğruluğunu hesapla. Sonuçları, satırları bu beş düzey, sütunları sırasıyla hastaların oranı ve
doğruluk olan bir tablo olarak coverage adıyla sakla ve yazdır.
```

**Beklenen sonuç.** Brier skoru 0,15 ile 0,20 arasındadır ve 0,8 güvendeki doğruluk bütün hastalardakinden yüksektir (brier ve coverage; eğitimde verilen kodda 0,176, 0,885 ve 0,736).

### Uygulama 3.3: Alt gruplarda performans: Cinsiyet ve yaş

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=stop-3-3-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-09/ders.html#topic-8)

#### Prompt 3.3: Bir taburculuk eşiğinde alt gruplar

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Göğüs ağrısı ünitesine A hastanesinde yapılan başvuruların tablosunu şu adresten indir; dosya
varsa yeniden indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
Her satır bir başvurudur; set sütununda kümenin adı (training, validation ya da test), mace30
sütununda 30 gün içinde MACE gelişip gelişmediği (1 ya da 0), heart sütununda ise HEART skoru yer
almaktadır; sex sütunu M ya da F, age sütunu yaştır.
2. Her başvuru için 19 girdi oluştur. Klinik tablo: age, sex sütunu M olan erkekler için 1 ve
kadınlar için 0 olan bir cinsiyet sütunu, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp ve egfr. Troponin: troponin_0h ve troponin_1h değerlerini
troponin_url değerine bölerek üst referans sınırının katlarına çevir ve dört sütun oluştur:
Gelişteki katın doğal logaritması, bir saat sonraki katın doğal logaritması (bir saat sonraki değer
eksikse gelişteki kat kullanılsın), bir saat sonraki kat eksi gelişteki kat (eksikse 0) ve bir saat
sonraki değerin ölçülüp ölçülmediği (1 ya da 0). Ekokardiyogram: echo_done, lvef (eksikse 60) ve
rwma (eksikse 0).
3. Risk modeli: A hastanesindeki eğitim kümesinde, 19 girdiyi eğitim kümesindeki ortalama ve
standart sapmayla standartlaştıran ve düzenlileştirme için C = 0,1 kullanan bir lojistik regresyon
kur. Modelle bütün başvuruların risklerini hesapla.
4. Taburculuk eşiğini doğrulama kümesinde seç: Doğrulama başvurularında HEART skoru 3 ya da altında
olanların oranını bul ve doğrulama başvurularındaki risklerin bu orana karşılık gelen yüzdeliğini
eşik olarak al. Riski eşikte ya da eşiğin altında olan başvurular eve gönderilmektedir.
5. Test başvurularında yedi grup için bir tablo oluştur: hepsi, kadınlar, erkekler, 65 yaş altı, 65
yaş ve üstü, 65 yaş altı kadınlar ve 65 yaş altı erkekler. Her grup için şu sütunlar bu sırayla yer
alsın: başvuru sayısı, olay sayısı, AUC, ortalama risk, gözlenen olay oranı, duyarlılık (olaylardan
riski eşiğin üstünde olanların oranı), duyarlılığın yüzde 95 Wilson aralığının alt ve üst sınırları,
özgüllük ve eve gönderilen başvuruların oranı. Tabloyu, grup adları satır adı olacak biçimde
subgroups adıyla sakla ve yazdır.
```

**Beklenen sonuç.** Alt grup tablosunda en az beş grup bulunmaktadır, bütün test başvurularındaki duyarlılık 0,85 ile 0,97 arasındadır ve en az bir alt grupta duyarlılık daha düşüktür (subgroups; eğitimde verilen kodda bütün başvurularda 0,918, 65 yaş altındaki erkeklerde 0,800).

## Haftanın projesi: Grad-CAM ile ekokardiyografi modelinin nereye baktığını görselleştirme ve uzman yorumuyla karşılaştırma

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-09/NB09_guvenilirlik_ve_aciklanabilir_yapay_zeka.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. CAMUS ekokardiyografi veri setindeki dosyaların listesini şu adresten indir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/camus/camus_files.csv
Listede her dosyanın ait olduğu hasta (patient), hastanın kümesi (split: training, validation ya da
testing), dosyanın adı (file) ve dosyanın kimliği (item_id) yer almaktadır. Adları sıralandığında
training kümesindeki ilk 200 hastayı, validation ve testing kümelerindeki bütün hastaları al. Bu
hastaların 2CH ve 4CH görüntülerindeki diyastol sonu (ED) ve sistol sonu (ES) karelerini (örneğin
patient0001_2CH_ED.nii.gz), uzmanların bu karelerde çizdiği sınırları (adı _gt ile biten dosyalar,
örneğin patient0001_2CH_ED_gt.nii.gz) ve Info_2CH.cfg ile Info_4CH.cfg dosyalarını indir. Bir
dosyanın indirme adresi, listedeki patient ve file değerleriyle oluşturulmaktadır; örneğin
patient0001_2CH_ED.nii.gz dosyasının adresi şudur:
https://huggingface.co/datasets/miyuki17/CAMUS_public/resolve/main/database_nifti/patient0001/patient0001_2CH_ED.nii.gz
Her hastanın dosyalarını, camus klasörünün içinde hastanın adıyla açılan bir klasöre (örneğin
camus/patient0001) kaydet; daha önce indirilmiş dosyaları yeniden indirme.
2. Kareleri ve sınırları NIfTI biçiminde oku ve devrik hâline getir (satırlar ve sütunlar yer
değiştirsin). Kareleri çift doğrusal aradeğerlemeyle (bilinear) 96 × 96 piksele küçült ve 255'e böl;
sınırları en yakın komşu yöntemiyle 96 × 96 piksele küçült. Sınır dosyalarında 1 sol ventrikül
boşluğunu, 2 miyokardı, 3 sol atriyumu göstermektedir. Her hastanın her görüntüsü (2CH ya da 4CH)
bir örnektir: ED ve ES kareleri iki kanal olsun. Her örnekte uzman sınırının içi, ED ya da ES sınır
dosyasında değeri 1 ya da 2 olan piksellerden oluşsun. Etiket, görüntünün bilgi dosyasında
(Info_2CH.cfg ya da Info_4CH.cfg) "EF:" ile başlayan satırdaki değerin 45'in altında olmasıdır.
Örnekleri hastanın kümesine göre eğitim, doğrulama ve test kümelerine ayır. Bilgi dosyalarındaki
ImageQuality satırından her görüntünün kalitesini (Good, Medium ya da Poor) de oku.
3. Evrişimli bir ağ kur: Her biri boyutu koruyan 3 × 3 evrişim, batch normalizasyonu, ReLU ve 2 × 2
max pooling içeren, kanal sayıları 16, 32, 64 ve 64 olan dört blok; ardından her kanalın konumlar
üzerinden ortalaması, 0,3 oranında dropout ve tek çıktılı bir doğrusal katman. Ağı Adam yöntemiyle
(öğrenme hızı 0,001, ağırlık bozunumu 0,0001), her epoch'ta karıştırılan 32 görüntülük batch'ler ve
ikili çapraz entropiyle 30 epoch eğit. Her batch'teki görüntüleri her yönde en fazla 4 piksel
rastgele ve döngüsel olarak kaydır. Her epoch'tan sonra doğrulama AUC değerini hesapla ve bu değerin
en yüksek olduğu epoch'taki ağırlıkları kullan. Rastgelelik gereken her yerde 2026 sayısını kullan.
4. Test AUC değerini 100 görüntüde ve her hastanın iki görüntüsündeki olasılıklar ortalanarak 50
hastada hesapla; hastaları yerine koyarak çeken 2.000 bootstrap örneğiyle yüzde 95 aralıklarını
yazdır.
5. 100 test görüntüsünün Grad-CAM haritalarını hesapla. Grad-CAM'i son bloktaki ReLU katmanının
çıktısı için uygula: Bu çıktıyı ve ağın çıktısının (logit) bu çıktıya göre gradyanını al; her
kanalda gradyanların konumlar üzerindeki ortalamasını o kanalın ağırlığı olarak kullan; kanalların
ağırlıklı toplamını ReLU'dan geçir ve 96 × 96 piksele çift doğrusal aradeğerlemeyle büyüt. Her
harita için üç ölçü hesapla: Ağırlığın uzman sınırının içine düşen payı, en güçlü pikselin sınırın
içinde olup olmadığı (1 ya da 0) ve sınırın kapladığı alan. Bu üç ölçünün ortalamasını şu gruplar
için bir tabloda yazdır: hepsi, düşük EF, normal EF, doğru tahmin, yanlış tahmin ve Good, Medium,
Poor görüntü kalitesi.
6. Sağlamlık testi: 1'den 20'ye kadar her seed değeri için eğitilmiş ağın iki kopyasını oluştur.
Birinci kopyada ("top") yalnızca son bloğun ve çıkış katmanının, ikinci kopyada ("all") bütün
katmanların ağırlıklarını o seed değeriyle yeniden rastgele başlat. Her kopyanın 100 test haritasını
hesapla; her görüntüde kopyanın haritasıyla eğitilmiş ağın haritası arasındaki Spearman sıra
korelasyonunun ortalamasını rho, haritalarda ağırlığın sınırın içine düşen payının ortalamasını
inside olarak bul. Sonuçları part, seed, rho ve inside sütunlarından oluşan 40 satırlık bir tabloda
draws adıyla sakla ve her part için rho ile inside değerlerinin medyanını, en küçüğünü ve en
büyüğünü yazdır.
7. Adı patient0051 olan hastanın iki test görüntüsü (2CH ve 4CH) için ağın olasılığını, ağırlığın
sınırın içine düşen payını ve en güçlü pikselin yerini yazdır. Payları, görüntü adları (2CH ve 4CH)
anahtar olacak biçimde case_inside adlı bir sözlükte sakla. İki görüntünün sistol sonu karesini,
haritası ve uzman sınırıyla birlikte çiz.
```

**Beklenen sonuç.** Adı patient0051 olan hastanın iki görüntüsündeki haritalarda sınırın içine düşen paylar case_inside adlı sözlükte, sağlamlık testindeki 40 satır da draws adlı tabloda yer almaktadır (eğitimde verilen kodda 2CH için 0,426, 4CH için 0,150).

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
