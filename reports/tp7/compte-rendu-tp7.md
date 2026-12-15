# TP 7 — Compte rendu : automatiser les workflows MLOps

## Environnement
Prefect 3.9.8 (serveur local, port 4200), Node-RED 5.0.10 (Node.js 24, port 1880),
MLflow 3.16.1, modele fraude-flaml@production servi sur le port 8101.

## Resultats
| Etape | Resultat | Preuve |
|---|---|---|
| 1. Serveur | dashboard sur http://127.0.0.1:4200, PREFECT_API_URL reglee | 01-serveur.txt |
| 2. Workflow | 4 taches, F1 0.8636 >= 0.82 : modele accepte, Completed | 02-flow-ok.txt, prefect_runs.png |
| 3. Regle de qualite | max_depth=2 : `F1 0.2013 < seuil 0.82 : modele refuse`, Failed ; retour a 12 : etapes « cached », F1 0.8636, Completed | 03-flow-echec.txt, 03b-flow-retour-vert.txt, prefect_run_echec.png, prefect_dashboard.png |
| 4. Planification | pool-tp, deploiement hebdomadaire (lundi 6 h), id a1da7c03-..., worker demarre | 04-deploiement.txt, prefect_deployments.png, prefect_deploiement_hebdomadaire.png |
| 5. Quick run | lance depuis l'interface, execute par le worker, Completed | prefect_quickrun_lance.png, 05-worker-quickrun.txt |
| 7. Flux 1 | « Exécution flying-teal créée, état : Scheduled », puis Completed dans le worker | nodered_flux1_apres_clic.png, 07-worker-flux1-nodered.txt |
| 8. Flux 2 | service en marche : « Transaction suspecte : 8500 MAD la nuit » toutes les 10 s ; service arrete : `ALERTE service du modele indisponible : RequestError: connect ECONNREFUSED 127.0.0.1:8101` toutes les 10 s ; service relance : les alertes cessent | nodered_flux2_normal.png, nodered_flux2_panne.png, ../alertes.log |
| 9. Versionnement | nodered/flows.json (16 noeuds) commite avec flow_mlops.py | nodered/flows.json, ../tp7_synthese.md |

## Reponses aux questions

**1. Roles.** L'orchestrateur (Prefect) execute un traitement en plusieurs taches, le
planifie, le relance en cas d'erreur et garde l'historique des executions. L'outil low-code
(Node-RED) relie des evenements a des actions sans programmer : un bouton, une minuterie, une
erreur. La chaine CI se declenche sur une modification du code et verifie que ce code est
correct (tests, build) avant qu'il soit fusionne. Prefect fait tourner les traitements,
Node-RED les branche sur des evenements, la CI controle le code.

**2. Echec a 6 h un lundi.** L'execution passe en Failed dans l'interface Prefect, mais
personne n'est prevenu si rien n'est configure. Il faut une notification (Automations de
Prefect : e-mail ou Slack sur l'etat Failed). L'equipe doit trouver quelle tache a echoue,
le message d'erreur et les journaux (ex. « F1 0.2013 < seuil 0.82 »), et les parametres
utilises. Node-RED peut interroger regulierement l'API de Prefect (etat des dernieres
executions) ou recevoir un webhook, puis envoyer l'alerte (e-mail, message, fichier journal),
comme le flux 2 le fait pour le service du modele.

**3. Reessais.** L'echec du pipeline peut etre passager (fichier verrouille, disque ou reseau
lent) : reessayer peut suffire. L'echec de la validation est deterministe : avec le meme
modele, le F1 sera toujours 0.2013. Reessayer ne change rien, ce serait du temps perdu, et
on ne veut surtout pas « forcer » la validation jusqu'a ce qu'elle passe.

**4. Bouton accessible a tous.** Risques : lancements repetes qui consomment les ressources
(plusieurs entrainements en meme temps), lancement par une personne non autorisee, au mauvais
moment, sans trace de qui l'a fait. L'editeur Node-RED est ouvert sans mot de passe par
defaut : n'importe qui peut aussi modifier le flux. Protections : activer l'authentification
de Node-RED (adminAuth), proteger l'API Prefect, limiter la concurrence du deploiement a une
execution, ajouter une confirmation et journaliser qui a clique. La regle de qualite reste
le garde-fou : un mauvais modele ne passe pas la validation.

**5. Incident « otherwise ».** Quand le service est tombe, le noeud http request a quand meme
envoye un message (avec le texte de l'erreur) ; il ne contenait pas de predictions, il est
donc parti dans « otherwise » et s'est affiche comme « Transaction normale ». La panne etait
classee comme un cas normal. Avec `== 0`, seul un vrai 0 est normal ; une panne passe par le
noeud catch. Sur notre capture pendant la panne, aucune « Transaction normale » ne s'affiche.
Lecon : une surveillance doit etre testee dans le cas de panne, et tout cas inconnu doit etre
traite comme une anomalie, jamais comme « normal » par defaut.

**6. Interface graphique contre fichier.** Avantages : rapide, visuel, accessible a des
profils non developpeurs, on voit l'etat de chaque noeud en direct. Risques : les changements
sont faits directement en production, sans revue ni historique, et on peut casser le flux en
un clic. L'export JSON ne regle pas tout : il faut penser a exporter a chaque modification, le
diff JSON est difficile a relire (ids, positions x/y), les identifiants secrets ne sont pas
exportes (fichier credentials a part), et les chemins et URL sont codes en dur (le chemin de
alertes.log, l'id du deploiement Prefect).

**7. Autre declencheur.** Une derive des donnees : la distribution des transactions recues
change (montants moyens, part de transactions de nuit). On la detecte en comparant les donnees
recentes a celles de l'entrainement (test statistique, PSI, outil comme Evidently) dans une
tache planifiee. Autres possibilites : la baisse du F1 mesure sur les transactions etiquetees
apres coup, ou l'arrivee d'un nouveau lot de donnees versionne avec DVC. Quand le seuil est
depasse, on appelle l'API Prefect (comme le flux 1).
