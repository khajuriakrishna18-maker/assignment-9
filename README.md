# Assignment 9 — Image Classification using CNN (Cats vs Dogs)

## Objective
Build and evaluate a Convolutional Neural Network (CNN) that automatically classifies pet images as **Cat** or **Dog**, to support an animal welfare organization's image classification workflow.

## Dataset
- **Name:** Dog and Cat Classification Dataset
- **Source:** [Kaggle — bhavikjikadara/dog-and-cat-classification-dataset](https://www.kaggle.com/datasets/bhavikjikadara/dog-and-cat-classification-dataset)
- The raw dataset is **not included in this repository**. Download it directly from the Kaggle link above (see [dataset license](https://www.kaggle.com/datasets/bhavikjikadara/dog-and-cat-classification-dataset) before redistributing).

## Libraries Used
- `tensorflow` / `keras` — model building, training, data generators
- `numpy`, `pandas` — data handling
- `matplotlib`, `seaborn` — visualization
- `scikit-learn` — evaluation metrics (precision, recall, F1, confusion matrix)

## Methodology
1. **Data Understanding** — loaded the dataset, inspected folder structure, visualized 5 sample images, and identified class count, image dimensions, and total image count.
2. **Data Preprocessing** — resized all images to 128×128, normalized pixel values to [0,1], and split the data into 80% training / 20% testing using Keras' `ImageDataGenerator`.
3. **Model Development** — built and trained a CNN (architecture below) for 10 epochs using the Adam optimizer and binary cross-entropy loss.
4. **Model Evaluation** — evaluated the trained model on the held-out test set using accuracy, precision, recall, F1-score, a confusion matrix, and accuracy/loss curves.
5. **Conclusion** — summarized key findings and CNN characteristics.

## CNN Architecture

| Layer | Details |
|---|---|
| Conv2D | 32 filters, 3×3, ReLU |
| MaxPooling2D | 2×2 |
| Conv2D | 64 filters, 3×3, ReLU |
| MaxPooling2D | 2×2 |
| Conv2D | 128 filters, 3×3, ReLU |
| MaxPooling2D | 2×2 |
| Flatten | — |
| Dense | 128 neurons, ReLU |
| Dense (Output) | 1 neuron, Sigmoid |

**Compilation:** Optimizer = Adam · Loss = Binary Crossentropy · Metric = Accuracy
**Training:** 10 epochs

## Results

| Metric | Value |
|---|---|
| Test Accuracy | 0.8273 |
| Precision | 0.7819 |
| Recall | 0.9080 |
| F1-Score | 0.8402 |

Confusion matrix and accuracy/loss-vs-epoch plots are generated in `Assignment-9.ipynb`.

### Observations
1. Training accuracy steadily increased from 62.9% in the first epoch to 98.0% by the final epoch, while validation accuracy peaked at around 84.2% before dropping slightly to 82.7%.
2. The large gap between training accuracy (98.0%) and validation accuracy (82.7%) indicates overfitting. The model learned the training data very well but did not generalize equally well to unseen images.
3. The model performs better on the Dog class in terms of recall (90.8%) but predicts the Cat class more precisely (89% precision). Overall, the F1-score of 84.0% indicates good classification performance.
4. The training loss continuously decreased, whereas the validation loss started increasing after approximately the 5th epoch, confirming that the model began to overfit despite improvements in training accuracy.

## Conclusion
This project developed a Convolutional Neural Network to classify pet images as cats or dogs, achieving a test accuracy of [insert your accuracy]% with corresponding precision, recall, and F1-scores reported above. The convolutional layers proved essential, automatically learning spatial features such as edges, textures, and shapes directly from raw pixels without manual feature engineering, while the pooling layers reduced spatial dimensions and computational load while preserving the most informative features. Compared to a standard Artificial Neural Network (ANN), the CNN's key advantage is its use of local receptive fields and shared weights, which preserves spatial relationships between pixels and drastically cuts the number of parameters needed, improving both efficiency and generalization on image data. A notable limitation is that CNNs require large volumes of labeled training data and significant computational resources, and can struggle with images that differ substantially in scale, angle, or lighting from the training set.

## How to Run
1. Clone this repository.
2. Download the dataset from the [Kaggle link](https://www.kaggle.com/datasets/bhavikjikadara/dog-and-cat-classification-dataset) and extract it locally (or use the Kaggle API — instructions in the notebook).
3. Update `DATASET_DIR` in `Assignment-9.ipynb` to point to your extracted dataset folder.
4. Install dependencies: `pip install tensorflow scikit-learn matplotlib seaborn pandas`
5. Run all cells in `Assignment-9.ipynb` in order.

## Repository Structure
```
.
├── Assignment-9.ipynb
└── README.md
```
