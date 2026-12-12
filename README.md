Bu layihədə müxtəlif bucaqlardan çəkilmiş mebel şəkillərini 6 kateqoriya üzrə (Bar Stool, Bed, Chair, Coffee Table, Dining Table, Dresser) tanıyan dərin öyrənmə modeli qurulub. Model ImageNet-də öyrədilmiş ConvNeXt-Base əsasında transfer learning ilə öyrədilib və OpenCV ilə real vaxtda (webcam / video / şəkil) istifadə oluna bilər.

İstifadə olunan data

Mənbə: Kaggle, "Furniture Dataset for Multi-Angle AI Training". Cəmi 10 364 şəkil, 6 sinif:

Sinif	Şəkil sayı
Bed	2 862
Dining Table	2 355
Dresser	1 974
Bar Stool	1 665
Chair	980
Coffee Table	528

Bölgü (data leakage-in qarşısı): eyni mebelin müxtəlif bucaqlardan çəkilmiş bir neçə şəkli olduğu üçün data təsadüfi yox, qovluq (obyekt) əsaslı bölünüb (hər sinif daxilində, seed=42): Train 6 973, Validation 1 617, Test 1 774 şəkil (təxminən 70/15/15). Notebookda hər sinif üçün qovluq sayı və splitlər arasında qovluq kəsişməsi olmadığı yoxlanılır.

Nələr edilib
Preprocessing: Validation/Test üçün ConvNeXt-in öz transformu (weights.transforms(): resize, 224×224 center crop, ImageNet normalizasiyası). Train üçün: RandomResizedCrop(224, scale=0.6–1.0), RandomHorizontalFlip, ColorJitter(brightness=0.3, contrast=0.3, saturation=0.2) və ImageNet normalizasiyası.
Model: ImageNet-1K üzərində öyrədilmiş ConvNeXt-Base, son Linear qatı 6 sinfə uyğunlaşdırılıb. Loss: CrossEntropyLoss.
İki mərhələli təlim (AdamW + cosine annealing):
1-ci mərhələ: backbone dondurulub, yalnız yeni təsnifat qatı öyrədilir. lr = 1e-3, 4 epox.
2-ci mərhələ: features[-2:] açılıb, lr = 1e-5, 4 epox.
Hər mərhələdə CosineAnnealingLR (hər batch-dan sonra addım), batch size 32, seed=42. Ən yaxşı validation accuracy verən çəkilər saxlanılır (2-ci mərhələ 1-ci mərhələnin ən yaxşısından başlayır).
Real-time inference (realtime_inference.py): OpenCV ilə kadr oxuma, BGR→RGB, validation ilə eyni preprocessing, softmax, confidence threshold (threshold aşağıdırsa "uncertain"), ardıcıl kadrlar üzrə ehtimalların ortalaması (smoothing), istəyə görə horizontal-flip TTA. Threshold validation setində seçilir (notebookda cədvəl var).

Dining Table: 0.851

Coffee Table: 0.412 (The low number of images in this class and the visual confusion of coffee tables with dining tables lowered the result).

