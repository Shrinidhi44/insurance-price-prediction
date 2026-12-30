# Insurance Premium Price Prediction

## Project Overview

The **Insurance Premium Price Prediction** project is a Machine Learning-based web application that predicts an individual's estimated insurance premium based on personal and lifestyle-related information.

The application uses a **Gradient Boosting Regressor** model to generate premium predictions. It provides a simple and interactive interface built using Streamlit, allowing users to enter their details and receive an estimated insurance premium.

## Features

- Predicts estimated insurance premium using a trained Machine Learning model.
- Interactive web interface developed using Streamlit.
- Accepts multiple input features, including age, gender, BMI, smoking habits, number of children, and region.
- Performs data preprocessing and categorical encoding.
- Displays the predicted insurance premium based on user inputs.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine Learning and preprocessing |
| Gradient Boosting | Prediction model |
| Streamlit | Web application interface |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Pickle | Loading the trained model |

## Input Features

The application collects the following information:

| Feature | Description |
|---|---|
| Age | Age of the individual |
| Gender | Male or Female |
| BMI | Body Mass Index |
| Smoker | Smoking status (Yes/No) |
| Children | Number of children |
| Region | Residential region |

## Machine Learning Model

The application uses a pre-trained **Gradient Boosting model** stored in `model_gb.pkl`.

The model receives the processed input features and generates a prediction. The predicted output is transformed using an exponential function to obtain the estimated insurance premium.

## Project Structure

```text
insurance-price-prediction/
│
├── app.py
├── model_gb.pkl
├── requirements.txt
└── README.md
```

## Installation and Setup

Follow these steps to run the project locally.

**1. Clone the repository**

```bash
git clone https://github.com/Shrinidhi44/insurance-price-prediction.git
```

**2. Navigate to the project directory**

```bash
cd insurance-price-prediction
```

**3. Install the required dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the Streamlit application**

```bash
streamlit run app.py
```

**5. Open the application**

After executing the command, Streamlit will provide a local URL in your terminal. Open that URL in your browser to access the application.

## Application Workflow

1. Launch the Streamlit web application.
2. Enter personal information such as age, gender, BMI, and number of children.
3. Select smoking status and residential region.
4. Click the **Predict** button.
5. View the estimated insurance premium.

## Learning Outcomes

Through this project, I gained practical experience in:

- Understanding and applying Machine Learning concepts.
- Working with the Scikit-learn library.
- Using a Gradient Boosting model for regression.
- Performing data preprocessing and feature encoding.
- Integrating a trained Machine Learning model into a Streamlit application.
- Building an interactive web application using Python.

## Disclaimer

This application provides experimental insurance premium estimates based on a Machine Learning model. The predictions are for educational and demonstration purposes only and should not be considered actual insurance quotations or financial advice.

## Author

**Shrinidhi M Hegde**

GitHub: [Shrinidhi44](https://github.com/Shrinidhi44)

---

If you find this project interesting, feel free to explore the repository and provide feedback!
