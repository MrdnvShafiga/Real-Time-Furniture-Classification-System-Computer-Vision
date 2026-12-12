# Real-Time-Furniture-Classification-System-Computer-Vision

## AZ

Bu layihədə müxtəlif bucaqlardan çəkilmiş mebel şəkillərini 6 kateqoriya üzrə (`Bar Stool`, `Bed`, `Chair`, `Coffee Table`, `Dining Table`, `Dresser`) tanıyan dərin öyrənmə modeli qurulub. Model ImageNet-də öyrədilmiş **ConvNeXt-Base** əsasında transfer learning ilə öyrədilib və OpenCV ilə real vaxtda (webcam / video / şəkil) istifadə oluna bilər.

### İstifadə olunan data

**Mənbə:** Kaggle, "Furniture Dataset for Multi-Angle AI Training". Cəmi 10 364 şəkil, 6 sinif:

* **Bed:** 2 862 şəkil
* **Dining Table:** 2 355 şəkil
* **Dresser:** 1 974 şəkil
* **Bar Stool:** 1 665 şəkil
* **Chair:** 980 şəkil
* **Coffee Table:** 528 şəkil

**Bölgü (data leakage-in qarşısı):**
Eyni mebelin müxtəlif bucaqlardan çəkilmiş bir neçə şəkli olduğu üçün data təsadüfi yox, qovluq (obyekt) əsaslı bölünüb (hər sinif daxilində, `seed=42`): Train 6 973, Validation 1 617, Test 1 774 şəkil (təxminən 70/15/15). Notebookda hər sinif üçün qovluq sayı və splitlər arasında qovluq kəsişməsi olmadığı yoxlanılır.

### Nələr edilib

* **Preprocessing:**
  * Validation/Test üçün ConvNeXt-in öz transformu (`weights.transforms()`: resize, 224×224 center crop, ImageNet normalizasiyası).
  * Train üçün: `RandomResizedCrop(224, scale=0.6–1.0)`, `RandomHorizontalFlip`, `ColorJitter(brightness=0.3, contrast=0.3, saturation=0.2)` və ImageNet normalizasiyası.

* **Model:**
  * ImageNet-1K üzərində öyrədilmiş ConvNeXt-Base, son Linear qatı 6 sinfə uyğunlaşdırılıb. Loss: `CrossEntropyLoss`.

* **İki mərhələli təlim (AdamW + cosine annealing):**
  * **1-ci mərhələ:** backbone dondurulub, yalnız yeni təsnifat qatı öyrədilir (`lr = 1e-3`, 4 epox).
  * **2-ci mərhələ:** `features[-2:]` açılıb (`lr = 1e-5`, 4 epox).
  * Hər mərhələdə `CosineAnnealingLR` (hər batch-dan sonra addım), batch size 32, `seed=42`. Ən yaxşı validation accuracy verən çəkilər saxlanılır (2-ci mərhələ 1-ci mərhələnin ən yaxşısından başlayır).

* **Real-time inference (`realtime_inference.py`):**
  * OpenCV ilə kadr oxuma, BGR→RGB çevrilməsi, validation ilə eyni preprocessing, softmax, confidence threshold (threshold-dan aşağıdırsa `"uncertain"`), ardıcıl kadrlar üzrə ehtimalların ortalaması (smoothing) və istəyə görə horizontal-flip TTA. Threshold validation setində seçilir (notebookda müqayisə mövcuddur).

### Nəticələr
Model 1 774 şəkildən ibarət test setində **88.73% ümumi dəqiqlik (Accuracy)** və **0.830 Macro F1** nəticəsi göstərib (Dresser sinfində 0.980 F1-ə çatsa da, az nümunəli Coffee Table sinfində 0.339 F1 alıb). Real-time istifadə üçün validation setində `0.9` confidence threshold seçilib və bu həddə test setində kadrların **82.02%-i** qəbul edilərək **95.74% dəqiqlik** əldə olunub.

### Məhdudiyyətlər

* Test və validation bir neçə obyektdən ibarətdir, tək split və tək seed ilə qiymətləndirilib (cross-validation yoxdur).
* Class weight / oversampling tətbiq olunmayıb, ən kiçik sinif Coffee Table-dır.
* Model yalnız bu datasetdə qiymətləndirilib. Webcam şəraiti (işıq, fon, kamera keyfiyyəti) dataset şəkillərindən fərqlənə bilər (domain shift).
* ConvNeXt-Base böyük modeldir (~88.6M parametr), real-time üçün GPU məsləhətdir.
* Layihə təsnifatdır (classification), obyektin yerini (detection) tapmır.

