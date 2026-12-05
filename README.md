# IPL Match Predictor (2008–2026)

An end-to-end machine learning web application and CLI tool that predicts head-to-head match outcomes across Indian Premier League (IPL) seasons (2008–2026). Users can pit any two teams from any historical or current seasons against each other (e.g., *MI 2015 vs. CSK 2018*) to simulate cross-era matchups.

---

## Features

- **Cross-Era Matchup Simulation:** Compare teams across different seasons using era-normalized performance differentials.
- **Symmetric De-Biased Inference:** Evaluates both `(Team 1 vs. Team 2)` and `(Team 2 vs. Team 1)` orientations and averages the probabilities to eliminate positional/home-away input bias.
- **Ensemble Modeling:** Combines **XGBoost** and **LightGBM** classifiers trained on 19 engineered team, phase, head-to-head, and momentum features.
- **Season-Anchored Rolling Form:** Calculates recent team momentum anchored to each team's selected season end date rather than leaking future tournament results into historical simulations.
- **Web Interface & REST API:** Lightweight Flask backend serving an interactive UI alongside JSON endpoints for teams, seasons, and predictions.

---

## Project Structure

```text
ipl/
├── data/
│   ├── matches_clean.csv          # Cleaned IPL match metadata (2008–2026)
│   └── deliveries_clean.csv       # Ball-by-ball delivery records
├── src/
│   ├── models/
│   │   ├── xgb_match_predictor.joblib
│   │   ├── lgb_match_predictor.joblib
│   │   └── model_meta.joblib
│   ├── templates/
│   │   ├── index.html
│   │   └── match_predictor.html
│   ├── static/
│   ├── features.py                # Feature engineering (16 season stats + 3 context features)
│   ├── train.py                   # Model training, evaluation & artifact serialization
│   ├── predict_fast.py            # Fast CLI / standalone inference script
│   └── web_api.py                 # Flask web application & REST API
├── requirements.txt
└── README.md
```

---

## Feature Engineering (19-Feature Vector)

For any matchup between `Team 1 (Season S1)` and `Team 2 (Season S2)`, the model constructs a **19-feature vector**:

1. **16 Season Differential Features ($\text{Stats}_{T1, S1} - \text{Stats}_{T2, S2}$):**
   - Batting, bowling, and boundary metrics
   - Era-normalized phase performance (Powerplay, Middle Overs, Death Overs)
   - Win rate, run rate, and wicket-taking efficiency
2. **Head-to-Head Ratio (`h2h_ratio`):** Historical win ratio between the two franchises.
3. **Venue Advantage Differential (`venue_advantage_diff`):** Neutralized (`0.0`) for neutral-ground / cross-era matchups when no venue is specified.
4. **Rolling Form Differential (`rolling_form_diff`):** Difference in recent match form anchored to the conclusion of each team's respective selected season (`S1` and `S2`).

---

## Setup & Local Installation

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd ipl
```

### 2. Create a Virtual Environment & Install Dependencies
```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Run the Web Application
```bash
python src/web_api.py
```
The app will start on `http://localhost:5000`.

### 4. Retrain Models (Optional)
If you update the underlying match or delivery datasets in `data/`:
```bash
python src/train.py
```
This regenerates the `.joblib` model artifacts inside `src/models/`.

---

## API Reference

### `GET /health`
Returns service status, loaded model flags, and dataset row count.

### `GET /api/teams`
Returns a sorted list of all available IPL teams.

### `GET /api/seasons`
Returns a sorted list of available IPL seasons.

### `POST /api/predict`
Predicts win probabilities for a given cross-season matchup.

**Request Body:**
```json
{
  "team1": "Mumbai Indians",
  "season1": 2020,
  "team2": "Chennai Super Kings",
  "season2": 2018
}
```

**Response:**
```json
{
  "team1": "Mumbai Indians",
  "team2": "Chennai Super Kings",
  "season1": 2020,
  "season2": 2018,
  "team1_win_probability": 0.5412,
  "team2_win_probability": 0.4588,
  "raw_forward_prob": 0.5530,
  "raw_reverse_prob": 0.4706,
  "model_version": "v1.0"
}
```

---

## Deployment (Render)

The application is configured for cloud deployment (e.g., Render):
- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `gunicorn --chdir src web_api:app` (or `python src/web_api.py` using the `PORT` environment variable)
