# KNN Iris Classifier

This project demonstrates a K-Nearest Neighbors (KNN) classifier for the Iris dataset.

## Features
- Hyperparameter tuning for KNN (k selection).
- Model training and evaluation.
- Console-based user input for custom predictions.
- Accuracy and Balanced Accuracy.

## Requirements
- Python 3.10
- pandas
- scikit-learn
- streamlit

## Setup
```bash
git clone https://github.com/kimjkyung/CAU-AID-Class.git
cd CAU-AID-Class
pip install -r requirements.txt
```

## Usage
1. Run the script:
   ```bash
   python lec13_base.py
   ```
2. Enter the number of neighbors (k).
3. View the accuracy and balanced accuracy.
4. Enter sepal.length and petal.length in the format value1,value2.

To run the web application:
```bash
streamlit run lec13_streamlit.py
```

## Example
```text
Enter the number of neighbors (k) for KNN: 3
Model Accuracy: 0.95
Balanced Accuracy: 0.96
Enter sepal length and petal length: 5.1,1.8
Predicted Label: Setosa
```

## Notes
- Ensure that the input values are numeric and correctly formatted.
- Ensure that iris.csv is located in the project directory.

## License
This project is licensed under the [MIT License](https://opensource.org/license/mit).

## Author
Developed by [Kim Jae Kyung](https://github.com/kimjkyung).
