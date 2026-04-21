# 🍄 Makine Öğrenmesi ile Mantar Sınıflandırması

Bu proje, mantarların fiziksel özelliklerine dayanarak zehirli veya yenilebilir olup olmadığını yüksek doğrulukla tahmin eden bir makine öğrenmesi modelleme sürecini kapsamaktadır. [cite_start]Projede, veri ön işlemeden model karşılaştırmasına kadar kapsamlı bir veri bilimi iş akışı izlenmiştir[cite: 1694, 1696, 2492].

## 🚀 Proje Özeti
[cite_start]Makine Öğrenmesi dersi kapsamında geliştirilen bu çalışmada, mantarların şapka şekli, rengi, kokusu ve habitatı gibi özellikler analiz edilerek sınıflandırma yapılmıştır[cite: 1694, 1771, 1796]. [cite_start]Proje, gerçek dünya verileri üzerinde model başarısını maksimize etmeyi hedeflemektedir[cite: 1695].

## 🛠️ Kullanılan Teknolojiler
* [cite_start]**Programlama Dili:** Python [cite: 1702, 1703]
* [cite_start]**Veri Analizi & Görselleştirme:** Pandas, NumPy, Matplotlib, Seaborn [cite: 1702, 1703, 1705, 1706]
* [cite_start]**Makine Öğrenmesi:** Scikit-learn, LazyPredict [cite: 1710, 1721, 1724]

## 📊 Veri Bilimi Süreçleri
* [cite_start]**Keşifsel Veri Analizi (EDA):** Veri setindeki sınıfların dağılımı görselleştirilmiş, özellikler arasındaki korelasyonlar ısı haritası (Heatmap) ile analiz edilmiştir[cite: 1731, 2093, 2238, 2240].
* [cite_start]**Veri Ön İşleme:** * Sözel veriler numerik verilere dönüştürülmüştür (Label Encoding/Factorize)[cite: 1735].
    * [cite_start]Eksik değer analizi ve aykırı değer (Outlier) tespiti yapılarak veri seti temizlenmiştir[cite: 2497, 2533, 2556].
    * [cite_start]Özellik mühendisliği kapsamında gereksiz sütunlar çıkarılmıştır[cite: 2564, 2567].
* [cite_start]**Model Geliştirme:** `LazyClassifier` kullanılarak çok sayıda model test edilmiş ve en yüksek performansı veren algoritmalar seçilmiştir[cite: 1724, 2801].

## 📈 Model Performansları
Eğitilen modeller test verisi üzerinde yüksek başarı göstermiştir:
* [cite_start]**Logistic Regression:** %99.46 Doğruluk [cite: 3041, 3046]
* [cite_start]**K-Nearest Neighbors (KNN):** %100 Doğruluk [cite: 3133]
* [cite_start]**Random Forest:** %100 Doğruluk [cite: 3292, 3299]
* [cite_start]**Gradient Boosting:** %100 Doğruluk [cite: 3385, 3391]
* [cite_start]**Support Vector Machine (SVC):** %99.87 Doğruluk [cite: 3208, 3214]

[cite_start]Tüm modeller için **ROC AUC** skorları **1.00** olarak hesaplanmış ve karmaşıklık matrisleri (Confusion Matrix) ile performanslar doğrulanmıştır[cite: 3457, 3482, 3507, 3508].
