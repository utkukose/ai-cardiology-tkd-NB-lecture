# Promptlarla çalışmak

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[Eğitimin ana sayfası](README.tr.md) · [Python temelleri](PYTHON_PATH.tr.md) · [Kendi verileriniz](OWN_DATA.tr.md) · [English](PROMPT_PATH.md)

Her haftanın konuları ders sayfasında anlatılmakta ve konuların uygulamaları haftanın Python Notebook'undaki duraklarda yapılmaktadır. Uygulamalarda kod ya doğrudan Python ile yazılmakta ya da hazır bir prompt (istem), yani yazılı bir talimat yardımıyla bir yapay zekâ (YZ) aracına yazdırılmaktadır. Her uygulama **Python temelleri**, **Prompt ile uygulama** ve **Hazır uygulama** olmak üzere üç bölümden oluşmaktadır. Bu rehberde, kod yazmayan ve belki de daha önce hiç YZ aracı kullanmamış katılımcılar için hazırlanan «Prompt ile uygulama» bölümü anlatılmaktadır. Bu bölümde kod bir YZ aracına yazdırılmakta, katılımcı da kodu çalıştırıp sonucu denetlemektedir. Aynı uygulamanın Python temelleri bölümünde böyle bir kodun nasıl yazıldığı öğretilmekte ([PYTHON_PATH.tr.md](PYTHON_PATH.tr.md)), Hazır uygulama bölümünde ise uygulamanın tam kodu adım adım verilmektedir.

## Bir promptun kullanımı

Ders sayfasındaki her durak kutusunda, durağın her uygulaması için uygulamanın üç bölümünü Google Colab'da açan üç düğme bulunmaktadır; **2 · Prompt ile uygulama** düğmesi Python Notebook'u bu bölümün başından açmaktadır. Kendi bilgisayarınızdaki Jupyter'de ise uygulamanın «N.M · Prompt ile uygulama» başlığını içindekiler panelinde bulabilirsiniz. Her promptla aynı biçimde çalışılmaktadır.

| Adım | Ne yapılır? |
|---|---|
| 1. Okuyunuz | Python Notebook'ta uygulamanın «Prompt ile uygulama» bölümünü açınız ve promptun neyi istediğini okuyunuz. |
| 2. Kopyalayınız ve gönderiniz | Promptu kopyalayınız ve Google Colab'daki Gemini ya da başka bir tarayıcı sekmesindeki ChatGPT, Claude, Copilot veya Gemini gibi bir YZ aracına gönderiniz. |
| 3. Çalıştırınız | YZ aracının verdiği kodu promptun altındaki boş hücreye yapıştırınız ve çalıştırınız. Kod, promptta adı geçen veriyi kendisi indirip okumaktadır. |
| 4. Denetleyiniz | Kontrol hücresini çalıştırınız. Hücre, promptta adı verilen sonuçları beklenen değerlerle karşılaştırmakta ve *Doğru* ya da *Henüz değil* yazmaktadır. |
| 5. Düzeltiniz | Kod hata verirse ya da kontrol hücresi *Henüz değil* yazarsa düzeltme promptunu hata mesajıyla ya da kontrol hücresinin metniyle birlikte YZ aracına gönderiniz. Sonuç yine doğru değilse *Hazır kod* hücresini açıp çalıştırınız. |
| 6. Açıklatınız ve kaydediniz | YZ aracından kodu sade bir dille açıklamasını isteyiniz. Kullandığınız aracı, promptun kısa bir özetini, neyin denetlendiğini ve neyin değiştirildiğini YZ kullanım günlüğüne yazınız. |

Her promptun *Hazır kod* hücresi doğru sonucu vermektedir; böylece hiçbir katılımcı takılıp kalmamakta ve durak her zaman sürdürülebilmektedir. Ardından gelen «Hazır uygulama» bölümünde ise uygulamanın tam kodu adım adım açıklanmaktadır.

## Hangi YZ aracı?

Python kodu yazabilen her YZ aracı kullanılabilmektedir; eğitimin promptları bu araçların hepsiyle çalışacak biçimde yazılmıştır.

| YZ aracı | Nerede çalışır? | Bilinmesi gerekenler |
|---|---|---|
| [Colab'da Gemini](https://developers.googleblog.com/en/new-ai-first-google-colab-now-available-to-everyone/) | Google Colab | Colab'ın içinde bulunmakta ve pencerenin üstündeki düğmesiyle açılmaktadır. Bir açıklamadan yola çıkarak kod yazabilmekte ve hataları açıklayabilmektedir. Özellikler hesaba ve bölgeye göre farklılık gösterebilmektedir. |
| ChatGPT, Claude, Copilot ya da Gemini gibi bir sohbet aracı | Web tarayıcısının ikinci bir sekmesi | Prompt sohbete yapıştırılmakta, YZ aracının verdiği kod da Python Notebook'a geri kopyalanmaktadır. |
| [Anaconda Assistant](https://docs.anaconda.com/anaconda-notebooks/local-assistant) | Anaconda Toolbox aracılığıyla Anaconda'daki JupyterLab (`conda install anaconda-toolbox`) | Bir Anaconda hesabı gerektirmektedir. Ücretsiz hesapta istek sayısı sınırlıdır. |
| [Jupyter AI](https://jupyter-ai.readthedocs.io/en/latest/) | Anaconda'daki JupyterLab | Sohbet paneli olan açık kaynaklı bir eklentidir. Bir model sağlayıcısının uygulama programlama arayüzü (API) anahtarını ya da yerel bir modeli gerektirmektedir. Sağlayıcılar kullanım için ücret alabilmektedir. |

Eğitim bu araçların hiçbirine bağlı değildir. YZ araçları sık değiştiği için her aracın kurulumunda o aracın kendi belgeleri izlenmelidir.

## Bir promptun yazılışı

Eğitimdeki bir prompt, uygulamanın tamamını numaralı adımlarla ve klinik bir dille tarif etmektedir. İlk adımda verinin indirileceği adres ve verinin saklanacağı klasör, verinin yapısıyla birlikte verilmektedir. Verinin yapısı, bir tabloda sütunlar ile bu sütunların birimleri ve kodları, bir sinyalde ise derivasyonlar ve örnekleme frekansıdır. Sonraki adımlarda her hesap formülü ve birimiyle, yazdırılacak ya da çizilecek her tablo, grafik ve değer de ayrıntılarıyla belirtilmektedir. Kontrol hücresinin denetlediği her sonuç, promptta adı verilen bir değişkende, örneğin `mean_hr` adıyla saklanmaktadır. Yararlı olduğu yerlerde prompt, kodun kendisini cevabı bilinen bir durumla sınamasını da istemektedir.

Bir YZ aracı, hata vermeden çalışan ama yanlış bir sayı üreten kod yazabilmektedir; örneğin saniye kullanılması gereken bir yerde milisaniye kullanılabilmektedir. Bu nedenle promptlarla çalışmanın en önemli parçası, her sonucun denetlenmesidir.

## Promptlar nerede?

| Hafta | Prompt dosyası | Python Notebook'taki promptlar |
|---|---|---|
| 1 | [PROMPTLAR.md](tr/hafta-01/PROMPTLAR.md) | 3 durağın 6 uygulamasının her birinde bir prompt ve haftanın projesinin promptu |
| 2 | [PROMPTLAR.md](tr/hafta-02/PROMPTLAR.md) | 3 durağın 8 uygulamasının her birinde bir prompt ve haftanın projesinin promptu |
| 3 | [PROMPTLAR.md](tr/hafta-03/PROMPTLAR.md) | 3 durağın 5 uygulamasının her birinde bir prompt ve haftanın projesinin promptu |
| 4 | [PROMPTLAR.md](tr/hafta-04/PROMPTLAR.md) | 3 durağın 7 uygulamasının her birinde bir prompt ve haftanın projesinin promptu |
| 5 | [PROMPTLAR.md](tr/hafta-05/PROMPTLAR.md) | 3 durağın 8 uygulamasının her birinde bir prompt ve haftanın projesinin promptu |
| 6 | [PROMPTLAR.md](tr/hafta-06/PROMPTLAR.md) | 3 durağın 8 uygulamasının her birinde bir prompt ve haftanın projesinin promptu |
| 7 | [PROMPTLAR.md](tr/hafta-07/PROMPTLAR.md) | 3 durağın 8 uygulamasının her birinde bir prompt ve haftanın projesinin promptu |
| 8 | [PROMPTLAR.md](tr/hafta-08/PROMPTLAR.md) | 3 durağın 8 uygulamasının her birinde bir prompt ve haftanın projesinin promptu |
| 9 | [PROMPTLAR.md](tr/hafta-09/PROMPTLAR.md) | 3 durağın 8 uygulamasının her birinde bir prompt ve haftanın projesinin promptu |
| 10 | [PROMPTLAR.md](tr/hafta-10/PROMPTLAR.md) | 3 durağın 8 uygulamasının her birinde bir prompt ve haftanın projesinin promptu |
| 11 | [PROMPTLAR.md](tr/hafta-11/PROMPTLAR.md) | 3 durağın 8 uygulamasının her birinde bir prompt ve haftanın projesinin promptu |

Bir haftanın prompt dosyasında, bütün uygulamaların promptları GitHub'da her birinin yanında bir kopyalama düğmesiyle birlikte yer almaktadır. Dosyada ayrıca haftanın projesinin promptu ve düzeltme promptu bulunmaktadır.

## Mahremiyet

Hiçbir prompta hasta verisi konmamalıdır. Buna adlar, doğum tarihleri, T.C. kimlik numaraları, hastane ve protokol numaraları, yatış tarihleri, hasta dosyalarından alınan serbest metinler ve kimlik bilgisi taşıyan görüntüler dâhildir. Eğitimin promptlarında sütun adları, birimler ve örnekleme frekansı gibi verinin yapısı tarif edilmektedir; promptlar hiçbir zaman gerçek bir hastayı tarif etmemektedir. Gerçek hasta verileri, kurumun bir bilgisayarında, kurumun kurallarına ve Kişisel Verilerin Korunması Kanunu'na (KVKK) uygun olarak işlenmelidir [1]. Promptların kişinin kendi verileriyle nasıl kullanılabileceği [OWN_DATA.tr.md](OWN_DATA.tr.md) belgesinde anlatılmaktadır. Bu kullanımda prompt yalnızca sütunları tarif etmekte, veriler ise bilgisayardan hiç çıkmamaktadır.

## YZ kullanım günlüğü ve değerlendirme

Promptlarla yazılan kod, elle yazılmış kodla aynı biçimde değerlendirilmektedir. Haftalık proje, [izlencede](SYLLABUS.tr.md#değerlendirme-ve-sertifika) anlatıldığı gibi sonuçları, yöntemleri ve bunların açıklaması, tartışması ve kayıtları üzerinden puanlanmaktadır. Her haftalık projeye, bir YZ aracının her kullanımı için bir satır içeren bir YZ kullanım günlüğü eklenmektedir. Günlüğün her satırında kullanılan araç, promptun kısa bir özeti, neyin denetlendiği ve neyin değiştirildiği yer almaktadır.

## Kaynaklar

1. Kişisel Verilerin Korunması Kanunu, Kanun No. 6698. (2016). *Resmî Gazete, 29677 (7 Nisan 2016)*. https://www.mevzuat.gov.tr/mevzuat?MevzuatNo=6698&MevzuatTur=1&MevzuatTertip=5

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
