# Climate Visibility Prediction

## Problem Statement
The objective of this project is to develop a machine learning model that can accurately predict the maximum visibility distance in a given location and weather condition. The model takes into account various weather parameters such as humidity, temperature, wind speed, and atmospheric pressure, as well as geographical features such as elevation, terrain, and land cover. The model is trained on a large dataset of historical weather and visibility data and validated using a separate test dataset. The ultimate goal is to provide a tool that can help improve safety and efficiency in various applications such as aviation, transportation, and outdoor activities.

---

## Tech Stack Used
* **Backend Framework:** Flask / FastAPI
* **Machine Learning:** K-Means Clustering, Logistic Regression, Scikit-Learn
* **Containerization:** Docker
* **Database:** MongoDB
* **Deployment/Infrastructure:** AWS S3, Azure, GitHub Actions

---

## Project Architecture

The architecture is divided into the following modules:
1. **Data Ingestion:** Reads the dataset from the source and splits it into training and testing data.
2. **Data Validation:** Ensures the data schema and types are consistent with expectations.
3. **Data Transformation:** Handles missing values, performs scaling, and encodes categorical features to prepare the data for the model.
4. **Data Clustering:** Uses K-Means clustering to group similar data points, allowing specialized models to train on distinct clusters for better accuracy.
5. **Model Trainer:** Discovers the best model via hyperparameter tuning (GridSearchCV) and trains Logistic Regression (or equivalent models) per cluster.
6. **Model Evaluation:** Evaluates the models against testing data and registers the best model.
7. **Model Pusher:** Deploys the trained model file (`model.pkl`) to production.

![Project Architecture](https://user-images.githubusercontent.com/71321529/192722336-54016f79-89ef-4c8c-9d71-a6e91ebab03f.jpeg)

### Data Collection Architecture
![Data Collection Architecture](https://user-images.githubusercontent.com/71321529/192721926-de265f9b-f301-4943-ac7d-948bff7be9a0.jpeg)

### Deployment Architecture
![Deployment](https://user-images.githubusercontent.com/104005791/199660875-c8e63457-432a-44cb-8a95-800870f3da15.png)

---

## Models Used

1. **[K-Means](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)** for clustering the datasets into similar groups.
2. **[Logistic Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)** for classification and final prediction.

After hyperparameter optimization using `GridSearchCV`, these models are organized in a pipeline to serve predictions.

---

## Directory Structure

`src` is the main package folder containing all the core machine learning logic:
* `components/` - Data Ingestion, Validation, Transformation, Clustering, Trainer, Evaluation, and Pusher.
* `pipeline/` - Training Pipeline and Prediction Pipeline.
* `logger.py` and `exception.py` - Custom Logging and Exception handling for enhanced debugging.
* `app.py` - Flask web application to serve the model.

---

## How to Run

### Prerequisites
* Python 3.7+
* MongoDB Atlas account (with the dataset loaded).

### Local Setup

**Step 1. Clone the repository.**
```bash
git clone https://github.com/Poornachandra-dh/Climate_visibility.git
cd Climate_visibility
```

**Step 2. Create and activate a Conda environment.**
```bash
conda create --prefix venv python=3.7 -y
conda activate ./venv
```

**Step 3. Install the requirements.**
```bash
pip install -r requirements.txt
```

**Step 4. Export the environment variables.**
Ensure you set your AWS and MongoDB credentials before running:
```bash
export AWS_ACCESS_KEY_ID="<AWS_ACCESS_KEY_ID>"
export AWS_SECRET_ACCESS_KEY="<AWS_SECRET_ACCESS_KEY>"
export AWS_DEFAULT_REGION="<AWS_DEFAULT_REGION>"
export MONGODB_URL="<MONGODB_URL>"
```
*(On Windows, use `set` instead of `export`)*

**Step 5. Run the application server.**
```bash
python app.py
```

* The Flask application will be running on `http://localhost:8062/`
* To trigger manual training: `http://localhost:8062/train`
* To perform a prediction: navigate to `http://localhost:8062/predict`

---

## Run with Docker

1. Ensure Docker is installed and running.
2. Build the Docker image:
```bash
docker build --build-arg AWS_ACCESS_KEY_ID=<AWS_ACCESS_KEY_ID> \
             --build-arg AWS_SECRET_ACCESS_KEY=<AWS_SECRET_ACCESS_KEY> \
             --build-arg AWS_DEFAULT_REGION=<AWS_DEFAULT_REGION> \
             --build-arg MONGODB_URL=<MONGODB_URL> -t climate-visibility .
```
3. Run the Docker container:
```bash
docker run -d -p 8062:8062 climate-visibility
```

---

## Conclusion
This project demonstrates an end-to-end Machine Learning pipeline architecture—from robust data ingestion to model serving—and can be utilized in varied real-world contexts requiring accurate visibility predictions based on atmospheric conditions.
