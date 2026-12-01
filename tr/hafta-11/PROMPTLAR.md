# 11. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[11. hafta](README.md) · [English](../../en/week-11/PROMPTS.md)

Bu dosyada 11. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her prompt, verinin indirilmesinden sonuca kadar uygulamanın tamamını bir YZ aracına yazdırmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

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
Python ile tek bir kod hücresinde çalışacak bir kod yaz. Bir değişkenin değerini kendin uydurma; kod
çalışınca sonucu yazsın.
1. UCI Heart Disease koleksiyonunun Cleveland verisini şu adresten pandas ile oku:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
   Dosyanın başlığı yoktur; sütun adları sırasıyla age, sex, cp, trestbps, chol, fbs, restecg,
thalach, exang, oldpeak, slope, ca, thal, num'dır
   ve eksik değerler ? ile yazılmıştır. Tabloyu heart adıyla tut.
2. num 0'dan büyükse 1, değilse 0 olan disease sütununu ekle.
3. Projenin sorusunu question adlı bir sözlükte tut: Anahtarlar popülasyon, girdi, çıktı, karar,
zaman ve referans olsun;
   değerler, efor testinden sonra anjiyografinin ertelenmesine karar vermek için anlamlı darlık
olasılığını tahmin eden bir modeli tarif etsin.
4. Hastalığın bütün hastalardaki payını prevalence adıyla, göğüs ağrısı tipine (cp) göre hasta
sayısını ve hastalığın payını
   by_chest_pain adlı bir tabloda (sütunlar: patients ve share) hesapla ve ikisini de yazdır.
```

**Beklenen sonuç.** Hastalığın payı 139/303, yani 0,459'dur, soru altı parçasıyla yazılmıştır ve asemptomatik hastalarda pay 105/144, yani 0,729'dur (prevalence, question ve by_chest_pain).

### Uygulama 1.2: Verinin hazırlanması ve modelin seçimi: Denetim, ayırma, örneklem büyüklüğü ve referans

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-2)

#### Prompt 1.2: Denetim, ayırma ve model ailesinin seçimi

```text
Python ile tek bir kod hücresinde çalışacak bir kod yaz. Bir değişkenin değerini kendin uydurma; kod
çalışınca sonucu yazsın.
1. Cleveland verisini şu adresten pandas ile oku:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
   Başlık yoktur; sütunlar age, sex, cp, trestbps, chol, fbs, restecg, thalach, exang, oldpeak,
slope, ca, thal, num'dır ve eksik değerler ? ile yazılmıştır.
   num 0'dan büyükse 1 olan disease sütununu ekle.
2. age, sex, trestbps, chol, thalach, exang, oldpeak ve cp değişkenlerini kullan; cp'yi
pd.get_dummies ile drop_first=True ve dtype=int vererek üç sütuna çevir.
   Bu sekiz değişkende eksik değer sayısını missing adıyla yazdır.
3. Hastaları train_test_split ile test_size=0.25, stratify=disease ve random_state=2026 vererek
X_train, X_test, y_train, y_test olarak ayır.
4. Yalnızca eğitim hastalarında StratifiedKFold (5 kat, shuffle=True, random_state=2026) ile şu üç
modelin çapraz doğrulanmış AUC değerini hesapla:
   age, sex ve cp'nin üç sütunuyla bir referans lojistik regresyon; on sütunla bir lojistik
regresyon; on sütunla 300 ağaçlı, max_depth=4 bir rastgele orman.
   Lojistik regresyonlarda StandardScaler ile bir pipeline kullan. Sonuçları cv_auc adlı bir
sözlükte reference, logistic ve forest anahtarlarıyla tut ve yazdır.
```

**Beklenen sonuç.** Hastalar 227 eğitim ve 76 test hastasına ayrılmıştır; lojistik regresyonun çapraz doğrulanmış AUC değeri 0,84 ile 0,90 arasındadır ve referansınkinden yüksektir (cv_auc; eğitimin kodunda referans 0,822, lojistik regresyon 0,869, rastgele orman 0,848).

### Uygulama 1.3: Modelin eğitimi, optimizasyonu ve açıklaması: Ayar, bootstrap ve katkılar

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-1-3-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-3)

#### Prompt 1.3: Son model, kazancın aralığı ve bir hastanın katkıları

```text
Python ile tek bir kod hücresinde çalışacak bir kod yaz. Bir değişkenin değerini kendin uydurma; kod
çalışınca sonucu yazsın.
1. Cleveland verisini şu adresten oku:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
   Başlık yoktur; sütunlar age, sex, cp, trestbps, chol, fbs, restecg, thalach, exang, oldpeak,
slope, ca, thal, num'dır; ? eksik değerdir. disease = (num > 0).
   age, sex, trestbps, chol, thalach, exang, oldpeak ve cp'yi kullan; cp'yi get_dummies ile
drop_first=True, dtype=int vererek üç sütuna çevir. Satırların indeksini koru.
   train_test_split ile test_size=0.25, stratify=disease, random_state=2026 vererek X_train, X_test,
y_train, y_test olarak ayır.
2. StandardScaler ve LogisticRegression(max_iter=1000) içeren iki pipeline'ı eğitim hastalarında
eğit: age, sex ve cp'nin üç sütunuyla bir referans ve on sütunla bir model.
   Test hastalarındaki AUC değerlerini auc_reference ve auc_model adıyla hesapla.
3. np.random.default_rng(2026) ile test hastalarından 2.000 bootstrap örneklemi çek; her örneklemde
iki AUC değerini ve farkını (model eksi referans) hesapla,
   tek sınıflı örneklemleri atla ve farkın yüzde 95 yüzdelik aralığını gain_interval adıyla tut.
4. İndeksi 172 olan test hastası için her sütunun log-odds değerine katkısını, ölçekleyicinin
ortalaması ve standart sapmasıyla bulunan z-skoru çarpı katsayı olarak
   contrib_172 adlı bir seride hesapla. Bütün sonuçları yazdır.
```

**Beklenen sonuç.** Modelin test AUC değeri 0,92 ile 0,94 arasındadır, kazancın bootstrap aralığı sıfırı içermektedir ve katkılar sabit terimle birlikte 172 numaralı hastanın log-odds değerini vermektedir (auc_model, gain_interval ve contrib_172; eğitimin kodunda 0,900 ve 0,931, [−0,020; 0,094] ve 0,212).

## Durak 2: Klinik geçerlilik ve tekrar üretilebilir pipeline

### Uygulama 2.1: Klinik geçerliliğin değerlendirilmesi: Kalibrasyon, dışlama eşiği ve bir dış doğrulamanın büyüklüğü

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-4)

#### Prompt 2.1: Eğitim hastalarında seçilen dışlama eşiği ve test sonuçları

```text
Python ile tek bir kod hücresinde çalışacak bir kod yaz. Bir değişkenin değerini kendin uydurma; kod
çalışınca sonucu yazsın.
1. Cleveland verisini şu adresten oku:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
   Başlık yoktur; sütunlar age, sex, cp, trestbps, chol, fbs, restecg, thalach, exang, oldpeak,
slope, ca, thal, num'dır; ? eksik değerdir. disease = (num > 0).
   age, sex, trestbps, chol, thalach, exang, oldpeak ve cp'yi kullan; cp'yi get_dummies ile
drop_first=True, dtype=int vererek üç sütuna çevir.
   train_test_split ile test_size=0.25, stratify=disease, random_state=2026 vererek X_train, X_test,
y_train, y_test olarak ayır.
2. StandardScaler ve LogisticRegression(max_iter=1000) içeren bir pipeline'ı on sütunla eğitim
hastalarında eğit ve test hastalarının olasılıklarını hesapla.
3. Eğitim hastalarının çapraz doğrulanmış olasılıklarını cross_val_predict ile (StratifiedKFold, 5
kat, shuffle=True, random_state=2026) hesapla.
   0,01'den 0,50'ye 0,01 adımlı eşiklerden, bu olasılıklarda duyarlılığı en az 0,95 olan en
yükseğini threshold adıyla seç.
4. Test hastalarında olasılığı eşiğin altında kalanları dışlanmış say. TP, FN, TN ve FP sayılarını
counts adlı bir sözlükte tut;
   duyarlılığın ve negatif öngörü değerinin yüzde 95 Wilson aralıklarını sensitivity_interval ve
npv_interval adıyla hesapla ve yazdır.
```

**Beklenen sonuç.** Eşik 0,10 ile 0,30 arasındadır, en fazla 2 hasta kaçırılmaktadır, dörtlü tablo 76 hastayı içermektedir ve negatif öngörü değerinin alt sınırı 1'in altındadır (threshold ve counts; eğitimin kodunda 0,18, TP 35, FN 0, TN 27, FP 14).

### Uygulama 2.2: Mini proje: Kişisel/grup final projesi: Gerçek kardiyoloji problemi üzerinde uçtan uca AI pipeline

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-5)

#### Prompt 2.2: Tek fonksiyonda bütün proje

```text
Python ile tek bir kod hücresinde çalışacak bir kod yaz. Bir değişkenin değerini kendin uydurma; kod
çalışınca sonucu yazsın.
1. run_pipeline(seed) adında, belge metni olan bir fonksiyon yaz. Fonksiyon Cleveland verisini şu
adresten okusun:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/uci-heart-disease/processed.cleveland.data
   (başlık yok; sütunlar age, sex, cp, trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope,
ca, thal, num; ? eksik değer; disease = (num > 0)).
2. Fonksiyon age, sex, trestbps, chol, thalach, exang, oldpeak ve cp'yi kullansın (cp: get_dummies,
drop_first=True, dtype=int), hastaları train_test_split ile
   test_size=0.25, stratify=disease, random_state=seed vererek ayırsın ve StandardScaler ile
LogisticRegression(max_iter=1000) içeren iki pipeline'ı eğitsin:
   age, sex ve cp'nin üç sütunuyla bir referans ve on sütunla bir model.
3. Fonksiyon şu sonuçları bir sözlük olarak döndürsün: test hastalarındaki auc_reference ve
auc_model (üç ondalık); eğitim hastalarının cross_val_predict ile
   (StratifiedKFold, 5 kat, shuffle=True, random_state=seed) çapraz doğrulanmış olasılıklarında
duyarlılığı en az 0,95 olan 0,01-0,50 arasındaki en yüksek eşik (threshold);
   test hastalarında bu eşiğin altında kalanlar dışlanmış sayılarak TP, FN, TN ve FP (counts).
4. results = run_pipeline(2026) ile çalıştır; sonucu json ile final_project/results/results.json
dosyasına seed değeri ve numpy, pandas ve scikit-learn sürümleriyle birlikte yaz.
   Fonksiyonu ikinci kez çalıştırıp iki sonucun aynı olup olmadığını same adıyla yazdır.
```

**Beklenen sonuç.** Pipeline'ın modeli 0,92 ile 0,94 arasında bir AUC değerine ulaşmaktadır, ikinci çalıştırma aynı sonucu vermektedir ve results.json seed değerini içermektedir (results ve same; eğitimin kodunda 0,931, 0,900 ve 0,18).

## Durak 3: Sunum, değerlendirme ve sertifika

### Uygulama 3.1: Final projesinin sunumu: Tek sayfalık şekil ve yedi slayt

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 6](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-6)

#### Prompt 3.1: Projenin tek sayfalık şekli

```text
Python ile tek bir kod hücresinde çalışacak bir kod yaz. Bir değişkenin değerini kendin uydurma; kod
çalışınca sonucu yazsın.
1. Bu Python Notebook'ta yt (test hastalarının sonlanımları), p_ref ve p_model (referansın ve tam
modelin test olasılıkları), threshold (dışlama eşiği) ve
   counts (TP, FN, TN ve FP anahtarlı bir sözlük) değişkenleri tanımlıdır; bunları kullan ve yeniden
hesaplama.
2. matplotlib ile 2 × 2 panelli, 10 × 7,6 inçlik bir şekil çiz: (1) iki modelin ROC eğrileri ve AUC
değerleri; (2) np.random.default_rng(2026) ile 2.000 bootstrap örnekleminde
   iki AUC değerinin farkının histogramı, sıfırda bir dikey çizgi ve başlıkta yüzde 95 aralığı; (3)
p_model'in beş eşit gruba bölündüğü bir kalibrasyon grafiği;
   (4) dışlanan ve yönlendirilen test hastalarının hastalığa göre sayılarını gösteren yatay
çubuklar.
3. Şekli final_project/figures/project_one_page.png dosyasına 300 dpi ile kaydet (klasörü gerekirse
oluştur) ve kaydedilen dosyanın piksel genişliğini width adıyla yazdır.
```

**Beklenen sonuç.** project_one_page.png dosyası en az 2.400 piksel genişliğindedir (width; eğitimin kodunda 3.000 piksel).

### Uygulama 3.2: Jürinin ve katılımcıların değerlendirmesi: Rubrik puanları ve değerlendiriciler arasındaki uyum

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-7)

#### Prompt 3.2: Bir sunumun puanları

```text
Python ile tek bir kod hücresinde çalışacak bir kod yaz. Bir değişkenin değerini kendin uydurma; kod
çalışınca sonucu yazsın.
1. Final projesinin rubriğini pandas ile rubric adlı bir seride tut: soru 15, veri 15, yöntemler 25,
sonuçlar 15, açıklama ve sınırlılıklar 15, sunum ve tekrar üretilebilirlik 15.
2. Üç jüri üyesinin aynı sıradaki puanlarını jury adlı bir tabloda tut: jüri 1: 14, 13, 22, 13, 12,
14; jüri 2: 13, 14, 20, 14, 13, 13; jüri 3: 15, 12, 23, 12, 11, 14.
   Hiçbir puanın kendi ölçütünün en yüksek puanını aşmadığını denetle.
3. Her jüri üyesinin toplamını totals, toplamların ortalamasını jury_mean adıyla hesapla. Jüri
üyelerinin en büyük ve en küçük puanı arasındaki farkın 2'den büyük olduğu
   ölçütleri disagreement adlı bir listede tut.
4. On iki katılımcının toplam puanları 82, 88, 90, 79, 85, 91, 87, 84, 80, 89, 86 ve 83'tür;
ortancalarını participant_median adıyla hesapla. Bütün sonuçları yazdır.
```

**Beklenen sonuç.** Jürinin ortalaması 87,33'tür, jüri yalnızca bir ölçütte 2 puandan fazla ayrışmaktadır ve katılımcıların ortancası 85,5'tir (jury_mean, disagreement ve participant_median; eğitimin kodunda ayrışılan ölçüt yöntemlerdir).

### Uygulama 3.3: Sertifika: Notların ve koşulların hesaplanması

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=stop-3-3-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html#topic-8)

#### Prompt 3.3: Üç katılımcının sertifika durumu

```text
Python ile tek bir kod hücresinde çalışacak bir kod yaz. Bir değişkenin değerini kendin uydurma; kod
çalışınca sonucu yazsın.
1. Değerlendirmenin kurallarını tanımla: Haftalık projeler yüzde 40, final projesi yüzde 40, katılım
yüzde 20; her haftalık proje en az 70 olmalı ve 11 oturumun en az 9'una katılılmalıdır.
2. Üç katılımcının bilgilerini bir sözlükte tut:
   A: haftalık projeler 85, 78, 92, 88, 74, 81, 90, 86, 79, 84; final 87; katılım 95; katıldığı
oturum 11.
   B: haftalık projeler 90, 88, 65, 92, 85, 87, 91, 89, 84, 86; final 90; katılım 90; katıldığı
oturum 10.
   C: haftalık projeler 80, 82, 79, 85, 88, 76, 81, 83, 80, 78; final 84; katılım 70; katıldığı
oturum 8.
3. certificate(record) adında, belge metni olan bir fonksiyon yaz: Genel notu (haftalık projelerin
ortalaması, final ve katılımın ağırlıklı toplamı, iki ondalık),
   sertifikanın verilip verilmediğini ve karşılanmayan koşulları döndürsün.
4. Üç katılımcının sonuçlarını grade, certified ve reasons sütunlarıyla results adlı bir pandas
tablosunda topla ve yazdır.
```

**Beklenen sonuç.** A'nın genel notu 87,28'dir ve sertifikayı yalnızca A almaktadır (results; eğitimin kodunda B 88,28 ile 3. haftanın 65 puanında, C 80,08 ile 11 oturumun 8'inde kalmaktadır).

## Haftanın projesi: Final proje sunumu ve 'Klinik Pratiğimde AI Nasıl Kullanacağım?' kişisel eylem planı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-11/NB11_final_projesi_atolyesi.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Cleveland verisini durakların adresinden oku, sekiz değişkeni ve 2. haftanın ayrımını kullan
(test_size=0.25, stratify=disease, random_state=2026) ve iki lojistik regresyon eğit: yaş, cinsiyet
ve göğüs ağrısı tipiyle bir referans ve sekiz değişkenin on sütunuyla bir model.
2. Test hastalarında iki AUC değerini ve 2.000 bootstrap örnekleminde farklarının yüzde 95
aralığını, kalibrasyon sabitini ve eğimini, eğitim hastalarının çapraz doğrulanmış olasılıklarında
duyarlılığı en az 0,95 olan en yüksek dışlama eşiğini ve bu eşiğin test hastalarındaki dörtlü
tablosunu Wilson aralıklarıyla hesapla.
3. Haftanın vakası olan 260 numaralı test hastasının iki olasılığını, eşiğin altında kalıp
kalmadığını ve her sütunun log-odds değerine katkısını (katsayı çarpı z-skoru) p_case,
ruled_out_case ve c260 adlarıyla hesapla; kadınlarda duyarlılığın Wilson alt sınırını yazdır.
4. Sonuçların dört panelli tek sayfalık şeklini final_project/figures/project_one_page.png dosyasına
300 dpi ile kaydet.
5. Kişisel eylem planını action_plan adlı bir sözlükte kullanım, ilk adım ve tarih, veri ve izin,
denetleyen meslektaş anahtarlarıyla yaz.
```

**Beklenen sonuç.** 260 numaralı hastanın olasılığı p_case adıyla yaklaşık 0,032'dir ve eşiğin altında kalmaktadır; kişisel eylem planı action_plan adlı sözlükte dört parçasıyla yazılmıştır (eğitimin kodunda referans 0,049, log-odds değeri −3,417; kadınlarda duyarlılığın alt sınırı 0,646).

## Düzeltme promptu

Bir promptun kodu hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
