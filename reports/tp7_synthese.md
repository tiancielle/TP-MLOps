# TP 7 — Synthese : Prefect, Node-RED et integration continue

| Critere | Prefect (orchestrateur) | Node-RED (low-code) | Chaine CI (GitHub Actions, GitLab CI) |
|---|---|---|---|
| Ce qui declenche l'execution | une planification (cron `0 6 * * 1`), un Quick run dans l'interface, un appel a l'API | un evenement : un bouton (inject), une minuterie (toutes les 10 s), une erreur (catch), une requete HTTP | un push, une merge request, un tag |
| Qui peut la modifier | un developpeur Python (flow_mlops.py) | n'importe qui ayant acces a l'editeur web, a la souris | un developpeur, via un fichier YAML dans le depot et une revue de code |
| En cas d'echec | reessais automatiques (2 sur le pipeline), etat Failed en rouge, tache fautive identifiee, journaux de chaque tache | rien par defaut : il faut prevoir un noeud catch, ici une alerte horodatee dans reports/alertes.log | le pipeline est rouge, la fusion est bloquee, l'auteur est notifie |
| Comment on la versionne | le fichier .py est dans Git | export JSON (nodered/flows.json) commite a la main | le fichier YAML est dans Git avec le code |
| Adapte a | des TRAITEMENTS recurrents en Python (reentrainement, validation, notification) | brancher ces traitements sur des evenements et surveiller un service, sans code | valider le CODE a chaque modification (tests, lint, build d'image) |

**Conclusion** : Prefect execute et surveille des traitements recurrents ecrits en Python ;
Node-RED branche ces traitements sur des evenements (un bouton, une minuterie, une erreur)
sans code ; une chaine CI valide le code a chaque modification. Les trois sont complementaires :
ici Node-RED declenche le deploiement Prefect par son API, et surveille le modele servi par MLflow.
