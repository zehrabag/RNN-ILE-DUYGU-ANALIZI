# RNN ile IMDB Film Yorumları Duygu Analizi

Bu proje, IMDB film yorumlarını kullanarak Recurrent Neural Network (RNN) tabanlı bir model ile duygu analizi gerçekleştirmektedir. Model, bir yorumun pozitif veya negatif olduğunu tahmin eder.

## Proje Aşamaları

### 1. Veri Ön İşleme (Preprocessing)

- IMDB veri seti, kelimelerin frekanslarına göre indekslenmiş sayısal veriler içerir.
- Kelime sözlüğü oluşturulurken şu özel token’lar kullanılır:
  - <PAD> : Padding işlemleri için
  - <START> : Cümle başlangıcı
  - <UNK> : Bilinmeyen kelimeler
- Metin temizleme adımları:
  - Stopwords kaldırılır
  - Noktalama işaretleri temizlenir
  - Sadece alfabetik karakterler bırakılır

### 2. Model Mimarisi (RNN)

Model Sequential yapı kullanılarak oluşturulmuştur:

1. Embedding Layer
   - Kelime indekslerini 32 boyutlu vektörlere dönüştürür

2. SimpleRNN Layer
   - 32 nöron ile metnin sıralı yapısını öğrenir

3. Dense Layer
   - Sigmoid aktivasyon fonksiyonu kullanır
   - Çıktı: 0 (Negatif) - 1 (Pozitif) arası değer

### 3. Model Eğitimi

- Kayıp fonksiyonu: binary_crossentropy
- Optimizasyon algoritması: adam
- Eğitim tamamlandıktan sonra model şu şekilde kaydedilir:

rnn_duygu_model.h5

### 4. Tahmin (Prediction)

Eğitilen model yeni yorumlar üzerinde test edilir:

1. Tokenization (kelimelere ayırma)
2. Temizleme ve stopwords kaldırma
3. Sayısal indekslere dönüştürme (encoding)
4. Sabit uzunluğa getirme (padding - maxlen=500)

- Model çıktısı 0.5'ten büyükse Pozitif, küçükse Negatif olarak sınıflandırılır.
