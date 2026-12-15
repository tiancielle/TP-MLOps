# TP 6 — Compte rendu : AutoML avec H2O et FLAML

## Environnement
- Windows 11, Python 3.13, MLflow 3.16.1 (port 5000)
- H2O-3 **3.46.0.12** avec Java 11 (port 54321). La version 3.48 demande une licence
  payante (« H2O LICENSE ERROR »), et H2O 3.46 ne supporte pas Java 21.
- FLAML 2.7.0 (LightGBM)
- Sous Windows, H2O n'a pas XGBoost : les modeles XGBoost du TP sont remplaces par des GBM.

## Resultats
| Etape | Resultat | Preuve |
|---|---|---|
| 2. AutoML H2O | leader StackedEnsemble_AllModels, AUC 0.98696, F1 test 0.8613 ; relance = memes scores | 02-h2o-automl.txt, 02b-...relance.txt |
| 3. H2O Flow | 5-fold cross-validation, seed 42, 12 modeles | h2o_flow_classement.png, 03-h2o-flow.txt |
| 3. Fiche GBM_1 | importances : montant > freq_24h > anciennete > nuit ; fraudes detectees 410/434 en TRAINING contre 357/434 en CV | h2o_flow_importance.png |
| 4. Registre | fraude-h2o v2 @production | 04-promotion.txt, mlflow_registre.png, mlflow_fraude_h2o.png |
| 5. Service H2O (8100) | 200, mediane environ 300 ms | 05-client-h2o.txt, 09-client-h2o-final.txt |
| 6. FLAML (8101) | lgbm, F1 0.8359, fraude-flaml v1 @production, mediane environ 15 ms | 06-flaml.txt, 06-client-flaml.txt, mlflow_fraude_flaml.png |
| 7. Panne | 400 « Object ... not found » apres redemarrage d'H2O ; 200 apres relance du serve ; FLAML non touche | 07-panne.txt |
| 8. Comparaison | tableau complete | ../tp6_comparaison.md |

## Reponses aux questions

**1. Stacked Ensemble.** C'est un modele qui combine les predictions de plusieurs modeles
(ici tous les GBM, GLM, DRF...) a l'aide d'un meta-modele (un GLM) qui apprend comment
les ponderer. Il est souvent un peu plus precis, mais il est difficile a expliquer : pour
un client dont la carte est bloquee, on ne peut pas dire simplement « c'est a cause du
montant », car la decision vient de 12 modeles melanges. Il faudrait des outils comme SHAP
sur l'ensemble, ou deployer un modele simple et explicable.

**2. max_models, seed, sans Deep Learning.** Ces reglages rendent l'AutoML reproductible :
meme nombre de modeles, meme graine, donc memes resultats (verifie : deux lancements donnent
les memes scores). Le Deep Learning n'est pas reproductible en multi-thread et il est lent.
Avec max_runtime_secs=60, le nombre de modeles entraines dependrait de la vitesse de la
machine : le resultat changerait d'un PC a l'autre et d'un lancement a l'autre, on perd la
reproductibilite.

**3. Latence.** H2O : environ 300 ms ; FLAML : environ 15 ms (20 fois plus rapide chez nous).
Pour H2O, chaque requete passe par MLflow, puis par le client Python h2o, puis par HTTP
jusqu'au serveur Java ; il faut convertir les donnees en H2OFrame, puis calculer 12 modeles
et le meta-modele. FLAML : un seul LightGBM appele directement en Python, en memoire.
Pour autoriser un paiement en temps reel, on choisit FLAML.

**4. Panne « Object not found ».** Le modele n'est pas dans le service MLflow : il vit dans
la memoire du serveur H2O, et le service ne garde que son identifiant. Si H2O redemarre,
le modele disparait alors que le point de terminaison repond toujours (erreur 400, pas une
coupure). On detecterait cette panne avec une sonde qui envoie regulierement une
transaction de test et alerte si le code n'est pas 200 (Node-RED au TP 7, avec un noeud
catch qui ecrit dans un journal d'alertes).

**5. Modele a deployer.** Le F1 du TP 3 (0.8669) n'est que legerement meilleur. Je
deploierais FLAML (ou la foret du TP 3) selon d'autres criteres : latence (15 ms),
taille (43 Ko), aucune dependance a Java ou a un serveur externe, robustesse (pas de
panne de l'etape 7), explicabilite. H2O n'est pas un bon choix en production temps reel.

**6. Reconstruire le modele H2O dans deux ans.** Il faut garder : le script
src/h2o_automl.py, les donnees versionnees avec DVC (dvc.lock), les parametres (seed=42,
max_models, exclusions), la version exacte d'H2O (3.46.0.12) et de Java (11), et
idealement une image Docker avec tout cet environnement. Le format binaire H2O n'est
lisible que par la meme version d'H2O, et l'export MOJO est reserve a la version payante.
