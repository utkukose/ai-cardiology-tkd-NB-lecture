# Final projesi

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · Hafta 11

[Eğitim ana sayfası](../../README.tr.md) · [İzlence](../../SYLLABUS.tr.md) · [English](../../en/final-project/README.md)

## Amaç

Final projesinde, eğitimde anlatılan yöntemler katılımcının kendi klinik çalışmasından gelen bir soruya uygulanmaktadır. Katılımcı, bir klinik sorudan, verilerden, bir model ya da analizden, modelin kararlarının açıklamasından ve klinik değerlendirme için bir plandan oluşan uçtan uca bir işlem hattı kurmaktadır. Proje, 11. haftanın oturumunda 5-7 dakikada sunulmakta ve değerlendirmenin yüzde 40'ını oluşturmaktadır. Proje tek başına ya da iki üç katılımcılık bir grupla yapılabilir.

## Seçenekler

Final projesi için yedi seçenek bulunmaktadır. A-F seçeneklerinde sentetik ya da açık veriler, G seçeneğinde ise katılımcının kurumuna ait veriler kullanılmaktadır. Tablonun son sütununda, başlangıç kodunu veren Python Notebook'ların haftaları gösterilmiştir.

| Seçenek | Soru | Veriler | Başlangıç noktası |
|---|---|---|---|
| A. EKG | 12 derivasyonlu EKG'lerde bir ritim ya da iskemi sorusu | Sanal klinik, PTB-XL ya da PhysioNet/Computing in Cardiology Challenge 2020 | 1. ve 5. haftalar |
| B. Risk | Klinik değişkenlerle kurulan ve öngörülerini açıklayan bir risk modeli | Sanal klinik ya da UCI Heart Disease | 2. ve 9. haftalar |
| C. Görüntüleme | Ekokardiyogramların ya da kardiyak manyetik rezonans görüntülerinin sınıflandırılması ya da segmentasyonu | Sanal klinik ya da açık bir görüntüleme veri seti | 3., 4. ve 7. haftalar |
| D. Metin | Klinik raporlardan bilgi çıkarımı | Sanal klinikteki sentetik raporlar | 6. hafta |
| E. Füzyon | Aynı hastaların farklı türdeki verilerini birleştiren bir model | Sanal klinik | 8. hafta |
| F. Karar desteği | Açıklamalar ve bir kullanıcı testi içeren bir klinik karar destek sistemi prototipi | Yukarıdakilerden herhangi biri | 9. ve 10. haftalar |
| G. Kendi sorusu | Katılımcının kliniğinden bir soru | Kurum izniyle ve gerektiğinde etik kurul onayıyla kurum verileri | Herhangi bir hafta |

Kurum verileri yalnızca kurumdaki bir bilgisayarda, Kişisel Verilerin Korunması Kanunu'na (KVKK) uygun olarak işlenmelidir. Bu veriler hiçbir zaman Google Colab gibi bulut tabanlı bir ortama ya da bir yapay zekâ (YZ) sohbetine aktarılmamalı, raporda da yalnızca toplu sonuçlar gösterilmelidir.

## Ne teslim edilecek?

Teslim dört öğeden oluşmaktadır. Birinci öğe olan rapor dört ile altı sayfa arasında olmalı ve [rapor şablonuyla](../sablonlar/Rapor_Sablonu.docx) yazılmalıdır. Raporda klinik soru, veriler ve kaynakları, yöntemler, belirsizlik ölçüsüyle birlikte sonuçlar, modelin açıklaması, sınırlılıklar ve klinik değerlendirme için bir plan yer almalıdır. Rapor, "Klinik pratiğimde yapay zekâyı nasıl kullanacağım?" başlıklı yarım sayfalık kişisel bir eylem planıyla sona ermelidir. İkinci öğe olan Python Notebook ya da kod parçaları, rapordaki her sonucu yeniden üretebilmelidir. Üçüncü öğe olan YZ kullanım günlüğünde bir YZ aracının her kullanımı kaydedilmektedir. Teslimin son öğesi ise sunumun slaytlarıdır.

## Önerilen ara aşamalar

| Hafta | Ara aşama |
|---|---|
| 6 | Seçeneğin belirlenmesi ve e-postayla gönderilen bir paragraflık öneri |
| 9 | Verilerin hazırlanması ve ilk sonuç |
| 10 | Modelin açıklaması ve sunumun taslağı |
| 11 | Oturumda sunum; raporun ve kodun bir hafta içinde gönderilmesi |

## Değerlendirme ölçütleri

Jüri, projeyi aşağıdaki ölçütlerle 100 puan üzerinden değerlendirmektedir. Katılımcılar da sunumları değerlendirmekte, jüri de bu değerlendirmeyi dikkate almaktadır.

| Ölçüt | Puan |
|---|---|
| Klinik soru: Açık, önemli ve verilerle cevaplanabilir | 15 |
| Veriler: Kaynak, nitelik, hazırlık ve koruma | 15 |
| Yöntemler: Eğitimde anlatılan yöntemlerin doğru kullanımı ve sağlam bir doğrulama | 25 |
| Sonuçlar: Doğru, bir belirsizlik ölçüsüyle verilmiş ve bir referansla karşılaştırılmış | 15 |
| Açıklama ve sınırlılıklar: Modelin neyi kullandığı, nerede yanıldığı ve klinik değerlendirmenin neyi gerektirdiği | 15 |
| Sunum ve yeniden üretilebilirlik: Açık bir sunum, sonuçları yeniden üreten bir Python Notebook ve eksiksiz bir YZ kullanım günlüğü | 15 |

## Başlangıç kodu

Her seçenek, seçenekler tablosunda adı geçen haftaların Python Notebook'ları üzerine kurulmaktadır. [11. haftanın Python Notebook'unda](../hafta-11/NB11_final_projesi_atolyesi.ipynb), B seçeneğine ait bir final projesi Cleveland verisi üzerinde, sorusundan sunumuna kadar adım adım yürütülmektedir. Python Notebook'un sekiz durağı sırasıyla soruyu ve verinin denetimini, referansı ve modelin seçimini, girdilerin katkılarıyla birlikte modelin eğitimini, kalibrasyonu ve dışlama eşiğini, tek bir fonksiyonda toplanan bütün projeyi, sunumu, jürinin rubriğini ve sertifikanın koşullarını izlemektedir. 5. durak final projesinin araç kutusunu, yani `final_project/code/project_tools.py` dosyasını yazmaktadır. Dosyadaki `run_pipeline` fonksiyonu örnek projenin tamamını veriden sonuçlar tablosuna kadar çalıştırmaktadır; `gain_interval` ve `wilson` fonksiyonlarıyla ise 11. haftanın iki denetimi her seçeneğin modeli için yapılabilmektedir: Bir referansa göre kazancın bootstrap aralığı ve duyarlılık ya da negatif öngörü değeri gibi bir oranın Wilson aralığı. Sonuçlar seed değeri ve paket sürümleriyle birlikte kaydedilmektedir. Python Notebook'taki haftanın projesi tek sayfalık şekli, bir hastanın vakasını ve kişisel eylem planını bir araya getirmekte; son bölüm ise kişinin kendi CSV dosyasını bir model kurulmadan önce denetlemektedir. [11. haftanın ders sayfasında](https://utkukose.github.io/ai-cardiology-tkd-NB-lecture/tr/hafta-11/ders.html) aynı proje adım adım izlenmektedir. Haftanın etkileşimli labında final projesinin kanvası, Riley ve ark.'nın ölçütlerine göre modelin ihtiyaç duyduğu veri, manuel bootstrap, rubrik ve sunum için süre ölçerle birlikte klinik değerlendirmenin planlayıcısı ve bir YZ aracıyla yazılmış bir final projesinin denetlenmesi yer almaktadır.

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İlk sürüm: Kasım 2026 · İçerik CC BY 4.0, kod MIT.*
