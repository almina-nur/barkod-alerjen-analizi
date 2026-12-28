# Barkod Tabanlı Alerjen ve Hassasiyet Analizi

[![Colab'de aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/almina-nur/barkod-alerjen-analizi/blob/main/Barkod_Alerjen_Analizi.ipynb)

Bir gıda ürününün barkodunu yazın veya fotoğrafını yükleyin; ürünün alerjenlerini görün. Ürün kayıtlıysa bilgi veritabanından gelir. Alerjen kaydı eksikse içerik metninden makine öğrenmesiyle tahmin üretilir ve kayıtlı bilgiden ayrı gösterilir.

![Arayüz: alerjen kaydı olmayan bir üründe model tahmini](gorseller/arayuz.png)

*Görüntüler sentetik demo verisiyle ve kurgusal ürünlerle alınmıştır.*

> [!WARNING]
> Bu proje eğitim amaçlıdır, tıbbi karar aracı değildir. Alerjiniz varsa her zaman ürün etiketini okuyun.

## Özellikler

- **İki sorgu yolu:** barkod numarası veya barkod görseli (pyzbar, yedek olarak OpenCV)
- **14 alerjen grubu:** Türk Gıda Kodeksi'nin zorunlu bildirim listesi
- **Dört dilde içerik metni:** Türkçe, İngilizce, Fransızca, Almanca
- **Çelişki uyarısı:** kayıtlı alerjen listesi içerik metniyle uyuşmuyorsa bildirir
- **Çapraz bulaş ayrımı:** "eser miktarda fındık içerebilir" ifadesi asıl içerikten ayrı değerlendirilir
- **Katkı maddesi sinyalleri:** E-kodlarından hassasiyet notları
- **Açık belirsizlik:** her model tahmininde güven yüzdesi ve karar eşiği görünür

## Nasıl çalışır?

```mermaid
flowchart TD
    A["Barkod numarası veya görseli"] --> B{"Ürün kayıtlı mı?"}
    B -->|Evet| C{"Alerjen alanı dolu mu?"}
    B -->|Hayır| D["İçindekiler metni istenir"]
    C -->|Evet| E["Kayıtlı veri gösterilir"]
    C -->|Hayır| F{"İçerik metni var mı?"}
    F -->|Evet| G["Model ve metin kuralı tahmin üretir"]
    F -->|Hayır| D
    D --> G
```

Barkod bir kimliktir, içerik bilgisi taşımaz. Bu yüzden önce kesin eşleşme aranır. Elde içerik metni yoksa sistem tahmin uydurmaz.

## Hızlı başlangıç

### Google Colab (önerilen)

1. Yukarıdaki **Colab'de aç** rozetine tıklayın.
2. Ayarlar hücresindeki `ILETISIM` alanına bir iletişim bilgisi yazın. Open Food Facts API'si istemcinin kendini tanıtmasını ister.
3. `Çalışma zamanı → Tümünü çalıştır` deyin.

GPU gerekmez. İlk çalıştırmaya kabaca 20-30 dakika ayırın. Aynı oturumda veri yeniden inmez; kalıcı olması için `DRIVE_KULLAN` seçeneğini açın.

### Yerel bilgisayar

```bash
sudo apt install libzbar0        # macOS: brew install zbar
pip install -r requirements.txt jupyter
jupyter notebook Barkod_Alerjen_Analizi.ipynb
```

## Kullanım

Arayüzün yanında tek bir Python fonksiyonu da vardır:

```python
analyze_product("2990000000026")                                   # barkod numarası
analyze_product(image_path="barkod.jpg")                           # barkod görseli
analyze_product(ingredients_text="Buğday unu, şeker, süt tozu")    # içerik metni
```

Dönen sözlükte `kayitli`, `capraz_bulas`, `tahmin`, `hassasiyet` ve `uyarilar` alanları ayrı ayrı bulunur.

Kendi ürünlerinizi eklemek için `barkod_alerjen/yerel_barkod.csv` dosyasına satır ekleyip defteri yeniden çalıştırın.

## Veri

| Kaynak | Kullanım |
|---|---|
| [Open Food Facts](https://world.openfoodfacts.org) API | Türkiye'de satılan ürünler ve canlı barkod sorgusu |
| [Open Food Facts Parquet dökümü](https://huggingface.co/datasets/openfoodfacts/product-database) | Uluslararası örneklem |
| `yerel_barkod.csv` | Elle eklenen ürünler |

Gerçek veriye ulaşılamazsa defter sentetik demo verisine geçer ve bunu kırmızı bir kutuyla bildirir. O durumda çıkan metrikler gerçek performansı göstermez.

## Modeller ve değerlendirme

Logistic Regression, Random Forest, LightGBM ve CatBoost, basit bir alerjen sözlüğüyle birlikte karşılaştırılır.

![Model karşılaştırma sekmesi, sentetik demo verisi](gorseller/model_karsilastirma.png)

- **Öznitelikler:** kelime ve karakter TF-IDF, E-kodu grupları, NOVA sınıfı, çapraz bulaş bayrağı
- **Doğrulama:** 5 katlı `StratifiedKFold` (`random_state=42`) ve seçimde kullanılmayan %20'lik test kümesi
- **Metrikler:** Macro F1, Macro Recall, Macro Precision, False Negative oranı, tek ürün çıkarım süresi
- **Seçim skoru:** `0.45 × (1 − FN oranı) + 0.40 × Macro F1 + 0.15 × hız puanı`

Kaçırılan bir alerjen yanlış alarmdan daha tehlikelidir. Bu nedenle karar eşikleri recall'a ağırlık veren F2 ile seçilir. Skordaki ağırlıklar tasarım varsayımıdır.

<!-- SONUÇLAR: Defteri gerçek veriyle çalıştırdıktan sonra barkod_alerjen/rapor_ozeti.md içindeki sayıları
     buraya "## Sonuçlar" başlığıyla ekleyin. Sentetik demo çalıştırmasının sayılarını eklemeyin. -->

## Bilinen kısıtlar

- Open Food Facts gönüllü katkısıyla büyür; alerjen etiketleri eksik veya hatalı olabilir.
- Etiketlerin bir kısmı içerik metninden türetilmiş olabilir. Bu, model ve sözlük skorlarını olduğundan iyi gösterebilir.
- Acı bakla gibi seyrek alerjenlerde örnek yetersizse yalnız metin kuralı çalışır.
- LightGBM ve CatBoost, hız için ki-kare testiyle seçilen 1.000 sütunla eğitilir; diğer iki model tüm sütunları kullanır.
- Üretici tarifi değiştirmiş olabilir. Sistem etiketin yerine geçmez.

## Dosyalar

```text
├── Barkod_Alerjen_Analizi.ipynb   Veri, eğitim, sorgu fonksiyonu ve arayüz
├── requirements.txt               Yerel kurulum için paketler
└── gorseller/                     README görselleri
```

Defter çalışınca model, katalog, grafikler ve rapor özeti `barkod_alerjen/` klasörüne yazılır. Bu klasör depoya eklenmez.

## Veri lisansı

Ürün verileri [Open Food Facts](https://world.openfoodfacts.org) katkıcılarına aittir ve [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/) ile sunulur.
