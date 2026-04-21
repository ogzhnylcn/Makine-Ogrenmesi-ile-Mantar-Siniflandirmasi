# 🍄 Makine Öğrenmesi ile Mantar Sınıflandırması

Bu proje, mantarların fiziksel özelliklerine dayanarak zehirli veya yenilebilir olup olmadığını yüksek doğrulukla tahmin eden bir makine öğrenmesi modelleme sürecini kapsamaktadır. Projede, veri ön işlemeden model karşılaştırmasına kadar kapsamlı bir veri bilimi iş akışı izlenmiştir.

## 🚀 Proje Özeti
Makine Öğrenmesi dersi kapsamında geliştirilen bu çalışmada, mantarların şapka şekli, rengi, kokusu ve habitatı gibi özellikler analiz edilerek sınıflandırma yapılmıştır. Proje, gerçek dünya verileri üzerinde model başarısını maksimize etmeyi hedeflemektedir.

## 🛠️ Kullanılan Teknolojiler
* **Programlama Dili:** Python
* **Veri Analizi & Görselleştirme:** Pandas, NumPy, Matplotlib, Seaborn
* **Makine Öğrenmesi:** Scikit-learn, LazyPredict

## 📊 Veri Bilimi Süreçleri
* **Keşifsel Veri Analizi (EDA):** Veri setindeki sınıfların dağılımı görselleştirilmiş, özellikler arasındaki korelasyonlar ısı haritası (Heatmap) ile analiz edilmiştir.
* **Veri Ön İşleme:** * Sözel veriler numerik verilere dönüştürülmüştür.
    * Eksik değer analizi ve aykırı değer (Outlier) tespiti yapılarak veri seti temizlenmiştir.
    * Özellik mühendisliği kapsamında gereksiz sütunlar çıkarılmıştır.
* **Model Geliştirme:** `LazyClassifier` kullanılarak çok sayıda model test edilmiş ve en yüksek performansı veren algoritmalar seçilmiştir.

## 📈 Model Performansları
Eğitilen modeller test verisi üzerinde yüksek başarı göstermiştir:
* **Logistic Regression:** %99.46 Doğruluk
* **K-Nearest Neighbors (KNN):** %100 Doğruluk
* **Random Forest:** %100 Doğruluk
* **Gradient Boosting:** %100 Doğruluk
* **Support Vector Machine (SVC):** %99.87 Doğruluk

Tüm modeller için **ROC AUC** skorları **1.00** olarak hesaplanmış ve karmaşıklık matrisleri (Confusion Matrix) ile performanslar doğrulanmıştır.
