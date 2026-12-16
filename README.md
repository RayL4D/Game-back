# Dungeon Heroes – API (Game-back)

API REST du jeu de rôle web **Dungeon Heroes**, développée avec **Django REST Framework**.
Elle gère les comptes, les parties, la carte du donjon, les déplacements, les combats, l'inventaire et la sauvegarde de l'état de chaque partie.

Le front-end React associé se trouve dans le dépôt [Game-front](https://github.com/RayL4D/Game-front).

> Projet réalisé pendant deux stages (2024 et 2025), en équipe.

---

## Fonctionnalités

- **Authentification JWT** (access + refresh token) et permissions : toutes les routes demandent un utilisateur connecté, certaines sont réservées à l'administrateur.
- **Parties** : création d'une nouvelle partie et chargement d'une partie existante, une partie par personnage.
- **Personnages** : classes, compétences, niveaux et points de compétence.
- **Donjon en tuiles** : cartes reliées par des portails, portes de chaque tuile codées en binaire (1 = ouverte, 0 = fermée).
- **Actions de jeu** : déplacements (nord, sud, est, ouest), attaque (arme principale, secondaire, compétence), soin, ramassage d'objets.
- **Inventaire** : armes, armures, consommables, emplacements d'équipement, coffres.
- **PNJ, dialogues et boutiques.**
- **Sauvegarde par utilisateur et par partie** de l'état des tuiles visitées, des PNJ et des objets (un objet ne peut pas être ramassé deux fois).
- **Documentation interactive** de l'API avec Swagger et ReDoc.

## Stack technique

| Domaine | Outils |
| --- | --- |
| Langage / framework | Python 3.12, Django 5, Django REST Framework |
| Authentification | `djangorestframework-simplejwt` |
| Documentation API | `drf-yasg` (Swagger / ReDoc) |
| Base de données | SQLite |
| Divers | `django-cors-headers`, `django-extensions` + Graphviz (diagramme des modèles) |
| Tests et outils | Postman, Git / GitHub, Trello |
| Hébergement | PythonAnywhere (API), Netlify (front) |

## Architecture

```
graphGEFXServer/      # Configuration Django (settings, urls)
api/
├── models.py         # Map, Tile, Game, CharacterClass, Skill, Item, NPC, Shop…
├── serializers.py    # Sérialisation des modèles en JSON
├── views.py          # ViewSets REST
├── urls.py           # Routes de l'API
├── actions/          # Actions de jeu : base_action, attaque, soin, ramassage
└── move/             # Déplacements : nord, sud, est, ouest
```

Chaque action de jeu hérite d'une classe de base commune (`base_action.py`), ce qui permet d'en ajouter une nouvelle sans modifier les autres.

Le diagramme des modèles est disponible dans `api_models.png`.

### Principales routes

Toutes les routes sont préfixées par `/api/`.

| Route | Rôle |
| --- | --- |
| `token/`, `token/refresh/` | Connexion et renouvellement du token JWT |
| `user/` | Utilisateurs (liste complète réservée à l'admin) |
| `game/start_new_game/`, `game/load_game/` | Créer ou charger une partie |
| `game/actions/` | Déplacements et actions du personnage |
| `map/`, `tile/` | Carte et tuiles du donjon |
| `characterclass/`, `skill/`, `characterskill/` | Classes et compétences |
| `item/`, `characterinventory/` | Objets et inventaire |
| `npc/`, `shop/`, `shopitem/` | PNJ et boutiques |
| `swagger/`, `redoc/` | Documentation interactive |

## Lancer le projet

```bash
git clone https://github.com/RayL4D/Game-back.git
cd Game-back

python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Linux / macOS

pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 8080
```

L'API est alors disponible sur `http://127.0.0.1:8080/api/` et la documentation sur `http://127.0.0.1:8080/api/swagger/`.

Le front-end attend l'API sur le port **8080** par défaut.

## Équipe

- **Rayan Ladrait** ([@RayL4D](https://github.com/RayL4D)) : modélisation, API REST, authentification et sécurité, sauvegarde de l'état des parties, déploiement
- **Nathan Arnault** ([@NathanArnt](https://github.com/NathanArnt)) : développement (stage 2024)
- **Nowann Joseph** ([@Noone-J](https://github.com/Noone-J)) : développement front (stage 2025)
