# 8. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[8. hafta](README.md) · [English](../../en/week-08/PROMPTS.md)

Bu dosyada 8. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

1. [Bir promptun kullanımı](#bir-promptun-kullan%C4%B1m%C4%B1)
2. [Durak 1: Füzyonun üç yolu: Erken, geç ve dikkat tabanlı](#durak-1-f%C3%BCzyonun-%C3%BC%C3%A7-yolu-erken-ge%C3%A7-ve-dikkat-tabanl%C4%B1)
   - [Uygulama 1.1: Göğüs ağrısı ünitesi ve üç modalitenin erken ve geç füzyonu](#uygulama-11-g%C3%B6%C4%9F%C3%BCs-a%C4%9Fr%C4%B1s%C4%B1-%C3%BCnitesi-ve-%C3%BC%C3%A7-modalitenin-erken-ve-ge%C3%A7-f%C3%BCzyonu)
   - [Uygulama 1.2: Beş veri türü, beş model: Tablo, sayılar, metin ve EKG sinyali](#uygulama-12-be%C5%9F-veri-t%C3%BCr%C3%BC-be%C5%9F-model-tablo-say%C4%B1lar-metin-ve-ekg-sinyali)
   - [Uygulama 1.3: Dikkat tabanlı füzyon: Modaliteler token olarak](#uygulama-13-dikkat-tabanl%C4%B1-f%C3%BCzyon-modaliteler-token-olarak)
3. [Durak 2: Eksik modaliteler ve kalp yetersizliği riski](#durak-2-eksik-modaliteler-ve-kalp-yetersizli%C4%9Fi-riski)
   - [Uygulama 2.1: Eksik modaliteler: İkinci troponin ve yatak başı ekokardiyogram](#uygulama-21-eksik-modaliteler-ikinci-troponin-ve-yatak-ba%C5%9F%C4%B1-ekokardiyogram)
   - [Uygulama 2.2: Mini proje: EKG sinyali, ekokardiyogram ve laboratuvarla kalp yetersizliği riski](#uygulama-22-mini-proje-ekg-sinyali-ekokardiyogram-ve-laboratuvarla-kalp-yetersizli%C4%9Fi-riski)
4. [Durak 3: Göğüs ağrısında füzyon: HEART skoru, biyobelirteçler ve kalibrasyon](#durak-3-g%C3%B6%C4%9F%C3%BCs-a%C4%9Fr%C4%B1s%C4%B1nda-f%C3%BCzyon-heart-skoru-biyobelirte%C3%A7ler-ve-kalibrasyon)
   - [Uygulama 3.1: HEART skoru ve gelişteki erken uyarı modeli](#uygulama-31-heart-skoru-ve-geli%C5%9Fteki-erken-uyar%C4%B1-modeli)
   - [Uygulama 3.2: Biyobelirteç, klinik tablo ve görüntüleme: Füzyon HEART skoruna karşı](#uygulama-32-biyobelirte%C3%A7-klinik-tablo-ve-g%C3%B6r%C3%BCnt%C3%BCleme-f%C3%BCzyon-heart-skoruna-kar%C5%9F%C4%B1)
   - [Uygulama 3.3: Kalibrasyon, aralıklar ve başka bir hastane](#uygulama-33-kalibrasyon-aral%C4%B1klar-ve-ba%C5%9Fka-bir-hastane)
5. [Haftanın projesi: Gerçek zamanlı MACE tahmini: Triyaj senaryosu simülasyonu](#haftan%C4%B1n-projesi-ger%C3%A7ek-zamanl%C4%B1-mace-tahmini-triyaj-senaryosu-sim%C3%BClasyonu)
6. [Düzeltme promptu](#d%C3%BCzeltme-promptu)

## Bir promptun kullanımı

| Adım | Ne yapılır? |
|---|---|
| 1. Kopyalayınız | Promptu kopyalayınız ve Google Colab'daki Gemini'ye ya da tarayıcının başka bir sekmesinde açacağınız ChatGPT, Claude, Copilot veya Gemini gibi bir YZ aracına gönderiniz. |
| 2. Yapıştırınız ve çalıştırınız | YZ aracının verdiği kodu Python Notebook'ta promptun altındaki boş hücreye yapıştırınız ve çalıştırınız. Kod, verisini kendisi indirmektedir. |
| 3. Denetleyiniz | Kontrol hücresini çalıştırınız. Hücre, sonucun doğru olup olmadığını yazmaktadır. |
| 4. Düzeltiniz | Kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa düzeltme promptunu gönderiniz. Sonuç yine doğru değilse *Hazır kod* hücresini açıp çalıştırınız. |
| 5. Açıklatınız ve kaydediniz | YZ aracından kodu sade bir dille açıklamasını isteyiniz; kullandığınız aracı, promptu ve neyi denetlediğinizi YZ kullanım günlüğünüze yazınız. |

## Durak 1: Füzyonun üç yolu: Erken, geç ve dikkat tabanlı

### Uygulama 1.1: Göğüs ağrısı ünitesi ve üç modalitenin erken ve geç füzyonu

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-1-1-prompt) · [Ders sayfasında Konu 1](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-1)

#### Prompt 1.1: Üç modalitenin erken ve geç füzyonu

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Göğüs ağrısı ünitesine A hastanesinde yapılan başvuruların tablosunu şu adresten indir; dosya
varsa yeniden indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
Tabloda her satır bir başvurudur; set sütununda kümenin adı (training, validation ya da test),
mace30 sütununda ise 30 gün içinde MACE gelişip gelişmediği (1 ya da 0) yer almaktadır.
2. Üç modalite için sayı tabloları oluştur. Klinik tablo: age, sex sütunu M olan erkekler için 1 ve
kadınlar için 0 olan bir cinsiyet sütunu, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp ve egfr. Troponin: troponin_0h ve troponin_1h değerlerini
troponin_url değerine bölerek üst referans sınırının katlarına çevir ve dört sütun oluştur:
Gelişteki katın doğal logaritması, bir saat sonraki katın doğal logaritması (bir saat sonraki değer
eksikse gelişteki kat kullanılsın), bir saat sonraki kat eksi gelişteki kat (eksikse 0) ve bir saat
sonraki değerin ölçülüp ölçülmediği (1 ya da 0). Ekokardiyogram: echo_done, lvef (eksikse 60) ve
rwma (eksikse 0).
3. Her modalite için bir lojistik regresyon kur. Sütunları eğitim kümesindeki ortalama ve standart
sapmayla standartlaştır ve düzenlileştirme için C değerini 0,01, 0,1, 1 ve 10 arasından, doğrulama
kümesindeki AUC değeri en büyük olacak biçimde seç.
4. Erken füzyon: Üç tablonun sütunlarını yan yana birleştir ve aynı biçimde bir lojistik regresyon
kur. Geç füzyon: Üç modelle hesaplanan olasılıkları logite (ln(p / (1 − p))) çevir, logitlerin
ortalamasını al ve yeniden olasılığa çevir.
5. Beş modelin (üç modalite, erken füzyon ve geç füzyon) test AUC değerlerini yazdır. Erken füzyonla
hesaplanan test AUC değerini auc_early, geç füzyonla hesaplanan değeri auc_late adıyla sakla.
```

**Beklenen sonuç.** Üç modaliteyle kurulan erken ve geç füzyonla elde edilen test AUC değerleri 0,85 ile 0,95 arasındadır (auc_early ve auc_late; eğitimde verilen kodda 0,900 ve 0,904).

### Uygulama 1.2: Beş veri türü, beş model: Tablo, sayılar, metin ve EKG sinyali

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-2)

#### Prompt 1.2: Triyaj notu ve EKG sinyali

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. Göğüs ağrısı ünitesine A hastanesinde yapılan başvuruların tablosunu ve gelişte çekilen EKG'lerin
medyan atımlarını indir; dosyalar varsa yeniden indirme. Tablo ve EKG'ler şu adreslerdedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/ecg_beats_A.npz
Tabloda her satır bir başvurudur; set sütununda kümenin adı (training, validation ya da test),
mace30 sütununda 30 gün içinde MACE gelişip gelişmediği (1 ya da 0), note_tr sütununda ise Türkçe
triyaj notu yer almaktadır. EKG dosyasındaki beats dizisi başvuru × 12 derivasyon × 100 örnek
boyutludur ve mikrovolt cinsindendir; satırları tablodaki başvurularla aynı sıradadır.
2. Triyaj notu: Notları TF-IDF ile sayılara çevir; tek kelimeleri ve ardışık kelime çiftlerini
kullan, 3'ten az notta geçen terimleri at ve terim sıklığı yerine 1 + ln(terim sıklığı) değerini
kullan. TF-IDF tablosunu tekil değer ayrışımıyla (SVD) 20 sayıya indir. TF-IDF'yi ve ayrışımı
yalnızca eğitim kümesindeki notlarla öğren. Bu 20 sayı üzerinde bir lojistik regresyon kur.
Sütunları eğitim kümesindeki ortalama ve standart sapmayla standartlaştır ve düzenlileştirme için C
değerini 0,01, 0,1, 1 ve 10 arasından, doğrulama kümesindeki AUC değeri en büyük olacak biçimde seç.
Test AUC değerini auc_note adıyla sakla.
3. EKG: Atımları 1000'e bölerek milivolta çevir. Tek boyutlu evrişimli bir ağ kur: 12 derivasyonun
her biri bir kanal olsun; her biri çekirdeği 5 olan ve uzunluğu koruyan tek boyutlu bir evrişim,
batch normalizasyonu, ReLU ve 2'lik max pooling içeren, 32'şer kanallı üç blok; ardından her kanalın
zaman boyunca ortalaması ve tek çıktılı bir doğrusal katman. Ağı Adam yöntemiyle (öğrenme hızı
0,001), her epoch'ta karıştırılan 64 EKG'lik batch'ler ve ikili çapraz entropiyle 15 epoch eğit. Her
batch'teki EKG'leri zamanda, −3 ile +3 arasında rastgele seçilen bir örnek sayısı kadar döngüsel
olarak kaydır. Her epoch'tan sonra doğrulama AUC değerini hesapla ve bu değerin en yüksek olduğu
epoch'taki ağırlıkları kullan. Test AUC değerini auc_ecg adıyla sakla. Rastgelelik gereken her yerde
2026 sayısını kullan.
```

**Beklenen sonuç.** Triyaj notuyla elde edilen test AUC değeri 0,70 ile 0,85 arasında (auc_note; eğitimde verilen kodda 0,783), EKG ağıyla elde edilen değer 0,65 ile 0,85 arasındadır (auc_ecg; 0,740).

### Uygulama 1.3: Dikkat tabanlı füzyon: Modaliteler token olarak

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-1-3-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-3)

#### Prompt 1.3: Modaliteler token olarak

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. Göğüs ağrısı ünitesine A hastanesinde yapılan başvuruların tablosunu şu adresten indir; dosya
varsa yeniden indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
Tabloda her satır bir başvurudur; set sütununda kümenin adı (training, validation ya da test),
mace30 sütununda ise 30 gün içinde MACE gelişip gelişmediği (1 ya da 0) yer almaktadır.
2. Üç modalite için sayı tabloları oluştur. Klinik tablo: age, sex sütunu M olan erkekler için 1 ve
kadınlar için 0 olan bir cinsiyet sütunu, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp ve egfr. Troponin: troponin_0h ve troponin_1h değerlerini
troponin_url değerine bölerek üst referans sınırının katlarına çevir ve dört sütun oluştur:
Gelişteki katın doğal logaritması, bir saat sonraki katın doğal logaritması (bir saat sonraki değer
eksikse gelişteki kat kullanılsın), bir saat sonraki kat eksi gelişteki kat (eksikse 0) ve bir saat
sonraki değerin ölçülüp ölçülmediği (1 ya da 0). Ekokardiyogram: echo_done, lvef (eksikse 60) ve
rwma (eksikse 0). Her tabloyu eğitim kümesindeki ortalama ve standart sapmayla standartlaştır.
Ekokardiyogram yapılmamış başvurularda (echo_done değeri 0) ekokardiyogram token'ı maskelensin.
3. Dikkat tabanlı bir füzyon ağı kur: Her modalitenin sayıları kendi doğrusal katmanıyla 32 sayılık
bir token'a dönüştürülsün ve her token'a modalitenin türünü gösteren, öğrenilen bir vektör eklensin.
Token'ların başına öğrenilen bir sınıf token'ı konsun. Token'lar iki Transformer bloğundan geçsin;
her blokta önce katman normalleştirmesi ve 4 başlı öz dikkat, ardından katman normalleştirmesi ve
iki katmanlı bir ağ (32 → 64 → 32, arada GELU) yer alsın; iki bölümün çıktısı da artık bağlantıyla
girdisine eklensin. Öz dikkatte maskelenen token'ların puanları softmax'tan önce eksi sonsuz
yapılsın ve dikkat ağırlıkları saklansın. Sınıf token'ı son bir katman normalleştirmesinden sonra
tek çıktılı bir doğrusal katmana verilsin.
4. Ağı Adam yöntemiyle (öğrenme hızı 0,001, ağırlık bozunumu 0,0001), her epoch'ta karıştırılan 64
başvuruluk batch'ler ve ikili çapraz entropiyle 40 epoch eğit. Eğitimde, her batch'te var olan her
modaliteyi 0,15 olasılıkla maskele; bir başvuruda bütün modaliteler maskelenirse klinik tablo
token'ını açık bırak. Her epoch'tan sonra doğrulama AUC değerini hesapla ve bu değerin en yüksek
olduğu epoch'taki ağırlıkları kullan. Test AUC değerini auc_attention adıyla sakla. Rastgelelik
gereken her yerde 2026 sayısını kullan.
5. Test başvurularında son bloktaki dikkat ağırlıklarından, sınıf token'ından üç modalite token'ına
giden ağırlıkları al ve başların ortalamasını hesapla; her başvuruda bu üç ağırlığı toplamları 1
olacak biçimde ölçekle. Her modaliteye düşen ortalama payı attention_share adlı bir sözlükte "klinik
tablo", "troponin" ve "ekokardiyogram" anahtarlarıyla sakla.
```

**Beklenen sonuç.** Dikkat tabanlı füzyonla elde edilen test AUC değeri 0,85 ile 0,95 arasındadır (auc_attention; eğitimde verilen kodda 0,901). Modalitelere düşen ve toplamı 1 olan dikkat payları bir sözlükte yer almaktadır (attention_share; klinik tablo 0,51, troponin 0,30, ekokardiyogram 0,19).

## Durak 2: Eksik modaliteler ve kalp yetersizliği riski

### Uygulama 2.1: Eksik modaliteler: İkinci troponin ve yatak başı ekokardiyogram

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-4)

#### Prompt 2.1: Test anında bir modalite eksik olduğunda

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Göğüs ağrısı ünitesine A hastanesinde yapılan başvuruların tablosunu şu adresten indir; dosya
varsa yeniden indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
Tabloda her satır bir başvurudur; set sütununda kümenin adı (training, validation ya da test),
mace30 sütununda ise 30 gün içinde MACE gelişip gelişmediği (1 ya da 0) yer almaktadır.
2. Üç modalite için sayı tabloları oluştur. Klinik tablo: age, sex sütunu M olan erkekler için 1 ve
kadınlar için 0 olan bir cinsiyet sütunu, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp ve egfr. Troponin: troponin_0h ve troponin_1h değerlerini
troponin_url değerine bölerek üst referans sınırının katlarına çevir ve dört sütun oluştur:
Gelişteki katın doğal logaritması, bir saat sonraki katın doğal logaritması (bir saat sonraki değer
eksikse gelişteki kat kullanılsın), bir saat sonraki kat eksi gelişteki kat (eksikse 0) ve bir saat
sonraki değerin ölçülüp ölçülmediği (1 ya da 0). Ekokardiyogram: echo_done, lvef (eksikse 60) ve
rwma (eksikse 0).
3. Erken füzyon: Üç tablonun sütunlarını yan yana birleştir ve bir lojistik regresyon kur. Sütunları
eğitim kümesindeki ortalama ve standart sapmayla standartlaştır ve düzenlileştirme için C değerini
0,01, 0,1, 1 ve 10 arasından, doğrulama kümesindeki AUC değeri en büyük olacak biçimde seç.
4. Modeli test kümesinde değerlendir ve test AUC değerini hidden_auc adlı bir sözlüğe "yok"
anahtarıyla koy.
5. Sırasıyla klinik tablo, troponin ve ekokardiyogram için test tablosunun bir kopyasında o
modaliteye ait her sütuna, sütunun eğitim kümesindeki ortalamasını yaz. Modeli yeniden eğitmeden
test AUC değerini hesapla ve hidden_auc sözlüğüne "klinik tablo", "troponin" ve "ekokardiyogram"
anahtarlarıyla koy. Sözlüğü üç ondalık basamakla yazdır.
```

**Beklenen sonuç.** Erken füzyonla elde edilen test AUC değeri bir modalite gizlendiğinde düşmektedir (hidden_auc; eğitimde verilen kodda hiçbiri gizlenmediğinde 0,900, klinik tablo gizlendiğinde 0,888, troponin gizlendiğinde 0,817, ekokardiyogram gizlendiğinde 0,893).

### Uygulama 2.2: Mini proje: EKG sinyali, ekokardiyogram ve laboratuvarla kalp yetersizliği riski

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-5)

#### Prompt 2.2: Kalp yetersizliği riski için üç modalite

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. Sanal klinikteki kayıt sisteminde yer alan 2.000 hastanın tablosunu, izlem tablosunu ve EKG'lerin
medyan atımlarını indir; dosyalar varsa yeniden indirme. Dosyalar şu adreslerdedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/registry_2000.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/followup.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/ecg_beats_2000.npz
İki tabloyu patient_id sütunuyla birleştir. EKG dosyasındaki beats dizisi hasta × 12 derivasyon ×
100 örnek boyutludur ve mikrovolt cinsindendir; satırları kayıt tablosundaki hastalarla aynı
sıradadır. Atımları 1000'e bölerek milivolta çevir.
2. Sonlanım: event değeri 1 ve followup_months değeri en fazla 36 olan hastalar için 1,
followup_months değeri en az 36 olan öteki hastalar için 0. Olay olmadan 36 aydan kısa izlenen
hastaları tablodan ve EKG dizisinden çıkar. Numarası (patient_id sütununda; örneğin VC-0001 için 1)
1.000'e kadar olan hastalar eğitim, 1.001 ile 1.400 arasında olanlar doğrulama, ötekiler test
kümesini oluştursun.
3. Ekokardiyogram (lvef, lvedd_mm, lavi, e_e_prime, tapse_mm ve lv_mass_index) ve laboratuvar
(ntprobnp değerinin doğal logaritması, egfr ve troponin değerinin doğal logaritması) için birer
lojistik regresyon kur. Sütunları eğitim kümesindeki ortalama ve standart sapmayla standartlaştır ve
düzenlileştirme için C değerini 0,01, 0,1, 1 ve 10 arasından, doğrulama kümesindeki AUC değeri en
büyük olacak biçimde seç.
4. EKG: Tek boyutlu evrişimli bir ağ kur: 12 derivasyonun her biri bir kanal olsun; her biri
çekirdeği 5 olan ve uzunluğu koruyan tek boyutlu bir evrişim, batch normalizasyonu, ReLU ve 2'lik
max pooling içeren, 32'şer kanallı üç blok; ardından her kanalın zaman boyunca ortalaması ve tek
çıktılı bir doğrusal katman. Ağı Adam yöntemiyle (öğrenme hızı 0,001), her epoch'ta karıştırılan 64
EKG'lik batch'ler ve ikili çapraz entropiyle 30 epoch eğit. Her batch'teki EKG'leri zamanda, −3 ile
+3 arasında rastgele seçilen bir örnek sayısı kadar döngüsel olarak kaydır. Her epoch'tan sonra
doğrulama AUC değerini hesapla ve bu değerin en yüksek olduğu epoch'taki ağırlıkları kullan.
5. Erken füzyon: Ekokardiyogram ve laboratuvar sütunlarına, EKG ağıyla hesaplanan olasılığın
logitini (ln(p / (1 − p))) ekle ve aynı biçimde bir lojistik regresyon kur. Geç füzyon: Üç modelle
hesaplanan olasılıkların logitlerini ortala ve yeniden olasılığa çevir. İstifleme: Doğrulama
kümesinde, üç modelin logitleri üzerinde bir lojistik regresyon kur. Rastgelelik gereken her yerde
2026 sayısını kullan.
6. Altı modelle hesaplanan test AUC değerlerini auc_hf adlı bir sözlükte "ekokardiyogram",
"laboratuvar", "EKG ağı", "erken füzyon", "geç füzyon" ve "istifleme" anahtarlarıyla sakla ve
yazdır.
```

**Beklenen sonuç.** Altı modelle elde edilen test AUC değerleri 0,55 ile 0,95 arasındadır (auc_hf; eğitimde verilen kodda ekokardiyogram 0,828, laboratuvar 0,848, EKG ağı 0,636, erken füzyon 0,854, geç füzyon 0,856, istifleme 0,855).

## Durak 3: Göğüs ağrısında füzyon: HEART skoru, biyobelirteçler ve kalibrasyon

### Uygulama 3.1: HEART skoru ve gelişteki erken uyarı modeli

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-7)

#### Prompt 3.1: HEART skoru ve gelişteki model

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Göğüs ağrısı ünitesine A hastanesinde yapılan başvuruların tablosunu şu adresten indir; dosya
varsa yeniden indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
Tabloda her satır bir başvurudur; set sütununda kümenin adı (training, validation ya da test),
mace30 sütununda 30 gün içinde MACE gelişip gelişmediği (1 ya da 0), heart sütununda ise kayıtlı
HEART skoru yer almaktadır.
2. HEART skorundaki beş öğeyi hesapla. Öykü: hx_pressure, hx_radiation, hx_exertion, hx_sweating ve
hx_nausea tipik, hx_sharp, hx_pleuritic, hx_positional ve hx_palpation atipik özelliklerdir (1 var,
0 yok); en az üç tipik özellik varsa ve hiç atipik özellik yoksa 2, en fazla bir tipik özellik ve en
az bir atipik özellik varsa 0, öteki durumlarda 1. EKG: ecg_reading sütunu "ST elevation" ya da "ST
depression" ise 2; "LBBB", "LVH with repolarisation changes" ya da "T-wave inversion" ise 1; öteki
durumlarda 0. Yaş: 65 ve üstü 2, 45-64 1, öteki durumlarda 0. Risk faktörleri: known_cad 1 ise ya da
smoker, diabetes, hypertension, hyperlipidaemia, obesity ve family_history sütunlarından en az üçü 1
ise 2; bu sütunlardan en az biri 1 ise 1; öteki durumlarda 0. Troponin: troponin_0h / troponin_url
oranı 3'ten büyükse 2, 1'den büyükse 1, öteki durumlarda 0. Beş öğenin toplamının heart sütunundaki
değerle aynı olduğunu denetle.
3. Test kümesinde HEART skoru 0-3, 4-6 ve 7-10 olan gruplarda başvuru sayısını ve MACE oranını
yazdır. HEART skoruyla elde edilen test AUC değerini auc_heart adıyla sakla.
4. Gelişteki erken uyarı modeli: Şu sütunlarla bir lojistik regresyon kur: age, sex sütunu M olan
erkekler için 1 ve kadınlar için 0 olan bir cinsiyet sütunu, smoker, diabetes, hypertension,
hyperlipidaemia, obesity, family_history, known_cad, heart_rate, sbp, egfr, adı hx_ ile başlayan
dokuz sütun, ecg_reading sütunundaki normal dışındaki beş okumanın her biri için o okuma varsa 1,
yoksa 0 olan bir sütun ve ln(troponin_0h / troponin_url). Sütunları eğitim kümesindeki ortalama ve
standart sapmayla standartlaştır ve düzenlileştirme için C değerini 0,01, 0,1, 1 ve 10 arasından,
doğrulama kümesindeki AUC değeri en büyük olacak biçimde seç. Test AUC değerini auc_arrival adıyla
sakla.
```

**Beklenen sonuç.** HEART skoruyla elde edilen test AUC değeri 0,903'tür (auc_heart); gelişteki modelle elde edilen değer 0,85 ile 0,95 arasındadır (auc_arrival; eğitimde verilen kodda 0,913).

### Uygulama 3.2: Biyobelirteç, klinik tablo ve görüntüleme: Füzyon HEART skoruna karşı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-8)

#### Prompt 3.2: Füzyon HEART skoruna ve troponine karşı

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Göğüs ağrısı ünitesine A hastanesinde yapılan başvuruların tablosunu şu adresten indir; dosya
varsa yeniden indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
Tabloda her satır bir başvurudur; set sütununda kümenin adı (training, validation ya da test),
mace30 sütununda 30 gün içinde MACE gelişip gelişmediği (1 ya da 0), heart sütununda ise kayıtlı
HEART skoru yer almaktadır.
2. Üç modalite için sayı tabloları oluştur. Klinik tablo: age, sex sütunu M olan erkekler için 1 ve
kadınlar için 0 olan bir cinsiyet sütunu, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp ve egfr. Troponin: troponin_0h ve troponin_1h değerlerini
troponin_url değerine bölerek üst referans sınırının katlarına çevir ve dört sütun oluştur:
Gelişteki katın doğal logaritması, bir saat sonraki katın doğal logaritması (bir saat sonraki değer
eksikse gelişteki kat kullanılsın), bir saat sonraki kat eksi gelişteki kat (eksikse 0) ve bir saat
sonraki değerin ölçülüp ölçülmediği (1 ya da 0). Ekokardiyogram: echo_done, lvef (eksikse 60) ve
rwma (eksikse 0).
3. İki lojistik regresyon kur: Üç tablonun sütunlarını yan yana birleştiren erken füzyon ve yalnızca
troponin tablosundaki sütunlarla kurulan bir troponin modeli. Her ikisinde de sütunları eğitim
kümesindeki ortalama ve standart sapmayla standartlaştır ve düzenlileştirme için C değerini 0,01,
0,1, 1 ve 10 arasından, doğrulama kümesindeki AUC değeri en büyük olacak biçimde seç.
4. Test başvurularından yerine koyarak 2.000 bootstrap örneği çek; hiç olay içermeyen ya da yalnızca
olaylardan oluşan örnekleri atla. Her örnekte iki farkı hesapla: Erken füzyonla hesaplanan AUC
değeri eksi heart sütunundaki HEART skoruyla hesaplanan AUC değeri ve erken füzyonla hesaplanan AUC
değeri eksi troponin modeliyle hesaplanan AUC değeri. Rastgelelik gereken her yerde 2026 sayısını
kullan.
5. Her karşılaştırma için farkların ortalamasını, 2,5 yüzdeliğini ve 97,5 yüzdeliğini bu sırayla
diffs adlı bir sözlükte "HEART" ve "troponin" anahtarlarıyla sakla ve yazdır.
```

**Beklenen sonuç.** Erken füzyonla HEART skoru ve troponin arasındaki AUC farkları, ortalamaları ve yüzde 95 aralıklarıyla birlikte bir sözlükte yer almaktadır (diffs; eğitimde verilen kodda HEART skoruna göre −0,002, −0,026 ile 0,020 arası; troponine göre +0,018, 0,002 ile 0,035 arası).

### Uygulama 3.3: Kalibrasyon, aralıklar ve başka bir hastane

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-3-3-prompt) · [Ders sayfasında Konu 9](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-9)

#### Prompt 3.3: Kalibrasyon ve B hastanesi için bir güncelleme

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Göğüs ağrısı ünitesine A ve B hastanelerinde yapılan başvuruların tablolarını indir; dosyalar
varsa yeniden indirme. Tablolar şu adreslerdedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_B.csv
Her satır bir başvurudur; mace30 sütununda 30 gün içinde MACE gelişip gelişmediği (1 ya da 0) yer
almaktadır. A hastanesindeki tabloda set sütununda kümenin adı (training, validation ya da test)
bulunmaktadır; B hastanesindeki bütün başvurular dış doğrulama içindir.
2. Üç modalite için sayı tabloları oluştur. Klinik tablo: age, sex sütunu M olan erkekler için 1 ve
kadınlar için 0 olan bir cinsiyet sütunu, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp ve egfr. Troponin: troponin_0h ve troponin_1h değerlerini
troponin_url değerine bölerek üst referans sınırının katlarına çevir ve dört sütun oluştur:
Gelişteki katın doğal logaritması, bir saat sonraki katın doğal logaritması (bir saat sonraki değer
eksikse gelişteki kat kullanılsın), bir saat sonraki kat eksi gelişteki kat (eksikse 0) ve bir saat
sonraki değerin ölçülüp ölçülmediği (1 ya da 0). Ekokardiyogram: echo_done, lvef (eksikse 60) ve
rwma (eksikse 0). Tabloları iki hastane için aynı kurallarla oluştur.
3. A hastanesindeki başvurularla erken füzyonu kur: Üç tablonun sütunlarını yan yana birleştir ve
bir lojistik regresyon kur. Sütunları eğitim kümesindeki ortalama ve standart sapmayla
standartlaştır ve düzenlileştirme için C değerini 0,01, 0,1, 1 ve 10 arasından, doğrulama
kümesindeki AUC değeri en büyük olacak biçimde seç. Modeli yeniden eğitmeden B hastanesindeki
başvurulara uygula.
4. Kalibrasyonu iki sayıyla ölç. Kalibrasyon sabiti, olasılıkların logitlerine eklendiğinde ortalama
riski gözlenen olay oranına eşitleyen kaymadır; bu kaymayı Newton yöntemiyle bul. Kalibrasyon eğimi
ise gözlenen sonuç, tek değişkeni logit olan ve düzenlileştirme kullanılmayan bir lojistik
regresyonla modellendiğinde elde edilen katsayıdır. A hastanesindeki test kümesinde ve B
hastanesindeki bütün başvurularda ortalama riski, gözlenen olay oranını, kalibrasyon sabitini,
kalibrasyon eğimini ve Brier skorunu yazdır.
5. B hastanesindeki ilk 300 başvuruda (tablodaki sırayla) kalibrasyon sabitini hesapla ve shift_B
adıyla sakla. Bu kaymayı B hastanesindeki bütün başvurularda hesaplanan logitlere ekleyerek yeni
riskler hesapla.
6. B hastanesindeki sonraki 700 başvuruda, güncellemeden önce ve sonra ortalama riski, gözlenen olay
oranını, kalibrasyon sabitini, kalibrasyon eğimini, Brier skorunu ve AUC değerini yazdır.
```

**Beklenen sonuç.** B hastanesindeki ilk 300 başvuruyla öğrenilen kayma 0,2 ile 0,9 arasındadır (shift_B; eğitimde verilen kodda 0,222).

## Haftanın projesi: Gerçek zamanlı MACE tahmini: Triyaj senaryosu simülasyonu

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. Göğüs ağrısı ünitesine A ve B hastanelerinde yapılan başvuruların tablolarını ve gelişte çekilen
EKG'lerin medyan atımlarını indir; dosyalar varsa yeniden indirme. Dosyalar şu adreslerdedir:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_B.csv
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/ecg_beats_A.npz
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/ecg_beats_B.npz
Her satır bir başvurudur; patient_id sütununda başvurunun numarası (örneğin CP-3304), mace30
sütununda 30 gün içinde MACE gelişip gelişmediği (1 ya da 0), heart sütununda HEART skoru, note_tr
sütununda ise Türkçe triyaj notu yer almaktadır. A hastanesindeki tabloda set sütununda kümenin adı
(training, validation ya da test) bulunmaktadır; B hastanesindeki bütün başvurular dış doğrulama
içindir. EKG dosyalarındaki beats dizileri başvuru × 12 derivasyon × 100 örnek boyutludur ve
mikrovolt cinsindendir; satırları tablolardaki başvurularla aynı sıradadır. Atımları 1000'e bölerek
milivolta çevir. Bütün tabloları iki hastane için aynı kurallarla oluştur ve bütün modelleri A
hastanesindeki eğitim kümesiyle kur.
2. Beş tek modaliteli model kur. Klinik tablo: age, sex sütunu M olan erkekler için 1 ve kadınlar
için 0 olan bir cinsiyet sütunu, smoker, diabetes, hypertension, hyperlipidaemia, obesity,
family_history, known_cad, heart_rate, sbp ve egfr. Troponin: troponin_0h ve troponin_1h değerlerini
troponin_url değerine bölerek üst referans sınırının katlarına çevir ve dört sütun oluştur:
Gelişteki katın doğal logaritması, bir saat sonraki katın doğal logaritması (bir saat sonraki değer
eksikse gelişteki kat kullanılsın), bir saat sonraki kat eksi gelişteki kat (eksikse 0) ve bir saat
sonraki değerin ölçülüp ölçülmediği (1 ya da 0). Ekokardiyogram: echo_done, lvef (eksikse 60) ve
rwma (eksikse 0). Bu üç tablonun her biri için bir lojistik regresyon kur. Sütunları eğitim
kümesindeki ortalama ve standart sapmayla standartlaştır ve düzenlileştirme için C değerini 0,01,
0,1, 1 ve 10 arasından, doğrulama kümesindeki AUC değeri en büyük olacak biçimde seç. Triyaj notu:
Notları TF-IDF ile sayılara çevir; tek kelimeleri ve ardışık kelime çiftlerini kullan, 3'ten az
notta geçen terimleri at ve terim sıklığı yerine 1 + ln(terim sıklığı) değerini kullan. TF-IDF
tablosunu tekil değer ayrışımıyla (SVD) 20 sayıya indir. TF-IDF'yi ve ayrışımı yalnızca eğitim
kümesindeki notlarla öğren. Bu 20 sayı üzerinde bir lojistik regresyon kur. Sütunları eğitim
kümesindeki ortalama ve standart sapmayla standartlaştır ve düzenlileştirme için C değerini 0,01,
0,1, 1 ve 10 arasından, doğrulama kümesindeki AUC değeri en büyük olacak biçimde seç. EKG: Tek
boyutlu evrişimli bir ağ kur: 12 derivasyonun her biri bir kanal olsun; her biri çekirdeği 5 olan ve
uzunluğu koruyan tek boyutlu bir evrişim, batch normalizasyonu, ReLU ve 2'lik max pooling içeren,
32'şer kanallı üç blok; ardından her kanalın zaman boyunca ortalaması ve tek çıktılı bir doğrusal
katman. Ağı Adam yöntemiyle (öğrenme hızı 0,001), her epoch'ta karıştırılan 64 EKG'lik batch'ler ve
ikili çapraz entropiyle 15 epoch eğit. Her batch'teki EKG'leri zamanda, −3 ile +3 arasında rastgele
seçilen bir örnek sayısı kadar döngüsel olarak kaydır. Her epoch'tan sonra doğrulama AUC değerini
hesapla ve bu değerin en yüksek olduğu epoch'taki ağırlıkları kullan. Rastgelelik gereken her yerde
2026 sayısını kullan.
3. Gelişteki model: Yalnızca gelişteki katın doğal logaritmasıyla bir troponin modeli daha kur.
Doğrulama kümesinde; klinik tablo modeli, bu troponin modeli, EKG ağı ve triyaj notu modeliyle
hesaplanan olasılıkların logitleri (ln(p / (1 − p))) üzerinde bir lojistik regresyon kur
(istifleme). Bir saat sonraki model: Doğrulama kümesinde, beş tek modaliteli modelin logitleri
üzerinde aynı biçimde bir lojistik regresyon kur. İki modelin test AUC değerlerini, test
başvurularından yerine koyarak çekilen 2.000 bootstrap örneğiyle hesaplanan yüzde 95 aralıklarıyla
birlikte yazdır.
4. Doğrulama kümesinde üç eşik seç. Eşik t0: Riski t0'a eşit ya da t0'dan küçük başvurulardaki olay
sayısı doğrulama kümesindeki bütün olayların yüzde 1'ini geçmeyecek biçimde seçilebilecek en büyük
gelişteki risk değeri. Eşik t1: Bir saat sonraki risklerin küçükten büyüğe sıralamasında, doğrulama
kümesinde HEART skoru 0-3 olan başvuru sayısı kadar başvuruyu eşiğe eşit ya da eşikten küçük bırakan
değer. Yatış eşiği ise yüzde 20 risktir.
5. A hastanesindeki test başvurularını tablodaki sırayla karara bağla: Gelişteki risk t0'a eşit ya
da t0'dan küçükse "gelişte eve"; değilse bir saat sonraki risk t1'e eşit ya da t1'den küçükse "1.
saatte eve", yüzde 20'ye eşit ya da yüzde 20'den büyükse "yatış", öteki durumlarda "gözlem". Her
karar için başvuru sayısını, MACE sayısını ve MACE oranını yüzde 95 Wilson aralığıyla yazdır; eve
gönderilen başvuruların toplamını HEART skoru 0-3 olan başvurularla karşılaştır. Eve gönderilen
başvurulardaki MACE sayısını ve başvuru sayısını bu sırayla home_mace adıyla sakla.
6. A hastanesindeki test kümesinde üç seçeneğin net yarar eğrisini yüzde 1 ile 30 arasındaki eşik
olasılıklarında (t) çiz: Bir saat sonraki model, HEART skoru 4 ve üstü olanları yatırma kuralı ve
herkesi yatırma. Net yarar, yatırılan başvurularda başvuru başına doğru pozitif sayısından, t / (1 −
t) ile çarpılmış başvuru başına yanlış pozitif sayısının çıkarılmasıyla bulunur.
7. B hastanesindeki ilk 300 başvuruda iki modelin kalibrasyon sabitini hesapla; kalibrasyon sabiti,
logitlere eklendiğinde ortalama riski gözlenen olay oranına eşitleyen kaymadır ve Newton yöntemiyle
bulunur. Kaymaları B hastanesindeki logitlere ekle, sonraki 700 başvuruyu aynı eşiklerle aynı
biçimde karara bağla ve özeti yazdır.
8. A hastanesindeki test kümesinde yer alan CP-3304 numaralı başvurunun gelişteki ve bir saat
sonraki riskini ve kararını yazdır; kararı case_decision adıyla sakla.
```

**Beklenen sonuç.** Eve gönderilen başvurulardaki MACE oranı yüzde 5'in altındadır (home_mace; eğitimde verilen kodda 376 başvuruda 6 MACE) ve CP-3304 numaralı başvuru için verilen karar case_decision adıyla saklanmaktadır (eğitimde verilen kodda yatış).

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
