 # BIO-03: Wearable Thermal Calibration

## Project Overview

This project presents a Flask-based web application for the BIO-03 Wearable Thermal Calibration study. It provides a dashboard for viewing sensor calibration results, statistical summaries, research graphs, and interactive visualizations.

The study focuses on comparing wearable temperature sensor readings with esophageal temperature measurements.

## Main Features

- User registration and login
- Protected BIO-03 dashboard
- Sensor calibration results
- Statistical comparison of original and corrected measurements
- Six research graphs
- Two interactive Plotly animations
- Research findings, conclusion, and study limitations

## Technologies Used

- Python
- Flask
- Flask-Login
- Flask-SQLAlchemy
- Flask-WTF
- SQLite
- HTML and CSS
- Plotly

## Installation and Setup

1. Install Python.
2. Open a terminal in the project folder.
3. Create and activate a virtual environment if one does not already exist.
4. Install the required packages:

```bash
pip install -r requirements.txt
```

## Running the Application

Run:

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

Register an account or log in to access the BIO-03 Dashboard.

## Project Structure

```text
flask_aapp/
│
├── app.py
├── forms.py
├── models.py
├── requirements.txt
├── README.md
│
├── instance/
│   └── app.db
│
├── templates/
│   ├── base.html
│   ├── home.html
│   ├── about.html
│   ├── contact.html
│   ├── login.html
│   ├── register.html
│   ├── students.html
│   └── bio03.html
│
└── static/
	├── css/
	├── images/
	├── graphs/
	└── animations/
```

## Research Data and References

The analysis uses the research dataset and metadata provided for the BIO-03 Wearable Thermal Calibration project.

**Note:** Add the original dataset citation, Zenodo record link, and other research references here before submission.

## Important Note

The calibration results are based on the analyzed dataset. They do not independently establish clinical accuracy or suitability for medical use.
