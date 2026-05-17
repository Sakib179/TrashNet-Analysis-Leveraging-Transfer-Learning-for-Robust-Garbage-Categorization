# Garbage Dataset Classification

## What this project does
This project builds a deep learning model that classifies garbage images into 6 classes: cardboard, glass, metal, paper, plastic, and trash. The model uses transfer learning with MobileNetV2 and a two-phase fine-tuning strategy to get strong accuracy on the TrashNet dataset.

## Dataset
- Name: TrashNet
- Location in this repo: images/
- Total images: 13,901
- Classes: 6 (cardboard, glass, metal, paper, plastic, trash)
- Balance ratio (min/max): 0.834 (fairly balanced)

### Images per class
| Class | Count |
| --- | ---: |
| cardboard | 2,214 |
| glass | 2,500 |
| metal | 2,084 |
| paper | 2,315 |
| plastic | 2,288 |
| trash | 2,500 |

### Train/validation/test split
- Training: 9,732 images
- Validation: 2,084 images
- Test: 2,085 images

## Models used
### MobileNetV2 (transfer learning)
Two model variants were trained:
- Baseline (frozen base): only the new classifier head is trained.
- Fine-tuned: the full MobileNetV2 base is unfrozen and trained with a low learning rate.

## Results (from CVIS report)
- Best validation accuracy: 95.87%
- Final test accuracy: 94.24%
- Macro F1-score: 0.9426
- Mean AUC: 0.9960

Baseline vs. fine-tuned comparison:
| Metric | Baseline (frozen base) | Fine-tuned |
| --- | ---: | ---: |
| Best validation accuracy | 91.32% | 95.87% |
| Final test accuracy | N/A | 94.24% |

## How to run
1. Open the notebook: Garbage classification.ipynb
2. Run the cells from top to bottom.

## Project structure
- Garbage classification.ipynb: main training and evaluation notebook
- metadata.csv: file list with labels
- images/: dataset (6 class folders)
- logs/: TensorBoard training logs

## Notes
- Image size: 256x256
- Frameworks: TensorFlow/Keras, NumPy, scikit-learn
