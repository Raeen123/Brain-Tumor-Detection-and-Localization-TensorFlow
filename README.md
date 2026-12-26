# Brain Tumor Detection and Localization from MRI

**Raeen Ahani Azari**

TensorFlow / Keras, EfficientNet-B0, two outputs (tumor probability and bounding box), Grad-CAM, TensorBoard.

| Test metric | Value |
|---|---|
| AUC | 0.9998 |
| Sensitivity | 0.9523 |
| Specificity | 1.0 |
| Mean IoU | 0.5308 |
| Recall at IoU 0.5 | 0.5709 |
| Grad-CAM pointing game | 0.39 |

## Limitations
- 2D slices, one box per image (largest lesion).
- No patient IDs, so patient-level leakage cannot be ruled out.
- No-tumor images come from a different source than tumor images, which can create shortcuts.
- No external validation. Not for clinical use.

## Data
BRISC 2025 (Fateh et al., arXiv:2506.14318), CC BY 4.0.

## Figures

![01_format_per_class](figures/01_format_per_class.png)

![02_samples](figures/02_samples.png)

![03_augmentation](figures/03_augmentation.png)

![04_learning_curves](figures/04_learning_curves.png)

![05_calibration](figures/05_calibration.png)

![06_detection](figures/06_detection.png)

![07_localization](figures/07_localization.png)

![08_random_results](figures/08_random_results.png)

![09_worst_boxes](figures/09_worst_boxes.png)

![10_detection_errors](figures/10_detection_errors.png)

![11_gradcam](figures/11_gradcam.png)

![12_gradcam_scores](figures/12_gradcam_scores.png)

![13_attribution_methods](figures/13_attribution_methods.png)

![14_deletion_test](figures/14_deletion_test.png)

![15_perturbations](figures/15_perturbations.png)

![16_robustness](figures/16_robustness.png)
