# Çalışan İşten Ayrılma Tahmini

Makine Öğrenmesine Giriş dersi dönem projesi (Bandırma Onyedi Eylül Üniversitesi, Bilgisayar Mühendisliği).

Bir çalışanın şirketten ayrılıp ayrılmayacağını (`Attrition`: Yes / No) tahmin eden bir **ikili sınıflandırma** modeli ve ayrılmayla ilişkili faktörlerin analizi.

## Veri seti

[IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) (Kaggle): 1470 çalışan, 35 sütun, eksik değer yok. Ayrılanlar yaklaşık %16, yani sınıflar dengesiz.

> Veri IBM veri bilimcileri tarafından kurgulanmıştır, gerçek bir şirket verisi değildir. Bu depoya dahil edilmemiştir; Kaggle'dan indirip `WA_Fn-UseC_-HR-Employee-Attrition.csv` adıyla notebook ile aynı klasöre koyun.

## Yöntem

1. **Veri hazırlığı:** 4 gereksiz sütun atıldı (`EmployeeCount`, `StandardHours`, `Over18`, `EmployeeNumber`), hedef 0/1'e çevrildi, sayısal sütunlar standartlandı, kategorik sütunlar one-hot kodlandı. Veri %80 eğitim / %20 test olarak, sınıf oranı korunarak (`stratify`) bölündü.
2. **Veri sızıntısı önlemi:** Ön işleme ve model tek bir `Pipeline` içinde; dönüşümler yalnızca eğitim verisinden öğrenildi. Test seti sonda bir kez kullanıldı.
3. **Modeller:** Dummy (baseline), Logistic Regression, Random Forest. Dengesizlik için `class_weight="balanced"`.
4. **Değerlendirme:** 5 katlı stratified cross-validation. Accuracy yerine ROC-AUC, recall, precision ve F1 kullanıldı (hep "kalır" diyen model ~%84 accuracy alır).
5. **Ayar:** En iyi model `GridSearchCV` ile ayarlandı.
6. **Yorumlama:** Test setinde permutation importance.

## Sonuçlar

**Cross-validation (eğitim verisi, 5 kat ortalaması)**

| Model | ROC-AUC | Recall | Precision | F1 |
|---|---|---|---|---|
| Dummy | 0,500 | 0,000 | 0,000 | 0,000 |
| Logistic Regression | 0,827 | 0,737 | 0,372 | 0,492 |
| Random Forest | 0,800 | 0,174 | 0,888 | 0,285 |

![Model karşılaştırması](images/model_karsilastirma.png)

En iyi model Logistic Regression oldu. `GridSearchCV` ile `C` değeri ayarlandı (`C = 0,1`): ROC-AUC 0,827 → 0,831.

**Test seti (294 çalışan, 47 ayrılan)**: ROC-AUC **0,812**.

| Eşik | Recall | Precision | F1 |
|---|---|---|---|
| 0,5 | 0,68 | 0,38 | 0,49 |
| 0,30 | 0,85 | 0,27 | 0,41 |

Eşik 0,30'da 47 ayrılan çalışanın 40'ı yakalandı, 7'si kaçırıldı; buna karşılık 106 yanlış alarm verildi. Eşik 0,30, test setine bakılmadan önce belirlendi. Hangi eşiğin kullanılacağı bir iş kararıdır.

| Confusion matrix (eşik 0,30) | ROC eğrisi |
|---|---|
| ![Confusion matrix](images/confusion_matrix.png) | ![ROC](images/roc_curve.png) |

**En önemli özellikler (permutation importance):** `OverTime` (açık ara birinci), `NumCompaniesWorked`, `YearsSinceLastPromotion`, `BusinessTravel`, `MaritalStatus`.

![Permutation importance](images/permutation_importance.png)

Veri keşfinde de aynı işaret görüldü: fazla mesai yapanlarda ayrılma oranı %30,5, yapmayanlarda %10,4.

## Karbon ayak izi

Colab'da (yalnızca CPU) harcanan enerji elle hesaplandı: toplam yaklaşık **0,149 kg CO₂e** (0,2975 kWh). Güç (85 W), emisyon katsayısı (0,5 kg CO₂/kWh) ve süreler (3,5 saat) ölçülmedi, varsayımdır; bu yüzden sonuç tahmini bir üst sınır olarak okunmalıdır.

## Sınırlılıklar

- Veri kurgusaldır ve küçüktür (1470 satır, yaklaşık 240 ayrılan); test setinde yalnızca 47 ayrılan vardır, bu nedenle ölçümlerin belirsizliği yüksektir.
- Bulgular ve özellik önemleri ilişkiyi gösterir, nedenselliği kanıtlamaz.
- Birbirine çok bağlı özellikler (gelir, iş seviyesi, kıdem) yorumu zorlaştırır.

## Nasıl çalıştırılır

1. `calisan_ayrilma_tahmin.ipynb` dosyasını [Google Colab](https://colab.research.google.com)'a yükleyin (Dosya → Not defterini yükle).
2. Veri setini (`WA_Fn-UseC_-HR-Employee-Attrition.csv`) Colab'ın dosyalar panelinden yükleyin.
3. Çalışma zamanı → Tümünü çalıştır.

Yerelde çalıştırmak için: `pip install -r requirements.txt`

## Ekip

Özlem Ş., M. K., E. E., Ö. B.

Görev dağılımı: veri hazırlığı ve pipeline, veri keşfi (EDA), modelleme ve hiperparametre ayarı, test değerlendirmesi / yorumlama / karbon ayak izi.
