# DEVEA, gestion CVC

Prototype de logiciel tout-en-un pour artisans et entreprises CVC (chauffage, ventilation, climatisation) : devis assistés, facturation, chantiers, mode terrain hors connexion, suivi des fluides frigorigènes, conformité.

## Contenu du dépôt

- `index.html` : l'application complète, dans un seul fichier (HTML, CSS et JavaScript). Aucune installation ni serveur nécessaire.
- `README.md` : ce fichier.
- `.gitignore` : fichiers à ne pas versionner.

## Lancer l'application en local

Ouvrez simplement `index.html` dans Chrome, Edge ou Firefox.

## Comptes de démonstration

| Rôle | Identifiant | Mot de passe |
| --- | --- | --- |
| Dirigeante (accès complet, 2FA) | s.marchand@atelierclimat95.fr | Devea2026! |
| Administratrice (sans CA ni marges) | n.benali@atelierclimat95.fr | Devea2026! |
| Technicien (mode terrain) | j.roche@atelierclimat95.fr | Devea2026! |

Code de vérification (2FA) du compte dirigeante : `482913`.

## Limites du prototype

- L'authentification, l'IA (devis, scanner, assistant), la signature électronique, les paiements, les SMS et la transmission à la plateforme agréée sont **simulés**. Rien n'est réellement envoyé.
- Les données sont des données de démonstration, stockées dans le navigateur.
- Les mots de passe ci-dessus sont des identifiants de démonstration. Ne les réutilisez pour aucun service réel.

## Mise en ligne avec GitHub Pages

1. Poussez le dépôt sur GitHub.
2. Dans le dépôt : **Settings → Pages**.
3. Dans **Build and deployment**, choisissez **Deploy from a branch**, branche `main`, dossier `/ (root)`.
4. Le site est publié à l'adresse `https://<votre-compte>.github.io/<nom-du-depot>/`.

Ne publiez pas de données réelles de clients dans ce dépôt : la version publiée est accessible à tous.
