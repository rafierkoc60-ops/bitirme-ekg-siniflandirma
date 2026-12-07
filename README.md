# MIT-BIH Aritmi Veri Tabanında Sınıf Dengesizliği ve Hasta Bazlı Değerlendirme

**Öğrenci:** Rafi Erkoç  
**Akademik Danışman:** Prof. Dr. Tolga Eren  
**Ders:** Bitirme Projesi 1 (2026-2027 Güz)  
**Bölüm:** Kırıkkale Üniversitesi — Elektrik-Elektronik Mühendisliği  
**Hedef Çağrı:** TEKNOFEST 2027 — Sağlıkta Yapay Zekâ Yarışması (0 TL bütçe, açık veri tabanlı yazılım projesi)

---

## 📌 Proje Özeti
Bu çalışmada, MIT-BIH Aritmi veri tabanındaki sınıf dengesizliğinin (N sınıfının baskınlığı; S, V ve F sınıflarının azlığı) Random Forest sınıflandırıcısı üzerindeki etkisi, hasta sızıntısını önleyen Chazal hasta-bazlı ayrımı (DS1 Eğitim, DS2 Test) ile incelenmiştir. Dört temel öznitelik (önceki RR, sonraki RR, yerel RR oranı ve R-tepe genliği) kullanılmıştır.

---

## 📊 Deneysel Sonuçlar (DS2 - 49.683 Atım Bağımsız Test Kümesi)

| Model | Makro-F1 | N Duyarlılık | S Duyarlılık | V Duyarlılık | F Duyarlılık |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1. Temel Model (Dengesiz)** | **0.460** | 0.956 | 0.022 | 0.753 | 0.245 |
| **2. Sınıf Ağırlıklı (Class-Weight)** | 0.447 | 0.964 | 0.019 | 0.743 | 0.108 |
| **3. Aşırı Örnekleme (Yalnızca DS1)** | 0.444 | 0.938 | 0.025 | **0.776** | 0.229 |

---

## 🔍 Tartışma ve Dürüst Değerlendirme
- **Dengeleme Neden Makro-F1'i Artırmadı?**  
  Eğitim kümesine uygulanan sınıf ağırlıklandırma ve aşırı örnekleme yöntemleri makro-F1 skorunu artırmamış (0.460'tan 0.447 ve 0.444'e gerilemiş), Supraventriküler (S) sınıfı duyarlılığı 0.022–0.025 bandında kalmıştır. Bunun nedeni, yalnızca 4 zamansal/genliksel özniteliğin atriyal kökenli S atımlarını normal N atımlarından ayırmada yetersiz kalmasıdır. P-dalgası morfolojisi olmaksızın ağırlık artırıldığında sahte pozitifler artmakta ve kesinlik düşmektedir. Ventriküler (V) sınıfı ise %75,3–%77,6 duyarlılıkla başarıyla ayrışmaktadır.

---

## 📁 Depo İçeriği
- `ekg_siniflandirma_modelleri.py`: DS1/DS2 ayrımı, model eğitimleri ve CSV üretim betiği.
- `karsilastirma_tablosu.csv`: 3 modelin tüm sınıf metriklerini içeren sonuç dosyası.
- `karsilastirma_matrisleri.png`: 3 modele ait normalize karmaşıklık matrisleri.
- `Bitirme_Projesi_Raporu_GitHub.pdf`: KKÜ Bitirme Projesi şablonuna uygun dönem raporu.
