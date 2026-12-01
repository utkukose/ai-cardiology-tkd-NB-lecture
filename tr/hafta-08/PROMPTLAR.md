# 8. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[8. hafta](README.md) · [English](../../en/week-08/PROMPTS.md)

Bu dosyada 8. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her prompt, verinin indirilmesinden sonuca kadar uygulamanın tamamını bir YZ aracına yazdırmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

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
1. Göğüs ağrısı ünitesinin A hastanesindeki başvurularını
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/presentations_A.csv
adresinden indir (dosya varsa yeniden indirme) ve oku. set sütunu training, validation ve test
kümelerini,
mace30 sütunu 30 gün içindeki MACE'i (1 ya da 0) vermektedir.
2. Üç modalite için sayı tabloları oluştur. Klinik tablo: age, erkekler için 1 olan male, smoker,
diabetes,
hypertension, hyperlipidaemia, obesity, family_history, known_cad, heart_rate, sbp ve egfr.
Troponin:
troponin_0h ve troponin_1h değerlerini troponin_url ile bölerek katlara çevir; gelişteki katın
logaritması,
bir saatteki katın logaritması (eksikse gelişteki kat), bir saatteki değişim (eksikse 0) ve ikinci
değerin olup
olmadığı (1 ya da 0). Ekokardiyogram: echo_done, lvef (eksikse 60) ve rwma (eksikse 0).
3. Her modalite için sütunları standartlaştıran bir lojistik regresyon kur (max_iter=5000); C
değerini 0,01,
0,1, 1 ve 10 arasından doğrulama AUC değeri en büyük olacak biçimde seç.
4. Erken füzyon: Üç tablonun sütunlarını yan yana birleştir ve aynı biçimde bir lojistik regresyon
kur.
Geç füzyon: Üç modelin olasılıklarının logitlerini (ln(p/(1−p))) ortala ve yeniden olasılığa çevir.
5. Beş modelin test AUC değerlerini yazdır; erken füzyonunkini auc_early, geç füzyonunkini auc_late
adıyla sakla.
```

**Beklenen sonuç.** Üç modalitenin erken füzyonunun ve geç füzyonunun test AUC değerleri 0,85 ile 0,95 arasındadır (auc_early ve auc_late; eğitimin kodunda 0,900 ve 0,904).

### Uygulama 1.2: Beş veri türü, beş model: Tablo, sayılar, metin ve EKG sinyali

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-2)

#### Prompt 1.2: Triyaj notu ve EKG sinyali

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1.
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/chest-pain/
adresinden presentations_A.csv ve ecg_beats_A.npz dosyalarını indir (varsa yeniden indirme). CSV'de
set
sütunu training, validation ve test kümelerini, mace30 sütunu 30 gün içindeki MACE'i, note_tr sütunu
Türkçe
triyaj notunu vermektedir. NPZ dosyasındaki beats dizisi (başvuru × 12 derivasyon × 100 örnek,
mikrovolt)
gelişteki EKG'nin medyan atımlarıdır; satırları CSV ile aynı sıradadır.
2. Triyaj notu: TfidfVectorizer(ngram_range=(1, 2), min_df=3, sublinear_tf=True) ve
TruncatedSVD(n_components=20, random_state=2026) yalnızca eğitim notlarında öğrensin. 20 sayı
üzerinde,
sütunları standartlaştıran bir lojistik regresyon kur; C'yi 0,01, 0,1, 1 ve 10 arasından doğrulama
AUC
değerine göre seç. Test AUC değerini auc_note adıyla sakla.
3. EKG: Atımları 1000'e bölerek milivolta çevir. PyTorch ile tek boyutlu evrişimli bir ağ kur: Her
biri
Conv1d (çekirdek 5, padding 2), BatchNorm1d, ReLU ve MaxPool1d(2) katmanlarından oluşan 12 → 32 → 32
→ 32
kanallı üç blok, kanalların zaman boyunca ortalaması ve tek çıktılı doğrusal bir katman.
torch.manual_seed(2026)
ile kur; Adam (öğrenme hızı 0,001), 64 EKG'lik gruplar, BCEWithLogitsLoss ve 15 epoch ile eğit; her
grubu
zamanda −3 ile +3 örnek arasında rastgele kaydır (torch.roll) ve doğrulama AUC değeri en iyi olan
epoch'un
ağırlıklarını tut. Test AUC değerini auc_ecg adıyla sakla.
```

**Beklenen sonuç.** Triyaj notunun test AUC değeri 0,70 ile 0,85 arasında (auc_note; eğitimin kodunda 0,783), EKG ağınınki 0,65 ile 0,85 arasındadır (auc_ecg; 0,740).

### Uygulama 1.3: Dikkat tabanlı füzyon: Modaliteler token olarak

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-1-3-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-3)

#### Prompt 1.3: Modaliteler token olarak

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. presentations_A.csv dosyasını Prompt 1.1'deki gibi indir ve oku; klinik tablo, troponin ve
ekokardiyogram
için aynı üç sayı tablosunu oluştur. Her tabloyu eğitim kümesinde öğrenilen bir StandardScaler ile
standartlaştır. echo_done değeri 0 olan hastalarda ekokardiyogram token'ını maskeleyen, True ve
False
değerlerinden oluşan hasta × 3 boyutlu bir maske kur.
2. PyTorch ile dikkat tabanlı bir füzyon ağı yaz: Her modalite kendi doğrusal katmanıyla 32 sayılık
bir token'a
çevrilsin ve modalitenin türünü taşıyan öğrenilen bir vektör eklensin; başa öğrenilen bir sınıf
token'ı konsun.
Token'lar, 4 başlı ve katman normalleştirmesi ile kalıntı bağlantıları olan iki Transformer
bloğundan geçsin;
dikkat puanlarında maskede False olan token'lar softmax'tan önce eksi sonsuz yapılsın ve dikkat
ağırlıkları
saklansın. Sınıf token'ı tek çıktılı bir katmana gitsin.
3. Ağı torch.manual_seed(2026) ile kur; Adam (öğrenme hızı 0,001, weight_decay 1e-4), 64 hastalık
gruplar,
BCEWithLogitsLoss ve 40 epoch ile eğit; eğitimde var olan her modaliteyi 0,15 olasılıkla gizle ve
doğrulama
AUC değeri en iyi olan epoch'un ağırlıklarını tut. Test AUC değerini auc_attention adıyla sakla.
4. Test hastalarında son bloğun dikkat ağırlıklarından sınıf token'ının üç modalite token'ına
verdiği ağırlıkların
başlar üzerinden ortalamasını al, her hasta için toplamları 1 olacak biçimde ölçekle ve her
modalitenin ortalama
payını attention_share adlı bir sözlükte sakla.
```

**Beklenen sonuç.** Dikkat tabanlı füzyonun test AUC değeri 0,85 ile 0,95 arasındadır (auc_attention; eğitimin kodunda 0,901). Modalitelerin dikkat payları toplamı 1 olan bir sözlükte yer almaktadır (attention_share; klinik tablo 0,51, troponin 0,30, ekokardiyogram 0,19).

## Durak 2: Eksik modaliteler ve kalp yetersizliği riski

### Uygulama 2.1: Eksik modaliteler: İkinci troponin ve yatak başı ekokardiyogram

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-4)

#### Prompt 2.1: Test anında bir modalite eksik olduğunda

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. presentations_A.csv dosyasını Prompt 1.1'deki gibi indir ve oku; klinik tablo, troponin ve
ekokardiyogram
için aynı üç sayı tablosunu oluştur ve üçünü yan yana birleştirerek Prompt 1.1'deki gibi bir erken
füzyon
lojistik regresyonu kur (C doğrulama AUC değerine göre seçilsin).
2. Modeli test kümesinde değerlendir ve test AUC değerini hidden_auc adlı bir sözlüğe "yok"
anahtarıyla koy.
3. Her modalite için test tablosunun bir kopyasında o modalitenin bütün sütunlarına eğitim
kümesindeki
ortalamalarını koy; modeli yeniden eğitmeden test AUC değerini hesapla ve hidden_auc sözlüğüne
modalitenin
adıyla koy. Sözlüğü üç ondalık basamakla yazdır.
```

**Beklenen sonuç.** Erken füzyonun test AUC değeri bir modalite gizlendiğinde düşmektedir (hidden_auc; eğitimin kodunda hiçbiri gizlenmediğinde 0,900, klinik tablo gizlendiğinde 0,888, troponin gizlendiğinde 0,817, ekokardiyogram gizlendiğinde 0,893).

### Uygulama 2.2: Mini proje: EKG sinyali, ekokardiyogram ve laboratuvarla kalp yetersizliği riski

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-5)

#### Prompt 2.2: Kalp yetersizliği riski için üç modalite

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/
adresinden registry_2000.csv, followup.csv ve ecg_beats_2000.npz dosyalarını indir (varsa yeniden
indirme).
İki tabloyu patient_id ile birleştir. NPZ dosyasındaki beats dizisi (hasta × 12 × 100, mikrovolt)
tablo ile aynı
sıradadır; 1000'e bölerek milivolta çevir.
2. Sonlanım: event değeri 1 ve followup_months en fazla 36 olan hastalar 1, followup_months en az 36
olan öteki
hastalar 0; olaysız 36 aydan kısa izlenen hastaları tablodan ve diziden çıkar. Hasta numarası
(VC-0001'deki
1) 1.000'e kadar olanlar eğitim, 1.400'e kadar olanlar doğrulama, ötekiler test kümesidir.
3. Ekokardiyogram (lvef, lvedd_mm, lavi, e_e_prime, tapse_mm, lv_mass_index) ve laboratuvar
(ntprobnp'nin
logaritması, egfr, troponin'in logaritması) için sütunları standartlaştıran birer lojistik regresyon
kur; C'yi
0,01, 0,1, 1 ve 10 arasından doğrulama AUC değerine göre seç.
4. EKG için Prompt 1.2'deki tek boyutlu evrişimli ağı medyan atımlarla 30 epoch eğit.
5. Erken füzyon: Ekokardiyogramın ve laboratuvarın sütunlarına EKG ağının olasılığının logitini
ekleyip bir
lojistik regresyon kur. Geç füzyon: Üç modelin logitlerinin ortalaması. İstifleme: Üç logit üzerinde
doğrulama kümesinde kurulan bir lojistik regresyon.
6. Altı modelin test AUC değerlerini auc_hf adlı bir sözlükte sakla ve yazdır.
```

**Beklenen sonuç.** Altı modelin test AUC değerleri 0,55 ile 0,95 arasındadır (auc_hf; eğitimin kodunda ekokardiyogram 0,828, laboratuvar 0,848, EKG ağı 0,636, erken füzyon 0,854, geç füzyon 0,856, istifleme 0,855).

## Durak 3: Göğüs ağrısında füzyon: HEART skoru, biyobelirteçler ve kalibrasyon

### Uygulama 3.1: HEART skoru ve gelişteki erken uyarı modeli

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-7)

#### Prompt 3.1: HEART skoru ve gelişteki model

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. presentations_A.csv dosyasını Prompt 1.1'deki gibi indir ve oku.
2. HEART skorunun beş öğesini hesapla. Öykü: hx_pressure, hx_radiation, hx_exertion, hx_sweating ve
hx_nausea
tipik, hx_sharp, hx_pleuritic, hx_positional ve hx_palpation atipik özelliklerdir; en az üç tipik ve
hiç atipik
özellik varsa 2, en fazla bir tipik ve en az bir atipik özellik varsa 0, öteki durumlarda 1. EKG:
ecg_reading
"ST elevation" ya da "ST depression" ise 2, "LBBB", "LVH with repolarisation changes" ya da "T-wave
inversion"
ise 1, öteki durumlarda 0. Yaş: 65 ve üstü 2, 45-64 1, öteki 0. Risk: known_cad 1 ise ya da smoker,
diabetes, hypertension, hyperlipidaemia, obesity ve family_history sütunlarından en az üçü 1 ise 2,
en az biri
1 ise 1, öteki 0. Troponin: troponin_0h / troponin_url 3'ten büyükse 2, 1'den büyükse 1, öteki 0.
Toplamın
heart sütunuyla aynı olduğunu denetle.
3. Test kümesinde HEART 0-3, 4-6 ve 7-10 gruplarında başvuru sayısını ve MACE oranını yazdır;
HEART'ın test
AUC değerini auc_heart adıyla sakla.
4. Gelişteki erken uyarı modeli: Prompt 1.1'deki klinik tabloya hx_ ile başlayan dokuz sütunu,
ecg_reading için
"normal" dışındaki beş okumanın 1/0 sütunlarını ve log(troponin_0h / troponin_url) değerini ekle;
Prompt
1.1'deki gibi bir lojistik regresyon kur. Test AUC değerini auc_arrival adıyla sakla.
```

**Beklenen sonuç.** HEART skorunun test AUC değeri 0,903'tür (auc_heart); gelişteki modelinki 0,85 ile 0,95 arasındadır (auc_arrival; eğitimin kodunda 0,913).

### Uygulama 3.2: Biyobelirteç, klinik tablo ve görüntüleme: Füzyon HEART skoruna karşı

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-8)

#### Prompt 3.2: Füzyon HEART skoruna ve troponine karşı

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. presentations_A.csv dosyasını Prompt 1.1'deki gibi indir ve oku; klinik tablo, troponin ve
ekokardiyogram
için aynı üç sayı tablosunu oluştur.
2. Üç tablonun erken füzyonunu ve yalnızca troponinin modelini Prompt 1.1'deki gibi kur.
3. Test başvurularından yerine koyarak çekilen 2.000 bootstrap örneği oluştur
(np.random.default_rng(2026);
olay içermeyen ya da yalnızca olaydan oluşan örnekleri atla). Her örnekte füzyonun AUC değeri eksi
HEART skorunun
(heart sütunu) AUC değerini ve füzyonun AUC değeri eksi troponinin AUC değerini hesapla.
4. Her karşılaştırma için farkların ortalamasını ve 2,5 ile 97,5 yüzdeliklerini diffs adlı bir
sözlükte
"HEART" ve "troponin" anahtarlarıyla sakla ve yazdır.
```

**Beklenen sonuç.** Füzyonun HEART skoruna ve troponine göre farkları, ortalamaları ve yüzde 95 aralıklarıyla bir sözlükte yer almaktadır (diffs; eğitimin kodunda HEART'a göre −0,002, −0,026 ile 0,020 arası; troponine göre +0,018, 0,002 ile 0,035 arası).

### Uygulama 3.3: Kalibrasyon, aralıklar ve başka bir hastane

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=stop-3-3-prompt) · [Ders sayfasında Konu 9](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-08/ders.html#topic-9)

#### Prompt 3.3: Kalibrasyon ve B hastanesi için bir güncelleme

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. presentations_A.csv ve presentations_B.csv dosyalarını Prompt 1.1'deki gibi indir ve oku. A'da üç
modalitenin
(klinik tablo, troponin, ekokardiyogram) erken füzyonunu Prompt 1.1'deki gibi kur; B'nin tablolarını
aynı
fonksiyonlarla oluştur ve modeli B'ye yeniden eğitmeden uygula.
2. Kalibrasyonu ölçen bir fonksiyon yaz: Kalibrasyon sabiti, eğim 1'e sabitken logitlere eklenip
ortalama riski
gözlenen orana eşitleyen kaymadır (Newton yöntemiyle bul); kalibrasyon eğimi, sonucun logitler
üzerindeki
lojistik regresyonunun katsayısıdır. A'nın test kümesinde ve B'de ortalama riski, gözlenen oranı,
sabiti,
eğimi ve Brier skorunu yazdır.
3. B'nin ilk 300 hastasında kalibrasyon sabitini hesapla ve shift_B adıyla sakla. Bu kaymayı B'nin
bütün
hastalarının logitlerine ekleyerek yeni riskler hesapla.
4. B'nin sonraki 700 hastasında güncellemeden önce ve sonra ortalama riski, gözlenen oranı, sabiti,
eğimi,
Brier skorunu ve AUC değerini yazdır.
```

**Beklenen sonuç.** B hastanesinin ilk 300 hastası logitleri 0,2 ile 0,9 arasında bir miktar kaydırmaktadır (shift_B; eğitimin kodunda 0,222).

## Haftanın projesi: Gerçek zamanlı MACE tahmini: Triyaj senaryosu simülasyonu

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-08/NB08_cok_modlu_yapay_zeka_ve_veri_fuzyonu.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Göğüs ağrısı ünitesinin A ve B hastanelerindeki başvurularını ve EKG'lerin medyan atımlarını
Prompt 1.1 ve Prompt 2.1'deki gibi indir. Klinik tablo, troponin (iki değer), ekokardiyogram, EKG
ağı ve triyaj notu için Prompt 1.1 ve Prompt 2.1'deki beş tek modaliteli modeli A'nın eğitim
kümesinde kur.
2. Gelişteki model: Klinik tablonun, yalnızca log(troponin_0h / troponin_url) değeriyle kurulan bir
troponin modelinin, EKG ağının ve triyaj notunun olasılıklarının logitleri üzerinde doğrulama
kümesinde bir lojistik regresyon (istifleme). Bir saat sonraki model: Beş tek modaliteli modelin
logitleri üzerinde aynı biçimde istifleme. İki modelin test AUC değerlerini 2.000 bootstrap
örneğinden hesaplanan aralıklarla yazdır.
3. Doğrulama kümesinde üç eşik seç: Gelişteki model için olayların en az yüzde 99'unu eşiğin üstünde
tutan en büyük eşik (t0); bir saat sonraki model için doğrulama hastalarından HEART skoru 0-3
olanlar kadar hastayı eve gönderen eşik (t1); yatış için yüzde 20 risk.
4. A'nın test başvurularını geliş sırasıyla karara bağla: Gelişteki risk t0'a eşit ya da küçükse
gelişte eve; değilse bir saat sonraki risk t1'e eşit ya da küçükse 1. saatte eve, yüzde 20'ye eşit
ya da büyükse yatış, öteki durumlarda gözlem. Her karar için başvuru sayısını, MACE sayısını ve MACE
oranını yüzde 95 Wilson aralığıyla yazdır; eve gönderilenlerin toplamını HEART 0-3 ile karşılaştır.
Eve gönderilenlerdeki (MACE, başvuru) sayılarını home_mace adıyla sakla.
5. Bir saat sonraki modelin, "HEART 4 ve üstünü yatır" kuralının ve herkesi yatırmanın net yarar
eğrisini yüzde 1 ile 30 arasındaki eşik olasılıklarında çiz.
6. B'de iki modelin kalibrasyon sabitini ilk 300 hastada hesapla, logitlere ekle ve sonraki 700
hastayı aynı eşiklerle karara bağla. CP-3304 numaralı hastanın gelişteki ve bir saat sonraki riskini
ve kararını yazdır; kararı case_decision adıyla sakla.
```

**Beklenen sonuç.** Eve gönderilen başvurulardaki MACE oranı yüzde 5'in altındadır (home_mace; eğitimin kodunda 376 başvuruda 6 MACE) ve CP-3304 numaralı hastanın kararı case_decision adıyla saklanmaktadır (eğitimin kodunda yatış).

## Düzeltme promptu

Bir promptun kodu hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
