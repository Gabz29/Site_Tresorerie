# Projet Jumão BDE — ISEN Brest

Application web de gestion de trésorerie, de budgets et de remboursements pour le BDE et les clubs de l'ISEN Brest.

## Fonctionnalités

- Suivi des budgets par club et par exercice, avec distinction du BDE et des enveloppes
- Saisie et filtrage des transactions (dépenses et recettes) avec justificatifs
- Workflow de demandes de remboursement (soumission, validation, refus, paiement)
- Tableaux de bord avec graphiques SVG générés côté serveur et exports CSV
- Gestion des accès par périmètre (`bureau`, `responsable`, `IsAdmin`)

## Prérequis

- PHP 8.1+ (extensions `pdo_mysql`, `session`, `fileinfo` / upload activées)
- MySQL 8+ (ou MariaDB compatible)
- Serveur web configuré avec `public/` comme racine (Apache avec `mod_rewrite` / `.htaccess` ou serveur PHP local)

## Installation

```bash
git clone <url-du-depot>
cd BDE
cp .env.example .env
mysql -u root -p -e "CREATE DATABASE bde CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mysql -u root -p bde < sql/schema.sql
```

En développement uniquement, chargez le jeu de données fictives :

```bash
mysql -u root -p bde < sql/seed.sql
```

## Utilisation

Faites pointer votre alias, VirtualHost ou serveur local sur `public/` :

```bash
php -S 127.0.0.1:8080 -t public
```

Ouvrez ensuite `http://127.0.0.1:8080` et connectez-vous avec un compte provisionné dans la base. Les scripts de vérification en ligne de commande se trouvent dans `tests/`.

## Configuration

Renseignez ces variables dans `.env` (ne jamais commiter `.env`) :

| Variable | Rôle | Défaut |
|---|---|---|
| `DB_HOST` | Hôte MySQL | `127.0.0.1` |
| `DB_PORT` | Port MySQL | `3306` |
| `DB_NAME` | Nom de la base | `bde` |
| `DB_USER` | Utilisateur MySQL | — |
| `DB_PASS` | Mot de passe MySQL | — |
| `APP_DEBUG` | Affichage détaillé des erreurs | `false` |

## Structure du projet

```text
app/        Code MVC (config, contrôleurs, modèles, vues)
Maquettes/  Schéma provisoire du site web
public/     Racine web exposée (point d'entrée, CSS, JS)
sql/        Schéma MySQL (schema.sql) et données de démo (seed.sql)
tests/      Scripts de vérification des droits et écritures
uploads/    Justificatifs hors racine web (servi via contrôleur)
Ressources/ Notes internes et documents de cadrage (partiellement exclus de Git)
```

## Technologies

PHP 8.1+ (MVC léger, PDO, sessions), MySQL 8+, HTML5, CSS3, JavaScript, SVG côté serveur.