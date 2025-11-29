# Fake News Detection

This repository contains a machine learning pipeline designed to classify news articles as 'Real' or 'Fake' using Natural Language Processing (NLP). The project demonstrates an end-to-end workflow, from text preprocessing and feature extraction to model training and evaluation.

## Project Structure

*   `nlp-fake-news-detector.ipynb`: The main Jupyter Notebook containing the code for data loading, preprocessing, visualization, model training, and evaluation.
*   `News.csv`: The dataset file (see [Dataset](#dataset) section).
*   `requirements.txt`: List of Python dependencies required to run the project.
*   `.gitignore`: Specifies files to be ignored by git (e.g., the large `News.csv` dataset).
*   `README.md`: Project documentation.

## Dataset

The project uses the `News.csv` dataset, which contains news articles labeled as 'Real' or 'Fake'.

*   **Download:** [Download from Google Drive](https://drive.google.com/file/d/1EWZQYtSk6JfIJbqoCV9uTy8lcJGhJv1K)
*   **Setup:** Download the file and place it in the project root directory.
*   **Note:** The `News.csv` file is large (~100MB+) and is excluded from the repository via `.gitignore`.

## Setup & Installation

1.  **Clone the repository** (if applicable) or download the project files.
2.  **Install Dependencies**:
    Ensure you have Python installed. Run the following command to install the required libraries:
    ```bash
    pip install -r requirements.txt
    ```
    *Dependencies include: `pandas`, `seaborn`, `matplotlib`, `nltk`, `wordcloud`, `scikit-learn`, `tqdm`.*

## Project Workflow

The `nlp-fake-news-detector.ipynb` notebook follows these steps:

1.  **Data Loading**:
    *   Loads `News.csv` using pandas.
    *   Drops unnecessary columns: `title`, `subject`, `date`.

2.  **Preprocessing**:
    *   **Text Cleaning**: Sanitization of input text via Regex to eliminate noise and special characters.
    *   **Case Normalization**: Standardization of text to lowercase to ensure consistency.
    *   **Stopword Filtering**: Elimination of high-frequency, low-information words (e.g., 'the', 'is') using the NLTK corpus to enhance feature quality.
    *   *Note: While `PorterStemmer` is imported, the current implementation focuses on tokenization and stopword removal.*

3.  **Visualization**:
    *   **Class Distribution**: Plots the count of Real vs. Fake news using Seaborn.
    *   **Word Clouds**: Generates word clouds to visualize the most frequent words in both Real and Fake news categories.
    *   **Top Words Analysis**: Displays a bar chart of the top 20 most frequent words in the dataset.

4.  **Model Training**:
    *   **Train-Test Split**: Splits the data into training (75%) and testing (25%) sets.
    *   **Feature Engineering**: Text data is transformed into numerical feature vectors using **TF-IDF (Term Frequency-Inverse Document Frequency)**. This technique highlights words that are unique to specific documents while downweighting common terms, improving the model's ability to discern distinct patterns in fake vs. real news.
    *   **Models**:
        *   **Logistic Regression**: A statistical model for binary classification.
        *   **Decision Tree Classifier**: A tree-structured classifier.

5.  **Evaluation**:
    *   **Performance Metrics**: Models are evaluated based on accuracy scores across both training and validation splits.
    *   **Error Analysis**: A Confusion Matrix is generated for the Decision Tree classifier to visualize misclassifications and assess the balance between precision and recall.

## Usage

1.  Open the terminal or command prompt.
2.  Navigate to the project directory.
3.  Launch Jupyter Notebook:
    ```bash
    jupyter notebook
    ```
4.  Open `nlp-fake-news-detector.ipynb` and run the cells sequentially.
