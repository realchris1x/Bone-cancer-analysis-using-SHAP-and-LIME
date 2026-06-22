🦴 Bone Cancer SHAP & LIME Lab — Full Breakdown

📦 Dataset Name
Synthetic Bone Cancer Clinical Dataset

Modelled on real TCIA (The Cancer Imaging Archive) + published osteosarcoma studies.

Generated inside the notebook using numpy — no download needed.

👥 Dataset at a Glance

600 patients
12 input features + 1 target label
55% malignant, 45% benign (mirrors real biopsy referral rates)


🔢 Features
FeatureWhat it meansWhy it mattersagePatient's ageOsteosarcoma peaks at 10–25 yrssex0=female, 1=maleMales slightly higher risktumour_size_cmTumour diameter in cmLarger = more likely malignantalpAlkaline phosphatase (U/L)Elevated in active bone tumoursldhLactate dehydrogenase (U/L)High = aggressive tumour activitycortical_destructionBone cortex broken? (0/1)Strong malignancy signalperiosteal_reactionSunburst pattern on X-ray? (0/1)Classic osteosarcoma signsoft_tissue_extensionTumour left the bone? (0/1)Late-stage malignancy signpain_scoreSelf-reported pain 0–10Malignant = higher painlocation_codeWhich bone (femur=0, tibia=1…)Femur most common malignant sitewbcWhite blood cell countElevated = immune responsehaemoglobinHb level (g/dL)Low = tumour consuming resourcestarget0=Benign, 1=MalignantWhat we predict

⚙️ Implementation Steps
Step 1 — Train the model

Algorithm: Random Forest (100 decision trees)
Split: 80% train / 20% test
Stratified so class balance is preserved in both sets

Key formula — Random Forest prediction:
Final prediction = majority vote across 100 trees
Probability     = fraction of trees voting "Malignant"

Step 2 — SHAP Explanations
SHAP answers: "How much did each feature push this prediction?"
Core formula:
prediction = base_value + SHAP(age) + SHAP(alp) + SHAP(ldh) + ...

base_value = average model output across all training patients
Each SHAP value = that feature's individual contribution
Positive SHAP → pushes toward Malignant
Negative SHAP → pushes toward Benign

Comes from Shapley values in game theory:
φᵢ = average marginal contribution of feature i
     across all possible feature orderings

Step 3 — LIME Explanations
LIME answers: "What simple rule explains this one prediction locally?"
Process:
1. Take patient X
2. Generate 1000 random "neighbour" patients nearby
3. Ask the Random Forest to predict all neighbours
4. Fit a simple LINEAR model on those predictions
5. Linear model's coefficients = LIME weights
LIME formula:
explanation = argmin [ L(f, g, πₓ) + Ω(g) ]

L  = how well linear model g matches black-box f near x
πₓ = proximity weighting (closer neighbours matter more)
Ω  = complexity penalty (keeps it simple)

📊 Graphical Representations
1. EDA Histograms (Step 4)

8 features plotted side by side
Red = Malignant, Green = Benign
Shows which features visually separate the two groups

2. SHAP Summary / Beeswarm (Step 6)

Every dot = one patient
X-axis = SHAP value (impact magnitude)
Color = feature value (red=high, blue=low)
Features ranked top→bottom by importance

3. SHAP Bar Plot (Step 7)

Mean |SHAP| per feature
Single global importance ranking
Cleaner than beeswarm — good for reports

4. SHAP Waterfall (Step 8)

For ONE patient
Shows each feature's + or − push
Starts at base value, ends at final prediction

5. SHAP Force Plot (Step 9)

Same info as waterfall, horizontal arrow style
Red arrows push right (toward Malignant)
Blue arrows push left (toward Benign)

6. SHAP Dependence Plot (Step 10)

X = feature value (e.g. ALP level)
Y = its SHAP value
Color = auto-detected interacting feature
Shows non-linear relationships

7. LIME Bar Chart (Step 11)

For ONE patient
Shows rule conditions (e.g. alp > 250)
Bar length = how strongly that rule matters

8. SHAP vs LIME Side-by-Side (Step 12)

Left panel: SHAP values
Right panel: LIME weights
Same patient, same colours
Directly compare which method agrees / disagrees


⚖️ SHAP vs LIME Comparison
SHAPLIMEBasisGame theoryLocal linear fitScopeGlobal + LocalLocal onlySame result every run?✅ Yes❌ VariesSpeedFast (TreeSHAP)SlowerOutput styleRaw numbersIf-then rulesWorks on any model?TreeSHAP = tree only✅ YesBest forResearch, auditsExplaining to doctors
