# İlknur Çelik - 230609058
# BYM447 | Vadeli Mevduat Aboneliği Tahmini

Bu makine öğrenmesi projesi, bir banka müşterisinin **telefon görüşmesi başlamadan önce** vadeli mevduat teklifini kabul edip etmeyeceğini tahmin eder. Görüşme süresi olan `duration`, arama tamamlandıktan sonra bilindiği için model girdilerinden çıkarılmıştır.

## Veri seti

UCI Bank Marketing veri setinin `bank-additional-full.csv` sürümü kullanılmıştır. Dosyada **41.188 görüşme kaydı**, **20 girdi** ve `y` hedef sütunu vardır. Kayıtların yaklaşık **%11,3’ü** olumlu sonuçlanmıştır.

- [UCI Bank Marketing veri seti](https://archive.ics.uci.edu/dataset/222/bank+marketing)
- [Doğrudan ZIP indirme adresi](https://archive.ics.uci.edu/static/public/222/bank+marketing.zip)

Notebook veri setini çalıştırma sırasında indirir.

## Yöntem

1. Girdi değerleri aynı olan kayıtlar grup olarak tutuldu. Verinin yaklaşık %80’i eğitime, %20’si teste ayrıldı.
2. Ön işleme her doğrulama katının eğitim kısmından öğrenildi. Modeller aynı beş kat üzerinden karşılaştırıldı.
3. Sınıf öncülü referansı, lojistik regresyon, Gauss Naif Bayes, karar ağacı ve gradyan artırma denendi. Birincil ölçüt **Average Precision (AP)** idi.
4. Seçilen model için ablasyon, öğrenme eğrisi, doğrulama eğrisi ve hata analizi yapıldı.

## Test sonuçları

En yüksek ortalama doğrulama AP’sini veren **lojistik regresyon**, ayrılmış test kümesinde şu sonuçları verdi.

| Ölçüt | Değer |
| --- | ---: |
| Average Precision (AP) | 0,4260 |
| F1 | 0,4612 |
| Kesinlik | 0,4218 |
| Duyarlılık | 0,5086 |

## Çalıştırma

1. Repodaki `.ipynb` dosyasını Jupyter Notebook veya Google Colab’da açın.
2. Bağımlılıklar eksikse ayrı bir hücrede aşağıdaki komutu çalıştırın. Notebook Python 3.12 ile doğrulanmıştır.

   ```python
   %pip install numpy==2.3.5 pandas==3.0.1 matplotlib
   ```

3. Notebook hücrelerini baştan sona çalıştırın. Tablolar ve grafikler `bym447_sonuclar/` klasörüne yazılır.
