# NeuroCog-ADNet

NeuroCog-ADNet is a machine learning project focused on the early detection of Alzheimer's Disease (AD) using advanced neural networks and data processing techniques.

## Project Structure and Contents

This repository contains a series of Jupyter Notebooks that outline the entire machine learning pipeline, from data exploration to model training:

- **`01_data_exploration.ipynb`**: Initial exploratory data analysis (EDA) to understand the underlying distributions, patterns, and characteristics of the dataset.
- **`02_preprocessing.ipynb`**: Data cleaning and preprocessing steps. This includes handling missing values, normalization, and preparing the data for feature extraction.
- **`03_feature_extraction(new).ipynb`** & **`03_feature_extraction(old).ipynb`**: Notebooks dedicated to extracting meaningful features from the preprocessed data (e.g., EEG signals or cognitive test results). The `new` notebook contains the latest and most optimized approaches.
- **`04_feature_selection.ipynb`**: Methods for selecting the most relevant features to improve model performance and reduce dimensionality.
- **`05_model_training.ipynb`** & **`05_model_training(old).ipynb`**: The core machine learning segment where various deep learning models are constructed, trained, and evaluated. 
- **`data/`**: Directory containing the datasets used in the notebooks. (Note: Large datasets might not be tracked directly in the repo).
- **`models/`**: Directory where trained model checkpoints and final models are saved.

## How to Use

1. **Environment Setup**: Ensure you have a working Python environment (preferably 3.8+) with Jupyter Notebook or JupyterLab installed.
2. **Install Dependencies**: Install the required libraries. Typically, you will need:
   ```bash
   pip install numpy pandas matplotlib scikit-learn tensorflow keras
   ```
   *(Note: Adjust the installation depending on whether you are using PyTorch or TensorFlow, and other specific libraries used in the notebooks)*
3. **Run Notebooks**: Open the notebooks in sequence from `01` to `05` to reproduce the workflow.
   ```bash
   jupyter notebook
   ```
4. **Data**: Place the necessary datasets in the `data/` folder before running `01_data_exploration.ipynb`.


