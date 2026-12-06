# TP 02 - Data Pipeline

Objectif : definir, executer et visualiser un pipeline de donnees reproductible avec DVC (`prepare` -> `featurize` -> `train`).

## Utilisation sous Windows PowerShell

```powershell
$env:PATH = "$(Join-Path $PWD 'venv\Scripts');$env:PATH"
dvc repro
dvc dag
dvc status
git log --oneline
```

Pour recreer l'environnement :

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Stages du pipeline (`dvc.yaml`)

1. `prepare` : `python src/prepare.py data/data.xml` -> `data/prepared`
2. `featurize` : `python src/featurization.py data/prepared data/features` -> `data/features`
3. `train` : `python src/train.py data/features model.pkl` -> `model.pkl`

## Preuves

Les sorties de `dvc repro`, `dvc dag` et `git log --oneline` sont enregistrees dans `evidence/`.
