# 6. haftanın promptları

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[6. hafta](README.md) · [English](../../en/week-06/PROMPTS.md)

Bu dosyada 6. haftanın bütün prompt (istem) metinleri bir arada verilmektedir. Bu metinler, Python Notebook'taki uygulamaların *Prompt ile uygulama* bölümlerinde yer alan promptlar, haftanın projesinin promptu ve düzeltme promptudur. Her promptla, verinin indirilmesinden sonuca kadar uygulamanın tamamı bir YZ aracına yazdırılmaktadır. GitHub'da her promptun sağ üst köşesinde bir kopyalama düğmesi bulunmaktadır.

Promptlarda hasta verisi bulunmamaktadır ve promptlara hasta verisi eklenmemelidir. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmelidir; bu veriler hiçbir zaman bir prompta, Google Colab'a ya da bir YZ aracına konmamalıdır.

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
1. Sanal kliniğin rapor arşivinin iki dosyasını,
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/
adresinden discharge_summaries.csv ve discharge_truth.csv adlarıyla indir; dosyalar varsa yeniden
indirme. İki tabloyu patient_id sütunu üzerinden birleştir. Epikrizler text_tr sütunundadır; HF, AF,
CAD, HT, DM ve CKD sütunları kayıt sistemindeki altı tanıyı 1 ya da 0 olarak, split sütunu ise
kümeyi (training, validation, test, external) vermektedir.
2. Metinleri Türkçe kurallarla küçük harfe çeviren bir fonksiyon yaz: Önce I harfini ı ile, İ
harfini i ile değiştir, sonra lower() çağır.
3. Altı tanının kelimelerini tam kelime olarak ara: HF için "kalp yetersizliği", "kalp yetmezliği",
"konjestif kalp yetmezliği", "ky", "kky"; AF için "atriyal fibrilasyon", "af", "afib"; CAD için
"koroner arter hastalığı", "kah", "iskemik kalp hastalığı", "miyokard enfarktüsü", "akut koroner
sendrom"; HT için "hipertansiyon", "ht"; DM için "diyabet", "diyabetes mellitus", "dm"; CKD için
"kronik böbrek hastalığı", "kronik böbrek yetmezliği", "kbh", "kby".
4. Her geçişin durumuna karar ver. Geçişten sonraki kapsam ilk nokta, ilk noktalı virgül ya da başka
bir tanının bir sonraki geçişiyle bitmektedir; kapsamda "yok", "izlenmedi", "saptanmadı",
"tanımlamıyor", "dışlandı" ya da "(-)" varsa geçiş olumsuzdur, "şüphe", "olası" ya da "ön tanı"
varsa olasıdır. Geçişin cümlesinde, geçişten önce "babası", "annesi", "kardeşi", "babada", "annede"
ya da "soygeçmiş" varsa geçiş aile öyküsüdür. Geçişlerinden en az biri bu üç durumun hiçbirinde
değilse tanıyı var say.
5. Ek kanıtları kullan: Furosemid ya da sakubitril HF'yi; apiksaban, rivaroksaban, edoksaban ya da
dabigatran AF'yi; klopidogrel, tikagrelor, pkg, kabg ya da stent CAD'yi; amlodipin ya da
hidroklorotiyazid HT'yi; metformin, gliklazid, insülin ya da sitagliptin DM'yi göstermektedir.
"egfr" kelimesinden sonraki ilk sayı 60'ın altındaysa CKD'yi, "hba1c" kelimesinden sonraki ilk sayı
(virgüllü olabilir) 6,5 ya da üzerindeyse DM'yi var say.
6. Kuralı test ve external kümelerine uygula. Her küme için her tanının duyarlılığını, pozitif
öngörü değerini ve F1 değerini bir tablo olarak yazdır; altı F1 değerinin ortalamasını macro_f1_a
(test, A hastanesi) ve macro_f1_b (external, B hastanesi) adlarıyla sakla.
```

**Beklenen sonuç.** Altı tanının makro F1 değeri A hastanesinin test kümesinde (macro_f1_a) ve B hastanesinde (macro_f1_b) en az 0,95'tir; dersin kuralı 0,980 ve 0,985 değerlerine ulaşmaktadır.

### Uygulama 1.2: TF-IDF, lojistik regresyon ve kelime vektörleri

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-1-2-prompt) · [Ders sayfasında Konu 2](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-2)

#### Prompt 1.2: Epikrizlerden öğrenen bir model: TF-IDF ve lojistik regresyon

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal kliniğin rapor arşivinin discharge_summaries.csv ve discharge_truth.csv dosyalarını
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/
adresinden indir (dosyalar varsa yeniden indirme) ve patient_id sütunu üzerinden birleştir.
Epikrizler text_tr sütunundadır; HF, AF, CAD, HT, DM ve CKD sütunları altı tanıyı 1 ya da 0 olarak,
split sütunu kümeyi (training, validation, test, external) vermektedir.
2. scikit-learn'ün TfidfVectorizer sınıfını Türkçe küçük harf fonksiyonuyla (önce I → ı ve İ → i,
sonra lower()), token_pattern=r"(?u)\b\w+\b", ngram_range=(1, 2), min_df=2 ve sublinear_tf=True ile
training epikrizlerinde eğit; öteki kümeleri yalnızca dönüştür.
3. Her tanı için bir LogisticRegression(C=10, max_iter=2000) eğit. Eşiği 0,05'ten 0,95'e kadar 0,05
adımlı değerler arasından, validation kümesindeki F1 değerini en yüksek yapan değer olarak seç.
4. Seçilen eşiklerle test (A hastanesi) ve external (B hastanesi) kümelerinde her tanının F1
değerini yazdır; altı F1 değerinin ortalamasını macro_f1_a ve macro_f1_b adlarıyla sakla. Terim
sayısını n_terms adıyla sakla.
5. AF, HT ve CKD modellerinin ağırlığı en büyük sekiz terimini yatay çubuk grafikleriyle göster.
```

**Beklenen sonuç.** Vektörleştiricide 3.500 ile 4.200 arasında terim bulunmaktadır (n_terms; dersin kodunda 3.887). Makro F1 değeri A hastanesinde en az 0,95'tir, B hastanesinde ise bundan en az 0,1 düşüktür (dersin kodunda 0,990 ve 0,708).

### Uygulama 1.3: Hugging Face Hub'dan BERT ve BioBERT

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-1-3-prompt) · [Ders sayfasında Konu 3](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-3)

#### Prompt 1.3: İki dil modelinin yapılandırması ve token'ları

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal kliniğin epikrizlerini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
adresinden indir (dosya varsa yeniden indirme) ve keep_default_na=False ile oku. Türkçe epikrizler
text_tr, A hastanesinin İngilizce sürümleri text_en, kümeler split sütunundadır.
2. Hugging Face Hub'dan transformers paketiyle iki modelin yapılandırmasını (AutoConfig),
tokenizer'ını (AutoTokenizer) ve modelini (AutoModel) yükle: "dmis-lab/biobert-base-cased-v1.2"
(tokenizer için do_lower_case=False) ve "ytu-ce-cosmos/turkish-tiny-bert-uncased".
3. İki modelin katman sayısını, vektör boyunu, dikkat başı sayısını, ileri beslemeli katmanın
genişliğini, sözlüğünün büyüklüğünü ve parametre sayısını bir tablo olarak yazdır. Parametre
sayılarını n_params_bio ve n_params_tr adlarıyla sakla.
4. split değeri test olan ilk 200 epikrizde, kelime başına düşen token sayısının ortalamasını
hesapla; kelimeleri, Türkçe küçük harfe çevrilmiş (önce I → ı ve İ → i, sonra lower()) metindeki
harf ve rakam dizileri olarak say. BioBERT için İngilizce ve Türkçe metinleri yazıldıkları gibi,
Türkçe model için Türkçe metinleri Türkçe küçük harfe çevirerek kullan. Sonuçları pieces_bio_en,
pieces_bio_tr ve pieces_tr_tr adlarıyla sakla.
5. "Kalp yetmezliğinin nedeni koroner arter hastalığıdır." cümlesinin iki modelin tokenizer'ıyla
bölünmüş hâlini yazdır.
```

**Beklenen sonuç.** BioBERT'in 108.310.272, Türkçe modelin 4.575.104 parametresi bulunmaktadır (n_params_bio, n_params_tr). BioBERT Türkçe bir kelimeyi Türkçe modelden daha çok parçaya bölmektedir (pieces_bio_tr ve pieces_tr_tr; yaklaşık 3,4 ve 2,1).

## Durak 2: Türkçe dil modeli, NER ve tanı çıkarımı

### Uygulama 2.1: Türkçe bir dil modeli: Token'lar ve maskeli dil modeli

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-2-1-prompt) · [Ders sayfasında Konu 4](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-4)

#### Prompt 2.1: Türkçe modelin token'ları ve maskeli dil modeli

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Sanal kliniğin epikrizlerini
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_summaries.csv
adresinden indir (dosya varsa yeniden indirme) ve keep_default_na=False ile oku. Türkçe epikrizler
text_tr, kümeler split sütunundadır; training ve test A hastanesine, external B hastanesine aittir.
2. Hugging Face Hub'dan "ytu-ce-cosmos/turkish-tiny-bert-uncased" modelinin tokenizer'ını yükle.
3. training ve external kümelerinin epikrizlerini üç biçimde tokenize et: Yazıldığı gibi, Python'un
lower() metoduyla ve Türkçe küçük harfle (önce I → ı ve İ → i, sonra lower()). Her biçim ve küme
için epikriz başına token sayısının ortalamasını ve bilinmeyen token'ların ([UNK]) yüzdesini, [CLS]
ve [SEP] dışarıda bırakılarak bir tablo olarak yazdır. Yazıldığı gibi biçimdeki yüzdeleri unk_raw_a
ve unk_raw_b, Türkçe küçük harfle olanları unk_tr_a ve unk_tr_b adlarıyla sakla.
4. Aynı modeli transformers'ın pipeline("fill-mask", model=...) fonksiyonuyla yükle ve "hastanın kan
[MASK] yüksekti.", "hasta [MASK] ağrısı yakınmasıyla başvurdu." ve "taburcu tedavisi: [MASK] 40 mg."
cümleleri için en olası beş token'ı olasılıklarıyla yazdır.
```

**Beklenen sonuç.** Türkçe küçük harfle iki hastanede de bilinmeyen token kalmamaktadır (unk_tr_a ve unk_tr_b sıfırdır). Metin yazıldığı gibi verildiğinde bilinmeyen token'ların oranı A hastanesinde en az yüzde 5'tir ve B hastanesinde daha yüksektir (unk_raw_a ve unk_raw_b; yaklaşık yüzde 12,6 ve 19,5).

### Uygulama 2.2: Varlıklar için ince ayar: Tanı, ilaç ve işlem

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-2-2-prompt) · [Ders sayfasında Konu 5](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-5)

#### Prompt 2.2: Varlıklar için modele ince ayar

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1.
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/
adresinden discharge_summaries.csv ve discharge_entities.csv dosyalarını indir (dosyalar varsa
yeniden indirme). Epikrizler text_tr, kümeler split sütunundadır (training ve test A hastanesine,
external B hastanesine aittir). Varlık dosyasında her varlık için patient_id, language, start, end
ve label (DIAG, DRUG ya da PROC) bulunmaktadır; language değeri tr olan satırları kullan. start ilk
karakterin, end son karakterden sonraki karakterin konumudur.
2. Hugging Face Hub'dan "ytu-ce-cosmos/turkish-tiny-bert-uncased" modelinin tokenizer'ını ve
AutoModelForTokenClassification ile yedi etiketli bir modelini yükle: O, B-DIAG, I-DIAG, B-DRUG,
I-DRUG, B-PROC, I-PROC.
3. Her epikrizi Türkçe küçük harfe çevir (önce I → ı ve İ → i, sonra lower(); bu işlem konumları
korumaktadır) ve return_offsets_mapping=True ile en fazla 384 token'a böl. Bir token, ilk karakteri
bir varlığın içindeyse o varlığın türünü almaktadır: Varlığın ilk karakteriyle başlıyorsa B-,
başlamıyorsa I-. Özel token'lara -100 ver.
4. Seed değerini 2026 yaparak modele training epikrizleriyle 4 epoch boyunca, karıştırılmış 16
epikrizlik gruplar hâlinde, AdamW ve 0,0003 öğrenme hızıyla ince ayar yap.
5. test ve external epikrizlerini etiketle, her varlığın token'larını bir karakter parçasına
(başlangıç, bitiş, tür) birleştir ve varlıkların kesinliğini, duyarlılığını ve F1 değerini tam
eşleşmeye göre hesapla: Tahmin edilen bir varlık, türü, başlangıcı ve bitişi açıklanmış bir varlıkla
aynıysa doğrudur. İki kümenin F1 değerlerini türlere göre ve bütün varlıklar için yazdır; bütün
varlıkların F1 değerlerini ner_f1_a ve ner_f1_b adlarıyla sakla.
```

**Beklenen sonuç.** İnce ayar yapılmış modelin varlık F1 değeri A hastanesinin test kümesinde (ner_f1_a) en az 0,90'dır ve B hastanesindeki değer (ner_f1_b) bundan düşüktür.

### Uygulama 2.3: Mini proje: NER işlem hattıyla STEMI, AF ve kalp yetersizliği

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-2-3-prompt) · [Ders sayfasında Konu 6](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-6)

#### Prompt 2.3: Varlıklardan STEMI, AF ve kalp yetersizliği

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Prompt 2.2'deki modeli 1-4. adımlardaki gibi kur ve eğit; modelle test ve external kümelerinin
epikrizlerindeki varlıkları (başlangıç, bitiş, tür) bul. Ayrıca
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/discharge_truth.csv
dosyasını indir ve patient_id üzerinden epikrizlerle birleştir; STEMI, AF ve HF sütunları kayıt
sistemindeki tanıları 1 ya da 0 olarak vermektedir.
2. Her DIAG varlığını Prompt 1.1'deki kelime listelerine göre bir tanıya bağla: Varlığın metni bir
listenin kelimesini tam kelime olarak içeriyorsa o tanıyı, içermiyorsa difflib.SequenceMatcher ile
en benzer kelimenin tanısını ver (benzerlik en az 0,8 olmalıdır; değilse varlığı atla). Her varlığın
durumunu Prompt 1.1'deki kapsam kuralıyla belirle.
3. AF'yi, durumu var olan bir AF varlığı ya da apiksaban, rivaroksaban, edoksaban veya dabigatran
içeren bir DRUG varlığı varsa; HF'yi, durumu var olan bir HF varlığı ya da furosemid veya sakubitril
içeren bir DRUG varlığı varsa var say. STEMI'yi, metni "akut koroner sendrom" ya da "aks" olan ve
durumu var olan bir varlık bulunuyorsa ve Türkçe küçük harfle epikriz "st yükselmesi" ifadesini
içeriyorsa var say.
4. Her küme ve üç tanı için tanılı hasta sayısını, duyarlılığı, pozitif öngörü değerini ve F1
değerini bir tablo olarak yazdır ve tabloyu mini_table adıyla sakla. STEMI'nin test ve external
kümelerindeki F1 değerlerini f1_stemi_a ve f1_stemi_b, AF'nin external kümesindeki F1 değerini
f1_af_b adıyla sakla.
```

**Beklenen sonuç.** STEMI'nin F1 değeri A hastanesinde (f1_stemi_a) ve AF'nin F1 değeri B hastanesinde (f1_af_b) en az 0,90'dır; B hastanesinde STEMI'nin F1 değeri (f1_stemi_b) 0,5'in altındadır.

## Durak 3: Raporların özetlenmesi ve çalışma uygunluğu

### Uygulama 3.1: Anjiyografi raporlarının özeti: Damar, darlık ve sonuç

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-3-1-prompt) · [Ders sayfasında Konu 7](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-7)

#### Prompt 3.1: Anjiyografi raporlarından bölge tablosu ve sonuç

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1.
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/
adresinden angiography_reports.csv ve angiography_truth.csv dosyalarını indir (dosyalar varsa
yeniden indirme), keep_default_na=False ile oku ve patient_id üzerinden birleştir. Raporlar text_tr,
kümeler split sütunundadır; max_LM, max_LAD, max_LCX ve max_RCA her bölgenin en büyük darlığını
yüzde olarak, n_vessels hastalıklı damar sayısını vermektedir.
2. Bir raporu, ardından bir boşluk ve büyük harf ya da rakam gelen noktalardan cümlelere böl ve her
cümleyi Türkçe küçük harfe çevir (önce I → ı ve İ → i, sonra lower()). "endikasyon", "öykü", "sol
ventrikülografi", "sv:", "girişim" ya da "işlem" ile başlayan cümleleri atla.
3. Her cümlede arterleri ara: LM için "sol ana koroner" ya da "lmca"; LAD bölgesi için "sol ön
inen", "lad", diyagonal dallar (d1, d2, "birinci diyagonal", "ikinci diyagonal"); LCX bölgesi için
"sirkumfleks", "cx", "lcx", obtus marjinal dallar (om1, om2); RCA bölgesi için "sağ koroner", "rca",
"arka inen", "posterior desendan", "pda". Kısaltmaları tam kelime olarak ara. Arter adı geçmeyen bir
cümle, önceki cümlede ilk geçen artere aittir.
4. Her cümledeki darlık derecelerini oku: "%80" ya da "yüzde 80" gibi sayılar (bir aralık, örneğin
"%70-80", üst ucuyla sayılır) ve kelimeler: "total oklüzyon", "tam tıkanıklık" ve "to" 100,
"subtotal" 99, "kritik" 95, "ileri derecede" 80, "orta derecede" 60, "hafif", "plak" ve "plaklı" 30.
Her bölge için en büyük darlığı sakla.
5. test kümesindeki her rapor için kategorileri (50'nin altı 0, 50-69 için 1, 70-89 için 2, 90-99
için 3, 100 için 4) kayıt sisteminin kategorileriyle bölge bölge karşılaştır ve uyum oranlarını
yazdır. Hastalıklı damar sayısını (LAD, LCX ve RCA'dan yüzde 70 ya da daha fazla darlığı olanlar)
n_vessels ile karşılaştır ve doğru oranını nv_acc_a adıyla sakla.
6. VC-2464 numaralı hasta için "2 damar hastalığı: LAD %95, RCA %75." biçiminde bir sonuç cümlesi
kur ve conclusion_case adıyla sakla: Hastalıklı damar sayısı, ardından LM için yüzde 50, öteki
bölgeler için yüzde 70 ya da daha fazla olan her darlık; yüzde 100'lük bir darlık "LCX tıkalı"
biçiminde yazılmalıdır. LM'de yüzde 50 ya da daha fazla darlık varsa cümle "Sol ana koroner
hastalığı" ile başlamalıdır.
```

**Beklenen sonuç.** Hastalıklı damar sayısı A hastanesinin test raporlarının en az yüzde 90'ında doğrudur (nv_acc_a; dersin kodunda yüzde 95,9) ve VC-2464 numaralı hastanın sonucu (conclusion_case) LAD ve RCA'yı içermektedir.

### Uygulama 3.2: Bir eğitim çalışması için arşivin taranması

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=stop-3-2-prompt) · [Ders sayfasında Konu 8](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-06/ders.html#topic-8)

#### Prompt 3.2: Bir eğitim çalışmasının beş ölçütü

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1.
https://raw.githubusercontent.com/utkukose/ai-cardiology-tkd-NB-lecture/main/data/virtual-clinic/reports/
adresinden discharge_summaries.csv ve discharge_truth.csv dosyalarını indir (dosyalar varsa yeniden
indirme), keep_default_na=False ile oku ve patient_id üzerinden birleştir. Epikrizler text_tr,
kümeler split sütunundadır; kayıt sistemine göre HF kalp yetersizliğini (1 ya da 0), lvef ejeksiyon
fraksiyonunu, age yaşı, egfr eGFR değerini, main_diagnosis ana tanıyı (akut koroner sendrom için
"ACS") vermektedir.
2. Bir eğitim çalışmasının beş ölçütünü Türkçe küçük harfe çevrilmiş (önce I → ı ve İ → i, sonra
lower()) her epikrizden çıkar. Kalp yetersizliği: Prompt 1.1'deki kurala göre HF var. Ejeksiyon
fraksiyonu: "ejeksiyon fraksiyonu" ya da "ef" ifadesinden sonra gelen "%" ve sayı; sayı 40 ya da
daha küçükse ölçüt karşılanır. Yaş: "yaşında" ya da tam kelime "y" ile biten ilk sayı; 18 ile 85
arasındaysa (uçlar dahil) ölçüt karşılanır. eGFR: "egfr" kelimesinden sonraki ilk sayı 30'un
altındaysa dışlama ölçütü karşılanır. Akut koroner sendrom: "akut koroner sendrom" ya da tam kelime
"aks" geçişlerinden biri Prompt 1.1'deki durum kuralına göre var durumundaysa dışlama ölçütü
karşılanır.
3. Bir hasta, üç dahil etme ölçütünü karşılıyor ve iki dışlama ölçütünün hiçbirini karşılamıyorsa
çalışmaya uygundur. Kayıt sistemine göre uygunluğu aynı ölçütlerle hesapla: HF 1, lvef en fazla 40,
age 18-85, egfr 30 ya da üstü ve main_diagnosis ACS değil.
4. test ve external kümeleri için her ölçütün kayıt sistemiyle uyum oranını ve uygunluk kararının
duyarlılığını ve pozitif öngörü değerini yazdır. Duyarlılıkları se_a ve se_b, pozitif öngörü
değerlerini ppv_a ve ppv_b adlarıyla sakla.
```

**Beklenen sonuç.** Uygunluk kararının duyarlılığı ve pozitif öngörü değeri iki hastanede de en az 0,90'dır (se_a, se_b, ppv_a ve ppv_b); dersin kodunda dördü de 1,0'dır.

## Haftanın projesi: Anjiyografi raporlarında darlık ve damar

[Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-06/NB06_klinik_metin_madenciligi.ipynb#scrollTo=project)

```text
Python ile tek bir kod hücresinde çalışan bir uygulama yaz.
1. Prompt 3.1'deki işlem hattını 1-4. adımlardaki gibi kur ve test ile external kümelerindeki her
rapora uygula; her rapor için dört bölgenin en büyük darlığını, hastalıklı damar sayısını ve Prompt
3.1'deki sonuç cümlesini sakla.
2. Her küme ve bölge için kategorilerin kayıt sistemiyle uyum oranını ve hastalıklı damar sayısının
doğru oranını bir tablo olarak yazdır.
3. Sol ana koroner arter hastalığını (LM'de yüzde 50 ya da daha fazla darlık) iki küme için kayıt
sisteminin left_main sütunuyla karşılaştır; duyarlılığı ve pozitif öngörü değerini yazdır. Kayıt
sisteminin hastalıklı damar sayısını işlem hattınınkiyle karşılaştıran bir çapraz tablo yazdır.
4. En az bir bölgesinin kategorisi yanlış olan raporları say; ilk üçünün hasta numarasını, iki değer
kümesini ve metninin ilk 400 karakterini yazdır.
5. Prompt 1.1'deki kuralı discharge_summaries.csv dosyasındaki epikrizlere uygula ve her
anjiyografiyi aynı hastanın epikriziyle patient_id üzerinden birleştir. İşlem hattına göre anlamlı
darlığı olan (en az bir hastalıklı damar ya da LM'de yüzde 50 ya da daha fazla darlık) ama
epikrizinde koroner arter hastalığı (CAD) bulunmayan hastaları say ve sayıyı n_no_cad adıyla sakla.
6. ipywidgets ile bir ekran kur: VC-2914 ile başlayan, iki kümenin raporlarını içeren bir Dropdown;
seçilen raporun metnini arterleri mavi, darlık derecelerini kırmızı renkle gösteren bir HTML
bileşeni; dört bölge için işlem hattının ve kayıt sisteminin değerlerini ve iki sonuç cümlesini
gösteren ikinci bir HTML bileşeni. Başka bir rapor seçildiğinde iki bileşeni observe ile güncelle.
Output bileşenini kullanma.
7. İndeksi patient_id olan ve split, LM, LAD, LCX, RCA, n_vessels_found, conclusion ve cad_summary
sütunlarını içeren tabloyu report adıyla, VC-2914'ün sonuç cümlesini case_conclusion adıyla sakla.
```

**Beklenen sonuç.** report tablosunda iki kümenin 767 raporu bulunmaktadır. VC-2914 numaralı hastanın sonucu (case_conclusion) "3 damar hastalığı: LAD %95, LCX tıkalı, RCA %80." olmaktadır ve anlamlı darlığı olduğu hâlde epikrizinde koroner arter hastalığı bulunmayan hasta sayısı (n_no_cad) 35'tir. Arşivin ekranı hücrenin altında görüntülenmektedir.

## Düzeltme promptu

Bir promptla yazdırılan kod hata verirse ya da kontrol hücresi *henüz değil* yazarsa aşağıdaki metni YZ aracına gönderiniz. Köşeli parantezin yerine hata mesajının tamamını ya da kontrol hücresinin yazdığı metni yapıştırınız.

```text
Yazdığın kod beklenen sonucu vermedi: [hata mesajı ya da kontrol hücresinin metni]. Sorunun nedenini
iki cümleyle açıkla ve kodun tamamını düzeltilmiş hâliyle yeniden yaz.
```

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
