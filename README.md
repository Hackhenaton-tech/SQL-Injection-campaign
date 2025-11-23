# 🧪 Test d'Injection SQL

Site statique pour apprendre et tester les vulnérabilités SQL Injection.

## 🚀 Déploiement sur GitHub Pages

1. **Forkez** ce repository
2. **Activez GitHub Pages** dans les settings du repository
3. **Accédez** à `https://votre-username.github.io/nom-du-repo`

## 📁 Fichiers

- `index.html` - Page d'accueil
- `vulnerable-login.html` - Login vulnérable aux injections
- `secure-login.html` - Login sécurisé
- `dashboard.html` - Page après connexion
- `style.css` - Styles CSS

## 🎯 Injections à Tester

### Version Vulnérable :
- `' OR '1'='1` - Bypass d'authentification
- `admin' -- ` - Commentaire SQL
- `' UNION SELECT 1,2,3 -- ` - Union attack

### Version Sécurisée :
- Toutes les injections sont bloquées
- Validation des entrées
- Messages d'erreur génériques

## ⚠️ Avertissement

Ce site est à but **pédagogique uniquement**. Ne l'utilisez pas pour attaquer de vrais systèmes.

## 🎓 Objectifs Pédagogiques

- Comprendre le fonctionnement des injections SQL
- Apprendre à les détecter
- Connaître les bonnes pratiques de sécurisation
