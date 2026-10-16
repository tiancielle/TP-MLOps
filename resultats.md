
## TP 1 — Ce qu'on a fait

Un seul gros script, `src/train.py`, qui faisait **tout en même temps** :
1. Lisait le CSV
2. Découpait train/test
3. Entraînait le modèle
4. Calculait le F1
5. Envoyait tout à MLflow (`autolog()` capturait automatiquement)

Les réglages (`n_estimators`, `max_depth`) étaient donnés **en argument de ligne de commande** (`python src/train.py 200 8`). Pas de fichier de config, pas de règle de refus automatique — on devait **regarder soi-même** le F1 dans l'interface pour décider quel modèle promouvoir en production.

## TP 2 — Ce qu'on fait

On a **découpé** ce même travail en 3 scripts séparés, qui ne savent rien les uns des autres sauf via des fichiers :
- `preparer.py` → lit le CSV, découpe, écrit `train.csv` + `test.csv`
- `entrainer.py` → lit `train.csv`, entraîne, écrit `model.pkl`
- `evaluer.py` → lit `test.csv` + `model.pkl`, calcule F1/precision/recall, écrit `metrics.json`

Tous les réglages sont maintenant dans **un seul fichier `params.yaml`** — plus aucun chiffre en dur dans le code.

`pipeline.py` orchestre les 3 étapes **et** applique une **règle de validation automatique** : si F1 < 0.82, le modèle est **refusé**, personne n'a besoin de vérifier à la main. C'est la vraie nouveauté : au TP 1, un humain décidait quel run promouvoir ; au TP 2, le code lui-même bloque les mauvais modèles.

## Tableau comparatif

| | TP 1 | TP 2 |
|---|---|---|
| Organisation du code | 1 seul script (`train.py`) | 3 scripts indépendants + 1 orchestrateur |
| Réglages | arguments en ligne de commande | fichier `params.yaml` centralisé |
| Validation du modèle | manuelle (on regarde le F1 dans l'interface) | automatique (règle dans `pipeline.py`) |
| Structure MLflow | runs indépendants, au même niveau | 1 run parent + plusieurs runs enfants |
| Portabilité | aucune (il faut connaître les commandes) | `MLproject` + `mlflow run .` (une seule commande standard) |
| Modèle enregistré | toujours (pas de filtre) | seulement s'il passe le seuil de qualité |

## Et le défi qu'on fait là, dans ce contexte

Le défi ajoute une **4e contrainte** en plus du F1 : la **taille** et la **vitesse** du modèle. C'est très concret en MLOps : un modèle très précis mais trop lourd ou trop lent peut être inutilisable en production (ex: si chaque prédiction doit se faire en temps réel sur un site web, 40ms par lot peut être trop lent à grande échelle, et 8 Mo peut être trop gros à charger en mémoire sur un petit serveur).

Le `pipeline_defi.py` reprend exactement la même logique que `pipeline.py` (enchaîner les étapes, mesurer, comparer à un seuil), mais au lieu de valider seulement le F1, il valide **aussi** la taille et la latence.

---

On continue maintenant à chercher les bons hyperparamètres pour que ton modèle respecte les contraintes (≤ 2 Mo, ≤ 20 ms) tout en gardant un F1 correct ? Je te propose d'essayer `n_estimators: 60` et `max_depth: 14` comme indiqué dans le PDF, et on ajuste si besoin selon tes résultats.