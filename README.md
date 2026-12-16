# Assistant de la Pharmacie Béatrice (Aignan)

Petit assistant web qui renseigne les clients de la Pharmacie Béatrice, 9 rue du Duc-de-Bouillon, 32290 Aignan.

Il répond sur :
- les horaires, avec l'indication « ouverte / fermée en ce moment » ;
- les services ;
- l'envoi d'ordonnance ;
- la prise de rendez-vous ;
- la pharmacie de garde ;
- les urgences ;
- les professionnels de santé d'Aignan ;
- la mairie.

## Principes

- **Aucune intelligence artificielle générative.** Les réponses suivent des règles fixes, écrites à l'avance. L'assistant n'invente donc rien et ne coûte rien à l'usage.
- **Aucun conseil de santé.** Les questions sur les médicaments ou les symptômes sont renvoyées vers le pharmacien, le 116 117 ou le 15.
- **Aucune donnée collectée.** Rien n'est enregistré et aucun formulaire n'est envoyé. Les ordonnances passent par la messagerie sécurisée de Mon espace santé, jamais par le chat ni par un e-mail ordinaire.
- **Une seule source d'information : `data.json`.** Toute réponse en vient. L'assistant ne contient aucune information écrite en dur ailleurs.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | La page : affichage, règles de réponse et aiguillage des questions |
| `data.json` | Les informations : pharmacie, horaires, services, garde, urgences, professionnels, mairie |

## Mettre à jour une information

Modifier `data.json`, puis changer la date `"maj"`.

Le panneau « Pour la pharmacie : informations à vérifier » est masqué pour le public. Pour le voir, ajouter `?admin` à la fin de l'adresse. Une ligne dont la valeur est `"verifie": false` affiche « (à vérifier) ». Elle fait aussi apparaître le bandeau « Version de travail » tant qu'elle n'est pas confirmée.

## Tester sur son ordinateur

La page lit `data.json` par le réseau : il faut donc la servir avec un petit serveur, pas l'ouvrir en double-cliquant. Lancer `python3 -m http.server` dans ce dossier, puis ouvrir http://localhost:8000.

## Publier avec GitHub Pages (gratuit)

1. Ouvrir Settings, puis Pages.
2. Dans Source, choisir « Deploy from a branch », puis la branche `main` et le dossier `/ (root)`.
3. L'adresse obtenue (`https://<compte>.github.io/<dépôt>/`) peut être mise sur Google Business Profile et Facebook.

## Choix déjà faits

- **Pas de réservation en ligne.** Une réservation contient des données de santé, qui exigent un hébergement certifié HDS. Les rendez-vous se prennent par téléphone ou au comptoir.
- **Ordonnances.** Elles passent par Mon espace santé vers la boîte Medimail de la pharmacie : pharmacie.beatrice.32290.aignan@pharmacien.oc.mssante.fr.
- **Médecin de garde.** Le numéro mis en avant est le 116 117, celui de la régulation du Gers. Le 15 reste le numéro de l'urgence vitale.
