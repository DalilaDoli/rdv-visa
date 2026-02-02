# 🌍 Plateforme de Prise de Rendez-vous Visa en Ligne
# 🌍 Online Visa Appointment Booking Platform

## FR (Français)

### 📌 Description
Cette application web développée avec Laravel permet aux utilisateurs de faire une demande de rendez-vous pour un visa en ligne.

Elle gère :
- les pays
- les types de visa (normal / électronique)
- les disponibilités
- les clients
- les demandes de rendez-vous
- les pièces jointes (uploads)

Le système empêche la duplication des demandes grâce à une vérification automatique (numéro de passeport).

### 🚀 Fonctionnalités principales
- 📅 Prise de rendez-vous visa en ligne
- 🌍 Gestion des pays et types de visa
- 🔎 Vérification automatique des demandes existantes
- 📂 Upload de documents justificatifs
- 📊 Gestion des statuts de demande
- 🔄 Chargement dynamique des types de visa (AJAX)
- ⏱️ Gestion des disponibilités par pays et type de visa

### 🧠 Fonctionnement global
1. L’utilisateur remplit le formulaire de demande de RDV
2. Le système :
   - vérifie les doublons (numéro de passeport)
   - crée le client
   - enregistre la demande de RDV
   - assigne un statut initial
3. Les documents sont uploadés et liés à la demande
4. Les données sont stockées en base de données

---

## EN (English)

### 📌 Description
This Laravel-based web application allows users to apply for a visa appointment online.

It manages:
- countries
- visa types (standard / electronic)
- availabilities
- clients
- appointment requests
- uploaded documents

The system prevents duplicate requests through automatic validation (passport number).

### 🚀 Main Features
- 📅 Online visa appointment booking
- 🌍 Country and visa type management
- 🔎 Automatic duplicate request detection
- 📂 Supporting document uploads
- 📊 Request status management
- 🔄 Dynamic loading of visa types (AJAX)
- ⏱️ Availability management by country and visa type

### 🧠 Global Workflow
1. The user fills in the appointment request form
2. The system:
   - checks for duplicates (passport number)
   - creates the client record
   - saves the appointment request
   - assigns an initial status
3. Documents are uploaded and linked to the request
4. Data is stored in the database

---

## 🛠️ Technologies utilisées | Technologies Used
- PHP 8+
- Laravel
- MySQL
- Blade
- JavaScript (AJAX)
- Bootstrap

## 📁 Structure simplifiée | Simplified Structure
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

## ▶️ Installation

git clone <repository-url>
cd projet-visa
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve

Application URL:
http://127.0.0.1:8000

## ⚠️ Prérequis | Requirements

FR :
- PHP 8 ou plus
- Composer
- MySQL
- Serveur local (XAMPP, WAMP, Laragon)

EN :
- PHP 8 or higher
- Composer
- MySQL
- Local server (XAMPP, WAMP, Laragon)


