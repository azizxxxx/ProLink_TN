# ProLink TN

Plateforme web de reseau professionnel et de recrutement pour le marche tunisien.

## Stack
- PHP (backend) + PDO
- MySQL
- HTML/CSS/Bootstrap
- JavaScript + AJAX

## Structure
- `app/` logique metier (MVC simplifie)
- `public/` point d entree web + assets
- `views/` templates UI
- `routes/` routes web/api
- `database/` schema, migrations, seeds
- `storage/` uploads, logs, cache
- `docs/` documentation projet
- `tests/` tests unitaires/integration

## Demarrage rapide
1. Copier `.env.example` vers `.env` et adapter les variables
2. Importer `database/schema/prolink_tn.sql` dans MySQL
3. Configurer Apache/Nginx vers `public/`
4. Lancer le serveur local (XAMPP/WAMP)
