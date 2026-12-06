# Kurulum

**Python ile Yapay Zekâ Eğitimi: Kardiyologlar için Uygulamalı Eğitim Programı**<br>
Türk Kardiyoloji Derneği · İlk sürüm: Kasım 2026

[Eğitim ana sayfası](README.tr.md) · [English](SETUP.md)

Eğitimdeki her Python Notebook, aynı verilerle ve aynı sonuçlarla iki ortamda çalışabilmektedir. Bu ortamlardan tercih ettiğinizi kullanabilirsiniz; ortamı haftadan haftaya değiştirmek de mümkündür. Python Notebook'taki uygulama duraklarının her uygulamasında kodu, hazır bir prompt (istem) yardımıyla bir yapay zekâ (YZ) aracı yazabilir. Uygulamanın Python temelleri bölümünde bu kodun nasıl yazılacağı öğretilir; hazır uygulama bölümünde ise eksiksiz program yer alır.

| | Google Colab | Kendi bilgisayarınızda Jupyter (Anaconda) |
|---|---|---|
| Neye ihtiyaç var? | Bir Google hesabı ve bir web tarayıcısı | Windows, macOS ya da Linux yüklü, yaklaşık 5 GB boş alanı olan bir bilgisayar |
| Kurulum | Yok | 1. haftadan önce bir kez, yaklaşık 20 dakika |
| Python Notebook nasıl açılır? | Ders sayfasında bir uygulama durağının düğmeleriyle ya da hafta sayfasındaki Colab bağlantısıyla | Hafta sayfasındaki **Jupyter Notebook için indiriniz (zip)** bağlantısıyla ya da ders klasörünün tamamıyla |
| Promptlar için YZ aracı | Gemini yerleşiktir | Tarayıcıdaki herhangi bir YZ aracı; Jupyter içinde Anaconda Assistant ya da Jupyter AI |
| Gerçek hasta verileri | Hiçbir zaman kullanılmamalıdır | Yalnızca kurumdaki bir bilgisayarda ve kurum kurallarına uygun olarak kullanılmalıdır |

## A seçeneği: Google Colab

1. Haftanın ders sayfasında bir uygulama durağında bir uygulamanın üç düğmesinden birine basınız; her düğme Python Notebook'u Colab'da uygulamanın ilgili bölümünden açmaktadır. Hafta sayfasında da Python Notebook'u Colab'da açan bir bağlantı bulunmaktadır.
2. Bir Google hesabıyla giriş yapınız ve değişikliklerinizin kaybolmaması için **Dosya → Drive'a kopya kaydet** (**File → Save a copy in Drive**) komutuyla kendi kopyanızı kaydediniz.
3. Kurulum hücresini, yani **0. bölümü** çalıştırınız. 1-4. haftalarda Python Notebook'un her bölümü kendi verisini ilk hücresinde indirip okumaktadır. Diğer haftalarda ise başlangıç hücresi `vclinic` ders paketini birkaç saniye içinde GitHub'dan indirmekte, haftanın veri dosyaları da bir hücre bu dosyalara ilk kez ihtiyaç duyduğunda indirilmektedir. Python Notebook'un her bölümü verisini hazırlayan kendi hücresiyle açıldığı için bir bölüme doğrudan da başlanabilmektedir.
4. Her uygulamanın **Python temelleri**, **Prompt ile uygulama** ve **Hazır uygulama** bölümlerini sırayla çalışınız. Colab'ın YZ aracı Gemini, pencerenin üstündeki düğmesiyle açılmaktadır.

Colab oturumları geçicidir; bir oturumda oluşturulan dosyalar oturum sona erdiğinde silinmekte, Drive'a kaydedilen Python Notebook ise korunmaktadır. Colab'da PyTorch dâhil eğitimde kullanılan paketlerin çoğu hazır olarak bulunmaktadır. İki EKG paketi, `wfdb` ve `neurokit2`, 1. haftanın Python Notebook'unun 0. bölümünde kurulmaktadır. 2. haftanın Python Notebook'unun 0. bölümü ise lifelines, imbalanced-learn ve umap-learn paketlerinden Colab'da bulunmayanları kurmaktadır.

## B seçeneği: Kendi bilgisayarınızda Jupyter

Aşağıdaki adımlarla, Python'u ve Jupyter'i birlikte getiren Anaconda kurulmakta ve ders klasörü indirilmektedir. Adımlar yaklaşık 20 dakika sürmekte ve bir kez yapılmaktadır. Kendi kliniğinizin verileriyle daha sonra yapacağınız çalışmalarda da aynı ortam kullanılacaktır.

### 1. Anaconda'yı kurunuz

Bilgisayarın işletim sistemine uygun Anaconda Distribution'ı [anaconda.com/download](https://www.anaconda.com/download) adresinden indiriniz ve varsayılan seçeneklerle kurunuz. Anaconda, Python ve Jupyter ile birlikte 1. haftanın gerektirdiği NumPy, pandas, SciPy, Matplotlib ve ipywidgets paketlerini de kurmaktadır.

### 2. Ders klasörünü indiriniz

[GitHub'daki eğitim deposunda](https://github.com/utkukose/ai-cardiology-tkd-NB-lecture) önce **Code** düğmesine, sonra **Download ZIP** seçeneğine tıklayınız ve dosyayı bir klasöre açınız. Klasörü OneDrive gibi bulutla eşitlenen bir yere değil, örneğin `Belgeler/dersler` gibi bir klasöre açmak dosyaların kilitlenmesini önlemektedir. git kullananlar aynı klasörü şu komutla oluşturabilmektedir:

```bash
git clone https://github.com/utkukose/ai-cardiology-tkd-NB-lecture.git
```

### 3. Jupyter'i başlatınız

**Anaconda Navigator**'ı açınız, **JupyterLab**'i ya da **Jupyter Notebook**'u başlatınız ve soldaki dosya gezgininde ders klasörüne gidiniz. Bunun yerine Windows'ta **Anaconda Prompt**'u, macOS ve Linux'ta **Terminal**'i açınız, ders klasörüne gidiniz ve JupyterLab'i başlatınız:

```bash
cd ders/klasorunun/yolu/ai-cardiology-tkd-NB-lecture
jupyter lab
```

### 4. Bilgisayarı başlangıç Python Notebook'uyla kontrol ediniz

`tr/baslangic/NB00_baslangic.ipynb` dosyasını açınız ve **Run → Run All Cells** ile bütün hücreleri çalıştırınız. Bu Python Notebook'ta önce paketler denetlenmekte, ardından ilk EKG indirilip çizilmektedir. Her şey çalışıyorsa son hücre **1. haftaya hazırsınız** yazmaktadır.

### 5. Haftanın Python Notebook'unu açınız

Haftanın klasöründeki Python Notebook'u, örneğin `tr/hafta-01/NB01_python_ve_ekg_temelleri.ipynb` dosyasını açınız ve önce 0. bölümü çalıştırınız. 1-4. haftalarda bu bölüm haftanın paketlerini denetlemektedir. Diğer haftalarda ise bölümün başlangıç hücresi ders klasörünü de bulmakta, `vclinic` ders paketini yüklemekte ve paketin sürümünü göstermektedir. **Kernel → Restart Kernel and Run All Cells** komutu ise Python Notebook'u temiz bir durumdan başlayarak yeniden çalıştırmaktadır.

### 6. Sonraki haftaların paketleri

Python Notebook'larda 3. haftadan itibaren eğitimde derin öğrenme paketi olarak PyTorch kullanılmaktadır. Anaconda bu paketi içermediği için paket pip ile bir kez kurulmalıdır. Windows'ta Anaconda Prompt'ta, macOS'te Terminal'de şu komutu çalıştırınız:

```bash
pip install torch torchvision
```

Linux'ta varsayılan paket NVIDIA ekran kartları için kütüphaneler de içermekte ve büyük bir yer kaplamaktadır. Eğitimdeki Python Notebook'lar ekran kartı gerektirmediği için işlemciye yönelik daha küçük sürüm yeterlidir:

```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

Başka sistemler için uygun komut, [pytorch.org/get-started/locally](https://pytorch.org/get-started/locally/) adresindeki seçiciyle belirlenebilir. Kurulumdan sonra açık bir Python Notebook'un çekirdeğini yeniden başlatınız. Colab'da PyTorch hazır olarak gelmektedir.

3. haftada ilk model, derin öğrenme için üst düzey bir arayüz olan Keras ile de kurulmaktadır. Keras Colab'da hazır olarak bulunmakta, başka ortamlarda ise `pip install keras` komutuyla kurulabilmektedir. Python Notebook Keras'ı PyTorch üzerinde çalıştırdığı için TensorFlow gerekmemektedir. Keras kurulu değilse Python Notebook yalnızca bu hücreyi atlamaktadır.

7. haftadan itibaren görüntülerin işlenmesi için scikit-image paketi de kullanılmaktadır. Bu paket Anaconda'da ve Colab'da hazır olarak bulunmaktadır; başka bir Python ortamında `pip install scikit-image` komutuyla kurulabilmektedir.

6. haftadan itibaren önceden eğitilmiş dil modelleri için Hugging Face'in transformers paketi de kullanılmaktadır. Paket, ilk kullanımda eğitimde kullanılan küçük Türkçe modelin tokenizer'ını ve ağırlıklarını (yaklaşık 19 MB) Hugging Face Hub'dan indirir. Bu paket Colab'da hazır olarak bulunur; başka ortamlarda `pip install transformers` komutuyla kurulabilir.

7. hafta yeni bir paket gerektirmemektedir. Haftanın Python Notebook'u ilk kullanımda Vision Transformer ViT-B/16'nın ImageNet ağırlıklarını (yaklaşık 330 MB) torchvision aracılığıyla, ARCADE anjiyogramlarının darlık kümesini (yaklaşık 452 MB) ise Zenodo'dan indirir. Bu dosyaların ikisi de sonraki çalıştırmalar için bilgisayarda saklanır.

8. hafta yeni bir paket gerektirmez ve bu haftada hiçbir dosya indirilmez: Haftanın bütün verileri, ders paketindeki kodla bilgisayarda oluşturulmaktadır.

9. hafta yeni bir paket gerektirmemektedir. Haftanın Python Notebook'unda 4. haftanın 300 CAMUS hastası kullanılır; yaklaşık 250 MB tutan bu veriler yalnızca bilgisayarda bulunmadıklarında yeniden indirilir. İsteğe bağlı shap paketi (`pip install shap` komutuyla kurulur), lojistik regresyonun Shapley değerlerini ikinci bir yolla hesaplamaktadır. Paket kurulu değilse Python Notebook kapalı formu kullanır.

10. hafta, prototipin web arayüzü için yalnızca Streamlit paketini gerektirmektedir. Paket `pip install streamlit` komutuyla kurulmaktadır; Colab'da eksikse 1.2 uygulaması paketi kendisi kurmaktadır. 1.2 uygulamasının hazır uygulama bölümü, arayüzü haftanın klasörüne `app_af.py` dosyası olarak yazar. Arayüz, bu klasörde açılan Anaconda Prompt'ta `streamlit run app_af.py` komutuyla başlatılır ve tarayıcıda http://localhost:8501 adresinde görüntülenir. 2.2 uygulaması tahmin servisini ikinci kez, Anaconda ve Colab'da kurulu olarak gelen Flask ile yazmaktadır; Flask kurulu değilse ilgili hücre paketin nasıl kurulacağını yazmaktadır. Python Notebook ilk kullanımda MIT-BIH Atriyal Fibrilasyon Veri Tabanı'ndaki 25 kaydın başlık ve notasyon dosyalarını yaklaşık 2,5 MB'lık bir indirmeyle PhysioNet'ten almaktadır; 2.3 ve 3.2 uygulamaları bunlara 08219 kaydının 27,6 MB'lık sinyal dosyasını eklemektedir. Bunun için üyelik gerekmez. Haftanın projesi, sanal klinikte telemetri servisindeki yaklaşık 13 MB'lık dosyaları depodan indirmektedir. Python Notebook Colab'da da çalışır, ancak web arayüzü için katılımcının kendi bilgisayarı gereklidir.

11. hafta yeni bir paket ve yeni bir veri gerektirmemektedir: Python Notebook 1. haftanın Cleveland verisini yeniden okumakta ve 18 kB'lık dosyayı yalnızca `data` klasöründe henüz yoksa depodan indirmektedir. Python Notebook, kendi bulunduğu klasöre `final_project` klasörünü yazmaktadır. Bu klasörde final projesinin araç kutusu (`final_project/code/project_tools.py`), seed değeri ve paket sürümleriyle kaydedilen sonuçlar (`final_project/results/results.json`) ve tek sayfalık şekil (`final_project/figures/project_one_page.png`) yer almaktadır.

1. haftada EKG'ler, ne Anaconda'da ne de Colab'da hazır bulunan `wfdb` ve `neurokit2` paketleriyle okunup işlenmektedir. Bu paketler Google Colab'da 1. haftanın Python Notebook'unun 0. bölümünde kurulmaktadır; kendi bilgisayarınızda ise aynı bölüm paketleri kuran komutu yazmaktadır. Paketler önceden de kurulabilmektedir:

```bash
pip install wfdb neurokit2
```

2. haftada sağkalım analizi için lifelines, SMOTE için imbalanced-learn ve UMAP haritaları için umap-learn olmak üzere üç paket daha kullanılmaktadır. 2. haftanın Python Notebook'unun 0. bölümü bunlardan eksik olanı kuran komutu yazmaktadır. Paketler önceden de kurulabilmektedir:

```bash
pip install lifelines imbalanced-learn umap-learn
```

PyTorch dâhil eğitimde kullanılan bütün paketleri içeren ayrı bir ortam, ders klasöründeki `environment.yml` dosyasından oluşturulabilmektedir:

```bash
conda env create -f environment.yml
conda activate ai-cardiology
jupyter lab
```

### 7. Ders klasörünü her hafta güncelleyiniz

Eğitim süresince depoya yeni haftalar eklenmektedir. git kullanılıyorsa yeni dosyalar, ders klasöründe çalıştırılan `git pull` komutuyla alınabilir; git kullanılmıyorsa ZIP dosyası yeniden indirilmelidir. Üzerinde çalıştığınız Python Notebook'ların kopyalarını ayrı bir klasörde tutunuz; böylece bir güncelleme çalışmalarınızın silinmesine yol açmamaktadır.

## Yapay zekâ aracı (isteğe bağlı)

YZ aracı yalnızca uygulama duraklarının [promptlarıyla](PROMPT_PATH.tr.md) çalışanlar için gereklidir; Python kodu yazabilen her YZ aracı kullanılabilir. Anaconda'da Anaconda Assistant, Anaconda Toolbox ile birlikte gelmektedir. Anaconda Toolbox'ı Navigator'daki kutucuğundan ya da aşağıdaki komutla kurunuz. Ardından JupyterLab'de bir Python Notebook açınız ve bir Anaconda hesabıyla oturum açınız. Ücretsiz hesapta istek sayısı sınırlıdır.

```bash
conda install anaconda-toolbox
```

Jupyter AI, bir model sağlayıcısının uygulama programlama arayüzü (API) anahtarıyla ya da yerel bir modelle çalışan, JupyterLab için açık kaynaklı bir eklentidir. Google Colab'da Gemini yerleşik olarak bulunmaktadır. Bu seçenekler [PROMPT_PATH.tr.md](PROMPT_PATH.tr.md#hangi-yz-aracı) dosyasının YZ araçları bölümünde karşılaştırılmaktadır. Bu araçların hiçbirine hasta verisi girilmemelidir.

Gerçek hasta verisi hiçbir zaman Colab'a ya da başka bir bulut hizmetine yüklenmemelidir. Eğitimdeki Python Notebook'larda kullanılan bütün veriler ya sentetiktir ya da açık erişimlidir.

## Sık karşılaşılan sorunlar

| Sorun | Yapılacak |
|---|---|
| İnternet bağlantısı yokken `No module named 'vclinic'` hatası | Python Notebook'u ders klasörünün içinden açınız. Başlangıç hücresi klasörü bulur ve indirme gerekmez. |
| `No module named 'torch'` hatası | PyTorch'u 6. adımda anlatıldığı gibi kurunuz, ardından çekirdeği yeniden başlatınız. |
| `No module named 'skimage'` hatası | scikit-image paketini `pip install scikit-image` komutuyla kurunuz, ardından çekirdeği yeniden başlatınız. |
| `No module named 'transformers'` hatası | transformers paketini `pip install transformers` komutuyla kurunuz, ardından çekirdeği yeniden başlatınız. |
| Python Notebook ders klasörünün dışında açıldı | Başlangıç hücresi ders paketini Python Notebook'un yanındaki `ai-cardiology-course` klasörüne indirir; veri dosyaları ise ilk gerektiklerinde indirilir. Bunun için bir kez internet bağlantısı gerekmektedir. |
| Hücreler sırasız çalıştırıldıktan sonra hata | **Kernel → Restart Kernel and Run All Cells** seçeneğini seçiniz ya da bölümün başındaki başlangıç hücresini çalıştırınız. |
| GitHub'daki Python Notebook'ta çıktı görünmüyor | GitHub, Python Notebook'u yalnızca görüntüler, çalıştırmaz. Python Notebook'u ders klasörüyle birlikte indiriniz ve Jupyter'de çalıştırınız. |
| OneDrive klasöründe dosyalar kilitli ya da eksik | Ders klasörünü bulutla eşitlenmeyen bir klasöre taşıyınız. |

---

*Prof. Dr. Utku Köse · Süleyman Demirel Üniversitesi · [utkukose.com](https://www.utkukose.com) · İçerik CC BY 4.0, kod MIT.*
