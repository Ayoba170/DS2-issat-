# DS2-issat-
Projet DS2 Eya et Wissel 
## Fonctionnalités
- Recherche d'une ville via l'API Open-Meteo (sans clé API).
- Sauvegarde et relecture des données dans `data/villes.json`.
- Interface web responsive avec Flask.
- Recherche par nom/pays et filtre par région.
- Statistiques simples sur la collection.
- Suppression d'une ville et export CSV.
- Gestion des erreurs réseau, HTTP, délai d'attente et résultat introuvable.

## Installation
Python 3.10 ou supérieur recommandé.

```bash
# 1. Créer et activer un environnement virtuel
python -m venv .venv

Windows PowerShell
.venv\\Scripts\\Activate.ps1

Linux / macOS
source .venv/bin/activate

# 2. Installer les dépendances
pip install -r requirements.txt

# 3. Lancer l'application
python app.py
```

Ouvrir ensuite http://127.0.0.1:5000 dans le navigateur.

## Organisation
- `app.py` : routes web et logique de l'application.
- `api.py` : communication avec l'API Open-Meteo.
- `donnees.py` : lecture, écriture, ajout, suppression et export CSV.
- `templates/index.html` : structure de l'interface.
- `static/style.css` : mise en forme responsive.
- `data/villes.json` : données d'exemple et stockage local.

## API utilisée
Open-Meteo Geocoding API : https://geocoding-api.open-meteo.com/v1/search

Exemple : `https://geocoding-api.open-meteo.com/v1/search?name=Tunis`

## Tests manuels à effectuer
1. Lancer le projet et vérifier que Tunis, Sfax et Sousse apparaissent.
2. Ajouter une ville connue (ex. Paris).
3. Ajouter une chaîne inexistante et vérifier le message d'erreur.
4. Couper Internet puis tenter un ajout : l'application doit afficher une erreur sans planter.
5. Rechercher un pays ou une ville et filtrer par région.
6. Supprimer une ville, actualiser la page et vérifier la sauvegarde.
7. Exporter le CSV et l'ouvrir.

## Licence
Ce projet est distribué sous licence MIT. Voir `LICENSE`.

## Déclaration d'utilisation de l'IA
À adapter honnêtement par l'équipe : 
# Déclaration d'utilisation de l'intelligence artificielle
Outil utilisé : ChatGPT (OpenAI).

Pourquoi avons-nous utilisé l'IA ?**

Nous avons utilisé ChatGPT comme outil d'assistance pendant le développement de notre projet GeoData. Il nous a aidés à organiser le code Python en plusieurs fichiers, à comprendre le fonctionnement de l'API Open-Meteo et à améliorer l'interface web.

Parties proposées par l'IA :**

- Proposition de l'organisation des fichiers du projet.
- Assistance dans la création des fonctions de communication avec l'API.
- Proposition de fonctions pour enregistrer et lire les données JSON.
- Assistance dans la création de l'interface avec Flask, HTML et CSS.
- Proposition de fonctionnalités supplémentaires : recherche, filtrage, suppression et exportation CSV.
- Aide à la rédaction du README et de la documentation.

Vérifications et corrections effectuées :**

- Vérification de la structure des données retournées par l'API Open-Meteo.
- Vérification de l'enregistrement et de la lecture des données dans le fichier JSON.
- Tests de recherche et d'ajout de villes.
- Vérification des messages d'erreur en cas de ville introuvable ou de problème de connexion.
- Vérification de l'affichage de l'interface sur le navigateur.
- Adaptation du code et correction des erreurs rencontrées pendant les tests.

Ce que nous avons compris et sommes capables d'expliquer :**

- Le rôle de chaque fichier Python.
- Le fonctionnement des requêtes HTTP avec la bibliothèque Requests.
- La récupération des données JSON depuis une API.
- La lecture et l'écriture des fichiers JSON.
- La gestion des exceptions avec `try/except`.
- Le fonctionnement des routes Flask.
- La recherche, le filtrage et l'exportation des données CSV.
- Le rôle de Git et GitHub dans le travail collaboratif.

Conclusion :
L'intelligence artificielle a été utilisée comme un outil d'assistance et d'apprentissage. Les propositions obtenues ont été étudiées, testées et adaptées au projet. Notre objectif était de comprendre le fonctionnement de l'application et d'être capables d'expliquer les différentes parties de notre code.
Monsieur c'est aussi faute de manque de connaissance et des outill!
merci pour votre compréhension MONSIUER Abdelwahed!
Vous étes incroyable et un idole!
