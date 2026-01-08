# Parcel-Traveler (MVP)

Application web responsive et sécurisée qui met en relation :

- des **expéditeurs** (personnes qui veulent envoyer des colis)
- des **voyageurs de confiance** (personnes qui transportent)

## Objectifs

- Authentification (email / téléphone)
- Profils utilisateurs + niveau de confiance
- Publication d’annonces (colis / trajets)
- Matching expéditeur ↔ voyageur
- Messagerie interne
- Suivi des étapes (deal) + avis
- Sécurité : logs de connexion, règles d’accès strictes

## Stack technique

### Frontend

- Next.js (App Router) + TypeScript
- TailwindCSS
- (à venir) shadcn/ui, Framer Motion

### Backend / Cloud

- Firebase Auth
- Firestore
- Cloud Functions
- Firebase Hosting
- Storage

## Structure du repo (monorepo)

- `apps/web` : application Next.js
- `functions` : Firebase Cloud Functions (TypeScript)
- `docs` : documents (cahier des charges, schémas, décisions)

## Installation

### Prérequis

- Node.js LTS
- Git

### Lancer l’app en local

```bash
cd apps/web
npm install
npm run dev
```
