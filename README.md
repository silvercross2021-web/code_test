# Cooldeal - Plateforme E-commerce Multi-vendeurs

**Cooldeal** est une marketplace e-commerce moderne développée avec Django, permettant aux établissements commerciaux de vendre leurs produits en ligne avec un système complet de gestion des commandes, paiements et profils utilisateurs.

---

## Table des Matières

- [Fonctionnalités](#fonctionnalités)
- [Démarrage Rapide](#démarrage-rapide)
- [Structure du Projet](#structure-du-projet)
- [Configuration](#configuration)
- [Tests](#tests)
- [Documentation](#documentation)
- [Contribuer](#contribuer)
- [Licence](#licence)

---

## Fonctionnalités

### Pour les Établissements (Vendeurs)
- Gestion de boutique : Création et personnalisation de l'espace vendeur
- Catalogue produits : Ajout, modification, suppression de produits
- Gestion des stocks : Suivi en temps réel des disponibilités
- Promotions : Création d'offres spéciales et codes promotionnels
- Commandes : Traitement et suivi des commandes clients
- Statistiques : Tableau de bord avec ventes et performances

### Pour les Clients
- Navigation intuitive : Recherche et filtrage avancé de produits
- Panier d'achat : Gestion avec calcul automatique des totaux
- Codes promotionnels : Application de réductions
- Commandes : Suivi complet du statut des commandes
- Paiement sécurisé : Intégration Cinetpay
- Reçus PDF : Génération automatique des factures

### Pour l'Administration
- Gestion des utilisateurs : Clients et établissements
- Modération : Validation des contenus et produits
- Configuration : Bannières, informations du site
- Analytics : Statistiques globales de la plateforme

---

## Démarrage Rapide

### Prérequis
- Python 3.11 ou supérieur
- pip (gestionnaire de packages Python)
- Git

### 1. Cloner le projet
```bash
git clone https://github.com/votre-repo/cooldeal.git
cd cooldeal
```

### 2. Environnement virtuel
```bash
# Créer l'environnement virtuel
python -m venv venv

# Activer l'environnement
# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate
```

### 3. Installation des dépendances
```bash
pip install -r requirements.txt
```

### 4. Configuration de la base de données
```bash
# Créer les migrations
python manage.py makemigrations

# Appliquer les migrations
python manage.py migrate
```

### 5. Créer un superutilisateur
```bash
python manage.py createsuperuser
```

### 6. Démarrer le serveur
```bash
python manage.py runserver
```

Accédez à l'application : http://localhost:8000

---

## Structure du Projet

```
cooldeal/
├── manage.py                    # Point d'entrée Django
├── requirements.txt             # Dépendances Python
├── README.md                   # Ce fichier
├── .gitignore                  # Fichiers ignorés par Git
├── cooldeal/                   # Configuration du projet
│   ├── __init__.py
│   ├── settings.py             # Paramètres Django
│   ├── urls.py                 # URLs principales
│   ├── wsgi.py                 # Interface WSGI
│   └── asgi.py                 # Interface ASGI
├── base/                       # Application de base
├── client/                     # Gestion des clients
├── contact/                    # Formulaire de contact
├── customer/                   # Profils utilisateurs
├── shop/                       # Catalogue et produits
├── site_config/                # Configuration du site
├── website/                    # Pages publiques
├── media/                      # Fichiers uploadés
├── static/                     # Fichiers statiques
├── tests/                      # Suite de tests
│   ├── functional/              # Tests fonctionnels
│   ├── integration/             # Tests d'intégration
│   ├── unit/                    # Tests unitaires
│   └── static/                  # Tests statiques
└── DOC/                        # Documentation technique
```

### Emplacement des fichiers de tests

**Dossier principal des tests :** `tests/`

- **Tests unitaires :** `tests/unit/unit.md`
  - Contient la documentation des tests unitaires
  - Commandes pour lancer les tests unitaires
  - Liste des modèles et méthodes à tester

- **Tests d'intégration :** `tests/integration/integration.md`
  - Contient la documentation des tests d'intégration
  - Commandes pour tester les interactions entre modules
  - Scénarios de flux complets

- **Tests fonctionnels :** `tests/functional/fonctionnel.md`
  - Contient la documentation des tests fonctionnels
  - Commandes pour les tests avec Playwright
  - Scénarios de parcours utilisateur

- **Tests statiques :** `tests/static/TESTS_STATIQUES.md`
  - Contient la documentation des tests statiques
  - Commandes pour l'analyse de code (flake8, bandit, black)
  - Vérifications de sécurité et qualité

### Emplacement des fichiers de documentation

**Dossier principal de documentation :** `DOC/`

- **Analyse complète du projet :** `DOC/ANALYSE_PROJET.md`
  - Analyse détaillée de l'architecture
  - Spécifications fonctionnelles
  - Structure de la base de données
  - Documentation technique complète

---

## Configuration

### Variables d'environnement
Créez un fichier `.env` à la racine du projet :

```bash
# Configuration Django
SECRET_KEY=votre-secret-key-ici
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

# Base de données
DB_NAME=cooldeal
DB_USER=postgres
DB_PASSWORD=votre-password
DB_HOST=localhost
DB_PORT=5432

# Configuration Email
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_HOST_USER=votre-email@gmail.com
EMAIL_HOST_PASSWORD=votre-app-password

# Cinetpay (Paiement)
CINETPAY_API_KEY=votre-api-key
CINETPAY_SECRET_KEY=votre-secret-key
CINETPAY_SITE_ID=123456
```

### Configuration en production
```bash
# Variables de production
DEBUG=False
ALLOWED_HOSTS=votre-domaine.com,www.votre-domaine.com

# Sécurité
SECURE_SSL_REDIRECT=True
SECURE_HSTS_SECONDS=31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS=True
SECURE_HSTS_PRELOAD=True
```

---

## Tests

Le projet inclut une suite complète de tests :

### Types de tests
- **Tests unitaires** : Validation des composants individuels
- **Tests d'intégration** : Validation des interactions entre modules
- **Tests fonctionnels** : Simulation des parcours utilisateur
- **Tests statiques** : Analyse de qualité et sécurité du code

### Lancer les tests

#### Tous les tests
```bash
# Tests unitaires
python -m pytest tests/unit/ -v

# Tests d'intégration
python -m pytest tests/integration/ -v

# Tests fonctionnels
python tests/functional/run_all_tests.py

# Tests statiques
python manage.py check && flake8 . && bandit -r .
```

#### Tests spécifiques
```bash
# Un module de tests
python -m pytest tests/unit/test_models.py -v

# Une méthode spécifique
python -m pytest tests/unit/test_models.py::TestProductModel::test_product_creation -v

# Avec couverture de code
python -m pytest tests/unit/ --cov=app --cov-report=html
```

### Rapports de tests
- **Couverture** : `htmlcov/index.html`
- **Rapports fonctionnels** : `reports/`
- **Résultats statiques** : `reports/`

---

## Documentation

### Documentation technique
- **Analyse complète du projet** : `DOC/ANALYSE_PROJET.md`
  - Analyse détaillée de l'architecture et spécifications
- **Tests unitaires** : `tests/unit/unit.md`
  - Documentation complète des tests unitaires avec commandes
- **Tests d'intégration** : `tests/integration/integration.md`
  - Documentation des tests d'intégration et scénarios
- **Tests fonctionnels** : `tests/functional/fonctionnel.md`
  - Documentation des tests fonctionnels et parcours utilisateur
- **Tests statiques** : `tests/static/TESTS_STATIQUES.md`
  - Documentation des tests de qualité et sécurité du code

### Documentation API
```bash
# Générer la documentation API
python manage.py spectacular --file schema.yml
```

---

## Déploiement

### Développement
```bash
python manage.py runserver 0.0.0.0:8000
```

### Production avec Docker
```bash
# Construire l'image
docker build -t cooldeal .

# Lancer le conteneur
docker run -p 8000:8000 cooldeal
```

### Production avec Gunicorn
```bash
# Installer Gunicorn
pip install gunicorn

# Lancer l'application
gunicorn cooldeal.wsgi:application --bind 0.0.0.0:8000
```

---

## Contribuer

### Flux de travail
1. Forker le projet
2. Créer une branche de fonctionnalité
3. Committer vos changements
4. Pousser vers la branche
5. Créer une Pull Request

### Convention de commits
```bash
feat: ajouter une nouvelle fonctionnalité
fix: corriger un bug
docs: mettre à jour la documentation
style: formatter le code
refactor: restructurer le code
test: ajouter des tests
chore: tâche de maintenance
```

### Code style
- Utiliser **Black** pour le formatage
- Suivre les conventions **PEP 8**
- Ajouter des tests pour nouvelles fonctionnalités
- Documenter le code complexe

---

## Outils et Technologies

### Backend
- **Django 4.2.9** : Framework web
- **Python 3.11+** : Langage de programmation
- **PostgreSQL** : Base de données (production)
- **SQLite** : Base de données (développement)

### Frontend
- **Bootstrap** : Framework CSS
- **JavaScript** : Interactivité
- **jQuery** : Manipulation DOM

### Tests
- **Pytest** : Framework de tests
- **Playwright** : Tests fonctionnels
- **Coverage** : Couverture de code
- **Flake8** : Analyse de style
- **Bandit** : Analyse de sécurité

### Déploiement
- **Docker** : Conteneurisation
- **Gunicorn** : Serveur WSGI
- **Nginx** : Serveur web (production)

---

## Statistiques du Projet

- **Lignes de code** : ~15,000+
- **Tests** : 200+ méthodes de test
- **Couverture** : 90%+ minimum
- **Modules Django** : 8 applications
- **Modèles** : 25+ modèles de données

---

## Signaler des Bugs

Pour signaler un bug ou demander une fonctionnalité :

1. Vérifier si le problème existe déjà
2. Créer une nouvelle issue
3. Décrire le problème en détail
4. Ajouter des captures d'écran si nécessaire
5. Préciser l'environnement (OS, navigateur, version)

---

## Support

### Équipe de développement
- **Mainteneur principal** : Équipe Cooldeal
- **Email** : support@cooldeal-ci.com
- **Documentation** : [docs.cooldeal-ci.com](https://docs.cooldeal-ci.com)

### Communauté
- **Discussions** : [GitHub Discussions](https://github.com/votre-repo/cooldeal/discussions)
- **Wiki** : [GitHub Wiki](https://github.com/votre-repo/cooldeal/wiki)

---

## Licence

Ce projet est sous licence **MIT** - voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

## Remerciements

- **Django Team** : Pour le framework incroyable
- **Cinetpay** : Pour la solution de paiement
- **Contributeurs** : Pour leur temps et expertise
- **Utilisateurs** : Pour leurs retours et suggestions

---

**Cooldeal - Votre Marketplace de Confiance**
#   c o d e _ t e s t  
 