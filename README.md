BCLG-FuseNet
Boundary-Conditioned Local–Global Fusion for Robust and Cross-Dataset Generalizable Burn Wound Segmentation

BCLG-FuseNet is a dual-encoder deep-learning framework for binary burn wound segmentation. It combines local spatial features from ResNet-50 with global contextual features from MiT-B2 using three Boundary-Conditioned Fusion (BCF) modules. Multi-scale boundary supervision is used to support wound-contour delineation.
Research code. This repository provides the training and evaluation notebook. The released notebook has its saved cell outputs removed to keep the file lightweight; run the cells to regenerate outputs, plots, and evaluation artifacts.
Architecture

- Local encoder: ImageNet-pretrained ResNet-50 for spatial and texture details.
- Global encoder: pretrained MiT-B2 for contextual representations.
- Boundary-Conditioned Fusion: local-query/global-key-value cross-attention at strides 8, 16, and 32, followed by a boundary-guided fusion gate and residual refinement.
- Decoder: progressive U-shaped decoder with high-resolution ResNet skip connections.
- Boundary supervision: auxiliary boundary heads at three resolutions, jointly trained with the binary segmentation objective.
Dataset
The benchmark combines three publicly available Roboflow sources. The audit started with 6,261 COCO-annotated images. After excluding 926 Burn Detection 1 images with unresolved category metadata and 348 PFA images without annotations, 4,987 eligible image–mask pairs were retained. From 9,567 annotation records, 7,719 valid burn polygons were selected for binary-mask generation.
Public data sources
Source	Dataset page	Eligible pairs
Burn Detection 1	Roboflow Universe	3,172
PFA	Roboflow Universe	444
Skin Burn	Roboflow Universe	1,371
Total		4,987


Pooled split
Source	Train	Validation	Internal test	Total
Burn Detection 1	2,216	325	631	3,172
PFA	310	47	87	444
Skin Burn	951	148	272	1,371
Total	3,477	520	990	4,987


All source images and masks are 640 × 640 in the prepared package. Images are RGB; masks are single-channel PNG with background value 0 and burn foreground value 255. The notebook resizes inputs to 512 × 512 for training and evaluates predictions at 640 × 640.
Dataset audit notes
Exact-pixel and manually confirmed shared-image groups were considered when assigning splits. The audit also identified perceptual near-duplicate candidates; residual candidates remain documented and should not be interpreted as confirmed duplicates. The three sources are related dataset exports, so the leave-one-source-out (LOSO) results are cross-export evaluation, not independent clinical-domain validation.
Results
The following results are from the 990-image pooled internal test set reported in the accompanying study.
Baseline comparison
Model	Parameters (M)	GFLOPs	Dice	IoU	BF1	HD95 (px)
U-Net (ResNet-50)	32.51	81.37	0.9200	0.8641	0.7698	27.47
DeepLabV3+ (ResNet-50)	40.35	138.28	0.9261	0.8737	0.7937	25.10
SegFormer-B2	27.35	120.93	0.9236	0.8698	0.7872	24.63
BCLG-FuseNet	56.00	113.75	0.9267	0.8757	0.8080	24.17


BF1: Boundary F1 with 7-pixel tolerance. Lower HD95 is better. BCLG-FuseNet's reported ASSD was 7.63 pixels.

The BF1 improvements over all three baselines were statistically significant (Holm-corrected p < 10⁻⁵). The Dice improvement over DeepLabV3+ was not statistically significant (p = 0.10); therefore, the principal comparative gain is boundary delineation rather than a significant Dice gain over every baseline.
Source-wise internal test performance
Test source	Test images	Dice	BF1
Burn Detection 1	631	0.9393	0.8337
PFA	87	0.7835	0.4850
Skin Burn	272	0.9431	0.8516


Cross-dataset generalization (LOSO)
Held-out source	Dice	IoU	BF1	HD95 (px)
Burn Detection 1	0.8789	0.8048	0.6774	40.04
PFA	0.7342	0.6078	0.3866	91.34
Skin Burn	0.9464	0.9072	0.8746	17.18
Mean ± SD	0.8532 ± 0.1084	0.7733 ± 0.1522	0.6462 ± 0.2455	49.52 ± 37.98


Robustness and calibration
Evaluation	Result
Mean Dice under 19 corruption types × 5 severity levels	0.8214
Retention of clean-test Dice	88.64%
Temperature scaling fitted on validation data	2.503
All-pixel ECE	0.000577
Boundary ECE	0.0432
Brier score	0.0204
NLL	0.0785
Entropy-based AURC	0.002663
Inference latency (Tesla T4)	19.41 ms/image
