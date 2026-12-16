# Classification_Proj

## 1. Install dependencies

Tested with Python 3.14, PyTorch 2.15.0 and torchvision 0.29.2. Any recent Python 3 and PyTorch 2.x should work.

```bash
pip install -r requirements.txt
```

The first code cell of the notebook also installs any missing package.

## 2. Get the data

The dataset is [CIFAKE: Real and AI-Generated Synthetic Images](https://www.kaggle.com/datasets/birdy654/cifake-real-and-ai-generated-synthetic-images) on Kaggle: 120,000 images (train: 50,000 REAL + 50,000 FAKE; test: 10,000 REAL + 10,000 FAKE).

The notebook downloads it automatically:

```python
import kagglehub
path = kagglehub.dataset_download("birdy654/cifake-real-and-ai-generated-synthetic-images")
