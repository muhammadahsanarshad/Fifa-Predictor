# ⚽ FIFA World Cup Prediction & Simulation Dashboard

A machine learning application that predicts international football matches and simulates a 32-team FIFA World Cup tournament using an **XGBoost Classifier** combined with a chronological **Elo rating system**.

The system ensures strict chronological feature calculation to eliminate data leakage. For any predicted match, team features (such as Elo strength, weighted form, average goals scored/conceded, days since last fixture, and head-to-head records) are computed using only data from matches played *prior* to that match.

---

## 📊 Model Performance Metrics

The model was trained on **41,297 international matches** played before `2018-01-01`. Early stopping was applied using the validation set to prevent overfitting.

* **Training Set Accuracy**: `61.00%` | **Log Loss**: `0.8334`
* **Validation Set Accuracy** (2018 World Cup): `53.12%` | **Log Loss**: `0.9854`
* **Test Set Accuracy** (2022 World Cup): `46.88%` | **Log Loss**: `1.0446`

---

## 🛠️ Project Structure

```text
├── app.py                   # Flask backend with predictions & Monte Carlo simulation routes
├── templates/
│   └── index.html           # Glassmorphic dashboard UI with tables and interactive brackets
├── training_code.ipynb      # Google Colab compatible Jupyter Notebook of the modeling workflow
├── train.py                 # Pure Python script to execute dataset prep and model training
├── requirements.txt         # Python dependencies
├── model.pkl                # Trained XGBoost model (generated after training)
├── team_elos.pkl            # Final Elo ratings dictionary (generated after training)
├── team_forms.pkl           # Final match history and form tracker dictionary (generated after training)
└── feature_names.pkl        # Ordered list of features used in the model (generated after training)
```

---

## 🧠 Feature Engineering (Leakage-Free)

For every match, features are calculated chronologically based *only* on previous matches:
1. **`elo_diff`**: Current Elo difference between the home and away teams.
2. **`home_form` / `away_form`**: The win rate of the last 5 matches, weighted towards recent games (5th oldest = 0.1, 4th = 0.15, 3rd = 0.2, 2nd = 0.25, most recent = 0.3). Win = 1.0, Draw = 0.5, Loss = 0.0.
3. **`home_goals_scored_avg` / `away_goals_scored_avg`**: Average goals scored in the last 5 matches.
4. **`home_goals_conceded_avg` / `away_goals_conceded_avg`**: Average goals conceded in the last 5 matches.
5. **`days_since_home_last` / `days_since_away_last`**: Number of days elapsed since the team's last fixture.
6. **`head_to_head`**: Home team's win rate in the last 10 head-to-head meetings against the away team.
7. **`tournament_type`**: Encoded as World Cup = 3, Continental Cup = 2, Qualification = 1, Friendly = 0.
8. **`neutral_venue`**: 1 if played at a neutral venue, 0 otherwise.

---

## ⚡ Setup & Installation

### 1. Install Dependencies
Ensure you have Python 3.10+ installed. Install the required libraries:
```bash
pip install -r requirements.txt
```

### 2. Model Training (Optional)
The Flask web server is self-contained. If you start the app without the model assets (`model.pkl`, `team_elos.pkl`, etc.), **the server will automatically download the dataset and train the model for you** on startup.

If you want to train it manually beforehand, run:
```bash
python train.py
```
This will output `model.pkl`, `team_elos.pkl`, `team_forms.pkl`, and `feature_names.pkl` in the root folder, and save a feature importance plot as `feature_importance.png`.

---

## 🚀 Running the Flask Web App

Start the Flask development server:
```bash
python app.py
```

Open your browser and navigate to:
```text
http://127.0.5.1:5000/
```

### Key UI Features:
* **Match Predictor**: Select home/away teams (duplicate selection is blocked), tournament tier, and stadium venue (Home, Neutral, or Away). View immediate probabilities and predicted winner.
* **Tournament Simulator**: Runs a **1,000-run Monte Carlo simulation** of a 32-team World Cup. Displays advancing odds (Round of 16, QF, SF, Final, Champion) for each team in a searchable/filterable table, along with a full visual tree representation of a sample simulation bracket.

---

## 📓 Running in Google Colab (`training_code.ipynb`)

1. Open [Google Colab](https://colab.research.google.com/).
2. Click **Upload** and select the `training_code.ipynb` file from this project.
3. Select **Runtime > Run All** from the Colab toolbar.
4. The notebook will download the data, calculate features chronologically, train the XGBoost classifier, plot importance, and generate the `.pkl` files.
5. Download `model.pkl`, `team_elos.pkl`, `team_forms.pkl`, and `feature_names.pkl` from Colab's file panel, place them in the root of your local directory, and run the Flask server!
