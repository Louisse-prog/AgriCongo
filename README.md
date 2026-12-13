# AgriCongo

### Cultivons notre avenir.

AgriCongo est une plateforme numérique dédiée à la valorisation et à la promotion de l'agriculture en République du Congo.

Son ambition est de centraliser les informations agricoles, de mettre en lumière les productions locales et de faciliter l'accès aux connaissances, aux formations, aux financements et aux opportunités du secteur agricole congolais.

> Découvrons, valorisons et développons l'agriculture congolaise.

---

## Présentation du projet

L'agriculture représente un secteur important pour le développement économique et social de la République du Congo.

Cependant, les informations relatives aux productions agricoles, aux initiatives locales, aux techniques de culture et aux opportunités restent parfois dispersées.

AgriCongo ambitionne de répondre à cette problématique en proposant un espace numérique accessible à tous, consacré à l'information et à la valorisation du potentiel agricole congolais.

## Objectifs

- Promouvoir l'agriculture congolaise.
- Valoriser les cultures et les productions locales.
- Présenter les différentes activités d'élevage.
- Centraliser les actualités agricoles.
- Partager des guides et des connaissances pratiques.
- Faciliter l'accès aux opportunités de formation et de financement.
- Encourager l'intérêt des jeunes pour l'entrepreneuriat agricole.

## Public cible

La plateforme s'adresse notamment :

- Aux agriculteurs et producteurs.
- Aux étudiants et jeunes entrepreneurs.
- Aux investisseurs.
- Aux professionnels du secteur agricole.
- Aux associations et organisations agricoles.
- Au grand public.

## Couverture géographique

AgriCongo a vocation à couvrir l'ensemble du territoire de la République du Congo, en mettant en valeur les spécificités agricoles des différents départements.

## Fonctionnalités prévues

### 1. Accueil
- Présentation de la plateforme.
- Mise en avant du potentiel agricole congolais.
- Présentation des principales rubriques.
- Sélection des actualités et opportunités.

### 2. Cultures agricoles
- Catalogue des principales cultures.
- Présentation des caractéristiques de chaque culture.
- Zones de production.
- Conditions générales de culture.
- Importance économique et alimentaire.

### 3. Élevage
- Présentation des différentes activités d'élevage.
- Bovins, porcins, volailles, caprins et ovins.
- Pisciculture.

### 4. Actualités agricoles
- Publications d'actualités.
- Informations sur les initiatives agricoles.
- Articles et événements du secteur.

### 5. Guides agricoles
- Guides pratiques.
- Techniques de culture.
- Conseils de production.
- Gestion et protection des cultures.

### 6. Opportunités
- Formations.
- Financements.
- Programmes d'accompagnement.
- Appels à projets.
- Partenariats et événements.

### 7. Contact
- Formulaire de contact.
- Possibilité d'envoyer un message à l'équipe AgriCongo.

### 8. Administration
- Gestion des cultures.
- Gestion des actualités.
- Gestion des guides.
- Gestion des opportunités.
- Gestion des messages.

---

##  Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Python | Langage de programmation |
| Django | Framework backend |
| Django Templates | Génération des interfaces |
| HTML5 | Structure des pages |
| Tailwind CSS | Stylisation des interfaces |
| JavaScript | Interactions |
| SQLite | Base de données en développement |
| PostgreSQL | Base de données envisagée en production |
| Git | Gestion de versions |
| GitHub | Hébergement et collaboration |

---

## Structure du projet

```text
AgriCongo/
│
├── config/              # Configuration Django
│
├── core/                # Application principale
│
├── templates/           # Templates HTML
│
├── static/              # CSS, JavaScript et ressources
│
├── media/               # Fichiers et images
│
├── .venv/               # Environnement virtuel
│
├── manage.py            # Commandes de gestion Django
├── requirements.txt     # Dépendances Python
├── .gitignore           # Fichiers exclus de Git
└── README.md            # Documentation du projet
```

Cette structure évoluera au fur et à mesure de l'ajout des fonctionnalités.

---

## ⚙️ Installation et configuration

### Prérequis

- Python 3
- Git
- pip

### 1. Cloner le dépôt

```bash
git clone https://github.com/Louisse-prog/AgriCongo.git
```

### 2. Accéder au projet

```bash
cd AgriCongo
```

### 3. Créer un environnement virtuel

```bash
python3 -m venv .venv
```

### 4. Activer l'environnement virtuel

Sous Linux :

```bash
source .venv/bin/activate
```

### 5. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 6. Appliquer les migrations

```bash
python manage.py migrate
```

### 7. Lancer le serveur de développement

```bash
python manage.py runserver
```

Accéder à la plateforme :

http://127.0.0.1:8000/

---

## Workflow Git

Le projet utilise une organisation par branches afin de maintenir un développement structuré.

| Branche | Rôle |
|---|---|
| `main` | Version stable du projet |
| `develop` | Branche principale de développement |
| `feature/*` | Développement de nouvelles fonctionnalités |
| `fix/*` | Correction de problèmes |

### Processus de développement

1. Partir de la branche `develop`.
2. Créer une branche dédiée à la fonctionnalité.
3. Développer et tester les modifications.
4. Effectuer des commits explicites.
5. Envoyer la branche sur GitHub.
6. Créer une Pull Request vers `develop`.
7. Vérifier les modifications et fusionner la Pull Request.

---

## État du projet

**Statut : En cours de développement.**

AgriCongo est actuellement dans sa phase initiale de développement.

Les prochaines étapes concernent notamment :

- La configuration complète de Django.
- La mise en place de Tailwind CSS.
- La création de l'interface utilisateur.
- Le développement des différentes applications.
- La conception de la base de données.
- L'intégration des fonctionnalités dynamiques.

---

## Perspectives d'évolution

À long terme, AgriCongo pourra évoluer vers une plateforme AgriTech plus complète, avec notamment :

- Des profils pour les producteurs agricoles.
- Une mise en relation entre producteurs et acheteurs.
- Un espace de publication d'annonces agricoles.
- Des fonctionnalités de géolocalisation.
- Des outils numériques de gestion agricole.
- Des intégrations de paiement adaptées au contexte local.

Ces fonctionnalités constituent des perspectives futures et ne font pas partie de la première version.

---

## Contribution

Les contributions et suggestions visant à améliorer AgriCongo sont les bienvenues.

Toute proposition d'évolution devra être discutée avant son intégration au projet.

---

##  Licence

Licence à définir.

---

**AgriCongo — Cultivons notre avenir. **