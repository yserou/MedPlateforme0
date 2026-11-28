# MedPlateforme – Plateforme de services médicaux pour la Tunisie

> **DONNÉES FICTIVES DE DÉMONSTRATION** – Aucune donnée médicale réelle n'est utilisée.

## 🎯 Objectif

Aider le public en Tunisie à trouver des pharmacies (y compris de garde), des médecins, des horaires de consultation et une orientation médicale de base.

## 🚀 Démarrage rapide

```bash
# 1. Cloner le projet
cd medplatform

# 2. Générer la base de données de démo
node scripts/generate-db.js

# 3. (Optionnel) Configurer les variables d'environnement
cp .env.example .env
# Remplir les clés API selon vos besoins

# 4. Lancer le serveur
node server.js
# → http://localhost:3000
```

### Comptes de démonstration

| Rôle | Email | Mot de passe | Accès |
|------|-------|-------------|-------|
| 🧑 Patient | `patient@medplateforme.tn` | `demo1234` | `/space` |
| 🩺 Médecin | `doctor@medplateforme.tn` | `doctor1234` | `/doctor` |
| ⚙️ Admin | `admin@medplateforme.tn` | `admin1234!` | `/admin` |

## 📐 Architecture

```
medplatform/
├── server.js          # Serveur HTTP Node.js (zéro dépendance)
├── lib/
│   ├── triage.js      # Chatbot d'orientation (Gemini + règles métier)
│   └── hours.js       # Calcul ouvert/fermé par fuseau horaire
├── data/
│   └── db.json        # Base de données JSON (régénérable)
├── public/
│   ├── index.html     # Page d'accueil (pharmacies, médecins, chatbot)
│   ├── login.html/js  # Connexion / inscription
│   ├── space.html/js  # Espace patient
│   ├── doctor.html/js # Dashboard médecin
│   ├── admin.html/js  # Dashboard admin
│   ├── logout.html/js # Déconnexion
│   ├── app.js         # JS principal (onglets, carte, booking, reviews)
│   └── style.css      # Styles (responsive, RTL, WCAG AA)
├── scripts/
│   ├── generate-db.js # Générateur de données de démo
│   └── smoke-test.js  # Tests complets (45+ assertions)
├── .env.example       # Variables d'environnement documentées
└── package.json
```

## 🔑 Rôles & autorisations

| Fonctionnalité | Patient | Médecin | Admin |
|----------------|---------|---------|-------|
| Rechercher pharmacies/médecins | ✅ | ✅ | ✅ |
| Prendre un rendez-vous | ✅ | — | — |
| Laisser un avis (post-consultation) | ✅ | — | — |
| Voir ses rendez-vous | ✅ | ✅ (les siens) | ✅ (tous) |
| Notes de consultation | — | ✅ | — |
| Dossiers médicaux | ✅ (propres) | ✅ (avec consentement) | ❌ |
| Créer comptes doctor/pharmacy | — | — | ✅ |
| Suspendre/supprimer comptes | — | — | ✅ |
| Journal d'audit | — | — | ✅ |

## 🩺 Fonctionnalités implémentées

### Patient
- ✅ Recherche multi-critères (spécialité, ville, tarif max, secteur, convention, téléconsultation)
- ✅ Profils médecins détaillés avec diplômes, langues, horaires
- ✅ Réservation de créneau avec prévention du double-booking
- ✅ Choix de paiement : sur place / e-Dinar (sandbox)
- ✅ Historique des RDV avec statut et notes
- ✅ Avis uniquement après consultation terminée (1 par médecin)
- ✅ Dossiers médicaux avec consentement explicite
- ✅ Favoris (pharmacies et médecins)

### Médecin
- ✅ Dashboard avec rendez-vous et filtres
- ✅ Confirmation / complétion de rendez-vous
- ✅ Notes de consultation
- ✅ Accès aux dossiers patient (avec consentement + audit)

### Admin
- ✅ Dashboard avec statistiques
- ✅ Gestion des comptes (CRUD, suspension)
- ✅ Recherche et filtrage des utilisateurs
- ✅ Journal d'audit complet
- ✅ Accès aux dossiers médicaux **interdit par défaut**

### Pharmacies
- ✅ Recherche par ville, géolocalisation, services
- ✅ Carte Leaflet/OSM interactive
- ✅ Statut ouvert/fermé en temps réel (heure de Tunis)
- ✅ Calendrier de garde (rotation 14 jours)

### Chatbot d'orientation
- ✅ Trilingue : Français, Arabe (RTL), Anglais
- ✅ Détection d'urgence → alerte SAMU 190 immédiate
- ✅ Questions de suivi multi-tour
- ✅ Règles métier déterministes + Gemini API (optionnel)
- ✅ Lien vers les médecins correspondants
- ✅ Disclaimer permanent

### Sécurité
- ✅ Mots de passe hachés (scrypt)
- ✅ Sessions HttpOnly avec TTL 7 jours
- ✅ Rate limiting sur login/inscription/chatbot
- ✅ RBAC côté serveur (middleware rôles)
- ✅ Audit log pour toutes les actions sensibles
- ✅ Setup admin unique (variable d'environnement, route désactivée après usage)
- ✅ Pas de données sensibles côté client

## 🧪 Tests

```bash
# Lancer le serveur dans un terminal
PORT=3001 node server.js

# Dans un autre terminal
PORT=3001 node scripts/smoke-test.js
```

Les tests couvrent : health, pharmacies, médecins, auth, inscription, réservation, anti-double-booking, annulation, reviews (gate consultation), favoris, dashboard médecin/admin, RBAC, dossiers médicaux, consentement, chatbot (3 langues + urgence), schedules, pages statiques.

## 📋 Variables d'environnement

Voir [`.env.example`](.env.example) pour la liste complète. Toutes les intégrations fonctionnent en mode sandbox si les clés ne sont pas configurées.

## ⚠️ Limitations & blockers de production

Voir [`docs/PRODUCTION_BLOCKERS.md`](docs/PRODUCTION_BLOCKERS.md) pour la liste détaillée.

## 📄 Licence

Projet de hackathon – usage éducatif et de démonstration.


## Chatbot entraîné
Classifieur d'orientation FR/AR/EN sauvegardé dans `data/chatbot/model.json` — voir `docs/CHATBOT_TRAINING.md` (`npm run train:chatbot`, `npm run test:chatbot`).
"# MedPlateforme0" 
