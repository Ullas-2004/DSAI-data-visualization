# Restaurant Order Prediction and Data Visualization

Data Handling and Visualization project that combines a machine learning backend with a Next.js visualization frontend. The backend trains a restaurant-order prediction model from sample order data, and the frontend presents prediction inputs, summaries, and interactive visualizations.

## Project Highlights

- Trains a Naive Bayes style prediction model for restaurant order behavior.
- Uses cuisine, time of day, weather, and hunger level as input features.
- Includes model artifacts, encoders, probability data, and evaluation charts.
- Provides a Next.js frontend for prediction interaction and dashboard-style visualization.
- Keeps heavy generated folders such as `node_modules`, `.next`, and the frontend zip archive out of GitHub.

## Tech Stack

| Area | Tools |
| --- | --- |
| Backend | Python, Flask, Flask-CORS |
| Machine Learning | scikit-learn, pandas, NumPy, joblib |
| Visualization | Matplotlib, Seaborn, Recharts |
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| API Client | Axios |

## Repository Structure

```text
.
|-- Backend Model/
|   |-- train_model.ipynb
|   |-- Infarence code.ipynb
|   |-- app.ipynb
|   |-- restaurant_orders_500.csv
|   |-- nb_model.pkl
|   |-- encoders.pkl
|   |-- probability_data.json
|   |-- confusion_matrix.png
|   |-- feature_importance.png
|   |-- feature_distribution.png
|   |-- class_distribution.png
|   |-- requirements.txt
|   +-- requirments.txt
|
|-- Frontend App/
|   |-- src/
|   |   |-- app/
|   |   |-- components/
|   |   |-- lib/
|   |   +-- types/
|   |-- public/
|   |-- package.json
|   |-- package-lock.json
|   +-- README.md
```

## Backend Setup

Create a Python environment and install the backend dependencies:

```cmd
cd "Backend Model"
pip install -r requirements.txt
```

The original `requirments.txt` file is kept for project history, and a correctly named `requirements.txt` copy is included for standard tooling.

Use the notebooks to train, evaluate, and test inference:

```text
train_model.ipynb
Infarence code.ipynb
app.ipynb
```

## Frontend Setup

Install dependencies:

```cmd
cd "Frontend App"
npm install
```

Run the development server:

```cmd
npm run dev
```

Open:

```text
http://localhost:3000
```

The frontend expects the backend API to run locally at:

```text
http://localhost:5000
```

## Model Inputs

The prediction workflow uses:

- Cuisine
- Time of day
- Weather
- Hunger level

The frontend sends these values to the backend prediction endpoint and displays the predicted order behavior with confidence/probability values.

## Results and Visuals

The repository includes generated evaluation images such as:

- `confusion_matrix.png`
- `feature_importance.png`
- `feature_distribution.png`
- `class_distribution.png`

These visuals make the model behavior easier to explain during review or presentation.

## Notes

`Frontend App.zip`, `node_modules`, `.next`, and local environment files are intentionally excluded because they are generated, bulky, or machine-specific. The committed source files are enough to reinstall dependencies and run the project locally.
