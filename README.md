# CricHub — IPL Cricket Analytics

CricHub is an interactive IPL website for exploring player careers, comparing players, and simulating historical team matchups. It combines IPL data with a simple dark interface, responsive mobile layouts, and an interactive 3D cricket stadium.

## Live Website

- **[CricHub Home](https://crichub-ipl.onrender.com/)** — Explore the website and interactive stadium
- **[Players](https://crichub-ipl.onrender.com/players)** — Search IPL players and view detailed profiles
- **[Compare](https://crichub-ipl.onrender.com/compare)** — Compare player statistics side by side
- **[Predictor](https://crichub-ipl.onrender.com/predictor)** — Simulate historical IPL team matchups

## Features

- **Interactive Home Page:** A responsive landing page with an embedded 3D cricket stadium.
- **Player Search:** Find players by full name or short name with fuzzy search and keyboard navigation.
- **Player Profiles:** View player images, roles, teams, playing styles, match history, seasonal statistics, strengths, and weaknesses.
- **Season-Aware Team History:** Displays the team associated with a player in the selected IPL season, including historical franchise naming such as Deccan Chargers and Sunrisers Hyderabad.
- **Player Comparison:** Compare up to four players on desktop and two players on mobile across general, batting, and bowling statistics.
- **Best-Stat Highlighting:** Automatically highlights the strongest comparable statistics while handling ties correctly.
- **Historical Team Predictor:** Select two IPL teams and seasons to simulate cross-era matchups.
- **Responsive Design:** Optimized layouts for desktop and mobile screens.
- **Flask Web Application:** Serves the website and prediction API from a lightweight Python backend.

## Project Structure

```text
ipl/
├── data/
│   ├── teams_data.csv                  # Team names, colors, IDs, and logos
│   ├── team_years.csv                  # Active seasons for each team
│   ├── yearwise_squads.csv             # Season-by-season player squads
│   ├── players-data-classified.csv     # Player profiles and classifications
│   ├── player_season_stats.csv         # Player statistics by season
│   ├── batter_vs_bowling_type.csv      # Batter matchup data
│   └── bowler_vs_batter_type.csv       # Bowler matchup data
├── src/
│   ├── models/                         # Trained prediction model files
│   ├── features.py                     # Prediction feature engineering
│   ├── train.py                        # Model training and evaluation
│   ├── predict_fast.py                 # Standalone prediction utility
│   └── web_api.py                      # Flask application and API routes
├── web/
│   ├── index.html                      # Main website markup
│   ├── styles.css                      # Website styling and responsive rules
│   ├── script.js                       # Routing and frontend interactions
│   └── cricket_stadium.glb             # Embedded 3D stadium model
├── requirements.txt
└── README.md
```

## Local Setup

### 1. Clone the Repository

```bash
git clone https://github.com/shaurya-v1/crichub.git
cd crichub
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it with:

```bash
# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Website

```bash
python src/web_api.py
```

The website will be available at:

```text
http://127.0.0.1:5000
```

## Website Routes

| Page | Local Route | Live Link |
|---|---|---|
| Home | `/` | [Open Home](https://crichub-ipl.onrender.com/) |
| Players | `/players` | [Open Players](https://crichub-ipl.onrender.com/players) |
| Compare | `/compare` | [Open Compare](https://crichub-ipl.onrender.com/compare) |
| Predictor | `/predictor` | [Open Predictor](https://crichub-ipl.onrender.com/predictor) |

## Prediction System

The Predictor page supports matchups between teams from different IPL seasons. It uses engineered team performance data, historical results, head-to-head information, and rolling form to estimate the likely winner.

The predictor supports historical franchise aliases, including:

- Deccan Chargers mapped to the Sunrisers Hyderabad model identity
- Rising Pune Supergiants mapped to their prediction model identity

## API Endpoints

### `GET /health`

Returns service status and model loading information.

### `GET /api/teams`

Returns the available IPL teams used by the Predictor.

### `GET /api/years`

Returns the active seasons for a selected team.

### `POST /api/predict`

Predicts the result of a selected team-versus-team matchup.

Example request:

```json
{
  "team1": "Mumbai Indians",
  "season1": 2020,
  "team2": "Chennai Super Kings",
  "season2": 2018
}
```

## Deployment

CricHub is deployed on Render.

Typical Render configuration:

- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `gunicorn --chdir src web_api:app`

The live project is available at:

**[https://crichub-ipl.onrender.com](https://crichub-ipl.onrender.com)**

## Repository

Source code and development history are available on GitHub:

**[github.com/shaurya-v1/crichub](https://github.com/shaurya-v1/crichub)**
