# TMDB Box Office Prediction

Film bilgilerinden gişe hasılatını inceleyen çalışma. Konu, Miuul Data Scientist Bootcamp grup bitirme projesinden geliyor.

Veri seti hikayesi, iş problemi ve değişken listesi: [TMDB/TMDB.docx](TMDB/TMDB.docx)

## Analiz

[tmdb_hasilat_analizi.ipynb](tmdb_hasilat_analizi.ipynb): veri temizleme, keşif analizi, özellik çıkarma ve model karşılaştırma.

> Bu not defteri, bootcamp sonrası yeniden yapılan, yapay zeka destekli bir analizdir. Kod Claude ile hazırlanmıştır; bootcamp grubunun özgün kodu değildir.

| Model | RMSLE (5 katlı çapraz doğrulama) |
|---|---|
| Taban (medyan) | 3.13 |
| Ridge | 2.23 |
| Gradient Boosting | 2.18 |
| Random Forest | 2.16 |

RMSLE'de küçük değer daha iyidir. En etkili bilgiler bütçe, popülerlik ve yayın yılı çıktı. Tahminlerin %40'ı gerçek hasılatın yarısı ile iki katı arasında kaldı; model tek bir film için kesin tahmin aracı değildir.

## Veri

Veri dosyaları bu depoda yer almıyor. Kaggle hesabınızla yarışma kurallarını kabul ederek indirip `data/` klasörüne koyabilirsiniz:

https://www.kaggle.com/competitions/tmdb-box-office-prediction/data
