# Customer Retention Intelligence - Technical Documentation

## Overview
This repository hosts the **Customer Retention Intelligence** system, a Flask-based web application serving a machine learning model for churn prediction. The system utilizes a Random Forest classifier to evaluate customer metrics and compute a retention probability score.

## Technical Architecture

The application follows a standard Model-View-Controller (MVC) pattern adapted for a micro-web service:

1.  **Frontend**: HTML5/CSS3 templates (`templates/index.html`) handling user input.
2.  **Backend API**: Flask (`app.py`) managing routing, data processing, and inference.
3.  **Inference Engine**: `scikit-learn` pipeline with pre-trained artifacts.

### Stack
-   **Runtime**: Python 3.x
-   **Web Framework**: Flask
-   **ML Framework**: scikit-learn
-   **Data Processing**: Pandas, NumPy
-   **Serialization**: Pickle

## Project Structure

```text
.
├── app.py                 # Main application entry point & API routes
├── models/                # Serialized model artifacts
│   ├── random_forest_model.pkl
│   ├── label_encoder.pkl
│   └── standard_scaler.pkl
├── templates/             # Jinja2 templates for UI
│   └── index.html
├── static/                # Static assets (CSS)
│   └── styles.css
├── data/                  # Raw and processed datasets
├── requirements.txt       # Python dependencies
└── README.md              # Technical documentation
```

## API Documentation

### `POST /predict`
Endpoint for real-time inference.

**Request Format**: `x-www-form-urlencoded`

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `international_plan` | string | 'yes'/'no' |
| `voice_mail_plan` | string | 'yes'/'no' |
| `account_length` | int | Duration of account in days |
| `number_vmail_messages` | int | Count of voicemail messages |
| `total_day_minutes` | float | Total minutes used during day |
| `total_day_calls` | float | Total calls made during day |
| `total_eve_minutes` | float | Total minutes used during evening |
| `total_eve_calls` | float | Total calls made during evening |
| `total_night_minutes` | float | Total minutes used during night |
| `total_night_calls` | float | Total calls made during night |
| `total_intl_minutes` | float | Total international minutes |
| `total_intl_calls` | float | Total international calls |
| `customer_service_calls` | int | Number of calls to CS |

**Response**: HTML Document containing inference result.

## Model Specifications

-   **Algorithm**: Random Forest Classifier
-   **Preprocessing**:
    -   **Categorical**: Label Encoding (custom pickle artifact)
    -   **Numerical**: Standard Scaling (`StandardScaler`)
-   **Artifact Loading**: Models are loaded into memory on application startup to ensure low-latency inference.

## Visual Artifacts & Dashboard Performance

The following visualizations illustrate data distribution, feature importance, and model performance metrics derived during the training phase.

### Feature Analysis
| Categorical Drivers | Target Distribution |
|---|---|
| ![Categorical Features](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/ce2e270e-2118-41b5-8207-1fccd2e98982) | ![Churn Target Variable](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/681e2805-d61e-4d56-be55-fa0495a5bfd5) |

### Demographics & Usage
| Customer Demographics | Distribution Metrics |
|---|---|
| ![Customer Information](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/234d902f-f514-4d2f-b28a-6d5813c67909) | ![Distribution Analysis](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/e72dbd50-9c94-4c44-bf89-1b3baa090a64) |

### Tenure Analysis
| Mean Tenure | Loyalty Correlation |
|---|---|
| ![Mean Tenure](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/0f8feb7e-d723-4061-beb6-62275d6a54b9) | ![Screenshot](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/5942dbb4-47c7-467e-a075-14dc47ca7572) |

### Dashboard Preview
| Executive View | Deep Dive |
|---|---|
| ![Overview](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/18855f1b-fefe-4317-bede-fb8219d67e9f) | ![detailed_insights](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/7c068b03-4cdb-4659-b3e3-c15dc481cd59) |

## Setup & Deployment

### Local Development

1.  **Clone Repository**
    ```bash
    git clone <https://github.com/Sujanraj0306/PowerBI_telecom_customer_churn_prediction>
    cd <https://github.com/Sujanraj0306/PowerBI_telecom_customer_churn_prediction>
    ```

2.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Run Application**
    ```bash
    python app.py
    ```
    Server will start at `http://127.0.0.1:5000`.

### Application Interface
| Input Form | Inference Result |
|---|---|
| ![Image 1](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction-ML-PowerBI/assets/143819712/9666462b-b639-4ba4-8739-ad43b9ae80f5) | ![Image 2](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction-ML-PowerBI/assets/143819712/25373380-8e11-4b4e-9673-651b0dd90f90) |

