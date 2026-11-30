# Havayolu Yolcu Memnuniyeti Tahmini ve Veri Madenciligi Algoritmalarinin Karsilastirilmasi

Bu proje, ucus deneyimi verilerinden yolcu memnuniyetini siniflandirir ve farkli veri madenciligi algoritmalarinin sonuclarini karsilastirir.

## Icerik

- `analiz.ipynb`: Kesifsel veri analizi, veri on isleme, model karsilastirmasi, hiperparametre optimizasyonu ve ozellik secimi.
- `train.csv`, `test.csv`: Egitim ve test veri setleri.
- PNG dosyalari: Analiz ve model sonuclarini gorsellestiren grafikler.

Notebook; Lojistik Regresyon, K-En Yakin Komsu, Karar Agaci ve Random Forest modellerini inceler. Random Forest icin `RandomizedSearchCV` ile hiperparametre aramasi da yapilir.

## Calistirma

Python 3 ile Jupyter Notebook'u baslatin, `analiz.ipynb` dosyasini acin ve hucreleri sirayla calistirin. Veri dosyalarinin notebook ile ayni klasorde bulunmasi gerekir.

Gerekli paketler: `pandas`, `numpy`, `matplotlib`, `seaborn` ve `scikit-learn`.
