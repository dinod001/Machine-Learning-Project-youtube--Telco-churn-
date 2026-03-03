## Telco Customer Churn Prediction

This project is an end‑to‑end machine learning system to predict customer churn for a telecom company.  
It covers data preprocessing, feature engineering, model training, and evaluation using Python and popular ML libraries.

---

### Tech Stack

- **Language**: Python (3.10+ recommended)
- **Core libraries**: `pandas`, `numpy`, `scikit-learn`, `imbalanced-learn`, `xgboost`, `matplotlib`, `seaborn`, `scipy`
- **Environment / dependencies**: `uv` + virtual environment + `requirements.txt`

---

### Project Structure

Current structure in this repository:

- `requirements.txt` – Python dependencies.
- `README.md` – this documentation.
- `data/` – datasets used in the project:
  - `data/Telco-Customer-Churn.csv` – raw dataset
  - `data/processed/` – processed intermediate outputs (CSV)
- `artifacts/` – saved train/test splits:
  - `X_train.csv`, `X_test.csv`, `y_train.csv`, `y_test.csv`
- `01_handling_missing_and_duplicate_values.ipynb` – data cleaning (missing/duplicates)
- `02_handling_outliers.ipynb` – outlier handling
- `03_feature_binning.ipynb` – feature binning
- `04_scaling_and_encoding.ipynb` – scaling/encoding
- `05_model_training.ipynb` – model training and evaluation

---

### Prerequisites

- Git
- Python 3.10 or newer installed and on PATH
- `pip` available
- `uv` for environment and dependency management

Install `uv` (if you don’t have it yet):

```powershell
pip install uv
```

On macOS / Linux (bash/zsh), it is the same:

```bash
pip install uv
```

---

### How to Clone and Set Up (with `uv`)

All commands below assume you are in a terminal in the directory where you want the project folder to live.

#### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd "<your-repo-name>"
```

Replace `<your-username>` and `<your-repo-name>` with your actual GitHub info.

---

### 2. Create a virtual environment with `uv`

From the project root (where `requirements.txt` is):

```bash
uv venv .venv
```

This will create a `.venv` directory inside the project.

---

### 3. Activate the virtual environment

Run **one** of the following commands, depending on your OS / shell.

- **Windows – PowerShell** (recommended):

  ```powershell
  .\.venv\Scripts\Activate.ps1
  ```

- **Windows – Command Prompt (cmd.exe)**:

  ```cmd
  .venv\Scripts\activate.bat
  ```

- **macOS / Linux – bash or zsh**:

  ```bash
  source .venv/bin/activate
  ```

After activation, you should see `(.venv)` at the beginning of your prompt.

---

### 4. Install dependencies with `uv`

With the virtual environment active:

```bash
uv pip install -r requirements.txt
```

This installs all the libraries required for the Telco churn ML system.

---

### Running the Project

This project is currently notebook-driven. Run the notebooks in order:

1. `01_handling_missing_and_duplicate_values.ipynb`
2. `02_handling_outliers.ipynb`
3. `03_feature_binning.ipynb`
4. `04_scaling_and_encoding.ipynb`
5. `05_model_training.ipynb`

To run them, start Jupyter:

  ```bash
  uv pip install notebook  # if not already in requirements.txt
  jupyter notebook
  ```

Then open the notebooks from the browser UI.

---

### Reproducing Results

1. Clone this repo from GitHub.
2. Create a `.venv` with `uv venv .venv`.
3. Activate the virtual environment.
4. Install dependencies via `uv pip install -r requirements.txt`.
5. Run the training / evaluation scripts or notebooks as described above.

---

### Contributing

1. Fork the repository.
2. Create a new branch:

   ```bash
   git checkout -b feature/my-feature
   ```

3. Commit your changes:

   ```bash
   git commit -m "Describe your change"
   ```

4. Push the branch:

   ```bash
   git push origin feature/my-feature
   ```

5. Open a Pull Request on GitHub.

---

### License

Specify your license here, for example:

> This project is licensed under the MIT License. See the `LICENSE` file for details.

