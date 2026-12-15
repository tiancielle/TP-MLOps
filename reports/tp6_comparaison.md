| Critere              | Manuel (TP 3) | H2O AutoML       | FLAML         |
|----------------------|---------------|------------------|---------------|
| F1 sur le jeu test   | 0.8669        | 0.8613           | 0.8359        |
| Modele retenu        | foret 300     | Stacked Ensemble | LightGBM      |
| Latence mediane      | 99 ms         | 85 a 300 ms      | 12 a 18 ms    |
| Latence p95          | 137 ms        | 350 a 830 ms     | 17 a 33 ms    |
| Taille du modele     | 7.8 Mo        | 5.2 Mo           | 43 Ko         |
| Dependances en prod  | Python        | Python + Java    | Python        |
|                      |               | + serveur H2O    |               |
| Explicabilite        | bonne (SHAP,  | faible (ensemble | bonne (un seul|
|                      | importances)  | de 12 modeles)   | modele, SHAP) |

## Commentaires

- **F1** : les trois modeles sont proches (ecart de 3 points). Le reglage manuel reste
  le meilleur. Chez nous H2O donne 0.8613 et non 0.8464 : sous Windows, H2O n'a pas
  XGBoost, il a donc entraine des GBM a la place, et l'ensemble final est un peu meilleur.
  Deux lancements avec la meme graine (seed=42) donnent exactement les memes scores.
- **Latence** (mesuree avec src/client.py, 127.0.0.1) : FLAML est environ 20 fois plus
  rapide que H2O. Une requete H2O passe par MLflow, puis par le client Python h2o,
  puis par HTTP jusqu'au serveur Java, et calcule 12 modeles + le meta-modele.
- **Taille** : le pickle FLAML (43 Ko) est 100 fois plus petit que le modele H2O.
- **Dependances** : le service H2O depend d'un serveur Java qui garde le modele en
  memoire. A l'etape 7, apres redemarrage d'H2O, le port 8100 repond 400
  « Object 'StackedEnsemble_AllModels_...' not found » alors que FLAML (8101)
  continue de repondre, meme avec H2O arrete.
- **Explicabilite** : l'importance des variables (montant 0.50, freq_24h 0.20,
  anciennete 0.17, nuit 0.14 pour GBM_1) n'existe que pour les modeles simples,
  pas pour le Stacked Ensemble.

**Conclusion** : pour une autorisation de paiement en temps reel, FLAML (ou la foret du
TP 3) est le meilleur compromis ; H2O est utile pour explorer vite beaucoup de modeles.
