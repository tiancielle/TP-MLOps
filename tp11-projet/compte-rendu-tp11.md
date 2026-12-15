# TP 11 - Réponses aux questions

1. **Montant de -5.** Le modèle fait un calcul sur des nombres : il ne sait pas qu'un montant négatif n'existe pas, donc il répond toujours. Les données sont maintenant vérifiées dans Flask v2 (`BORNES`), dans le formulaire Django (`forms.py`) et dans l'API (schéma Pydantic, réponse 422). L'application mobile s'appuie sur l'API.

2. **Nouvelle version du modèle.** Avec Flask, il faut remplacer `model.pkl` et redéployer chaque application qui en a une copie. Avec Django, on met à jour l'API une seule fois et toutes les applications en profitent, tant que le contrat ne change pas. En contrepartie, Django dépend de l'API : si elle est arrêtée, il ne peut plus prédire.

3. **Fichiers Django.** `models.py` : la table de la base. `forms.py` : les champs et leurs bornes. `views.py` : le traitement de la page (formulaire, appel de l'API, enregistrement). `urls.py` : quelle adresse appelle quelle vue. `admin.py` : l'affichage de l'historique dans l'administration. La base garde les données de la transaction (montant, ancienneté, fréquence, nuit), car le métier a besoin de l'historique. Le journal de l'API ne les garde pas, car un journal est lu par plus de monde et ne doit pas contenir de données personnelles.

4. **CORS.** C'est une règle appliquée par le navigateur : une page ne peut appeler une autre origine que si celle-ci l'autorise, et `localhost:8081` et `localhost:8000` sont deux origines différentes. Django appelle l'API de serveur à serveur et l'application sur téléphone n'est pas dans un navigateur : la règle ne s'applique pas. Pour une page sur le port 8090, on ajoute `http://localhost:8090` à `ORIGINES_WEB`, puis on redémarre l'API.

5. **Adresses.** Dans l'émulateur, `localhost` désigne l'émulateur lui-même, pas le poste. `10.0.2.2` est l'adresse du poste vue depuis l'émulateur et n'existe que là : dans Chrome, l'appel attend puis échoue. `kIsWeb` vaut `true` dans le navigateur, ce qui permet de choisir `localhost` dans ce cas et `10.0.2.2` sinon. Pour un vrai téléphone, on met l'adresse IP du poste sur le wifi.

6. **Tester la couche service d'abord.** Si un problème apparaît ensuite, on sait qu'il vient de l'écran et non de la communication avec l'API. Ces tests sont aussi rapides à rejouer. Au cas 5, sans délai, l'application attendrait très longtemps, avec un bouton bloqué et aucun message.

7. **Quatre états.** Formulaire, chargement, résultat, erreur. Le bouton est désactivé pendant l'appel pour éviter les doubles envois, qui créeraient des requêtes inutiles et consommeraient la limite de débit.

8. **Passage au conteneur.** Le contrat n'a pas changé : même adresse, même port, même route, même clé, mêmes champs. La configuration (`.env`) est fournie au lancement, donc le même code tourne dans les deux cas.

9. **La clé.** Elle reste secrète avec Django, car elle ne quitte pas le serveur. Dans l'application mobile, elle est lisible par toute personne qui ouvre l'application : elle identifie l'application, pas l'utilisateur. Pour le grand public, il faut une connexion par utilisateur (OAuth2, jetons JWT de courte durée), un serveur intermédiaire qui garde la clé de l'API, et une limite de débit par utilisateur.

10. **Avant de publier.** Côté API : HTTPS avec un certificat reconnu et un nom de domaine. Côté application : une adresse en `https://` dans la configuration, et le retrait de `usesCleartextTraffic="true"` s'il a été ajouté.
