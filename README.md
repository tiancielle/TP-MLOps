# TP MLOps — Détection de fraude bancaire

**Nom :** NASRI Hiba
**Groupe :** 5 IASD 3
**Module :** Déploiement d'applications intelligentes · MLOps

## Introduction

Ce dépôt regroupe les travaux pratiques du module MLOps. Tous les TPs suivent le même fil
conducteur : un modèle qui détecte les transactions bancaires frauduleuses à partir de
quatre informations (montant, ancienneté du client, fréquence sur 24 h, paiement de nuit).

Au fil des TPs, ce modèle passe d'un simple script à un service complet et surveillé :

| TP | Thème | Outils |
|---|---|---|
| 1 | Découverte de la boîte à outils MLOps | Git, DVC, MLflow |
| 2 | Pipeline MLOps simple | params.yaml, MLflow (runs parent / enfants), MLproject |
| 3 | Enregistrer modèles et artefacts | MLflow (registre, alias, signature, service) |
| 4 | Versionner les données | DVC (remote, pipeline dvc.yaml, cache) |
| 5 | AutoML et low-code | Orange, KNIME, FLAML |
| 6 | Créer et déployer un modèle AutoML | H2O AutoML, FLAML, MLflow |
| 7 | Automatiser les workflows | Prefect, Node-RED |
| 8 | Techniques XAI | SHAP, LIME, PDP/ICE, Fairlearn, EBM, Orange, H2O |
| 9 | Conteneurs et Kubernetes | Docker, kind, kubectl |
| 10 | Déployer et sécuriser une API REST | Flask, FastAPI, pytest, HTTPS, Docker |
| 11 | Applications web et mobile | Flask, Django, React Native (Expo) |

### Organisation du dépôt

- `src/` : scripts du pipeline (préparer, entraîner, évaluer), AutoML, XAI
- `params.yaml`, `dvc.yaml`, `dvc.lock` : réglages et pipeline DVC
- `flow_mlops.py`, `nodered/flows.json` : workflow Prefect et flux Node-RED (TP 7)
- `fraude-api/` : service conteneurisé et manifestes Kubernetes (TP 9)
- `tp10-api/` : API REST sécurisée (TP 10)
- `tp11-projet/` : sites Flask et Django, application mobile (TP 11)
- `reports/` : résultats, captures et sorties des commandes, avec un dossier par TP
- `reports/tpX/reponses-tpX.txt` : réponses aux questions de chaque TP
  (`tp10-api/reponses-tp10.txt` et `tp11-projet/reponses-tp11.txt` pour les TPs 10 et 11)

Les données et les modèles volumineux sont gérés par DVC et MLflow : ils ne sont pas dans Git.

---

# Réponses aux questions des TPs

## TP 1 - Decouverte de la boite a outils MLOps

**1. Parametre ou metrique dans MLflow ?** Un parametre est un reglage choisi AVANT l'entrainement : il ne change pas pendant l'execution. Exemple : n_estimators = 300 ou max_depth = 12. Une metrique est un resultat MESURE apres l'entrainement. Exemple : F1 = 0.8636. On fixe les parametres, on observe les metriques.

**2. Deux executions avec un F1 tres proche mais des durees tres differentes ?** Je promeus la plus rapide. Un ecart de F1 tres faible (par exemple 0.8636 contre 0.8669) n'est pas significatif sur un jeu de test de 1 250 lignes, alors qu'un modele plus rapide coute moins cher, repond plus vite en production et se reentraine plus vite. A performance egale, on choisit le modele le plus simple et le plus leger.

**3. Pourquoi l'alias production plutot que le numero de version ?** Le service charge models:/fraude@production. Pour mettre un nouveau modele en production, on deplace seulement l'alias dans le registre : on ne touche ni au code ni au service. Et pour revenir en arriere, on remet l'alias sur l'ancienne version. Avec un numero de version ecrit en dur, il faudrait modifier le code et redeployer.

**4. Que contient le fichier .dvc, et pourquoi Git ne suit-il pas le CSV ?** Le fichier .dvc est un petit fichier texte qui contient l'empreinte md5 du fichier, sa taille et son chemin. C'est une "etiquette" qui pointe vers la vraie donnee, rangee dans le cache et le stockage DVC. Git n'est pas fait pour les gros fichiers : chaque version du CSV resterait pour toujours dans l'historique et le depot grossirait sans fin. Git suit l'etiquette, DVC s'occupe des donnees.

5. Deux informations a journaliser en plus pour une execution reproductible :
- le commit Git du code (pour savoir quel code a produit le modele) ;
- la version des donnees (le md5 du fichier .dvc) ;
- on peut aussi ajouter la graine aleatoire (random_state) et les versions des
  librairies (pip freeze, version de Python).


## TP 2 - Pipeline MLOps simple

**1. Pourquoi l'entrainement ne doit-il jamais refaire le decoupage train / test ?** Le decoupage est fait une seule fois par l'etape preparer, qui ecrit train.csv et test.csv. Si l'entrainement redecoupait lui-meme, il pourrait utiliser des lignes du jeu de test pour apprendre : le modele serait evalue sur des donnees deja vues et le F1 serait faussement bon. Chaque etape a un seul role, et toutes utilisent les memes fichiers.

**2. Interet d'une execution parent avec des enfants ?** Le run parent represente tout le pipeline ; chaque enfant represente une etape (preparer, entrainer, evaluer). On voit d'un coup d'oeil quelle etape a pris du temps ou a echoue, avec ses propres parametres et metriques, tout en gardant le lien entre elles. C'est plus lisible et plus facile a comparer qu'une seule execution qui melange tout.

**3. Comment choisir le seuil de 0.82 dans un vrai projet ?** On ne le choisit pas au hasard : on part du besoin metier (cout d'une fraude ratee contre cout d'une fausse alerte), on mesure le modele actuellement en production et une reference simple, et on fixe le seuil pour qu'un nouveau modele ne soit jamais moins bon que celui en place. Le seuil se decide avec le metier et se revoit regulierement.

**4. Deux etudiants lancent le pipeline avec des params.yaml differents, sans les versionner ?** Ils obtiennent deux modeles differents sans pouvoir expliquer pourquoi. Personne ne peut savoir quels reglages ont produit quel modele, ni reproduire le meilleur. C'est pour cela que params.yaml est dans Git, et que les parametres sont journalises dans MLflow.

**5. Quelle etape serait la plus couteuse sur un vrai jeu de donnees ?** L'entrainement (300 arbres sur des millions de lignes). Il faut donc eviter de le relancer pour rien : mettre en cache les resultats des etapes et ne rejouer que ce qui a change (c'est ce que fera DVC au TP 4), et prevoir des machines plus puissantes.

**6. Avec stratify=df['fraude'], le F1 passe de 0.8636 a 0.7849. Le modele est-il moins bon ?** Pas forcement. On a change le decoupage, donc le jeu de test n'est plus le meme : on mesure le modele sur d'autres transactions. Avec seulement 11.4 % de fraudes, quelques fraudes difficiles de plus ou de moins dans le test font beaucoup varier le F1. On mesure surtout la variabilite liee au decoupage, pas une baisse de qualite. Pour comparer deux modeles, il faut le meme jeu de test (ou une validation croisee).


## TP 3 - Enregistrer modeles et artefacts dans MLflow

1. Trois elements du dossier model en plus du fichier serialise (model.pkl) :
- MLmodel : decrit le modele (flavors python_function et sklearn) et sa signature ;
  c'est lui qui permet a MLflow de le recharger et de le servir.
- requirements.txt (et conda.yaml) : la liste des librairies et de leurs versions
  (scikit-learn, pandas...) ; on peut reinstaller exactement les memes.
- python_env.yaml : la version de Python et la facon de recreer l'environnement ;
  c'est ce qu'utilise mlflow models serve pour lancer le modele ailleurs.

**2. Difference entre une version et un alias ?** Une version est un numero fixe (1, 2, 3...) donne a chaque enregistrement du modele : elle ne change jamais. Un alias (production, staging) est une etiquette mobile qu'on deplace d'une version a l'autre. Le service utilise l'alias pour suivre le modele choisi sans modifier son code : changer de modele ou revenir en arriere = deplacer l'alias.

3. Expliquer une decision prise il y a six mois : quelles informations ?
- quelle version du modele etait en production a cette date (historique des alias) ;
- l'execution qui l'a produite : parametres, metriques, artefacts (matrice de confusion) ;
- le commit Git du code et la version des donnees (tags de l'execution) ;
- l'entree recue et la prediction renvoyee (journal du service).

**4. Pourquoi journaliser le commit Git et la version des donnees comme tags ?** Parce qu'un modele depend de trois choses : le code, les donnees et les parametres. MLflow garde les parametres ; avec le commit et la version des donnees, on sait exactement quoi recuperer (git checkout + dvc checkout) pour reconstruire le meme modele.

**5. Interet de la signature pour l'equipe de l'API (TP 10) ?** La signature decrit les colonnes attendues (montant, anciennete, freq_24h, nuit) et leurs types. L'equipe sait exactement quoi envoyer, et une requete mal formee est refusee tout de suite avec un message clair, au lieu d'echouer plus loin avec une erreur incomprehensible. C'est le contrat entre le modele et l'API.


## TP 4 - Versioning des donnees avec DVC

**1. Pourquoi la taille du depot .git ne redescend-elle pas apres suppression du gros fichier ?** Git garde tout l'historique. Le gros fichier a ete commite une fois : il reste stocke dans les objets de ce commit, meme si on le supprime ensuite. On peut toujours revenir a ce commit et le retrouver. Pour l'enlever vraiment, il faudrait reecrire l'historique. C'est pour ca qu'on ne doit jamais commiter de gros fichiers de donnees dans Git.

**2. Que contient le fichier .dvc, et ou sont reellement les donnees ?** Le fichier .dvc contient l'empreinte md5 du fichier, sa taille et son chemin. Les vraies donnees sont dans le cache DVC (.dvc/cache) et dans le stockage distant configure (C:\dvcstore, ou un stockage cloud S3 / MinIO en entreprise).

**3. Un collegue fait git checkout v1 mais oublie dvc checkout. Que risque-t-il ?** Le code et le fichier .dvc sont en v1, mais le CSV sur son disque est encore celui de la v2 (montants x 1.3). Il croit travailler sur la v1 et entraine en realite sur la v2 : resultats faux et impossibles a reproduire, sans aucun message d'erreur. (dvc status le signalerait.)

**4. On modifie uniquement max_depth. Pourquoi la preparation n'est-elle pas rejouee ?** DVC compare les empreintes des dependances de chaque etape (dvc.lock). L'etape preparer ne depend pas de max_depth : ses entrees n'ont pas change, donc DVC reutilise son resultat ("didn't change, skipping"). Seules entrainer et evaluer, qui dependent de max_depth, sont relancees. On gagne du temps.

**5. DVC et MLflow se recouvrent-ils ?** Un peu, mais ils n'ont pas le meme role. - DVC versionne les donnees et le pipeline : il sait quelles donnees et quelles etapes ont produit un resultat, et ne rejoue que ce qui a change. - MLflow suit les experiences (parametres, metriques, artefacts), les compare, et gere le registre des modeles (versions, alias production) et leur service. On utilise les deux : DVC pour reproduire, MLflow pour comparer et deployer.


## TP 5 - Explorer l'AutoML et le low-code (Orange, KNIME, FLAML)

**1. kNN : exactitude (CA) 0.904 mais F1 0.478. Pourquoi ?** Pourquoi la normalisation aide ? Il n'y a que 11.4 % de fraudes : un modele qui dit presque toujours "pas fraude" a deja une bonne exactitude. Le F1, lui, regarde seulement la classe fraude (precision et rappel) : il montre que le kNN rate beaucoup de fraudes. Le kNN compare des distances. Sans normalisation, le montant (des milliers de MAD) ecrase les autres colonnes (nuit vaut 0 ou 1). Normalisees, toutes les variables comptent a egalite, et le F1 passe a 0.780.

**2. Sans "Replicable training", le F1 de la foret change a chaque execution. Pourquoi est-ce un probleme ?** En MLOps, on doit pouvoir reproduire un modele et comparer deux essais. Si le resultat change tout seul, on ne sait pas si une amelioration vient de nos reglages ou du hasard. Reglage equivalent : dans KNIME, la graine (static random seed) des noeuds ; dans scikit-learn, random_state=42 ; dans FLAML, seed=42.

**3. Gradient Boosting : 29 fraudes manquees, 15 fausses alertes. Laquelle coute le plus cher ?** Les 29 fraudes manquees : la banque perd l'argent et la confiance du client. Une fausse alerte coute un appel de verification et un client un peu gene. Pour deplacer l'equilibre : baisser le seuil de decision (par exemple 0.3 au lieu de 0.5) pour detecter plus de fraudes, ou donner plus de poids a la classe fraude (class_weight).

**4. Pourquoi KNIME exige-t-il le noeud Number to String ?** La colonne fraude contient 0 et 1 : KNIME la voit comme un nombre, donc comme une regression. Number to String la transforme en categorie pour faire une classification. Dans Orange, on definit fraude comme "target" de type categorical dans le widget File. Si on l'oublie, l'outil fait une regression (il predit 0.37 au lieu d'une classe) ou refuse les modeles de classification.

**5. Composant AutoML de KNIME contre FLAML ?** Les deux automatisent le choix de l'algorithme et de ses hyperparametres, et la validation. A notre charge : preparer les donnees, choisir la metrique (F1), le budget de temps, et verifier le resultat. Traces : KNIME montre le tableau des modeles essayes dans le workflow ; FLAML ecrit un journal de la recherche (chaque essai avec sa config et son score) et s'enregistre dans MLflow, donc la trace est versionnee.

**6. Comment versionner fraude-tp5.ows, tp5-fraude.knwf et fraude-gb.pkcls ?** Les workflows (.ows, .knwf) dans Git comme du code ; le modele binaire (.pkcls) avec DVC ou dans le registre MLflow. Il manque a Orange et a KNIME Analytics Platform un moyen de servir le modele en production : pas d'API, pas de registre, pas de surveillance (KNIME Business Hub, payant, le permet).

**7. Le reglage manuel (0.8669) et FLAML (0.8636) battent Orange et KNIME. Le low-code perd-il son interet ?** Non. Le low-code sert a explorer vite, a comprendre les donnees et a montrer les resultats a des personnes qui ne codent pas (analystes, metier, etudiants). Je le recommande pour le prototypage et la pedagogie ; pour la production, on passe au code (versionne, teste, automatise).


## TP 6 - Creer et deployer un modele via une plateforme AutoML (H2O, FLAML)

1. Stacked Ensemble. C'est un modele qui combine les predictions de plusieurs modeles (ici tous les GBM, GLM, DRF...) a l'aide d'un meta-modele (un GLM) qui apprend comment les ponderer. Il est souvent un peu plus precis, mais il est difficile a expliquer : pour un client dont la carte est bloquee, on ne peut pas dire simplement « c'est a cause du montant », car la decision vient de 12 modeles melanges. Il faudrait des outils comme SHAP sur l'ensemble, ou deployer un modele simple et explicable.

2. max_models, seed, sans Deep Learning. Ces reglages rendent l'AutoML reproductible : meme nombre de modeles, meme graine, donc memes resultats (verifie : deux lancements donnent les memes scores). Le Deep Learning n'est pas reproductible en multi-thread et il est lent. Avec max_runtime_secs=60, le nombre de modeles entraines dependrait de la vitesse de la machine : le resultat changerait d'un PC a l'autre et d'un lancement a l'autre, on perd la reproductibilite.

3. Latence. H2O : environ 300 ms ; FLAML : environ 15 ms (20 fois plus rapide chez nous). Pour H2O, chaque requete passe par MLflow, puis par le client Python h2o, puis par HTTP jusqu'au serveur Java ; il faut convertir les donnees en H2OFrame, puis calculer 12 modeles et le meta-modele. FLAML : un seul LightGBM appele directement en Python, en memoire. Pour autoriser un paiement en temps reel, on choisit FLAML.

4. Panne « Object not found ». Le modele n'est pas dans le service MLflow : il vit dans la memoire du serveur H2O, et le service ne garde que son identifiant. Si H2O redemarre, le modele disparait alors que le point de terminaison repond toujours (erreur 400, pas une coupure). On detecterait cette panne avec une sonde qui envoie regulierement une transaction de test et alerte si le code n'est pas 200 (Node-RED au TP 7, avec un noeud catch qui ecrit dans un journal d'alertes).

5. Modele a deployer. Le F1 du TP 3 (0.8669) n'est que legerement meilleur. Je deploierais FLAML (ou la foret du TP 3) selon d'autres criteres : latence (15 ms), taille (43 Ko), aucune dependance a Java ou a un serveur externe, robustesse (pas de panne de l'etape 7), explicabilite. H2O n'est pas un bon choix en production temps reel.

6. Reconstruire le modele H2O dans deux ans. Il faut garder : le script src/h2o_automl.py, les donnees versionnees avec DVC (dvc.lock), les parametres (seed=42, max_models, exclusions), la version exacte d'H2O (3.46.0.12) et de Java (11), et idealement une image Docker avec tout cet environnement. Le format binaire H2O n'est lisible que par la meme version d'H2O, et l'export MOJO est reserve a la version payante.


## TP 7 - Automatiser les workflows MLOps (Prefect, Node-RED)

1. Roles. L'orchestrateur (Prefect) execute un traitement en plusieurs taches, le planifie, le relance en cas d'erreur et garde l'historique des executions. L'outil low-code (Node-RED) relie des evenements a des actions sans programmer : un bouton, une minuterie, une erreur. La chaine CI se declenche sur une modification du code et verifie que ce code est correct (tests, build) avant qu'il soit fusionne. Prefect fait tourner les traitements, Node-RED les branche sur des evenements, la CI controle le code.

2. Echec a 6 h un lundi. L'execution passe en Failed dans l'interface Prefect, mais personne n'est prevenu si rien n'est configure. Il faut une notification (Automations de Prefect : e-mail ou Slack sur l'etat Failed). L'equipe doit trouver quelle tache a echoue, le message d'erreur et les journaux (ex. « F1 0.2013 < seuil 0.82 »), et les parametres utilises. Node-RED peut interroger regulierement l'API de Prefect (etat des dernieres executions) ou recevoir un webhook, puis envoyer l'alerte (e-mail, message, fichier journal), comme le flux 2 le fait pour le service du modele.

3. Reessais. L'echec du pipeline peut etre passager (fichier verrouille, disque ou reseau lent) : reessayer peut suffire. L'echec de la validation est deterministe : avec le meme modele, le F1 sera toujours 0.2013. Reessayer ne change rien, ce serait du temps perdu, et on ne veut surtout pas « forcer » la validation jusqu'a ce qu'elle passe.

4. Bouton accessible a tous. Risques : lancements repetes qui consomment les ressources (plusieurs entrainements en meme temps), lancement par une personne non autorisee, au mauvais moment, sans trace de qui l'a fait. L'editeur Node-RED est ouvert sans mot de passe par defaut : n'importe qui peut aussi modifier le flux. Protections : activer l'authentification de Node-RED (adminAuth), proteger l'API Prefect, limiter la concurrence du deploiement a une execution, ajouter une confirmation et journaliser qui a clique. La regle de qualite reste le garde-fou : un mauvais modele ne passe pas la validation.

5. Incident « otherwise ». Quand le service est tombe, le noeud http request a quand meme envoye un message (avec le texte de l'erreur) ; il ne contenait pas de predictions, il est donc parti dans « otherwise » et s'est affiche comme « Transaction normale ». La panne etait classee comme un cas normal. Avec == 0, seul un vrai 0 est normal ; une panne passe par le noeud catch. Sur notre capture pendant la panne, aucune « Transaction normale » ne s'affiche. Lecon : une surveillance doit etre testee dans le cas de panne, et tout cas inconnu doit etre traite comme une anomalie, jamais comme « normal » par defaut.

6. Interface graphique contre fichier. Avantages : rapide, visuel, accessible a des profils non developpeurs, on voit l'etat de chaque noeud en direct. Risques : les changements sont faits directement en production, sans revue ni historique, et on peut casser le flux en un clic. L'export JSON ne regle pas tout : il faut penser a exporter a chaque modification, le diff JSON est difficile a relire (ids, positions x/y), les identifiants secrets ne sont pas exportes (fichier credentials a part), et les chemins et URL sont codes en dur (le chemin de alertes.log, l'id du deploiement Prefect).

7. Autre declencheur. Une derive des donnees : la distribution des transactions recues change (montants moyens, part de transactions de nuit). On la detecte en comparant les donnees recentes a celles de l'entrainement (test statistique, PSI, outil comme Evidently) dans une tache planifiee. Autres possibilites : la baisse du F1 mesure sur les transactions etiquetees apres coup, ou l'arrivee d'un nouveau lot de donnees versionne avec DVC. Quand le seuil est depasse, on appelle l'API Prefect (comme le flux 1).


## TP 8 - Appliquer des techniques XAI

**1. Phrase pour Mme Benali et contrefactuel. Pourquoi pas "ayez 92 mois d'anciennete" ?** Phrase : "Madame, votre paiement de 1 800 MAD a ete mis en attente pour verification, principalement parce qu'il a ete fait de nuit et que son montant est eleve par rapport a vos habitudes. Il ne s'agit pas d'un refus : un conseiller va le verifier." Contrefactuel : "Le meme paiement fait de jour n'aurait pas ete signale" (P passe de 0.89 a 0.098). On ne propose pas "ayez 92 mois d'anciennete" car ce n'est pas actionnable : la cliente ne peut pas changer son anciennete. Un contrefactuel doit porter sur quelque chose que la personne peut modifier.

**2. MDI, permutation et SHAP global donnent-ils le meme classement ?** Pourquoi nuit 0.093 (MDI) et 0.193 (permutation) ? Pas tout a fait. Les trois mettent montant en tete, mais l'ordre des autres change (MDI : anciennete puis freq_24h puis nuit ; permutation : freq_24h, anciennete puis nuit ; SHAP : anciennete, nuit et freq_24h presque a egalite). Le MDI compte les decoupages dans les arbres : une variable binaire comme nuit (0 ou 1) ne permet qu'un seul decoupage, alors que montant en offre des milliers, donc le MDI la sous-estime. La permutation mesure la perte reelle de F1 quand on melange nuit : elle est importante pour la decision, d'ou 0.193.

**3. LIME : quelles contributions sont stables ?** Quelle regle avant de communiquer ? Montant et nuit sont stables (toujours le meme signe). L'anciennete change de signe selon la graine avec 500 voisins (-0.007 / +0.060), et la frequence avec 2 000 voisins (-0.037 / +0.012). Regle : relancer l'explication plusieurs fois et ne communiquer au client que les contributions stables.

**4. Etape 7 : quelle information a revele la fuite ?** Pourquoi un F1 de 0.93 aurait du alerter ? L'importance par permutation : statut_enquete pese 0.754, bien plus que montant (0.285). Cette colonne n'est connue qu'apres l'enquete, donc pas au moment de la decision. Un F1 qui saute de 0.86 a 0.93 juste en ajoutant une colonne est "trop beau pour etre vrai" : c'est le signe classique d'une fuite de donnees.

**5. Logistique + log(montant) (0.8593) ou foret (0.8636) pour bloquer des paiements ?** La logistique. L'ecart de F1 est tres faible (0.004), et la logistique est lisible : chaque coefficient s'explique simplement, la decision est exacte et stable. Pour une decision qui bloque le paiement d'un client, la loi (09-08) et la confiance exigent de pouvoir expliquer clairement. On garde la foret comme reference.

**6. Le modele ne voit pas le groupe. Pourquoi le groupe B a deux fois plus de fausses alertes ?** Quelle metrique d'equite ? Le groupe B est plus frequent chez les clients recents, et l'anciennete est une variable du modele : elle sert de proxy (variable indirecte) du groupe. Les clients recents sont plus souvent signales, donc les honnetes du groupe B aussi : 2.13 % de fausses alertes contre 1.08 % pour A. Je choisis l'ecart de taux de fausses alertes (false positive rate, egalite des chances) : c'est l'erreur qui penalise des clients honnetes. Le taux d'alerte n'est pas adapte, car le taux reel de fraude est different entre les groupes (8 % contre 15.5 %).

**7. Comment comparer des explications d'outils differents (Orange, H2O en log-cote) ?** On ne compare pas les valeurs brutes : on compare le classement des variables et le sens de leur effet. Il faut ramener tout le monde a la meme echelle (probabilite ou log-cote), regrouper les colonnes creees par l'outil (les deux colonnes de nuit dans Orange), et toujours expliquer le meme dossier avec le meme modele quand c'est possible.

**8. Si la colonne fautive s'appelait montant_verifie, quel garde-fou la detecterait ?** Le garde-fou 1 ne regarde que les noms : un nom qui a l'air normal comme montant_verifie risque d'etre ajoute a la liste des variables autorisees, et il ne verrait alors plus rien. Le garde-fou 2, lui, regarde les valeurs et la detecte : part de la variable en tete = 0.754 / (0.754 + 0.285 + 0.056 + 0.046 + 0.045) = 0.754 / 1.186 = 0.64 soit 64 %, superieur au seuil de 60 % : le flux s'arrete.

9. Quels elements permettraient de reconstituer la decision de Mme Benali dans six mois ?
- la version du modele dans le registre MLflow, avec ses parametres et metriques ;
- les explications journalisees avec le modele (shap_benali.png, shap_global.png,
  pdp_ice.png, monotonie.png) ;
- la version des donnees (DVC, md5 cf9f6f86) et le commit Git du code ;
- la fiche modele (MODEL_CARD.md) avec les limites connues ;
- l'entree exacte (benali.csv) et la prediction (P = 0.89).


## TP 9 - Conteneurs sur Kubernetes

*Réponses à compléter (énoncé à récupérer).*

## TP 10 - Deployer et securiser une API REST

**1. Flask 500 ou FastAPI 422 ?** FastAPI. Le 422 dit que l'erreur vient de la requête et nomme le champ fautif (body, montant), en JSON. Le 500 de Flask laisse croire que le serveur est en panne, sans rien expliquer.

2. 404, 405, 422. 404 : l'adresse n'existe pas (/predict). 405 : l'adresse existe, mais pas avec cette méthode (GET au lieu de POST). 422 : l'adresse et la méthode sont bonnes, mais les données sont refusées par le schéma.

3. Chargement du modèle. Médianes : 29,7 ms (chargé une fois) et 125,6 ms (rechargé à chaque appel), soit un rapport d'environ 4,2. Les cinq tests vérifient les réponses, pas la vitesse, et les deux versions donnent les mêmes réponses. Un test de performance (charge ou latence maximale) aurait détecté le problème.

4. Plusieurs processus. 24 req/s avec 1 processus, 38 req/s avec 2. La limite de 60 par minute n'est plus exacte : chaque processus a son propre compteur en mémoire, donc une clé peut passer jusqu'à 120 requêtes par minute. Il faut un compteur partagé (Redis) ou une passerelle.

5. Clé longue en HTTP. Non, elle aurait été lue aussi facilement que admin : sa longueur empêche de la deviner, pas de l'intercepter. Il faut toujours combiner clé forte et HTTPS.

6. Essais de clés illimités. Compter aussi les échecs 401, par adresse IP et avant la vérification de la clé, puis bloquer temporairement après quelques échecs (par exemple 10 par minute), et déclencher une alerte.

7. .env dans les deux fichiers. .gitignore l'empêche d'entrer dans le dépôt Git, .dockerignore l'empêche d'entrer dans l'image : ce sont deux voies de fuite différentes. En production, la clé vient d'un coffre à secrets (Vault, coffre du fournisseur cloud) et est fournie au lancement.

8. nuit = 7. Une erreur 500 se voit. Ici, l'API répond 200 avec une probabilité normale (0,8899) calculée sur une donnée impossible : personne ne remarque l'erreur et une mauvaise décision peut être prise.

**9. Code ou déploiement ?** - Code de l'API : clé d'API (2), validation (4), limite de débit (5), erreurs discrètes (6), journal (8). - Déploiement : HTTPS (1), conteneur sans privilèges (7). - Les deux : secrets (3), car le code lit la clé dans l'environnement et le déploiement la fournit. En production, la limite de débit passe aussi côté passerelle.


## TP 11 - Applications web Flask, Django et mobile

1. Montant de -5. Le modèle fait un calcul sur des nombres : il ne sait pas qu'un montant négatif n'existe pas, donc il répond toujours. Les données sont maintenant vérifiées dans Flask v2 (BORNES), dans le formulaire Django (forms.py) et dans l'API (schéma Pydantic, réponse 422). L'application mobile s'appuie sur l'API.

2. Nouvelle version du modèle. Avec Flask, il faut remplacer model.pkl et redéployer chaque application qui en a une copie. Avec Django, on met à jour l'API une seule fois et toutes les applications en profitent, tant que le contrat ne change pas. En contrepartie, Django dépend de l'API : si elle est arrêtée, il ne peut plus prédire.

3. Fichiers Django. models.py : la table de la base. forms.py : les champs et leurs bornes. views.py : le traitement de la page (formulaire, appel de l'API, enregistrement). urls.py : quelle adresse appelle quelle vue. admin.py : l'affichage de l'historique dans l'administration. La base garde les données de la transaction (montant, ancienneté, fréquence, nuit), car le métier a besoin de l'historique. Le journal de l'API ne les garde pas, car un journal est lu par plus de monde et ne doit pas contenir de données personnelles.

4. CORS. C'est une règle appliquée par le navigateur : une page ne peut appeler une autre origine que si celle-ci l'autorise, et localhost:8081 et localhost:8000 sont deux origines différentes. Django appelle l'API de serveur à serveur et l'application sur téléphone n'est pas dans un navigateur : la règle ne s'applique pas. Pour une page sur le port 8090, on ajoute http://localhost:8090 à ORIGINES_WEB, puis on redémarre l'API.

5. Adresses. Dans l'émulateur, localhost désigne l'émulateur lui-même, pas le poste. 10.0.2.2 est l'adresse du poste vue depuis l'émulateur et n'existe que là : dans Chrome, l'appel attend puis échoue. kIsWeb vaut true dans le navigateur, ce qui permet de choisir localhost dans ce cas et 10.0.2.2 sinon. Pour un vrai téléphone, on met l'adresse IP du poste sur le wifi.

6. Tester la couche service d'abord. Si un problème apparaît ensuite, on sait qu'il vient de l'écran et non de la communication avec l'API. Ces tests sont aussi rapides à rejouer. Au cas 5, sans délai, l'application attendrait très longtemps, avec un bouton bloqué et aucun message.

7. Quatre états. Formulaire, chargement, résultat, erreur. Le bouton est désactivé pendant l'appel pour éviter les doubles envois, qui créeraient des requêtes inutiles et consommeraient la limite de débit.

8. Passage au conteneur. Le contrat n'a pas changé : même adresse, même port, même route, même clé, mêmes champs. La configuration (.env) est fournie au lancement, donc le même code tourne dans les deux cas.

9. La clé. Elle reste secrète avec Django, car elle ne quitte pas le serveur. Dans l'application mobile, elle est lisible par toute personne qui ouvre l'application : elle identifie l'application, pas l'utilisateur. Pour le grand public, il faut une connexion par utilisateur (OAuth2, jetons JWT de courte durée), un serveur intermédiaire qui garde la clé de l'API, et une limite de débit par utilisateur.

10. Avant de publier. Côté API : HTTPS avec un certificat reconnu et un nom de domaine. Côté application : une adresse en https:// dans la configuration, et le retrait de usesCleartextTraffic="true" s'il a été ajouté.

