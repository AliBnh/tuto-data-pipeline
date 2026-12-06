# TP 03 - Metriques, Plots et Parametres

Objectif : suivre les metriques (`dvc metrics`), visualiser les courbes (`dvc plots`), ajuster les hyperparametres dans `params.yaml` et comparer les iterations.

## Utilisation sous Windows PowerShell

```powershell
$env:PATH = "$(Join-Path $PWD 'venv\Scripts');$env:PATH"
dvc repro
dvc metrics show
dvc metrics diff HEAD~1
dvc params diff HEAD~1
dvc plots show
dvc plots diff HEAD~1
git log --oneline
```

Pour recreer l'environnement :

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Deroulement realise

1. Ajout du stage `evaluate` (`python src/evaluate.py model.pkl data/features` -> `eval`).
2. Execution de `dvc repro`, consultation des metriques (`dvc metrics show`) et des graphiques (`dvc plots show`).
3. Mise a jour de `params.yaml` (`max_features: 200`, `ngrams: 2`) et re-execution via `dvc repro`.
4. Comparaison avec `dvc params diff`, `dvc metrics diff` et `dvc plots diff`.
5. Validation dans Git (`dvc.lock`, `params.yaml`) et `dvc push` vers le remote local `myremote` (`../dvcstore`).

## Preuves

Les sorties des commandes sont enregistrees dans `evidence/`.
