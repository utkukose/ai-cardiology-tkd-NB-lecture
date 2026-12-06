# 6. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[6. hafta](README.md) · [English](../../en/week-06/PROMPTS.md)

Bu dosyada 6. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurum bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

1. [Bir promptun kullanımı](#bir-promptun-kullan%C4%B1m%C4%B1)
2. [Durak 1: Kelimelerden dil modellerine](#durak-1-kelimelerden-dil-modellerine)
   - [Uygulama 1.1: Epikrizlerin kelimeleri ve altı tanı için bir kural](#uygulama-11-epikrizlerin-kelimeleri-ve-alt%C4%B1-tan%C4%B1-i%C3%A7in-bir-kural)
   - [Uygulama 1.2: TF-IDF, lojistik regresyon ve kelime vektörleri](#uygulama-12-tf-idf-lojistik-regresyon-ve-kelime-vekt%C3%B6rleri)
   - [Uygulama 1.3: Hugging Face Hub'dan BERT ve BioBERT](#uygulama-13-hugging-face-hubdan-bert-ve-biobert)
3. [Durak 2: Türkçe dil modeli, NER ve tanı çıkarımı](#durak-2-t%C3%BCrk%C3%A7e-dil-modeli-ner-ve-tan%C4%B1-%C3%A7%C4%B1kar%C4%B1m%C4%B1)
   - [Uygulama 2.1: Türkçe bir dil modeli: Token'lar ve maskeli dil modeli](#uygulama-21-t%C3%BCrk%C3%A7e-bir-dil-modeli-tokenlar-ve-maskeli-dil-modeli)
   - [Uygulama 2.2: Varlıklar için ince ayar: Tanı, ilaç ve işlem](#uygulama-22-varl%C4%B1klar-i%C3%A7in-ince-ayar-tan%C4%B1-ila%C3%A7-ve-i%C5%9Flem)
   - [Uygulama 2.3: Mini proje: NER işlem hattıyla STEMI, AF ve kalp yetersizliği](#uygulama-23-mini-proje-ner-i%C5%9Flem-hatt%C4%B1yla-stemi-af-ve-kalp-yetersizli%C4%9Fi)
4. [Durak 3: Raporların özetlenmesi ve çalışma uygunluğu](#durak-3-raporlar%C4%B1n-%C3%B6zetlenmesi-ve-%C3%A7al%C4%B1%C5%9Fma-uygunlu%C4%9Fu)
   - [Uygulama 3.1: Anjiyografi raporlarının özeti: Damar, darlık ve sonuç](#uygulama-31-anjiyografi-raporlar%C4%B1n%C4%B1n-%C3%B6zeti-damar-darl%C4%B1k-ve-sonu%C3%A7)
   - [Uygulama 3.2: Bir eğitim çalışması için arşivin taranması](#uygulama-32-bir-e%C4%9Fitim-%C3%A7al%C4%B1%C5%9Fmas%C4%B1-i%C3%A7in-ar%C5%9Fivin-taranmas%C4%B1)
5. [Haftanın projesi: Anjiyografi raporlarında darlık ve damar](#haftan%C4%B1n-projesi-anjiyografi-raporlar%C4%B1nda-darl%C4%B1k-ve-damar)
6. [Düzeltme promptu](#d%C3%BCzeltme-promptu)

## Bir promptun kullanımı

| Adım | Ne yapılır? |
|---|---|
| 1. Kopyalayınız | Promptu kopyalayınız ve Google Colab'daki Gemini'ye ya da tarayıcının başka bir sekmesinde açacağınız ChatGPT, Claude, Copilot veya Gemini gibi bir YZ aracına gönderiniz. |
| 2. Yapıştırınız ve çalıştırınız | YZ aracının verdiği kodu Python Notebook'ta promptun altındaki boş hücreye yapıştırınız ve çalıştırınız. Kod, verisini kendisi indirmektedir. |
| 3. Denetleyiniz | Kontrol hücresini çalıştırınız. Hücre, sonucun doğru olup olmadığını yazmaktadır. |
| 4. Düzeltiniz | Kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa düzeltme promptunu gönderiniz. Sonuç yine doğru değilse *Hazır kod* hücresini açıp çalıştırınız. |
| 5. Açıklatınız ve kaydediniz | YZ aracından kodu sade bir dille açıklamasını isteyiniz; kullandığınız aracı, promptu ve neyi denetlediğinizi YZ kullanım günlüğünüze yazınız. |

## Durak 1: Kelimelerden dil modellerine

### Uygulama 1.1: Epikrizlerin kelimeleri ve altı tanı için bir kural

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-1-1-prompt) · [Ders sayfasında Konu 1](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-1)

#### Prompt 1.1: Altı tanı için bir kural: Durum, ilaçlar ve laboratuvar değerleri

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal klinikteki rapor arşivinden iki tabloyu indir; dosyalar varsa yeniden indirme. Epikrizler
şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
Kayıt sistemindeki değerler ise şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_truth.csv
İki tabloyu patient_id sütunu üzerinden birleştir. Epikrizler text_tr sütunundadır. HF, AF, CAD, HT,
DM ve CKD sütunlarında kayıt sistemindeki altı tanı 1 ya da 0 olarak, split sütununda ise her
epikrizin kümesi (training, validation, test ya da external) yer almaktadır.
2. Epikrizleri Türkçe kurallara göre küçük harfe çevir (önce büyük I harfini ı, büyük İ harfini i
harfine çevir, ardından bütün harfleri küçült).
3. Altı tanı için kullanılan kelimeler şunlardır: HF için "kalp yetersizliği", "kalp yetmezliği",
"konjestif kalp yetmezliği", "ky" ve "kky"; AF için "atriyal fibrilasyon", "af" ve "afib"; CAD için
"koroner arter hastalığı", "kah", "iskemik kalp hastalığı", "miyokard enfarktüsü" ve "akut koroner
sendrom"; HT için "hipertansiyon" ve "ht"; DM için "diyabet", "diyabetes mellitus" ve "dm"; CKD için
"kronik böbrek hastalığı", "kronik böbrek yetmezliği", "kbh" ve "kby". Bu kelimeleri epikrizlerde
tam kelime olarak ara; uzun ifadeleri kısa olanlardan önce ara.
4. Her geçişin durumuna karar ver. Geçişten önce, aynı cümlede (önceki son nokta ya da iki nokta üst
üsteden sonra) "babası", "annesi", "kardeşi", "babada", "annede" ya da "soygeçmiş" varsa geçiş aile
öyküsüdür. Değilse geçişten sonraki kapsama bak: Kapsam, geçişten sonraki ilk noktada, ilk noktalı
virgülde ya da başka bir tanının bir sonraki geçişinde bitmektedir. Kapsamda "yok", "izlenmedi",
"saptanmadı", "tanımlamıyor", "dışlandı" ya da "(-)" varsa geçiş olumsuzdur; bunlar yoksa ve
kapsamda "şüphe", "olası" ya da "ön tanı" varsa geçiş olasıdır. Bu üç durumdan hiçbirinde olmayan
geçiş var durumundadır. Bir tanı için var durumunda en az bir geçiş bulunuyorsa tanıyı var say.
5. Ek kanıtları da kullan: Furosemid ya da sakubitril HF'yi; apiksaban, rivaroksaban, edoksaban ya
da dabigatran AF'yi; klopidogrel, tikagrelor, pkg, kabg ya da stent CAD'yi; amlodipin ya da
hidroklorotiyazid HT'yi; metformin, gliklazid, insülin ya da sitagliptin DM'yi göstermektedir. Bu
kelimeleri, ek almış hâlleri de bulunacak biçimde kelimenin başından ara (örneğin "stent" kelimesi
"stentli" içinde de bulunsun). "egfr" kelimesinin hemen ardından gelen sayı (arada boşluk ya da %
işareti olabilir) 60'ın altındaysa CKD'yi, "hba1c" kelimesinin hemen ardından gelen sayı (arada
boşluk ya da % işareti olabilir; ondalık ayırıcı virgüldür) 6,5 ya da üzerindeyse DM'yi var say.
6. Kuralı test ve external kümelerindeki epikrizlere uygula. Her küme ve her tanı için duyarlılığı,
pozitif öngörü değerini ve F1 değerini bir tablo olarak yazdır. Altı F1 değerinin ortalamasını test
kümesi (A hastanesi) için macro_f1_a, external kümesi (B hastanesi) için macro_f1_b adıyla sakla.
```

**Beklenen sonuç.** Altı tanı için makro F1 değeri A hastanesi test kümesinde (macro_f1_a) ve B hastanesinde (macro_f1_b) en az 0,95'tir; derste kullanılan kuralla 0,980 ve 0,985 değerlerine ulaşılmaktadır.

### Uygulama 1.2: TF-IDF, lojistik regresyon ve kelime vektörleri

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-2)

#### Prompt 1.2: Epikrizlerden öğrenen bir model: TF-IDF ve lojistik regresyon

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal klinikteki rapor arşivinden iki tabloyu indir; dosyalar varsa yeniden indirme. Epikrizler
şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
Kayıt sistemindeki değerler ise şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_truth.csv
İki tabloyu patient_id sütunu üzerinden birleştir. Epikrizler text_tr sütunundadır. HF, AF, CAD, HT,
DM ve CKD sütunlarında kayıt sistemindeki altı tanı 1 ya da 0 olarak, split sütununda ise her
epikrizin kümesi (training, validation, test ya da external) yer almaktadır.
2. Epikrizleri TF-IDF yöntemiyle sayılara dönüştür. Metinleri önce Türkçe kurallara göre küçük harfe
çevir (önce büyük I harfini ı, büyük İ harfini i harfine çevir, ardından bütün harfleri küçült);
kelimeleri harf ve rakam dizileri olarak al ve tek harfli kelimeleri de kelime say. Terim olarak tek
kelimeleri ve yan yana duran iki kelimeyi kullan, yalnızca en az iki eğitim epikrizinde geçen
terimleri tut ve bir terimin epikrizdeki sayısı yerine bu sayının logaritmasına 1 eklenmiş değeri
kullan. Terimleri training kümesindeki epikrizlerden öğren; öteki kümelerdeki epikrizleri yalnızca
bu terimlerle dönüştür. Terim sayısını n_terms adıyla sakla.
3. Her tanı için bir lojistik regresyon modeli eğit; düzenlileştirmeyi zayıf tut (C = 10). Her tanı
için eşiği 0,05'ten 0,95'e kadar 0,05 adımlı değerler arasından, validation kümesindeki F1 değerini
en yüksek yapan değer olarak seç.
4. Seçilen eşiklerle test (A hastanesi) ve external (B hastanesi) kümelerinde her tanı için F1
değerini yazdır; altı F1 değerinin ortalamasını macro_f1_a ve macro_f1_b adlarıyla sakla.
5. AF, HT ve CKD modellerinde ağırlığı en büyük olan sekiz terimi yatay çubuk grafikleriyle göster.
```

**Beklenen sonuç.** TF-IDF dönüşümünde 3.500 ile 4.200 arasında terim kullanılmaktadır (n_terms; derste verilen kodda 3.887). Makro F1 değeri A hastanesinde en az 0,95'tir, B hastanesinde ise bundan en az 0,1 düşüktür (derste verilen kodda 0,990 ve 0,708).

### Uygulama 1.3: Hugging Face Hub'dan BERT ve BioBERT

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-1-3-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-3)

#### Prompt 1.3: İki dil modelinin yapılandırması ve token'ları

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. Sanal klinikteki epikrizleri şu adresten indir; dosya varsa yeniden indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
Türkçe epikrizler text_tr, A hastanesindeki epikrizlerin İngilizce sürümleri text_en, kümeler split
sütunundadır.
2. Hugging Face Hub'dan şu iki modeli yapılandırmaları ve tokenizer'larıyla birlikte, üzerine görev
katmanı eklenmemiş temel hâlleriyle yükle:
dmis-lab/biobert-base-cased-v1.2
ytu-ce-cosmos/turkish-tiny-bert-uncased
BioBERT için tokenizer'ı, büyük ve küçük harfleri ayıracak (metni küçük harfe çevirmeyecek) biçimde
yükle.
3. İki model için katman sayısını, vektör boyunu, dikkat başı sayısını, ileri beslemeli katmanın
genişliğini, sözlüğün büyüklüğünü ve parametre sayısını bir tablo olarak yazdır. Parametre
sayılarını n_params_bio (BioBERT) ve n_params_tr (Türkçe model) adlarıyla sakla.
4. Kümesi (split) test olan ilk 200 epikrizde kelime başına düşen token sayısını hesapla: Her
epikriz için token sayısını ([CLS] ve [SEP] gibi özel token'lar olmadan) kelime sayısına böl ve 200
epikrizin ortalamasını al. Kelimeleri, Türkçe küçük harfe çevrilmiş metindeki (önce büyük I harfini
ı, büyük İ harfini i harfine çevir, ardından bütün harfleri küçült) harf ve rakam dizileri olarak
say. BioBERT için İngilizce ve Türkçe metinleri yazıldıkları gibi, Türkçe model için Türkçe
metinleri Türkçe küçük harfe çevirerek kullan. Sonuçları pieces_bio_en (BioBERT, İngilizce),
pieces_bio_tr (BioBERT, Türkçe) ve pieces_tr_tr (Türkçe model, Türkçe) adlarıyla sakla.
5. "Kalp yetmezliğinin nedeni koroner arter hastalığıdır." cümlesini iki tokenizer'la token'lara böl
ve parçaları yazdır; Türkçe model için cümleyi önce Türkçe küçük harfe çevir.
```

**Beklenen sonuç.** BioBERT'te 108.310.272, Türkçe modelde 4.575.104 parametre bulunmaktadır (n_params_bio, n_params_tr). Türkçe bir kelime BioBERT ile, Türkçe modelle olduğundan daha çok parçaya bölünmektedir (pieces_bio_tr ve pieces_tr_tr; yaklaşık 3,4 ve 2,1).

## Durak 2: Türkçe dil modeli, NER ve tanı çıkarımı

### Uygulama 2.1: Türkçe bir dil modeli: Token'lar ve maskeli dil modeli

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-4)

#### Prompt 2.1: Türkçe modelin token'ları ve maskeli dil modeli

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. Sanal klinikteki epikrizleri şu adresten indir; dosya varsa yeniden indirme:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
Türkçe epikrizler text_tr, kümeler split sütunundadır; training ve test kümelerindeki epikrizler A
hastanesinden, external kümesindekiler B hastanesinden gelmektedir.
2. Hugging Face Hub'dan şu modelin tokenizer'ını yükle:
ytu-ce-cosmos/turkish-tiny-bert-uncased
3. Kümesi training ya da external olan epikrizleri üç biçimde token'lara böl: Yazıldığı gibi,
Python'daki standart küçük harf dönüşümüyle (Türkçe kurallar olmadan) ve Türkçe küçük harfle (önce
büyük I harfini ı, büyük İ harfini i harfine çevir, ardından bütün harfleri küçült). Her biçim ve
küme için epikriz başına ortalama token sayısını ve bilinmeyen token'ların ([UNK]) yüzdesini, [CLS]
ve [SEP] dışarıda bırakılarak bir tablo olarak yazdır. Yazıldığı gibi biçimdeki yüzdeleri unk_raw_a
(training, A hastanesi) ve unk_raw_b (external, B hastanesi), Türkçe küçük harfle elde edilen
yüzdeleri unk_tr_a ve unk_tr_b adlarıyla sakla.
4. Aynı modeli maskeli dil modeli olarak yükle. "hastanın kan [MASK] yüksekti.", "hasta [MASK]
ağrısı yakınmasıyla başvurdu." ve "taburcu tedavisi: [MASK] 40 mg." cümlelerinde [MASK] yerine
gelebilecek en olası beş token'ı olasılıklarıyla yazdır.
```

**Beklenen sonuç.** Türkçe küçük harfle iki hastanede de bilinmeyen token kalmamaktadır (unk_tr_a ve unk_tr_b sıfırdır). Metin yazıldığı gibi verildiğinde bilinmeyen token'ların oranı A hastanesinde en az yüzde 5'tir ve B hastanesinde daha yüksektir (unk_raw_a ve unk_raw_b; yaklaşık yüzde 12,6 ve 19,5).

### Uygulama 2.2: Varlıklar için ince ayar: Tanı, ilaç ve işlem

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-5)

#### Prompt 2.2: Varlıklar için modele ince ayar

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. Sanal klinikteki rapor arşivinden iki tabloyu indir; dosyalar varsa yeniden indirme. Epikrizler
şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
Epikrizlerdeki varlıklar ise şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_entities.csv
Türkçe epikrizler text_tr, kümeler split sütunundadır; training ve test kümelerindeki epikrizler A
hastanesinden, external kümesindekiler B hastanesinden gelmektedir. Varlık tablosunda her varlık
için patient_id, language, start, end ve label (DIAG tanı, DRUG ilaç, PROC işlem) sütunları
bulunmaktadır; language değeri tr olan satırları kullan. start, varlığın ilk karakterinin metindeki
konumu; end ise son karakterinden sonraki karakterin konumudur.
2. Hugging Face Hub'daki şu modeli, tokenizer'ıyla birlikte, her token'a yedi etiketten birini (O,
B-DIAG, I-DIAG, B-DRUG, I-DRUG, B-PROC, I-PROC) veren bir token sınıflandırma modeli olarak yükle:
ytu-ce-cosmos/turkish-tiny-bert-uncased
3. Her epikrizi Türkçe kurallara göre küçük harfe çevir (önce büyük I harfini ı, büyük İ harfini i
harfine çevir, ardından bütün harfleri küçült); bu işlem karakterlerin konumlarını
değiştirmemektedir. Epikrizi en fazla 384 token olacak biçimde token'lara böl ve her token'ın
metindeki başlangıç ve bitiş konumunu da al. İlk karakteri bir varlığın içinde kalan token, o
varlığın türünü almaktadır: Token varlığın ilk karakteriyle başlıyorsa etiketi B-, başlamıyorsa I-
ile başlasın (örneğin B-DIAG ya da I-DIAG); varlıkların dışında kalan token'ların etiketi O olsun.
[CLS] ve [SEP] gibi özel token'lar kayıp hesabına katılmasın.
4. Modele training kümesindeki epikrizlerle 4 epoch boyunca, her epoch'ta karıştırılan 16 epikrizlik
batch'ler hâlinde, AdamW yöntemi ve 0,0003 öğrenme hızıyla ince ayar yap. Kısa epikrizleri
batch'teki en uzun epikrizin uzunluğuna tamamla; tamamlamak için eklenen token'lar kayıp hesabına
katılmasın. Rastgelelik gereken her yerde 2026 sayısını kullan.
5. Test ve external kümelerindeki epikrizleri modelle etiketle ve ardışık token'ları varlıklara
birleştir: B- ile başlayan bir etiket ya da önceki varlıktan farklı türde bir I- etiketi yeni bir
varlık başlatsın, aynı türdeki I- etiketi varlığı uzatsın, O etiketi varlığı bitirsin. Her varlığı
başlangıç, bitiş ve tür olarak sakla. Tahmin edilen bir varlık, türü, başlangıcı ve bitişi
açıklanmış bir varlıkla aynıysa doğru sayılsın. İki küme için kesinliği, duyarlılığı ve F1 değerini
türlere göre ve bütün varlıklar için yazdır; bütün varlıklar için hesaplanan F1 değerlerini ner_f1_a
(test) ve ner_f1_b (external) adlarıyla sakla.
```

**Beklenen sonuç.** İnce ayar yapılmış modelle varlıklar için A hastanesi test kümesinde elde edilen F1 değeri (ner_f1_a) en az 0,90'dır ve B hastanesindeki değer (ner_f1_b) bundan düşüktür.

### Uygulama 2.3: Mini proje: NER işlem hattıyla STEMI, AF ve kalp yetersizliği

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-2-3-prompt) · [Ders sayfasında Konu 6](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-6)

#### Prompt 2.3: Varlıklardan STEMI, AF ve kalp yetersizliği

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz. Derin öğrenme için PyTorch kullan.
1. Sanal klinikteki rapor arşivinden üç tabloyu indir; dosyalar varsa yeniden indirme. Epikrizler şu
tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
Kayıt sistemindeki değerler şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_truth.csv
Epikrizlerdeki varlıklar ise şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_entities.csv
Epikrizleri ve kayıt sistemindeki değerleri patient_id sütunu üzerinden birleştir. Türkçe epikrizler
text_tr, kümeler split sütunundadır; training ve test kümelerindeki epikrizler A hastanesinden,
external kümesindekiler B hastanesinden gelmektedir. STEMI, AF ve HF sütunlarında kayıt sistemindeki
tanılar 1 ya da 0 olarak yer almaktadır. Varlık tablosunda her varlık için patient_id, language,
start, end ve label (DIAG tanı, DRUG ilaç, PROC işlem) sütunları bulunmaktadır; language değeri tr
olan satırları kullan. start, varlığın ilk karakterinin metindeki konumu; end ise son karakterinden
sonraki karakterin konumudur.
2. Hugging Face Hub'daki şu modeli, tokenizer'ıyla birlikte, her token'a yedi etiketten birini (O,
B-DIAG, I-DIAG, B-DRUG, I-DRUG, B-PROC, I-PROC) veren bir token sınıflandırma modeli olarak yükle:
ytu-ce-cosmos/turkish-tiny-bert-uncased
3. Her epikrizi Türkçe kurallara göre küçük harfe çevir (önce büyük I harfini ı, büyük İ harfini i
harfine çevir, ardından bütün harfleri küçült); bu işlem karakterlerin konumlarını
değiştirmemektedir. Epikrizi en fazla 384 token olacak biçimde token'lara böl ve her token'ın
metindeki başlangıç ve bitiş konumunu da al. İlk karakteri bir varlığın içinde kalan token, o
varlığın türünü almaktadır: Token varlığın ilk karakteriyle başlıyorsa etiketi B-, başlamıyorsa I-
ile başlasın (örneğin B-DIAG ya da I-DIAG); varlıkların dışında kalan token'ların etiketi O olsun.
[CLS] ve [SEP] gibi özel token'lar kayıp hesabına katılmasın.
4. Modele training kümesindeki epikrizlerle 4 epoch boyunca, her epoch'ta karıştırılan 16 epikrizlik
batch'ler hâlinde, AdamW yöntemi ve 0,0003 öğrenme hızıyla ince ayar yap. Kısa epikrizleri
batch'teki en uzun epikrizin uzunluğuna tamamla; tamamlamak için eklenen token'lar kayıp hesabına
katılmasın. Rastgelelik gereken her yerde 2026 sayısını kullan.
5. Test ve external kümelerindeki epikrizleri modelle etiketle ve ardışık token'ları varlıklara
birleştir: B- ile başlayan bir etiket ya da önceki varlıktan farklı türde bir I- etiketi yeni bir
varlık başlatsın, aynı türdeki I- etiketi varlığı uzatsın, O etiketi varlığı bitirsin. Her varlığı
başlangıç, bitiş ve tür olarak sakla.
6. Her DIAG varlığını bir tanıya bağla. Altı tanı için kullanılan kelimeler şunlardır: HF için "kalp
yetersizliği", "kalp yetmezliği", "konjestif kalp yetmezliği", "ky" ve "kky"; AF için "atriyal
fibrilasyon", "af" ve "afib"; CAD için "koroner arter hastalığı", "kah", "iskemik kalp hastalığı",
"miyokard enfarktüsü" ve "akut koroner sendrom"; HT için "hipertansiyon" ve "ht"; DM için "diyabet",
"diyabetes mellitus" ve "dm"; CKD için "kronik böbrek hastalığı", "kronik böbrek yetmezliği", "kbh"
ve "kby". Varlığın Türkçe küçük harfe çevrilmiş metni bu kelimelerden birini tam kelime olarak
içeriyorsa varlığı o kelimenin kullanıldığı tanıya bağla. İçermiyorsa metni bütün kelimelerle
karşılaştır ve varlığı en benzer kelimenin kullanıldığı tanıya bağla; benzerliği Ratcliff-Obershelp
oranıyla ölç (iki metindeki ortak parçaların toplam uzunluğunun iki katı, iki metnin toplam
uzunluğuna bölünür). En yüksek oran 0,8'in altındaysa varlığı atla.
7. Bir tanıya bağlanan her varlığın durumuna karar ver. Varlıktan önce, aynı cümlede (önceki son
nokta ya da iki nokta üst üsteden sonra) "babası", "annesi", "kardeşi", "babada", "annede" ya da
"soygeçmiş" varsa varlık aile öyküsüdür. Değilse varlıktan sonraki kapsama bak: Kapsam, varlıktan
sonraki ilk noktada, ilk noktalı virgülde ya da başka bir tanıya bağlanan bir sonraki varlıkta
bitmektedir. Kapsamda "yok", "izlenmedi", "saptanmadı", "tanımlamıyor", "dışlandı" ya da "(-)" varsa
varlık olumsuzdur; bunlar yoksa ve kapsamda "şüphe", "olası" ya da "ön tanı" varsa varlık olasıdır.
Bu üç durumdan hiçbirinde olmayan varlık var durumundadır.
8. AF'yi, var durumunda bir AF varlığı ya da apiksaban, rivaroksaban, edoksaban veya dabigatran
içeren bir DRUG varlığı bulunuyorsa; HF'yi, var durumunda bir HF varlığı ya da furosemid veya
sakubitril içeren bir DRUG varlığı bulunuyorsa var say. STEMI'yi, metni "akut koroner sendrom" ya da
"aks" olan ve var durumunda olan bir varlık bulunuyorsa ve Türkçe küçük harfe çevrilmiş epikriz "st
yükselmesi" ifadesini içeriyorsa var say.
9. Her küme ve üç tanı için tanılı hasta sayısını, duyarlılığı, pozitif öngörü değerini ve F1
değerini mini_table adlı bir tabloda sakla ve tabloyu yazdır. STEMI için test ve external
kümelerindeki F1 değerlerini f1_stemi_a ve f1_stemi_b, AF için external kümesindeki F1 değerini
f1_af_b adıyla sakla.
```

**Beklenen sonuç.** STEMI için F1 değeri A hastanesinde (f1_stemi_a), AF için F1 değeri B hastanesinde (f1_af_b) en az 0,90'dır; B hastanesinde STEMI için F1 değeri (f1_stemi_b) 0,5'in altındadır.

## Durak 3: Raporların özetlenmesi ve çalışma uygunluğu

### Uygulama 3.1: Anjiyografi raporlarının özeti: Damar, darlık ve sonuç

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-7)

#### Prompt 3.1: Anjiyografi raporlarından bölge tablosu ve sonuç

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal klinikteki rapor arşivinden iki tabloyu indir; dosyalar varsa yeniden indirme. Anjiyografi
raporları şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/angiography_reports.csv
Kayıt sistemindeki değerler ise şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/angiography_truth.csv
İki tabloyu patient_id sütunu üzerinden birleştir. Raporlar text_tr, kümeler split sütunundadır.
Kayıt sisteminde max_LM, max_LAD, max_LCX ve max_RCA sütunlarında her bölgedeki en büyük darlık
yüzde olarak, cat_LM, cat_LAD, cat_LCX ve cat_RCA sütunlarında bu darlıkların kategorileri,
n_vessels sütununda ise hastalıklı damar sayısı yer almaktadır.
2. Her raporu cümlelere böl: Bir cümle, ardından bir boşluk ve büyük harf ya da rakam gelen noktada
bitmektedir. Her cümleyi Türkçe kurallara göre küçük harfe çevir (önce büyük I harfini ı, büyük İ
harfini i harfine çevir, ardından bütün harfleri küçült). "endikasyon", "öykü", "sol
ventrikülografi", "sv:", "girişim" ya da "işlem" ile başlayan cümleleri atla.
3. Her cümlede arterleri ara: LM için "sol ana koroner" ya da "lmca"; LAD bölgesi için "sol ön
inen", "lad" ve diyagonal dallar ("birinci diyagonal", "1. diyagonal", "d1", "ikinci diyagonal", "2.
diyagonal", "d2"); LCX bölgesi için "sirkumfleks", "cx", "lcx" ve obtus marjinal dallar ("birinci
obtus", "1. obtus", "om1", "ikinci obtus", "2. obtus", "om2"); RCA bölgesi için "sağ koroner",
"rca", "arka inen", "posterior desendan" ve "pda". Kısaltmaları tam kelime olarak ara. Bir cümledeki
bütün darlıkları o cümlede ilk geçen arterin bölgesine ver; arter adı geçmeyen bir cümledeki
darlıkları, arter adı geçen son cümlede ilk geçen arterin bölgesine ver.
4. Her cümledeki darlık derecelerini bul: "%80", "% 80" ya da "yüzde 80" gibi sayılar (bir aralık,
örneğin "%70-80", üst ucuyla sayılsın) ve tam kelime olarak aranan şu ifadeler: "total oklüzyon",
"tam tıkanıklık" ve "to" 100, "subtotal" 99, "kritik" 95, "ileri derecede" 80, "orta derecede" 60,
"hafif", "plak" ve "plaklı" 30. Her bölge (LM, LAD, LCX ve RCA) için en büyük darlığı sakla; darlık
bulunmayan bölgenin değeri 0 olsun.
5. Darlıkları kategorilere ayır: 50'nin altı 0, 50-69 için 1, 70-89 için 2, 90-99 için 3, 100 için 4.
Bu kategorileri test kümesindeki raporlarda kayıt sistemindeki kategorilerle bölge bölge
karşılaştır ve uyum oranlarını yazdır. Hastalıklı damar sayısını, LAD, LCX ve RCA bölgelerinden
yüzde 70 ya da daha fazla darlık bulunanların sayısı olarak hesapla. Bu sayıyı n_vessels sütunuyla
karşılaştır ve doğru olanların oranını nv_acc_a adıyla sakla.
6. VC-2464 numaralı hasta için "2 damar hastalığı: LAD %95, RCA %75." biçiminde bir sonuç cümlesi
kur ve conclusion_case adıyla sakla. Cümle, hastalıklı damar sayısıyla ve "damar hastalığı"
ifadesiyle başlasın; iki noktadan sonra, LM için yüzde 50, öteki bölgeler için yüzde 70 ya da daha
fazla olan her darlık LM, LAD, LCX ve RCA sırasıyla yazılsın. Yüzde 100'lük bir darlık "LCX tıkalı"
biçiminde yazılsın. LM'de yüzde 50 ya da daha fazla darlık varsa cümle "Sol ana koroner hastalığı"
ile başlasın ve hastalıklı damar varsa ardından virgülle damar sayısı gelsin (örneğin "Sol ana
koroner hastalığı, 2 damar hastalığı: LM %60, LAD %80, RCA %90."). Anlamlı darlık yoksa cümle
"Anlamlı darlık yok." olsun.
```

**Beklenen sonuç.** Hastalıklı damar sayısı A hastanesindeki test raporlarının en az yüzde 90'ında doğrudur (nv_acc_a; derste verilen kodda yüzde 95,9) ve VC-2464 numaralı hastanın sonucu (conclusion_case) LAD ve RCA'yı içermektedir.

### Uygulama 3.2: Bir eğitim çalışması için arşivin taranması

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-8)

#### Prompt 3.2: Bir eğitim çalışmasının beş ölçütü

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal klinikteki rapor arşivinden iki tabloyu indir; dosyalar varsa yeniden indirme. Epikrizler
şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
Kayıt sistemindeki değerler ise şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_truth.csv
İki tabloyu patient_id sütunu üzerinden birleştir. Epikrizler text_tr, kümeler split sütunundadır.
Kayıt sisteminde HF sütununda kalp yetersizliği (1 ya da 0), lvef sütununda ejeksiyon fraksiyonu,
age sütununda yaş, egfr sütununda eGFR değeri, main_diagnosis sütununda ise ana tanı (akut koroner
sendrom için ACS) yer almaktadır.
2. Her epikrizi Türkçe kurallara göre küçük harfe çevir (önce büyük I harfini ı, büyük İ harfini i
harfine çevir, ardından bütün harfleri küçült) ve bir eğitim çalışmasının aşağıdaki beş ölçütünü
epikrizden çıkar. Kalp yetersizliği ve akut koroner sendrom için her geçişin durumuna şöyle karar
ver: Geçişten önce, aynı cümlede (önceki son nokta ya da iki nokta üst üsteden sonra) "babası",
"annesi", "kardeşi", "babada", "annede" ya da "soygeçmiş" varsa geçiş aile öyküsüdür. Değilse
geçişten sonraki kapsama bak: Kapsam, geçişten sonraki ilk noktada ya da ilk noktalı virgülde
bitmektedir. Kapsamda "yok", "izlenmedi", "saptanmadı", "tanımlamıyor", "dışlandı" ya da "(-)" varsa
geçiş olumsuzdur; bunlar yoksa ve kapsamda "şüphe", "olası" ya da "ön tanı" varsa geçiş olasıdır. Bu
üç durumdan hiçbirinde olmayan geçiş var durumundadır.
- Kalp yetersizliği (dahil etme ölçütü): "kalp yetersizliği", "kalp yetmezliği", "konjestif kalp
yetmezliği", "ky" ve "kky" ifadelerini tam kelime olarak ara (uzun ifadeleri kısa olanlardan önce).
Var durumunda en az bir geçiş bulunuyorsa ya da epikrizde "furosemid" veya "sakubitril" kelimesi (ek
almış hâlleri de) geçiyorsa ölçüt karşılanmaktadır.
- Ejeksiyon fraksiyonu (dahil etme ölçütü): "ejeksiyon fraksiyonu" ya da "ef" ifadesinden sonra
gelen % işaretinin ardındaki sayı (aralarda boşluk olabilir) 40 ya da daha küçükse ölçüt
karşılanmaktadır.
- Yaş (dahil etme ölçütü): Ardından "yaşında" ya da tek başına "y" harfi gelen ilk sayı (arada
boşluk olabilir) 18 ile 85 arasındaysa (uçlar dahil) ölçüt karşılanmaktadır.
- eGFR (dışlama ölçütü): "egfr" kelimesinin hemen ardından gelen sayı (arada boşluk ya da % işareti
olabilir) 30'un altındaysa ölçüt karşılanmaktadır.
- Akut koroner sendrom (dışlama ölçütü): "akut koroner sendrom" ifadesinin ya da tam kelime olarak
"aks" kısaltmasının geçişlerinden biri var durumundaysa ölçüt karşılanmaktadır.
3. Üç dahil etme ölçütünü karşılayan ve iki dışlama ölçütünden hiçbirini karşılamayan hasta
çalışmaya uygundur. Kayıt sistemine göre uygunluğu aynı ölçütlerle hesapla: HF 1, lvef en fazla 40,
age 18-85, egfr 30 ya da üstü ve main_diagnosis ACS değil.
4. Test ve external kümeleri için her ölçütün kayıt sistemiyle uyum oranını ve uygunluk kararının
duyarlılığını ve pozitif öngörü değerini yazdır. Duyarlılıkları se_a (test) ve se_b (external),
pozitif öngörü değerlerini ppv_a ve ppv_b adlarıyla sakla.
```

**Beklenen sonuç.** Uygunluk kararının duyarlılığı ve pozitif öngörü değeri iki hastanede de en az 0,90'dır (se_a, se_b, ppv_a ve ppv_b); derste verilen kodda dördü de 1,0'dır.

## Haftanın projesi: Anjiyografi raporlarında darlık ve damar

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal klinikteki rapor arşivinden üç tabloyu indir; dosyalar varsa yeniden indirme. Anjiyografi
raporları şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/angiography_reports.csv
Kayıt sistemindeki değerler şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/angiography_truth.csv
Epikrizler ise şu tablodadır:
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
Raporları ve kayıt sistemindeki değerleri patient_id sütunu üzerinden birleştir. Raporlar ve
epikrizler text_tr, kümeler split sütunundadır. Kayıt sisteminde max_LM, max_LAD, max_LCX ve max_RCA
sütunlarında her bölgedeki en büyük darlık yüzde olarak, cat_LM, cat_LAD, cat_LCX ve cat_RCA
sütunlarında bu darlıkların kategorileri, left_main sütununda sol ana koroner arter hastalığı (1 ya
da 0), n_vessels sütununda ise hastalıklı damar sayısı yer almaktadır.
2. Anjiyografi raporları için bir işlem hattı kur ve hattı test ve external kümelerindeki her rapora
uygula. Her raporu cümlelere böl: Bir cümle, ardından bir boşluk ve büyük harf ya da rakam gelen
noktada bitmektedir. Her cümleyi Türkçe kurallara göre küçük harfe çevir (önce büyük I harfini ı,
büyük İ harfini i harfine çevir, ardından bütün harfleri küçült). "endikasyon", "öykü", "sol
ventrikülografi", "sv:", "girişim" ya da "işlem" ile başlayan cümleleri atla.
3. Her cümlede arterleri ara: LM için "sol ana koroner" ya da "lmca"; LAD bölgesi için "sol ön
inen", "lad" ve diyagonal dallar ("birinci diyagonal", "1. diyagonal", "d1", "ikinci diyagonal", "2.
diyagonal", "d2"); LCX bölgesi için "sirkumfleks", "cx", "lcx" ve obtus marjinal dallar ("birinci
obtus", "1. obtus", "om1", "ikinci obtus", "2. obtus", "om2"); RCA bölgesi için "sağ koroner",
"rca", "arka inen", "posterior desendan" ve "pda". Kısaltmaları tam kelime olarak ara. Bir cümledeki
bütün darlıkları o cümlede ilk geçen arterin bölgesine ver; arter adı geçmeyen bir cümledeki
darlıkları, arter adı geçen son cümlede ilk geçen arterin bölgesine ver.
4. Her cümledeki darlık derecelerini bul: "%80", "% 80" ya da "yüzde 80" gibi sayılar (bir aralık,
örneğin "%70-80", üst ucuyla sayılsın) ve tam kelime olarak aranan şu ifadeler: "total oklüzyon",
"tam tıkanıklık" ve "to" 100, "subtotal" 99, "kritik" 95, "ileri derecede" 80, "orta derecede" 60,
"hafif", "plak" ve "plaklı" 30. Her bölge (LM, LAD, LCX ve RCA) için en büyük darlığı sakla; darlık
bulunmayan bölgenin değeri 0 olsun. Darlıkları kategorilere ayır: 50'nin altı 0, 50-69 için 1, 70-89
için 2, 90-99 için 3, 100 için 4. Hastalıklı damar sayısını, LAD, LCX ve RCA bölgelerinden yüzde 70
ya da daha fazla darlık bulunanların sayısı olarak hesapla.
5. Her rapor için bir sonuç cümlesi kur. Cümle, hastalıklı damar sayısıyla ve "damar hastalığı"
ifadesiyle başlasın; iki noktadan sonra, LM için yüzde 50, öteki bölgeler için yüzde 70 ya da daha
fazla olan her darlık LM, LAD, LCX ve RCA sırasıyla yazılsın. Yüzde 100'lük bir darlık "LCX tıkalı"
biçiminde yazılsın. LM'de yüzde 50 ya da daha fazla darlık varsa cümle "Sol ana koroner hastalığı"
ile başlasın ve hastalıklı damar varsa ardından virgülle damar sayısı gelsin (örneğin "Sol ana
koroner hastalığı, 2 damar hastalığı: LM %60, LAD %80, RCA %90."). Anlamlı darlık yoksa cümle
"Anlamlı darlık yok." olsun.
6. Her küme ve bölge için kategorilerin kayıt sistemiyle uyum oranını ve hastalıklı damar sayısının
doğru oranını bir tablo olarak yazdır.
7. Sol ana koroner arter hastalığını (LM'de yüzde 50 ya da daha fazla darlık) iki küme için
left_main sütunuyla karşılaştır; duyarlılığı ve pozitif öngörü değerini yazdır. Kayıt sistemindeki
hastalıklı damar sayısını işlem hattının bulduğu sayıyla karşılaştıran bir çapraz tablo yazdır.
8. En az bir bölgede kategorisi yanlış olan raporları say; bunlardan ilk üçü için hasta numarasını,
iki değer kümesini ve metnin ilk 400 karakterini yazdır.
9. Epikrizlerde koroner arter hastalığının (CAD) bulunup bulunmadığına şu kuralla karar ver.
Epikrizleri Türkçe kurallara göre küçük harfe çevir (önce büyük I harfini ı, büyük İ harfini i
harfine çevir, ardından bütün harfleri küçült). Altı tanı için kullanılan kelimeler şunlardır: HF
için "kalp yetersizliği", "kalp yetmezliği", "konjestif kalp yetmezliği", "ky" ve "kky"; AF için
"atriyal fibrilasyon", "af" ve "afib"; CAD için "koroner arter hastalığı", "kah", "iskemik kalp
hastalığı", "miyokard enfarktüsü" ve "akut koroner sendrom"; HT için "hipertansiyon" ve "ht"; DM
için "diyabet", "diyabetes mellitus" ve "dm"; CKD için "kronik böbrek hastalığı", "kronik böbrek
yetmezliği", "kbh" ve "kby". Bu kelimeleri tam kelime olarak ara; uzun ifadeleri kısa olanlardan
önce ara. Öteki tanıların kelimeleri, aşağıdaki kapsamın sınırını belirlemek için gereklidir. Her
geçişin durumuna karar ver. Geçişten önce, aynı cümlede (önceki son nokta ya da iki nokta üst
üsteden sonra) "babası", "annesi", "kardeşi", "babada", "annede" ya da "soygeçmiş" varsa geçiş aile
öyküsüdür. Değilse geçişten sonraki kapsama bak: Kapsam, geçişten sonraki ilk noktada, ilk noktalı
virgülde ya da başka bir tanının bir sonraki geçişinde bitmektedir. Kapsamda "yok", "izlenmedi",
"saptanmadı", "tanımlamıyor", "dışlandı" ya da "(-)" varsa geçiş olumsuzdur; bunlar yoksa ve
kapsamda "şüphe", "olası" ya da "ön tanı" varsa geçiş olasıdır. Bu üç durumdan hiçbirinde olmayan
geçiş var durumundadır. CAD için var durumunda en az bir geçiş bulunuyorsa ya da epikrizde
klopidogrel, tikagrelor, pkg, kabg ya da stent kelimesi (ek almış hâlleri de) geçiyorsa CAD'yi var
say.
10. Her anjiyografiyi aynı hastanın epikriziyle patient_id üzerinden eşleştir. İşlem hattına göre
anlamlı darlığı olan (en az bir hastalıklı damar ya da LM'de yüzde 50 ya da daha fazla darlık),
ancak epikrizinde CAD bulunmayan hastaları say ve sayıyı n_no_cad adıyla sakla.
11. Hücrenin altında etkileşimli bir ekran kur. Ekranda üç bölüm bulunsun: İki kümedeki raporları
içeren ve ilk olarak VC-2914 numaralı hastanın raporunun seçili olduğu bir açılır liste, seçilen
raporun metnini arterler mavi, darlık dereceleri kırmızı olacak biçimde gösteren bir metin alanı ve
dört bölge için işlem hattının ve kayıt sisteminin değerlerini, ikisinden kurulan iki sonuç
cümlesiyle birlikte gösteren ikinci bir metin alanı. Başka bir rapor seçildiğinde iki metin alanı da
güncellensin.
12. Satır adları patient_id değerleri olan ve split, LM, LAD, LCX, RCA, n_vessels_found, conclusion
ve cad_summary sütunlarını içeren tabloyu report adıyla, VC-2914 numaralı hastanın sonuç cümlesini
case_conclusion adıyla sakla.
```

**Beklenen sonuç.** report tablosunda iki kümedeki 767 rapor bulunmaktadır. VC-2914 numaralı hastanın sonucu (case_conclusion) "3 damar hastalığı: LAD %95, LCX tıkalı, RCA %80." olmaktadır ve anlamlı darlığı olduğu hâlde epikrizinde koroner arter hastalığı bulunmayan hasta sayısı (n_no_cad) 35'tir. Etkileşimli ekran hücrenin altında görüntülenmektedir.

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
