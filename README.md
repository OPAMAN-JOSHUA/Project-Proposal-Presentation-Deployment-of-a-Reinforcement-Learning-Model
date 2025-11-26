# RL Project (Gymnasium-only) — PPO + Flask API

This package contains:
- `RL_Starter_Code.ipynb` — train and evaluate a PPO agent on CartPole using **gymnasium**.
- `app.py` — a minimal **Flask** API that loads `model.zip` and returns actions.
- `requirements.txt` — dependencies.
- `Dockerfile` (optional) — containerize the API.

## 1) Setup
If `pip` is not recognized in your terminal, use the interpreter from the notebook:
```python
import sys
!{sys.executable} -m pip install --upgrade pip
!{sys.executable} -m pip install gymnasium shimmy stable-baselines3 flask numpy
!{sys.executable} -m pip uninstall -y gym
```
Windows PowerShell alternative:
```powershell
py -m pip install --upgrade pip
py -m pip install gymnasium shimmy stable-baselines3 flask numpy
py -m pip uninstall -y gym
```

## 2) Train (Notebook)
Open `RL_Starter_Code.ipynb` and run all cells. It will produce `model.zip` in the same folder.

## 3) Run the API
Ensure `model.zip` sits next to `app.py` (or edit `MODEL_PATH`). Then run:
```bash
python app.py   # or: py app.py
```
Test:
```bash
curl -X POST http://127.0.0.1:5000/predict -H "Content-Type: application/json" -d '{"state":[0.0,0.05,0.02,-0.03]}'
```

## 4) Docker (Optional)
Build:
```bash
docker build -t rl-agent .
```
Run:
```bash
docker run -p 5000:5000 rl-agent
```

## 5) Troubleshooting
- **`pip` not recognized**: Use `py -m pip ...` or `!{sys.executable} -m pip ...` inside the notebook.
- **`gym` vs `gymnasium`**: Uninstall `gym`; use `import gymnasium as gym`.
- **Windows PATH**: If `python` isn’t recognized, use `py app.py` or add Python to PATH via *Environment Variables*.

## 6) Repository Structure
```
.
├── RL_Starter_Code.ipynb
├── app.py
├── requirements.txt
├── Dockerfile
└── README.md
```
