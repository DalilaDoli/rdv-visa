# 🌍 Plateforme de Prise de Rendez-vous Visa en Ligne

## 📌 Description

Cette application web développée avec **Laravel** permet aux utilisateurs de faire une **demande de rendez-vous pour un visa en ligne**.

Elle gère :
- les pays
- les types de visa (normal / électronique)
- les disponibilités
- les clients
- les demandes de rendez-vous
- les pièces jointes (uploads)

Le système empêche la duplication des demandes grâce à une vérification automatique.

---

## 🚀 Fonctionnalités principales

- 📅 Prise de rendez-vous visa en ligne
- 🌍 Gestion des pays et types de visa
- 🔎 Vérification automatique des demandes existantes
- 📂 Upload de documents justificatifs
- 📊 Gestion des statuts de demande
- 🔄 Chargement dynamique des types de visa (AJAX)
- ⏱️ Gestion des disponibilités par pays et type de visa

---

## 🧠 Fonctionnement global

1. L’utilisateur remplit le formulaire de demande de RDV
2. Le système :
   - vérifie les doublons (numéro de passeport)
   - crée le client
   - enregistre la demande de RDV
   - assigne un statut initial
3. Les documents sont uploadés et liés à la demande
4. Les données sont stockées en base

---

## 🛠️ Technologies utilisées

- PHP 8+
- Laravel
- MySQL
- Blade
- JavaScript (AJAX)
- Bootstrap

---

## 📁 Structure simplifiée

```
app/
├── Http/
│   └── Controllers/
│       └── DemandeRdvController.php
├── Models/
│   ├── Client.php
│   ├── DemandeRdv.php
│   ├── Pays.php
│   ├── Disponibilite.php
│   ├── Statut.php
│   └── Upload.php
resources/
├── views/
│   └── visa/
│       └── rdv.blade.php
```

---

## ▶️ Installation

```bash
git clone <url-du-repo>
cd projet-visa
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

Accéder à :
```
http://127.0.0.1:8000
```

---

## ⚠️ Prérequis

- PHP 8 ou plus
- Composer
- MySQL
- Serveur local (XAMPP, WAMP, Laragon)

---

