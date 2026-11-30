<div align="center">

# Hafta 10: Klinik karar destek sistemleri (CDSS)

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği

*Sanal klinik, 10. aşama: Yatak başında karar desteği*

[Eğitimin ana sayfası](../../README.tr.md) · [İzlence](../../SYLLABUS.tr.md) · [Kurulum](../../SETUP.tr.md) · [English](../../en/week-10/README.md)

</div>

Haftaya doğrudan başlamak için **[haftanın ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html)**. Haftanın malzemeleri, konuların sırası ve haftanın projesi aşağıda yer almaktadır.

## Hafta hakkında

Bu haftada eğitimin AF modeli yatak başına ulaşmaktadır. Bir klinik karar destek sistemi (CDSS) bir modelden fazlasıdır: Kullanıcıları, iş akışındaki yeri, bir arayüzü, öteki sistemlerin okuyabildiği bir raporu, sürümleri ve kararı veren bir hekimi vardır. Haftanın ilk bölümünde bir CDSS'nin ne olduğu ve klinik iş akışına nasıl yerleştiği, MIT-BIH Atriyal Fibrilasyon Veri Tabanı'nın Holter kayıtlarında RR aralıklarından dakika dakika AF tahmin eden bir model, Streamlit ile geliştirilen bir web arayüzü, raporun HL7 FHIR kaynakları olarak yazılması ve modeli bir adresin arkasına koyan gerçek zamanlı bir tahmin API'si ele alınmaktadır. Mini projede bir EKG yüklenmekte, model tahmin etmekte, SHAP bir alarm dakikasının açıklamasını EKG şeridinin yanında göstermekte ve bir rapor üretilmektedir. Haftanın ikinci bölümünde modelin sürümlenmesi ve güncellenmesi, örnek entropisiyle kurulan 1.1 sürümü, klinik yapay zekâda insan gözetimi ve otomasyon yanlılığı, FDA De Novo ve CE MDR süreçleri ile hasta rızası ve KVKK kapsamında veri gizliliği incelenmektedir; bir YZ aracının yazdığı bir prototip de yedi soruyla denetlenmektedir. On konunun sekizi, Python Notebook'taki bir durakta Python ile adım adım ya da hazır bir prompt (istem) ile bir yapay zekâ (YZ) aracına yazdırılarak uygulanmaktadır. Haftanın projesinde sanal kliniğin telemetri servisinde bir kullanıcı test oturumu yapılmakta ve prototip bu oturumun geri bildirimiyle iyileştirilmektedir.

Oturum 4 saat sürmektedir. Haftanın projesi için yaklaşık 3 saat ayrılmalıdır.

## Malzemeler

| Malzeme | Bağlantı | Ne işe yarar? |
|---|---|---|
| **Ders sayfası** | [Ders sayfasını açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html) | Haftanın on konusunun anlatımını içermektedir. Bir konunun sonundaki kutular, o konuya ait etkileşimli lab bölümüne ve Python Notebook'taki durağa yönlendirmektedir. |
| **Etkileşimli lab** | [Etkileşimli labı açınız](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/lab.html) | Kod gerektirmeyen A-E bölümlerinden oluşmaktadır. Öz değerlendirme, yansıtma ve öğrenme günlüğü de labda yer almaktadır. |
| **Python Notebook** | [![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb)<br>[Jupyter Notebook için indiriniz (zip)](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture/raw/main/tr/hafta-10/NB10_klinik_karar_destegi.zip) | Haftanın sekiz durağı ve projesi burada çalışılmaktadır. Her durak Python temelleri, Prompt ile uygulama ve Hazır uygulama bölümlerinden oluşmaktadır. |
| **Promptlar** | [PROMPTLAR.md](PROMPTLAR.md) | Python Notebook'taki bütün prompt metinlerini ve düzeltme promptunu içermektedir. GitHub'da her promptun yanında bir kopyalama düğmesi bulunmaktadır. |
| **PDF ders notu** | [Hafta10_Ders_Notlari.pdf](Hafta10_Ders_Notlari.pdf) | Ders sayfasının yazdırılabilir biçimidir. |

## Haftanın akışı

Her konu ders sayfasında okunmakta, ardından konuya ait etkileşimli lab bölümü yapılmakta ve konu Python Notebook'taki durağında uygulanmaktadır. Her durak üç bölümden oluşmaktadır. **Python temelleri** bölümünde durağın kullandığı Python yapıları küçük örneklerle öğrenilmektedir. **Prompt ile uygulama** bölümünde uygulamanın kodu, hazırlanmış bir promptla bir YZ aracına yazdırılmaktadır. **Hazır uygulama** bölümünde ise uygulamanın tam kodu adım adım verilmektedir. Her bölüm kendi verisini indirip okuyan bir hücreyle başladığı için tek başına çalıştırılabilmektedir. 9. konu 8. durakta uygulanmaktadır. 8. ve 10. konuların durağı bulunmamaktadır: FDA De Novo ve CE MDR süreçleri ders sayfasında, bir YZ aracının yazdığı prototipin denetlenmesi ise ders sayfasında ve etkileşimli labın E bölümünde ele alınmaktadır. Etkileşimli labın D bölümü haftanın projesine aittir. Aşağıdaki süreler, haftayı kendi başına çalışan bir katılımcı içindir.

| Adım | Ders sayfası | Etkileşimli lab | Python Notebook | Süre |
|---|---|---|---|---|
| 1 | [Konu 1: CDSS nedir? Klinik iş akışına entegrasyon](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-1) | [A bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/lab.html#part-a) | **[Durak 1: Prototipin AF modeli: RR aralıklarından dakika dakika AF](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-1)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-1-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-1-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-1-app) | 45 dakika |
| 2 | [Konu 2: Streamlit ile web arayüzü geliştirme](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-2) |  | **[Durak 2: Model dosyası, parmak izi ve Streamlit ile web arayüzü](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-2)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-2-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-2-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-2-app) | 45 dakika |
| 3 | [Konu 3: HL7 FHIR standardına giriş (kavramsal)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-3) | [B bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/lab.html#part-b) | **[Durak 3: Raporun HL7 FHIR kaynakları olarak yazılması](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-3)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-3-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-3-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-3-app) | 40 dakika |
| 4 | [Konu 4: Gerçek zamanlı tahmin API'si (Flask/FastAPI)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-4) |  | **[Durak 4: Gerçek zamanlı tahmin servisi](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-4)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-4-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-4-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-4-app) | 35 dakika |
| 5 | [Konu 5: Mini proje: AF tespit CDSS: EKG yükle → model tahmin eder → SHAP açıklama gösterir → rapor üretir](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-5) |  | **[Durak 5: Mini proje: AF tespit CDSS: EKG yükle → model tahmin eder → SHAP açıklama gösterir → rapor üretir](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-5)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-5-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-5-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-5-app) | 50 dakika |
| 6 | [Konu 6: Model versiyonlama ve güncelleme stratejisi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-6) |  | **[Durak 6: Sürümler: Örnek entropisi ve 1.1 sürümü](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-6)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-6-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-6-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-6-app) | 50 dakika |
| 7 | [Konu 7: Klinik AI'da insan gözetimi (human-in-the-loop)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-7) | [C bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/lab.html#part-c) | **[Durak 7: Hekimin kararı: Alarm atakları, otomasyon yanlılığı ve karar günlüğü](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-7)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-7-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-7-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-7-app) | 40 dakika |
| 8 | [Konu 8: FDA De Novo, CE MDR süreçlerine giriş](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-8) |  |  | 20 dakika |
| 9 | [Konu 9: Hasta rızası ve veri gizliliği (KVKK)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-9) |  | **[Durak 8: Takma adlar, verilerin en aza indirilmesi ve erişim kaydı](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-8)**<br>[Python temelleri](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-8-basics) · [Prompt ile uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-8-prompt) · [Hazır uygulama](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=stop-8-app) | 40 dakika |
| 10 | [Konu 10: YZ aracının yazdığı prototipin denetlenmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#topic-10) | [E bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/lab.html#part-e) |  | 35 dakika |
| 11 | Öz değerlendirme, yansıtma ve öğrenme günlüğünün dışa aktarılması | [*Kendini sına* sekmesi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/lab.html#check) | | 20 dakika |
| | **Haftanın projesi dışında toplam** | | | **7 saat** |
| 12 | [Haftanın projesi](#haftan%C4%B1n-projesi-kullan%C4%B1c%C4%B1-test-oturumu-geri-bildirimlerle-cdss-prototipini-iyile%C5%9Ftirme) | [D bölümü](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/lab.html#part-d) | [Python Notebook'ta proje](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=project) · [Proje promptu](PROMPTLAR.md#haftan%C4%B1n-projesi-kullan%C4%B1c%C4%B1-test-oturumu-geri-bildirimlerle-cdss-prototipini-iyile%C5%9Ftirme) | yaklaşık 3 saat |

## Haftanın veri setleri

Haftada iki veri seti kullanılmaktadır. Ders sayfasında her biri bir veri kutusunda tanıtılmaktadır; ilk sütundaki adlar bu kutulara gitmektedir. AFDB kayıtları depoda saklanmamaktadır: Python Notebook 25 kaydın notasyon dosyalarını PhysioNet'ten indirmektedir (yaklaşık 2,5 MB); 5. ve 7. duraklar bunlara bir kaydın sinyal dosyasını eklemektedir (27,6 MB). Telemetri servisinin dosyaları depoda yer almaktadır (yaklaşık 13 MB).

| Veri seti | Türü ve boyutu | Kullanıldığı yer | Dosyalar | Lisans |
|---|---|---|---|---|
| [MIT-BIH Atriyal Fibrilasyon Veri Tabanı (AFDB)](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#data-afdb) | Herkese açık; 25 kişinin yaklaşık 10'ar saatlik Holter kayıtları, saniyede 250 örnekle iki EKG sinyali ve uzmanların ritim notasyonu | Konu 1-7 ve 9 (Durak 1-8) | [PhysioNet'teki sayfası](https://physionet.org/content/afdb/1.0.0/) | ODC-By 1.0 |
| [Sanal kliniğin telemetri servisi](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#data-project) | Sentetik; dört hastanın 24 saatlik vuru dosyaları, ritimlerinin zamanları ve VC-0128'in bir saatlik tek derivasyonlu EKG'si | Haftanın projesi | [ward.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/telemetry/ward.csv) · [events.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/telemetry/events.csv) · [VC-0128_ecg_1300.csv](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/veri.html?f=data/virtual-clinic/telemetry/VC-0128_ecg_1300.csv) | CC BY 4.0 |

<table>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_a_bolumu_yatak_basi.png" alt="Etkileşimli lab, A bölümü: AFDB'nin bir doğrulama kaydı için prototipin yatak başı ekranı; dakika dakika AF olasılığı, alarm atakları, bir alarm dakikasının EKG şeridi, RR aralıkları ve dört sayının katkıları. Veri: MIT-BIH AFDB, PhysioNet, ODC-By 1.0." width="100%"></td><td width="50%"><img src="ekran-goruntuleri/defter_shap_aciklama.png" alt="Python Notebook, 5. durak: 08219 kaydının yüklenen saatindeki yanlış alarm dakikası; EKG şeridi, RR aralıkları ve dört sayının log-odds değerine katkıları. Veri: MIT-BIH AFDB, PhysioNet, ODC-By 1.0." width="100%"></td></tr>
<tr><td>Etkileşimli lab, A bölümü: AFDB'nin bir doğrulama kaydı için prototipin yatak başı ekranı; dakika dakika AF olasılığı, alarm atakları, bir alarm dakikasının EKG şeridi, RR aralıkları ve dört sayının katkıları. Veri: MIT-BIH AFDB, PhysioNet, ODC-By 1.0.</td><td>Python Notebook, 5. durak: 08219 kaydının yüklenen saatindeki yanlış alarm dakikası; EKG şeridi, RR aralıkları ve dört sayının log-odds değerine katkıları. Veri: MIT-BIH AFDB, PhysioNet, ODC-By 1.0.</td></tr>
<tr><td width="50%"><img src="ekran-goruntuleri/lab_d_bolumu_kullanici_testi.png" alt="Etkileşimli lab, D bölümü: Telemetri servisinin kullanıcı testi; EKG şeridi, RR aralıkları ve açıklamasıyla gelen alarm dakikaları, gerekçeli onay ya da ret ve karar günlüğü. Sanal kliniğin sentetik verileri." width="100%"></td><td width="50%"><img src="sekiller/w10_scene.png" alt="Ders sayfası, 3B sahne: AFDB'nin 08219 kaydında atriyal erken vurulu on dakikanın RR aralıklarından geri dönüş haritası; erken vurular ayrı bulutlar oluşturmaktadır. Kararlı sinüs ritmi köşegende toplanmakta, AF ise büyük bir bulutu doldurmaktadır." width="100%"></td></tr>
<tr><td>Etkileşimli lab, D bölümü: Telemetri servisinin kullanıcı testi; EKG şeridi, RR aralıkları ve açıklamasıyla gelen alarm dakikaları, gerekçeli onay ya da ret ve karar günlüğü. Sanal kliniğin sentetik verileri.</td><td>Ders sayfası, 3B sahne: AFDB'nin 08219 kaydında atriyal erken vurulu on dakikanın RR aralıklarından geri dönüş haritası; erken vurular ayrı bulutlar oluşturmaktadır. Kararlı sinüs ritmi köşegende toplanmakta, AF ise büyük bir bulutu doldurmaktadır.</td></tr>
</table>

## Haftanın projesi: Kullanıcı test oturumu: Geri bildirimlerle CDSS prototipini iyileştirme

Sanal kliniğin 10. aşamasında AF modeli yatak başına ulaşmaktadır: Telemetri servisi, dört hastanın kaydını dakika dakika okuyan, AF yükünü ve alarm ataklarını EKG şeritleriyle gösteren ve bir kardiyolog karar verene kadar preliminary kalan bir rapor yazan bir prototip kullanmaktadır. Prototip kullanılmadan önce serviste bir kullanıcı test oturumu yapılmaktadır: Servisin kardiyoloğu prototiple gerçek görevler yapmakta, her karar gerekçesiyle birlikte karar günlüğüne yazılmakta ve prototip bu geri bildirimle iyileştirilmektedir.

> **Haftanın vakası.** VC-0128, çarpıntı nedeniyle kardiyoloji servisine yatırılan ve 24 saat telemetriyle izlenen 76 yaşında bir kadındır. Başvurudaki EKG'si sinüs ritmidir. 13:20'de servis monitörü düzensiz ve hızlı bir ritim kaydetmektedir; bu ritim 165 dakika sürmekte, 21:40'ta kısa bir atak ve 02:10'da üçüncü bir atak izlemektedir. Prototip bir AF yükü ve alarm atakları bildirmektedir. Nöbetçi kardiyolog bu mesajla ne yapmalıdır: Bu AF midir, kim ne zaman görmektedir, kayda hangi sürümle ne girmektedir ve karardan kim sorumludur? Aynı prototip servisin öteki üç hastası için de alarm vermektedir ve bu alarmların hepsi AF değildir.

<p align="center"><img src="sekiller/w10_story.png" alt="Telemetri servisinde haftanın vakası" width="100%"></p>

*Ders sayfasının [haftanın projesi bölümündeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#weekly-project) 3B animasyonda vaka adım adım izlenmektedir.*

**Ne yapılacak?** Uygulamayı Python Notebook'taki proje promptuyla ya da durakların kodlarıyla adım adım kurunuz ve çalıştırınız. Ardından [rapor şablonuyla](../sablonlar/Rapor_Sablonu.docx) yazacağınız bir ya da iki sayfalık bir raporda beş soruyu cevaplayınız: Servisin kardiyoloğu için hangi üç görevi yazdınız? Sürüm 1.0 ve 1.1 ile hekim 24 saatte kaç alarm atağı incelemektedir ve yanlış alarmların nedenleri nelerdir? VC-0128'in yüklenen saatinde ve 24 saatinde prototip ne bulmaktadır ve rapor hangi durumla, hangi sürümle kayda girmektedir? Geri bildirimden hangi iyileştirmeyi seçtiniz; doğrulama kayıtlarında, serviste ve test kayıtlarında bir kez neyi değiştirmektedir? Değişiklik kaydı kazanç ve bedel olarak neyi yazmaktadır, servis için hangi sürümü önerirsiniz ve hekimin hâlâ neyi denetlemesi gerekir? Haftanın YZ kullanım günlüğünü de rapora ekleyiniz.

**Ne teslim edilecek?** Projenin kodunu ve çıktılarını içeren Python Notebook, rapor ve YZ kullanım günlüğü teslim edilecektir.

**Prompt ve kod.** Projenin promptu [PROMPTLAR.md](PROMPTLAR.md#haftan%C4%B1n-projesi-kullan%C4%B1c%C4%B1-test-oturumu-geri-bildirimlerle-cdss-prototipini-iyile%C5%9Ftirme) dosyasında, projenin tam kodu ise Python Notebook'un sonunda, açılıp görülebilen bir hücrede yer almaktadır. [Projeyi Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=project).

**Teslim.** Haftanın projesi, 11. haftanın oturumundan önce utkukose@sdu.edu.tr ya da utkukose@gmail.com adresine e-postayla gönderilmelidir. E-postaya «Ne teslim edilecek?» başlığında sayılan dosyalar ve etkileşimli labdan dışa aktarılan öğrenme günlüğü eklenmelidir. Haftalık projeler değerlendirmenin yüzde 40'ını oluşturmaktadır; değerlendirme ölçütleri izlencede yer almaktadır.

## Öğrenme çıktıları

Haftanın sonunda katılımcıların bir klinik karar destek sistemini kullanıcıları, iş akışındaki yeri, alarmları ve bu alarmları izleyen kararla tarif edebilmeleri beklenmektedir. Bir dakikanın RR aralıklarından kalp hızını, değişim katsayısını, RMSSD ve pNN50 değerlerini ve örnek entropisini hesaplayabilmeli, kayıt düzeyinde ayrılmış verilerle bir AF modeli kurup eşiğini doğrulama kayıtlarında seçebilmeli ve olasılıkları alarm ataklarına ve bir AF yüküne dönüştürebilmelidirler. Modeli parmak iziyle birlikte bir dosyada saklayabilmeli, Streamlit ile bir web arayüzü geliştirebilmeli, raporu HL7 FHIR kaynakları olarak yazabilmeli, modeli gerçek zamanlı bir tahmin servisinin arkasına koyabilmeli ve yüklenen bir EKG'den bir alarm dakikasının SHAP açıklamasına ve rapora uzanan zinciri kurabilmelidirler. Son olarak sürümleri bir değişiklik kaydı ve bir model kartıyla yönetebilmeli, hekimi kararın merkezinde tutan bir tasarımı ve otomasyon yanlılığını açıklayabilmeli, FDA De Novo ve CE MDR süreçlerini ana hatlarıyla tarif edebilmeli, takma adlar ve verilerin en aza indirilmesiyle KVKK'nın ilkelerini uygulayabilmeli ve bir YZ aracının yazdığı bir prototipi yedi soruyla denetleyebilmelidirler.

## Oturumun eğitim akışı

Oturumun dört saati, konuların sırasını izleyen aşağıdaki plana göre işlenmektedir.

| Süre | Etkinlik |
|---|---|
| 0:00-0:10 | Sanal kliniğin bu haftaki aşaması kısaca tanıtılmaktadır. Python Notebook Google Colab'da açılmakta ve kurulum hücresi çalıştırılmaktadır. |
| 0:10-0:35 | Konu 1'de CDSS'nin tanımı, klinik iş akışına yerleşmesi ve prototipin AF modeli anlatılmaktadır. Ardından etkileşimli labın A bölümü ve 1. durak çalışılmaktadır. |
| 0:35-0:55 | Konu 2'de model dosyası, parmak izi ve Streamlit ile geliştirilen web arayüzü anlatılmaktadır. Ardından 2. durak çalışılmaktadır. |
| 0:55-1:15 | Konu 3'te HL7 FHIR kaynakları ve raporun durumu anlatılmaktadır. Ardından etkileşimli labın B bölümü ve 3. durak çalışılmaktadır. |
| 1:15-1:30 | Konu 4'te gerçek zamanlı tahmin servisi, Flask ve FastAPI anlatılmaktadır. Ardından 4. durak çalışılmaktadır. |
| 1:30-1:40 | Ara verilmektedir. |
| 1:40-2:05 | Konu 5'te EKG'nin yüklenmesinden SHAP açıklamasına ve rapora uzanan mini proje ele alınmaktadır. Ardından 5. durak çalışılmaktadır. |
| 2:05-2:30 | Konu 6'da sürümleme, güncelleme stratejisi, örnek entropisi ve 1.1 sürümü anlatılmaktadır. Ardından 6. durak çalışılmaktadır. |
| 2:30-2:55 | Konu 7'de insan gözetimi, otomasyon yanlılığı ve karar günlüğü anlatılmaktadır. Ardından etkileşimli labın C bölümü ve 7. durak çalışılmaktadır. |
| 2:55-3:10 | Konu 8'de FDA De Novo ve CE MDR süreçleri ele alınmaktadır. |
| 3:10-3:35 | Konu 9'da hasta rızası, KVKK ve takma adlar anlatılmaktadır. Ardından 8. durak çalışılmaktadır. |
| 3:35-3:50 | Konu 10'da bir YZ aracının yazdığı prototipin denetlenmesi ve haftanın makalesi ele alınmaktadır. Ardından etkileşimli labın E bölümü çalışılmaktadır. |
| 3:50-4:00 | Haftanın projesi olan telemetri servisindeki kullanıcı test oturumu ve etkileşimli labın D bölümü tanıtılmaktadır. |

## Kendi verinizle

Python Notebook, haftanın yöntemlerinin kendi biriminizde nasıl kullanılabileceğini anlatan bir bölümle sona ermektedir. Bir karar destek sistemi modelden değil karardan başlamaktadır: Çıktıyı kimin, hangi anda ve hangi ekranda aldığı, o kişinin ardından ne yapabileceği ve sıradan bir günde kaç alarm göreceği önce yazılmalıdır. Merkezi istasyonların çoğu vuru zamanlarını ya da RR aralıklarını dışa aktarabilmektedir; kurumun bilgi güvenliği kurallarına uygun olarak kimliksizleştirilen böyle bir dosya, bölümdeki hücreyle 6. durağın model dosyasının sonucunu vermektedir. Gerçek hasta verileri yalnızca kurumun bilgisayarında işlenmeli, Colab'a, başka bir bulut hizmetine ya da bir YZ aracına yüklenmemelidir. [Bölümü Python Notebook'ta açınız](https://colab.research.google.com/github/utkukose/ai-cardiology-tkd-NB-lecture/blob/main/tr/hafta-10/NB10_klinik_karar_destegi.ipynb#scrollTo=own-data).

## İsteğe bağlı araştırma ödevi

PubMed'de, 2018 ya da sonrasında yayımlanmış ve kardiyovasküler bir soru için bir yapay zekâ modelini klinik kullanıma almış, klinisyenlerin modeli nasıl kullandığını da bildirmiş bir çalışma bulunuz; modelin çıktısı bir uyarı, bir rapor, bir gösterge paneli ya da bir uygulama olabilir. Çalışmayı yarım sayfada özetleyiniz. Özette çalışmadan önceki model ve başarımı, çıktısının iş akışındaki yeri, kullanıcılar ve aldıkları eğitim, önerinin ne sıklıkla izlendiği ya da geçersiz kılındığı ve hem hastalar hem de klinisyenlerin işi için sonuçlar yer almalıdır. [Haftanın makalesindeki](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-10/ders.html#the-paper-of-the-week) üç soru özetinize yol gösterebilir. Bu ödev notlandırılmamaktadır.

## Gelecek hafta

**[Hafta 11: Final projesi ve mezuniyet](../../tr/hafta-11/README.md)**

---

<div align="center">

**Prof. Dr. Utku Köse**

Profesör, Bilgisayar Mühendisliği Bölümü, Süleyman Demirel Üniversitesi, Isparta, Türkiye<br>
Kurucu Müdür, Yapay Zekâ Uygulama ve Araştırma Merkezi (YAZEM), Süleyman Demirel Üniversitesi<br>
Bilgisayar Bilimleri Anabilim Dalı Başkanı, Bilgisayar Mühendisliği Bölümü, Süleyman Demirel Üniversitesi<br>
Diğer kurumlar: University of North Dakota (ABD), Universidad Panamericana (Meksiko, Meksika), Vel Tech University (Chennai, Hindistan)<br>
IEEE Kıdemli Üyesi, ACM Profesyonel Üyesi

[ORCID 0000-0002-9652-6415](https://orcid.org/0000-0002-9652-6415) | [utkukose.com](https://www.utkukose.com) | [github.com/utkukose](https://github.com/utkukose)

[utkukose@sdu.edu.tr](mailto:utkukose@sdu.edu.tr) | [utku.kose@und.edu](mailto:utku.kose@und.edu) | [ukose@up.edu.mx](mailto:ukose@up.edu.mx) | [utkukose@gmail.com](mailto:utkukose@gmail.com)

*İlk sürüm: Kasım 2026. İçerik CC BY 4.0, kod MIT.*

</div>
