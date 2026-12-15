# Fiche modele - detection-fraude (foret du TP 3)
## Usage prevu
Signaler une transaction pour verification humaine. Le client recoit une raison et un contrefactuel.
## Usages exclus
Blocage definitif sans revue humaine (loi 09-08, art. 11). Octroi de credit.
## Donnees
transactions.csv, 5 000 lignes, 11,4 % de fraudes, version DVC v1 (md5 cf9f6f86).
## Performances (test, 1 250 transactions)
F1 0.8636 - precision 0.8769 - rappel 0.8507.
## Explicabilite
SHAP (TreeExplainer) par decision ; graphiques globaux journalises dans MLflow.
Variables les plus influentes : montant, puis anciennete, nuit, freq_24h.
## Equite (groupe A/B fictif du TP)
Fausses alertes : A 1,08 % ; B 2,13 %. Variable proxy identifiee : anciennete.
## Alternatives interpretables mesurees
Logistique + log(montant) : F1 0.8593. EBM : F1 0.8538.
## Limites connues
- Sensible a la derive des montants : meme dossier (Mme Benali), P = 0.89 avec un modele entraine sur les donnees v1, 0.67 sur la v2 (montants x 1,3).
- LIME : seules les contributions de montant et nuit sont stables ; ne communiquer que celles-la.
- Substitut de profondeur 3 : accord de 57 % seulement sur les fraudes de la foret.
- Groupe A/B fictif : l'equite n'a pas ete mesuree sur de vrais groupes.
## Revue
Auteurs : ... - revue prevue dans 6 mois.
