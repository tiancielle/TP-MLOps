# TP 11 - Bilan
Parcours mobile : React Native     Appareil : navigateur (Edge)

## Contrat (etape 3)
POST /v1/predict, en-tete X-API-Key

| Champ envoye | Type   | Bornes           |   | Champ renvoye  | Type    |
|--------------|--------|------------------|---|----------------|---------|
| montant      | float  | > 0, <= 1000000  |   | fraude         | bool    |
| anciennete   | int    | 0 a 600          |   | probabilite    | float   |
| freq_24h     | int    | 0 a 500          |   | version_modele | str     |
| nuit         | int    | 0 ou 1           |   | id_requete     | str     |

Codes : 200 succes, 401 cle absente ou fausse, 422 donnees refusees, 429 trop de requetes.
Adresse du poste sur le wifi le jour du TP : 10.22.52.247 (l'API y repond depuis le poste).

## Flask et Django (etapes 4 a 9)
| Test         | Flask v1                           | Flask v2                     | Django |
|--------------|------------------------------------|------------------------------|--------|
| Mme Benali   | Fraude probable : 0.8899           | Fraude probable : 0.8899     | Fraude probable : 0,8899, modele 1.0.0, ref. 4a0ae921 |
| montant = -5 | Transaction normale : 0.0011 (absurde) | Valeur hors bornes : montant | "Assurez-vous que cette valeur est superieure ou egale a 0.01." |
| API arretee  | (sans objet)                       | (sans objet)                 | Service de prediction indisponible, reessayez plus tard. |

## Plan de tests (etape 17)
| # | Test              | Message attendu                         | Obtenu | Capture (captures/) |
|---|-------------------|-----------------------------------------|--------|---------------------|
| 1 | Mme Benali        | verdict, 0.8899, version, reference     | conforme, ref. e5523754 | test1-benali.png |
| 2 | montant = -5      | Donnees saisies invalides.              | conforme | test2-moins5.png |
| 3 | mauvaise cle      | Application non autorisee.              | conforme | test3-mauvaise-cle.png |
| 4 | conteneur arrete  | Pas de connexion / Service indisponible | conforme dans les deux applications | test4-conteneur-arrete.png, django-api-arretee.png |
| 5 | API muette        | Le service ne repond pas, reessayez.    | conforme, apres 8,2 s | test5-api-muette.png |
| 6 | sans CORS (web)   | Pas de connexion au service.            | conforme, "blocked by CORS policy" dans la console | test6-sans-cors.png |
| 7 | Django, montant -5 | refuse, aucune ligne dans le journal   | conforme, 0 ligne | test7-django-moins5.png |
| 8 | mode avion (tel.) | Pas de connexion au service.            | non joue : test sur telephone seulement | - |

## Trace (etape 16)
Reference application : e5523754   Reference Django : fa5114a1

Lignes du journal du conteneur :

    prediction id=e5523754 version=1.0.0 proba=0.8899 duree_ms=138.2
    prediction id=fa5114a1 version=1.0.0 proba=0.8899 duree_ms=84.8
