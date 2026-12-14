# G-Caisse – API

API REST de l'application mobile de tontines [G-Caisse](https://github.com/Reine-chimene/g-caisse-mobile).

## Fonctionnalités

- Inscription et connexion des utilisateurs
- Solde, historique des transactions et score de confiance (valeur de base pour l'instant)
- Paiement en ligne via NotchPay, avec webhook de confirmation
- Liste des tontines

## Stack

Node.js, Express 5, PostgreSQL (`pg`), dotenv.

## Lancer en local

```bash
npm install
# créer un fichier .env : DB_USER, DB_PASSWORD, DB_HOST, DB_PORT, DB_NAME, NOTCHPAY_KEY
node server.js   # port 3000 par défaut
```
