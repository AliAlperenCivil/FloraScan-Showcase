<div align="center">

<img src="assets/logo.png" alt="FloraScan Logo" width="110" />

# FloraScan

### Bilgisayarlı Görü Tabanlı Hassas Tarım ve Robotik Hedefleme Sistemi

Ekin ve yabani otları morfolojik özniteliklerle anlık olarak tespit eden, pülverizatör ve otonom ilaçlama nozulları için milimetrik hedef koordinatı üreten tarımsal bilgisayarlı görü sistemi.

<p align="center">
  <img src="assets/badge_tubitak.svg" alt="TÜBİTAK 2209-A" />
  <img src="https://img.shields.io/badge/Flutter-3.x-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/FastAPI-Python-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="assets/badge_opencv.svg" alt="OpenCV Computer Vision" />
</p>

</div>

---

> **Gizlilik ve Fikri Mülkiyet Bildirimi (Intellectual Property Notice):**  
> Bu proje; **TÜBİTAK 2209-A Üniversite Öğrencileri Araştırma Projeleri Destekleme Programı** ve **Mühendislik Lisans Bitirme Tezi** kapsamında geliştirilmektedir. Akademik yayın, patent ve tez teslim süreçlerinin korunması amacıyla sistemin çekirdek kaynak kodları bu vitrin deposunda açık kaynak olarak sunulmamaktadır. Bu repository; projenin sistem mimarisini, öznitelik mühendisliği yöntemlerini, model başarım metriklerini ve arayüzünü sergileyen resmi vitrin deposudur.

---

## Projeye Genel Bakış

Geleneksel tarımsal mücadelede yabani otlar tüm tarlaya homojen ve aşırı miktarda kimyasal herbisit (tarım ilacı) püskürtülerek yok edilmeye çalışılmaktadır. Bu durum; toprak kirliliğine, yeraltı sularının zehirlenmesine, kültür bitkilerinin stres altına girmesine ve yüksek kimyasal girdi maliyetlerine yol açmaktadır.

FloraScan, mobil kamera aracılığıyla tarladaki bitki örtüsünü anlık olarak analiz eder:

1. **Sınıflandırma:** Bitkinin Kültür Bitkisi (Crop) mi yoksa Yabani Ot (Weed) mu olduğunu tekilleştirilmiş ve temizlenmiş tarla veri seti (`281` benzersiz görsel) üzerinde **%95.38** (10×5 tekrarlı çapraz doğrulama) ve **%94.74** (ayrık test) doğrulukla; `%65` güven eşiği üzerindeki kararlarda ise **%100.0** (`52/52`) doğrulukla sınıflandırır.
2. **Morfolojik Segmentasyon:** Hedef bitki gövdesini çevreleyen dinamik sınırlayıcı kutuyu (Bounding Box) hesaplar.
3. **Hassas Hedefleme:** Tespit edilen bitki yabani ot ise, bitkinin geometrik ağırlık merkezini çıkararak ilaçlama nozullarının kilitlenebileceği piksel ve normalize koordinatları ($X, Y, nX, nY$) üretir.
4. **Ekin Koruma Modu:** Tespit edilen bitki bir kültür bitkisi ise, ilaçlama mekanizması bloke edilir (`target_point = null`) ve ekin koruma kalkanı devreye girer.

---

## Mobil Kullanıcı Arayüzü ve Hedefleme Akışı

Saha koşulları ve doğrudan güneş ışığı altında optimum okunabilirlik sağlamak amacıyla yüksek kontrastlı arayüz hiyerarşisi uygulanmıştır:

<div align="center">
  <table>
    <tr>
      <th align="center" width="50%">Ana Ekran ve Kamera/Galeri Seçimi</th>
      <th align="center" width="50%">Analiz Sonucu, Sınırlayıcı Kutu ve Hedef Koordinatı</th>
    </tr>
    <tr>
      <td align="center">
        <img src="assets/home_screen.jpg" width="340" alt="FloraScan Ana Ekran" />
      </td>
      <td align="center">
        <img src="assets/result_screen.jpg" width="340" alt="FloraScan Analiz Sonucu" />
      </td>
    </tr>
    <tr>
      <td align="center"><em>Çekim, galeri seçimi, çift dilli (TR/EN) arayüz ve hesap/geçmiş erişimi</em></td>
      <td align="center"><em>Yeşil sınırlayıcı kutu, kırmızı nişangah ve milimetrik koordinat kartı</em></td>
    </tr>
  </table>
</div>

* **Görüntü Optimizasyonu ve Gizlilik:** Çekilen yüksek çözünürlüklü ham fotoğraflar (10+ MB), istemci tarafında $1024 \times 1024$ JPEG %85 (~300 KB) formatına sıkıştırılır; sunucu tarafında EXIF konum/cihaz metaverileri temizlenerek WebP (~120-150 KB) ve 200x200 küçük resme (`thumb.webp`) dönüştürülür.
* **Görsel Geri Bildirim:** Analiz edilen yabani ot üzerinde yeşil sınırlayıcı kutu ve kırmızı hedef artı işareti (crosshair) dinamik olarak çizilir.
* **Telemetri ve Koordinat Kartı:** Piksel ($X: 439\text{ px}, Y: 544\text{ px}$) ve normalize koordinatlar ($0.5716, 0.5313$) ekranda kullanıcıya ve donanım arayüzüne sunulur.
* **Çift Dilli Arayüz ve Esnek Ekran Uyumu:** Türkçe öncelikli anlık **TR/EN** dil değişimi (`flutter_localizations`), izin reddi/kimlik doğrulama hatalarının yerelleştirilmiş yönetimi ve farklı ekran oranlarına uyumlu taşmasız düzen sunulur.
* **Kayıt Gerektirmeyen Kullanım ve Çevrimdışı Geçmiş:** İlk açılışta arka planda anonim oturum başlatılır; kullanıcı dilediğinde e-posta ile kalıcı hesaba geçip misafir taramalarını birleştirebilir veya geçmiş taramalarını internet kesintilerinde dahi yerel SQLite önbelleğinden görüntüleyebilir.

---

## Bilimsel ve Mühendislik Yaklaşımı

### 9 Boyutlu Hibrit Öznitelik Vektörü (`V1` — Bitki Maskeli Renk + 4 Yönlü GLCM)

Yüksek bellek tüketimine ve uç cihazlarda aşırı ısınmaya yol açan derin öğrenme mimarileri yerine, yaprak morfolojisini ve dokusunu doğrudan modelleyen 9 boyutlu hibrit bir matematiksel öznitelik vektörü geliştirilmiştir. Arka plan (toprak rengi) ezberini önlemek için HSV renk ortalamaları yalnızca yeşil bitki maskesi (`mask > 0`) içinden hesaplanır; GLCM doku metrikleri ise kamera açısı değişmezliği için 4 ana yönün (`0°, 45°, 90°, 135°`) ortalamasını alır:

$$\vec{V} = [H_{mean}^{(plant)}, S_{mean}^{(plant)}, V_{mean}^{(plant)}, Green_{ratio}, Contours, Area, Contrast_{GLCM-4dir}, Homogeneity_{GLCM-4dir}, HOG_{mean}]$$

```mermaid
flowchart LR
    IMG["Girdi Goruntusu<br/>(1:1 Merkez Kesit -> 128x128)"] --> PRE["Renk ve Uzay Donusumu<br/>(HSV + Gri Seviye + Yesil Maske)"]
    
    PRE --> F1["1-3. Bitki Maskeli HSV Renk<br/>[H_mean, S_mean, V_mean] (mask > 0)"]
    PRE --> F2["4. Yesil Maske Alan Orani<br/>[Green Ratio] (< %3 -> unknown)"]
    PRE --> F3["5-6. Morfolojik Kontur ve Alan<br/>[Contours, Area]"]
    PRE --> F4["7-8. 4 Yonlu GLCM Doku<br/>[Contrast, Homogeneity]"]
    PRE --> F5["9. HOG Gradyan Kenar Histogrami<br/>[HOG Mean]"]
    
    F1 & F2 & F3 & F4 & F5 --> VEC["9 BOYUTLU V1 HIBRIT VEKTOR"]
    VEC --> MODEL["Random Forest Siniflandirici<br/>(200 agac, max_depth=10, 5.408 dugum)"]
    MODEL --> OUT["Sinif: Crop / Weed / Unknown<br/>Emniyet Kapisi: Guven >= %65"]
```

### Model Karşılaştırma ve Başarım Tablosu (`V1`, 281 Benzersiz Tarla Görseli)

Kaggle açık kaynaklı ham arşivindeki (`1.300` görüntü) önceden çoğaltılmış kopyalar ayıklanıp `34` hatalı etiket görsel incelemeyle düzeltilerek **281 benzersiz tarla fotoğrafından** oluşan düzenlenmiş veri seti (`224` eğitim / `57` ayrık test; `203 crop`, `78 weed`) elde edilmiştir. Tüm modeller bu temiz bölme, `10×5` tekrarlı katmanlı çapraz doğrulama ve hiç eğitim görmedikleri **300 görsellik dış `CottonWeedID15` (15 yabancı ot türü)** kıyaslaması üzerinde değerlendirilmiştir:

| Algoritma | Parametreler | 10×5 CV Doğruluk (Macro-F1) | Ayrık Test (`57`) | Emniyet Kapısı (`≥0.65`) CV Doğr. | Dış Saha `CottonWeedID15` (`300` ot) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Random Forest (Seçilen)** | `n_estimators=200, max_depth=10` | **%95.38 ± 2.83 (%93.97)** | **%94.74** (`54/57`, Crop Rec `%100`) | **%98.29** (`%8.4 unknown`) | **%66.0** (`198/300`) |
| **Gradient Boosting (GBDT)** | `n_estimators=150, lr=0.1, max_depth=3` | %94.56 ± 2.86 (%93.05) | %96.49 (`55/57`) | %95.51 (`%1.9 unknown`, aşırı özgüvenli) | %59.3 (`178/300`) |
| **Lojistik Regresyon** | `max_iter=1000` | %91.49 ± 3.09 (%88.89) | %91.23 (`52/57`) | %93.40 (`%5.8 unknown`) | %53.0 (`159/300`) |
| **Destek Vektör Makineleri (SVM)** | `RBF Kernel, C=10, gamma='scale'` | %81.14 ± 3.88 (%77.37) | %84.21 (`48/57`) | N/A | %37.7 (`113/300`) |

* **Ekin Koruma ve Güvenli Karar:** Seçilen `V1` Random Forest modeli ayrık test setinde `%100.0` kültür bitkisi koruma (`41/41`) ve `≥ 0.65` güven eşiğinde **`%100.0` doğruluk (`52/52`, `%8.8 unknown`)** sağlar (Eğitim 5-Katlı CV: `%93.76`, OOB: `%94.20`).
* **Toprak Rengi Ezberine Karşı Dayanıklılık:** Bitki maskeli `V1` öznitelikleri, toprak tonunu sınıflar arası takas eden (`hue_class_swap`) karşı-olgusal stres testinde karar sapmasını `%12.3`'ten **`%0.0` (`0/57`)** düzeyine indirmiş ve dış `CottonWeedID15` yabani ot yakalama oranını `%44.0`'dan **`%66.0`**'a (+22.0 puan, kesin McNemar `p < 0.0001`) yükseltmiştir.
* **Kompakt Model Boyutu:** Yalnızca **`~514 KB`** (`flora_model.joblib`, `scikit-learn==1.4.2`, `200` ağaç, `5.408` düğüm) — bulut ve kenar cihazlarda düşük bellek tüketimi.

### Kenar Bilişim Gecikme Ölçümleri (Raspberry Pi 4B — Faz 1)

Güncel `V1` + 4 yönlü GLCM boru hattı, **Raspberry Pi 4 Model B (4 GB RAM, 64-bit Debian, `scikit-learn 1.4.2`)** ve **Logitech C310 USB kamera (`640×480`)** üzerinde gerçek donanım kıyaslamasına tabi tutulmuştur (`throttled=0x0`, sıcaklık `43.3°C → 48.2°C`):

| Ölçüm Modu | Uçtan Uca Ortalama (ms) | Std. Sapma / P95 | Teorik Hız | Aşama Dağılımı (Ortalama) |
| :--- | :---: | :---: | :---: | :--- |
| **Sürekli Akış USB (`30` iterasyon)** | **87.71 ms** | `± 2.44 ms` / `89.02 ms` | **11.40 FPS** | Capture `1.70` · Ön İşleme & BBox `13.27` · 4-Yön GLCM `40.03` · HOG `8.73` · RF `21.09 ms` |
| **Soğuk Başlangıç USB (`20` iterasyon)** | **923.08 ms** | `± 18.99 ms` / `973.56 ms` | **1.08 FPS** | Kamera el sıkışması `833.81` · Ön İşleme `15.29` · Öznitelik `53.50` · RF `20.44 ms` |
| **Statik Görsel (`30` iterasyon)** | **85.89 ms** | `± 1.19 ms` / `89.05 ms` | **11.64 FPS** | Disk okuma `4.71` · Ön İşleme `9.88` · GLCM `40.63` · HOG `8.49` · RF `20.41 ms` |

> *Not: Mevcut fazda (Faz 1) görüntü işleme, öznitelik çıkarımı, mobil bulut API ve Raspberry Pi 4B kenar çıkarım başarımı doğrulanmıştır. Otonom şasi, selenoid valf ve saha püskürtme entegrasyonu Faz 2 (gelecek çalışma) kapsamındadır.*

---

## Uçtan Uca Sistem Mimarisi

Sistem; mobil istemci, kimlik doğrulama katmanı, bulut API, görüntü işleme motoru, makine öğrenmesi çıkarım birimi, gizli nesne depolama ve ilişkisel veritabanından oluşan dağıtık bir yapı üzerinde çalışır:

```mermaid
sequenceDiagram
    autonumber
    actor U as Kullanici / Ciftci
    participant APP as Flutter Mobil Istemci (SQLite)
    participant AUTH as Supabase Auth (JWT)
    participant API as FastAPI Cloud API (Render EU)
    participant CV as CV Motoru (OpenCV & Skimage)
    participant ML as ML Cikarim (Random Forest)
    participant ST as Supabase Storage (Private)
    participant DB as Supabase PostgreSQL (RLS)

    APP->>AUTH: Anonim veya Kayitli Oturum (JWT)
    U->>APP: Kamera ile Cek / Galeriden Sec
    Note over APP: Gorsel Boyutlandirma ve Sikistirma (1024x1024 JPEG)
    APP->>API: POST /predict (Multipart + Bearer JWT, 50s Timeout)
    API->>AUTH: JWT Dogrulama (user_id)
    API->>CV: center_square_crop() + extract_features_from_array() (V1)
    CV-->>API: 9 Boyutlu V1 Oznitelik Vektoru
    API->>ML: predict_plant() (green_ratio >= %3 & guven >= %65 kapilari)
    ML-->>API: Sinif (crop/weed/unknown) ve Guven Skoru
    API->>CV: compute_bounding_box() (orijinal goruntu koordinatlarinda)
    CV-->>API: Sinir Kutusu Koordinatlari (x, y, w, h)
    
    alt Weed (Yabani Ot)
        Note over API: Hedefleme Noktasi Hesaplanir (target_x, target_y, target_nx, target_ny)
    else Crop (Kultur Bitkisi)
        Note over API: Ekin Koruma Modu (target_point = null)
    end
    
    API->>ST: EXIF Temizlenmis WebP + 200x200 Thumbnail Yukle
    API->>DB: save_scan() ile Kullaniciya Ozel Veritabani Kaydi
    API-->>APP: JSON Yaniti (Sinif, Skor, Kutu, Hedef Noktasi)
    APP->>U: Sinirlayici Kutu, Nisangah ve Hedef Kartini Goster
```

---

## Teknoloji Yığını

| Katman | Teknoloji / Kütüphane | Görev ve Sorumluluk |
| :--- | :--- | :--- |
| **Mobil Uygulama** | Flutter 3.x, Dart | Çapraz platform istemci, responsive arayüz, TR/EN `l10n` desteği |
| **Durum Yönetimi** | Provider | Durum yönetimi ve asenkron veri akışı |
| **Yerel Önbellek** | `sqflite`, `cached_network_image` | Çevrimdışı tarama geçmişi ve küçük resim önbellekleme |
| **Görüntü İşleme (İstemci)** | `flutter_image_compress` | Kamera çekimlerini ağ transferi öncesi optimize etme |
| **Kimlik Doğrulama** | Supabase Auth (`supabase_flutter`, `PyJWT`) | Anonim misafir oturumu, hesap yükseltme/birleştirme ve JWT doğrulama |
| **Backend Framework** | FastAPI (Python 3.11+) | Asenkron RESTful API mimarisi, EXIF temizliği, KVKK uyumlu hesap silme |
| **Bulut Dağıtımı** | Render PaaS (Frankfurt EU) | Konteynerize üretim sunucusu ve 50 sn soğuk başlatma toleransı |
| **Sağlık İzleme** | UptimeRobot | 5 dakikalık periyotlarla HTTP HEAD denetimi (Soğuk Başlatma Önleme) |
| **Görsel Depolama** | Supabase Storage (Private Bucket) | WebP tam görsel/thumbnail saklama ve 1 saatlik `signed URL` üretimi |
| **Veritabanı** | Supabase (PostgreSQL 15) | Kullanıcıya izole tarama telemetrisi, Supavisor IPv4 Pooler, RLS güvenliği |
| **Bilgisayarlı Görü** | `opencv-python-headless`, `scikit-image` | Renk dönüşümleri, morfolojik filtreleme, GLCM, HOG analizi |
| **Makine Öğrenmesi** | `scikit-learn==1.4.2`, `joblib`, `numpy` | Random Forest (`V1`) sınıflandırma, PC–Pi sürüm paritesi ve vektör işlemleri |

---

## Proje ve İletişim

**Ali Alperen Civil**  
Lisans Bitirme Projesi & TÜBİTAK 2209-A Araştırmacısı  

* **GitHub Profili:** [github.com/AliAlperenCivil](https://github.com/AliAlperenCivil)  
* **Canlı API Durumu:** Aktif (Production Deployed)  

---

<div align="center">
  <sub>FloraScan Arastirma ve Gelistirme Projesi. Tum haklari saklidir.</sub>
</div>
