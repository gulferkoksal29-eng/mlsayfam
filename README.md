# Makine Nasıl Öğrenir?

Öğretmenler ve öğrenciler için hazırlanmış, makine öğrenmesinin temel kavramlarını sade bir dille anlatan ve tarayıcı içinde çalışan canlı bir **Teachable Machine** modeli barındıran etkileşimli ders sayfası.

## İçerik ve Özellikler

1. **Kural mı, örnek mi?**
   Geleneksel (kural temelli) programlama ile makine öğrenmesi (örnek temelli) arasındaki farkı günlük hayattan *atık ayrıştırma* örneğiyle karşılaştırır.
2. **Dört soru, dört problem türü**
   *Sınıflandırma*, *Regresyon*, *Kümeleme* ve *Boyut azaltma* kavramlarını günlük yaşam örnekleriyle açıklar.
3. **Mini Test (3 Soru)**
   Anlık doğru/yanlış geri bildirimi, açıklama kutuları, puan sayacı ve testi sıfırlama düğmesi içerir.
4. **Modelim (Canlı Kamera ve Görsel Tahmini)**
   `./model/` klasöründeki Teachable Machine modelini tarayıcıda (TensorFlow.js üzerinden) çalıştırır.
   - Hem **web kamerası** hem de **görsel yükleme** ile test edilebilir.
   - Hem `@teachablemachine/image` (Görüntü) hem de `@teachablemachine/pose` (Poz) modellerini otomatik tanır.
   - WebGL desteklemeyen cihazlarda otomatik olarak CPU moduna geçiş yapar.

## Dosya Yapısı

```text
ml_sayfam/
├── index.html          # Tek dosyalık arayüz, stiller ve uygulama mantığı
├── model/
│   ├── model.json      # Teachable Machine model mimarisi ve ağırlık bildirimi
│   ├── metadata.json   # Sınıf etiketleri ve model meta verileri
│   └── weights.bin     # Eğitilmiş model ağırlıkları
├── .gitignore          # Gereksiz sistem/editör dosyalarını hariç tutar
├── .nojekyll           # GitHub Pages üzerinde Jekyll işlemini devre dışı bırakır
├── LICENSE             # MIT Lisansı
└── README.md           # Proje dokümantasyonu
```

## Yerel Olarak Çalıştırma

Tarayıcı güvenlik politikaları (`fetch` ve kamera erişimi) nedeniyle `index.html` dosyasını doğrudan `file://` yoluyla açmak yerine bir yerel HTTP sunucusu kullanmalısınız:

**Python ile:**
```bash
python -m http.server 8000
```
Ardından tarayıcınızda `http://localhost:8000` adresini açın.

**VS Code ile:**
**Live Server** eklentisini kurup `index.html` üzerinde **Go Live** seçeneğini kullanabilirsiniz.

## GitHub Pages ile Yayınlama

Bu proje tamamen statik dosyalardan oluştuğu için doğrudan GitHub Pages üzerinde barındırılabilir (kamera erişimi için gerekli olan HTTPS otomatik sağlanır):

1. Projeyi kendi GitHub deponuza (`main` dalına) yükleyin.
2. GitHub deponuzda **Settings → Pages** sekmesine gidin.
3. **Build and deployment → Source** altında **Deploy from a branch** seçin.
4. Dal olarak `main` ve klasör olarak `/ (root)` seçip **Save** düğmesine tıklayın.
5. Birkaç dakika içinde siteniz `https://<kullanici-adi>.github.io/<depo-adi>/` adresinde yayına alınacaktır.

## Kendi Modelinizi Kullanma ve Mevcut Model Notu

- Kendi Teachable Machine (Image veya Pose) modelinizi kullanmak için Teachable Machine'den **TensorFlow.js → Download my model** seçeneğiyle indirdiğiniz `model.json`, `metadata.json` ve `weights.bin` dosyalarını `model/` klasörünün içine kopyalamanız yeterlidir.
- **Not:** Şu anda `model/metadata.json` içinde yer alan sınıf etiketleri Teachable Machine'in varsayılan isimleriyle (`Class 1`, `Class 2`, `Class 3`, `Class 4`, `Class 5`) kayıtlıdır. Sayıları (örneğin `1`, `2`, `3`, `4`, `5`) veya özel sınıf adlarını görmek istiyorsanız Teachable Machine üzerinde sınıfları yeniden adlandırıp modeli tekrar dışa aktarabilir ya da `model/metadata.json` dosyasındaki `labels` dizisini kendi eğitim sıranıza göre güncelleyebilirsiniz.

## Kullanılan Teknolojiler

- HTML5, CSS3, Vanilla JavaScript
- [TensorFlow.js 1.7.4](https://www.tensorflow.org/js)
- [Teachable Machine Image 0.8.5](https://github.com/googlecreativelab/teachablemachine-community) & Pose 0.8.6

## Lisans

Bu proje [MIT Lisansı](LICENSE) altında sunulmaktadır.
