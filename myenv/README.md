# K-Nearest Neighbors (KNN) Classification on MNIST Dataset 🚀

This project implements and evaluates the K-Nearest Neighbors (KNN) algorithm for classifying handwritten digits from the MNIST dataset. It explores the impact of the 'K' parameter on classification accuracy, analyzes model behavior concerning overfitting and underfitting, and assesses model stability using cross-validation.

## 📚 Project Components

- **Dataset:** MNIST Handwritten Digits Dataset (60,000 training, 10,000 testing samples, 28x28 grayscale images).
- **Algorithm:** K-Nearest Neighbors (KNN) Classifier.
- **Analysis:**
    - Performance evaluation for various K values (1, 3, 5, 7, 9).
    - Confusion matrix analysis for detailed performance insights.
    - Cross-validation (5-fold) to ensure model stability and generalization.
- **Tools:** Python, Scikit-learn, Matplotlib, Seaborn, Pandas.

## 📈 Key Findings

- The KNN classifier achieved a peak accuracy of approximately **93%** on the MNIST test set, particularly with K=1 and K=3.
- Analysis of different K values revealed that smaller K values lead to higher accuracy but risk overfitting, while larger K values result in smoother decision boundaries but may cause underfitting.
- Cross-validation confirmed the model's consistent performance across different data splits.

## ⚙️ How to Run

1.  **Clone the repository:**
```bash
git clone <repository_url>
cd <project_directory>

